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