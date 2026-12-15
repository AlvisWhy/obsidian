**我的建议是拆成 6 个独立 Story。** 每个 Story 对应一个相对独立的技术问题、解决方案和业务价值。

**建议的 Story 结构**

1. **Story 1 — Large-scale ETL & Spark Performance Engineering**
    
    百亿级交易数据处理、大表治理、分区与去重优化。
    
2. **Story 2 — Data Reconciliation & Data Quality Framework**
    
    Input / Output / Filter / Deduplicate / Orphan 全链路对账。
    
3. **Story 3 — Intelligent UAT Data Subsetting**
    
    基于 ID 锚点和关系传播生成结构完整的测试子集。
    
4. **Story 4 — Cross-system Customer Identity Resolution**
    
    多系统 Identifier 标准化、客户匹配与实体归并。
    
5. **Story 5 — Financial Crime Intelligence & Relationship Network**
    
    IFAI、GTRF、ICIJ、Orbis 等外部情报和内部交易数据的关系网络构建。
    
6. **Story 6 — Heterogeneous Data Standardization & Schema Resilience**
    
    异构数据源 Schema 演进、统一实体模型与下游标准化数据交付。
    

其中 Story 1、2、4、5 是我认为最应该重点放在 Data Engineer 简历上的内容。Story 3 和 Story 6 可以作为补充，具体取决于简历篇幅和目标 JD。

# **Story 1. Large-scale ETL & Spark Performance Engineering**

核心简历 Story

Distributed Computing

## **1.1 项目背景与技术挑战**

负责全球 Financial Crime Monitoring 平台的多源数据 ETL，涉及：

|数据域|数据内容|
|---|---|
|TXN|全球客户账户交易记录|
|Customer|客户基础信息|
|CDM|Customer Data Model|
|IFAI|国际贸易与供应商情报|
|GTRF|贸易融资、票据、贷款、信用证|
|Orbis|企业股权、所有权、控制关系|
|ICIJ|离岸实体与关联人员情报|
|ExportGenius|进出口贸易情报|

这些数据具有几个典型特点：

1. 数据量大：交易数据达到亿级甚至百亿级。
    
2. 数据源异构：不同系统使用不同的 Schema、Identifier 和数据粒度。
    
3. 数据规模不均匀：部分交易索引只有千万级，部分数据达到数亿甚至更大。
    
4. 数据分布倾斜：部分客户、账户、交易主体拥有远高于平均水平的数据量。
    
5. 处理链路长：交易过滤、客户归户、去重、关系关联和聚合涉及多轮 Spark Shuffle。
    

核心挑战并不只是让 Spark Job 跑起来，而是：

**如何控制单次 ETL 的数据处理规模、Shuffle 压力和资源消耗，同时保证全量数据处理的完整性与可重复执行能力。**

## **1.2 技术方案一：基于 Partition / Subpartition 的数据规模治理**

你这里有三个层次，需要在面试中区分清楚。

**第一层：Partition —— 控制数据处理范围**

通过 `run_duration` 等配置控制每次 ETL 需要处理的数据时间范围。

例如：

- 本次仅处理指定时间窗口的数据。
    
- 历史数据和增量数据采用不同处理范围。
    
- 通过可配置的时间窗口控制单次 Job 的输入规模。
    

这样可以避免每次运行都无条件扫描和处理全部历史数据。

**第二层：Subpartition —— 控制单个处理单元的数据规模**

对于特别大的交易数据，不直接把整个 Partition 交给一个处理阶段，而是继续拆分为多个 Subpartition。

例如：

```
Transaction Partition
    |
    +-- Subpartition 001
    |
    +-- Subpartition 002
    |
    +-- Subpartition 003
    |
    +-- Subpartition 004
```

你提到的两个配置：

- `minLoadBySubpartitionCount = 1000000000`
    
- `maxDeduplicationCountPerTime = 200000000`
    

需要注意：这两个名字表达的是不同的治理维度。

第一个用于控制大规模 Subpartition Load 的触发或处理策略；第二个用于限制单次去重操作允许处理的数据规模。

面试中应该根据真实代码说明 `minLoadBySubpartitionCount` 究竟是触发阈值、最小规模还是其他逻辑，不要仅凭配置名把它解释为每个 Subpartition 必须包含 10 亿条记录。

**第三层：Index Sharding —— 按数据类型和规模控制索引分片**

例如：

- CB Transaction Index：交易索引，通常达到千万级到亿级。
    
- Orbis Index：按实体类型分别配置分片策略。
    

Orbis 根据实体类型区分：

- Business
    
- Individual
    
- Address
    
- Phone
    
- Email
    
- Search
    

不同实体类型的数据规模不同，因此可以分别配置 `partitionCount` 和 `recordsPerShard`，避免使用统一分片策略造成资源浪费或单个分片过大。

这里可以强调：

> Applied data-domain-specific partitioning and sharding configurations to balance data distribution and processing workloads across heterogeneous datasets.

## **1.3 技术方案二：Repartition + Hash-based Subpartition**

对于超大规模交易数据，进一步使用：

- `withAdditionalRepartition`
    
- `withModuloHashSubpartition`
    

核心思路是基于 Hash 将大数据集拆成多个较小的处理单元。

概念上：

```scala
val chunkId = pmod(hash(dedupKey), numChunks)
```

然后根据 `chunkId` 将数据划分到不同的 Subpartition。

例如：

```
Original Transaction Dataset
          |
          v
     Hash(dedupKey)
          |
          v
     Modulo N
          |
    +-----+-----+
    |     |     |
 Chunk 0 1 ... N-1
    |     |     |
    v     v     v
  Process independently
```

这里最重要的技术点是：

**如果采用 Hash(dedupKey) 分块，相同 Deduplication Key 必须始终被分配到相同 Chunk。**

这样每个 Chunk 可以独立去重，最后 Union，仍然能够保持全局去重正确性。

但如果使用不同的 Hash Key、或者去重逻辑还依赖其他字段，就需要重新验证分块后的正确性。

## **1.4 技术方案三：Chunk-based Deduplication**

这是一个很值得深入讲的 Spark 优化点。

### **原来的问题**

假设直接对大规模交易数据执行：

```
df.dropDuplicates("account_id", "transaction_id")
```

Spark 需要对相同 Key 的数据进行 Shuffle 和聚合。

数据规模过大时可能出现：

- Shuffle Spill。
    
- Executor OOM。
    
- Stage Retry。
    
- 长时间 JVM GC。
    
- Key Skew。
    
- 单个 Task 执行时间过长。
    

### **优化方案**

首先基于去重键计算 Hash：

```
val chunkedDF = df.withColumn(
  "chunk_id",
  pmod(hash(col("account_id"), col("transaction_id")), lit(numChunks))
)
```

然后每个 Chunk 独立执行去重：

```
val result = (0 until numChunks)
  .map { i =>
    chunkedDF
      .filter(col("chunk_id") === i)
      .dropDuplicates("account_id", "transaction_id")
  }
  .reduce(_.unionByName(_))
```

上面是逻辑示例，实际生产实现还需要结合你们的 Subpartition 调度机制，避免通过循环触发大量独立 Spark Job。

### **为什么可以降低 Shuffle 压力？**

原本：

```
100 million records
       |
       v
 One large deduplication
       |
       v
 Large Shuffle / Spill / GC
```

优化后：

```
100 million records
       |
       v
 Hash-based partitioning
       |
  +----+----+----+
  |    |    |    |
  v    v    v    v
  C1   C2   C3   C4
  |    |    |    |
 Dedup independently
  |    |    |    |
  +----+----+----+
       |
       v
     Union
```

注意一个细节：Hash 分块本身不一定减少数据总量，也不一定减少总 Shuffle Bytes。

它的主要收益是：

- 限制单次 Dedup 的处理规模。
    
- 减轻单个阶段的内存压力。
    
- 降低单次 Shuffle 的峰值。
    
- 降低超大 Job 的失败风险。
    
- 改善任务可恢复性。
    

如果 Key 本身严重倾斜，Hash 分块也不一定能够解决问题，因为相同 Key 会集中到同一个 Chunk。这时需要考虑倾斜 Key 的特殊处理。

### **什么时候触发 Chunk-based Dedup？**

你可以这样回答：

- 单次 Dedup 出现明显 Shuffle Spill。
    
- Executor OOM。
    
- Stage Retry 明显增加。
    
- Dedup Key 存在数据倾斜。
    
- 单次处理规模超过配置阈值。
    

这个判断体现了你不是无条件增加分区，而是根据数据规模和运行表现选择处理策略。

## **1.5 技术方案四：异常大账户过滤**

你提到：

> 对于 Account Transaction Count 大于 50,000 的客户，不参与当前 ETL 计算。

这里要强调它是一个业务规则与计算资源保护相结合的设计。

实现思路：

```
val largeAccountDF = ...

val filteredDF = transactionDF
  .join(
    broadcast(largeAccountDF),
    Seq("account_name"),
    "left_anti"
  )
```

其中：

- 先识别交易量异常大的账户。
    
- 将这些账户形成一个排除列表。
    
- 使用 Broadcast 将小规模排除列表分发给 Executors。
    
- 使用 Left Anti Join 排除命中记录。
    

为什么 Broadcast？

避免为了匹配一个较小的排除名单而触发两边数据的大规模 Shuffle。

但需要注意：50,000 个账户并不自动意味着一定适合 Broadcast。实际要根据名单的序列化大小、Executor 内存和 Spark 广播阈值判断。

还要明确：这是一种业务范围限制或异常数据隔离，不应该描述成通过优化让所有数据都参与了计算。

## **1.6 技术方案五：Cache / Persist / Checkpoint**

这三个概念可以体现你对 Spark 执行机制的理解。

|机制|主要用途|典型场景|
|---|---|---|
|Cache|重用已计算的数据|同一个 DataFrame 被多个下游消费|
|Persist|根据 StorageLevel 选择内存、磁盘|数据量大，内存不足|
|Checkpoint|截断 Lineage|长依赖链、复杂 DAG、避免重新计算过长血缘|

示例：

```scala
df.persist(StorageLevel.MEMORY_AND_DISK)

val count = df.count()

// Multiple downstream operations
val result1 = df.filter(...)
val result2 = df.groupBy(...)

df.unpersist()
```

Checkpoint：

```scala
spark.sparkContext.setCheckpointDir(checkpointPath)

val checkpointedDF = df.checkpoint()
```

面试时不要简单说 Checkpoint 用来避免 OOM。更准确的是：

- Persist 减少重复计算。
- Disk-backed Persist 降低全部数据必须驻留内存的要求。
- Checkpoint 截断长 Lineage，避免后续 Action 重新执行过长的依赖链。

### **Story 1 的技术价值**

你解决的不是单一 SQL 性能问题，而是建立了一套大数据处理治理机制：

1. Partition 控制数据范围。
    
2. Subpartition 控制单次处理规模。
    
3. Index Sharding 控制索引数据分布。
    
4. Hash-based Chunking 控制大规模去重的峰值资源。
    
5. Broadcast Filter 处理异常大账户。
    
6. Cache / Persist / Checkpoint 控制重复计算与 Lineage。
    

这是一段很典型的 Senior-oriented Data Engineering 技术经历，尤其适合 Spark、Databricks、Data Platform 岗位。

# **Story 2. Data Reconciliation & End-to-end Data Quality Framework**

核心简历 Story
Data Quality / Data Governance

## **2.1 背景：传统 ETL 为什么难以排查数据丢失？**

原来多个 ETL Job 分别执行：

- Input Loading
- Filtering
- Deduplication
- Join
- Orphan Filtering
- Aggregation

但每个处理步骤没有统一的计数记录。

例如：

```
Raw Input
   |
   v
Filter
   |
   v
Deduplication
   |
   v
Join
   |
   v
Final Output
```

最终发现输入 1 亿条，输出只有 7,000 万条。

问题是：

- 是不是过滤了 1,000 万？
- 是不是去重了 2,000 万？
- 是不是 Join 丢失了 500 万？
- 是不是数据源本身发生变化？
- 是否因为重跑导致重复或漏数？

缺乏统一计数账本，就很难快速回答这些问题。
你的贡献是参与构建统一的 Data Reconciliation Framework。

## **2.2 第一层：定义统一数据指标 DataMetric**

通过统一的 Metric Schema 记录每类数据在 ETL 过程中的输入、输出和变化。

例如：

```scala
case class DataMetric(
    rawDataFilePath: String,
    role: String,
    testResult: String,
    reason: String,
    inputCount: Long,
    outputCount: Long,
    filterTotal: Long,
    filterStatistics: Seq[MetricStatistics],
    duplicateTotal: Long,
    duplicateStatistics: Seq[MetricStatistics],
    orphanTotal: Long
)
```

重点不是 Case Class 本身，而是：

**把原来分散在不同 Spark Job 中的处理统计统一成结构化数据。**

各项指标：

|指标|含义|
|---|---|
|Input|原始输入记录数量|
|Output|最终保留的记录数量|
|Filter|被业务规则过滤的记录|
|Deduplicate|被去重移除的重复记录|
|Orphan|关联过程中找不到 Master Key 的记录|

这里的 Orphan 特别重要。

例如：

```scala
val joinedDF = transactionDF.join(
  customerDF,
  Seq("customer_id"),
  "left"
)

val orphanDF = joinedDF.filter(
  col("master_key").isNull
)
```

交易记录本身存在，但对应的 Customer Master 不存在。

这不是普通的业务过滤，而是数据关系完整性问题。

因此需要单独统计 Orphan，不能简单归入 Filter。

## **2.3 第二层：DataAction 抽象**

这是整个框架比较有技术含量的部分。

你们通过 `BaseDataAction` 抽象不同的 DataFrame 操作。

每个 Action 记录：

- DataAction Type
- Raw Data Path
- DataFrame
- Reason Key
- 对应的计数逻辑

例如：

```
BaseDataAction
    |
    +-- OrphanRecordDataAction
    |
    +-- DFDataAction
    |
    +-- DFAdditionalDataAction
    |
    +-- DFAggregationDataAction
    |
    +-- BeforeAfterDataAction
    |
    +-- CountDataAction
```

不同 Action 负责不同的计数方式。

**1. DFDataAction**

记录输入或 Join 后的 DataFrame 规模。

例如：

```scala
val joinedDF = dedupDF.join(
  masterDF,
  Seq("customer_id"),
  "left"
)
```

可以通过对应 Action 记录 Join 结果。

**2. BeforeAfterDataAction**

记录操作前后的数量差异。

例如：

```
Before: 10,000,000
After:   8,000,000
Difference: 2,000,000
```

结合 Reason 记录过滤或者去重原因。

**3. DFAdditionalDataAction**

记录额外补充的数据，例如 Backfill。

例如：

```
Original records: 8,000,000
Backfilled:         100,000
```

需要明确区分新增数据和原有数据，避免统计口径混乱。

**4. AggregationDataAction**

从聚合结果提取统计指标，避免为了得到统计数字而再次对完整明细表执行昂贵的 Count。

**5. OrphanRecordDataAction**

专门记录无法关联 Master Key 的孤儿记录，并支持落盘用于后续排查。

## **2.4 第三层：统一计数与 DataReconRunner**

每个 Spark Job 在自己的执行进程内创建一个 DataReconRunner。

```
Spark Job
    |
    v
DataReconRunner
    |
    +-- DataAction 1
    |
    +-- DataAction 2
    |
    +-- DataAction 3
    |
    +-- DataAction N
    |
    v
DataReconReport
```

在每个 ETL 步骤完成后，将对应的 DataAction 注册到 Runner。

Job 结束时：

```
saveDatareconReport
         |
         v
   Parquet Metrics
         |
         v
   JSON Summary
         |
         v
   Orphan Details
```

这样可以做到：

- 每个 Job 独立采集指标。
    
- 按 Raw Data Path 汇总。
    
- 按 Reason 追踪数据变化。
    
- 将明细和汇总报告落盘。
    
- 为后续的跨 Job 汇总提供统一输入。
    

## **2.5 第四层：Reconciliation Validation**

核心校验公式：

\[ Input = Output + Filter + Deduplicate + Orphan \]

例如：

|指标|记录数|
|---|---|
|Input|10,000,000|
|Output|7,000,000|
|Filter|1,000,000|
|Deduplicate|1,500,000|
|Orphan|500,000|

上述账本能够完全对平。

如果不满足：

```
Expected Input = 10,000,000
Actual Accounted = 9,500,000

Difference = 500,000
```

就说明存在没有被正确解释的数据变化。

但这里需要特别注意一个技术前提：

这个等式只有在统计范围一致、各类结果互斥、计数单位一致时才成立。

例如：

- Filter 不能重复包含 Orphan。
    
- Deduplicate 应记录被移除的记录，而不是去重后的剩余数量。
    
- Backfill 需要有单独的计数和归属规则。
    
- Aggregation 不能直接将 Group Count 和原始 Row Count 混在一起。
    
- 不同 Partition、不同日期的数据不能混合对账。
    

这是面试官很可能深入追问的地方。

## **2.6 第五层：报告落盘与发布阻断**

当校验失败时：

1. 生成失败的 Reconciliation Report。
    
2. 保存具体的异常数据统计。
    
3. 将 Orphan 明细落盘。
    
4. 返回失败状态。
    
5. 抛出异常，阻止下游发布。
    

整体流程：

```
ETL Processing
      |
      v
Collect DataActions
      |
      v
Generate DataReconReport
      |
      v
Validate Reconciliation
      |
   +--+--+
   |     |
 PASS   FAIL
   |     |
   v     v
Publish  Save Failure Details
         |
         v
      Raise Exception
         |
         v
      Block Release
```

这里可以进一步强调：

不是简单生成一个监控报表，而是将数据质量检查集成到 ETL 的发布控制流程中。

## **2.7 可能导致 Reconciliation 不平的四类问题**

你列出的四类问题非常适合面试展开。

|原因|技术解释|排查方向|
|---|---|---|
|Partition 不一致|Input 和 Output 使用了不同数据范围|检查日期、Partition、Raw Data Path|
|Retry / Idempotency|重跑产生重复或漏处理|检查 Job Run ID、输出覆盖和写入策略|
|跨天数据变化|不同阶段读取了不同时间的数据|使用固定数据快照或相同 Watermark|
|Dedup 不稳定|数据倾斜、OOM、Stage Retry 导致流程未完整执行|检查 Shuffle、Task 状态及去重逻辑|

还有一个值得补充的点：

**Data Reconciliation 不等于 Exactly Once Processing。**

它可以发现不符合预期的数据变化，但不能单独保证数据写入的 Exactly Once。还需要幂等写入、事务提交和稳定的输入快照等机制。

### **Story 2 的技术价值**

你将分散的 ETL 统计逻辑抽象成一个统一的数据治理框架，实现：

- 可量化的数据流转。
    
- 可解释的数据损失。
    
- 可追溯的 Orphan 关系。
    
- 自动化数据质量校验。
    
- 失败阻断和审计报告。
    

这段经历对 Data Platform Engineer、Data Reliability Engineer、Data Governance 相关岗位非常有价值。

# **Story 3. Intelligent UAT Data Subsetting**

Test Data Engineering

Apache Spark

## **3.1 背景与挑战**

IFAI、QFD 等数据域存在大规模关系型数据。

在 UAT（User Acceptance Testing）和功能迭代过程中，如果每次都使用全量数据：

- 测试周期长。
    
- Spark 资源消耗大。
    
- 开发人员难以快速验证逻辑。
    
- 单纯随机抽样容易破坏数据关联关系。
    

例如，IFAI 包含：

```
Supplier
   |
   v
Trade Document
   |
   v
Buyer
   |
   v
Customer / Company
```

如果随机抽取一部分 Trade Document，可能只保留了 Supplier，却没有保留对应 Buyer，导致测试数据关系不完整。

因此你实现的是：

**以业务实体 ID 为锚点，通过关系传播和半连接过滤，从全量数据中构建可追溯、关系完整的 UAT 子集。**

这里有两个独立实现：IFAI 和 QFD。

## **3.2 IFAI：基于 Document ID 的关系子集构建**

### **Step 1：抽取 Document ID**

首先从原始数据中抽取 Document ID。

一个 Document 可能包含：

- Supplier ID
    
- Buyer ID
    

将两类 ID 提取出来：

```
Sampled Document IDs
       |
       v
  Extract Supplier IDs
       |
       +---- Extract Buyer IDs
       |
       v
     Union
       |
       v
    Distinct
```

得到统一的 ID Anchor Dataset。

例如：

|Document ID|Supplier ID|Buyer ID|
|---|---|---|
|D001|S001|B001|
|D002|S002|B001|
|D003|S003|B002|

去重后得到：

```
S001, S002, S003, B001, B002
```

### **Step 2：构建 Broadcast Anchor**

因为抽取后的 ID 集合远小于全量数据，所以可以考虑 Broadcast。

```
val sampledIds = sampledIdsDF
  .select("entity_id")
  .distinct()

val broadcastIds = broadcast(sampledIds)
```

### **Step 3：使用 Left Semi Join 裁剪大表**

这是该 Story 最值得强调的 Spark 技术点。

```
val subsetDF = largeDF.join(
  broadcastIds,
  largeDF("supplier_id") === broadcastIds("entity_id"),
  "left_semi"
)
```

为什么选择 Left Semi Join，而不是 Inner Join？

|Inner Join|Left Semi Join|
|---|---|
|返回左右两边匹配字段|只返回左表字段|
|可能因右表重复 Key 导致行数膨胀|不会因右表重复 Key 扩大左表结果|
|适合需要两边字段的场景|适合只判断左表是否命中的场景|

注意：Left Semi Join 不是在任何情况下都比 Inner Join 少 Shuffle。这里的主要优势是语义明确、避免右表重复键导致的结果膨胀，而且配合 Broadcast 可以减少不必要的数据交换。

### **Step 4：使用 Config 统一控制不同表的裁剪逻辑**

你提到通过统一 Config 根据表名选择对应 Join Key。

可以理解为：

```
Table Configuration
       |
       v
  Table Name
       |
       v
  Resolve Join Key
       |
       v
  Select Anchor IDs
       |
       v
  Broadcast + Left Semi Join
       |
       v
  Output Subset
```

这样新增数据表时，不需要为每张表重新编写一套独立的裁剪代码。

### **Step 5：Persist 避免重复计算**

你特别提到：

> 对待裁剪的大表先 Persist（Memory and Disk）并 Count，避免重复 Action 重算。

这个技术细节值得讲。

例如：

```
val preparedDF = largeDF.persist(
  StorageLevel.MEMORY_AND_DISK
)

val inputCount = preparedDF.count()

val subsetDF = preparedDF.join(
  broadcastIds,
  Seq("supplier_id"),
  "left_semi"
)

val outputCount = subsetDF.count()

preparedDF.unpersist()
```

为什么 Persist？

Spark DataFrame 是 Lazy Evaluation。

`count()` 会触发 Action。如果后面又对原始 DataFrame 执行 Join，可能重新执行前面的 Transformation Lineage。

Persist 可以在多个 Action 之间复用计算结果。

使用 `MEMORY_AND_DISK` 的原因是：

- 优先使用内存。
    
- 内存不足时使用磁盘。
    
- 降低大表全部驻留内存导致 OOM 的风险。
    

当然，Persist 本身也需要控制生命周期，完成操作后及时 `unpersist()`。

## **3.3 QFD：基于 Customer 的一致性样本构建**

QFD 和 IFAI 的区别在于，QFD 的样本锚点以 Customer 为核心。

目标是避免只抽到 Customer、却没有抽到对应交易，或者只抽到交易、没有 Customer 主体。

你的流程：

### **Step 1：随机抽样**

使用 `sample` 对数据进行初始抽样。

### **Step 2：加入人工指定样本**

通过 `manualSubset` 加入业务人员指定的 Customer。

```
Random Sample
      |
      +---- Manual Subset
                 |
                 v
               Union
                 |
                 v
             Distinct
```

### **Step 3：构建统一 Customer Sample**

通过 Customer ID 进行去重，形成统一的样本集合。

### **Step 4：传播到关联数据**

将 Customer Sample Cache / Broadcast，然后应用到交易和其他关联表。

```
      Customer Sample
             |
       Broadcast
             |
      +------+------+
      |             |
      v             v
 Customer Table  Transaction Table
      |             |
      +------+------+
             |
             v
       Consistent UAT
```

这里的核心价值是：

**测试数据不仅是随机抽取的一部分记录，而是从业务实体出发，保留实体及其关联记录的一致性样本。**

如果你的实际实现还包含从 Customer 向 Account、Transaction 反向传播的逻辑，可以进一步强调双向关联完整性；如果没有，就不要把它描述为完整的图遍历。

### **Story 3 的技术价值**

- 降低 UAT 对全量数据的依赖。
    
- 通过 ID Anchor 保留业务关联。
    
- Broadcast + Left Semi Join 高效裁剪大表。
    
- 通过 Config 支持多表通用化。
    
- Cache / Persist 避免重复计算。
    

# **Story 4. Cross-system Customer Identity Resolution**

核心简历 Story

Entity Resolution

## **4.1 背景与业务问题**

全球 Financial Crime 平台需要整合多个内部客户系统，例如：

- CAMP
    
- TMIS
    
- GCDU
    
- CDM
    

这些系统可能分别拥有自己的 Customer Number、Identifier Type、国家口径和唯一性规则。

问题是：

**同一个真实客户可能在不同系统中拥有不同的客户标识，导致下游将同一个人识别成多个独立实体。**

例如：

```
CAMP
Customer ID = C001
National ID = 123456

TMIS
Customer ID = T009
National ID = 123456

GCDU
Customer ID = G008
Passport = P123456
```

如果简单根据 Customer ID 关联：

```
C001 != T009 != G008
```

那么同一个真实客户就可能被拆成多个实体。

这会造成：

- 客户交易分散。
    
- 风险告警无法聚合。
    
- 关系网络不完整。
    
- 人工调查需要重复检查。
    
- 客户风险画像不准确。
    

你的工作是优化 Identifier 标准化和跨系统客户归并逻辑。

## **4.2 Step 1：定义统一 Identifier Schema**

你提到的 Identifier Schema：

```
case class Identifier(
    idVal: String,
    idType: String,
    idSource: String,
    idCountry: String,
    idTypeGlobalUniqueField: Boolean,
    commonCustomerIdField: Boolean,
    gtrfLinkingCustomerIdField: Boolean
)
```

这里的设计很重要。

不是只保留一个 Identifier Value，而是保留其语义和来源。

|字段|作用|
|---|---|
|idVal|Identifier 的具体值|
|idType|Identifier 类型，例如 National ID、Passport|
|idSource|来源系统|
|idCountry|适用国家或地区|
|idTypeGlobalUniqueField|标识该 Identifier 类型是否具备全球唯一性|
|commonCustomerIdField|是否属于通用客户关联字段|
|gtrfLinkingCustomerIdField|是否用于 GTRF 客户关联|

后三个 Boolean 字段可以看作匹配规则所需的元数据。

这样下游不需要根据不同系统的原始字段名称反复编写判断逻辑，而是通过统一 Identifier Schema 识别字段语义。

## **4.3 Step 2：Identifier Builder 工厂化**

不同国家和不同来源系统的 Identifier 规则不同。

因此没有直接采用一套固定 Identifier Mapping，而是创建多个 Identifier Builder。

概念上：

```
Country / System Configuration
             |
             v
      Identifier Builder
             |
      +------+------+
      |      |      |
      v      v      v
   Builder Builder Builder
      A      B      C
      |      |      |
      v      v      v
  Identifier Schema
```

根据国家和系统返回对应的 Builder 集合。

每个 Builder 负责：

1. 识别原始字段。
    
2. 提取 Identifier Value。
    
3. 标准化 Identifier Type。
    
4. 填充 Source。
    
5. 填充 Country。
    
6. 设置相应的匹配标记。
    

这种设计有两个好处：

- 不同国家可以使用不同 Identifier 规则。
    
- 新增系统时，可以增加 Builder，而不是修改所有下游逻辑。
    

## **4.4 Step 3：在 Data Class 中注入 Identifier**

在创建标准化 Data Class 的过程中加入 Identifier 字段。

例如：

```
case class Customer(
    customerId: String,
    name: String,
    country: String,
    identifiers: Seq[Identifier]
)
```

原始数据进入统一 Customer Model 后，不再只保留系统自己的 Customer ID，而是同时保留一组有来源、有类型、有国家信息的 Identifier。

这样可以让后续的 Entity Resolution 使用统一输入。

## **4.5 Step 4：根据国家与 Identifier 规则进行匹配**

下游根据 Identifier Schema 筛选可用于匹配的 Identifier。

匹配时需要考虑：

- Identifier Type 是否相同。
    
- Identifier Value 是否一致。
    
- Identifier Source 是否可信。
    
- Country 是否符合匹配条件。
    
- 该类型是否具备全球唯一性。
    
- 是否为 GTRF 或 Common Customer Linking 字段。
    

例如：

```
Customer A
  National ID = 123456
  Country = NL

Customer B
  National ID = 123456
  Country = NL
```

在规则允许的情况下可以进行强匹配。

但不能简单认为：

```
Same Identifier Value = Same Customer
```

因为：

- 某些 Identifier 只在国家范围内唯一。
    
- 不同国家可能产生相同的 Identifier Value。
    
- 不同系统的 Identifier Type 可能存在语义差异。
    
- 部分 Identifier 可能存在数据质量问题。
    

所以 Country 和 Identifier Type 是非常重要的匹配上下文。

## **4.6 Step 5：结合 Name / Alias 进行软匹配**

你提到还使用：

- `parsed_full_name`
    
- `alias`
    

作为辅助匹配特征。

这里可以区分两类匹配：

**Strong Matching**

确定性匹配候选

基于标准化 Identifier、Country、Identifier Type 等规则。

**Soft Matching**

辅助召回

基于 Parsed Full Name、Alias 等文本特征辅助识别潜在同一实体。

一个比较成熟的方案不是直接将姓名相同的客户合并，而是：

1. 通过 Identifier 规则产生匹配候选。
    
2. 根据 Name / Alias 扩展或辅助召回。
    
3. 根据国家和 Identifier 类型执行匹配判断。
    
4. 形成符合规则的客户关联。
    
5. 将账户、交易及客户信息归并到统一实体。
    

如果你们的实际实现没有概率模型或模糊匹配算法，就不要说自己构建了 Machine Learning Entity Resolution Model。

使用 deterministic matching rules + name-based supporting features 会更加准确。

## **4.7 Step 6：统一实体归并**

最终将匹配的客户标识进行关联，将多个系统中的客户、账户和交易归并到统一的实体视角。

```
       Unified Customer
              |
      +-------+-------+
      |       |       |
      v       v       v
    CAMP    TMIS    GCDU
      |       |       |
      v       v       v
   Accounts / Transactions
              |
              v
       Unified Risk View
```

同时保留原始 Identifier 的：

- Type
    
- Source
    
- Country
    
- Matching Flags
    

这样既能统一客户归属，也能让下游知道客户为什么被关联在一起。

### **Story 4 的技术价值**

这段经历体现的是：

- Schema Design。
    
- Data Modeling。
    
- Business Rule Engineering。
    
- Entity Resolution。
    
- Cross-system Data Integration。
    
- Explainable Matching。
    

尤其是 Identifier Builder + 统一 Schema，是比简单写 SQL Join 更有技术深度的工程设计。

# **Story 5. Financial Crime Intelligence & Relationship Network**

核心简历 Story

Graph Data Engineering

这是你这段工作中最接近业务核心的部分。

你的工作不仅是 ETL，而是将客户、账户、交易、企业、贸易单据和离岸实体组织成可以被分析师使用的情报关系网络。

## **5.1 整体数据架构**

首先需要明确数据模型的核心。

**内部金融交易数据**

**Customer**

客户主体

**Account**

账户信息

**Transaction**

资金交易

**Counterparty**

交易对手

**外部金融犯罪情报**

**IFAI**

供应商 / 买方贸易关系

**GTRF**

贸易融资 / 单据链

**Orbis**

企业股权 / 控制关系

**ICIJ**

离岸实体 / 人员 / 地址

**Unified Intelligence Model**

统一实体 + 标准化关系 + 风险特征 + 可查询的数据模型

你可以把这部分工作分成四个子 Story。

## **5.2 IFAI：贸易供应商与买方关系网络**

### **业务目标**

通过贸易数据识别企业之间的供应商与买方关系，并进一步提取风险特征。

### **Step 1：构建 Supplier-Buyer Relationship**

原始 IFAI 数据包含：

- Supplier
    
- Buyer
    
- Trade Document
    
- Financing Information
    

通过 Supplier 和 Buyer Identifier 构造标准化关系 Key：

```
Supplier
    |
    | supplies
    v
Trade Document
    |
    | purchased by
    v
Buyer
```

将原始贸易记录转换成标准化的贸易关系。

### **Step 2：聚合供应商关系**

根据 Supplier 聚合相关贸易记录，计算：

- Supplier Financing Amount。
    
- Buyer Exposure。
    
- Supplier Concentration。
    
- Financing Amount in Last 12 Months。
    

这里的核心是将原始交易明细转化为企业级风险特征。

### **Step 3：构建集中度特征**

你提到的：

```
concentration_pct
```

可以用来表示某个供应商在整体融资中的占比。

例如：

\[ Concentration = \frac{融资额（某供应商）} {融资总额（全部供应商）} \times 100\% \]

这里要在面试中明确分母的口径：

- 如果分母是 Buyer 的总融资额，就是 Buyer 对某供应商的依赖度。
    
- 如果分母是 Supplier 的总融资额，就是 Supplier 对某客户的融资集中度。
    

你原始描述中写的是“关系融资额 / 供应商总融资额”，因此需要回到实际 SQL 确认分子和分母的主体。

不要将这两种业务含义混为一谈。

### **Step 4：时间窗口特征**

同时生成：

- Historical Financing Amount。
    
- Last 12 Months Financing Amount。
    
- Historical Relationship。
    
- Recent Relationship Activity。
    

通过历史和近一年口径的比较，可以识别关系是否出现新的变化。

## **5.3 GTRF：贸易融资和贸易单据关系链**

### **业务目标**

GTRF 涉及不同类型的贸易融资数据：

- Trade Documents
    
- Loans
    
- Letters of Credit
    
- Bills
    
- Trade Accounts
    

不同原始表的粒度和业务含义不完全一致。

你做的工作是将这些数据整合成统一的 Trade Item 语义层。

### **Step 1：标准化贸易实体**

将多源数据转换为统一的 Trade Item Model。

例如：

```
Trade Item
    |
    +-- trade_document_id
    |
    +-- parent_document_id
    |
    +-- trade_account_id
```

### **Step 2：构建上下游关联**

利用：

- `trade_document_id`
    
- `parent_document_id`
    
- `trade_account_id`
    

将不同贸易单据连接起来。

例如：

```
Parent Trade Document
          |
          v
     Child Document
          |
          v
     Trade Account
```

这样可以支持：

- 单据之间的上下游追踪。
    
- 贸易融资关联。
    
- 账户与贸易活动关联。
    
- 贸易链路查询。
    

这里要注意：不要将所有关系都说成 Graph Traversal。如果你实际做的是基于主键、父子键和账户键的 Join 与关系展开，描述成 relationship mapping and lineage linking 更准确。

## **5.4 Orbis：企业所有权和控制关系**

### **业务目标**

Orbis 的数据分散在多个关系表中。

同一个公司可能在不同表中拥有：

- 股东信息。
    
- 董事信息。
    
- 子公司信息。
    
- 顾问信息。
    

如果直接把所有关系表 Join 到公司主表，可能产生非常严重的行数膨胀。

### **解决方案：先分别聚合，再关联主表**

这是一个非常值得展示的 Spark SQL 数据建模优化。

假设：

```
Company
  1 row per company

Shareholder
  N rows per company

Director
  N rows per company

Subsidiary
  N rows per company

Advisor
  N rows per company
```

如果直接 Join：

```
Company
  |
  +-- Shareholder
  |
  +-- Director
  |
  +-- Subsidiary
  |
  +-- Advisor
```

假设某公司有：

- 10 个股东。
    
- 8 个董事。
    
- 5 个子公司。
    
- 3 个顾问。
    

直接 Join 的理论中间结果可能达到：

\[ 10 \times 8 \times 5 \times 3 = 1200 \]

但实际上公司只有 26 条独立关系记录。

这就是 Join Explosion。

### **优化方案**

先对每张关系表单独清洗和聚合。

```
Shareholder
     |
     v
Group By Company
     |
     v
Shareholder Array
```

其他三类也分别执行。

最后：

```
Company Master
      |
      +-- Shareholder Array
      |
      +-- Director Array
      |
      +-- Subsidiary Array
      |
      +-- Advisor Array
      |
      v
 Unified Company Profile
```

示意代码：

```
val shareholderAgg = shareholders
  .groupBy("company_id")
  .agg(
    collect_list(
      struct("shareholder_id", "ownership_pct")
    ).as("shareholders")
  )

val directorAgg = directors
  .groupBy("company_id")
  .agg(
    collect_list(
      struct("director_id", "role")
    ).as("directors")
  )

val companyProfile = companyDF
  .join(shareholderAgg, Seq("company_id"), "left")
  .join(directorAgg, Seq("company_id"), "left")
```

这里有几个重要优势：

1. 每个关系表先降到 Company 粒度。
    
2. 避免多个一对多关系表直接 Join。
    
3. 保留每类关系的完整明细。
    
4. 最终形成一条 Company Profile。
    

你可以将它总结为：

**Applied pre-aggregation before multi-table joins to prevent row multiplication and construct company-centric ownership and control profiles.**

## **5.5 ICIJ：离岸实体与多级关系图谱**

### **业务目标**

ICIJ 包含 Offshore Entity、Officer、Intermediary、Address 等数据。

原始数据本身是关系型图谱：

```
Entity
  |
  +---- Officer
  |
  +---- Intermediary
  |
  +---- Address
```

你的工作是将分散的 Relationship、Entity、Officer、Intermediary、Address 表整合为以 Entity 为中心的关系档案。

### **Step 1：提取 Relationship Edges**

先从 Relationship 表中获取实体之间的关系边。

例如：

```
Entity A -- linked_to --> Officer B

Entity A -- associated_with --> Intermediary C

Entity A -- registered_at --> Address D
```

### **Step 2：识别关系两端的实体类型**

根据关系边中的 ID，到：

- Entity
    
- Officer
    
- Intermediary
    
- Address
    

查找对应的节点信息。

也就是说：

```
Relationship
     |
     v
Identify Node IDs
     |
     +---- Entity
     |
     +---- Officer
     |
     +---- Intermediary
     |
     +---- Address
```

### **Step 3：生成 Entity-centric Relationship Profile**

最终按 Entity 聚合：

```
Entity A
  |
  +-- Associated Officers
  |
  +-- Intermediaries
  |
  +-- Registered Addresses
  |
  +-- Relationship Roles
```

这样下游不需要每次从多个原始关系表重新 Join，就可以查询某个离岸实体关联了哪些人、地址和中介机构。

### **Step 4：关联内部客户和交易数据**

进一步将 ICIJ 的实体关系与内部 Customer、Account、Transaction 关联。

例如：

```
Internal Customer
        |
        v
  Offshore Entity
        |
        v
     Officer
        |
        v
Intermediary / Address
```

这样就可以在客户交易背景下观察离岸实体关联。

这里建议你在简历中使用：

**Integrated offshore entity relationships with internal customer and transaction data to enrich financial crime investigations.**

比单纯说 Build ICIJ Graph 更清晰。

## **5.6 最终统一：Risk Intelligence Data Model**

完成上述四个数据域后，进一步将它们整合为统一的数据实体和关系。

核心实体：

- Customer
    
- Account
    
- Transaction
    
- Counterparty
    
- Company
    
- Offshore Entity
    
- Person
    
- Address
    
- Trade Document
    

核心关系：

|Source Entity|Relationship|Target Entity|
|---|---|---|
|Customer|Owns|Account|
|Account|Executes|Transaction|
|Transaction|Involves|Counterparty|
|Buyer|Trades with|Supplier|
|Company|Owned by|Shareholder|
|Company|Controlled by|Director|
|Offshore Entity|Linked to|Officer|
|Offshore Entity|Registered at|Address|

### **风险特征工程**

你提到的几个风险特征，可以分成四类。

**1. Amount Normalization**

全球交易涉及多种货币。

因此保留原始交易金额和币种，同时提供 USD 统一口径金额。

例如：

```
Original Amount = 100,000
Original Currency = EUR

Normalized Amount = USD equivalent
```

这样下游可以跨国家比较交易规模。

注意需要保留汇率来源、汇率日期和转换口径，才能保证可审计。

**2. Concentration Features**

不只统计交易金额，还要统计：

- 交易对手数量。
    
- 单一交易对手交易占比。
    
- 供应商集中度。
    
- 融资金额占比。
    

例如：

\[ Counterparty\ Concentration = \frac{Single\ Counterparty\ Amount} {Total\ Transaction\ Amount} \]

这类特征可以识别客户是否高度依赖少数交易主体。

**3. Time-window Features**

将历史累计和近 12 个月的数据进行对比。

例如：

```
Total Historical Amount
Last 12 Months Amount
Historical Counterparty Count
Last 12 Months Counterparty Count
```

从而支持识别近期交易活动变化。

**4. Cross-source Risk Labels**

将内部交易数据和外部情报整合，构建复合标签。

例如：

- Country / Jurisdiction Risk。
    
- Historical Alert Information。
    
- Buyer / Seller Relationship。
    
- Beneficial Ownership。
    
- Parent / Subsidiary Relationship。
    
- Offshore Relationship。
    
- Counterparty Risk Indicators。
    

最终产出的不是简单的交易宽表，而是能够支持 Alert Scoring、Relationship Investigation 和 Financial Crime Analysis 的标准化风险特征数据。

### **Story 5 的技术价值**

这个 Story 的关键不是你使用了多少个数据源，而是：

1. 将异构外部情报转换成统一的实体与关系模型。
    
2. 使用预聚合避免复杂多表 Join 的行数膨胀。
    
3. 构建 Entity-centric 的企业和离岸实体档案。
    
4. 将内部客户、账户、交易与外部情报关联。
    
5. 将原始交易和关系转换为标准化风险特征。
    

它能够很好地体现你不仅懂 Spark ETL，还理解下游业务如何消费数据。

# **Story 6. Heterogeneous Data Standardization & Schema Resilience**

Data Modeling

Schema Evolution

这个 Story 相对独立，但可以和 Story 5 合并。

## **6.1 背景与挑战**

全球多个国家、多个数据源持续变化。

不同上游系统可能出现：

- 新增字段。
    
- 字段缺失。
    
- 字段类型变化。
    
- 不同系统相同业务字段命名不同。
    
- 字符串包含多余空格。
    
- 同一业务属性使用不同数据格式。
    

例如：

```
Source A:
customer_id: String
country: String
identifier: String

Source B:
customer_id: Long
country: String
identifier: Missing

Source C:
customer_id: String
country: Missing
identifier: String
```

如果直接进行 Union 或 Join，可能发生：

- Schema Mismatch。
    
- Analysis Exception。
    
- 类型转换失败。
    
- Join Key 不一致。
    
- 下游业务逻辑无法执行。
    

## **6.2 技术方案：Schema Normalization**

你提到在 IFAI 读取数据时，对缺失字段自动补齐 Null，然后统一字段类型和 Trim。

逻辑可以拆成三步。

**Step 1：Schema Alignment**

根据预定义的标准 Schema 检查上游字段。

对于缺失字段补齐 Null：

```
val normalizedDF =
  if (df.columns.contains("supplier_id")) {
    df
  } else {
    df.withColumn(
      "supplier_id",
      lit(null).cast(StringType)
    )
  }
```

**Step 2：Type Normalization**

统一字段类型：

```
val typedDF = normalizedDF
  .withColumn(
    "customer_id",
    col("customer_id").cast(StringType)
  )
```

生产代码中还应根据数据质量规则处理无法转换的值，避免静默丢失。

**Step 3：Value Normalization**

清理字符串：

```
val cleanedDF = typedDF
  .withColumn(
    "supplier_id",
    trim(col("supplier_id"))
  )
```

最后才进入后续的 Join、Deduplication 和 Relationship Mapping。

## **6.3 技术价值**

将上游不稳定的 Schema 转换成下游稳定的数据契约。

```
Heterogeneous Sources
        |
        v
 Schema Alignment
        |
        v
 Type Normalization
        |
        v
 Value Cleaning
        |
        v
 Standardized Data Model
        |
        v
 Downstream ETL
```

这里建议使用：

- Schema Normalization
    
- Schema Evolution Handling
    
- Data Contract
    
- Type Standardization
    
- Backward Compatibility
    

但需要区分：自动补齐 Null 解决的是字段缺失，不等于已经完整解决 Schema Evolution。字段删除、语义变化、类型不兼容和新增必填字段仍需要额外规则。

# **二、六个 Story 的技术能力总结**

为了让你准备面试时不至于混乱，我把每个 Story 对应的核心技术栈和面试考点整理在一起。

|Story|核心技术|面试官可能考察|
|---|---|---|
|1. Large-scale ETL|Spark、Partition、Hash、Shuffle、Broadcast、Persist|Spark 性能、数据倾斜、OOM、去重|
|2. Data Reconciliation|Scala OOP、DataFrame、Metrics、Parquet、JSON|数据质量、Exactly Once、幂等性、审计|
|3. UAT Subsetting|Sampling、Broadcast、Left Semi Join、Cache|Join 策略、Lazy Evaluation、测试数据完整性|
|4. Entity Resolution|Case Class、Builder Pattern、Identifier Schema|数据建模、实体匹配、规则设计|
|5. Relationship Network|Multi-source ETL、Aggregation、Nested Structures、Risk Features|Graph Modeling、Join Explosion、Feature Engineering|
|6. Schema Resilience|Schema Alignment、Casting、Null Handling、Trim|Schema Evolution、Data Contract|

## **推荐的简历 Story 排序**

如果是投递 Netherlands 的 Data Engineer / Data Platform Engineer：

|优先级|Story|原因|
|---|---|---|
|1|Large-scale ETL|展示 Spark 和大规模数据处理能力|
|2|Data Reconciliation|展示数据可靠性与工程体系建设|
|3|Relationship Network|展示复杂数据建模与业务价值|
|4|Entity Resolution|展示跨系统数据整合能力|
|5|UAT Subsetting|展示测试数据工程与 Spark 优化|
|6|Schema Resilience|可以融入多源 ETL 描述|

我不建议将六个 Story 全部写成六条简历 Bullet。更好的方式是保留 4～5 条，每条聚焦一个主要技术贡献。

# **三、最终简历英文简写版**

我建议将这段工作经历组织成 **5 条 Bullet Points**。每条分别突出规模、工程能力、数据建模和业务价值，而不是堆砌技术名词。

下面这版适合 Netherlands 的 Data Engineer / Data Platform Engineer 简历。

**Global Financial Crime Monitoring Data Platform — Data Engineer**

- **Large-scale ETL & Performance Engineering:** Developed and optimized distributed ETL pipelines integrating heterogeneous transaction, customer, trade finance and external intelligence datasets across 100+ countries, supporting billion-scale transaction processing. Implemented configurable partitioning, subpartitioning and index sharding, alongside hash-based chunked deduplication and broadcast filtering to control processing workloads, mitigate data skew and reduce executor memory pressure.
    
- **Data Reconciliation & Reliability:** Contributed to a reusable Spark-based Data Reconciliation framework, introducing standardized DataAction abstractions to track input, output, filtering, deduplication and orphan records across ETL stages. Implemented automated reconciliation checks, Parquet-based audit details and JSON summary reports, with failure-based release blocking to improve data traceability and prevent silent data loss.
    
- **Cross-system Customer Identity Resolution:** Designed a standardized, metadata-driven Identifier schema and country-specific Identifier Builders to reconcile customer identities across multiple internal systems. Integrated identifier type, source, country and matching flags with name and alias attributes to support rule-based entity matching, improve customer consolidation and enable explainable downstream risk aggregation.
    
- **Financial Crime Intelligence & Relationship Modeling:** Built standardized entity and relationship datasets integrating IFAI, GTRF, Orbis and ICIJ intelligence sources with internal customer, account and transaction data. Developed supplier-buyer trade relationships, trade-document linkages, company ownership profiles and offshore entity relationships; applied pre-aggregation to prevent join explosion and generated normalized financial, concentration and time-window risk features for alert scoring and investigation.
    
- **Intelligent Test Data Subsetting & Schema Standardization:** Developed ID-driven UAT data subsetting pipelines using sampling, broadcast joins and left-semi joins to extract relationship-consistent datasets from large source tables. Implemented configurable join-key mappings, persistence and schema normalization to improve test efficiency and accommodate evolving upstream data structures.
    

# **四、简历进一步优化：哪些技术细节值得重点强调？**

如果你想让这段经历更有竞争力，我建议重点强化以下几个方面。

## **4.1 不要只写使用了 Spark，要写解决了什么 Spark 问题**

普通简历：

> Optimized Spark ETL pipelines using partitioning and caching.

这句话太泛。

更有价值的表达：

> Implemented hash-based chunked deduplication to decompose large-scale shuffle operations into manageable workloads, mitigating executor OOM, data skew and prolonged GC.

这里体现了：

- 你知道 Spark 的瓶颈在哪里。
    
- 你知道为什么单次 Dedup 会产生 OOM。
    
- 你设计了什么机制。
    
- 你理解 Hash Partition 对全局去重正确性的影响。
    

## **4.2 Data Reconciliation 是一个很好的差异化亮点**

很多 Data Engineer 会写：

> Implemented data quality checks.

但你实际做的是一个框架：

- DataAction abstraction。
    
- DataMetric。
    
- DataReconRunner。
    
- DataReconReport。
    
- Reconciliation Validation。
    
- Orphan Details。
    
- Failure-based release blocking。
    

这已经不只是简单的 Data Quality Check，而是 Data Reliability Engineering。

建议在面试中将它作为独立项目详细讲解。

## **4.3 Relationship Network 不要描述成简单的多表 Join**

这部分真正有价值的是不同数据域的数据建模能力。

例如：

|数据源|你的技术贡献|
|---|---|
|IFAI|Supplier-Buyer Relationship + Financing Concentration|
|GTRF|Trade Item Standardization + Document Linking|
|Orbis|Company-centric Ownership Aggregation|
|ICIJ|Entity-centric Offshore Relationship Modeling|

尤其是 Orbis 的预聚合方案，可以作为一个具体的 Spark SQL 性能优化案例。

## **4.4 Identifier Builder 要强调可扩展性和可解释性**

不要只写 Customer Deduplication。

因为你真正做的是：

1. 统一不同系统的 Identifier Schema。
    
2. 通过 Builder 隔离国家和系统差异。
    
3. 使用 Metadata 驱动匹配。
    
4. 结合 Name / Alias 辅助匹配。
    
5. 保留 Source / Country / Type 等追溯信息。
    

这更接近企业级 Entity Resolution Pipeline。

# **五、面试准备：建议重点准备的 12 个技术问题**

这些问题都是根据你的真实工作内容提炼的，而且能自然地从简历 Bullet 引出。

|#|面试问题|对应 Story|
|---|---|---|
|1|How did you handle billion-scale transaction deduplication in Spark?|Story 1|
|2|Why did you use hash-based chunking instead of simply increasing the number of partitions?|Story 1|
|3|How do you identify and mitigate data skew and executor OOM?|Story 1|
|4|What is the difference between repartition, coalesce, cache, persist and checkpoint?|Story 1|
|5|How did you design the Data Reconciliation framework?|Story 2|
|6|How do you ensure Input = Output + Filter + Deduplicate + Orphan?|Story 2|
|7|How would you handle retries and idempotency in a multi-stage ETL pipeline?|Story 2|
|8|Why did you use Broadcast + Left Semi Join for UAT subsetting?|Story 3|
|9|How did you reconcile customer identities across different source systems?|Story 4|
|10|How do you prevent false-positive entity matching?|Story 4|
|11|How did you prevent join explosion when integrating Orbis relationship tables?|Story 5|
|12|How did you transform heterogeneous intelligence datasets into a unified relationship model?|Story 5|

## **最后一个重要建议：准备真实的量化成果**

目前你的描述已经有很好的技术深度，但简历还缺少实际的 Impact Metrics。

建议回忆或从历史 Job Logs、DataRecon Reports、Spark UI 中寻找以下数据：

| 方向                  | 值得补充的指标                                        |
| ------------------- | ---------------------------------------------- |
| ETL Scale           | 每日交易量、历史数据总量、涉及国家和数据源数量                        |
| Spark Optimization  | OOM 次数、Shuffle Spill、GC Time、Job Duration 优化幅度 |
| Deduplication       | 单次处理量、Chunk 数量、去重前后数据量                         |
| Data Reconciliation | 覆盖的 Job 数量、数据源数量、异常发现数量                        |
| UAT Subsetting      | 全量数据与子集数据规模对比、测试准备时间                           |
| Entity Resolution   | 整合的系统数量、Identifier 类型数量、客户归并覆盖情况               |