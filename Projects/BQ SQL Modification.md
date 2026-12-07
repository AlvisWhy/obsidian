**BigQuery Cost Optimization Through Partition Pruning, Clustering and View Design**

重点突出四种能力：

1. **Problem-solving：** 从 nightly build 持续增加的 BigQuery 扫描成本中定位根因。
    
2. **SQL & BigQuery internals：** 理解 partition pruning、clustering、predicate pushdown、view expansion。
    
3. **Engineering implementation：** 批量分析和修改 SQL，处理多层 View 的字段映射，而不是手工修改一条查询。
    
4. **Data correctness：** 优化前后验证数据范围、权限语义和下游 scoring 结果一致。
    

核心业务成果

每年节省约 **$20,000** 的 BigQuery 计算成本（以实际账单或成本估算口径为准）。

下面我按照荷兰 Data Engineer 面试的表达方式，整理成一个完整的项目故事，再拆解每个技术点，最后给出可能的深挖问题。

## **English version — 2–3 minute answer**

### BigQuery Cost Optimization Through Partition Pruning and Clustering

**Situation**

In one of our data pipelines, we had nightly build jobs that frequently queried BigQuery tables to prepare raw transaction data and pre-ETL datasets for downstream processing.

These jobs repeatedly accessed a large transaction master dataset. Over time, we noticed that BigQuery query costs were increasing, even though the business logic and data volume had not changed significantly.

The estimated annual cloud cost saving opportunity was around **$20,000**.

**Problem Investigation**

I started by reviewing the SQL queries and identifying frequently executed patterns.

One common query was:

```SQL
SELECT MAX(partition_date)
FROM gb_hsbc_cdmi_transaction_master
WHERE cdm_source_extraction = '...';
```

Its purpose was to identify the latest available transaction date, so that a rerun of the pipeline would use a consistent data range.

However, the referenced object was not a physical table. It was a multi-layer BigQuery view:

```
SQL Job
   |
   v
Business View
   |
   v
De-identification View
   |
   v
Physical BigQuery Table
```

The underlying physical table was partitioned by month and clustered by source extraction and owning account.

When I inspected the de-identification view, I found that some columns were wrapped in conditional expressions, for example:

```SQL
CASE
    WHEN user_has_access THEN posting_date
    ELSE NULL
END AS posting_date
```

This introduced an additional expression layer between the query predicate and the original partition column.

As a result, the optimizer could not always derive an effective partition filter through the view, which contributed to excessive partition scanning.

**Solution 1: Restore Partition Pruning and Clustering Effectiveness**

I worked on the SQL side first.

The underlying view already exposed the original physical columns through separate fields, such as:

- `bq_posting_date`
- `bq_cdm_source_extraction`

These fields preserved the original physical column semantics and could be used for filtering without going through the de-identification expressions.

I identified the SQL jobs that filtered on the regular view columns, traced the field mappings through the view layers, and updated the relevant predicates to use the physical filter columns.

This was not simply a global column replacement. I checked the field mappings, renamed columns, access-control semantics, and whether the new predicates preserved the original business logic.

I also submitted the changes for code review.

**Solution 2: Optimize Latest-Date Queries**

During the review, I noticed another opportunity.

Although `MAX()` returns a single date, it does not necessarily mean BigQuery only reads a small amount of data. Without a sufficiently restrictive partition filter, the query may still need to inspect a large number of partitions.

I therefore introduced an explicit lower bound on the date range, based on the business requirement for the pipeline's rerun window.

For example:

```SQL
SELECT MAX(bq_posting_date)
FROM gb_hsbc_cdmi_transaction_master
WHERE bq_cdm_source_extraction = '...'
  AND bq_posting_date >= DATE_SUB(CURRENT_DATE(), INTERVAL 12 MONTH);
```

I also aligned the filters with the table's clustering columns, starting with the leading clustering column where applicable.

This helped reduce the amount of data scanned while preserving the required data range.

**Validation and Results**

I validated the optimization at several levels:

1. Inspected the physical table's partitioning and clustering configuration.
2. Reviewed the definitions of the intermediate views and their column mappings.
3. Compared query execution plans and BigQuery job statistics, including bytes processed, partitions scanned, slot usage, and execution time in INFORMATION_SCHEMA.
4. Checked execution logs to identify remaining queries using the old fields or missing date boundaries.
5. Compared the resulting data ranges and downstream scoring outputs before and after the changes.

The final result was a reduction in unnecessary BigQuery scans and an estimated annual cloud computing cost saving of approximately **$20,000**.

I also shared the findings with the data platform team and discussed improving the de-identification view design, so that columns that did not require masking would not unnecessarily interfere with physical table optimizations.

**My main takeaway was that query performance is not only determined by SQL syntax. The physical table design, view transformations, access-control logic, and query predicates all need to work together.**

# **2. 技术实现：每一步具体做了什么**

这一部分是面试最重要的地方。荷兰 Data Engineer 面试通常不会只听到你节省了多少钱，还会继续追问：

- Why did partition pruning fail?
- How does BigQuery optimize a view?
- Why doesn't MAX() reduce the amount of data scanned?
- How do you prove the optimization worked?
- How did you ensure data correctness?

我们逐个拆开。

## **2.1 理解原始数据架构**

首先要清楚你优化的不是一张普通表，而是一条多层数据访问链。

**Nightly Build / SQL Jobs**

Raw transaction preparation / Pre-ETL

**Business View**

gb_hsbc_cdmi_transaction_master

**De-identification View**

Access-control and masking expressions

**Physical BigQuery Table**

Monthly partitioning + clustering

**Partition**

posting_date

**Cluster**

source extraction

**Cluster**

owning account

这里首先要掌握一个知识点：

**BigQuery View 是 Logical View，不是 Physical Table。**

普通 View 不会把查询结果物化存储。查询 View 时，BigQuery 会展开 View 定义，执行底层查询。

所以：

- View 本身不能拥有独立的 partitioning。
- View 本身不能拥有独立的 clustering。
- 底层物理表的 partitioning 和 clustering 仍然可以被查询利用。
- 但是 View 中的表达式、JOIN、CAST、CASE 等可能影响优化器能否推导过滤条件。

Google 官方文档也明确说明，查询 View 时可以利用底层表的 partitioning 和 clustering，但具体仍取决于查询和 View 定义。

Google Cloud Documentation+1

## **2.2 问题一：为什么 CASE WHEN 会影响 Partition Pruning？**

原始 View：

user access来源

```SQL
security.check_user_access(
    SESSION_USER(),
    owning_account
) AS user_has_access
```

```SQL
SELECT
    CASE
        WHEN user_has_access THEN posting_date
        ELSE NULL
    END AS posting_date
FROM physical_transaction_table;
```

假设原始表：

```SQL
CREATE TABLE transaction_master (
    posting_date DATE,
    source_extraction STRING,
    owning_account STRING,
    amount NUMERIC
)
PARTITION BY DATE_TRUNC(posting_date, MONTH)
CLUSTER BY source_extraction, owning_account;
```

注意：这里的 SQL 是为了展示原理，假设实际分区字段就是 posting_date。

正常情况下，直接查询：

```SQL
SELECT *
FROM transaction_master
WHERE posting_date >= DATE '2026-01-01';
```

BigQuery 可以直接根据 posting_date 确定需要扫描哪些月份。

但是 View 暴露出来的是：

```SQL
CASE
    WHEN user_has_access THEN posting_date
    ELSE NULL
END AS posting_date
```

如果下游 SQL：

```
SELECT *
FROM transaction_view
WHERE posting_date >= DATE '2026-01-01';
```

优化器需要考虑：

- 当用户有权限时，posting_date 是真实日期。
- 当用户没有权限时，posting_date 是 NULL。
- WHERE 条件必须基于 CASE 表达式的计算结果。

这会让优化器需要推导表达式与原始分区字段之间的关系。

这里有一个面试时需要注意的技术准确性：

**不能说 BigQuery 遇到 CASE WHEN 就一定完全无法做 Partition Pruning。**

BigQuery 优化器可能能够推导某些简单表达式，但复杂表达式、条件分支以及 View 层级可能使这种推导失效或不够有效。

因此，你真正发现的是：原有 View 设计让过滤条件不再直接对应原始物理分区字段，导致实际执行中没有获得预期的 pruning。

官方建议使用能够被识别的分区字段过滤表达式，并通过 Dry Run 验证。

### **解决方案：保留原始物理字段**

修改 View，让它同时提供两个字段：

```SQL
SELECT
    CASE
        WHEN user_has_access THEN posting_date
        ELSE NULL
    END AS posting_date,

    posting_date AS bq_posting_date,

    CASE
        WHEN user_has_access THEN source_extraction
        ELSE NULL
    END AS source_extraction,

    source_extraction AS bq_cdm_source_extraction

FROM physical_transaction_table;
```

下游原始查询：

```SQL
SELECT *
FROM transaction_view
WHERE posting_date >= DATE '2026-01-01';
```

修改后：

```SQL
SELECT *
FROM transaction_view
WHERE bq_posting_date >= DATE '2026-01-01';
```

这样做的意义：

|字段|用途|
|---|---|
|posting_date|保留原来的权限控制逻辑|
|bq_posting_date|用于物理日期过滤|
|source_extraction|保留原来的脱敏字段|
|bq_cdm_source_extraction|用于物理 clustering 过滤|

需要特别注意：如果 `bq_posting_date` 对没有权限的用户也暴露真实日期，那么它实际上改变了原来的数据访问权限。

因此，不能简单地认为这个方案天然安全。

你需要确认：

- 只有具有适当权限的服务身份能够查询这些字段。
- View 的授权方式、IAM 权限和数据访问边界符合全要求。
- 不应该让普通消费者绕过原有的脱敏逻辑。

这也是为什么你在故事里应该强调：你做了字段映射、权限语义和代码评审，而不是机械地替换字段。

## **2.3 问题二：为什么 MAX() 仍然可能扫描大量数据？**

原始 SQL：

```SQL
SELECT MAX(partition_date)
FROM gb_hsbc_cdmi_transaction_master
WHERE cdm_source_extraction = 'source_001';
```

这是一个很好的面试知识点。

很多人会认为：

MAX() 只返回一个结果，因此 BigQuery 不需要读取很多数据。

这是错误的。

假设有 36 个月的数据：

**物理表的月分区**

示意：原查询没有日期范围约束


36 个分区都可能需要检查

潜在全分区扫描

**增加 12 个月下界后**


24 个旧分区跳过，12 个保留

范围缩小

注意：上图是假设按月分区且数据分布正常的示意，不是实际执行统计。

原因：

```SQL
MAX(partition_date)
```

本身不是一个告诉 BigQuery 只扫描最新分区的条件。

如果没有明确的分区过滤条件，BigQuery 可能需要检查大量分区中的数据，才能确认最大值。

例如：

```SQL
SELECT MAX(bq_posting_date)
FROM transaction_view
WHERE bq_cdm_source_extraction = 'source_001'
  AND bq_posting_date >= DATE_SUB(
      CURRENT_DATE(),
      INTERVAL 12 MONTH
  );
```

这里实际上有两层优化：

**第一层：Partition Pruning**

```SQL
bq_posting_date >= DATE_SUB(
    CURRENT_DATE(),
    INTERVAL 12 MONTH
)
```

提供明确的日期下界，帮助 BigQuery 跳过不需要的历史月份。

**第二层：Clustering / Block Pruning**

```
bq_cdm_source_extraction = 'source_001'
```

利用 source extraction 对应的 clustering 信息，帮助 BigQuery 跳过不相关的数据块。

如果实际 clustering 顺序是：

```
CLUSTER BY source_extraction, owning_account
```

那么优先过滤第一个字段 `source_extraction` 是合理的。

第二个字段 `owning_account` 只有在查询也提供相关过滤条件时，才能进一步发挥作用。BigQuery 的 clustering 是基于存储 block 的 pruning，而不是传统数据库 B-tree 索引。

### **一个特别重要的修正：12 个月下界**

应该使用：

```SQL
DATE_SUB(CURRENT_DATE(), INTERVAL 12 MONTH)
```

另外，加入 12 个月限制会改变查询的语义。

例如，如果最新数据是 18 个月前：

- 原 SQL 会返回 18 个月前的日期。
    
- 新 SQL 会返回 NULL


因此你必须确认：

**业务是否保证需要查找的最新数据一定在过去 12 个月内？**

如果不能保证，12 个月不是无条件安全的优化。应该根据 pipeline 的 rerun SLA、数据延迟和历史回补要求设置合理窗口，必要时使用 fallback 查询。

## **2.4 如何确保 Rerun 使用一致的数据范围？**

这是你这个项目中很有价值、但原始故事没有完全展开的地方。

你的原始业务需求是：

> 查找最新的 transaction date，确保 pipeline rerun 时使用一致的数据范围。

这里有两个概念：

- Latest available date：当前最新可用数据日期。
- Reproducible rerun：同一次业务运行重试时，使用同一个数据截止日期。

仅仅使用：

```
MAX(bq_posting_date)
```

并不能保证重跑一致。

因为两次执行之间可能有新的数据到达。

更好的工程设计是：

```SQL
SELECT MAX(bq_posting_date)
FROM transaction_view
WHERE bq_cdm_source_extraction = 'source_001'
  AND bq_posting_date >= DATE_SUB(
      CURRENT_DATE(),
      INTERVAL 12 MONTH
  );
```

然后将结果保存为 pipeline run parameter：

```python
run_cutoff_date = get_latest_transaction_date()
run_pipeline(start_date=start_date, end_date=run_cutoff_date)
```

对于同一个 pipeline run 的 retry，复用第一次确定的 `run_cutoff_date`，而不是重新计算。

如果你当时实际只做了 SQL 优化，没有实现 cutoff date 持久化，不要把它说成已经实现。这可以作为你在面试中提出的进一步改进。

## **2.5 如何定位所有需要修改的 SQL？**

这是你作为 Engineer 的实际工程贡献。

你不是只发现一条慢查询，而是识别了整个 nightly build 中存在相同问题的 SQL。

我建议你这样解释：

**Step 1：SQL inventory**

搜索所有引用目标 View 的 SQL：

```shell
grep -R "gb_hsbc_cdmi_transaction_master" .
```

如果代码库比较大，可以使用：

```shell
grep -R -n \
  -E "gb_hsbc_cdmi_transaction_master" \
  ./sql ./jobs
```

**Step 2：识别过滤条件**

检查所有 SQL 中是否使用：

```
WHERE posting_date ...
```

或者：

```
WHERE partition_date ...
```

以及：

```
WHERE cdm_source_extraction = ...
```

**Step 3：追踪字段映射**

建立字段 mapping：

|SQL 中的逻辑字段|View 映射|物理字段|优化方向|
|---|---|---|---|
|posting_date|CASE WHEN|bq_posting_date|使用原始日期过滤字段|
|cdm_source_extraction|Masking expression|bq_cdm_source_extraction|使用原始 source 字段|
|owning_account|Masking expression|bq_owning_account|根据权限及查询需求处理|

**Step 4：逐个修改并进行 Code Review**

这里可以强调三个检查：

1. 新字段和原字段是否具有一致的业务含义。
2. 新字段是否改变 NULL、权限和数据可见性语义。
3. 是否只改变过滤字段，而没有改变下游 JOIN、aggregation、scoring 逻辑。

尤其要注意日期边界、NULL 处理、字段类型和时区。

# **3. 如何验证优化确实生效？**

这是面试官判断你有没有真正做过 BigQuery performance tuning 的关键。

不要只说 Query Execution Time 变短了。

你需要理解四个层面的验证。

## **3.1 检查底层表的 Partitioning 和 Clustering**

可以通过 INFORMATION_SCHEMA：

```SQL
SELECT
    column_name,
    data_type,
    is_partitioning_column,
    clustering_ordinal_position
FROM
    `project_id.dataset_id.INFORMATION_SCHEMA.COLUMNS`
WHERE
    table_name = 'transaction_master';
```

查看分区：

```SQL
SELECT
    partition_id,
    total_rows,
    total_logical_bytes
FROM
    `project_id.dataset_id.INFORMATION_SCHEMA.PARTITIONS`
WHERE
    table_name = 'transaction_master'
ORDER BY partition_id DESC;
```

查看表的完整定义：

```
bq show \
  --format=prettyjson \
  project_id:dataset_id.transaction_master
```

重点确认：

- 是否按 posting_date 月分区。
- 是否按照预期顺序进行 clustering。
- 分区是否真的存在数据。
- 是否存在历史空分区或者异常分区。

## **3.2 检查 Query Execution Plan**

BigQuery Console 中打开 Query History，查看 Execution Details。

重点看：

|指标|说明|
|---|---|
|Bytes processed|实际处理的数据量|
|Bytes billed|计费数据量|
|Slot milliseconds|查询消耗的计算资源|
|Execution time|查询执行时间|
|Input stages|输入数据扫描及处理阶段|
|Partition pruning|是否减少了扫描分区|

注意一个细节：

BigQuery 的 Query Plan 不一定直接展示一个叫 `partition pruning` 的独立指标。

你可以通过以下信息综合判断：

- Dry Run 估算的 bytes processed。
- Execution Details 中的输入扫描情况。
- Job metadata 中的 `total_bytes_processed`。
- `total_bytes_billed`。
- 相关分区信息。

BigQuery 的 Dry Run 非常适合在执行前比较修改前后的扫描成本。对于 clustered table，Dry Run 的成本估计可能不完全反映运行时 block pruning 的效果。

## **3.3 使用 INFORMATION_SCHEMA.JOBS_BY_PROJECT 监控**

这个非常值得在面试中展示。

```SQL
SELECT
    creation_time,
    job_id,
    query,
    total_bytes_processed,
    total_bytes_billed,
    total_slot_ms,
    cache_hit,
    state
FROM
    `region-eu`.INFORMATION_SCHEMA.JOBS_BY_PROJECT
WHERE
    creation_time >= TIMESTAMP_SUB(
        CURRENT_TIMESTAMP(),
        INTERVAL 7 DAY
    )
    AND query LIKE '%gb_hsbc_cdmi_transaction_master%'
ORDER BY creation_time DESC;
```

这样你可以检查：

- 哪些 SQL 仍然扫描大量数据。
- 哪些 Job 没有使用日期下界。
- 修改前后 bytes processed 是否下降。
- 是否存在遗漏的 SQL。
- 哪些查询仍然使用旧的逻辑字段。

这里有个面试加分点：
`cache_hit = TRUE` 的查询不能直接拿来与非缓存查询比较性能和成本。
应该尽可能比较相同条件下、具有代表性的 Job，避免缓存影响结论。

## **3.4 Data Correctness Validation**

这是你的故事中不能忽略的一环。
优化不能以改变业务结果为代价。
建议分成三层：

**第一层：Data range**

```SQL
SELECT
    MIN(posting_date),
    MAX(posting_date),
    COUNT(*)
FROM old_result;
```

与新结果对比。

**第二层：Data content**

```SQL
(
    SELECT * FROM old_result
    EXCEPT DISTINCT
    SELECT * FROM new_result
)
UNION ALL
(
    SELECT * FROM new_result
    EXCEPT DISTINCT
    SELECT * FROM old_result
);
```

结果应该为空。

实际使用时，要保证比较字段、NULL 语义和重复行处理符合原业务要求。`EXCEPT DISTINCT` 不适合单独验证重复行数量；如果 duplicates 有意义，还需要做分组计数对比。

**第三层：Downstream validation**

比较 nightly build 的最终 scoring 结果。

例如：

- 输入 transaction date range 一致。
- 关键记录数量一致。
- 下游 aggregation 一致。
- Scoring output 一致。

这样你就能够证明：

**Performance improved without changing business outcomes.**

# **4. 第二个层面的改进：推动 Data Platform 改善 View Design**

这部分可以把你从 SQL Developer 提升到 Data Engineer。

你不仅修复了下游 SQL，也发现了上游 View 设计的问题。

原本的设计：

```SQL
SELECT
    CASE WHEN user_has_access
         THEN posting_date
         ELSE NULL
    END AS posting_date,

    CASE WHEN user_has_access
         THEN source_extraction
         ELSE NULL
    END AS source_extraction,

    CASE WHEN user_has_access
         THEN transaction_amount
         ELSE NULL
    END AS transaction_amount
FROM physical_table;
```

但实际上不是所有字段都需要脱敏。

更好的设计方向是：

```SQL
SELECT
    CASE WHEN user_has_access
         THEN posting_date
         ELSE NULL
    END AS posting_date,

    CASE WHEN user_has_access
         THEN transaction_amount
         ELSE NULL
    END AS transaction_amount,

    source_extraction
FROM physical_table;
```

对于需要权限保护的字段才做 masking。

对于不需要 masking 的字段，保留原始表达式。

但还要考虑：一个字段即使不属于 PII，也可能属于敏感业务信息。不能仅仅因为它不需要脱敏，就默认所有用户都可以访问。

### **IAM / Data Catalog / Policy Tags 的改进方向**

|方法|用途|
|---|---|
|IAM|控制谁能访问 Dataset、Table、View|
|Authorized Views|通过 View 控制消费者访问底层数据的方式|
|Policy Tags|对敏感列进行列级访问控制|
|Dynamic Data Masking|根据用户权限动态返回脱敏值|
|Data Catalog / Dataplex|管理数据资产、元数据、分类和治理|

这里要区分：Data Catalog 本身主要解决元数据管理与发现，不是直接替代 IAM 的访问控制机制。

Policy Tags 和 Dynamic Data Masking 更接近你遇到的列级权限问题。

这可以作为你的 architecture improvement proposal：

> Instead of applying conditional masking to every column in a shared view, we could separate data access policies from the physical query optimization path, using IAM, policy tags, or dynamic data masking where appropriate.

这句话非常适合荷兰 Data Platform Engineer 面试。

# **5. 如何解释每年节省 $20,000？**

面试官很可能追问：

**How did you calculate the $20,000 cost saving?**

你需要准备具体计算口径。

BigQuery On-demand Pricing 主要根据处理的数据量计费；如果使用 Capacity Pricing，则还要考虑 Slot 使用量和计算容量成本。

假设优化前后：

|指标|Before|After|
|---|---|---|
|Average bytes processed / job|2 TB|0.5 TB|
|Daily executions|20|20|
|Annual executions|7,300|7,300|
|Annual scanned data|14,600 TB|3,650 TB|

示例数据，用来说明扫描量减少，不代表项目实际测量值。

0 TB4K TB8K TB12K TB16K TBBeforeAfter

扫描量下降：

\[ \frac{14600-3650}{14600}=75\% \]

实际成本节省需要结合项目的计费模式：

\[ Saving = Cost_{before}-Cost_{after} \]

如果是 On-demand：

\[ Cost \approx \frac{BytesProcessed}{1TB} \times PricePerTB \]

如果是 Reservations / Editions，则需要根据 Slot 使用、容量配置和实际资源成本计算，不能直接套用 On-demand 公式。

**面试建议：**

不要编造实际扫描量、优化比例或单次查询成本。

你已经有每年 $20,000 这个成果数字，最好准备以下材料：

- 优化前后的实际查询成本。
    
- 优化涉及的 SQL Job 数量。
    
- 平均每日运行次数。
    
- 平均 bytes processed 变化。
    
- $20,000 是实际账单下降还是年度化成本估算。
    

这会让你的成果更加可信。

# **6. 荷兰 Data Engineer 面试：可能的深挖问题**

下面是我认为最可能遇到的 20 个问题。

我按面试官的考察方向分类，并给出回答重点。

## **A. BigQuery Partitioning & Clustering**

**Q1. What is partition pruning in BigQuery?**

回答重点：

- Partitioning splits a large table into smaller partitions based on a partitioning column.
    
- BigQuery evaluates the filter condition and skips partitions that cannot contain matching records.
    
- This reduces bytes scanned and query cost.
    
- The filter should directly reference the partition column using a pruning-compatible expression.
    

**Q2. What is the difference between partitioning and clustering?**

|Partitioning|Clustering|
|---|---|
|Divides table into partitions|Organizes data into storage blocks|
|Uses partitioning column|Uses clustering columns|
|Partition pruning|Block pruning|
|Helps reduce scanned partitions|Helps reduce scanned blocks|
|Easier pre-execution cost estimation|Runtime block pruning|

一句话：

> Partitioning eliminates unnecessary partitions, while clustering eliminates unnecessary storage blocks within the relevant partitions.

**Q3. Does BigQuery support both partitioning and clustering?**

Yes.

```SQL
CREATE TABLE transaction_master
PARTITION BY DATE_TRUNC(posting_date, MONTH)
CLUSTER BY source_extraction, owning_account
AS
SELECT ...
```

BigQuery first partitions the table and then clusters data within each partition.

**Q4. Does the order of clustering columns matter?**

Yes.

```
CLUSTER BY source_extraction, owning_account
```

优先级通常是：

1. source_extraction
2. owning_account

只过滤第二个字段而不提供第一个字段，通常不能充分利用 clustering。

**Q5. Does BigQuery clustering work like a B-tree index?**

No.

BigQuery clustering uses sorted storage blocks and block metadata to eliminate irrelevant blocks.

It is not a traditional row-level index lookup.

## **B. View and Query Optimizer**

**Q6. Why can a CASE WHEN expression affect partition pruning?**

推荐回答：

> Partition pruning requires BigQuery to determine which physical partitions can be excluded before scanning the underlying data. When the partition column is wrapped in complex conditional expressions across multiple view layers, the optimizer may not always be able to derive an effective filter on the original partition column. In my case, exposing the original physical column allowed us to write more direct filtering predicates.

**Q7. Does querying a View mean BigQuery scans the entire underlying table?**

No.

A logical View is expanded into its underlying SQL definition.

If the query predicates can be pushed down and mapped to the physical partitioning or clustering columns, BigQuery can still optimize the scan.

**Q8. What is predicate pushdown?**

Predicate pushdown means applying filters as close as possible to the data source, instead of processing unnecessary rows in later stages.

For example:

```SQL
SELECT *
FROM (
    SELECT *
    FROM transaction_master
)
WHERE posting_date >= DATE '2026-01-01';
```

如果优化器可以将过滤条件下推到底层表，就能减少后续处理的数据。

但复杂的 View、JOIN、aggregation 和表达式可能限制优化空间。

**Q9. Why not simply query the physical table directly?**

因为可能存在：

- Data governance requirements.
    
- De-identification requirements.
    
- Access control.
    
- Data abstraction and business logic.
    
- Dependency on shared views.
    

直接访问物理表可能绕过现有的数据治理设计。

所以我的方案是在不破坏原有访问架构的前提下，改善物理字段的过滤能力。

**Q10. Does a View support partitioning and clustering?**

普通 Logical View 不支持独立的 partitioning 和 clustering。

但查询 View 仍然可以受益于底层物理表的 partitioning 和 clustering。

Google Cloud Documentation

## **C. Aggregation & Query Optimization**

**Q11. Why doesn't MAX() automatically reduce scanned data?**

推荐回答：

> MAX() reduces the output to a single value, but it does not necessarily reduce the input data that needs to be examined. Without a qualifying partition filter, BigQuery may still need to scan a large portion of the underlying table to identify the maximum value.

**Q12. How did you optimize MAX()?**

```
SELECT MAX(bq_posting_date)
FROM transaction_view
WHERE bq_cdm_source_extraction = 'source_001'
  AND bq_posting_date >= DATE_SUB(
      CURRENT_DATE(),
      INTERVAL 12 MONTH
  );
```

解释：

- Explicit partition filter.
    
- Clustered-column predicate.
    
- Smaller scan range.
    
- Preserved required business window.
    

**Q13. What if the latest available data is older than 12 months?**

这是一个很好的陷阱问题。

回答：

> The date boundary must be based on the business SLA, not an arbitrary performance optimization. We need to validate that the expected data availability and historical backfill requirements fit within the selected window. Otherwise, a fallback strategy is required.

**Q14. What is the difference between COUNT(*********) and MAX() in terms of query scanning?**

两者都不能因为输出很小就保证扫描量很小。

- COUNT(*) 需要统计满足条件的记录。
    
- MAX() 需要确定满足条件记录中的最大值。
    
- 两者都受 partition pruning、clustering、过滤条件和执行优化影响。
    

不能只看结果集大小判断计算成本。

## **D. Monitoring & Validation**

**Q15. How did you verify partition pruning was working?**

回答：

- Inspected physical table partitioning.
    
- Used BigQuery Dry Run.
    
- Compared bytes processed.
    
- Inspected Execution Details.
    
- Reviewed Job metadata.
    
- Compared scanned data before and after.
    

**Q16. What is the difference between bytes processed and bytes billed?**

- Bytes processed：查询实际处理的数据量。
    
- Bytes billed：用于计算查询费用的计费数据量。
    

两者可能不同，受到计费模式、最小计费量、缓存等因素影响。

**Q17. How did you ensure data correctness?**

回答：

- Compared min/max transaction dates.
    
- Compared record counts.
    
- Used EXCEPT DISTINCT to compare result sets where appropriate.
    
- Checked NULL and masking behavior.
    
- Validated downstream scoring outputs.
    

**Q18. How did you identify queries that were not optimized?**

回答：

- SQL repository search.
    
- BigQuery INFORMATION_SCHEMA.JOBS_BY_PROJECT.
    
- Search for legacy view fields.
    
- Identify queries without partition filters.
    
- Compare bytes processed over time.
    

## **E. Data Engineering & Architecture**

**Q19. How would you prevent this issue from happening again?**

推荐回答：

> I would introduce a standard SQL review checklist for large partitioned tables, require partition filters where appropriate, monitor query scanning costs, and improve shared view design. We could also consider enabling require_partition_filter on suitable physical tables, provided that all existing consumers support it.

补充：`require_partition_filter` 可以防止不符合要求的查询直接扫描分区表，但它不是自动优化器，也不能代替正确的字段映射。

Google Cloud Documentation

**Q20. What would you improve if you had more time?**

可以提出四个方向：

1. Automate SQL linting to detect missing partition filters.
    
2. Introduce cost monitoring and alerts for expensive queries.
    
3. Improve shared view design and column-level access policies.
    
4. Persist pipeline cutoff dates to make retries reproducible.
    

# **7. 面试官可能继续追问的架构题**

下面几个问题值得额外准备，因为它们能把这个项目从 SQL Optimization 提升到 Data Platform Engineering。

|问题|你需要掌握的知识|
|---|---|
|What is BigQuery slot?|Dremel execution model, distributed compute|
|What is slot contention?|Reservation, concurrency, workload management|
|What is materialized view?|Precomputed results, incremental refresh limitations|
|What is BI Engine?|In-memory acceleration|
|What is require_partition_filter?|Cost protection|
|What is INFORMATION_SCHEMA?|Metadata and job monitoring|
|How do you handle late-arriving data?|Watermark, backfill, rolling window|
|How do you make reruns reproducible?|Fixed cutoff date, run metadata|
|How do you protect sensitive columns?|IAM, Policy Tags, Dynamic Masking|
|How do you optimize large JOINs?|Filter pushdown, join strategy, data skew|

# **8. 我建议你最终在简历中这样写**

简历不要写太多技术实现细节。用三条 bullet 就够了。

**BigQuery Cost Optimization & Query Performance Engineering**

- Identified and resolved inefficient BigQuery scans in nightly transaction-processing pipelines by investigating multi-layer logical views, de-identification expressions, and underlying partitioning/clustering configurations.
    
- Refactored SQL predicates across multiple jobs to leverage original physical partition and clustering columns, introducing explicit date boundaries and optimizing frequently executed MAX-date lookup queries.
    
- Validated performance improvements through BigQuery execution plans, bytes processed, slot usage, and job metadata, while ensuring data consistency, access-control semantics, and downstream scoring results remained unchanged; contributed to approximately **$20K in annual cloud computing cost savings**.
    

# **9. 最后：这个故事最值得强化的五个技术细节**

我认为你准备面试时，应该优先掌握下面五个点。

1

**CASE WHEN 与 Partition Pruning**

这是你发现问题的核心。必须理解表达式为什么可能阻碍优化器识别原始物理分区字段，而不是简单背诵 CASE WHEN 会导致全表扫描。

2

**MAX() 与扫描量**

理解聚合结果只有一行，不代表输入扫描只有一行。明确分区过滤才是减少扫描范围的关键。

3

**Partitioning + Clustering**

能够解释月分区、source extraction、owning account 的物理布局，以及 clustering column order 对 block pruning 的影响。

4

**Data Correctness + Security**

这是你的工程能力体现。性能优化不能改变数据范围、NULL 语义、脱敏规则和下游结果。

5

**Cost Measurement**

能够解释 $20K 是如何计算的，以及 bytes processed、bytes billed、slot milliseconds 和实际账单之间的关系。