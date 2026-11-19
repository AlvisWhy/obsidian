# **Part 1. Jinja Templating — Runtime Value Injection**

## **1.1 What is Jinja?**

Jinja 是 Python 的一个 Template Engine。

在 Airflow 中，Jinja 主要用于在 Task 执行时动态注入变量、日期、Task Instance 信息以及 XCom 数据。

例如：

```
from airflow.providers.standard.operators.bash import BashOperatorshow_xcom = BashOperator(    task_id="show_xcom",    bash_command="""    echo "{{ ti.xcom_pull(task_ids='fetch_data') }}"    """)
```

这里：

```
{{ ti.xcom_pull(task_ids='fetch_data') }}
```

不是普通 Python 代码，而是 Jinja Template Expression。

Airflow 在执行 BashOperator 时，会使用当前 Task Instance 的 Runtime Context 渲染模板。

### **执行过程**

```
DAG Parsing
     |
     v
Create BashOperator
     |
     v
Store Jinja Template
     |
     v
Task Scheduled
     |
     v
Task Runtime
     |
     v
Jinja Template Rendering
     |
     v
Replace XCom Expression
     |
     v
Execute Bash Command
```

例如上游 Task：

```
@taskdef fetch_data():    return "orders.csv"
```

下游 BashOperator：

```
show_xcom = BashOperator(    task_id="show_xcom",    bash_command="""    echo "{{ ti.xcom_pull(task_ids='fetch_data') }}"    """)
```

实际执行时，Jinja 会把：

```
echo "{{ ti.xcom_pull(task_ids='fetch_data') }}"
```

渲染为：

```
echo "orders.csv"
```

**重点：Jinja 的渲染发生在 Task Runtime，而不是 DAG Parsing 阶段。**

## **1.2 哪些参数可以使用 Jinja？**

这是一个很容易在面试中被问到的知识点。

Airflow 不会扫描所有 Python 字符串并自动替换 Jinja 表达式。

只有 Operator 声明为可模板化的字段，才会被 Airflow 自动渲染。

每个 Operator 通过：

```
template_fields
```

定义可以进行 Jinja Rendering 的属性。

例如 BashOperator 的常见模板字段：

```
template_fields = (    "bash_command",    "env",    "cwd",)
```

因此：

```
BashOperator(    task_id="example",    bash_command="echo {{ ds }}")
```

可以渲染。

但是：

```
BashOperator(    task_id="example",    custom_value="{{ ds }}")
```

`custom_value` 不会仅仅因为包含 Jinja 表达式就自动渲染。

### **PythonOperator / TaskFlow API**

你原来记录的 `op_args`、`op_kwargs` 和 `templates_dict`，需要区分传统 PythonOperator 与 TaskFlow API。

传统 PythonOperator：

```
from airflow.providers.standard.operators.python import PythonOperatordef print_data(value, **context):    print(value)task = PythonOperator(    task_id="print_data",    python_callable=print_data,    op_args=["{{ ds }}"],    op_kwargs={        "country": "{{ params.country }}"    },    templates_dict={        "execution_date": "{{ logical_date }}"    })
```

这些字段可以在执行前进行模板渲染。

注意：

TaskFlow API 的 `@task` 函数参数并不是传统 PythonOperator 的 `op_args` / `op_kwargs` 模板字段机制。

例如：

```
@taskdef print_data(value):    print(value)
```

TaskFlow 更推荐直接通过参数传递 XComArg，或者使用 `get_current_context()` 获取 Runtime Context。

### **面试问题**

**Q1. What is Jinja templating in Airflow?**

**Answer:**

Jinja templating allows Airflow to dynamically inject runtime values into operator parameters.

For example, I can use `{{ ds }}` to inject the logical date or `{{ ti.xcom_pull(...) }}` to retrieve data from an upstream task.

Airflow renders these templates before executing the task, provided that the corresponding operator field is included in `template_fields`.

**Q2. Does Airflow automatically render every Jinja expression in a DAG?**

**Answer:**

No. Airflow only renders fields declared as template fields by the operator.

For example, BashOperator supports templating in `bash_command` and `env`, but an arbitrary custom Python attribute will not automatically be rendered.

**Q3. When does Jinja rendering happen?**

**Answer:**

Jinja rendering happens at task execution time, using the runtime context of the Task Instance.

This allows the same DAG definition to produce different values for different DAG runs.

# **Part 2. Airflow Runtime Context**

## **2.1 What is Runtime Context?**

Runtime Context 是 Airflow 在 Task 执行时提供的一组信息。

这些信息可以帮助 Task 了解：

- 当前运行的是哪个 DAG？
    
- 当前运行的是哪个 Task？
    
- 当前 DAG Run 的 logical date 是什么？
    
- 当前数据区间是什么？
    
- 上游 Task 的执行结果是什么？
    
- 当前 Task Instance 的状态是什么？
    

例如：

```
from airflow.sdk import get_current_context@taskdef print_context():    context = get_current_context()    logical_date = context["logical_date"]    data_interval_start = context["data_interval_start"]    data_interval_end = context["data_interval_end"]    print(logical_date)    print(data_interval_start)    print(data_interval_end)
```

在 Airflow 3 中，可以使用 `airflow.sdk.get_current_context()`。

在传统 PythonOperator 中，也可以通过 `**context` 获取。

## **2.2 Jinja 常用变量**

建议把它们分为五类记忆。

### **A. Date and Time**

|Jinja Expression|Meaning|
|---|---|
|`{{ logical_date }}`|DAG Run 的逻辑日期|
|`{{ logical_date \\| ds }}`|格式化为 YYYY-MM-DD|
|`{{ ds }}`|Logical date 的日期字符串|
|`{{ ts }}`|Logical date 的 ISO 格式时间字符串|
|`{{ data_interval_start }}`|数据区间开始时间|
|`{{ data_interval_end }}`|数据区间结束时间|
|`{{ dag_run.start_date }}`|DAG Run 实际开始时间|

示例：

```
@task.bashdef print_logical_date_bash():    return """    echo 'Logical date: {{ logical_date }}'    echo 'Date string: {{ ds }}'    echo 'Timestamp: {{ ts }}'    echo 'Interval start: {{ data_interval_start }}'    echo 'Interval end: {{ data_interval_end }}'    """
```

这里需要纠正你的笔记：

**logical****_****date 不是 actual time the DAG should run。**

它是 DAG Run 的逻辑时间标识，通常与 Data Interval Start 相关，但不等于 Task 的实际启动时间。

例如：

```
Data Interval:
Nov 13 00:00 ─────── Nov 14 00:00

logical_date:
Nov 13 00:00

DAG Run actually starts:
Nov 14 00:03

Task actually starts:
Nov 14 00:05
```

这几个时间可能不同。

### **B. DAG / Task Information**

|Jinja Expression|Meaning|
|---|---|
|`{{ dag.dag_id }}`|DAG ID|
|`{{ task.task_id }}`|Task ID|
|`{{ run_id }}`|DAG Run ID|

例如：

```
echo "DAG: {{ dag.dag_id }}"
echo "Task: {{ task.task_id }}"
echo "Run: {{ run_id }}"
```

### **C. Task Instance Information**

|Jinja Expression|Meaning|
|---|---|
|`{{ ti.task_id }}`|当前 Task ID|
|`{{ ti.dag_id }}`|当前 DAG ID|
|`{{ ti.try_number }}`|当前 Task 的尝试次数|
|`{{ ti.xcom_pull(...) }}`|获取 XCom|

例如：

```
{{ ti.xcom_pull(
    task_ids='fetch_data',
    key='return_value'
) }}
```

这里：

- `ti` = 当前 Task Instance。
    
- `task_ids` = 上游 Task ID。
    
- `key` = XCom Key。
    

### **D. Params**

```
@dag(    dag_id="parameterized_dag",    params={        "country": "Taiwan",        "environment": "dev"    })def parameterized_dag():    ...
```

Jinja：

```
{{ params.country }}
{{ params.environment }}
```

可以在不同 DAG Run 中使用不同参数。

例如：

```
Run 1:
country = Taiwan

Run 2:
country = Netherlands
```

适合开发可复用的 DAG，而不是把国家、环境等值硬编码在 Task 中。

注意：Params 有默认值和类型校验能力，用户也可以在触发 DAG 时传入参数；生产环境中需要合理控制哪些参数允许用户修改。

### **E. Variables and Connections**

Variables：

```
{{ var.value.my_variable }}
```

如果 Variable 存储的是 JSON：

```
{{ var.json.my_config }}
```

例如：

```
Variable:my_config = {    "country": "Taiwan",    "table": "orders"}
```

Jinja：

```
{{ var.json.my_config.table }}
```

Connections：

```
{{ conn.my_postgres.host }}
{{ conn.my_postgres.login }}
```

可以读取 Connection 的相关信息。

但不要在 DAG 中把密码直接输出到日志中。

另外，`conn` 并不是推荐的凭证管理替代方案。对于敏感信息，应优先使用 Connection 和 Secrets Backend。

### **面试问题**

**Q4. What is the difference between logical****_****date, ds, and ts?**

**Answer:**

`logical_date` is a datetime object identifying a DAG run.

`ds` is the logical date formatted as `YYYY-MM-DD`, while `ts` is the ISO-formatted timestamp.

For data extraction, I prefer using `data_interval_start` and `data_interval_end` because they explicitly define the data processing window.

**Q5. Can you use logical****_****date in an asset-triggered DAG?**

**Answer:**

Not necessarily. In Airflow 3, asset-triggered DAGs do not have a logical date by default, so time-based variables such as `logical_date`, `ds`, and `ts` are unavailable.

I would use the asset event context or DAG Run information instead.

**Q6. Is logical****_****date unique for every DAG Run?**

**Answer:**

No. A DAG can have multiple runs with the same logical date, for example, when manually triggering or reprocessing runs.

I would use `run_id` when I need a unique identifier for a DAG Run.

# **Part 3. XCom vs Params vs Variables vs Connections**

这四个概念非常容易混淆，建议从数据的用途来理解。

## **3.1 四者的区别**

|Feature|XCom|Params|Variables|Connections|
|---|---|---|---|---|
|Purpose|Task 间传递数据|DAG Run 参数|全局配置|外部系统连接|
|Scope|Task Instance|DAG / Task / DAG Run|Airflow Environment|Airflow Environment|
|Example|文件路径|country=NL|environment=prod|PostgreSQL credentials|
|Storage|Metadata DB / configured backend|DAG definition / DAG Run context|Metadata DB / secrets backend|Metadata DB / secrets backend|
|Typical usage|Task output|Runtime input|Configuration|Authentication|

### **3.2 XCom：Task Output**

```
@taskdef extract():    return {        "file_path": "s3://bucket/orders.csv"    }@taskdef transform(data):    print(data["file_path"])transform(extract())
```

适合传递 Task 之间的小型运行结果。

### **3.3 Params：Runtime Input**

假设需要一个 DAG 支持不同国家的数据处理。

```
from airflow.sdk import dag, task, Param@dag(    dag_id="country_etl",    schedule=None,    params={        "country": Param(            "Netherlands",            type="string"        )    })def country_etl():    @task    def extract(**context):        country = context["params"]["country"]        print(f"Extracting data for {country}")    extract()country_etl()
```

触发 DAG 时可以提供：

```
{
    "country": "Taiwan"
}
```

Jinja 中：

```
{{ params.country }}
```

注意：用户提供的参数是否覆盖默认 Params，受到 `dag_run_conf_overrides_params` 配置影响。

对于生产环境，建议使用 `Param` 定义数据类型和校验规则，而不是允许任意字符串进入 SQL 或 Shell 命令。

### **3.4 Variables：Global Configuration**

例如：

```
from airflow.sdk import Variableenvironment = Variable.get("environment")country = Variable.get("country")
```

也可以获取 JSON：

```
config = Variable.get(    "etl_config",    deserialize_json=True)
```

Jinja：

```
{{ var.value.environment }}
{{ var.json.etl_config.country }}
```

Variables 适合保存不需要在每次 DAG Run 中变化的配置。

但是，不建议在 DAG 文件顶层频繁调用 Variable，因为 DAG 会反复解析，可能产生额外的 Metadata DB 请求。

更好的做法是在 Task Runtime 中读取。

### **3.5 Connections：External System Credentials**

例如：

```
from airflow.sdk import Connection
```

在实际业务代码中，通常使用对应 Provider 的 Hook：

```
from airflow.providers.postgres.hooks.postgres import PostgresHook@taskdef extract_from_postgres():    hook = PostgresHook(        postgres_conn_id="postgres_default"    )    records = hook.get_records(        "SELECT * FROM orders"    )    print(records)
```

这样就不需要在 DAG 文件中硬编码：

```
host = "..."username = "..."password = "..."
```

生产环境建议使用 AWS Secrets Manager、Google Secret Manager 或 HashiCorp Vault 等 Secrets Backend。

### **面试问题**

**Q1. What is the difference between XCom and Variables?**

**Answer:**

XCom is used for passing task-specific data between task instances, whereas Variables are used for storing configuration values that can be accessed across multiple DAGs.

For example, I would use XCom to pass an S3 file path from an extraction task to a transformation task, while I would use Variables to store a shared environment configuration.

**Q2. What is the difference between Params and Variables?**

**Answer:**

Params are designed to provide configurable inputs to a DAG run.

Variables are intended for storing global configuration values.

For example, if I want to run the same DAG for different countries, I would use Params to pass the country as a runtime argument.

If I want to store the environment name or a shared configuration, I would use Variables.

**Q3. Where would you store database credentials?**

**Answer:**

I would use Airflow Connections integrated with a secrets backend.

I would avoid hardcoding credentials in DAG files or storing sensitive credentials in plain-text Variables.

**Q4. Can XCom be used to pass a large Pandas DataFrame?**

**Answer:**

Technically, XCom can support different serializable values, but it is not designed for large datasets.

I would store the DataFrame in S3, GCS, or another external storage system and pass only the object path through XCom.

For larger XCom values, Airflow also supports configurable XCom backends, but external data storage is generally a better architecture.

# **Part 4. Retry Policy — Failure Recovery**

高频面试知识

## **4.1 What is Retry Policy?**

Retry Policy 用于控制 Task 失败后是否重新执行。

在 Data Engineering 中，很多失败是暂时性的：

- API Timeout。
    
- Network Connection Error。
    
- Database Connection Failure。
    
- Cloud Service Temporary Unavailability。
    
- Rate Limit。
    

这些情况可以通过 Retry 恢复。

但是有些错误不应该重试：

- Invalid SQL。
    
- Schema Mismatch。
    
- Invalid Configuration。
    
- Missing Required Columns。
    
- Data Validation Failure。
    

因此，Retry 不应该简单地设置为无限重试，而是需要根据错误类型设计。

## **4.2 Basic Retry**

你的代码：

```
@task.bash(    retries=3,    retry_delay=timedelta(seconds=10))def retry_task():    return "echo 'Processing data'"
```

含义：

- 第一次执行失败。
    
- 等待 10 秒。
    
- 第一次 Retry。
    
- 如果继续失败，再等待 10 秒。
    
- 最多重试 3 次。
    

注意：

`retries=3` 是最多重试 3 次，不是总共执行 3 次。

**执行次数示例**

1. **Attempt 1**
    
    Failed
    
    首次执行
    
2. **Attempt 2**
    
    Failed
    
    Retry 1
    
3. **Attempt 3**
    
    Failed
    
    Retry 2
    
4. **Attempt 4**
    
    Success
    
    Retry 3
    

总计最多 4 次执行。

## **4.3 default_args**

你记录的代码可以整理成：

```
from datetime import timedeltafrom airflow.sdk import dag, taskimport pendulumdefault_args = {    "retries": 3,    "retry_delay": timedelta(minutes=5),    "retry_exponential_backoff": True,    "max_retry_delay": timedelta(minutes=30)}@dag(    dag_id="etl",    start_date=pendulum.datetime(        2026, 1, 1, tz="UTC"    ),    schedule="@daily",    catchup=False,    max_active_runs=2,    default_args=default_args)def etl():    @task    def extract():        print("Extract")    @task    def load():        print("Load")    @task    def publish():        print("Publish")    extract() >> load() >> publish()
```

`default_args` 中的参数会作为默认配置应用于 DAG 中的相关 Operators / Tasks。

如果某个 Task 单独配置了自己的 Retry 参数，则可以覆盖默认值。

## **4.4 Exponential Backoff**

如果设置：

```
retry_exponential_backoff=True
```

重试等待时间会逐渐增加。

例如：

```
First failure:
Wait approximately 5 min

Second failure:
Wait approximately 10 min

Third failure:
Wait approximately 20 min
```

实际等待时间还受到 Airflow 的退避算法和 `max_retry_delay` 限制。

为什么需要 Exponential Backoff？

假设外部 API 暂时不可用。

如果 100 个 Task 每隔 1 秒同时重试：

```
100 tasks
    |
    v
100 requests every second
    |
    v
API overload
    |
    v
More failures
```

这可能形成 Retry Storm。

Exponential Backoff 可以降低这种风险。

## **4.5 Retry vs Fail Immediately**

对于不可恢复的错误，可以使用：

```
from airflow.sdk import taskfrom airflow.exceptions import AirflowFailException@task(retries=3)def validate_data():    if not data_is_valid():        raise AirflowFailException(            "Invalid source data"        )
```

这里即使设置了 3 次 Retry，`AirflowFailException` 也会让 Task 直接失败，不继续普通重试。

如果希望将任务标记为 Skipped，可以使用：

```
from airflow.exceptions import AirflowSkipExceptionraise AirflowSkipException(    "No data available")
```

### **面试问题**

**Q1. How do you configure retries in Airflow?**

**Answer:**

I configure `retries`, `retry_delay`, and optionally `retry_exponential_backoff`.

For transient failures, such as network errors or temporary API unavailability, I use retries with exponential backoff.

For permanent failures, such as invalid data or incorrect SQL, I prefer failing immediately rather than wasting resources on unnecessary retries.

**Q2. Why is exponential backoff useful?**

**Answer:**

Exponential backoff gradually increases the delay between retry attempts.

It prevents repeated requests from overwhelming an external service when that service is temporarily unavailable.

It is particularly useful when working with rate-limited APIs and cloud services.

**Q3. What is the difference between AirflowFailException and a normal Python exception?**

**Answer:**

A normal exception follows the configured retry policy if retries are available.

AirflowFailException causes the task to fail immediately without using the remaining normal retries.

I would use it for permanent errors that cannot be solved by retrying.

**Q4. Does retry guarantee that a task will not produce duplicate data?**

**Answer:**

No. Retry only controls task execution attempts.

It does not guarantee exactly-once processing.

I would implement idempotent operations using MERGE, partition overwrite, unique keys, or transaction-based processing to prevent duplicate data.

# **Part 5. Backfill, Catchup and Concurrency**

这部分需要把三个概念分开：

- Catchup：自动创建历史 DAG Runs。
    
- Backfill：主动指定历史时间范围，重新处理数据。
    
- Concurrency：控制同时执行多少个 DAG Runs / Tasks。
    

## **5.1 What is Backfill?**

Backfill 是指对过去的数据时间区间重新运行 DAG。

例如：

你的 ETL 每天处理一天的数据：

```
Nov 10 → DAG Run
Nov 11 → DAG Run
Nov 12 → DAG Run
Nov 13 → DAG Run
```

但你发现 Nov 10 和 Nov 11 的数据缺失。

可以通过 Backfill 重新处理：

```
Nov 10 → Backfill
Nov 11 → Backfill
```

常见应用场景：

- 历史数据迁移。
    
- 数据质量问题修复。
    
- ETL Logic 更新后重新计算。
    
- 某段时间的数据丢失。
    
- Schema Change 后重新处理历史分区。
    

### **Airflow 3 Backfill 命令**

```
airflow backfill create \
    --dag-id etl \
    --from-date 2026-11-10 \
    --to-date 2026-11-13 \
    --reprocess-behavior failed \
    --max-active-runs 2
```

这里：

|Parameter|Meaning|
|---|---|
|`--dag-id`|指定 DAG|
|`--from-date`|开始时间|
|`--to-date`|结束时间|
|`--reprocess-behavior`|控制已有 DAG Runs 是否重新处理|
|`--max-active-runs`|Backfill 最大并发 DAG Runs|

Airflow 3 的 Backfill 支持三种主要 Reprocessing Behavior：

|Value|Meaning|
|---|---|
|`none`|已存在的 DAG Run 不重新处理|
|`failed`|重新处理失败的 DAG Run|
|`completed`|重新处理已经完成或失败的 DAG Run|

注意：这里的日期范围是根据 DAG Schedule 计算对应的逻辑日期或数据区间，不等于简单地把两个日期作为 SQL 查询条件。

Airflow 3.3.1 Documentation+1

## **5.2 为什么大量 Backfill 可能导致系统过载？**

假设：

```
1000 historical DAG Runs
        |
        v
Each DAG has 10 Tasks
        |
        v
10000 Task Instances
```

如果所有历史 DAG Runs 同时启动：

```
Backfill
   |
   v
Large number of DAG Runs
   |
   v
Large number of Task Instances
   |
   +----> Scheduler Overload
   |
   +----> Metadata DB Overload
   |
   +----> Worker Resource Exhaustion
   |
   +----> External Database Overload
```

因此，大规模 Backfill 需要控制并发，而不是简单地一次性运行所有历史任务。

### **推荐解决方案**

1. 限制 Backfill 的 `max_active_runs`。
    
2. 控制 DAG 的 `max_active_tasks`。
    
3. 使用 Airflow Pools 限制外部数据库并发。
    
4. 对大规模历史数据分批处理。
    
5. 使用幂等的数据写入逻辑。
    
6. 避免 Backfill 抢占实时 Pipeline 的所有资源。
    
7. 在执行前进行 Dry Run，检查将要创建的历史运行区间。
    

例如：

```
airflow backfill create \
    --dag-id etl \
    --from-date 2026-01-01 \
    --to-date 2026-03-31 \
    --reprocess-behavior failed \
    --max-active-runs 2 \
    --dry-run
```

Airflow 3 的 Backfill 有独立的并发控制参数，因此 Backfill 的 `max_active_runs` 不应简单等同于 DAG 定义中的 `max_active_runs`。

Airflow 3.3.1 Documentation+1

## **5.3 Catchup vs Backfill vs Retry**

必会对比题

|Feature|Catchup|Backfill|Retry|
|---|---|---|---|
|Purpose|自动补充历史 DAG Runs|指定历史范围重新运行|重试失败 Task|
|Scope|DAG Run|DAG Run|Task Instance|
|Trigger|Scheduler|用户主动发起|Task failure|
|Historical processing|Yes|Yes|不一定|
|Manual operation|Usually no|Yes|Usually no|
|Main use|补齐遗漏时间区间|历史数据修复|暂时性错误恢复|

举例：

**Catchup：**

DAG 从 1 月 1 日开始，但 Airflow 在 1 月 5 日才启动，Catchup 可以自动补齐尚未处理的历史调度区间。

**Backfill：**

已经处理完 1 月 1 日至 1 月 5 日，但现在发现 1 月 2 日的数据计算错误，主动重新处理 1 月 2 日对应的历史区间。

**Retry：**

1 月 5 日的 DAG Run 中，Extract Task 因为 API Timeout 失败，Airflow 自动再次执行该 Task。

### **面试问题**

**Q1. What is the difference between Catchup and Backfill?**

**Answer:**

Catchup is a scheduling mechanism that automatically creates DAG runs for historical intervals that have not been processed.

Backfill is an explicit operation where a user specifies a historical date range and requests the corresponding DAG runs to be created or reprocessed.

I would use catchup for automatically processing missed intervals and backfill for controlled historical data recovery.

**Q2. How would you safely backfill six months of data in production?**

**Answer:**

First, I would estimate the number of DAG runs and the processing workload.

Then I would limit the backfill concurrency using `max_active_runs`, configure Pools to protect downstream databases, and consider processing the historical data in smaller date ranges.

I would also ensure that the loading logic is idempotent and monitor resource utilization, database load, and task failures during execution.

**Q3. Does setting catchup=False prevent manual backfill?**

**Answer:**

No. Catchup controls automatic creation of historical scheduled runs.

Backfill is a separate operation that can explicitly create historical runs, even when catchup is disabled.

## **5.4 max_active_runs**

你的笔记中：

```
max_active_run = 2
```

这里需要纠正：

参数拼写错误

正确的是：

```
max_active_runs=2
```

它限制的是一个 DAG 同时处于 Active 状态的 DAG Runs 数量。

例如：

```
@dag(    dag_id="etl",    schedule="@daily",    max_active_runs=2)def etl():    ...
```

假设：

```
DAG Run 1: Running
DAG Run 2: Running
DAG Run 3: Scheduled / Waiting
```

因为已经达到两个 Active DAG Runs，Scheduler 不会再创建超过该限制的正常活动 DAG Run。

注意：

`max_active_runs` 并不等于最多两个 Task 并行执行。

一个 DAG Run 内可以有多个并行 Task。

## **5.5 max_active_tasks**

```
@dag(    dag_id="etl",    max_active_tasks=5)def etl():    ...
```

它限制该 DAG 的并发 Task Instances 数量，通常跨该 DAG 的多个活动 DAG Runs 计算。

例如：

```
DAG Run 1:
  Task A → Running
  Task B → Running
  Task C → Running

DAG Run 2:
  Task A → Running
  Task B → Running
```

此时总共五个 Task Instances 正在运行，达到该 DAG 的限制。

## **5.6 parallelism**

`parallelism` 是部署级别的并发限制。

```
[core]
parallelism = 32
```

它控制整个 Airflow 部署中可以同时运行的 Task Instances 数量上限。

### **三者对比**

|Parameter|Scope|Controls|
|---|---|---|
|`parallelism`|Airflow deployment|全局并发 Task|
|`max_active_runs`|Single DAG|并发 DAG Runs|
|`max_active_tasks`|Single DAG|并发 Task Instances|

例如：

```
Airflow parallelism = 32

DAG A:
  max_active_runs = 2
  max_active_tasks = 10

DAG B:
  max_active_runs = 5
  max_active_tasks = 20
```

实际可执行数量还受到 Executor、Pools、Worker capacity 和其他限制的影响。

官方配置文档也明确区分了部署级别和 DAG 级别的限制。

Airflow 3.4.0 Documentation

### **面试问题**

**Q1. What is the difference between max****_****active****_****runs and max****_****active****_****tasks?**

**Answer:**

`max_active_runs` limits the number of concurrently active DAG runs for a specific DAG.

`max_active_tasks` limits the number of concurrently running task instances within that DAG.

For example, I can allow two daily DAG runs to execute simultaneously while limiting the total number of running tasks across those runs to five.

**Q2. What is the difference between parallelism and max****_****active****_****tasks?**

**Answer:**

Parallelism controls the global task concurrency across the Airflow deployment.

`max_active_tasks` controls task concurrency for an individual DAG.

The effective concurrency is constrained by both settings, as well as Executor capacity and resource limits.

**Q3. How would you prevent a backfill from affecting daily production pipelines?**

**Answer:**

I would limit backfill concurrency, use dedicated Pools for resource-intensive historical processing, and reserve sufficient execution capacity for time-sensitive production workflows.

I would also monitor queue delays and downstream database utilization.

# **Part 6. Production Code Best Practices**

## **6.1 Jinja + Bash Security**

这是一个容易被忽略但实际生产中很重要的问题。

例如：

```
BashOperator(    task_id="run_query",    bash_command="echo {{ params.country }}")
```

如果用户传入：

```
country = Netherlands; rm -rf /
```

可能产生 Shell Command Injection 风险。

因此，不应该直接把不可信的 Runtime Input 拼接到 Shell 命令中。

### **推荐方式：Environment Variables**

```
from airflow.providers.standard.operators.bash import BashOperatorrun_task = BashOperator(    task_id="run_task",    bash_command='echo "$COUNTRY"',    env={        "COUNTRY": "{{ params.country }}"    })
```

这里：

- Jinja 将参数注入 `env`。
    
- Shell 使用环境变量。
    
- 双引号避免普通空格导致的参数拆分。
    

但需要注意：环境变量也不是自动安全的。应该对输入进行验证，并避免将敏感信息输出到日志。

## **6.2 Avoid Expensive Operations During DAG Parsing**

不推荐：

```
# Executed whenever the DAG file is parsedconfig = Variable.get("etl_config")
```

推荐：

```
@taskdef extract():    config = Variable.get(        "etl_config",        deserialize_json=True    )    print(config)
```

原因：

DAG 文件可能被频繁解析。

将数据库查询、API 请求、Variable 查询和大型计算放在 Task Runtime 中，可以降低 DAG Parsing 的开销。

## **6.3 Use Data Intervals Instead of Hardcoded Dates**

不推荐：

```
@taskdef extract():    query = """    SELECT *    FROM orders    WHERE order_date = '2026-11-13'    """
```

推荐：

```
from airflow.sdk import get_current_context@taskdef extract():    context = get_current_context()    start = context["data_interval_start"]    end = context["data_interval_end"]    query = """    SELECT *    FROM orders    WHERE order_date >= %(start)s      AND order_date < %(end)s    """    # Execute query using parameterized SQL
```

这样同一个 DAG 可以用于：

- Daily Scheduling。
    
- Catchup。
    
- Backfill。
    
- Manual Historical Reprocessing。
    

## **6.4 A Complete Example**

下面把你记录的知识整合为一个可以作为学习模板的 DAG。

综合代码示例

```
from datetime import timedeltaimport pendulumfrom airflow.sdk import dag, task, Param, Variable, get_current_contextfrom airflow.exceptions import AirflowFailExceptiondefault_args = {    "retries": 3,    "retry_delay": timedelta(minutes=5),    "retry_exponential_backoff": True,    "max_retry_delay": timedelta(minutes=30),}@dag(    dag_id="production_etl",    start_date=pendulum.datetime(        2026, 1, 1, tz="UTC"    ),    schedule="@daily",    catchup=False,    max_active_runs=2,    max_active_tasks=5,    default_args=default_args,    params={        "country": Param(            "Netherlands",            type="string"        )    },    tags=["production", "etl"],)def production_etl():
```

这里涵盖：

|Knowledge|Code|
|---|---|
|DAG Scheduling|`schedule="@daily"`|
|Catchup|`catchup=False`|
|DAG Concurrency|`max_active_runs=2`|
|Task Concurrency|`max_active_tasks=5`|
|Retry|`retries=3`|
|Exponential Backoff|`retry_exponential_backoff=True`|
|Maximum Retry Delay|`max_retry_delay`|
|Runtime Context|`get_current_context()`|
|Data Interval|`data_interval_start/end`|
|Params|`params`|
|XCom|Task return values|
|TaskFlow Dependencies|`transform(extracted)`|

注意：这是用于理解各概念的示例，实际生产中还需要接入真实的数据源、连接配置、数据质量校验和幂等写入逻辑。

# **Part 7. 荷兰 Data Engineer 面试综合题**

下面这些题目比单纯背诵 API 更接近实际面试。

## **Scenario 1：Jinja and Runtime Context**

**Q1. You have a daily DAG. How can you dynamically pass yesterday's date to a SQL query?**

**Answer:**

I would use the Airflow data interval rather than hardcoding yesterday's date.

For example, I can use `data_interval_start` and `data_interval_end` to define the extraction window.

This makes the query reusable for normal scheduling, catchup, and backfills.

**Q2. Why does** `{{ ds }}` **sometimes not work in an Airflow task?**

**Answer:**

There are several possible reasons:

- The field containing the expression is not included in the operator's `template_fields`.
    
- The expression is being evaluated outside the task execution context.
    
- The DAG is asset-triggered and does not have a logical date.
    
- The template is being passed through an interface that does not support Jinja rendering.
    

I would check the operator's templated fields and the task's runtime context.

**Q3. How would you pass an upstream task's result to a BashOperator?**

**Answer:**

I can use Jinja with `ti.xcom_pull()` in the BashOperator's templated `bash_command` field.

Alternatively, I can use TaskFlow API to pass the upstream XComArg directly to a downstream task.

## **Scenario 2：Retry and Reliability**

**Q4. Your API extraction task fails because of HTTP 429. How would you handle it?**

**Answer:**

HTTP 429 indicates that the API rate limit has been exceeded.

I would implement retries with exponential backoff and, where possible, respect the API's `Retry-After` header.

I would also consider limiting concurrent requests through Airflow Pools to prevent repeated rate-limit errors.

**Q5. A task succeeds in writing data to a database but crashes before Airflow records success. What could happen?**

**Answer:**

Airflow may consider the task failed and execute it again.

This can produce duplicate data if the write operation is not idempotent.

I would use MERGE statements, unique constraints, transactions, or partition overwrite strategies to ensure that repeated execution produces the same final result.

**Q6. Would you retry a task when a source schema changes unexpectedly?**

**Answer:**

Not automatically.

A schema mismatch is generally a permanent or data-contract-related error rather than a transient failure.

I would fail the task, notify the relevant team, and investigate whether the source schema or transformation logic needs to be updated.

## **Scenario 3：Backfill and Scheduling**

**Q7. You need to process six months of historical data. How would you avoid overloading Airflow?**

**Answer:**

I would use controlled backfills with a limited number of active DAG runs.

I would also configure Pools to protect downstream systems, monitor the Scheduler and Metadata Database, and process large historical ranges in batches.

Before starting, I would verify that the pipeline is idempotent.

**Q8. What happens if you set** `catchup=False` **but the Scheduler is unavailable for three days?**

**Answer:**

When the Scheduler becomes available again, Airflow does not automatically create all missed historical scheduled runs when catchup is disabled.

It normally schedules the latest eligible interval according to the timetable.

If the missing data is important, I would use an explicit backfill or another recovery process.

**Q9. How would you prevent two DAG runs from processing the same data partition simultaneously?**

**Answer:**

I would first design the data interval and partitioning strategy carefully.

I could limit concurrent DAG runs using `max_active_runs=1` if sequential processing is required.

For more granular control, I would use Airflow Pools, database locks, or atomic partition-level writes.

I would also ensure that the write operation is idempotent.

# **Part 8. 最终复习速查表**

建议把下面这张表作为面试前的快速复习材料。

|Topic|Must remember|
|---|---|
|Jinja|`{{ }}` 动态注入 Runtime Values|
|Template Fields|只有声明为模板字段的参数才自动渲染|
|Rendering Time|Task Runtime|
|`logical_date`|逻辑时间，不等于实际执行时间|
|`ds`|YYYY-MM-DD|
|`ts`|ISO Timestamp|
|`data_interval_start`|数据区间开始|
|`data_interval_end`|数据区间结束|
|`run_id`|DAG Run 唯一标识|
|`ti`|当前 Task Instance|
|`ti.xcom_pull()`|从 XCom 获取数据|
|`params`|DAG Run 输入参数|
|`var.value`|Airflow Variables|
|`var.json`|JSON Variables|
|`conn`|Airflow Connections|
|`retries`|最大重试次数，不含首次执行|
|`retry_delay`|重试等待时间|
|`retry_exponential_backoff`|指数退避|
|`AirflowFailException`|立即失败，不使用剩余普通重试|
|Catchup|自动补充历史调度区间|
|Backfill|主动重新处理历史区间|
|`max_active_runs`|单个 DAG 并发 DAG Runs|
|`max_active_tasks`|单个 DAG 并发 Task Instances|
|`parallelism`||