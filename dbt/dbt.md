Freshness
```yml
freshness:
  warn_after:
    count: 365
    period: day
  
  error_after:
    count: 1460
    period: day
```

```shell
dbt run --select bronze_order
# run +1 dependency models
dbt run --select "bronze_order+1"
# run all down dependency models
dbt run --select "bronze_order+"
# run all up dependency models
dbt run --select "+bronze_order"

dbt run --exclude bronze_order
#exclude models with tag 
dbt run --exclude "tag:contains_pii"
```

dbt build

dbt build will run dbt run and dbt test
with --select, it will include all upstream tables

Test
Generic Tests:
pre-build, reusable test
unique, not null, accepted values, relationships
```yaml
# For relationsships ref another table
test:
	-relationships:
		field: product_id
		to: ref('bronze_order')

```
Singular Tests:
under test directory

seed folder
run with cmd dbt seed
CSV files that can be loaded directly in lakehouse as tables

5 kinds of materializations
view table incremental ephemeral(sub query pieces, temporary need) snapshot

- `view`：只保存查询 SQL，不保存查询结果。
    
- `table`：保存查询结果，每次重新构建整张表。
    
- `incremental`：保存查询结果，只处理新增或更新的数据。

```SQL
{{
config :
"materialized": incremental
}}
SELECT * FROM 
{{ source('landing', 'order_incremental')}}

{% if is_incremental() %}
where created_at >=  (select coalesce(max(created_at) ,'1900-01-01') from {{ this }})
{% endif %}
```
for dbt run --full-refresh, it will bypass the incremental configuration

by setting, an upsert will happen 
```sql
{{
	config( :
		"materialized": incremental
		unique_key = 'id'
	)
}}

```

- `ephemeral`：不创建数据库对象，作为 CTE 嵌入下游 SQL。
    
- `snapshot`：追踪数据历史变化，保存数据过去和现在的版本。
```SQL

{% snapshot product_snapshot %}
{{
	config(
		target_schema='bronze',
		strategy='timestamp',
		unique_key='id'
		updated_at='created_at'
	)
}}
	select * from {{ source('landing', 'product') }}
{% endsnapshot %}
```

DBT test
```shell
dbt test --select "test_type:generic"
dbt test --select "test_type:singular"
```

```yml
version: 2

snapshots:
	- name: products_snapshot
	  columns:
		  - name: id
		    tests:
			    - unique:
				      config:
					      severity: error
					      error_if: '>1000'
					      where: "dbt_valid_to is null"
					      store_failures: true | false
```

dbt_utils.expression_is_true
dbt_expectations package
```yml
tests:
	- dbt_expectations.expect_table_columns_to_match_set:
		column_list: ['']
```

Unit test
Use yml to define the unit test
```yml
versoin: 2

unit_tests:
	- name: test_order_amount_calc
	  model: silver_order
	  given:
		  - input: ref{'bronze_order'}
		    format: csv
		    rows: |
			    id,quantity,unit_price
			    1,10,10.00
			    2,2,5.00
	 expect:
		format: csv
		rows: |
			id, order_amount
			1,1000.00
			2,10.00
```

dbt 的 incremental load（增量加载）可以从两个角度理解：

- **怎么判断增量数据**：用时间戳、水位线、唯一 ID、CDC 等方式筛选本次要处理的数据。
    
- **怎么写入目标表**：用 `append`、`merge`、`delete+insert`、`insert_overwrite`、`replace_where` 等策略处理目标数据。
    

这两类配置不是一回事。比如 `is_incremental()` 负责控制本次读取哪些数据，而 `incremental_strategy` 负责控制怎样更新目标表。

## **1. dbt 常见的增量加载方式**

## **2. 先决定本次读取哪些数据：增量筛选方法**

这部分通常写在 SQL 的 `WHERE` 中。

|方法|判断增量的依据|典型场景|
|---|---|---|
|`MAX(timestamp)` 水位线|目标表最新处理时间|新数据持续追加|
|`MAX(id)` 水位线|目标表最大 ID|ID 单调递增|
|固定时间窗口|最近 N 天 / N 个月|处理迟到数据、修正近期数据|
|CDC / Change Data Feed|源数据的 INSERT、UPDATE、DELETE 变更记录|精确追踪源表变化|
|`is_incremental()` 条件|根据首次运行或增量运行切换 SQL|dbt 最常见的实现方式|

### **方法 A：使用** `is_incremental()` **+ 时间水位线**

例如只读取目标表上次处理时间之后的数据：

```
{{
    config(
        materialized='incremental',
        unique_key='transaction_id',
        incremental_strategy='merge'
    )
}}

SELECT *
FROM {{ source('sales_data', 'sales_data_silver') }}

{% if is_incremental() %}
WHERE _ingested_at > (
    SELECT COALESCE(MAX(_ingested_at), '1900-01-01')
    FROM {{ this }}
)
{% endif %}
```

`is_incremental()` 的作用：

- 第一次运行：返回全部数据，建立目标表。
    
- 后续运行：返回增量 SQL 条件，限制读取的数据。
    
- `--full-refresh`：重新构建整个目标表。
    

注意：如果相同时间戳的数据可能迟到，单纯使用 `>` 可能漏数据。可以使用 lookback window，例如重新读取最近 3 天，再配合 `merge` 去重。

### **方法 B：使用固定时间窗口**

例如每次都重新计算最近 12 个月：

```
WHERE transaction_date >= ADD_MONTHS(CURRENT_DATE(), -12)
```

这种方式适合：

- 最近一年的数据可能被修改。
    
- 需要重新处理迟到数据。
    
- 不希望每次扫描整个历史表。
    

它本身只负责限制读取范围，**并不决定旧数据如何被更新或删除**。还需要选择合适的 `incremental_strategy`。

### **方法 C：CDC / Change Data Feed**

如果源数据提供变更日志，可以只处理发生变化的记录，包括：

- 新增记录（INSERT）
    
- 修改记录（UPDATE）
    
- 删除记录（DELETE）
    

这种方式适合数据量很大、更新频繁、需要捕获删除的场景。但需要源系统或上游表提供可靠的变更信息。

## **3. 再决定如何写入目标表：Databricks 的 6 种策略**

对于 `dbt-databricks`，官方列出了以下六种 incremental strategy。具体支持情况还取决于 adapter 版本和 Databricks Runtime。

dbt Developer Hub+1

|Strategy|写入行为|是否需要 `unique_key`|典型场景|
|---|---|---|---|
|`append`|只追加新数据|否|只新增、不修改|
|`merge`|匹配则更新，不匹配则插入|推荐|UPSERT、数据修正|
|`delete+insert`|删除匹配 Key 的旧行，再插入新行|是|整行替换|
|`insert_overwrite`|替换本次查询涉及的分区|否|按日期分区重算|
|`replace_where`|替换满足指定 Predicate 的数据范围|否|重算最近 N 天 / N 个月|
|`microbatch`|按时间拆成多个批次，逐批替换|否|大规模时间序列数据|

### **① append：只追加**

```
{{
    config(
        materialized='incremental',
        incremental_strategy='append'
    )
}}

SELECT *
FROM source_table
{% if is_incremental() %}
WHERE _ingested_at > (SELECT MAX(_ingested_at) FROM {{ this }})
{% endif %}
```

特点：不会更新旧数据，也不会自动去重。重复运行可能产生重复记录。

### **② merge：更新或插入**

```
{{
    config(
        materialized='incremental',
        unique_key='transaction_id',
        incremental_strategy='merge'
    )
}}

SELECT *
FROM source_table
{% if is_incremental() %}
WHERE _ingested_at > (
    SELECT MAX(_ingested_at) FROM {{ this }}
)
{% endif %}
```

逻辑：

```
WHEN MATCHED THEN UPDATE
WHEN NOT MATCHED THEN INSERT
```

适合需要更新已有记录的场景，通常对应 SCD Type 1 的覆盖更新。

### **③ delete+insert：按 Key 删除再插入**

```
{{
    config(
        materialized='incremental',
        unique_key='transaction_id',
        incremental_strategy='delete+insert'
    )
}}
```

假设本次数据包含 `transaction_id = 100`：

1. 删除目标表中 Key 为 100 的记录。
    
2. 插入本次查询产生的 Key 为 100 的记录。
    

适合整行替换，不需要逐列定义更新逻辑。

### **④ insert_overwrite：按分区替换**

```
{{
    config(
        materialized='incremental',
        incremental_strategy='insert_overwrite',
        partition_by=['transaction_date']
    )
}}
```

例如本次查询返回 2026-12-19 的数据，那么对应分区会被替换。

注意：必须重新提供该分区的完整数据，否则可能丢失该分区原有记录。没有配置分区时，Databricks adapter 的行为可能是替换整个表。

dbt Developer Hub

### **⑤ replace_where：按条件替换**

这是 Databricks 特有的策略之一。

```
{{
    config(
        materialized='incremental',
        incremental_strategy='replace_where',
        incremental_predicates=[
            "transaction_date >= ADD_MONTHS(CURRENT_DATE(), -12)"
        ]
    )
}}

SELECT *
FROM source_table
WHERE transaction_date >= ADD_MONTHS(CURRENT_DATE(), -12)
```

它会替换目标表中符合 Predicate 的记录，并写入本次查询返回的对应数据。

适合你这种需求：

- 最近 12 个月重新计算。
    
- 12 个月之前的数据不动。
    
- 最近 12 个月内即使有记录被删除，也能通过完整替换清除旧记录。
    

要求 Delta 格式，且 Databricks Runtime 需要满足 adapter 文档中的版本要求。

dbt Developer Hub

### **⑥ microbatch：按时间批次处理**

```
{{
    config(
        materialized='incremental',
        incremental_strategy='microbatch',
        event_time='transaction_date',
        batch_size='day'
    )
}}

SELECT *
FROM source_table
```

dbt 根据 `event_time` 和 `batch_size` 将数据拆成多个时间批次处理。Databricks adapter 使用 `replace_where` 实现批次替换。

适合数据量很大、按小时或天处理、需要独立重试或回填的时间序列数据。

dbt Developer Hub+1

## **4. 六种策略怎么选？**

**只新增，从不修改**

append

例如日志、不可变事件数据。

**已有记录可能被修改，有唯一 ID**

merge

例如订单状态、交易记录更新。

**按唯一 ID 整行替换**

delete+insert

例如重新计算某些实体的完整记录。

**按日期分区完整重算**

insert_overwrite

例如每日分区数据重新生成。

**按任意条件范围完整重算**

replace_where

例如最近 12 个月重新计算。

**海量时间序列，分批执行**

microbatch

例如逐天处理数年的事件数据。

## **5. 放到你的 Sales Community Mapping 项目中**

你的目标是：

- 根据 `transaction_date` 只重新计算最近 12 个月。
    
- 对最近 12 个月的数据重新做 community 标准化匹配。
    
- 匹配不到的 `community_id` 设为 NULL。
    
- 更早的历史数据保持不变。
    

我会优先考虑：

```
materialized: incremental
incremental_strategy: replace_where
```

因为你不是简单地追加新数据，而是需要把最近一年的结果完整替换。