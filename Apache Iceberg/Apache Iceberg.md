# **Part 1. Architecture & Fundamentals**

## **1.1 What is Apache Iceberg?**

[Apache Iceberg vs Delta Lake vs Hudi: Table Formats Compared for Data Engineering | PipeCode Blog | PipeCode](https://images.openai.com/static-rsc-4/T8Z8eGpP8ZpT765zqqzM7Pe_DJc9fJQ1ZSYySpcbUAzHbt-tXRfserJtBI7kPXek-kL5lVIc_w9tCXxruPRiot9hHMgucMVGsjfIbL81Eh8IReTJRfHWIJWehyBF1dYX9gkyxTBxVe3EH_DSFMLRNLcwVKhYyqvw1xaISHATdmI?purpose=inline)

[pipecode.ai](https://pipecode.ai/blogs/apache-iceberg-vs-delta-lake-vs-hudi-table-formats?utm_source=chatgpt.com)

Apache Iceberg is an open table format designed for large-scale analytical datasets stored in data lakes.

它本身不是：

- Query Engine（不是 Spark、Trino、Flink）。
    
- Storage Format（不是 Parquet、ORC）。
    
- Catalog Service（不是 Polaris、Hive Metastore）。
    

它是一个 **Open Table Format**，负责管理数据文件、表结构、Snapshot、事务和数据版本。

它解决的核心问题是：

传统 Data Lake 直接管理 Parquet 文件时，缺少可靠的表级事务、Schema Evolution、Partition Evolution 和 Time Travel 能力。

Iceberg 在 Parquet 文件之上增加了一层 Metadata Management。

### **Lakehouse 的三个核心组成部分**

|Layer|作用|典型技术|
|---|---|---|
|Open Table Format|管理表结构、事务、Snapshot|Iceberg、Delta Lake、Hudi|
|Open Catalog|管理表名与 Metadata 位置、权限和提交协调|Polaris、REST Catalog、Unity Catalog|
|Compute Engine|执行 SQL 和数据处理|Spark、Trino、Flink、Databricks|

需要注意：Iceberg、Delta 和 Hudi 是不同的 Table Format；Parquet 是底层文件格式；Spark 是 Compute Engine。

### **1.2 Proprietary Lakehouse vs Open Lakehouse**

[Delta Table in Databricks: A Complete Guide | DataCamp](https://images.openai.com/static-rsc-4/Bd6o005I-9lsHsz2zwIEEmBobFC36H1HnWHke9G_woYRWQAvMtclUai2oXQFbBdziejNb1yEqzdneR6vSeO7PQ7kMF2FCxr-0r3xW_m6gZ4wx8grv8TLVQDfHpbuT3Tjb6ePfFtgac5CTQEr8qR4ScDTzyTcYE6WJbC9jfLyzm0?purpose=inline)

**Vendor-oriented Lakehouse**

部分实现依赖特定平台的 Catalog、权限和运行时能力。

[Why Apache Iceberg Is Not “Just Another Table Format” | by Vedprakash | Snowflake Builders Blog: Data Engineers, App Developers, AI, & Data Science | Mar, 2026 | Medium](https://images.openai.com/static-rsc-4/oTb3b9Itq0YHce7Ub2tw895c-qOPvXPrLLG0dxKv9er6s3StW9WQb9OAbYAFmdUxXpweef1hqLCIdTxNxVr4rwgDeZc4XEhhP5Z5WkTboP_hhw922FSmFqcsCwpD4YnVZ7DKJpfqSfPbHnCxaAZuwT6EDeeaj1FIdXHoduNWecs?purpose=inline)

**Open Lakehouse**

多个兼容引擎通过共享 Catalog 和 Iceberg Metadata 访问表。

|Comparison|Proprietary-oriented|Open Lakehouse|
|---|---|---|
|Format|可能依赖平台特定格式或扩展|Iceberg 等开放格式|
|Engine|平台绑定程度可能较高|Spark、Trino、Flink 等|
|Catalog|可能依赖平台 Catalog|可使用兼容 Catalog|
|Portability|迁移成本可能较高|跨引擎互操作性较好|
|Governance|平台内集成通常更紧密|需要协调不同系统的权限和治理|

**一个重要修正：** 不能简单说 Delta Lake 只能由 Databricks 读取。Delta Lake 也是开放格式，已经有多个兼容引擎。Iceberg 的主要优势在于开放的规范、广泛的多引擎支持，以及其 Metadata 和 Catalog 架构。

### **1.3 Iceberg Architecture**

这是 Iceberg 最重要的知识点之一。

[Iceberg Table Architecture: Metadata and Snapshots | Conduktor](https://images.openai.com/static-rsc-4/1gVgW-i8NLbL2lPeWJciQNM-wSj9oolAD6WgymHtDMa4yawtriX-cRE-RdGXqJ-nXrP3bPje_XeszLVMCP02kfllu-4kJ-Re37n9bVfzW1cG_CCRRX4rapIfYxUV32SdA3M0P1PONEQ66hudaCc9h5GRU102FK55uRpsOE4wrxA?purpose=inline)

[conduktor.io](https://www.conduktor.io/glossary/iceberg-table-architecture-metadata-and-snapshots?utm_source=chatgpt.com)

核心结构：

```
Catalog
   |
   | Table metadata location
   v
metadata.json
   |
   | current snapshot
   v
Manifest List (Avro)
   |
   | manifest references
   v
Manifest Files (Avro)
   |
   | data file references
   v
Parquet Data Files
```

每一层负责不同的事情：

|Component|Responsibility|
|---|---|
|Catalog|保存表名到当前 Metadata 版本的指针|
|Metadata JSON|保存 Schema、Partition Specs、Snapshots、Properties、Refs|
|Manifest List|描述当前 Snapshot 包含哪些 Manifest|
|Manifest|描述具体 Data Files 及其统计信息|
|Parquet|真正存储数据|

### **1.4 为什么 Iceberg 要把 Metadata 和 Data 分开？**

这是 Iceberg 的核心设计思想。

假设一张订单表包含：

```
orders/
    data/
        file1.parquet
        file2.parquet
        file3.parquet
    metadata/
        v1.metadata.json
        v2.metadata.json
        v3.metadata.json
```

如果新增数据：

1. Spark 生成新的 Parquet 文件。
    
2. 生成新的 Manifest。
    
3. 生成新的 Manifest List。
    
4. 创建新的 Metadata JSON。
    
5. 更新 Catalog 中的 Metadata Location。
    

关键在最后一步。

**只有 Catalog 的 Metadata Pointer 成功更新后，新版本才正式对读者可见。**

这意味着：

- 旧的 Reader 可以继续读取旧 Snapshot。
    
- 新的 Reader 可以读取新 Snapshot。
    
- 不需要直接修改旧 Parquet 文件。
    
- 不需要把整个表重新写一遍。
    

这也是 Iceberg 实现 Atomic Commit 和 Time Travel 的基础。

### **1.5 Iceberg vs Delta Lake vs Hudi**

这是荷兰 Data Engineer 面试很可能遇到的比较题。

|Feature|Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Metadata architecture|Manifest-based|Transaction Log|Timeline|
|ACID|Yes|Yes|Yes|
|Time Travel|Yes|Yes|Yes|
|Schema Evolution|Yes|Yes|Yes|
|Partition Evolution|Native support|不同机制及版本支持情况不同|支持分区相关演进能力|
|Row-level changes|Delete Files / Rewrite|Deletion Vectors / Rewrite|Record-level indexing / Merge|
|Multi-engine|Strong|Growing ecosystem|Supported|
|Typical use case|Multi-engine Lakehouse|Spark/Databricks Lakehouse|Incremental ingestion、CDC|

**面试中不要说 Iceberg 一定比 Delta 好。**

更合理的回答：

- Iceberg：多引擎互操作、开放生态、Schema 和 Partition Evolution。
    
- Delta：与 Databricks/Spark 生态深度集成，具备成熟的 MERGE、Deletion Vectors 等能力。
    
- Hudi：增量摄取、CDC、Record-level 更新和索引场景。
    

实际性能取决于引擎、数据布局、工作负载和具体版本。

## **1.6 Interview Questions**

**Q1. What is Apache Iceberg, and why would you use it instead of plain Parquet?**

参考答案：

Apache Iceberg is an open table format that adds table-level metadata management and transactional capabilities on top of data files such as Parquet.

Unlike plain Parquet, Iceberg supports ACID transactions, schema evolution, partition evolution, time travel and efficient metadata-based query planning.

It is particularly useful when multiple compute engines need to access the same analytical datasets.

**Q2. What are the differences between Iceberg, Parquet and Spark?**

参考答案：

Parquet is a columnar storage format, Iceberg is a table format that manages metadata and transactions, and Spark is a distributed compute engine that reads and writes data.

They work together at different architectural layers.

**Q3. Why is Iceberg considered an open table format?**

参考答案：

Because its metadata structures and table semantics are defined by an open specification, allowing different compatible compute engines and catalogs to interact with the same table without relying on one proprietary execution engine.

**Q4. How does Iceberg achieve Time Travel without duplicating the entire dataset?**

参考答案：

Iceberg uses immutable data files and versioned metadata. Each Snapshot references a set of Manifest Files, which in turn reference the underlying data files.

Multiple Snapshots can share the same data files, so Iceberg only needs to retain metadata references rather than duplicate all the data.

**Q5. Can Spark and Trino query the same Iceberg table simultaneously? What should you consider?**

参考答案：

Yes, provided both engines support the relevant Iceberg specification and use a compatible catalog and storage configuration.

However, we must consider catalog coordination, authentication, supported table features, commit semantics and engine compatibility.

# **Part 2. Metadata Architecture & Query Planning**

这是 Iceberg 最值得深入理解的模块。面试官经常会从这里继续追问：

- How does Iceberg know which Parquet files to read?
    
- What is the difference between a Manifest and a Manifest List?
    
- How does Iceberg perform partition pruning?
    
- Why can Iceberg handle millions of files more efficiently than a plain Parquet table?
    

## **2.1 Metadata JSON**

Metadata JSON 是整个 Iceberg Table 的核心元数据入口。

它主要包含：

|Metadata|Description|
|---|---|
|Table UUID|唯一标识表|
|Schema|当前和历史 Schema|
|Partition Specs|当前和历史 Partition 定义|
|Snapshots|表的历史版本|
|Current Snapshot ID|当前 Snapshot|
|Snapshot Log|Snapshot 切换历史|
|Metadata Log|Metadata 文件版本历史|
|Properties|表配置|
|Refs|Branch 和 Tag|

例如：

```
{
  "format-version": 2,
  "table-uuid": "...",
  "location": "s3://bucket/warehouse/orders",
  "current-schema-id": 1,
  "default-spec-id": 1,
  "current-snapshot-id": 105,
  "schemas": [],
  "partition-specs": [],
  "snapshots": [],
  "refs": {}
}
```

注意：

- Metadata JSON 是整个表的管理入口。
    
- 它不会直接记录每一行数据。
    
- 它通过 Snapshot 找到 Manifest List。
    
- 不同 Metadata JSON 版本可能引用相同的 Data Files。
    

### **Metadata JSON 和 Snapshot 的区别**

这两个概念容易混淆。

**Metadata JSON：** 记录表的整体定义和管理状态。

**Snapshot：** 代表表在某个时刻的数据状态。

例如：

```
metadata-v1.json
    |
    v
Snapshot A

metadata-v2.json
    |
    v
Snapshot B
```

修改表属性可能产生新的 Metadata JSON，但不一定创建新的数据 Snapshot。

|Operation|New Metadata JSON|New Data Snapshot|
|---|---|---|
|INSERT|Yes|Yes|
|UPDATE|Yes|Yes|
|DELETE|Yes|Yes|
|MERGE|Yes|Usually yes|
|ALTER ADD COLUMN|Yes|No, normally|
|ALTER RENAME COLUMN|Yes|No, normally|
|SET TBLPROPERTIES|Yes|No, normally|
|Change Partition Spec|Yes|No, normally|
|SELECT|No|No|
|Time Travel SELECT|No|No|
|Expire Snapshots|Yes|No new data snapshot normally|

这里的核心是：**Snapshot 描述数据状态，不等于所有 Metadata 变化。**

## **2.2 Manifest List**

一个 Snapshot 通常对应一个 Manifest List（V1 有历史兼容形式）。

Manifest List 使用 Avro 格式。

它记录：

- Manifest File 路径
    
- Partition Spec ID
    
- Added Data Files Count
    
- Existing Data Files Count
    
- Deleted Data Files Count
    
- Partition-level statistics
    

结构：

```
Snapshot 105
    |
    v
Manifest List
    |
    +---- Manifest A
    |
    +---- Manifest B
    |
    +---- Manifest C
```

为什么需要 Manifest List？

假设一张表有 100 万个 Parquet 文件，如果每次查询都需要读取全部 Manifest，就会产生很高的 Metadata Planning Cost。

Manifest List 先保存 Manifest 层面的统计信息，让 Iceberg 能够跳过不相关的 Manifest。

## **2.3 Manifest Files**

Manifest File 也是 Avro 格式。

它记录具体 Data Files 的信息。

例如：

|Field|Meaning|
|---|---|
|file_path|Parquet 文件路径|
|file_size_in_bytes|文件大小|
|record_count|文件记录数|
|partition|文件分区值|
|column_sizes|每列存储大小|
|value_counts|每列非空及空值统计对应的总值数量|
|null_value_counts|每列 NULL 数量|
|lower_bounds|每列最小值|
|upper_bounds|每列最大值|
|status|文件状态|

注意：`lower_bounds` 和 `upper_bounds` 主要用于判断一个 Data File 是否可能包含目标值，不代表能够精确找到具体行。

### **Manifest Entry Status**

你记录的三个状态是正确的：

|Status|Meaning|
|---|---|
|ADDED (1)|在当前 Snapshot 中新增|
|EXISTING (0)|之前已经存在，当前仍然有效|
|DELETED (2)|在当前 Snapshot 中被删除|

例如：

```
Snapshot A:
    file1.parquet -> ADDED

Snapshot B:
    file1.parquet -> EXISTING
    file2.parquet -> ADDED

Snapshot C:
    file1.parquet -> DELETED
    file2.parquet -> EXISTING
    file3.parquet -> ADDED
```

这里要特别理解：

**DELETED 不代表 Parquet 文件立即从 Storage 删除。**

如果旧 Snapshot 仍然引用 `file1.parquet`，它就必须保留，以保证旧版本仍可查询。

## **2.4 三层 Pruning**

[Performance and Apache Iceberg's Metadata - DEV Community](https://images.openai.com/static-rsc-4/ug5v8Tj8MjtX3fEKQpwHxBiFyiEyOKPNnH4Q-uHMwh4AYXFM8edXqLC_t6YA7Qd5ZHGtk5NtaalmMYirdX36RERBnDasILo2eyZSuxx57xGGu9tqpZ4JZrpRzXTvNIiNqaIJ7cjs_zdq0Ex15FqMHj2pcjz3NO04UqDM5FZInPA?purpose=inline)

[dev.to](https://dev.to/alexmercedcoder/performance-and-apache-icebergs-metadata-15m0?utm_source=chatgpt.com)

假设查询：

```
SELECT order_id, amount
FROM orders
WHERE country = 'NL'
  AND order_date >= DATE '2026-10-01';
```

Iceberg 会利用多个层次的 Metadata 来减少读取量。

**第一层：Manifest List Pruning**

检查 Manifest List 中每个 Manifest 的 Partition Summary。

如果一个 Manifest 对应的分区范围不包含目标条件，可以跳过整个 Manifest。

**第二层：Manifest / Data File Pruning**

读取需要检查的 Manifest，根据 Data File 的：

- Partition Values
    
- Lower Bounds
    
- Upper Bounds
    
- Null Counts
    

判断哪些 Data Files 可能包含符合条件的数据。

**第三层：Parquet Row Group Pruning**

进入具体 Parquet 文件后，利用 Row Group Statistics、Column Metadata 和适用的过滤器进一步跳过不相关的 Row Groups。

```
SQL Query
   |
   v
Manifest List
   |
   | Skip irrelevant manifests
   v
Manifest Files
   |
   | Skip irrelevant data files
   v
Parquet Files
   |
   | Skip irrelevant row groups
   v
Read required columns and rows
```

注意：这三层是逻辑上的裁剪层次，实际执行过程取决于 Compute Engine 和具体 Reader 实现。

### **2.5 Metadata Tables**

Iceberg 暴露了多种 Metadata Tables，可以用于运维和性能诊断。

假设表为：

```
catalog.db.orders
```

常用表：

|Metadata Table|用途|
|---|---|
|`orders.snapshots`|查看 Snapshot 历史|
|`orders.history`|查看表的 Snapshot 切换历史|
|`orders.files`|查看 Data Files|
|`orders.manifests`|查看 Manifest|
|`orders.partitions`|查看分区统计|
|`orders.refs`|查看 Branch 和 Tag|

不同 Engine 的 Metadata Table SQL 语法可能有差异，以下以 Spark SQL 常见形式为例。

**1. 查看 Data Files**

```
SELECT
    file_path,
    file_size_in_bytes,
    record_count,
    partition,
    lower_bounds,
    upper_bounds
FROM catalog.db.orders.files;
```

用途：

- 发现 Small Files。
    
- 检查文件分布。
    
- 分析文件统计信息。
    
- 发现不合理的分区布局。
    

**2. 查看 Snapshot**

```
SELECT
    committed_at,
    snapshot_id,
    parent_id,
    operation,
    manifest_list,
    summary
FROM catalog.db.orders.snapshots;
```

用途：

- 检查最近一次写入时间。
    
- 查看是 append、overwrite 还是 delete。
    
- 观察每次提交的数据文件变化。
    

**3. 查看 Manifest**

```
SELECT *
FROM catalog.db.orders.manifests;
```

用途：

- 查看 Manifest 数量。
    
- 分析 Manifest 的文件数量。
    
- 检查 Metadata Planning 是否可能成为瓶颈。
    

**4. 查看 Partition**

```
SELECT *
FROM catalog.db.orders.partitions;
```

用途：

- 检查分区的数据量。
    
- 发现数据倾斜。
    
- 检查不同 Partition Spec 的数据分布。
    

## **2.6 Manifest Optimization**

你记录了：

- More Manifest：写入更快。
    
- Fewer Manifest：读取更快。
    
- Default 8MB per Manifest。
    

这里需要进一步理解。

Manifest 越多，可能意味着：

- Commit 时只需新增少量 Manifest，减少写入工作。
    
- 但 Query Planning 时需要检查更多 Manifest。
    
- Metadata 读取和规划成本可能上升。
    

Manifest 合并后：

- 减少 Manifest 数量。
    
- 改善 Metadata Planning。
    
- 但重写 Manifest 会增加维护成本。
    

注意：8 MB 不是所有 Iceberg 环境固定不变的强制默认值。实际目标大小取决于 Iceberg 版本、Catalog、写入方式和相关配置。

常见维护操作：

```
CALL catalog.system.rewrite_manifests(
    table => 'db.orders'
);
```

## **2.7 Interview Questions**

**Q1. What is the difference between a Manifest List and a Manifest File?**

参考答案：

A Manifest List belongs to a snapshot and contains references to Manifest Files, along with partition-level statistics and file counts.

A Manifest File contains detailed information about individual data and delete files, including their paths, partition values and column-level statistics.

The Manifest List helps eliminate irrelevant manifests, while Manifest Files help eliminate irrelevant data files.

**Q2. How does Iceberg perform file pruning?**

参考答案：

Iceberg uses metadata statistics at multiple levels.

First, it uses partition summaries in the Manifest List to skip irrelevant manifests.

Then it uses partition values and column-level metrics, such as lower and upper bounds, in the Manifest Files to skip irrelevant data files.

Finally, the underlying Parquet reader can use row-group statistics to avoid reading unnecessary data.

**Q3. Why does Iceberg use Avro for Manifest Files instead of Parquet?**

参考答案：

Manifest Files are metadata structures containing file-level records, rather than analytical datasets intended for columnar scanning.

Avro provides a compact row-oriented serialization format that is suitable for storing and evolving these metadata records.

**Q4. Why can too many Manifest Files affect query performance?**

参考答案：

The query engine needs to read and evaluate metadata during query planning.

A large number of small manifests increases metadata scanning, file planning and scheduling overhead.

We can use manifest rewriting to consolidate manifests and improve planning performance.

**Q5. What is the difference between a Snapshot and a Manifest?**

参考答案：

A Snapshot represents the logical state of the table at a particular point in time.

A Manifest is a metadata file containing references to individual data or delete files.

A Snapshot consists of a collection of manifests, and multiple snapshots may reuse the same manifests and data files.

# **Part 3. ACID Transactions & Concurrency Control**

这是生产环境设计和 Senior Data Engineer 面试经常深入追问的部分。

## **3.1 How Iceberg Writes Data**

你的笔记中写的是：

```
Read pointer
    |
Write data files
    |
Write metadata
    |
Atomic swap
    |
Commit complete
```

这是正确的总体思想。

更完整的过程：

[Understanding Apache Iceberg’s Consistency Model Part 2 — Jack Vanlightly](https://images.openai.com/static-rsc-4/zzeBYc4pDL1BZbTNAO2YMTqZ00uRZv1PlpbMIV1Y3I1uYRd7gF6P_CbTIU89PGwKeDKN9iRHOxxsj-eydVgYFl2UwZ59LwkrSkAaVl3sXMimvsT6ADyjULJrjGq0UaaR5Psoa8lSny3WcIt_KSUDVBuvKMDlWfrWxhz-CPBRdd8?purpose=inline)

[jack-vanlightly.com](https://jack-vanlightly.com/analyses/2024/8/5/apache-icebergs-consistency-model-part-2?utm_source=chatgpt.com)

1. Writer 从 Catalog 读取当前 Metadata Location。
    
2. 读取当前 Metadata 和 Snapshot。
    
3. Spark 生成新的 Data Files。
    
4. 生成新的 Manifest Files。
    
5. 生成新的 Manifest List。
    
6. 创建新的 Metadata JSON。
    
7. 通过 Catalog 提交操作更新 Metadata Pointer。
    
8. 如果提交成功，新 Snapshot 对 Reader 可见。
    

如果中途提交失败：

- 已经生成的 Data Files 可能成为 Orphan Files。
    
- 这些文件尚未被新 Snapshot 引用。
    
- 后续可以通过 Orphan File Cleanup 清理。
    

**重要：** 不能因为提交失败就立即删除所有刚生成的文件。需要考虑并发任务和提交重试，避免误删仍在使用的文件。

## **3.2 Atomic Commit**

Iceberg 不会通过逐个修改 Parquet 文件来完成事务。

而是先创建一套新的 Metadata，然后原子地切换 Catalog Pointer。

```
Before commit:

Catalog
   |
   v
metadata-v10.json
   |
   v
Snapshot A


After commit:

Catalog
   |
   v
metadata-v11.json
   |
   v
Snapshot B
```

因此读者不会看到一半完成的数据提交。

读者只会读取一个有效的 Snapshot。

注意：Atomic Commit 的底层实现取决于 Catalog。

例如：

- File-system-based Catalog：可以使用原子文件操作。
    
- Metastore Catalog：可以使用条件更新。
    
- REST Catalog：通过 Commit API 和 Requirements 实现条件提交。
    

不能认为所有 Catalog 都使用完全相同的底层 CAS 实现。

## **3.3 Optimistic Concurrency Control (OCC)**

Iceberg 主要采用 Optimistic Concurrency Control。

核心思想：

**允许多个 Writer 并行工作，在 Commit 时检查是否发生冲突。**

例如：

```
Writer A                 Writer B
   |                         |
Read Snapshot 100        Read Snapshot 100
   |                         |
Write file A             Write file B
   |                         |
Prepare metadata A       Prepare metadata B
   |                         |
Commit A                 Commit B
   |                         |
Success                  Conflict / Retry
```

假设 A 先提交：

```
Current Snapshot = 101
```

B 仍然尝试基于 Snapshot 100 提交。

Catalog 会检查当前 Metadata 是否仍符合 B 的提交前提。

如果不符合，B 的提交就不能直接覆盖 A 的结果。

这就是 CAS 的思想。

## **3.4 CAS — Compare And Swap**

CAS = Compare-And-Swap。

假设：

```
Expected pointer = metadata-v10.json
New pointer      = metadata-v11.json
```

执行：

```
If current pointer == metadata-v10.json:
    update to metadata-v11.json
Else:
    reject commit
```

这样可以防止两个 Writer 同时覆盖彼此的 Metadata。

### **CAS Failure vs Data Conflict**

这是一个很重要的面试区别。

|Situation|Meaning|Solution|
|---|---|---|
|CAS Failure|Catalog Pointer 已经被其他 Writer 更新|Refresh Metadata，重新尝试提交|
|Validation Conflict|当前数据状态不再满足操作条件|可能需要重新执行整个操作|
|Commit Success|Metadata 更新成功|新 Snapshot 对 Reader 可见|

例如：

Writer A 和 Writer B 同时 Append 不同的数据文件。

A 先提交后，B 通常可以刷新 Metadata 并重试，将自己的文件加入新的 Snapshot。

但如果 A 删除了 B 正在基于旧文件进行修改的记录，B 可能发生真正的数据冲突。

因此：

**CAS Failure 不等于 Data Conflict。**

## **3.5 REST Catalog Commit Requirements**

REST Catalog 的 Commit API 可以带上：

- Requirements：提交必须满足的前提条件。
    
- Updates：希望执行的 Metadata 更新。
    

例如：

```
{
  "requirements": [
    {
      "type": "assert-current-snapshot-id",
      "snapshot-id": 12345
    }
  ],
  "updates": [
    {
      "action": "set-snapshot",
      "snapshot": {}
    }
  ]
}
```

含义：

只有当当前 Snapshot 仍然是 12345，才允许提交这个更新。

如果条件不满足，Catalog 拒绝提交。

这里补充一个概念：REST Catalog 不只是一个 HTTP 接口，它还承担了跨引擎协调 Metadata Commit 的职责。

## **3.6 Interview Questions**

**Q1. How does Iceberg support concurrent writes?**

参考答案：

Iceberg uses optimistic concurrency control.

Multiple writers can read the same table version and prepare their data files independently.

During commit, each writer validates that the table metadata still satisfies its requirements.

The catalog performs an atomic metadata update. If the commit fails due to a concurrent update, the writer may refresh the metadata and retry, depending on the type of conflict.

**Q2. What happens if two Spark jobs write to the same Iceberg table simultaneously?**

参考答案：

Both jobs can prepare their data files concurrently.

However, they cannot blindly overwrite each other's metadata.

The catalog ensures that only a valid metadata update is committed.

If one job commits first, the other job may need to refresh its table metadata and retry. A genuine data conflict may require re-executing the operation.

**Q3. Does Iceberg lock the entire table during a write?**

参考答案：

No. Iceberg generally uses optimistic concurrency control rather than holding a long-running table lock.

The actual atomic commit mechanism depends on the catalog implementation.

This allows concurrent writers to prepare data in parallel and limits coordination to the commit stage.

**Q4. What happens to files if a transaction fails?**

参考答案：

Files written before a failed commit may become orphan files because they are not referenced by a committed snapshot.

They should not be deleted immediately because there may be in-flight operations or retries.

A scheduled orphan-file cleanup process can remove files that are safely outside the retention threshold.

**Q5. Can two writers append data simultaneously without losing data?**

参考答案：

Yes, Iceberg is designed to support concurrent appends.

The writers use optimistic concurrency control. If one writer commits first, another writer can refresh the latest metadata and retry its append.

However, concurrent operations that modify or delete overlapping data may require additional conflict validation.

# **Part 4. Iceberg Versions & Delete Files**

## **4.1 Iceberg V1 vs V2 vs V3**

你原来记录的 V1 和 V2 基本方向正确，但有几个地方需要更新。

截至目前，Apache Iceberg 的正式规范已经包含 V1、V2 和 V3；V4 仍在开发中。具体引擎对各版本功能的支持不一定同步。

Apache Iceberg™+1

|Feature|V1|V2|V3|
|---|---|---|---|
|Append|Yes|Yes|Yes|
|Schema Evolution|Yes|Yes|Yes|
|Partition Evolution|Yes|Yes|Yes|
|Position Delete|No|Yes|Yes|
|Equality Delete|No|Yes|Yes|
|Row-level Deletes|No|Yes|Yes|
|Row Lineage|No|No|Yes|
|Deletion Vectors|No|No|V3 adds Puffin-based deletion-vector support|

V1 主要面向传统分析型数据表。

V2 引入 Delete Files，使得 Iceberg 可以通过额外的删除记录表达行级修改，而不必总是重写原始 Data File。

V3 进一步扩展了 Row Lineage、Deletion Vectors 等能力。

注意：V2 不代表所有 UPDATE、DELETE 都必然只写 Delete Files。实际采用 Copy-on-Write 还是 Merge-on-Read，还取决于操作、引擎及表配置。

## **4.2 Position Delete**

Position Delete 通过：

- Data File Path
    
- Row Position
    

来确定要删除的行。

例如：

```
Data File: file1.parquet

Row 0: id=101
Row 1: id=102
Row 2: id=103
Row 3: id=104
```

想删除：

```
id = 103
```

生成 Position Delete：

```
file_path: file1.parquet
position: 2
```

读取时，Engine 根据文件路径和行位置过滤掉该行。

优点：

- 删除条件表达精确。
    
- 不需要保存整行数据。
    
- 已经知道目标文件和行位置时比较高效。
    

缺点：

- 需要维护文件路径和行位置。
    
- 文件重写后需要同步处理对应的 Delete Files。
    
- 读取时需要应用删除信息。
    

## **4.3 Equality Delete**

Equality Delete 通过指定列的值匹配需要删除的记录。

例如：

```
Delete:
transaction_id = T100
```

Delete File 保存：

```
transaction_id
----------------
T100
```

读取时，Engine 根据 Equality Fields 匹配原始数据中的记录。

优点：

- 不需要提前知道目标数据文件。
    
- 适合 CDC 场景。
    
- 可以根据业务主键表示删除操作。
    

缺点：

- Reader 需要匹配 Equality Delete 和 Data Files。
    
- 可能增加读取和计算成本。
    
- Delete Files 积累过多会影响查询性能。
    

### **Position Delete vs Equality Delete**

|Comparison|Position Delete|Equality Delete|
|---|---|---|
|Delete condition|File path + Row position|Column values|
|Needs row location|Yes|No|
|CDC suitability|Less direct|Good|
|Reader overhead|Requires position filtering|Requires equality matching|
|Typical use|Engine knows exact file and row|Key-based CDC|

不要简单记成 Position Delete 一定是 Read Cheap、Write Expensive，Equality Delete 一定相反。实际开销受到文件布局、索引、数据分布、Reader 实现和 Delete File 大小影响。

## **4.4 Copy-on-Write vs Merge-on-Read**

这是比单纯背 Delete Files 更重要的知识。

[Deep Dive into Apache Iceberg Architecture: The Three Layers That Power Your Lakehouse | by Vedprakash | Snowflake Builders Blog: Data Engineers, App Developers, AI, & Data Science | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/bfkejxTJW4FO99YD54rADdF805nZ-RIH4q-8G9GaB0qLw0kbJ1oteNYuvzyS89GFJ0r6vYER4_D-81ANXk34F9jkZvngPg2fHfvZ1Q0C7RaEDIXFY8w17liQwyjkirHHVBePGv9zaWF_rFMfWTpvaaGUUqLTkGnLy_v9RWkybaQ?purpose=inline)

**Copy-on-Write (CoW)**

重写受影响的 Data Files，读取时不需要额外应用对应的新 Delete Files。

[Iceberg CDC: Stream a Little Dream of Me | by Anton Borisov | fresha-data-engineering | Medium](https://images.openai.com/static-rsc-4/ncYA0iV5r1TL9ToGO7dZR3Nn3TeFvsSzd73RnmS_g2Y0oEhHkg3fB8SZ9Qo0KlN9wD9KOdHZM8QdnCSQuqED9J85mv5YjonuPBddION2LSrn-eU_Lre1KPDwr9YrwX9Uc42irXJzJdMmw27SdmuEYux9upOFmWGYdB80Ky4V-GQ?purpose=inline)

**Merge-on-Read (MoR)**

写入 Delete Files，读取时由 Reader 应用删除信息。

|Comparison|CoW|MoR|
|---|---|---|
|Write|More rewriting|Usually less rewriting|
|Read|Simpler|More merge/filter work|
|Delete Files|Generally not needed for the operation|Can accumulate|
|Best suited|Read-heavy|Write-heavy|
|Compaction|Data file rewrite|Data + Delete File maintenance|

例如：

一个 1 GB 的 Parquet 文件有 1000 万行，你需要更新其中 100 行。

CoW：

1. 读取原文件。
    
2. 应用更新。
    
3. 写出新的 Parquet 文件。
    
4. Snapshot 指向新文件。
    

MoR：

1. 保留原始 Data File。
    
2. 写入 Delete File。
    
3. 写入更新后的数据。
    
4. Reader 读取时应用 Delete File。
    

实际 Spark 配置示例：

```
ALTER TABLE catalog.db.orders SET TBLPROPERTIES (
    'write.delete.mode' = 'merge-on-read',
    'write.update.mode' = 'merge-on-read',
    'write.merge.mode' = 'merge-on-read'
);
```

以上是 Iceberg Spark 中常见的配置形式，具体可用性和默认值需要核对所用 Iceberg 版本。

## **4.5 Interview Questions**

**Q1. What is the difference between Iceberg V1 and V2?**

参考答案：

V1 supports analytical tables with immutable data files and metadata-based snapshots.

V2 introduces row-level delete files, including position deletes and equality deletes, allowing engines to perform row-level modifications without always rewriting complete data files.

**Q2. What is the difference between Copy-on-Write and Merge-on-Read?**

参考答案：

Copy-on-Write rewrites affected data files during updates or deletes. It increases write amplification but usually provides simpler reads.

Merge-on-Read writes delete files and new data files without immediately rewriting all affected original files. It reduces write amplification but increases read complexity.

**Q3. When would you use Equality Deletes instead of Position Deletes?**

参考答案：

Equality Deletes are useful when changes are expressed using business keys, such as CDC events containing a transaction ID.

Position Deletes are useful when the engine already knows the exact data file and row position that needs to be removed.

**Q4. Does Iceberg V2 always use Merge-on-Read?**

参考答案：

No. Iceberg V2 supports delete files, but the table can still use Copy-on-Write for row-level operations.

The write mode depends on table properties and engine support.

**Q5. What happens when too many Delete Files accumulate?**

参考答案：

Readers need to apply more delete information when scanning the table, which can increase query overhead.

We can use data file rewriting and delete-file compaction to consolidate the data and reduce the number of outstanding delete files.

# **Part 5. Schema Evolution & Partition Evolution**

这是 Iceberg 相比传统 Hive-style partitioned tables 的核心优势之一。

## **5.1 Schema Evolution**

Schema Evolution 是指在不重写全部历史数据文件的情况下，修改表结构。

支持：

- Add Column
    
- Drop Column
    
- Rename Column
    
- Reorder Column
    
- Safe Type Promotion
    
- Nested Schema Evolution
    

例如：

```
CREATE TABLE orders (
    order_id BIGINT,
    amount DECIMAL(10,2)
) USING iceberg;
```

**Add Column**

```
ALTER TABLE orders
ADD COLUMN region STRING;
```

**Rename Column**

```
ALTER TABLE orders
RENAME COLUMN amount TO revenue;
```

**Drop Column**

```
ALTER TABLE orders
DROP COLUMN region;
```

**Type Promotion**

```
ALTER TABLE orders
ALTER COLUMN amount TYPE DECIMAL(18,2);
```

具体 SQL 语法取决于 Engine。

### **5.2 为什么 Column ID 很重要？**

这是一个非常经典的面试题。

Iceberg 不单纯依靠 Column Name 识别字段，而是为每个 Column 分配稳定的 Field ID。

例如：

原始 Schema：

```
Field ID 1 -> order_id
Field ID 2 -> amount
Field ID 3 -> country
```

重命名后：

```
Field ID 1 -> order_id
Field ID 2 -> revenue
Field ID 3 -> country
```

注意：

```
amount -> revenue
```

Field ID 仍然是 2。

因此 Iceberg 知道原来的 Parquet 数据中 ID 为 2 的字段，现在对应 `revenue`。

这样可以避免因为字段重命名而错误读取历史数据。

**重要：** 你记录的“Parquet 存的是 Column ID，不是 Column Name”需要稍微修正。Iceberg 通过 Field ID 维护 Schema 与底层文件字段的对应关系，Parquet 文件本身仍有字段 Schema；Iceberg Reader 根据 Field ID 及必要的 Field ID 映射来正确解析数据。

### **5.3 Type Promotion**

Iceberg 支持安全的类型提升，但不代表任意类型转换都可以。

典型的安全提升：

|From|To|
|---|---|
|INT|LONG|
|FLOAT|DOUBLE|
|DECIMAL(P,S)|DECIMAL(P',S)，P' 更大|
|DATE|TIMESTAMP（需要符合相应类型规则）|

不能简单认为：

```
LONG -> INT
DOUBLE -> FLOAT
```

这些降低精度的转换一定安全。

## **5.4 Partition Evolution**

这是 Iceberg 很有竞争力的功能。

传统 Hive Partitioning：

```
orders/
    year=2025/
        month=01/
        month=02/
    year=2026/
        month=01/
```

如果想把 Month Partition 改成 Day Partition，传统系统通常需要重写历史数据或同时维护不同的物理布局。

Iceberg 的设计不同。

它使用 Partition Spec 来管理分区规则。

例如：

旧规则：

```
spec-id = 0

partition by:
    country
```

新规则：

```
spec-id = 1

partition by:
    days(event_time)
```

数据结构：

```
Iceberg Table
    |
    +---- Old Data Files
    |       |
    |       +-- spec-id = 0
    |
    +---- New Data Files
            |
            +-- spec-id = 1
```

旧文件不需要立即重写，新文件使用新 Partition Spec。

查询时，Iceberg 会根据不同 Spec 分别推导过滤条件并执行 File Pruning。

GitHub+1

这就是 Partition Evolution。

### **5.5 Hidden Partitioning**

Iceberg 的另一个重要概念是 Hidden Partitioning。

传统方式：

```
SELECT *
FROM orders
WHERE year = 2026
  AND month = 10;
```

必须知道物理分区字段。

Iceberg：

```
SELECT *
FROM orders
WHERE event_time >= TIMESTAMP '2026-10-01 00:00:00'
  AND event_time < TIMESTAMP '2026-11-01 00:00:00';
```

Iceberg 可以根据 Partition Transform 自动推导相关分区。

业务查询不需要直接引用 Partition Columns。

### **5.6 Partition Transforms**

|Transform|Example|Purpose|
|---|---|---|
|Identity|`identity(country)`|直接按原始值分区|
|Year|`years(ts)`|按年份分区|
|Month|`months(ts)`|按月份分区|
|Day|`days(ts)`|按日期分区|
|Hour|`hours(ts)`|按小时分区|
|Bucket|`bucket(16, user_id)`|Hash 分桶|
|Truncate|`truncate(8, sku)`|截断字符串或数值|

示例：

```
CREATE TABLE orders (
    order_id BIGINT,
    user_id BIGINT,
    sku STRING,
    event_time TIMESTAMP,
    country STRING
)
USING iceberg
PARTITIONED BY (
    days(event_time),
    bucket(16, user_id)
);
```

### **Bucket**

Bucket 根据 Hash Function 将数据分配到固定数量的 Bucket。

例如：

```
bucket(16, user_id)
```

无论有多少个不同的 user_id，都会被映射到 16 个 Bucket。

适合：

- 高基数 ID。
    
- 避免每个用户一个分区。
    
- 在合理场景下减少分区数量。
    

### **Truncate**

例如：

```
truncate(8, sku)
```

字符串：

```
ABCDEFGHIJ -> ABCDEFGH
```

数值型 truncate 则按照指定宽度进行截断分组。

适合：

- 高基数字符串。
    
- 不需要每个完整值单独成为分区的情况。
    

### **Partition Design**

你记录的：

```
Target 1GB ~ 100GB per partition
```

不能作为 Iceberg 的固定最佳实践。

Partition 大小应该根据：

- 总数据量。
    
- Query Pattern。
    
- 文件大小。
    
- 并发度。
    
- 数据分布。
    
- 数据写入频率。
    

共同决定。

实际中经常优先选择较粗粒度的时间分区，再结合 Bucket 或文件排序优化，而不是为每个业务 ID 建立一个 Partition。

## **5.7 Partition Evolution SQL**

```
ALTER TABLE orders
ADD PARTITION FIELD days(order_date);
```

```
ALTER TABLE orders
DROP PARTITION FIELD months(order_date);
```

检查不同 Partition Spec 的文件：

```
SELECT
    spec_id,
    COUNT(*) AS file_count
FROM orders.files
GROUP BY spec_id;
```

`spec_id` 可以帮助判断历史文件和新文件分别使用什么 Partition Spec。

## **5.8 Interview Questions**

**Q1. How does Iceberg support schema evolution without rewriting historical Parquet files?**

参考答案：

Iceberg assigns stable field IDs to columns.

When a column is renamed, its field ID remains unchanged, allowing readers to map the existing data to the new column name.

Adding or dropping columns can also be handled through metadata changes without rewriting all historical data files.

**Q2. Why are field IDs important in Iceberg?**

参考答案：

Field IDs provide stable column identity independently of column names or positions.

This prevents incorrect column mapping when columns are renamed or reordered and supports backward-compatible schema evolution.

**Q3. What is Partition Evolution?**

参考答案：

Partition Evolution allows an Iceberg table to change its partitioning strategy without immediately rewriting existing data files.

Old files retain their original partition specification, while new files use the updated specification.

Iceberg tracks multiple partition specifications and plans queries against them independently.

**Q4. What is Hidden Partitioning?**

参考答案：

Hidden Partitioning means users query the original table columns instead of manually referencing physical partition columns.

Iceberg uses partition transforms and metadata to derive the relevant partitions automatically.

**Q5. How would you partition a table containing billions of events?**

参考答案：

I would first analyze the common query predicates, data volume and ingestion pattern.

For example, I might use daily partitioning on the event timestamp and bucket a high-cardinality identifier if it benefits the workload.

I would avoid high-cardinality identity partitioning because it can create too many small partitions and files.

I would also evaluate file sizes, partition skew and query pruning after deployment.

# **Part 6. Sorting, Z-Order & Data Layout**

这里需要特别区分三个概念：

- Partitioning：决定数据属于哪个逻辑分区。
    
- Sorting：控制数据文件内部的物理排序。
    
- Z-Ordering：一种多维数据布局优化方式。
    

## **6.1 Sort Order**

例如：

```
ALTER TABLE orders
WRITE ORDERED BY (order_date, customer_id);
```

意味着未来符合该 Sort Order 的写入可以按照指定顺序组织数据。

假设：

```
order_date ASC
customer_id ASC
```

数据会优先按照日期排序，同一天内再按照 customer_id 排序。

优势：

- 同一列相近的值可能集中在相近文件。
    
- Lower Bounds 和 Upper Bounds 更有价值。
    
- 提高 File Pruning 效率。
    

注意：修改 Sort Order 不会自动对所有历史数据重新排序。历史数据需要通过 Rewrite Data Files 进行重写。

## **6.2 Z-Order**

Z-Order 的目的是优化多个列的多维数据局部性。

例如：

```
SELECT *
FROM orders
WHERE customer_id = 100
  AND product_id = 200;
```

如果经常同时过滤：

- customer_id
    
- product_id
    

Z-Order 可以让多个字段在数据布局上获得更好的局部性。

[Introduction to Z Orders in Delta Lake](https://images.openai.com/static-rsc-4/5Zi8NStvDbAiwWUM-Rr9YMzO3IJp-9G7inqL5m-skkPB31fbB3V6AV-GmahWXp3n07sUJnLzNUa5uksKEratZLNQ9joe-bP_Bl04r9l1jrbAO-Zg5wDCgcKVNYRtIMx8M4hGVWKmobAMWnKePQVhGc-tBe_wSMkPBPkLwo_oAew?purpose=inline)

[azureguru.net](https://www.azureguru.net/z-order-in-delta-lake-part-1?utm_source=chatgpt.com)

与普通 Sort Order 的区别：

|Comparison|Sort Order|Z-Order|
|---|---|---|
|Ordering|Lexicographic ordering|Multidimensional locality|
|Columns|有明确的先后顺序|多维空间映射|
|Best for|常见过滤列有明确优先顺序|多列过滤组合|
|Complexity|通常较低|通常较高|
|Implementation|Iceberg Sort Order|Engine/维护实现相关|

**重要修正：** Z-Order 不是 Apache Iceberg 核心规范中与 Sort Order 完全等价的原生排序定义。具体支持方式取决于 Spark 扩展、Databricks 或其他 Engine 的实现。不要将 Delta Lake 的 ZORDER BY 语法直接当成通用 Iceberg SQL。

另外，不存在所有场景通用的“提升 30% 就必须 Z-Order”的标准。需要通过实际扫描文件数、读取字节数和查询耗时进行 Benchmark。

## **6.3 V-Order**

V-Order 是一种 Parquet 文件写入优化，常见于 Microsoft Fabric 生态。

它主要优化 Parquet 的物理布局和读取效率。

不要将它理解成 Iceberg 原生的排序或维护机制。

|Technique|Main Purpose|
|---|---|
|Partitioning|减少需要访问的分区|
|Sort Order|提高数据局部性和文件裁剪|
|Z-Order|多列数据局部性优化|
|V-Order|Parquet 写入及读取布局优化|

## **6.4 Interview Questions**

**Q1. What is the difference between partitioning and sorting?**

参考答案：

Partitioning divides a table into logical groups based on partition transforms.

Sorting controls the physical order of records within the written data files.

Partitioning helps eliminate entire groups of files, while sorting can improve file-level and row-group-level pruning.

**Q2. What is the difference between Sort Order and Z-Order?**

参考答案：

Sort Order uses lexicographical ordering, where columns have a defined priority.

Z-Order uses multidimensional space-filling curves to improve locality across multiple columns.

I would choose based on the actual filter patterns and benchmark the resulting file pruning.

**Q3. Does changing a table's sort order reorganize historical data?**

参考答案：

No. Changing the sort order affects future writes. Existing data files need to be rewritten using a suitable rewrite operation if we want to reorganize historical data.

**Q4. Why can sorting improve query performance?**

参考答案：

Sorting similar values close together can produce tighter minimum and maximum statistics in data files and Parquet row groups.

This helps the query engine skip files and row groups that cannot contain the requested values.

# **Part 7. Catalog & REST Architecture**

这是 Open Lakehouse 的架构重点。

## **7.1 What is a Catalog?**

Catalog 负责管理：

- Namespace。
    
- Table Name。
    
- Metadata Location。
    
- Table Registration。
    
- Atomic Commit。
    
- Permissions（取决于实现）。
    

例如：

```
Catalog
   |
   +-- database_1
   |      |
   |      +-- orders
   |      +-- customers
   |
   +-- database_2
          |
          +-- transactions
```

一个重要概念：

**Catalog 并不负责存储所有 Parquet 数据。**

它主要管理表的注册信息和当前 Metadata Location。

## **7.2 REST Catalog**

REST Catalog 定义了跨 Engine 访问 Catalog 的标准 API。

例如：

```
Spark
  |
  v
REST Catalog API
  |
  v
Catalog Service
  |
  v
Metadata Location
  |
  v
S3 / ADLS / GCS
```

不同 Engine 可以通过同一个 REST Catalog 访问同一张 Iceberg Table。

常见 API 资源：

|Resource|Purpose|
|---|---|
|Namespaces|创建和管理 Namespace|
|Tables|创建、读取、删除、重命名表|
|Commits|提交 Metadata 更新|
|Config|获取 Catalog 配置|
|OAuth / Credentials|认证及凭据相关能力，视实现而定|

你笔记中的 REST API 示例：

```
GET    /v1/namespaces
POST   /v1/namespaces
GET    /v1/namespaces/{namespace}
DELETE /v1/namespaces/{namespace}
```

表操作通常涉及：

```
Load Table
Create Table
Drop Table
Rename Table
Commit Table
```

注意：Namespace 和 Table API 的具体路径、HTTP 方法和请求内容应以 REST Catalog 规范为准，不建议只背 URL。

## **7.3 Apache Polaris**

[Integrating Apache Polaris with PuppyGraph for Real-time Graph Analysis | Apache Polaris](https://images.openai.com/static-rsc-4/du2HjcicRNkpn86TWD4CGlGMorPe52wDjAMfB0tMTgi2m41rSlS60d9Cns-Oxu1oiRDI2TVQqHg0TrD0QtMxVD8aTbJWYqfV6jDQOLgQ9QttR_ubJb7gnDL1etfMSmZs0Q_PneqyszWxvWmDmzjpXrtONSfl0-EitxwVFpoFLkU?purpose=inline)

**Apache Polaris**

Open-source Iceberg REST Catalog implementation

[Official website](https://polaris.apache.org/?utm_source=chatgpt.com)

你笔记中的理解基本正确，但需要区分：

- Iceberg REST Catalog：API 协议。
    
- Apache Polaris：实现该协议的 Catalog 服务。
    

Polaris 提供集中式 Catalog 管理、访问控制和多引擎协作能力。

它解决的问题是：

不同 Engine 不应该各自维护一套互不协调的 Iceberg Metadata Pointer。

## **7.4 Unity Catalog**

[Part 4 : Data Governance and Security in Unity Catalog | by Amartyagunjan | Medium](https://images.openai.com/static-rsc-4/4JL5vevG3Mc3Gsn3yCekn6K_GjwW0tSUzr62d4x7HKRPOPVT3Tz66R5jH676e4Y5uEUQp7f2SjVeSLHXO-klyXez4OkzsCFb7W9hi99TxiLKeaGPhgTeN1QPkBfEjJNJ_ZrUX_mvBhJVgI47GfJgFCxFVN-WHEKqATouK2r2e0U?purpose=inline)

**Unity Catalog**

Databricks data governance and catalog platform

[Official website](https://www.databricks.com/product/unity-catalog?utm_source=chatgpt.com)

Unity Catalog 是 Databricks 的数据治理和 Catalog 平台。

它可以管理：

- Tables。
    
- Volumes。
    
- Models。
    
- Functions。
    
- Permissions。
    
- Lineage。
    

另外，你记录的 Unity Catalog OSS 也值得了解：

它是开放生态中的 Unity Catalog 实现，支持 Iceberg REST API 相关的互操作场景。

不要把 Databricks 托管的 Unity Catalog 和 Unity Catalog OSS 当成完全相同的部署形态。

## **7.5 Authentication Models**

你记录了三种认证方式。

**1. Federated Identity / User Pass-through**

用户自己的身份被传递给 Catalog 或相关服务。

优点：

- 可以按用户授权。
    
- 审计信息可以关联实际用户。
    
- 不同用户可以有不同的访问权限。
    

**2. Service Principal**

Compute Engine 使用自己的服务身份访问 Catalog。

例如：

```
Spark Job
   |
   | Service Principal Token
   v
Catalog
   |
   | Check permissions
   v
Storage
```

优点：

- 适合自动化 ETL。
    
- 不依赖某个具体员工的账号。
    
- 可以统一管理服务权限。
    

**3. Per-query Token / Credential**

在查询或访问特定资源时，使用与操作相关的 Token 或临时凭证。

具体形式取决于 Catalog 和 Storage Credential Vending 的实现。

这里需要区分：Catalog Authentication 和 Object Storage Authentication 是两个不同的安全边界。能够访问 Catalog 并不代表一定拥有直接访问 S3/ADLS/GCS 的权限。

## **7.6 Interview Questions**

**Q1. Why do we need a Catalog in an Iceberg architecture?**

参考答案：

A catalog manages table registration, namespaces and the current metadata location.

It also provides the coordination mechanism required for atomic metadata commits.

Without a shared catalog, multiple engines could have inconsistent views of the current table state.

**Q2. What is an Iceberg REST Catalog?**

参考答案：

It is a standardized REST interface that allows different compute engines to interact with an Iceberg catalog.

It supports operations such as loading tables, creating namespaces and committing metadata updates.

It improves interoperability between engines.

**Q3. What is Apache Polaris?**

参考答案：

Apache Polaris is an open-source implementation of an Iceberg REST Catalog.

It provides centralized catalog management and governance capabilities for multiple engines accessing Iceberg tables.

**Q4. What is the difference between a Catalog and Object Storage?**

参考答案：

The catalog manages table metadata locations and coordinates metadata commits.

Object storage holds the actual Parquet data files and Iceberg metadata files.

The catalog tells the engine where the current table metadata is located; the metadata then describes which data files belong to the table.

**Q5. How would you securely share Iceberg tables between Spark and Trino?**

参考答案：

I would use a shared compatible catalog, such as an Iceberg REST Catalog, and configure both engines to use the same storage location.

I would also configure appropriate authentication, catalog permissions, storage credentials and compatible Iceberg feature support.

# **Part 8. Spark Integration & Write Patterns**

这一部分直接对应日常 Data Engineering 工作：如何使用 PySpark 创建 Iceberg Table、写入数据、执行 Overwrite，以及如何实现生产数据发布。

## **8.1 Configure Spark with Iceberg**

首先需要让 Spark 识别 Iceberg Catalog。

示例：

```
spark.conf.set(    "spark.sql.catalog.my_cat",    "org.apache.iceberg.spark.SparkCatalog")spark.conf.set(    "spark.sql.catalog.my_cat.type",    "rest")spark.conf.set(    "spark.sql.catalog.my_cat.uri",    "https://catalog.example.com")spark.conf.set(    "spark.sql.catalog.my_cat.warehouse",    "s3://my-bucket/warehouse")spark.conf.set(    "spark.sql.catalog.my_cat.token",    "<secret-token>")
```

这里修正你原来的一个配置错误：

```
spark.sql.catalog.uri
```

应该是：

```
spark.sql.catalog.my_cat.uri
```

因为 Catalog 名称是 `my_cat`。

实际配置还需要匹配所使用的 REST Catalog、Spark 和 Iceberg Runtime 版本。

## **8.2 Create Iceberg Table**

```
CREATE NAMESPACE IF NOT EXISTS my_cat.demo;

CREATE TABLE my_cat.demo.orders (
    id BIGINT,
    amount DECIMAL(10,2),
    region STRING
)
USING iceberg
PARTITIONED BY (region);
```

也可以通过 PySpark DataFrame 创建：

```
df.writeTo(    "my_cat.demo.orders").create()
```

## **8.3 DataFrameWriterV2**

这是你笔记中值得重点掌握的 API。

**1. Append**

```
df.writeTo(    "my_cat.demo.orders").append()
```

在现有表中追加数据。

**2. Overwrite**

```
from pyspark.sql.functions import coldf.writeTo(    "my_cat.demo.orders").overwrite(    col("region") == "EU")
```

根据 Predicate 覆盖符合条件的数据。

**3. Overwrite Partitions**

```
df.writeTo(    "my_cat.demo.orders").overwritePartitions()
```

覆盖本次 DataFrame 涉及的分区。

例如：

```
Existing:
EU -> 100 rows
US -> 200 rows
NL -> 300 rows

Incoming DataFrame:
EU -> 50 rows
NL -> 80 rows
```

执行 overwritePartitions 后：

```
EU -> 50 rows
US -> 200 rows
NL -> 80 rows
```

US 分区不会受到影响。

注意：这要求正确理解 Iceberg 的分区语义，并且输入 DataFrame 应包含需要替换分区的完整数据。它不是通用的逐行 Upsert。

**4. Replace**

```
df.writeTo(    "my_cat.demo.orders").replace()
```

Replace 是对表内容进行替换的操作，不等于普通 Append，也不应与 Drop Table 后重新创建混为一谈。

它通常会产生新的数据 Snapshot，并可能改变历史数据引用关系。需要结合具体 API 语义和 Snapshot History 理解。

### **四种操作总结**

|Method|Purpose|
|---|---|
|append()|追加新数据|
|overwrite(condition)|覆盖满足条件的数据|
|overwritePartitions()|覆盖输入数据涉及的分区|
|replace()|替换表内容|

## **8.4 WAP — Write Audit Publish**

WAP 是 Write-Audit-Publish。

它的目的：

**先把数据写入独立 Branch，验证数据正确性，最后再将其发布到 Main Branch。**

这对于生产环境特别有用。

[Medium](https://images.openai.com/static-rsc-4/dj9gMJnT0Bo97S5KXyrSbytxbW8w3X6SFCqw0WmJP4zkpSSUXpoYCyvIu0-cog3pa7MnTtjZM2A5Tc7VDtMKFGQpr-rOuq2ZJ7u9eWNX6q41eKp0rGfNDiTRUc87vMFDcM_lcyDiD8GMA1m1KePA9VTdedb5pdtMoX94MGqE71Y?purpose=inline)

[medium.com](https://medium.com/%40d.saroha/speeding-up-your-parquet-writes-for-large-files-in-spark-a5999059b888?utm_source=chatgpt.com)

传统 ETL：

```
Spark Job
    |
    v
Production Table
```

如果数据质量检查失败，可能已经影响生产数据。

WAP：

```
Spark Job
    |
    v
WAP Branch
    |
    v
Data Quality Checks
    |
    +---- Failed -> Do not publish
    |
    +---- Passed
             |
             v
       Main Branch
```

### **Step 1. Create Branch**

```
ALTER TABLE my_cat.demo.orders
CREATE BRANCH wap_branch;
```

### **Step 2. Write to Branch**

```
df.writeTo(    "my_cat.demo.orders.branch_wap_branch").append()
```

或者通过 Spark WAP 配置：

```
spark.conf.set(    "spark.wap.branch",    "wap_branch")
```

然后正常执行写入。

### **Step 3. Validate Data**

```
SELECT COUNT(*)
FROM my_cat.demo.orders.branch_wap_branch;
```

检查业务指标：

```
SELECT
    SUM(amount)
FROM my_cat.demo.orders.branch_wap_branch;
```

与生产数据比较：

```
SELECT
    SUM(amount)
FROM my_cat.demo.orders;
```

也可以检查：

- Duplicate Primary Keys。
    
- Null Values。
    
- Data Freshness。
    
- Referential Integrity。
    
- Unexpected Volume Changes。
    

### **Step 4. Publish**

你笔记中的两种方式需要区分。

**Fast Forward：**

```
CALL my_cat.system.fast_forward(
    'demo.orders',
    'main',
    'wap_branch'
);
```

它要求目标 Branch 是源 Branch 的祖先关系，即源 Branch 包含目标 Branch 的提交历史。

不能用它来发布任意两个存在分叉的 Branch。

**Set Current Branch：**

切换当前表的默认 Branch 是另一种操作，但不能将它理解为所有 Catalog 都支持的通用生产发布方法。

实际发布前必须考虑 Branch 的历史关系、并发提交和引擎支持。

## **8.5 Branch vs Tag**

可以将 Iceberg Branch 和 Tag 理解为 Git 的概念。

|Feature|Branch|Tag|
|---|---|---|
|Mutable|Yes|No|
|Can advance to new snapshots|Yes|No|
|Use case|Development、Testing|Release、Audit|
|Retention|Can configure retention|Can configure retention|

例如：

```
ALTER TABLE my_cat.demo.orders
CREATE TAG prod_v1;
```

给指定 Snapshot 创建 Tag：

```
ALTER TABLE my_cat.demo.orders
CREATE TAG prod_v1
AS OF VERSION 125
RETAIN 365 DAYS;
```

查询 Tag：

```
SELECT *
FROM my_cat.demo.orders.tag_prod_v1;
```

删除：

```
ALTER TABLE my_cat.demo.orders
DROP TAG prod_v1;
```

删除 Branch：

```
ALTER TABLE my_cat.demo.orders
DROP BRANCH wap_branch;
```

**实际用途：**

- Branch：测试、开发、WAP、隔离数据发布。
    
- Tag：审计、版本发布、保留重要 Snapshot。
    

## **8.6 Snapshot Summary**

生产环境最好在每次写入时记录 ETL Metadata。

```
df.writeTo("my_cat.demo.orders") \    .option("snapshot-property.run-id", "abc-123") \    .option("snapshot-property.pipeline", "bronze_etl") \    .append()
```

注意：Spark Iceberg 中常见的写法是 `snapshot-property.*`。你原笔记中的 `snapshot.summary.run-id` 不应直接当成标准通用写法。

记录信息可以帮助：

- 追踪 ETL Run。
    
- 定位失败的 Pipeline。
    
- 审计某次数据发布。
    
- 关联 Airflow / Databricks Job Run ID。
    

## **8.7 Interview Questions**

**Q1. What is the difference between append and overwritePartitions in Iceberg?**

参考答案：

Append adds new records without replacing existing partitions.

OverwritePartitions replaces the contents of partitions represented in the incoming DataFrame.

OverwritePartitions is useful for partition-level batch refreshes, while append is suitable for incremental ingestion.

**Q2. How would you safely publish data into a production Iceberg table?**

参考答案：

I would use a staging or WAP branch.

First, I would write the new data into the branch, then perform data quality checks such as row counts, duplicate detection and business-level validations.

Only after validation succeeds would I publish the branch to the production branch.

**Q3. What is the difference between an Iceberg Branch and a Tag?**

参考答案：

A branch is a mutable reference that can advance as new snapshots are committed.

A tag is an immutable reference to a specific snapshot.

Branches are useful for development and testing, while tags are useful for releases and audit checkpoints.

**Q4. How would you implement idempotent batch ingestion with Iceberg?**

参考答案：

I would identify a stable business key or ingestion batch identifier.

Depending on the workload, I could use MERGE INTO for key-based upserts, or overwrite a well-defined partition for complete partition refreshes.

I would also track batch IDs and validate that retries cannot introduce duplicate records.

# **Part 9. Streaming & CDC**

这是一个非常重要的实际项目场景。

你原笔记中的：

```
PostgreSQL
    |
Debezium
    |
Kafka
    |
Iceberg
```

是标准的 CDC + Lakehouse 架构。

## **9.1 What is CDC?**

CDC = Change Data Capture。

它的目标是捕获数据库中发生的变化，而不是每次都读取整个数据库。

典型变化：

|Operation|Meaning|
|---|---|
|INSERT|新增记录|
|UPDATE|更新记录|
|DELETE|删除记录|

例如：

原始 PostgreSQL 表：

```
id | name | amount
1  | A    | 100
2  | B    | 200
```

发生：

```
UPDATE orders
SET amount = 300
WHERE id = 1;
```

CDC 捕获：

```
{
  "op": "u",
  "before": {
    "id": 1,
    "amount": 100
  },
  "after": {
    "id": 1,
    "amount": 300
  }
}
```

目标 Iceberg 表只需要处理变化，而不需要重新扫描整个 PostgreSQL 表。

## **9.2 PostgreSQL WAL**

[Day 38: Change Data Capture with Debezium - by sysdai](https://images.openai.com/static-rsc-4/AVMomeDSnDm7yCvvnGKf3xEkKWscomxOz58PfMjDpFVgVCwGWf_TmXtwU_d8N4oa9OCl7IBaCeiUR5NpGi_-EcSjQtvyHags3v68Y61PiIyvCa_ZJ9LCbH4biAMx6szm-GW4VheD4KEXMWfjht_PohlXx0Soi9gvuTezWE0ZZpI?purpose=inline)

[handsonkafka.substack.com](https://handsonkafka.substack.com/p/day-38-change-data-capture-with-debezium?utm_source=chatgpt.com)

PostgreSQL 使用：

**WAL — Write-Ahead Log**

WAL 记录数据库的变更。

Debezium 通过 Logical Decoding 将数据库变更解析为 CDC Events。

典型配置：

```
ALTER SYSTEM SET wal_level = 'logical';

ALTER SYSTEM SET max_replication_slots = 10;

ALTER SYSTEM SET max_wal_senders = 10;
```

然后创建 Publication：

```
CREATE PUBLICATION debezium_pub
FOR ALL TABLES;
```

Replication Slot 通常由 Debezium Connector 管理创建。

你笔记中的：

```
SELECT pg_create_logical_replication_slot(
    'debezium',
    'pgoutput'
);
```

是手动创建 Logical Replication Slot 的例子。

注意：实际使用 Debezium 时，通常让 Connector 根据配置创建和管理 Slot，不应同时随意手动创建重复 Slot。

另外，Replication Slot 会保留尚未消费的 WAL，Connector 长时间停止可能导致磁盘占用增长。

## **9.3 End-to-end CDC Architecture**

[Debezium Transactions Explained: Insert, Delete & Update in a Modern Data Lake | by Marcelo Vicentim | Medium](https://images.openai.com/static-rsc-4/iDg81JbdnyX33OHy9rWfY1DDGYWlIpCxMafKnibWAWZTjtSFBGtlfzte17jr7CTpwZIW8zdmGt5BTm7LtHKX9JDtyrEhKD7HYz0SMES-o6oRwt3vvAAHbTqjgzAbC2T26LaVrJ3OZRBJEMliIYBNENiXvZI-aIUz5J6RVBOjHuQ?purpose=inline)

[medium.com](https://medium.com/%40marcelo.vicentim/debezium-transactions-explained-insert-delete-update-in-a-modern-data-lake-557751881e65?utm_source=chatgpt.com)

```
PostgreSQL
    |
    | WAL
    v
Debezium
    |
    | CDC Events
    v
Kafka
    |
    +---- Schema Registry
    |
    v
Spark Structured Streaming
    |
    | Parse / Deduplicate / Transform
    v
Iceberg Bronze
    |
    | MERGE / CDC Processing
    v
Iceberg Silver
    |
    v
Gold
```

### **Schema Registry**

Schema Registry 用来管理 Kafka Message Schema。

例如：

```
Schema V1:
id
name

Schema V2:
id
name
email
```

它可以帮助：

- 管理 Schema Version。
    
- 检查兼容性。
    
- 避免 Producer 和 Consumer 对数据结构理解不一致。
    

但需要区分：

Schema Registry 管理 Kafka Message Schema。

Iceberg Catalog 管理 Table Schema 和 Table Metadata。

它们不是同一个系统。

## **9.4 Spark Streaming to Iceberg**

```
query = (    streaming_df.writeStream    .format("iceberg")    .outputMode("append")    .option(        "checkpointLocation",        "s3://bucket/checkpoints/orders"    )    .toTable("my_cat.demo.orders"))
```

这里：

Checkpoint 记录 Structured Streaming 的处理进度和恢复所需状态。

Iceberg Snapshot 记录 Table 的数据状态。

二者作用不同：

|Component|Responsibility|
|---|---|
|Spark Checkpoint|Streaming progress and recovery|
|Kafka Offset|Kafka consumption position|
|Iceberg Snapshot|Committed table state|
|Catalog|Current metadata pointer|

### **Micro-batch**

假设：

```
Trigger interval = 5 minutes
```

Spark 每隔一段时间提交一批数据。

```
10:00 - Batch 1
10:05 - Batch 2
10:10 - Batch 3
10:15 - Batch 4
```

每个成功提交的 Batch 通常会产生新的 Iceberg Snapshot。

如果每分钟写入一次，可能产生大量小文件和 Snapshot。

因此需要权衡：

- Streaming Latency。
    
- File Size。
    
- Commit Frequency。
    
- Query Performance。
    

注意：Checkpoint 间隔不等于一定要按照同样间隔提交 Snapshot。Trigger、Batch 提交和文件大小需要综合设计。

## **9.5 CDC MERGE**

假设 Bronze 表接收 CDC：

```
id | name | amount | operation | event_time
```

Silver 表保存最新状态。

可以使用：

```
MERGE INTO my_cat.demo.orders AS target
USING latest_changes AS source
ON target.id = source.id

WHEN MATCHED AND source.operation = 'DELETE'
THEN DELETE

WHEN MATCHED
THEN UPDATE SET *

WHEN NOT MATCHED AND source.operation != 'DELETE'
THEN INSERT *;
```

这里需要特别注意：`latest_changes` 必须是符合 MERGE 语义的输入。

例如同一 ID 在一个 Batch 中可能发生：

```
10:01 UPDATE id=1
10:02 UPDATE id=1
10:03 DELETE id=1
```

不能随意将三个事件全部拿来 MERGE。

应该先按照：

```
id + event_time / source offset
```

进行去重和排序，保留正确的最终变化。

如果使用 Debezium，最好结合：

- Source Transaction Metadata。
    
- Log Sequence Number (LSN)。
    
- Event Timestamp。
    
- Kafka Partition / Offset。
    
- Primary Key。
    

来处理事件顺序和重复消息。

## **9.6 CDC 的 Exactly-once 问题**

这是一个真正值得准备的面试问题。

Kafka、Spark 和 Iceberg 各自都有自己的进度及提交机制。

不能简单认为：

```
Kafka + Spark + Iceberg = Exactly Once automatically
```

需要考虑：

1. Kafka Consumer Offset。
    
2. Spark Checkpoint。
    
3. Micro-batch 重试。
    
4. Iceberg Commit。
    
5. Batch ID 去重。
    
6. MERGE 的幂等性。
    

如果 Spark 在 Iceberg Commit 成功后、Checkpoint 更新前失败，就可能重新执行之前的 Batch。

因此必须确保重新执行不会造成重复数据。

可通过：

- Batch ID。
    
- Stable Event ID。
    
- Deduplication。
    
- Idempotent MERGE。
    
- 合理的 Streaming Commit 管理。
    

来实现可靠的数据处理。

## **9.7 Interview Questions**

**Q1. How would you design a CDC pipeline from PostgreSQL to Iceberg?**

参考答案：

I would configure PostgreSQL logical replication and use Debezium to capture changes from the WAL.

The events would be published to Kafka, with Schema Registry managing message schemas.

Spark Structured Streaming would consume the events, validate and deduplicate them, and write them into an Iceberg Bronze table.

A downstream MERGE process would apply inserts, updates and deletes to the Silver table.

I would also implement checkpointing, idempotency and monitoring.

**Q2. What is the difference between WAL and Logical Decoding?**

参考答案：

WAL is PostgreSQL's write-ahead log that records database changes.

Logical Decoding interprets WAL records and exposes logical changes, such as inserts, updates and deletes, in a format that CDC tools like Debezium can consume.

**Q3. Why do we need a Schema Registry in a CDC pipeline?**

参考答案：

It manages the schemas used by Kafka messages and helps maintain compatibility between producers and consumers.

This is important when source database schemas evolve.

However, it is separate from the Iceberg table schema and catalog.

**Q4. How do you handle duplicate CDC events?**

参考答案：

I would use a stable event identifier or source ordering information such as the PostgreSQL LSN.

I would deduplicate events before applying them and use an idempotent MERGE operation.

I would also make sure that a retried Spark micro-batch does not introduce duplicate records.

**Q5. What is the difference between a Spark Checkpoint and an Iceberg Snapshot?**

参考答案：

A Spark Checkpoint stores streaming execution progress and state required for recovery.

An Iceberg Snapshot represents the committed state of the table.

One is used for streaming recovery, while the other is used for data consistency and time travel.

# **Part 10. Query Optimization**

Iceberg 的查询优化可以从三个层面理解：

1. Table-level pruning。
    
2. File-level pruning。
    
3. Parquet-level pruning。
    

另外还需要理解 Spark 的 Catalyst Optimizer、Predicate Pushdown、Projection Pushdown 和 Shuffle。

## **10.1 Predicate Pushdown**

Predicate Pushdown 指将过滤条件尽可能下推到数据源读取阶段。

例如：

```
SELECT *
FROM orders
WHERE country = 'NL';
```

如果过滤条件能够被下推，Reader 可以尽早跳过不符合条件的数据。

优势：

- 减少读取数据量。
    
- 减少网络 IO。
    
- 减少 CPU。
    
- 降低后续 Spark 执行阶段的数据量。
    

## **10.2 Projection Pushdown**

Projection Pushdown 指只读取查询需要的列。

例如：

原表：

```
order_id
customer_id
amount
country
address
phone
created_at
```

查询：

```
SELECT
    order_id,
    amount
FROM orders;
```

只需要读取：

```
order_id
amount
```

而不需要读取所有字段。

这对于 Parquet 特别重要，因为 Parquet 是 Columnar Storage Format。

### **两者区别**

|Comparison|Predicate Pushdown|Projection Pushdown|
|---|---|---|
|Optimization|Rows|Columns|
|SQL|WHERE|SELECT|
|Goal|Reduce scanned rows|Reduce scanned columns|
|Parquet mechanism|Statistics / filtering|Column-level reads|

## **10.3 Partition Pruning**

例如：

```
SELECT *
FROM orders
WHERE order_date = DATE '2026-11-01';
```

如果表按照：

```
PARTITIONED BY (days(order_date))
```

Iceberg 可以根据查询条件确定相关分区。

不需要扫描其他日期的文件。

## **10.4 File-level Pruning**

例如：

```
file1:
amount min = 10
amount max = 100

file2:
amount min = 101
amount max = 200

file3:
amount min = 201
amount max = 300
```

查询：

```
SELECT *
FROM orders
WHERE amount > 250;
```

Iceberg 可以根据 Manifest 中的统计信息跳过：

```
file1
file2
```

但需要注意：统计信息只能证明某个文件不可能符合条件时才能安全跳过。统计信息缺失或不完整时，系统必须采取保守策略。

## **10.5 Row Group Pruning**

Parquet 内部结构：

```
Parquet File
    |
    +---- Row Group 1
    |        |
    |        +-- Column Chunk
    |
    +---- Row Group 2
    |
    +---- Row Group 3
```

每个 Row Group 可以有自己的 Column Statistics。

例如：

```
Row Group 1:
amount = 0 - 100

Row Group 2:
amount = 101 - 200

Row Group 3:
amount = 201 - 300
```

查询：

```
WHERE amount > 250
```

可以跳过前两个 Row Groups。

## **10.6 What Prevents Pushdown?**

你笔记中提到的几类情况值得掌握。

**1. Complex UDF**

```
WHERE custom_function(amount) > 100
```

自定义函数可能无法转换为数据源支持的过滤表达式。

但并不是所有函数都不能下推，取决于具体函数和 Connector。

**2. Derived Columns**

```
WHERE YEAR(created_at) = 2026
```

直接对列应用函数，有时会妨碍有效的分区裁剪。

更推荐：

```
WHERE created_at >= TIMESTAMP '2026-01-01'
  AND created_at < TIMESTAMP '2027-01-01'
```

**3. Cross-row Operations**

```
LAG(amount) OVER (
    PARTITION BY customer_id
    ORDER BY created_at
)
```

这类窗口计算需要考虑其他行的数据关系，不能像普通 WHERE 过滤那样直接全部推到文件扫描阶段。

**4. Aggregation**

```
HAVING SUM(amount) > 1000
```

这是聚合之后的条件，通常需要先完成相关聚合计算。

但部分聚合可以通过数据源的 Aggregate Pushdown 能力进行优化。

## **10.7 EXPLAIN**

这是实际排查 Spark SQL 性能时必会的工具。

```
EXPLAIN FORMATTED
SELECT
    customer_id,
    amount
FROM orders
WHERE country = 'NL'
  AND amount > 100;
```

你需要重点看：

|Plan Field|What to Check|
|---|---|
|PartitionFilters|是否存在分区裁剪|
|PushedFilters|哪些过滤条件下推到 Reader|
|ReadSchema|是否只读取必要列|
|DataFilters|Reader 需要处理的过滤条件|
|RuntimeFilters|是否有运行时过滤|
|Exchange|是否出现 Shuffle|
|BatchScan|是否使用对应 Data Source Scan|

示例：

```
BatchScan orders

PartitionFilters:
    order_date >= 2026-10-01

PushedFilters:
    EqualTo(country,NL)
    GreaterThan(amount,100)

ReadSchema:
    customer_id:bigint
    amount:double
```

解释：

- `PartitionFilters`：有分区过滤条件。
    
- `PushedFilters`：过滤条件被传递给 Data Source。
    
- `ReadSchema`：只需要读取两个字段。
    

**注意：** `PushedFilters` 不代表数据已经被实际跳过，也不代表过滤完全在存储层执行。要进一步结合具体 Reader 和执行指标确认。

`EXPLAIN` 也不能单独证明所有 Manifest/File/Row Group 实际跳过了多少数据。实际效果要结合 Query Profile、Spark UI、输入字节数和文件扫描指标。

### **EXPLAIN 的几种模式**

```
EXPLAIN
SELECT * FROM orders;
```

```
EXPLAIN EXTENDED
SELECT * FROM orders;
```

```
EXPLAIN FORMATTED
SELECT * FROM orders;
```

```
EXPLAIN COST
SELECT * FROM orders;
```

|Mode|Purpose|
|---|---|
|EXPLAIN|查看执行计划|
|EXTENDED|查看解析、分析、优化及物理计划|
|FORMATTED|更详细地展示计划结构|
|COST|查看可用统计信息及成本估算|

## **10.8 Interview Questions**

**Q1. What is the difference between Predicate Pushdown and Projection Pushdown?**

参考答案：

Predicate Pushdown pushes filtering conditions closer to the data source to reduce the number of rows read.

Projection Pushdown ensures that only the required columns are read.

Both reduce I/O, but they optimize different dimensions.

**Q2. How does Iceberg optimize a query with a date filter?**

参考答案：

Iceberg first uses partition metadata to identify relevant partitions.

It then uses Manifest statistics, such as partition values and column bounds, to eliminate irrelevant data files.

Finally, the Parquet reader can use row-group statistics to avoid reading unnecessary row groups.

**Q3. How would you investigate a slow Iceberg query in Spark?**

参考答案：

I would start by examining the physical execution plan using EXPLAIN FORMATTED.

I would check partition filters, pushed filters, read schema and exchanges.

Then I would inspect Spark UI and query metrics to identify excessive data scanning, shuffle, skew, small files or expensive joins.

I would also inspect Iceberg metadata tables to understand the file layout and manifest structure.

**Q4. What is the difference between Partition Pruning and File Pruning?**

参考答案：

Partition Pruning eliminates entire logical partitions based on partition transforms.

File Pruning eliminates individual data files using metadata such as partition values and column-level statistics.

File pruning can be effective even when the table is not partitioned by the filtered column.

**Q5. Why should we avoid applying functions to partition columns in WHERE conditions?**

参考答案：

Applying functions to columns can make it harder for the query optimizer to derive partition predicates.

Using direct range conditions often makes partition pruning more predictable and efficient.

# **Part 11. Maintenance & Performance Optimization**

这是生产环境 Iceberg 最重要的运维模块之一。

即使数据写入正确，如果没有维护，Iceberg 也可能随着时间推移出现：

- Small Files。
    
- Too Many Manifests。
    
- Too Many Snapshots。
    
- Orphan Files。
    
- Delete Files Accumulation。
    
- Metadata Planning Overhead。
    

## **11.1 Small Files Problem**

假设：

```
1000 files × 1 MB
```

与：

```
10 files × 100 MB
```

存储数据量相同。

但第一种情况可能产生更多：

- File Open Operations。
    
- Metadata Reads。
    
- Task Scheduling Overhead。
    
- Manifest Entries。
    
- Query Planning Cost。
    

因此 Small Files 会影响查询效率。

### **Target File Size**

你原笔记记录：

```
Target = 512 MB
```

这是一个可用的配置示例，不是所有工作负载的统一最佳值。

常见目标范围：

```
128 MB - 512 MB
```

需要结合：

- 查询并行度。
    
- 分区大小。
    
- Spark Executor 资源。
    
- Storage。
    
- 数据写入频率。
    

调整。

配置：

```
ALTER TABLE my_cat.demo.orders
SET TBLPROPERTIES (
    'write.target-file-size-bytes' = '536870912'
);
```

536870912 bytes = 512 MiB

## **11.2 Write Distribution Mode**

```
ALTER TABLE my_cat.demo.orders
SET TBLPROPERTIES (
    'write.distribution-mode' = 'hash'
);
```

常见模式：

|Mode|Meaning|
|---|---|
|none|不要求 Iceberg 进行特定分布|
|hash|根据分区等信息进行 Hash Distribution|
|range|根据排序和分区要求进行 Range Distribution|

它的目标是帮助 Spark 更合理地分配写入任务，改善文件组织。

### **Fanout Writer**

```
ALTER TABLE my_cat.demo.orders
SET TBLPROPERTIES (
    'write.spark.fanout.enabled' = 'true'
);
```

Fanout Writer 可以让每个 Task 同时向多个分区写文件，减少某些需要先排序或按分区分组的开销。

但是：

- 可能同时打开更多文件。
    
- 增加内存及文件句柄压力。
    
- 不一定适合所有分区数量较多的任务。
    

不要把 Fanout Writer 理解成通用的性能优化开关。

## **11.3 Compaction**

Compaction 的目标是：

**合并小文件、改善文件布局、降低查询开销。**

Iceberg Spark 常见操作：

**Binpack**

```
CALL my_cat.system.rewrite_data_files(
    table => 'demo.orders',
    strategy => 'binpack'
);
```

Binpack：

- 合并小文件。
    
- 不以全局排序为目标。
    
- 一般维护成本较低。
    

**Sort**

```
CALL my_cat.system.rewrite_data_files(
    table => 'demo.orders',
    strategy => 'sort',
    options => map(
        'target-file-size-bytes',
        '268435456'
    )
);
```

Sort：

- 按照 Sort Order 重新组织数据。
    
- 改善数据局部性。
    
- 可能改善 File Pruning。
    
- 计算成本通常高于 Binpack。
    

**Z-Order**

某些引擎提供 Z-Order 重写能力，例如 Databricks 的特定实现。

不能假设所有 Iceberg Spark 环境都支持完全相同的 Z-Order 参数。

### **Compaction Scheduling**

你记录的三种方式可以这样理解：

|Strategy|Description|
|---|---|
|Runtime Compaction|写入期间或紧接写入执行|
|Scheduled Compaction|每天、每周定期执行|
|Automatic Compaction|平台自动检测并触发|

选择时需要考虑：

- Small File Growth Rate。
    
- Query SLA。
    
- Ingestion Frequency。
    
- Compute Cost。
    

例如：

```
Streaming Ingestion:
    Every 5 minutes

Compaction:
    Every day

Manifest Rewrite:
    Weekly / Based on metrics

Snapshot Expiration:
    Daily
```

这是一个示例运维策略，不是固定标准。

## **11.4 Rewrite Manifests**

```
CALL my_cat.system.rewrite_manifests(
    table => 'demo.orders'
);
```

用途：

- 合并小 Manifest。
    
- 减少 Manifest 数量。
    
- 改善 Metadata Planning。
    

注意：

Rewrite Manifests 不等于 Rewrite Data Files。

|Operation|What It Rewrites|
|---|---|
|rewrite_data_files|Data Files|
|rewrite_manifests|Manifest Files|

## **11.5 Snapshot Expiration**

Iceberg 的 Snapshot 会不断增加。

如果不清理：

- Metadata 越来越大。
    
- 历史版本占用更多 Storage。
    
- 老的 Data Files 可能一直被保留。
    

例如：

```
CALL my_cat.system.expire_snapshots(
    table => 'demo.orders',
    older_than => TIMESTAMP '2026-11-07 00:00:00'
);
```

或者配置：

```
ALTER TABLE my_cat.demo.orders
SET TBLPROPERTIES (
    'history.expire.max-snapshot-age-ms' = '604800000',
    'history.expire.min-snapshots-to-keep' = '5'
);
```

其中：

```
604800000 ms = 7 days
```

需要注意：

Snapshot Expiration 不是简单地删除所有超过七天的 Snapshot。

还需要考虑：

- Minimum Snapshots to Keep。
    
- Branch References。
    
- Tag References。
    
- 引用关系。
    
- 操作安全边界。
    

**Branch 和 Tag 可以保护仍被引用的 Snapshot，但也会影响实际清理范围。**

因此，在执行清理之前，需要检查重要 Branch 和 Tag。

## **11.6 Orphan Files**

Orphan Files 指存在于 Storage 中，但没有被当前有效 Iceberg Table Metadata 引用的文件。

产生原因：

1. Failed Commit。
    
2. Spark Job Crash。
    
3. Concurrent Write Retry。
    
4. Failed Rewrite Operation。
    
5. 手动复制或写入的文件。
    

清理：

```
CALL my_cat.system.remove_orphan_files(
    table => 'demo.orders',
    older_than => TIMESTAMP '2026-11-07 00:00:00'
);
```

为什么要设置 `older_than`？

假设：

```
Spark Job A:
    10:00 Start writing
    10:10 Still writing

Orphan Cleanup:
    10:05 Start
```

如果直接删除所有当前未引用的文件，可能会误删 Spark Job A 正在生成、尚未 Commit 的文件。

因此需要设置安全的时间窗口，并根据实际最大写入时长和重试策略进行配置。

## **11.7 Delete File Maintenance**

如果长期使用 Merge-on-Read：

```
Data Files
    +
Position Delete Files
    +
Equality Delete Files
```

随着更新和删除越来越多，读取需要应用越来越多的 Delete Files。

因此需要：

- Rewrite Data Files。
    
- 合并 Delete Files。
    
- 减少过多的小 Delete Files。
    
- 监控 Delete File / Data File 比例。
    

这也是为什么 Merge-on-Read 虽然减少写放大，但并不意味着可以不做 Compaction。

## **11.8 Rollback**

Rollback 可以将当前表恢复到某个历史 Snapshot。

按 Snapshot ID：

```
CALL my_cat.system.rollback_to_snapshot(
    'demo.orders',
    12345
);
```

按时间：

```
CALL my_cat.system.rollback_to_timestamp(
    'demo.orders',
    TIMESTAMP '2026-11-01 00:00:00'
);
```

注意：具体 Procedure 名称和参数以当前 Iceberg Spark Runtime 为准。

Rollback 通常不是简单地删除新数据，而是创建一个新的 Metadata 版本，将当前 Snapshot 指向指定历史 Snapshot。

例如：

```
A -> B -> C -> D
```

Rollback 到 B 后：

```
A -> B -> C -> D
     \
      -> B'
```

之后再提交新数据：

```
A -> B -> C -> D
     \
      -> B' -> C'
```

历史 Snapshot 不会因为 Rollback 就自动消失。

## **11.9 Time Travel**

Iceberg 支持通过 Snapshot ID 或时间查询历史数据。

按 Version：

```
SELECT *
FROM my_cat.demo.orders
VERSION AS OF 12345;
```

按 Timestamp：

```
SELECT *
FROM my_cat.demo.orders
TIMESTAMP AS OF '2026-11-01 12:00:00';
```

Branch：

```
SELECT *
FROM my_cat.demo.orders.branch_audit;
```

Tag：

```
SELECT *
FROM my_cat.demo.orders.tag_prod_v1;
```

注意：Time Travel 需要对应的 Snapshot 及 Data Files 仍然存在。如果 Snapshot 已经过期，其引用的数据文件也可能被安全清理，因此不能保证永久访问历史版本。

## **11.10 Maintenance Operations Summary**

|Operation|Purpose|Typical Frequency|
|---|---|---|
|rewrite_data_files|合并 Small Files|Daily / As Needed|
|rewrite_manifests|优化 Metadata|As Needed|
|expire_snapshots|清理历史 Snapshot|Daily / Weekly|
|remove_orphan_files|清理孤立文件|Daily / Weekly|
|Delete File Compaction|优化 Delete Files|As Needed|
|Rollback|恢复历史版本|Incident-driven|

## **11.11 Interview Questions**

**Q1. Why is the Small Files Problem important in Iceberg?**

参考答案：

A large number of small files increases file-opening operations, metadata processing, query planning and task scheduling overhead.

I would use appropriate write distribution, target file sizes and periodic compaction to maintain a healthy file layout.

**Q2. What is the difference between rewrite****_****data****_****files and rewrite****_****manifests?**

参考答案：

rewrite_data_files rewrites the actual data files, usually to consolidate small files or improve data ordering.

rewrite_manifests rewrites the metadata manifests to reduce metadata overhead and improve query planning.

**Q3. What is the difference between Expire Snapshots and Remove Orphan Files?**

参考答案：

Expire Snapshots removes old snapshots that are no longer required according to retention rules and makes files referenced only by expired snapshots eligible for deletion.

Remove Orphan Files identifies storage files that are not referenced by the table metadata.

They solve different problems and should be executed with appropriate retention and safety thresholds.

**Q4. Can we delete old Parquet files directly from S3?**

参考答案：

No. Directly deleting files can break snapshots that still reference them.

We should use Iceberg maintenance procedures to manage data-file lifecycle and preserve snapshot consistency.

**Q5. How would you design a production maintenance strategy?**

参考答案：

I would monitor data-file size distribution, manifest counts, delete-file accumulation and snapshot growth.

I would schedule data-file compaction according to ingestion patterns, rewrite manifests when metadata overhead becomes significant, and regularly expire old snapshots and remove orphan files.

The retention policy would account for audit requirements, time-travel requirements and active branches.

# **Part 12. Production Architecture & Real-world Interview Scenarios**

前面介绍的是 Iceberg 单个功能的工作原理。真正的荷兰 Data Engineer 面试，特别是 Junior-to-Mid / Mid-level，通常会进一步问：

**如果让你设计一套生产级 Lakehouse，你会如何使用 Iceberg？**

这一部分建议重点准备。

## **12.1 Design a Multi-engine Lakehouse**

假设公司使用 AWS：

- PostgreSQL：Operational Database。
    
- Debezium：CDC。
    
- Kafka：Message Broker。
    
- S3：Object Storage。
    
- Iceberg：Open Table Format。
    
- Polaris：Catalog。
    
- Spark：ETL。
    
- Trino：Interactive Analytics。
    
- Airflow：Orchestration。
    

["Build a Data Lakehouse with Apache Iceberg, Polaris, Trino & MinIO" | Gunnar Morling](https://images.openai.com/static-rsc-4/EfduXGvfRlw5qWxtQMNAH66JEv8e-v-ionEXNSF31F7cP86OxN9S-2pqfe1u33j4nXvTRRrJz_ib1V3btm0S_oXspK-n1dIJ6ooLPdQKAEEcyKFfPutag-M2onKZDTJ3XfZQgXyVjRj20M69WA30bmHEwmC7472_5QYMVgOq7V0?purpose=inline)

[linkedin.com](https://www.linkedin.com/posts/gunnar-morling_build-a-data-lakehouse-with-apache-iceberg-activity-7358085273135509506-Qigi?utm_source=chatgpt.com)

架构：

```
                 PostgreSQL
                      |
                     WAL
                      |
                  Debezium
                      |
                    Kafka
                      |
             Spark Structured Streaming
                      |
                      v
              S3 + Iceberg Bronze
                      |
                Spark ETL / MERGE
                      |
                      v
              S3 + Iceberg Silver
                      |
                Spark Aggregation
                      |
                      v
               S3 + Iceberg Gold
                      |
             +--------+--------+
             |                 |
           Trino              Spark
             |                 |
             +--------+--------+
                      |
                 BI / Analytics

           Polaris REST Catalog
                    |
          Metadata + Permissions

                Airflow
                    |
             Orchestration
```

### **Design Considerations**

**1. Storage Layer**

S3 存储：

- Parquet Data Files。
    
- Manifest Files。
    
- Manifest Lists。
    
- Metadata JSON。
    

**2. Catalog Layer**

Polaris 管理：

- Namespace。
    
- Table Registration。
    
- Metadata Location。
    
- Access Control。
    
- Commit Coordination。
    

**3. Compute Layer**

Spark：

- Batch ETL。
    
- Streaming Ingestion。
    
- CDC。
    
- MERGE。
    
- Compaction。
    

Trino：

- Interactive SQL。
    
- Ad-hoc Analytics。
    
- BI Queries。
    

**4. Orchestration**

Airflow：

- 控制 ETL 依赖。
    
- 调度数据质量检查。
    
- 调度 Compaction。
    
- 调度 Snapshot Expiration。
    
- 失败重试和告警。
    

## **12.2 Scenario: How would you handle millions of small files?**

面试官：

_Your streaming pipeline writes millions of small Parquet files into an Iceberg table. Query performance is degrading. How would you solve this?_

推荐回答逻辑：

**Step 1 — Diagnose**

检查：

```
SELECT
    COUNT(*) AS total_files,
    AVG(file_size_in_bytes) AS avg_file_size
FROM catalog.db.orders.files;
```

还要查看：

- File Size Distribution。
    
- Manifest Count。
    
- Delete File Count。
    
- Query Planning Time。
    

**Step 2 — Optimize Write**

调整：

```
ALTER TABLE catalog.db.orders
SET TBLPROPERTIES (
    'write.target-file-size-bytes' = '268435456'
);
```

调整 Spark 的写入分布，减少过多小文件产生。

**Step 3 — Compaction**

```
CALL catalog.system.rewrite_data_files(
    table => 'db.orders',
    strategy => 'binpack'
);
```

**Step 4 — Prevent Recurrence**

- 调整 Streaming Trigger。
    
- 减少不必要的 Commit。
    
- 定期 Compaction。
    
- 监控文件大小分布。
    

## **12.3 Scenario: How would you handle schema changes?**

面试官：

_The source PostgreSQL team adds a new column and renames an existing column. How would you handle this in an Iceberg-based CDC pipeline?_

回答：

1. Debezium captures the source schema change.
    
2. Schema Registry records the new message schema.
    
3. Validate compatibility with downstream consumers.
    
4. Apply the corresponding Schema Evolution to Iceberg.
    
5. Ensure stable column mapping using Iceberg Field IDs.
    
6. Validate historical data and new incoming events.
    
7. Update downstream transformation logic.
    

特别要强调：

Schema Registry 和 Iceberg Schema 是两个独立的 Schema Management 层，需要设计好同步和兼容策略。

## **12.4 Scenario: How would you recover from a bad production deployment?**

面试官：

_A Spark job accidentally writes incorrect data into your production Iceberg table. How would you recover?_

回答：

1. Stop the faulty pipeline to prevent further incorrect writes.
    
2. Identify the problematic Snapshot using the `snapshots` and `history` metadata tables.
    
3. Determine the last known good Snapshot.
    
4. Validate the correct historical data.
    
5. Roll back to the appropriate Snapshot.
    
6. Re-run the corrected pipeline.
    
7. Add data quality checks to prevent recurrence.
    

如果有使用 Branch/Tag，可以通过预先创建的审计 Tag 更容易定位正确版本。

**不要在确认恢复方案之前执行 Snapshot Expiration。**

## **12.5 Scenario: How would you support multiple concurrent writers?**

面试官：

_Multiple Spark jobs are writing to the same Iceberg table. How would you ensure consistency?_

回答：

- Use a shared catalog with proper commit coordination.
    
- Understand optimistic concurrency control.
    
- Make ETL jobs idempotent.
    
- Avoid overlapping overwrite operations where possible.
    
- Handle commit retries.
    
- Validate actual data conflicts.
    
- Monitor commit failures and orphan files.
    

还需要区分：

不同分区的 Append 通常比较容易并发协调，但不能保证任何跨分区操作都没有冲突。真正的冲突取决于操作涉及的 Data Files 和 Commit Requirements。

## **12.6 Scenario: How would you choose a partition strategy?**

面试官：

_You have a 10 TB events table. How would you design the Iceberg partitioning strategy?_

不要直接回答：

```
Partition by customer_id
```

因为 customer_id 通常是高基数列。

更合理的回答：

首先分析：

1. Common Query Filters。
    
2. Data Ingestion Frequency。
    
3. Data Volume per Day。
    
4. Cardinality。
    
5. Data Skew。
    

假设查询主要使用：

```
WHERE event_time >= ...
  AND event_time < ...
```

那么可以选择：

```
PARTITIONED BY (days(event_time))
```

如果还经常根据 customer_id 过滤，可以评估：

```
PARTITIONED BY (
    days(event_time),
    bucket(32, customer_id)
)
```

之后通过 Benchmark 观察：

- Partition Pruning。
    
- File Size。
    
- Scan Bytes。
    
- Query Latency。
    
- Shuffle。
    

不要一开始就设计过多分区。

# **Part 13. 必须掌握的知识对比表**

下面这几张表建议直接作为面试前的速记资料。

## **13.1 Core Architecture**

|Concept|Must Remember|
|---|---|
|Iceberg|Open Table Format|
|Parquet|Columnar File Format|
|Spark|Distributed Compute Engine|
|Catalog|Manages table registration and metadata location|
|Metadata JSON|Table-level metadata|
|Snapshot|Table data state at a point in time|
|Manifest List|References Manifest Files|
|Manifest|References Data/Delete Files|
|Data File|Actual data|
|Avro|Metadata serialization format|

## **13.2 Transaction & Versioning**

|Concept|Must Remember|
|---|---|
|ACID|Atomicity, Consistency, Isolation, Durability|
|OCC|Optimistic Concurrency Control|
|CAS|Compare-And-Swap|
|Commit Failure|Refresh and retry where valid|
|Data Conflict|May require re-execution|
|Time Travel|Query historical Snapshot|
|Rollback|Move current state to historical Snapshot|
|Branch|Mutable Snapshot reference|
|Tag|Immutable Snapshot reference|
|WAP|Write-Audit-Publish|

## **13.3 Evolution**

|Concept|Must Remember|
|---|---|
|Schema Evolution|Change schema without rewriting all files|
|Field ID|Stable column identity|
|Partition Evolution|Change partitioning without rewriting historical data immediately|
|Hidden Partitioning|Query source columns, not physical partition columns|
|Identity|Original value|
|Day|Date-based partition|
|Bucket|Hash-based partition|
|Truncate|Truncated value|

## **13.4 Delete & Write**

|Concept|Must Remember|
|---|---|
|V1|No V2-style row-level Delete Files|
|V2|Position / Equality Delete|
|V3|Row Lineage and additional delete capabilities|
|Position Delete|File Path + Row Position|
|Equality Delete|Column Values|
|CoW|Rewrite affected data files|
|MoR|Write delete files and merge at read|
|Append|Add data|
|Overwrite|Replace matching data|
|OverwritePartitions|Replace touched partitions|

## **13.5 Performance**

|Concept|Must Remember|
|---|---|
|Partition Pruning|Skip partitions|
|Manifest Pruning|Skip irrelevant manifests|
|File Pruning|Skip data files|
|Row Group Pruning|Skip Parquet Row Groups|
|Predicate Pushdown|Reduce rows|
|Projection Pushdown|Reduce columns|
|Binpack|Compact files|
|Sort|Improve data ordering|
|Rewrite Manifests|Optimize metadata|
|Expire Snapshots|Remove expired history|
|Remove Orphan Files|Remove unreferenced files|

# **Part 14. 荷兰 Data Engineer 面试题库**

下面这些问题不局限于你的原始笔记，而是按照真实 Data Engineer 面试中可能涉及的知识深度扩展。

我建议按照优先级准备。

**面试准备优先级**

**P1 — 必须能够流畅回答**

High

- What is Apache Iceberg?
    
- Explain the Iceberg architecture.
    
- What is the difference between a Snapshot, Manifest and Manifest List?
    
- How does Iceberg support ACID transactions?
    
- Explain optimistic concurrency control.
    
- What is schema evolution?
    
- What is partition evolution?
    
- What is the difference between Copy-on-Write and Merge-on-Read?
    
- How does Iceberg perform query pruning?
    
- How do you solve the small files problem?
    
    **P2 — 应该能够回答**
    
    Medium
    
- What is the difference between Iceberg V1, V2 and V3?
    
- What is the difference between Position Delete and Equality Delete?
    
- How does Iceberg handle concurrent writes?
    
- What is the difference between Branch and Tag?
    
- What is WAP?
    
- What is the difference between a Catalog and Object Storage?
    
- How would you implement CDC with Debezium and Kafka?
    
- How do you maintain an Iceberg table?
    
- How do you investigate slow Spark queries?
    
- How do you implement idempotent ingestion?
    
    **P3 — 加分题**
    
    Advanced
    
- Explain the Iceberg REST Catalog commit protocol.
    
- What are the requirements and updates in REST commits?
    
- How do you manage multiple engines sharing one Iceberg table?
    
- How does Snapshot Expiration interact with Branches and Tags?
    
- How do you handle schema evolution in a CDC pipeline?
    
- How do you optimize Equality Delete workloads?
    
- How would you design a multi-engine Lakehouse?
    
- What are the differences between Iceberg, Delta Lake and Hudi?
    
- How do you troubleshoot metadata planning overhead?
    
- How would you recover from a failed concurrent commit?
    

## **14.1 综合场景面试题**

这些问题比单纯定义更重要。

|Interview Question|What interviewer evaluates|
|---|---|
|Design a CDC pipeline using Iceberg|Architecture|
|How do you handle late-arriving data?|Streaming / Data Modeling|
|How do you prevent duplicate events?|Idempotency|
|How do you handle out-of-order CDC events?|Event Ordering|
|How do you handle a source schema change?|Schema Evolution|
|How do you optimize a 10 TB Iceberg table?|Performance|
|How do you recover from a failed commit?|Transactions|
|How do you manage table retention?|Data Governance|
|How do Spark and Trino share data?|Multi-engine|
|How do you ensure production data quality?|Reliability|
|How do you reduce S3 storage cost?|Storage Lifecycle|
|How do you manage concurrent batch and streaming writes?|Concurrency|