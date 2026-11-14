# **Part 14. 荷兰 Data Engineer 面试题库**

## **P1 — 必须能够流畅回答**

### **Q1. What is Apache Iceberg?**

**考察点：** Iceberg 的定位，以及它与 Parquet、Spark 的区别。

中文理解：

Apache Iceberg 是一种 Open Table Format，用于管理数据湖中的大型分析表。

它解决了传统 Data Lake 中的一些问题：

- 缺乏可靠的 ACID Transactions。
    
- 并发读写管理困难。
    
- Schema Evolution 不够灵活。
    
- Partition Evolution 不方便。
    
- 缺乏可靠的 Time Travel。
    
- 不同计算引擎之间难以共享表数据。
    

需要区分：

|Technology|Responsibility|
|---|---|
|Iceberg|Table Format|
|Parquet|File Format|
|Spark|Compute Engine|
|S3|Object Storage|
|Polaris|Catalog Implementation|

**English Interview Answer:**

Apache Iceberg is an open table format designed for large-scale analytical datasets in data lakes.

It provides features such as ACID transactions, schema evolution, partition evolution, time travel and reliable concurrent writes.

Unlike traditional data lakes where files are managed independently, Iceberg maintains table metadata and snapshots to provide a consistent view of the data.

It is also engine-independent, allowing different query engines such as Spark and Trino to access the same table.

### **Q2. Explain the Iceberg architecture.**

**考察点：** 是否理解 Metadata 层级，而不只是知道 Iceberg 使用 Parquet。

中文理解：

Iceberg 的核心是 Metadata Hierarchy：

[Apache Iceberg vs Delta Lake vs Hudi: Table Formats Compared for Data Engineering | PipeCode Blog | PipeCode](https://images.openai.com/static-rsc-4/T8Z8eGpP8ZpT765zqqzM7Pe_DJc9fJQ1ZSYySpcbUAzHbt-tXRfserJtBI7kPXek-kL5lVIc_w9tCXxruPRiot9hHMgucMVGsjfIbL81Eh8IReTJRfHWIJWehyBF1dYX9gkyxTBxVe3EH_DSFMLRNLcwVKhYyqvw1xaISHATdmI?purpose=inline)

[pipecode.ai](https://pipecode.ai/blogs/apache-iceberg-vs-delta-lake-vs-hudi-table-formats?utm_source=chatgpt.com)

```
Catalog
   |
   v
Metadata JSON
   |
   v
Snapshot
   |
   v
Manifest List
   |
   v
Manifest Files
   |
   v
Data Files / Delete Files
   |
   v
Parquet / Avro / ORC
```

每一层的作用：

|Component|Responsibility|
|---|---|
|Catalog|保存表的当前 Metadata Location|
|Metadata JSON|保存表结构、Schema、Partition Specs、Snapshots 等|
|Snapshot|代表表在某个时间点的数据状态|
|Manifest List|引用该 Snapshot 使用的 Manifest|
|Manifest|记录 Data Files 和 Delete Files 的元数据|
|Data Files|实际数据|
|Delete Files|记录需要删除的行|

**English Interview Answer:**

Iceberg uses a metadata hierarchy to manage table data.

The catalog stores the current metadata location of a table.

The metadata JSON contains information such as schemas, partition specifications, snapshots and table properties.

Each snapshot references a manifest list, which points to manifest files.

The manifests contain metadata about data files and delete files, including file paths, partition values, record counts and column statistics.

The actual records are stored in data files, commonly using Parquet.

This architecture allows Iceberg to provide consistent reads, time travel and efficient file pruning without scanning every data file.

### **Q3. What is the difference between a Snapshot, Manifest and Manifest List?**

**考察点：** Iceberg 最核心的内部结构。

|Component|Meaning|
|---|---|
|Snapshot|一个完整的表数据状态|
|Manifest List|当前 Snapshot 使用的 Manifest 清单|
|Manifest|具体 Data Files / Delete Files 的清单|

举例：

```
Snapshot 100
    |
    v
Manifest List 100
    |
    +---- Manifest A
    |        +---- file1.parquet
    |        +---- file2.parquet
    |
    +---- Manifest B
             +---- file3.parquet
```

当新增数据时：

```
Snapshot 100
    |
    v
Snapshot 101
    |
    v
New Manifest List
    |
    +---- Existing Manifest A
    +---- Existing Manifest B
    +---- New Manifest C
```

Iceberg 可以复用仍然有效的 Manifest，而不需要每次重新生成全部元数据。

**English Interview Answer:**

A snapshot represents the state of an Iceberg table at a particular point in time.

A manifest list belongs to a snapshot and references the manifests used by that snapshot.

A manifest contains metadata about individual data files and delete files, including their locations, partition values and statistics.

In short, a snapshot represents the table state, a manifest list organizes the manifests, and manifests describe the actual files.

### **Q4. How does Iceberg support ACID transactions?**

**考察点：** 是否理解 Iceberg 如何在 Object Storage 上实现事务。

中文理解：

以 Append 为例：

1. Spark 写入新的 Parquet Files。
    
2. 创建新的 Manifest。
    
3. 创建新的 Manifest List。
    
4. 创建新的 Metadata JSON。
    
5. 通过 Catalog Commit 更新当前 Metadata Location。
    

关键在最后一步：

**只有成功更新 Catalog 中的 Metadata Pointer，新的 Snapshot 才会成为表的当前状态。**

因此读者不会看到尚未提交的半成品表状态。

四个 ACID 特性：

|Property|Iceberg Implementation|
|---|---|
|Atomicity|原子提交 Metadata Pointer|
|Consistency|保持 Table Metadata 和 Schema 约束的一致性|
|Isolation|Snapshot Isolation|
|Durability|已提交数据和 Metadata 的持久化依赖底层 Storage 和 Catalog|

**English Interview Answer:**

Iceberg implements ACID transactions through atomic metadata commits.

When a writer modifies a table, it first writes new data files and metadata files.

It then attempts to commit the new metadata through the catalog.

The catalog updates the current metadata pointer atomically.

Readers continue to access a consistent snapshot while the writer prepares the new version.

Iceberg also uses optimistic concurrency control to handle concurrent writers.

The transaction isolation model allows readers to see a consistent table snapshot rather than partially committed changes.

### **Q5. Explain Optimistic Concurrency Control.**

**考察点：** 并发写入和 Commit Conflict。

中文理解：

OCC 假设冲突不会经常发生，所以允许多个 Writer 同时进行工作。

例如：

```
Initial Snapshot: S1

Writer A reads S1
Writer B reads S1

Writer A writes data
Writer B writes data

Writer A commits S2
Writer B tries to commit
```

Writer B 发现当前 Metadata 已经从 S1 变成 S2。

它需要检查自己的提交是否仍然有效。

- 如果没有数据冲突，可以 Refresh Metadata 并 Retry。
    
- 如果存在真实数据冲突，可能需要重新执行操作。
    

**English Interview Answer:**

Optimistic concurrency control allows multiple writers to work concurrently without locking the entire table.

Each writer reads the current table snapshot and prepares its changes independently.

When committing, the writer checks whether the table metadata has changed since it started.

If another writer has committed, Iceberg validates whether the new changes conflict with the existing changes.

If there is no conflict, the operation may be retried against the latest metadata.

If there is a real data conflict, the transaction may need to be re-executed.

### **Q6. What is Schema Evolution?**

**考察点：** Schema 变化时如何保证历史数据可读。

中文理解：

Schema Evolution 允许修改表结构，而不需要重新写入所有历史文件。

例如：

原始 Schema：

```
id BIGINT
name STRING
```

新增字段：

```
ALTER TABLE catalog.db.users
ADD COLUMN email STRING;
```

Iceberg 使用 Field ID 识别列，而不单纯依赖列名和列的位置。

因此：

- Add Column。
    
- Drop Column。
    
- Rename Column。
    
- Reorder Columns。
    
- Widen Data Types。
    

可以在符合类型兼容性规则的情况下进行。

**English Interview Answer:**

Schema evolution allows an Iceberg table to change its schema without requiring a full rewrite of historical data files.

Iceberg uses stable field IDs to identify columns rather than relying only on column names or positions.

For example, we can add, drop or rename columns while preserving the relationship between the logical schema and existing data files.

This is particularly useful in production pipelines where source systems evolve over time.

### **Q7. What is Partition Evolution?**

**考察点：** 是否理解 Iceberg 与传统 Hive Partitioning 的重要区别。

中文理解：

假设原来：

```
PARTITIONED BY (days(event_time))
```

后来查询量增加，需要进一步按 customer_id 分桶：

```
PARTITIONED BY (
    days(event_time),
    bucket(32, customer_id)
)
```

Iceberg 可以更新 Partition Spec，而不必立刻重写历史数据。

不同文件可以使用不同的 Partition Spec。

查询时 Iceberg 会根据每个文件对应的 Partition Spec 进行处理。

**English Interview Answer:**

Partition evolution allows us to change the partitioning strategy of an Iceberg table without rewriting all existing data.

For example, we may initially partition by event date and later introduce bucketing based on customer ID.

Iceberg maintains different partition specifications for historical and newly written files.

The query engine understands these specifications and can correctly read data across different partition layouts.

This makes partition management much more flexible than traditional Hive-style partitioning.

### **Q8. What is the difference between Copy-on-Write and Merge-on-Read?**

**考察点：** Update / Delete 的实现机制和性能取舍。

[Deep Dive into Apache Iceberg Architecture: The Three Layers That Power Your Lakehouse | by Vedprakash | Snowflake Builders Blog: Data Engineers, App Developers, AI, & Data Science | Apr, 2026 | Medium](https://images.openai.com/static-rsc-4/bfkejxTJW4FO99YD54rADdF805nZ-RIH4q-8G9GaB0qLw0kbJ1oteNYuvzyS89GFJ0r6vYER4_D-81ANXk34F9jkZvngPg2fHfvZ1Q0C7RaEDIXFY8w17liQwyjkirHHVBePGv9zaWF_rFMfWTpvaaGUUqLTkGnLy_v9RWkybaQ?purpose=inline)

**Copy-on-Write**

重写受影响的数据文件

[Understanding Apache Iceberg's Consistency Model Part 1 — Jack Vanlightly](https://images.openai.com/static-rsc-4/GRuE4NKot9dv6XgGFoJFWYkS7iGOvNL5Qi-_RNG7OdI8dS3KZtsMbMgtxeij_Pd1QFZjSaveT0ba_f5z4SGxCMJBE5-EKqYj4boaodW6MHYUC91IYhFo4v8taS-N7B1zv5rc6gVxEtcAV_k9CWfaVd6aXjxEDg6woJzTq8M2Yn4?purpose=inline)

**Merge-on-Read**

写入 Delete Files，读取时合并

|Comparison|CoW|MoR|
|---|---|---|
|Update|Rewrite data files|Write delete files + new data|
|Write Cost|Higher|Usually lower|
|Read Cost|Usually lower|May be higher|
|Best For|Read-heavy|Write-heavy|
|Compaction|Data rewrite|Data and delete-file merge|

**English Interview Answer:**

Copy-on-Write rewrites the affected data files when records are updated or deleted.

It generally provides better read performance because queries do not need to apply additional delete files.

Merge-on-Read writes delete files and new data files without immediately rewriting all affected data files.

This reduces write amplification but can increase read complexity.

I would choose Copy-on-Write for read-heavy workloads and Merge-on-Read for workloads with frequent updates and deletes, depending on the query and maintenance requirements.

### **Q9. How does Iceberg perform query pruning?**

**考察点：** Metadata 如何帮助提高查询性能。

中文理解：

假设：

```
SELECT *
FROM orders
WHERE event_date = '2026-11-14'
  AND amount > 1000;
```

Iceberg 可以在多个层面过滤：

1. Partition Pruning。
    
2. Manifest Pruning。
    
3. Data File Pruning。
    
4. Parquet Row Group Filtering。
    

例如 Manifest 记录：

```
File A:
amount min = 10
amount max = 100

File B:
amount min = 200
amount max = 500

File C:
amount min = 900
amount max = 2000
```

查询 `amount > 1000` 时，A 和 B 可以被跳过。

**English Interview Answer:**

Iceberg uses metadata-based pruning to reduce the amount of data scanned.

First, it performs partition pruning based on the table's partition specifications.

Then, it uses manifest-level partition information and file-level column statistics, such as minimum and maximum values, to eliminate irrelevant data files.

Finally, the underlying Parquet reader can use row-group statistics to skip unnecessary data.

This reduces storage I/O and improves query performance.

### **Q10. How do you solve the Small Files Problem?**

**考察点：** 是否能从写入和维护两个角度优化生产环境。

中文理解：

Small Files 的来源：

- Streaming Micro-batches 过于频繁。
    
- Spark Task 数量过多。
    
- Partition 数量过多。
    
- 每个分区写入的数据量太少。
    

解决：

1. 调整 Streaming Trigger。
    
2. 调整 Target File Size。
    
3. 使用合理的 Write Distribution。
    
4. 执行 Compaction。
    
5. 监控文件大小分布。
    

**English Interview Answer:**

Small files increase metadata overhead, file-opening operations and query planning costs.

I would first investigate the file size distribution and the ingestion pattern.

Then I would optimize the write process by adjusting the target file size, Spark partitioning and write distribution mode.

For existing small files, I would schedule Iceberg data-file compaction using the binpack strategy.

I would also monitor file sizes and ingestion frequency to prevent the issue from recurring.

## **P2 — 应该能够回答**

### **Q11. What is the difference between Iceberg V1, V2 and V3?**

**考察点：** Iceberg Table Format Version 的演进。

|Feature|V1|V2|V3|
|---|---|---|---|
|Snapshot|Yes|Yes|Yes|
|Schema Evolution|Yes|Yes|Yes|
|Partition Evolution|Yes|Yes|Yes|
|Row-level Delete Files|No|Yes|Yes|
|Equality Delete|No|Yes|Yes|
|Position Delete|No|Yes|Legacy compatibility|
|Deletion Vectors|No|No|Yes|
|Row Lineage|No|No|Yes|
|Additional Data Types|No|No|Yes|

主要区别：

- V1：基础 Iceberg Table Format。
    
- V2：引入 Row-level Deletes，支持更灵活的 Update / Delete。
    
- V3：引入 Deletion Vectors、Row Lineage、新的数据类型和其他能力。
    

注意：V3 使用 Deletion Vectors 作为新的 Position Delete 表达方式，不能再向 V3 表写入新的 Position Delete Files。升级后的旧 Position Delete Files 仍然可以存在，但需要按规范逐步转换。

Apache Iceberg™+2

**English Interview Answer:**

Iceberg V1 provides the basic table format capabilities, including snapshots, schema evolution and partition evolution.

V2 introduced row-level deletes through position delete files and equality delete files, allowing engines to perform updates and deletes without rewriting entire tables.

V3 introduced additional capabilities such as deletion vectors, row lineage, new data types and default values.

The main evolution is from basic analytical table management towards more advanced row-level change tracking and data management.

### **Q12. What is the difference between Position Delete and Equality Delete?**

**考察点：** Delete File 内部如何定位需要删除的记录。

**Position Delete：**

根据 Data File Path 和 Row Position 定位记录。

例如：

```
file_path: orders-001.parquet
pos: 25

file_path: orders-002.parquet
pos: 100
```

意思是删除：

```
orders-001.parquet 第 25 行
orders-002.parquet 第 100 行
```

**Equality Delete：**

根据一个或多个字段的值定位记录。

例如：

```
id = 1001
id = 1002
```

表示删除满足这些 Key 值的记录。

|Comparison|Position Delete|Equality Delete|
|---|---|---|
|Identification|File Path + Row Position|Column Values|
|Primary Key Required|No|Uses equality fields|
|Scope|Specific data-file rows|Matching values across applicable files|
|Typical Use|Row-level deletion|CDC / Key-based deletion|

注意：Equality Delete 并不要求必须使用数据库意义上的 Primary Key，但需要定义用于匹配的 Equality Fields。

**English Interview Answer:**

Position deletes identify rows using the data file path and row position.

Equality deletes identify rows using the values of one or more columns.

Position deletes are useful when the engine knows exactly which physical rows need to be removed.

Equality deletes are useful when changes are expressed using business keys, such as customer IDs.

Both mechanisms allow Iceberg to support row-level deletes without necessarily rewriting the original data files.

### **Q13. How does Iceberg handle concurrent writes?**

**考察点：** 多个 Spark Jobs 同时写同一张表。

中文理解：

Iceberg 使用 Optimistic Concurrency Control。

例如：

```
Writer A reads Snapshot 10
Writer B reads Snapshot 10

Writer A commits Snapshot 11
Writer B attempts commit
```

此时 Writer B 需要：

1. Refresh 最新 Metadata。
    
2. 检查提交是否冲突。
    
3. 如果没有冲突，尝试重新提交。
    
4. 如果有真实数据冲突，重新执行相应的数据操作。
    

需要注意：

- Append 与 Append 通常比较容易并发成功。
    
- Overwrite 与其他写入可能产生冲突。
    
- MERGE 可能因为读取和修改了相同的数据文件而产生冲突。
    
- Catalog 负责协调 Metadata Commit。
    

**English Interview Answer:**

Iceberg uses optimistic concurrency control to support concurrent writers.

Each writer reads a snapshot, prepares its changes and attempts to commit a new snapshot.

If another writer commits first, Iceberg validates whether the current operation conflicts with the committed changes.

If the operation is still valid, the writer can refresh the metadata and retry the commit.

If there is a real conflict, the operation may need to be re-executed.

For production workloads, I would also design idempotent jobs and avoid unnecessary overlapping overwrite operations.

### **Q14. What is the difference between Branch and Tag?**

**考察点：** Iceberg Versioning 和 WAP。

|Feature|Branch|Tag|
|---|---|---|
|Reference|Snapshot|Snapshot|
|Mutable|Yes|No|
|Can Advance|Yes|No|
|Typical Use|Development / WAP|Audit / Release|
|Retention|Configurable|Configurable|

例如：

```
ALTER TABLE catalog.db.orders
CREATE BRANCH dev_branch;
```

```
ALTER TABLE catalog.db.orders
CREATE TAG release_v1;
```

Branch 可以随着新的提交向前移动。

Tag 则固定指向某一个 Snapshot。

注意：Tag 本身不可移动，但可以删除并重新创建。

**English Interview Answer:**

A branch is a mutable reference to a snapshot that can advance as new commits are made.

A tag is an immutable reference to a specific snapshot.

I would use branches for development, testing and write-audit-publish workflows, while tags are useful for releases, audit checkpoints and reproducibility.

### **Q15. What is WAP?**

**考察点：** 如何安全地发布生产数据。

WAP = Write-Audit-Publish。

```
Write
  |
  v
WAP Branch
  |
  v
Audit / Validation
  |
  +---- Failed
  |       |
  |       v
  |    Do not publish
  |
  +---- Passed
          |
          v
     Publish to Main
```

步骤：

1. 在独立 Branch 写入数据。
    
2. 执行数据质量检查。
    
3. 验证业务指标。
    
4. 发布到 Main Branch。
    
5. 失败则保留生产 Main 不变。
    

**English Interview Answer:**

WAP stands for Write-Audit-Publish.

It allows us to write data into a separate branch without immediately exposing it to production consumers.

We first perform data quality checks, validate business metrics and verify that the data is correct.

If all checks pass, we publish the changes to the production branch.

This reduces the risk of publishing incorrect data.

### **Q16. What is the difference between a Catalog and Object Storage?**

**考察点：** 是否理解 Iceberg 的 Metadata Management。

|Catalog|Object Storage|
|---|---|
|Manages table registration|Stores physical files|
|Stores current metadata location|Stores Metadata JSON|
|Coordinates metadata commits|Stores Manifest Files|
|Provides namespace/table discovery|Stores Parquet Files|
|May provide access control|Provides storage-level access control|

例如：

```
Polaris Catalog
      |
      v
s3://bucket/warehouse/db/orders/metadata/v10.metadata.json
      |
      v
S3
      |
      +-- metadata files
      +-- manifest files
      +-- parquet files
```

Catalog 不等于 Object Storage。

**English Interview Answer:**

A catalog manages table registration, namespaces and the current metadata location.

Object storage, such as Amazon S3 or Azure Data Lake Storage, stores the physical table files.

In an Iceberg architecture, the catalog tells query engines where to find the current table metadata, while object storage contains the actual metadata and data files.

The catalog and storage work together but have different responsibilities.

### **Q17. How would you implement CDC with Debezium and Kafka?**

**考察点：** 是否能设计完整的数据采集流程。

架构：

```
PostgreSQL
    |
    v
WAL
    |
    v
Debezium
    |
    v
Kafka
    |
    v
Spark Structured Streaming
    |
    v
Iceberg Bronze
    |
    v
Deduplication / MERGE
    |
    v
Iceberg Silver
```

具体步骤：

1. PostgreSQL 开启 Logical Replication。
    
2. Debezium 读取 WAL。
    
3. CDC Events 发送到 Kafka。
    
4. Schema Registry 管理消息 Schema。
    
5. Spark 消费 Kafka Events。
    
6. 处理重复消息和乱序事件。
    
7. 写入 Iceberg Bronze。
    
8. 使用 MERGE 更新 Silver。
    

**English Interview Answer:**

I would enable logical replication in PostgreSQL and use Debezium to capture changes from the write-ahead log.

Debezium would publish CDC events to Kafka, with Schema Registry managing the event schemas.

Spark Structured Streaming would consume the events and write them into an Iceberg Bronze table.

A downstream transformation would deduplicate the events and apply inserts, updates and deletes using MERGE INTO.

I would also implement checkpointing, source-offset tracking, monitoring and idempotent processing to ensure reliable ingestion.

### **Q18. How do you maintain an Iceberg table?**

**考察点：** 生产环境的日常维护。

需要掌握六个方面：

|Maintenance|Purpose|
|---|---|
|Rewrite Data Files|Compaction|
|Rewrite Manifests|Reduce metadata overhead|
|Expire Snapshots|Remove expired history|
|Remove Orphan Files|Clean unreferenced files|
|Delete File Compaction|Reduce delete-file overhead|
|Monitoring|Detect performance degradation|

示例：

```
CALL catalog.system.rewrite_data_files(
    table => 'db.orders'
);
```

```
CALL catalog.system.rewrite_manifests(
    table => 'db.orders'
);
```

```
CALL catalog.system.expire_snapshots(
    table => 'db.orders',
    older_than => TIMESTAMP '2026-11-01 00:00:00'
);
```

**English Interview Answer:**

I would establish a regular maintenance strategy based on the table's ingestion and query patterns.

First, I would monitor file sizes and perform data-file compaction to reduce small files.

Second, I would rewrite manifests when metadata overhead becomes significant.

I would also expire old snapshots according to retention requirements and remove orphan files using a safe cutoff time.

Finally, I would monitor delete files, metadata growth and query performance to determine when additional maintenance is needed.

### **Q19. How do you investigate slow Spark queries?**

**考察点：** Spark 和 Iceberg 综合性能排查。

建议按照以下顺序：

**Step 1 — Execution Plan**

```
EXPLAIN FORMATTED
SELECT *
FROM orders
WHERE event_date = '2026-11-14';
```

检查：

- PartitionFilters。
    
- PushedFilters。
    
- ReadSchema。
    
- Exchange。
    
- Join Strategy。
    

**Step 2 — Spark UI**

检查：

- Input Bytes。
    
- Shuffle Read / Write。
    
- Task Duration。
    
- Data Skew。
    
- Spill。
    
- Executor Memory。
    

**Step 3 — Iceberg Metadata**

检查：

- File Size Distribution。
    
- Manifest Count。
    
- Snapshot Count。
    
- Delete Files。
    
- Partition Distribution。
    

**Step 4 — Optimization**

根据瓶颈选择：

- Compaction。
    
- Partition Optimization。
    
- Sort。
    
- Broadcast Join。
    
- Adaptive Query Execution。
    
- Shuffle Optimization。
    

**English Interview Answer:**

I would start by examining the physical execution plan using EXPLAIN FORMATTED.

I would check whether partition pruning and predicate pushdown are working as expected and whether the query reads unnecessary columns.

Next, I would use Spark UI to investigate shuffle volume, task duration, data skew, memory spills and executor utilization.

I would also inspect Iceberg metadata to identify small files, excessive manifests or delete-file accumulation.

Based on the bottleneck, I would optimize the table layout, Spark configuration or query logic.

### **Q20. How do you implement idempotent ingestion?**

**考察点：** Pipeline 重试时如何避免重复数据。

中文理解：

Idempotency 的意思是：

同一批输入执行一次或多次，最终结果应该一致。

例如：

```
Batch ID = 20261114_001
```

如果 Airflow 因为超时重新执行，不应该将同一批数据重复 Append。

常见实现：

1. Batch ID Tracking。
    
2. Unique Event ID。
    
3. Deduplication。
    
4. MERGE INTO。
    
5. Partition Overwrite。
    
6. Transactional Commit Management。
    

**English Interview Answer:**

Idempotency ensures that processing the same input multiple times produces the same final result.

I would assign a unique batch ID or event ID to each incoming dataset.

For CDC workloads, I would deduplicate events using stable identifiers and source ordering information.

For batch workloads, I could use partition overwrite or MERGE INTO instead of blindly appending the same data.

I would also maintain ingestion metadata so that retries can be handled safely.

## **P3 — 加分题**

### **Q21. Explain the Iceberg REST Catalog commit protocol.**

**考察点：** Iceberg 如何实现跨引擎 Catalog Integration。

中文理解：

REST Catalog 提供标准 HTTP API，使 Spark、Trino 等不同计算引擎可以通过统一接口访问 Catalog。

典型流程：

```
Spark
  |
  | Load Table
  v
REST Catalog
  |
  v
Current Metadata Location
  |
  v
Object Storage

Spark writes new data files
  |
  v
Creates new metadata
  |
  v
REST Catalog Commit
  |
  v
Validate Requirements
  |
  v
Update Metadata Pointer
```

REST Commit 可能包含：

- Requirements：提交前需要满足的条件。
    
- Updates：提交需要执行的 Metadata 更新。
    

例如，要求当前 Metadata Location 仍然是 Writer 读取时的版本。

如果另一个 Writer 已经提交，Catalog 就可以拒绝不符合条件的 Commit。

**English Interview Answer:**

The Iceberg REST Catalog provides a standard HTTP-based interface for managing Iceberg tables across different compute engines.

When a writer commits changes, it sends commit requirements and metadata updates to the catalog.

The requirements describe the expected table state, while the updates describe the changes to be applied.

The catalog validates these requirements and atomically updates the table's metadata location if the commit is valid.

This enables multiple engines to share a consistent table catalog without relying on engine-specific metastore implementations.

### **Q22. What are the requirements and updates in REST commits?**

**考察点：** 是否理解 REST Catalog 的提交细节。

Requirements 用来检查当前状态是否符合预期。

例如：

```
Assert table UUID
Assert current metadata location
Assert reference snapshot ID
```

Updates 用来描述希望修改什么。

例如：

```
Add Snapshot
Set Snapshot Reference
Add Schema
Set Properties
```

逻辑：

```
Writer sends:
    Requirements
    Updates
          |
          v
Catalog validates
          |
          +---- Failed -> Reject
          |
          +---- Passed -> Commit
```

**English Interview Answer:**

Commit requirements are preconditions that the catalog must validate before applying a commit.

For example, a writer may assert that the table UUID and current metadata location have not changed.

Commit updates describe the metadata changes that the writer wants to apply, such as adding a snapshot or updating table properties.

The catalog validates the requirements and applies the updates atomically.

This prevents writers from silently overwriting changes made by other writers.

### **Q23. How do you manage multiple engines sharing one Iceberg table?**

**考察点：** Multi-engine Lakehouse Architecture。

例如：

```
          Shared S3
              |
         Iceberg Table
              |
       Shared Catalog
              |
       +------+------+
       |             |
     Spark          Trino
       |             |
     ETL          Analytics
```

需要考虑：

1. 所有 Engine 使用兼容的 Iceberg Format Version。
    
2. 使用兼容的 Catalog 实现。
    
3. 不同引擎支持的 SQL 和 Iceberg Features 可能不同。
    
4. 统一 Schema 和 Partition Management。
    
5. 并发写入必须遵循相同的 Catalog Commit Protocol。
    
6. 统一权限和访问控制。
    
7. 避免某个引擎执行其他引擎不支持的操作。
    

**English Interview Answer:**

I would use a shared Iceberg-compatible catalog and object storage so that multiple engines can access the same tables.

For example, Spark could handle ETL and streaming ingestion, while Trino could support interactive SQL queries.

I would ensure that all engines support compatible Iceberg table versions and catalog protocols.

I would also establish governance rules for schema changes, concurrent writes, permissions and table maintenance.

### **Q24. How does Snapshot Expiration interact with Branches and Tags?**

**考察点：** 历史版本的生命周期管理。

中文理解：

Snapshot Expiration 并不是简单地删除所有超过指定日期的 Snapshot。

Iceberg 会考虑：

- 当前 Snapshot。
    
- Branch References。
    
- Tag References。
    
- Branch / Tag Retention。
    
- 最小 Snapshot 保留数量。
    

例如：

```
Snapshot 1
    |
Snapshot 2
    |
Snapshot 3
    |
Snapshot 4 (Main)
```

如果 Tag 指向 Snapshot 2：

```
prod_v1 -> Snapshot 2
```

那么即使 Snapshot 2 已经很旧，也需要考虑 Tag 对它的引用和保留策略。

**English Interview Answer:**

Snapshot expiration removes snapshots that are no longer required according to the table's retention policies.

However, Iceberg also considers references such as branches and tags.

A snapshot referenced by a branch or tag may remain protected from expiration depending on the reference retention configuration.

Therefore, I would review snapshot history, branch and tag references, and retention policies before running snapshot expiration.

This is important for maintaining auditability and time-travel capabilities.

### **Q25. How do you handle schema evolution in a CDC pipeline?**

**考察点：** Source Schema、Kafka Schema、Iceberg Schema 三层管理。

中文理解：

例如 PostgreSQL 新增：

```
ALTER TABLE customers
ADD COLUMN email VARCHAR(255);
```

整个链路：

```
PostgreSQL Schema
       |
       v
Debezium Event Schema
       |
       v
Schema Registry
       |
       v
Spark Transformation
       |
       v
Iceberg Schema
```

需要处理：

- 新字段如何传递。
    
- Schema Compatibility。
    
- Nullability。
    
- 字段 Rename。
    
- 数据类型变化。
    
- 历史数据的默认值。
    

特别注意：Rename 不应该简单当成 Drop + Add，否则可能丢失原有字段的 Field ID 对应关系。

**English Interview Answer:**

I would manage schema evolution across the source database, Kafka message schema and Iceberg table schema.

When the source schema changes, Debezium captures the updated schema and Schema Registry manages the message schema version.

The Spark pipeline validates the new schema and applies the corresponding changes to the Iceberg table.

I would pay particular attention to column renames, type compatibility, nullability and backward compatibility.

I would also test the change with historical data and downstream consumers before deploying it to production.

### **Q26. How do you optimize Equality Delete workloads?**

**考察点：** 高频 CDC Update/Delete 的性能问题。

中文理解：

Equality Delete 通过字段值识别需要删除的行。

如果频繁产生 Equality Delete：

- Delete Files 可能不断增加。
    
- 查询需要应用越来越多的 Delete Records。
    
- Read Amplification 增加。
    
- Metadata 和维护开销增加。
    

解决：

1. 合理设计 Equality Fields。
    
2. 避免过小的 Delete Files。
    
3. 控制 Commit Frequency。
    
4. 定期 Rewrite Data Files。
    
5. 使用适合的 CoW / MoR 策略。
    
6. 检查引擎对 Delete Files 的支持和实现。
    

**English Interview Answer:**

Frequent equality deletes can increase read amplification because query engines need to apply delete records when reading the table.

I would monitor the number and size of delete files and evaluate whether the workload is better suited to Copy-on-Write or Merge-on-Read.

I would also schedule data-file rewrites to consolidate files and reduce accumulated delete-file overhead.

The optimal strategy depends on the update frequency, query patterns and write latency requirements.

### **Q27. How would you design a multi-engine Lakehouse?**

**考察点：** 综合架构设计。

参考架构：

```
Sources
   |
   v
Kafka / Airflow
   |
   v
Spark
   |
   v
S3 + Iceberg
   |
   +------ Spark
   |
   +------ Trino
   |
   +------ BI Tools

Shared Catalog:
Polaris / Other Iceberg REST Catalog
```

设计原则：

- Open Storage Format。
    
- Shared Catalog。
    
- Compute / Storage Separation。
    
- Independent Scaling。
    
- Centralized Governance。
    
- Schema Management。
    
- Table Maintenance。
    
- Monitoring。
    

**English Interview Answer:**

I would separate storage, metadata management and compute.

S3 would provide scalable object storage, while Iceberg would provide the open table format.

A shared REST catalog would manage table metadata and coordinate commits.

Spark would handle batch and streaming ETL, while Trino would serve interactive analytical queries.

I would also integrate orchestration, data quality, access control, monitoring and automated table maintenance.

This architecture reduces vendor lock-in and allows different compute engines to work with the same datasets.

### **Q28. What are the differences between Iceberg, Delta Lake and Hudi?**

**考察点：** Open Table Format 的技术选型。

|Feature|Iceberg|Delta Lake|Hudi|
|---|---|---|---|
|Main Focus|Open table format|Transactional lakehouse|Incremental data processing|
|Metadata|Snapshots / Manifests|Transaction Log|Timeline|
|Schema Evolution|Yes|Yes|Yes|
|Time Travel|Yes|Yes|Yes|
|Row-level Operations|Yes|Yes|Yes|
|Streaming|Engine-dependent|Strong Spark integration|Strong ingestion focus|
|Multi-engine|Strong open ecosystem|Depends on protocol and engine|Engine-dependent|

**English Interview Answer:**

Apache Iceberg, Delta Lake and Apache Hudi are all open table formats designed to provide transactional capabilities on data lakes.

Iceberg focuses on an open and engine-independent table format with features such as schema evolution, partition evolution and snapshot-based transactions.

Delta Lake provides transactional capabilities through its transaction log and has strong integration with the Databricks ecosystem.

Hudi focuses heavily on incremental data processing, upserts and CDC-oriented workloads.

I would select the format based on the existing technology stack, engine compatibility, ingestion patterns and operational requirements rather than assuming one format is always better.

### **Q29. How do you troubleshoot metadata planning overhead?**

**考察点：** 能否发现数据量不大但查询启动很慢的问题。

中文理解：

有时查询扫描的数据量不大，但是 Planning Time 非常长。

可能原因：

- Manifest 数量太多。
    
- Metadata 文件增长。
    
- Small Files 太多。
    
- Snapshot History 过多。
    
- 分区设计不合理。
    
- Manifest 中的数据文件分布不佳。
    

排查：

```
SELECT *
FROM catalog.db.orders.manifests;
```

```
SELECT *
FROM catalog.db.orders.files;
```

解决：

```
CALL catalog.system.rewrite_manifests(
    table => 'db.orders'
);
```

同时结合 Snapshot Expiration 和 Compaction。

**English Interview Answer:**

I would first compare query planning time with actual execution time.

If planning time is unusually high, I would investigate Iceberg metadata, including manifest counts, file counts, snapshot history and file distribution.

I would use the Iceberg metadata tables to identify excessive manifests or small files.

Depending on the findings, I would rewrite manifests, compact data files and expire unnecessary snapshots.

I would then compare query planning time before and after the maintenance operations.

### **Q30. How would you recover from a failed concurrent commit?**

**考察点：** 是否能区分 Commit Conflict 与 Job Failure。

中文理解：

需要区分三种情况：

**Case 1：Commit Conflict，但数据没有冲突**

Refresh Metadata，重新尝试 Commit。

**Case 2：真正的数据冲突**

重新读取最新 Snapshot，并重新执行受影响的数据操作。

**Case 3：Commit 结果不确定**

例如客户端超时，不知道 Catalog 是否已经完成 Commit。

此时不能直接盲目重跑 Append。

应该：

1. 查询当前 Metadata。
    
2. 检查 Snapshot History。
    
3. 检查 Job / Batch ID。
    
4. 判断前一次 Commit 是否成功。
    
5. 根据结果决定是否重试。
    

**English Interview Answer:**

I would first determine whether the failure was caused by a metadata commit conflict, a real data conflict or an uncertain commit outcome.

If the commit failed because another writer updated the metadata but there is no data conflict, I would refresh the table metadata and retry.

If there is a real data conflict, I would re-read the latest snapshot and re-execute the affected operation.

If the commit outcome is uncertain, I would inspect the current snapshot and ingestion metadata before retrying to avoid duplicate writes.

## **14.2 综合场景面试题：12 道生产环境问题**

这部分是实际技术面试中很重要的内容。面试官通常不会直接问 Iceberg 定义，而是给你一个业务场景，让你解释设计方案。

### **Scenario 1. Design a CDC pipeline using Iceberg.**

**Question:**

_How would you design an end-to-end CDC pipeline using Apache Iceberg?_

**回答思路：**

```
PostgreSQL
    |
    v
WAL
    |
    v
Debezium
    |
    v
Kafka
    |
    v
Spark Structured Streaming
    |
    v
Iceberg Bronze
    |
    v
Deduplication + MERGE
    |
    v
Iceberg Silver
    |
    v
Gold
```

**English Interview Answer:**

I would use Debezium to capture database changes from PostgreSQL through logical replication.

The changes would be published to Kafka, where Schema Registry would manage the event schemas.

Spark Structured Streaming would consume the events and write them into an Iceberg Bronze table.

Then, I would apply deduplication, event ordering and CDC operations using MERGE INTO to maintain the latest state in the Silver layer.

Finally, I would create Gold tables for analytical workloads.

I would also implement checkpointing, idempotency, data quality checks and monitoring.

### **Scenario 2. How do you handle late-arriving data?**

**Question:**

_How would you handle late-arriving events in an Iceberg streaming pipeline?_

**中文理解：**

例如：

```
Event A: event_time = 10:00
Event B: event_time = 10:05
Event C: event_time = 10:02
```

虽然 C 最后到达，但它的 Event Time 更早。

需要区分：

- Event Time：业务事件发生时间。
    
- Processing Time：系统处理时间。
    
- Ingestion Time：数据进入 Pipeline 的时间。
    

解决方案：

1. 使用 Event Time。
    
2. 对 Streaming Aggregation 使用 Watermark。
    
3. 对晚到数据设置允许的延迟窗口。
    
4. 对超过 Watermark 的数据，根据业务要求进行单独处理。
    
5. 对历史分区进行补数或 MERGE。
    

**English Interview Answer:**

I would distinguish between event time and processing time.

For streaming aggregations, I would use event-time processing and watermarks to define how long late events can be accepted.

Events arriving within the allowed lateness window would be processed normally.

For events arriving later, I would either send them to a late-data processing path or perform a targeted correction of the affected Iceberg partitions.

The exact strategy would depend on the business requirement and data freshness SLA.

### **Scenario 3. How do you prevent duplicate events?**

**Question:**

_How do you prevent duplicate records in an Iceberg table when Kafka delivers events more than once?_

**中文理解：**

Kafka Consumer 可能重复读取消息，不能直接依赖 Kafka Offset 保证 Iceberg 表没有重复数据。

可以使用：

- Event ID。
    
- Business Key。
    
- Source LSN。
    
- Kafka Topic + Partition + Offset。
    
- Batch ID。
    

例如：

```
MERGE INTO target t
USING deduplicated_source s
ON t.event_id = s.event_id

WHEN NOT MATCHED THEN
INSERT *;
```

注意：需要先去重 Source Dataset，不能让同一 Target Row 在同一个 MERGE 中匹配多条不确定的记录。

**English Interview Answer:**

I would assign or use a stable event identifier to detect duplicate events.

Before writing to Iceberg, I would deduplicate the incoming records using event IDs or source metadata such as Kafka partition and offset.

For CDC workloads, I would also use source ordering information such as PostgreSQL LSN.

I would then apply changes through an idempotent MERGE operation rather than blindly appending every event.

### **Scenario 4. How do you handle out-of-order CDC events?**

**Question:**

_What happens if an older update arrives after a newer update?_

**中文理解：**

假设：

```
Event 1:
id = 100
amount = 200
LSN = 100

Event 2:
id = 100
amount = 300
LSN = 200
```

如果 Event 2 先到，Event 1 后到，不能让旧数据覆盖新数据。

应该根据源数据库的顺序信息判断新旧。

例如：

```
WHEN MATCHED
 AND source.lsn > target.lsn
THEN UPDATE SET *
```

实际还需要根据事件的事务边界、Kafka Partition 和 Source Ordering 设计处理规则。

**English Interview Answer:**

I would use source ordering metadata, such as PostgreSQL LSN, to determine which event is newer.

Before applying an update, I would compare the incoming event's sequence information with the version already stored in the target table.

Only newer events should update the target record.

This prevents late-arriving older events from overwriting more recent data.

### **Scenario 5. How do you handle a source schema change?**

**Question:**

_The source database adds a new column. How would you handle it in your Iceberg pipeline?_

**中文理解：**

```
PostgreSQL
    |
    v
Debezium
    |
    v
Schema Registry
    |
    v
Spark
    |
    v
Iceberg Schema Evolution
```

步骤：

1. 检测 Source Schema Change。
    
2. 确认 Kafka Schema Compatibility。
    
3. 更新 Spark Transformation。
    
4. 执行 Iceberg ADD COLUMN。
    
5. 验证新旧数据兼容性。
    
6. 检查下游消费者。
    

**English Interview Answer:**

I would first identify the schema change from the source database.

I would validate the new Kafka message schema and ensure that it is compatible with existing consumers.

Then I would update the Spark transformation and apply the corresponding Iceberg schema evolution.

For an added column, I would use ALTER TABLE ADD COLUMN and validate how historical records are represented.

Finally, I would test downstream queries and deploy the change carefully.

### **Scenario 6. How do you optimize a 10 TB Iceberg table?**

**Question:**

_You have a 10 TB Iceberg table with poor query performance. How would you optimize it?_

**中文理解：**

不要一开始就说 Compaction。

应该先诊断：

1. 查询是否扫描过多数据？
    
2. Partition 是否合理？
    
3. 是否有 Small Files？
    
4. 是否存在 Data Skew？
    
5. 是否有过多 Delete Files？
    
6. Manifest 数量是否过多？
    

然后根据问题优化：

|Problem|Solution|
|---|---|
|Too many small files|Binpack|
|Poor data locality|Sort / appropriate clustering|
|Too many manifests|Rewrite Manifests|
|Excessive deletes|Rewrite Data Files|
|Poor partition pruning|Review partition strategy|
|Large shuffle|Optimize Spark execution|

**English Interview Answer:**

I would first analyze the query patterns and identify the actual performance bottleneck.

I would examine partition pruning, data-file sizes, manifest counts, delete files and Spark execution metrics.

If there are too many small files, I would run binpack compaction.

If the data layout is poor, I would consider sorting or changing the partition strategy.

I would also investigate shuffle, data skew and unnecessary column scans.

Finally, I would benchmark the workload before and after optimization.

### **Scenario 7. How do you recover from a failed commit?**

**Question:**

_Your Spark job fails during an Iceberg commit. How would you recover?_

**中文理解：**

不能简单认为 Job Failed 就代表 Commit Failed。

可能出现：

```
Data Files Written
       |
       v
Metadata Written
       |
       v
Catalog Commit Successful
       |
       v
Client Timeout
```

实际情况是 Commit 成功了，但客户端没有收到成功响应。

因此：

1. 检查 Snapshot History。
    
2. 检查当前 Metadata。
    
3. 判断 Commit 是否成功。
    
4. 如果成功，不重复写入。
    
5. 如果失败，重新执行安全的操作。
    
6. 清理确认不再需要的 Orphan Files。
    

**English Interview Answer:**

I would first determine whether the commit actually succeeded.

A client-side timeout does not necessarily mean that the catalog rejected the commit.

I would inspect the latest snapshot and table metadata to verify whether the expected changes were committed.

If the commit succeeded, I would avoid writing the same batch again.

If it failed, I would retry using an idempotent ingestion strategy.

I would also investigate orphan files generated by the failed operation.

### **Scenario 8. How do you manage table retention?**

**Question:**

_How would you design a retention policy for an Iceberg table?_

**中文理解：**

需要平衡：

- Storage Cost。
    
- Time Travel。
    
- Audit Requirements。
    
- Regulatory Requirements。
    
- Recovery Window。
    

例如：

```
Bronze:
    90 days of snapshots

Silver:
    30 days of snapshots

Gold:
    14 days of snapshots
```

这只是示例，不能直接作为法规或公司统一标准。

还要考虑 Branch 和 Tag 的保留。

**English Interview Answer:**

I would define retention policies based on business requirements, audit requirements and recovery objectives.

For example, Bronze tables may require longer retention because they contain raw historical data, while Gold tables may only need shorter snapshot retention.

I would use snapshot expiration to manage historical snapshots and remove orphan files to clean up unreferenced storage objects.

I would also ensure that important branches and tags are protected according to the retention policy.

### **Scenario 9. How do Spark and Trino share data?**

**Question:**

_Can Spark and Trino read and write the same Iceberg table? How does it work?_

**中文理解：**

可以，但需要：

- Shared Catalog。
    
- Shared Object Storage。
    
- Compatible Iceberg Version。
    
- Compatible Catalog Integration。
    
- 对应操作的 Engine Support。
    

例如：

```
             Polaris
                |
          Iceberg Table
                |
               S3
                |
         +------+------+
         |             |
       Spark          Trino
         |             |
        ETL          Analytics
```

**English Interview Answer:**

Yes. Spark and Trino can share the same Iceberg table through a compatible shared catalog and object storage.

Both engines use the catalog to discover the table metadata and use Iceberg metadata to read the underlying data files.

Spark can perform ETL and batch processing, while Trino can support interactive analytics.

However, I would verify that both engines support the table format version, catalog protocol and specific operations being used.

### **Scenario 10. How do you ensure production data quality?**

**Question:**

_How would you ensure the quality of data written into an Iceberg table?_

**中文理解：**

需要分层验证：

|Level|Validation|
|---|---|
|Schema|Data Types / Nullability|
|Record|Null / Duplicate / Invalid Values|
|Business|Revenue / Status / Rules|
|Pipeline|Freshness / Completeness|
|Reconciliation|Source vs Target|

可以将 Data Quality 放在 WAP 流程中。

```
Spark Write
    |
    v
WAP Branch
    |
    v
Data Quality Checks
    |
    +---- Failed -> Alert
    |
    +---- Passed -> Publish
```

**English Interview Answer:**

I would implement data quality checks at multiple levels.

At the schema level, I would validate data types and required columns.

At the record level, I would check null values, duplicate keys and invalid records.

At the business level, I would validate important metrics and business rules.

I would also monitor data freshness and completeness.

For critical production tables, I would consider using a WAP workflow so that data is validated before being published to production.

### **Scenario 11. How do you reduce S3 storage cost?**

**Question:**

_How would you optimize the storage cost of an Iceberg lakehouse on S3?_

**中文理解：**

可以从四个方面考虑：

1. Snapshot Retention。
    
2. Orphan File Cleanup。
    
3. Data File Compaction。
    
4. Storage Lifecycle Policy。
    

还需要注意：

不能直接对整个 Iceberg Warehouse 设置激进的 S3 Lifecycle Delete Policy，因为可能删除仍被 Snapshot 引用的数据文件。

**English Interview Answer:**

I would start by identifying unnecessary storage usage, including expired snapshots, orphan files, duplicate data and excessive small files.

I would use Iceberg snapshot expiration and orphan-file removal procedures to clean up files safely.

I would also evaluate S3 storage classes for older data, provided that their retrieval characteristics meet the workload requirements.

I would avoid applying aggressive lifecycle deletion rules directly to active Iceberg table files because they may still be referenced by snapshots.

### **Scenario 12. How do you manage concurrent batch and streaming writes?**

**Question:**

_Your streaming pipeline and batch pipeline write to the same Iceberg table. How would you manage this?_

**中文理解：**

首先，避免两个 Pipeline 对相同范围的数据进行冲突的 Overwrite。

例如：

```
Streaming:
    Append new events

Batch:
    Overwrite historical partitions
```

可能发生的问题：

- Concurrent Commit Conflict。
    
- Lost Updates。
    
- Duplicate Records。
    
- Snapshot Conflict。
    

解决方案：

1. 使用同一个 Catalog。
    
2. 规划写入边界。
    
3. Streaming 主要负责实时 Append。
    
4. Batch 负责明确范围的历史修正。
    
5. 使用 MERGE / Overwrite 时确保操作范围可控。
    
6. 实现 Retry 和 Idempotency。
    
7. 监控 Commit Conflicts。
    

**English Interview Answer:**

I would first define clear responsibilities for the batch and streaming pipelines.

For example, the streaming pipeline could handle new incoming events, while the batch pipeline could process historical corrections or backfills.

I would use the same catalog and ensure that all writers follow the Iceberg commit protocol.

I would avoid overlapping overwrite operations and use MERGE or targeted partition overwrites where appropriate.

I would also implement conflict handling, retries, idempotency and monitoring.

# **Part 15. 原笔记中容易记错的知识点：逐项解释与正确答案**

这一部分不只是纠错，更重要的是理解面试官可能通过这些知识点继续追问什么。

### **1. Iceberg V2 is default for new tables**

需要修正

不能认为所有新创建的 Iceberg Table 默认都是 V2。

Table Format Version 取决于：

- Iceberg Library Version。
    
- Engine Version。
    
- Catalog Configuration。
    
- Table Creation Configuration。
    

例如：

```
CREATE TABLE catalog.db.orders (
    id BIGINT
)
USING iceberg;
```

具体创建出来的 Format Version 应该通过表 Metadata 或引擎提供的属性进行确认。

**English Interview Answer:**

Iceberg V2 is commonly used for modern tables because it supports row-level deletes.

However, the default format version depends on the engine and configuration.

I would explicitly verify the table format version rather than assuming that every newly created table uses V2.

### **2. Iceberg only has V1 and V2**

过时

Iceberg 已经发展到 V3，当前官方 Format Specification 还包含 V4 的规范内容。

|Version|Main Features|
|---|---|
|V1|Basic table format|
|V2|Row-level delete files|
|V3|Deletion Vectors, Row Lineage, additional types|
|V4|Further format evolution, including changes to row-level delete representation|

特别注意：

- V3 引入 Deletion Vectors。
    
- V3 中不允许新增 Position Delete Files。
    
- V4 规范进一步限制 Equality Delete 的新写入。
    

V4 的规范存在不代表你使用的 Spark、Databricks 或 Trino 已经完整支持 V4。必须区分 Specification、正式发行版本和 Engine Support。

Apache Iceberg™+2

**English Interview Answer:**

Iceberg has evolved beyond V1 and V2.

V1 provides the basic table format, V2 introduces row-level delete files, and V3 adds deletion vectors, row lineage and additional data types.

The current format specification also includes V4.

However, format specification support and actual engine implementation support are different, so I would always check the compatibility of the specific engine and runtime.

### **3. Manifest List is one per Snapshot**

基本正确，需要补充

对于 V1–V3 的常规 Snapshot Metadata Structure：

```
Snapshot A
    |
Manifest List A

Snapshot B
    |
Manifest List B

Snapshot C
    |
Manifest List C
```

每个 Snapshot 有自己的 Manifest List。

Manifest List 可以引用旧的 Manifest Files，不需要每个 Snapshot 都重新生成所有 Manifest。

注意：V4 引入了进一步的 Metadata 结构演进，因此学习和实现时应以对应版本规范为准。

**English Interview Answer:**

In the traditional Iceberg snapshot structure, each snapshot references a manifest list.

The manifest list contains references to manifests, and manifests describe the data files and delete files belonging to that snapshot.

Different snapshots can reuse existing manifests, which reduces metadata rewriting.

### **4. All operations create a new Snapshot**

错误

不是所有 Iceberg 操作都会创建新的 Data Snapshot。

|Operation|New Data Snapshot?|
|---|---|
|Append|Yes|
|Overwrite|Yes|
|MERGE|Usually yes if data changes|
|DELETE|Yes if data changes|
|Add Column|No, metadata change|
|Rename Column|No, metadata change|
|Change Partition Spec|No, metadata change|
|Set Table Properties|No, metadata change|
|Rewrite Data Files|Yes|
|Rewrite Manifests|Metadata maintenance; does not necessarily create a data snapshot|

需要区分：

- Metadata Commit。
    
- Snapshot Commit。
    

Metadata 可以发生变化，但表的数据 Snapshot 不一定发生变化。

**English Interview Answer:**

Not every Iceberg operation creates a new data snapshot.

Data-changing operations such as append, overwrite, merge and delete generally create new snapshots.

However, metadata-only operations, such as adding a column, renaming a column or changing table properties, can update table metadata without creating a new data snapshot.

### **5. All CAS failures can simply retry**

错误且容易被追问

CAS = Compare-And-Swap。

它用于保证 Metadata Pointer 更新时的原子性。

假设：

```
Current Metadata = V1

Writer A expects V1
Writer B expects V1
```

Writer A 成功：

```
V1 -> V2
```

Writer B 的 CAS 失败。

这并不意味着 Writer B 的业务操作一定不能完成。

需要进一步区分：

|Situation|Action|
|---|---|
|Metadata changed, no data conflict|Refresh and retry commit|
|Actual data conflict|Re-execute operation|
|Unknown commit outcome|Inspect table state first|
|Repeated contention|Backoff / redesign concurrency|

**English Interview Answer:**

A failed compare-and-swap operation does not always mean that the data operation must be restarted.

If the metadata changed but there is no conflicting data modification, the writer may refresh the metadata and retry the commit.

If there is a real data conflict, the operation may need to be re-executed.

If the commit outcome is uncertain, I would inspect the latest table state before retrying to avoid duplicate writes.

### **6. Position Delete is always write expensive**

错误

Position Delete 不一定意味着必须重写整个 Data File。

它可以通过：

```
Data File
    +
Position Delete File
```

表达需要删除的行。

这种方式避免立即重写原始数据文件。

但需要：

- 生成 Delete File。
    
- 维护文件路径和行位置。
    
- 查询时应用删除信息。
    
- 后续进行维护。
    

因此需要区分：

- Delete File 写入成本。
    
- Read-time Delete Application 成本。
    
- 后续 Compaction 成本。
    

**English Interview Answer:**

Position deletes do not necessarily require rewriting the original data files.

They can record deleted rows using the data file path and row position.

This can reduce immediate write amplification, but query engines must apply the delete information when reading.

The overall performance depends on the delete volume, file layout and engine implementation.

### **7. Equality Delete is always read expensive**

错误

Equality Delete 根据字段值匹配记录。

例如：

```
customer_id = 1001
customer_id = 1002
```

读取时需要将 Equality Delete Records 应用于相关 Data Files。

可能增加：

- Delete Matching Cost。
    
- Memory Consumption。
    
- Read Amplification。
    

但不能认为它永远比 Position Delete 慢。

性能取决于：

- Equality Fields。
    
- Delete File Size。
    
- Data File Layout。
    
- Number of Deletes。
    
- Engine Implementation。
    

**English Interview Answer:**

Equality deletes identify deleted records based on one or more column values.

They can introduce additional read overhead because the query engine must match delete records against data records.

However, their performance is workload-dependent.

I would evaluate the number of delete records, equality fields, data layout and engine implementation before deciding which delete strategy is better.

### **8. Iceberg is always better than Delta**

错误

Iceberg 和 Delta Lake 都是优秀的 Lakehouse Table Format。

|Consideration|Iceberg|Delta Lake|
|---|---|---|
|Open ecosystem|Strong|Strong|
|Metadata|Snapshot / Manifest|Transaction Log|
|Databricks integration|Supported|Native ecosystem integration|
|Multi-engine|Broad support|Depends on protocol and engine|
|Schema Evolution|Yes|Yes|
|Time Travel|Yes|Yes|

不能单纯根据技术名称判断优劣。

例如：

- 如果公司主要使用 Databricks，Delta Lake 可能更自然。
    
- 如果公司需要多个计算引擎共享开放表格式，Iceberg 是非常值得考虑的方案。
    
- 如果已有 Hudi CDC 架构，也要评估迁移成本。
    

**English Interview Answer:**

Neither Iceberg nor Delta Lake is universally better.

Iceberg is attractive for open, multi-engine lakehouse architectures.

Delta Lake provides strong integration with the Databricks ecosystem.

I would evaluate engine compatibility, existing infrastructure, operational complexity, performance requirements and vendor lock-in before selecting a table format.

### **9. Target partition size is 1–100 GB**

需要区分概念

这里容易把三个概念混淆：

|Concept|Meaning|
|---|---|
|Partition Size|一个逻辑分区的数据量|
|File Size|单个 Parquet 文件大小|
|Target File Size|希望写入的文件目标大小|

例如：

```
Partition: 50 GB

Files:
    256 MB
    256 MB
    256 MB
    ...
```

Partition 可以很大，而单个 File Size 可以比较小。

Iceberg 并没有规定所有表必须采用固定的 Partition Size。

需要根据查询、数据量和分布设计。

**English Interview Answer:**

Partition size and data-file size are different concepts.

A partition may contain multiple data files, and the optimal size depends on the workload.

I would choose partitioning based on query filters and data distribution, while controlling individual file sizes to avoid small-file overhead.

### **10. Z-Order is native Iceberg sorting**

需要修正

Z-Order 是一种多维数据聚类技术。

它通过将多个维度映射到空间填充曲线，尽量让相关数据在物理存储上接近。

但不能将 Z-Order 当成所有 Iceberg 实现都原生支持的通用 SQL 功能。

需要区分：

- Iceberg Sort Order。
    
- Engine-specific Z-Order。
    
- Databricks 的 ZORDER 实现。
    

Iceberg 本身支持 Sort Order 和排序相关的文件重写机制，具体 Z-Order 能力依赖引擎。

**English Interview Answer:**

Z-Order is a multi-dimensional data clustering technique that can improve data skipping for queries filtering on multiple columns.

However, it is not a universal native Iceberg feature supported identically by every engine.

Iceberg supports sort orders, while specific Z-Order implementations depend on the compute engine.

### **11. V-Order is an Iceberg feature**

错误

V-Order 是 Microsoft Fabric 生态中的 Parquet 文件优化布局。

它主要针对 Fabric 的读取和存储场景进行优化。

它不是 Apache Iceberg Table Format 的核心规范功能。

需要区分：

```
Iceberg = Table Format

Parquet = File Format

V-Order = Parquet Layout Optimization
```

**English Interview Answer:**

V-Order is a Parquet optimization associated with the Microsoft Fabric ecosystem.

It optimizes the physical layout of Parquet files for particular read workloads.

It is not a core Iceberg table-format feature.

### **12. 8 MB is always the default Manifest size**

错误

Manifest File Size 是可配置的，也会受到不同 Iceberg 版本和写入引擎的影响。

不要把 8 MB 当成固定规范。

应该重点理解：

- Manifest 数量太多会增加 Planning Overhead。
    
- Manifest 太大也可能影响管理和重写成本。
    
- Rewrite Manifests 可以优化 Manifest Layout。
    

**English Interview Answer:**

There is no universal manifest size that applies to every Iceberg engine and version.

Manifest size is influenced by configuration and workload characteristics.

I would monitor manifest counts and metadata planning time, then use manifest rewriting when necessary.

### **13. Snapshot Expiration deletes all old data**

错误

Snapshot Expiration 删除的是不再需要保留的 Snapshot References 和相关 Metadata。

底层 Data Files 只有在不再被保留的 Snapshot 或其他引用使用时，才可能成为清理对象。

还需要考虑：

- Current Snapshot。
    
- Branches。
    
- Tags。
    
- Retention Requirements。
    
- Minimum Snapshots to Keep。
    

**English Interview Answer:**

Snapshot expiration removes snapshots that are no longer required according to the retention policy.

It does not simply delete every old data file.

Iceberg must preserve files that are still referenced by retained snapshots or protected references.

Files that are no longer referenced can become eligible for cleanup.

### **14. Orphan Files can be deleted immediately**

错误

Orphan Files 指没有被有效 Table Metadata 引用的文件。

但是正在执行的 Spark Job 可能已经写入文件，还没有提交 Metadata。

例如：

```
10:00 Spark Job starts
10:05 Parquet file written
10:06 Orphan cleanup starts
10:10 Spark commits
```

如果 10:06 就删除文件，可能导致后续 Commit 引用已经被删除的文件。

因此应该：

- 设置安全的 `older_than`。
    
- 避免在活跃写入期间误清理。
    
- 考虑最长 Job Runtime。
    
- 考虑 Retry 和 Commit 延迟。
    

**English Interview Answer:**

Orphan files should not be deleted immediately.

A running job may have written data files that are not yet referenced by committed table metadata.

I would use a sufficiently conservative cutoff time when running orphan-file cleanup to avoid deleting files belonging to active or recently completed write operations.

### **15. Spark Checkpoint equals Iceberg Snapshot**

错误

这是非常重要的区别。

|Spark Checkpoint|Iceberg Snapshot|
|---|---|
|Streaming Recovery|Table Version|
|Processing Progress|Data State|
|Source Offsets|Data File References|
|Stateful Operator State|Manifest / Metadata References|
|Used for Restart|Used for Time Travel|

例如：

```
Kafka
   |
   v
Spark Streaming
   |
   +---- Checkpoint
   |
   v
Iceberg
   |
   +---- Snapshot
```

Checkpoint 记录流处理恢复所需的信息。

Snapshot 代表表的数据状态。

**English Interview Answer:**

A Spark checkpoint and an Iceberg snapshot serve different purposes.

A Spark checkpoint stores streaming progress and state required for recovery.

An Iceberg snapshot represents the committed state of the table.

The checkpoint helps Spark resume processing after a failure, while the snapshot allows users to query a consistent version of the data.

### **16. Schema Registry manages Iceberg schema**

错误

这是两个独立的 Schema Management 系统。

|Schema Registry|Iceberg Schema|
|---|---|
|Kafka Message Schema|Table Schema|
|Producer / Consumer Compatibility|Table Field Definitions|
|Message Serialization|Table Column Mapping|
|Schema Versions|Field IDs|

例如：

```
PostgreSQL Schema
       |
       v
Debezium Event Schema
       |
       v
Kafka Schema Registry
       |
       v
Spark Transformation
       |
       v
Iceberg Table Schema
```

Schema Registry 不会自动保证 Iceberg Schema 与 Kafka Schema 同步。

需要在 Pipeline 中设计 Schema Evolution 逻辑。

**English Interview Answer:**

Schema Registry manages message schemas used by Kafka producers and consumers.

Iceberg maintains the schema of the analytical table, including field IDs and schema versions.

They serve different purposes and need to be coordinated when source schemas evolve.

### **17. REST Catalog equals Polaris**

错误

这是 Interface 和 Implementation 的区别。

```
REST Catalog
    |
    | Standard API
    |
    +---- Apache Polaris
    |
    +---- Other REST Catalog Implementations
```

REST Catalog 是 Iceberg 定义的 Catalog API 规范。

Polaris 是实现该规范的 Catalog 项目。

**English Interview Answer:**

The Iceberg REST Catalog is a standardized API specification for catalog operations.

Apache Polaris is one implementation of that specification.

Other catalog implementations can also expose the Iceberg REST API.

Therefore, REST Catalog is an interface, while Polaris is an implementation.

### **18. How do you choose between Iceberg, Delta Lake and Hudi?**

补充面试重点

之前虽然已经讲过三者区别，但这里建议记住更实际的选型方法。

|Requirement|Consider|
|---|---|
|Multi-engine Open Lakehouse|Iceberg|
|Databricks-centric Platform|Delta Lake|
|CDC-heavy / Incremental Processing|Hudi or Iceberg / Delta depending on workload|
|Existing Platform Compatibility|Current ecosystem|
|Low Migration Cost|Existing Table Format|

**English Interview Answer:**

I would select a table format based on the overall architecture rather than individual features.

For an open multi-engine platform, Iceberg would be a strong candidate.

For a Databricks-centric environment, Delta Lake may provide tighter integration.

For incremental ingestion and CDC-heavy workloads, I would evaluate Hudi alongside Iceberg and Delta.

I would compare engine compatibility, operational maturity, performance and migration costs before making the decision.