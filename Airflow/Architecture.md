# **Part 1. Airflow Architecture**

## **1.1 Airflow 是什么？**

Apache Airflow 是一个 **Workflow Orchestration Platform**，主要负责：

- 定义工作流（DAG）。
    
- 管理任务之间的依赖关系。
    
- 根据时间或事件触发任务。
    
- 分配任务执行资源。
    
- 监控任务运行状态。
    
- 处理失败、重试和任务恢复。
    

**Airflow 不负责实际的数据计算和存储。**

例如：

一个 ETL Pipeline：

```
Extract Data
     |
     v
Transform Data (Spark)
     |
     v
Load Data (BigQuery)
     |
     v
Data Quality Check
```

Airflow 负责安排这些任务的执行顺序，但真正的数据处理由 Spark、Python、BigQuery 等系统完成。

### **面试问题**

**Q1. What is Apache Airflow?**

**Answer:**

Apache Airflow is an open-source workflow orchestration platform used to programmatically author, schedule, and monitor workflows.

It represents workflows as Directed Acyclic Graphs (DAGs), where tasks are connected through dependencies.

Airflow manages task scheduling, execution, retries, and monitoring, while the actual data processing is typically performed by external systems such as Spark, Databricks, or BigQuery.

**Q2. Is Airflow an ETL tool?**

**Answer:**

Airflow is primarily an orchestration tool rather than an ETL processing engine.

It coordinates ETL tasks but does not normally process large datasets itself. For example, it can trigger a Databricks job, monitor its execution, and then trigger a BigQuery loading task.

## **1.2 Core Components**

[Apache Airflow® components | Astronomer Documentation](https://images.openai.com/static-rsc-4/ue6Y8x3St7VqExVvUcOBSWkvi5GjTXMNDd35wOoxFdMO2bN2NfzCujrnh-SjBeiBSCzN1YroO7TQ4vRMRx_L4hhly9-JxFobVMcrdapDCuOtAF5TFwWli5xCMb3zNWvu9V80vPjzh6f-g7swnEPokan6oMQI4XTx-bwLHHKid3Q?purpose=inline)

[astronomer.io](https://www.astronomer.io/docs/learn/airflow-components?utm_source=chatgpt.com)

Airflow 的核心组件可以分为以下几类：

|Component|Main responsibility|
|---|---|
|Metadata Database|存储 Airflow 元数据|
|DAG File Processor|解析 DAG Python 文件|
|Scheduler|决定哪些 Task 可以执行|
|Executor|管理 Task 的执行分配|
|Worker|真正执行 Task|
|API Server|提供 UI 和 API 接口|
|Triggerer|管理异步等待任务|

注意：Airflow 2.x 和 3.x 的架构存在差异。Airflow 3 将 API Server、DAG Processor 和 Task Execution 的职责边界进一步明确，因此面试时需要能够区分版本。

### **面试问题**

**Q1. What are the main components of Airflow architecture?**

**Answer:**

The main components are:

- Metadata Database: stores workflow metadata and execution states.
    
- DAG Processor: parses DAG files and serializes DAG definitions.
    
- Scheduler: determines when tasks are ready to run.
    
- Executor: coordinates task execution.
    
- Workers: execute actual task code.
    
- API Server: provides the web interface and REST API.
    
- Triggerer: handles asynchronous deferrable tasks.
    

**Q2. Does the Airflow Scheduler execute Python tasks?**

**Answer:**

No. The Scheduler determines which tasks are ready for execution and submits them to the Executor.

The actual task execution happens in the execution environment, such as a Celery Worker, Kubernetes Pod, or LocalExecutor process.

## **1.3 Project Structure**

典型 Airflow 项目目录：

```
airflow-project/
│
├── dags/
│   ├── etl_pipeline.py
│   └── data_quality.py
│
├── logs/
│
├── plugins/
│   ├── operators/
│   ├── hooks/
│   └── sensors/
│
├── config/
│
└── docker-compose.yaml
```

|Directory|Purpose|
|---|---|
|dags|存放 DAG Python 文件|
|logs|存放 Task execution logs|
|plugins|自定义 Operators、Hooks、Sensors 等扩展|
|config|自定义配置文件或运行所需配置|

Docker Compose 中：

```
volumes:
  - ${AIRFLOW_PROJ_DIR:-.}/dags:/opt/airflow/dags

  - ${AIRFLOW_PROJ_DIR:-.}/logs:/opt/airflow/logs

  - ${AIRFLOW_PROJ_DIR:-.}/config:/opt/airflow/config

  - ${AIRFLOW_PROJ_DIR:-.}/plugins:/opt/airflow/plugins
```

### **Bind Mount 是什么？**

```
Host Machine
     |
     | Bind Mount
     |
     v
Docker Container
/opt/airflow/dags
```

Bind Mount 将宿主机目录映射到 Docker Container 中。

例如：

在 Host Machine 修改：

```
airflow-project/dags/etl.py
```

Container 内对应的：

```
/opt/airflow/dags/etl.py
```

也会反映出修改。

**重要：**

在 CeleryExecutor 或 KubernetesExecutor 等分布式架构中，不能只保证 Scheduler 能访问 DAG 文件。

需要确保 DAG 文件也能被需要它的组件访问，例如 DAG Processor 和相关执行环境。常见方式包括 Git Sync、共享存储或镜像部署。

### **面试问题**

**Q. How do you deploy DAG files in a distributed Airflow environment?**

**Answer:**

DAG files must be available to the components that need to parse or execute them.

Common approaches include:

- Shared volumes.
    
- Git synchronization.
    
- Container images.
    
- CI/CD-based deployment.
    

In a distributed environment, I would avoid relying on a local directory available only to the Scheduler because other components may run on different machines or containers.

## **1.4 Metadata Database**

Airflow 通常使用 PostgreSQL 作为 Metadata Database，也支持其他受支持的数据库。

它负责保存 Airflow 自身的运行元数据。

主要包括：

|Metadata|Description|
|---|---|
|DAG definitions|Serialized DAG definitions|
|DAG Runs|每次 DAG 的运行记录|
|Task Instances|每个 Task 的执行状态|
|XComs|Task 之间传递的小型数据|
|Connections|数据库、云服务等连接配置|
|Variables|全局配置变量|
|Pools|Task 并发资源限制|
|Scheduler state|Scheduler 相关状态|

**Metadata DB 不存储业务数据。**

例如：

- 不存储整个 CSV 文件。
    
- 不存储 Spark DataFrame。
    
- 不存储 BigQuery 中的业务表。
    
- 不存储大型 ETL 中间结果。
    

业务数据通常放在：

- S3 / GCS / Azure Blob Storage
    
- PostgreSQL / MySQL
    
- BigQuery / Snowflake
    
- Databricks / Delta Lake
    

### **面试问题**

**Q1. What is stored in the Airflow Metadata Database?**

**Answer:**

It stores orchestration metadata, including DAG runs, task instances, task states, connections, variables, pools, and XCom records.

It does not store the actual business datasets processed by the pipelines.

**Q2. Why does Airflow need PostgreSQL?**

**Answer:**

PostgreSQL provides persistent storage for Airflow metadata.

The Scheduler, API Server, and other components use this database to coordinate workflow execution and retrieve task states.

In production, PostgreSQL is commonly preferred over SQLite because it supports concurrent access and is more suitable for production workloads.

## **1.5 DAG File Processor**

DAG File Processor 的核心职责是：**读取、解析和序列化 DAG 文件。**

运行流程：

```
DAG Python Files
       |
       v
DAG File Processor
       |
       | Import Python modules
       | Discover DAG objects
       | Parse tasks and dependencies
       |
       v
Serialized DAG
       |
       v
Metadata Database
       |
       v
Scheduler reads DAG information
```

### **工作过程**

1. 扫描 DAG Bundle 中的 DAG 文件。
    
2. Import Python 文件。
    
3. 执行 DAG 定义代码，提取 DAG、Task 和 Dependencies。
    
4. 将 DAG 序列化为 JSON-like representation。
    
5. 将 Serialized DAG 保存到 Metadata Database。
    
6. Scheduler 根据这些 DAG 信息决定何时创建 DAG Run、安排 Task。
    

注意：DAG 文件解析不等于执行 Task。

例如：

```
@dag(...)def my_dag():    @task    def extract():        print("Extracting data")    extract()my_dag()
```

解析阶段会识别 DAG 和 Task 的结构，但不会真正运行 `extract()` 中的业务逻辑。

### **min_file_process_interval**

你记录的这个配置：

```
[scheduler]
min_file_process_interval = 30
```

其核心含义是：

同一个 DAG 文件在两次解析之间需要满足的最小时间间隔。

例如：

```
10:00 Parse DAG
10:10 DAG file changes
10:20 Next eligible parsing time
```

这里假设配置为 20 秒，实际解析还受到 Processor 的扫描和调度影响。

主要目的：

- 避免重复解析相同文件。
    
- 减少 Python import 开销。
    
- 降低 DAG Processor 的 CPU 使用量。
    

注意不要把它与以下参数混淆：

|Configuration|Purpose|
|---|---|
|min_file_process_interval|同一个文件两次解析的最小间隔|
|dag_dir_list_interval（旧版相关配置）|DAG 文件目录扫描间隔|
|parsing_processes|并行解析 DAG 文件的进程数量|

实际配置名称和默认值应以所使用的 Airflow 版本为准。

### **面试问题**

**Q1. What happens when you add a new DAG Python file?**

**Answer:**

The DAG Processor discovers and parses the Python file, identifies the DAG definitions and task dependencies, and serializes the DAG into the Metadata Database.

The Scheduler then reads the serialized DAG information and uses it to create DAG runs and schedule tasks.

**Q2. Does the DAG Processor execute tasks?**

**Answer:**

No. It only parses DAG definitions and builds the workflow structure. Actual task execution happens later through the Executor and the execution environment.

**Q3. Why should you avoid heavy operations at the top level of a DAG file?**

**Answer:**

Airflow repeatedly parses DAG files. If the top-level code performs expensive database queries, API calls, or large computations, it can slow down DAG parsing and affect Scheduler performance.

I would move such operations inside task functions so they execute only when the task runs.

例如：

```
# Bad: executed during DAG parsingdata = requests.get("https://api.example.com/data")@dag(...)def my_dag():    ...# Better: executed when the task runs@taskdef extract_data():    data = requests.get("https://api.example.com/data")
```

## **1.6 API Server**

你记录的：

```
Web UI
   |
   v
FastAPI
   |
   v
Metadata Database
```

方向基本正确，但需要补充 Airflow 3 的架构。

API Server 的主要职责：

- 提供 Web UI。
    
- 提供 REST API。
    
- 接收用户触发 DAG 的请求。
    
- 查询 DAG Run 和 Task Instance 状态。
    
- 提供任务运行信息和日志访问能力。
    
- 为 Airflow 3 的 Task Execution API 提供接口。
    

Airflow 3 使用 API Server 替代了 Airflow 2 中传统 Webserver 的架构角色。

另外，Airflow 3 的 Worker 通过 Execution API 与 Airflow 通信，而不是像旧版本架构那样依赖 Task 进程直接访问 Metadata Database。

### **面试问题**

**Q. What is the role of the API Server in Airflow 3?**

**Answer:**

The API Server exposes the REST API and Web UI, allowing users and external applications to interact with Airflow.

It also provides the Execution API used by workers to communicate task execution state and related information back to Airflow.

This separation improves security because task execution code does not need direct access to the Metadata Database.

# **Part 2. Task, Operator and Execution Architecture**

## **2.1 DAG、Task、Operator、Task Instance**

这是 Airflow 最基础、也很容易被面试官追问的概念。

[Manage task and task group dependencies in Airflow | Astronomer Docs](https://images.openai.com/static-rsc-4/NA3Nh663Vrq1_-LHBsGx_LwX_4mK0pAcjItG8cC2vrLmdQQ9PVs1QmPbecFH3HkqYrbfzZn9tiwaamaZhY-FOD6j_wI9nCvyNyMIr6JJadETKE61FFtUvHZw_fUM8_6GpcEBAp06EHRQLBuyS3mixKJUbICBFJ3RwZWWAdaKkdk?purpose=inline)

[docs.astronomer.io](https://docs.astronomer.io/learn/managing-dependencies?utm_source=chatgpt.com)

|Concept|Explanation|
|---|---|
|DAG|定义整个 Workflow|
|Operator|定义一个 Task 应该执行什么|
|Task|DAG 中的一个工作单元|
|Task Instance|某个 DAG Run 中某个 Task 的具体执行实例|

### **DAG**

DAG = Directed Acyclic Graph。

- Directed：有方向。
    
- Acyclic：没有循环。
    
- Graph：由节点和边组成。
    

例如：

```
        Extract
           |
           v
       Transform
           |
       +---+---+
       |       |
       v       v
    Load A   Load B
       |       |
       +---+---+
           |
           v
        Validate
```

### **Operator**

Operator 是定义任务执行逻辑的模板。

常见 Operator：

|Operator|Purpose|
|---|---|
|PythonOperator|执行 Python 函数|
|BashOperator|执行 Shell 命令|
|SQLExecuteQueryOperator|执行 SQL|
|DatabricksSubmitRunOperator|提交 Databricks Job|
|TriggerDagRunOperator|触发另一个 DAG|
|Sensors|等待某个条件成立|

### **Task**

当你在 DAG 中实例化一个 Operator 时，就创建了一个 Task。

```
extract = PythonOperator(    task_id="extract",    python_callable=extract_data)
```

这里：

- `PythonOperator`：Operator 类型。
    
- `extract`：Task 对象。
    
- `task_id`：Task 的唯一标识符。
    

### **Task Instance**

假设 DAG 每天运行一次：

```
DAG: daily_etl

Run 2026-11-12:
    extract
    transform
    load

Run 2026-11-13:
    extract
    transform
    load
```

虽然两个 DAG Run 使用同一个 Task Definition，但每次运行都会产生不同的 Task Instance。

因此：

```
Task = Definition

Task Instance = Specific execution of a Task
                within a particular DAG Run
```

Task Instance 会记录：

- execution state
    
- start time
    
- end time
    
- duration
    
- try number
    
- hostname
    
- logs
    
- execution-related metadata
    

### **面试问题**

**Q1. What is the difference between a Task and a Task Instance?**

**Answer:**

A Task is a logical unit of work defined in a DAG, whereas a Task Instance represents a specific execution of that task within a particular DAG Run.

For example, if a DAG runs daily, the same task definition can generate one Task Instance for each daily DAG Run.

**Q2. Why must a DAG be acyclic?**

**Answer:**

A DAG represents a dependency graph. If a cycle exists, a task could depend directly or indirectly on itself, making it impossible to determine a valid execution order.

## **2.2 Scheduler**

Scheduler 是 Airflow 的核心调度组件。

它主要负责：

1. 读取 Serialized DAG。
    
2. 根据 Scheduling Interval 判断是否需要创建 DAG Run。
    
3. 检查 Task Dependencies。
    
4. 检查 Trigger Rules。
    
5. 检查资源和并发限制。
    
6. 将符合执行条件的 Task Instance 提交给 Executor。
    

核心理解：

**Scheduler 决定 Task 是否可以执行，但不一定亲自执行 Task。**

例如：

```
DAG Run Created
       |
       v
Check Dependencies
       |
       v
Check Trigger Rules
       |
       v
Check Concurrency Limits
       |
       v
Task Instance -> Scheduled
       |
       v
Submit to Executor
       |
       v
Task Instance -> Queued
```

Scheduler 还会负责处理任务状态、失败恢复和调度相关的元数据。

### **面试问题**

**Q1. What happens inside the Airflow Scheduler?**

**Answer:**

The Scheduler continuously evaluates DAG runs and task instances.

It checks whether a task's upstream dependencies have been satisfied, whether its trigger rule allows execution, and whether concurrency limits permit it to run.

If the task is eligible, the Scheduler submits it to the configured Executor.

**Q2. Can you run multiple Airflow Schedulers?**

**Answer:**

Yes. Airflow supports multiple Scheduler instances to improve scheduling throughput and availability.

They coordinate through the Metadata Database and use database-level mechanisms to avoid conflicting task scheduling.

## **2.3 Executor**

Executor 负责协调 Task 的实际执行。

这里需要纠正一个容易产生误解的地方：

**Executor 通常不是一个独立运行的 Worker 服务。它是 Scheduler 中负责 Task Execution Coordination 的机制。**

在 Airflow 3 中，Executor 是 Scheduler 进程中的配置组件，具体任务是否交给独立 Worker，取决于使用哪种 Executor。

### **三种最重要的 Executor**

[[Apache Airflow] Airflow Architecture - Bibliothek für Data-Engineering](https://images.openai.com/static-rsc-4/RIFpb43kCn1a7gtnZ0i2qk4DR97QMvTDcAunLSqWXHL2d6hR1Q7F5Z-LN07qhmsibmnB-xfaMbijKn2Bvk-i_JiSOV7Lk6dNMqAyii7AHEo4hP44LCWp6e6ah_5FzZyPkeKbecO8Ff0SVtAiZoY3zgXd25vFZS5Z3sbYtN46UVc?purpose=inline)

**1. LocalExecutor**

Task 在 Scheduler 所在机器上通过本地子进程执行。

适合小型部署，不需要独立 Celery Worker 或 Kubernetes Worker。

[Airflow 3.1 Setup With Celery Executor and StatsD for Monitoring | by Lorenzo Uriel | Medium](https://images.openai.com/static-rsc-4/3rNFFEwYQCs3WcWNl1JCnGShtw9kihGeJsxI-YChFUPrAyehVQg4UH6W0oFDPToErd3vbTZxmHcZG2FWk_FSLIz982cReS3oJU_z3UgSFK4OLvwxyNuEsVC5iSWHKMzjd3zOomAAaszbAripRv2KyoDiHzgg0gZg6hpmBmce5XM?purpose=inline)

**2. CeleryExecutor**

Scheduler 将 Task 发送到 Message Broker，由 Celery Worker 从 Queue 获取任务并执行。

适合需要持久化、水平扩展 Worker 的分布式架构。

[Kubernetes Executor | Apache Airflow Tutorials for Beginner](https://images.openai.com/static-rsc-4/tIHtU6C1EO2XFyeBxd0Guqn4djQmW9iTJ2zw9YLERqXvFcC72P2IB5z7esTMWGhKUw-i3CwnxyX5YCyKGkE_3tkVnByiBoq1RErhKCOnprE2aUxiFmrq4qpHKZOv-GBEqhdfLBddhZOF9miCiI-B7W5ekG8VAY-koBUTs5bK5dA?purpose=inline)

**3. KubernetesExecutor**

Scheduler 通过 Kubernetes API 创建 Pod，每个 Task Instance 在独立 Pod 中执行。

适合需要任务级资源隔离和弹性扩展的环境。

|Feature|LocalExecutor|CeleryExecutor|KubernetesExecutor|
|---|---|---|---|
|Execution location|Local machine|Celery Workers|Kubernetes Pods|
|Message Broker|No|Yes|No Celery Broker required|
|Worker|Local subprocesses|Persistent workers|Task-specific Pods|
|Isolation|Process-level|Worker/process-level|Pod-level|
|Scaling|Machine resources|Add workers|Add cluster capacity|
|Startup overhead|Low|Low if workers ready|Pod startup overhead|

### **面试问题**

**Q1. What is the difference between LocalExecutor, CeleryExecutor, and KubernetesExecutor?**

**Answer:**

LocalExecutor runs tasks as local processes on the Scheduler node.

CeleryExecutor distributes tasks through a message broker to persistent Celery workers.

KubernetesExecutor creates a separate Kubernetes Pod for each task instance.

I would use LocalExecutor for smaller workloads, CeleryExecutor for distributed workloads with relatively stable worker capacity, and KubernetesExecutor when task-level isolation and dynamic resource allocation are important.

**Q2. Does CeleryExecutor require Redis?**

**Answer:**

CeleryExecutor requires a message broker, such as Redis or RabbitMQ.

Redis can act as the broker that stores task messages until workers consume them.

Celery also commonly uses a result backend, although Airflow maintains its own task execution state in the Metadata Database.

**Q3. Why might you choose KubernetesExecutor over CeleryExecutor?**

**Answer:**

KubernetesExecutor provides task-level isolation because each task runs in its own Pod.

Different tasks can have different CPU, memory, dependencies, and container images.

However, Pod startup overhead and Kubernetes infrastructure complexity need to be considered.

## **2.4 Worker and Queue**

### **Worker**

Worker 是真正执行 Task 的地方。

例如：

```
Scheduler
    |
    v
Executor
    |
    v
Worker
    |
    v
Python / Bash / SQL / Spark submission
```

一个 Worker 可以同时执行多个 Task，具体取决于它的并发配置和资源。

在 Airflow 3 的任务执行架构中，Worker 会为 Task Instance 启动独立的子进程，Task 完成后清理执行进程。

### **Queue：理解两层 Queue**

你的笔记中把 Queue 分成 Execution Queue 和 Actual Queue，这个思路有帮助，但需要更精确地表达。

**第一层：Airflow Scheduler 的待调度 Task 集合**

Scheduler 会维护 Task Instance 状态，例如：

```
none
 |
 v
scheduled
 |
 v
queued
 |
 v
running
 |
 v
success
```

其中 `scheduled` 表示已满足调度条件，`queued` 表示已经提交给 Executor 等待执行。

这不是一个需要你额外部署的独立消息队列。

**第二层：Celery Message Broker Queue**

在 CeleryExecutor 下，Executor 会通过 Broker 将任务消息发送到 Celery Queue。

```
                    Airflow
                       |
                       v
                   Scheduler
                       |
                       v
                   Executor
                       |
                       | Send Task Message
                       v
               Redis / RabbitMQ
                  Message Broker
                       |
                  Celery Queue
                       |
              +--------+--------+
              |                 |
              v                 v
          Worker 1           Worker 2
              |                 |
              v                 v
          Execute Task      Execute Task
```

注意：

- Scheduler：决定 Task 是否满足运行条件。
    
- Executor：负责把任务交给执行系统。
    
- Broker：暂存、传递任务消息。
    
- Worker：接收任务并真正执行。
    

不是所有 Executor 都有第二层 Broker Queue。

### **指定 Queue**

例如：

```
@task(    queue="compute_heavy_queue")def process_large_dataset():    ...
```

Worker：

```
airflow celery worker \
    --queues compute_heavy_queue
```

在 Docker Compose 中可以配置：

```
airflow-worker:
  command: celery worker -q compute_heavy_queue
```

这样可以让专门的 Worker 消费指定 Queue。

例如：

```
default queue
      |
      +----> general workers

compute_heavy_queue
      |
      +----> high-memory workers
```

**注意：指定 Queue 不会自动创建具有更多 CPU 或内存的 Worker。你必须自己部署并配置对应 Worker。**

### **面试问题**

**Q1. How do you distribute different types of tasks to different workers?**

**Answer:**

With CeleryExecutor, I can define different queues and assign tasks to them.

For example, lightweight tasks can use the default queue, while memory-intensive Spark submission or processing tasks can use a dedicated queue.

I would then configure specific Celery workers to consume those queues and allocate suitable resources to them.

**Q2. What happens if a Celery worker goes down?**

**Answer:**

Tasks running on that worker may fail or become orphaned, depending on the failure scenario.

Airflow detects task state inconsistencies through its Scheduler and can recover or retry tasks according to its configuration.

I would also configure appropriate task retries, execution timeouts, worker health monitoring, and durable broker settings.

## **2.5 Triggerer and Deferrable Operators**

这是你笔记中很重要的一部分，也是比较容易在中高级 Data Engineer 面试中被问到的内容。

### **普通 Sensor 的问题**

假设需要等待 S3 文件：

```
from airflow.providers.amazon.aws.sensors.s3 import S3KeySensorwait_file = S3KeySensor(    task_id="wait_file",    bucket_name="my-bucket",    bucket_key="data.csv",    poke_interval=60)
```

普通 Sensor 在等待文件时仍然占用 Worker Slot（取决于使用的 mode）。

例如：

```
Worker 1
   |
   v
Wait for S3 file
   |
   | Wait 30 minutes
   |
   v
File available
   |
   v
Continue
```

如果有 100 个 Sensor 同时等待，就可能占用大量 Worker Slots。

### **Deferrable Operator**

Deferrable Operator 可以在不需要占用 Worker 执行资源时暂停 Task。

```
wait_file = S3KeySensor(    task_id="wait_file",    bucket_name="my-bucket",    bucket_key="data.csv",    deferrable=True,    poke_interval=60)
```

### **工作流程**

**Scheduler**

调度 Task

**Worker**

执行 Sensor，发现需要等待

**Deferred State**

释放 Worker Slot

**Triggerer**

使用异步机制等待事件

**Event occurs**

通知 Airflow 可以恢复执行

**Scheduler → Worker**

重新调度 Task，继续执行并完成

注意：Triggerer 不会执行原本 Task 的业务逻辑，它只负责异步等待事件。

### **Triggerer 配置**

```
[triggerer]
default_capacity = 1000
job_heartbeat_sec = 5
```

- `default_capacity`：一个 Triggerer 可以同时运行的 Trigger 数量上限。
    
- `job_heartbeat_sec`：Triggerer 心跳相关的时间间隔。
    

多个 Triggerer 可以提高异步等待任务的处理能力。

### **面试问题**

**Q1. What is the difference between a Sensor and a Deferrable Operator?**

**Answer:**

A traditional Sensor waits for a condition, potentially occupying a Worker Slot while waiting.

A Deferrable Operator can suspend itself and transfer its waiting logic to the Triggerer.

This releases the Worker Slot and improves resource utilization, especially when many tasks are waiting for external events.

**Q2. Does the Triggerer execute the actual task?**

**Answer:**

No. The Triggerer runs asynchronous triggers to monitor external events.

When the event occurs, the task is resumed through the Scheduler and executed again by a Worker.

**Q3. What is the difference between Sensor poke mode and reschedule mode?**

**Answer:**

In poke mode, the Sensor keeps running and occupies a Worker Slot while waiting.

In reschedule mode, the Sensor releases the Worker Slot between polling attempts and is scheduled again later.

Deferrable mode goes further by using asynchronous triggers managed by the Triggerer, allowing more efficient event-based waiting.

# **Part 3. XCom and Data Passing**

## **3.1 What is XCom?**

XCom = Cross Communication。

XCom 用来在不同 Task Instance 之间传递小规模数据。

例如：

```
Task A
  |
  | Return {"file": "orders.csv"}
  v
  XCom
  |
  v
Task B
```

XCom 默认存储在 Metadata Database 中。

常见用途：

- 传递文件路径。
    
- 传递 API response 的少量 metadata。
    
- 传递统计结果。
    
- 传递运行参数。
    

不适合传递：

- 大型 DataFrame。
    
- 几 GB 的 CSV。
    
- 大量 JSON records。
    
- 大型 Spark DataFrame。
    

大型数据应该存储在 S3、GCS、数据库或数据仓库中，然后通过 XCom 传递文件路径或数据引用。

## **3.2 TaskFlow API 自动传递 XCom**

你的例子使用的是 TaskFlow API。

推荐写法：

```
from airflow.sdk import dag, taskimport pendulum@dag(    dag_id="xcom_dag",    start_date=pendulum.datetime(2026, 1, 1),    schedule=None)def xcom_dag():    @task    def fetch_data():        data = {            "name": "Airflow",            "version": 3.0        }        return data    @task    def process_data(pulled_data: dict):        print(f"Processing data: {pulled_data}")    pulled_data = fetch_data()    process_data(pulled_data)xcom_dag()
```

这里发生了两件事：

1. `fetch_data()` 的返回值会自动 push 到 XCom，默认 key 是 `return_value`。
    
2. `process_data(pulled_data)` 会自动 pull 对应的 XCom。
    

同时，TaskFlow API 会根据数据依赖自动建立 Task Dependency。

```
fetch_data
     |
     v
process_data
```

注意：代码中的 `pulled_data` 在 DAG 构建阶段是一个 XComArg，而不是已经计算出来的 Python Dictionary。

## **3.3 do_xcom_push**

对于传统 Operator：

```
PythonOperator(    task_id="fetch_data",    python_callable=fetch_data,    do_xcom_push=True)
```

当 `do_xcom_push=True` 时，Operator 的返回值可以自动保存到 XCom。

对于 TaskFlow `@task`，默认也会 push 返回值，不需要每次显式声明 `do_xcom_push=True`。

## **3.4 手动 Pull XCom**

传统 PythonOperator：

```
def process_data(**kwargs):    ti = kwargs["ti"]    data = ti.xcom_pull(        task_ids="fetch_data",        key="return_value"    )    print(data)
```

BashOperator：

```
BashOperator(    task_id="print_xcom",    bash_command="echo {{ ti.xcom_pull(task_ids='fetch_data') }}")
```

这里使用 Jinja Template 从 XCom 读取值。

### **面试问题**

**Q1. What is XCom in Airflow?**

**Answer:**

XCom is a mechanism for passing small pieces of data between task instances.

For example, one task can return an S3 object path, and another task can retrieve that path through XCom.

XCom is not designed for transferring large datasets. For large data, I would store the data in external storage and pass only the reference through XCom.

**Q2. How does TaskFlow API handle XCom?**

**Answer:**

TaskFlow API automatically pushes the return value of a task to XCom and passes it to downstream tasks through XComArg.

It also automatically creates dependencies between tasks based on the data flow.

**Q3. What is the difference between XCom and Airflow Variables?**

**Answer:**

XCom is primarily used for communication between task instances, usually within a workflow execution.

Variables are used to store global configuration values that can be accessed across different DAGs and tasks.

For sensitive credentials, I would use Connections or an external secrets backend rather than plain Variables.

# **Part 4. Scheduling and Data Intervals**

这是 Data Engineer 面试中非常重要的部分，尤其是 Incremental Loading、Backfill 和 Catchup。

## **4.1 start_date、end_date、schedule**

一个 DAG 的 Scheduling 主要由以下参数控制：

|Parameter|Meaning|
|---|---|
|start_date|DAG 开始参与调度的起始时间|
|end_date|可选的调度结束边界|
|schedule|定义运行时间或事件触发方式|
|catchup|是否补跑过去未执行的调度区间|
|max_active_runs|同时运行的 DAG Runs 上限|
|is_paused_upon_creation|新创建 DAG 是否默认暂停|

示例：

```
from airflow.sdk import dag, taskimport pendulum@dag(    dag_id="daily_etl",    start_date=pendulum.datetime(        2026, 1, 1, tz="UTC"    ),    schedule="0 0 * * *",    catchup=False,    max_active_runs=1,    is_paused_upon_creation=False)def daily_etl():    @task    def extract():        print("Extracting data")    extract()daily_etl()
```

这里：

- 每天 UTC 00:00 调度。
    
- 从 2026-01-01 开始参与调度。
    
- 不自动补跑过去未执行的区间。
    
- 同时最多运行一个 DAG Run。
    
- 新创建时不默认暂停。
    

注意：`start_date` 是调度时间边界，不代表 DAG 一定会在这个时刻立即执行 Task。

## **4.2 Catchup**

假设：

```
start_date = 2026-01-01schedule = "@daily"catchup = True
```

当前时间：

```
2026-01-05
```

那么 Airflow 会为过去尚未创建的调度区间创建 DAG Runs。

```
Jan 1 → DAG Run
Jan 2 → DAG Run
Jan 3 → DAG Run
Jan 4 → DAG Run
Jan 5 → Future/current scheduling boundary
```

具体 DAG Run 数量取决于调度时间边界和当前时间，不应简单理解为每天都在 `start_date` 当天立即执行。

如果：

```
catchup=False
```

Airflow 通常只调度最新的可执行区间，而不会自动补齐所有过去的区间。

**Catchup 不等于 Retry。**

|Catchup|Retry|
|---|---|
|补充过去遗漏的 DAG Runs|重新执行失败的 Task|
|针对 DAG Run|针对 Task Instance|
|与调度区间有关|与任务执行失败有关|

### **面试问题**

**Q1. What is the difference between catchup and retry?**

**Answer:**

Catchup creates DAG runs for historical scheduling intervals that have not been processed.

Retry re-executes a failed task instance within a DAG run.

For example, catchup can backfill missing daily partitions, while retry can recover a task that failed because of a temporary API or network issue.

**Q2. When would you disable catchup?**

**Answer:**

I would disable catchup when historical execution is unnecessary or when processing all missed intervals could create excessive load on downstream systems.

For example, a pipeline that always processes the latest snapshot may not need historical DAG runs.

However, for incremental ETL pipelines, I would consider enabling catchup or using explicit backfill strategies to ensure historical data completeness.

## **4.3 Schedule Presets**

Airflow 提供预定义的 Scheduling Presets。

|Preset|Meaning|Cron|
|---|---|---|
|`@once`|只执行一次|—|
|`@hourly`|每小时|`0 * * * *`|
|`@daily`|每天|`0 0 * * *`|
|`@weekly`|每周|`0 0 * * 0`|
|`@monthly`|每月|`0 0 1 * *`|
|`@yearly`|每年|`0 0 1 1 *`|

注意：Preset 的具体运行时区由 DAG 的 Timezone 决定。

## **4.4 Cron Expression**

Cron 格式：

```
minute hour day_of_month month day_of_week
```

例如：

```
0 1,2,13 * * *
```

每天 01:00、02:00、13:00 运行。

```
0 10 * * Mon,Wed,Fri
```

每周一、周三、周五 10:00 运行。

```
0 10 1-10 * *
```

每月 1 号至 10 号，每天 10:00 运行。

注意：

Cron 的星期字段在不同系统中可能存在编号差异；Airflow 使用的 Cron 解析规则应以其支持的语法为准。

### **面试问题**

**Q. How would you schedule a DAG to run every weekday at 8 AM?**

**Answer:**

I would use:

```
schedule="0 8 * * 1-5"
```

The timezone should be explicitly configured according to the business requirement.

## **4.5 Logical Date、Execution Date 和 Data Interval**

高频面试重点

这是你原始笔记中最值得深入理解的知识点。

Airflow 并不是简单地认为：

```
DAG Run = A task triggered at a particular time
```

更准确地说：

**一个定时 DAG Run 通常对应一个 Data Interval。**

例如：

```
Daily Schedule: 00:00 UTC

Data Interval:
Nov 12 00:00 ───────── Nov 13 00:00
                       |
                       v
                 DAG Run starts
```

这里：

- `data_interval_start`：2026-11-12 00:00。
    
- `data_interval_end`：2026-11-13 00:00。
    
- `logical_date`：通常为该 DAG Run 的逻辑时间，传统定时 DAG 中通常等于 `data_interval_start`。
    
- 实际任务开始时间：可能是 2026-11-13 00:00 之后的任意时间。
    

### **三个核心参数**

|Parameter|Meaning|
|---|---|
|`logical_date`|DAG Run 的逻辑时间标识|
|`data_interval_start`|当前 DAG Run 负责处理的数据开始时间|
|`data_interval_end`|当前 DAG Run 负责处理的数据结束时间|

例如：

```
from airflow.sdk import dag, taskimport pendulum@dag(    dag_id="incremental_etl",    start_date=pendulum.datetime(2026, 1, 1, tz="UTC"),    schedule="@daily",    catchup=False)def incremental_etl():    @task    def extract_data(**context):        start = context["data_interval_start"]        end = context["data_interval_end"]        print(f"Extract from {start} to {end}")    extract_data()incremental_etl()
```

### **Incremental Loading 的实际应用**

假设每天处理前一天的订单数据。

```
SELECT *
FROM orders
WHERE created_at >= :start_date
  AND created_at < :end_date
```

参数：

```
start_date = data_interval_start
end_date   = data_interval_end
```

这样能够保证：

- 每次 DAG Run 处理自己的数据区间。
    
- 避免不同时间区间重叠。
    
- 支持历史数据补跑。
    
- 更容易实现幂等性。
    

**推荐使用左闭右开的时间区间** `[start, end)`**。**

原因是相邻区间可以无缝衔接：

```
Run 1: [Nov 12 00:00, Nov 13 00:00)

Run 2: [Nov 13 00:00, Nov 14 00:00)
```

不会产生重复或遗漏的边界记录。

### **面试问题**

**Q1. What is the difference between logical****_****date and actual execution time?**

**Answer:**

The logical date identifies the logical time of a DAG run. It does not necessarily represent the actual time when the task starts executing.

For a time-based DAG, the logical date is generally associated with the beginning of the data interval.

The actual execution time can be later because of scheduling delays or resource availability.

**Q2. Why is data****_****interval****_****start important for incremental loading?**

**Answer:**

It identifies the beginning of the data range that a particular DAG run is responsible for processing.

Combined with data_interval_end, it allows me to extract a specific time window.

This makes incremental loading more reliable and supports historical backfills without processing the entire dataset again.

**Q3. Why use a half-open interval** `[start, end)`**?**

**Answer:**

A half-open interval includes the start timestamp but excludes the end timestamp.

This allows adjacent intervals to connect without overlapping.

For example, one run processes `[00:00, 01:00)` and the next processes `[01:00, 02:00)`, avoiding duplicated boundary records.

## **4.6 Timetables**

Timetable 决定 DAG 如何计算下一次运行时间以及 Data Interval。

你记录的两个 Timetable 有不同的用途。

### **A. CronDataIntervalTimetable**

如果希望根据 Cron 计算数据区间：

```
from airflow.timetables.interval import CronDataIntervalTimetableschedule = CronDataIntervalTimetable(    "0 0 * * *",    timezone="UTC")
```

每天 00:00 划分一个新的数据区间。

### **B. CronTriggerTimetable**

如果希望在 Cron 指定的时间触发 DAG，而不是按照普通数据区间的逻辑划分：

```
from airflow.timetables.trigger import CronTriggerTimetableschedule = CronTriggerTimetable(    "0 0 * * *",    timezone="UTC")
```

它适合关注触发时刻的工作流。

注意：Trigger Timetable 与 Data Interval Timetable 对 logical date 和 data interval 的计算方式不同，不能仅凭 Cron 表达式就认为它们具有完全相同的行为。

### **C. DeltaDataIntervalTimetable**

基于固定时间间隔划分数据区间。

例如：

```
from airflow.timetables.interval import DeltaDataIntervalTimetablefrom datetime import timedeltaschedule = DeltaDataIntervalTimetable(    timedelta(hours=1))
```

适用于每小时一个数据区间的场景。

### **D. DeltaTriggerTimetable**

按照固定时间间隔触发 DAG：

```
from airflow.timetables.trigger import DeltaTriggerTimetableimport pendulumschedule = DeltaTriggerTimetable(    delta=pendulum.duration(days=10))
```

与 DataInterval Timetable 不同，它的核心关注点是触发时间，不是自然时间区间的边界。

### **对比**

|Timetable|核心机制|主要用途|
|---|---|---|
|CronDataIntervalTimetable|Cron + Data Interval|每天处理固定日期区间|
|CronTriggerTimetable|Cron + Trigger Time|在指定日历时间触发|
|DeltaDataIntervalTimetable|固定 Duration + Data Interval|每隔固定时间处理一个区间|
|DeltaTriggerTimetable|固定 Duration + Trigger Time|每隔固定时间触发|

**面试建议：**

不需要死记所有 Timetable 的 API，但一定要理解：

- Data Interval 和 Trigger Time 的区别。
    
- Logical Date 不等于实际执行时间。
    
- Incremental Loading 应使用正确的数据区间。
    
- Timezone 和 DST（夏令时）可能影响 Cron 调度。
    

### **面试问题**

**Q. What is a Timetable in Airflow?**

**Answer:**

A Timetable defines when a DAG should run and how its data intervals are calculated.

For example, a Cron-based data interval timetable can divide data into daily intervals, while a trigger timetable focuses on triggering a DAG at specific times.

I would choose the timetable based on whether the workflow processes time-based data intervals or simply needs to run at certain times.

## **4.7 Event-based Scheduling**

除了时间调度，Airflow 还支持事件触发。

例如：

- S3 文件到达。
    
- 上游数据集更新。
    
- 外部系统产生事件。
    
- 某个业务事件发生。
    

Airflow 3 支持使用 Event-Driven Scheduling 机制。

你记录的 Event Timetable 需要注意版本和 API 差异。较新的 Airflow 3 中还有 Event-Driven Scheduling / Asset Events 等机制，不能把所有事件触发都简单理解为固定的 Event List Timetable。

一个更常见的实际场景是：

```
New File Arrives
       |
       v
Object Storage Event
       |
       v
Event Listener / Asset Event
       |
       v
Airflow DAG Run
       |
       v
Process New Data
```

# **Part 5. Parallel Execution and Conditional Tasks**

## **5.1 Parallel Tasks**

Airflow 可以根据 DAG Dependencies 并行执行多个 Task。

例如：

```
from airflow.sdk import dag, task@dag(...)def parallel_dag():    @task    def extract():        return "data"    @task    def load_s3(data):        print("Load to S3")    @task    def load_bigquery(data):        print("Load to BigQuery")    data = extract()    s3 = load_s3(data)    bq = load_bigquery(data)    data >> [s3, bq]
```

执行逻辑：

```
       Extract
          |
     +----+----+
     |         |
     v         v
  Load S3   Load BQ
```

注意：`data >> [s3, bq]` 是多余的，因为 TaskFlow 的 XComArg 已经建立依赖。

另外，Task 是否真正并行还取决于资源限制：

- DAG `max_active_tasks`
    
- `parallelism`
    
- Pool slots
    
- Executor capacity
    
- Worker concurrency
    

### **面试问题**

**Q. How does Airflow achieve parallel task execution?**

**Answer:**

Airflow allows tasks without dependencies between them to execute concurrently.

The Scheduler submits eligible tasks to the Executor, and the actual concurrency depends on available workers, executor capacity, DAG-level limits, pools, and global parallelism settings.

## **5.2 Branching**

当需要根据数据或条件选择不同执行路径时，使用 BranchPythonOperator 或 `@task.branch`。

例如：

```
from airflow.sdk import dag, task@dag(...)def branch_dag():    @task    def fetch_api():        return [1, 2, 3, 4, 5]    @task.branch    def load_data_branch(api_data):        if len(api_data) > 10:            return "s3_load"        return "glue_load"    @task    def s3_load():        print("Load to S3")    @task    def glue_load():        print("Load using Glue")    data = fetch_api()    branch = load_data_branch(data)    s3 = s3_load()    glue = glue_load()    branch >> [s3, glue]branch_dag()
```

执行：

```
          Fetch API
              |
              v
          Branching
           /     \
          /       \
       S3 Load   Glue Load
          |         |
          v         v
       Success    Skipped
```

Branch Task 返回的是下游 Task ID，而不是 Python 函数本身。

没有被选择的路径会变成 `skipped`。

### **面试问题**

**Q. How does branching work in Airflow?**

**Answer:**

Branching allows a DAG to choose which downstream tasks should execute based on a condition.

The branch task returns the task ID or IDs of the selected downstream tasks. Other branches are marked as skipped.

I would use branching when different data conditions require different processing strategies.

## **5.3 Trigger Rules**

默认 Trigger Rule：

```
trigger_rule="all_success"
```

含义：所有 upstream tasks 都成功，当前 Task 才执行。

完整表格：

|Trigger Rule|Meaning|
|---|---|
|`all_success`|所有 upstream 成功|
|`all_failed`|所有 upstream 失败|
|`all_done`|所有 upstream 完成，无论状态|
|`one_success`|至少一个 upstream 成功|
|`one_failed`|至少一个 upstream 失败|
|`none_failed`|没有 upstream 失败，允许 skipped|
|`none_failed_min_one_success`|没有失败且至少一个成功|
|`none_skipped`|没有 upstream 被跳过|
|`always`|无论 upstream 状态如何都可以执行|

注意：Trigger Rule 的具体执行时机还受到 upstream 状态是否已经足够确定的影响。

### **一个经典面试场景**

```
        Branch
        /    \
       v      v
      A       B
       \      /
        \    /
         v  v
        Join
```

假设：

- Branch 选择 A。
    
- B 被标记为 Skipped。
    
- A 成功。
    

如果 Join 使用默认的 `all_success`：

```
@taskdef join():    print("Joining")
```

Join 可能因为一个 upstream 是 `skipped` 而被跳过。

解决：

```
from airflow.utils.trigger_rule import TriggerRule@task(    trigger_rule=TriggerRule.NONE_FAILED_MIN_ONE_SUCCESS)def join():    print("Joining")
```

这样：

- 没有 upstream 失败。
    
- 至少一个 upstream 成功。
    
- 允许其他 upstream 被跳过。
    

Join 就可以执行。

### **面试问题**

**Q1. What is the difference between all****_****success and all****_****done?**

**Answer:**

`all_success` requires every upstream task to succeed.

`all_done` only requires all upstream tasks to reach a completed state, regardless of whether they succeeded, failed, or were skipped.

For example, I would use `all_done` for cleanup or notification tasks that must run after all upstream tasks finish.

**Q2. Why can a downstream task be skipped after branching?**

**Answer:**

Branching marks unselected downstream tasks as skipped.

If a join task uses the default `all_success` trigger rule, the skipped upstream task can prevent it from running.

I would use `none_failed_min_one_success` when I want the join task to execute if at least one selected branch succeeds and none of the upstream tasks fail.

## **5.4 TaskGroup**

TaskGroup 用来对 DAG 中的 Tasks 进行逻辑分组。

```
from airflow.sdk import dag, task, task_group@dag(...)def etl_dag():    @task_group    def extract_group():        @task        def extract_orders():            print("Extract orders")        @task        def extract_customers():            print("Extract customers")        extract_orders()        extract_customers()    @task    def transform():        print("Transform data")    @task    def load():        print("Load data")    extract_group() >> transform() >> load()etl_dag()
```

结构：

```
      Extract Group
      /          \
 Orders        Customers
      \          /
       Transform
           |
           v
          Load
```

注意：

**TaskGroup 只是逻辑分组，不是独立执行环境。**

它不会自动创建 Worker、Pod 或新的 DAG Run。

### **面试问题**

**Q. What is the difference between TaskGroup and SubDAG?**

**Answer:**

TaskGroup is a visual and organizational grouping mechanism. Its tasks remain part of the same DAG.

SubDAG was an older mechanism that represented a DAG inside another DAG, introducing additional scheduling complexity.

TaskGroup is generally preferred because it is simpler and avoids many of the operational problems associated with SubDAGs.

# **Part 6. Cross-DAG Orchestration**

当一个项目有多个 DAG 时，可能需要让 DAG 之间产生依赖。

例如：

```
DAG A: Extract Raw Data
          |
          v
DAG B: Transform Data
          |
          v
DAG C: Data Quality
          |
          v
DAG D: Publish Data
```

Airflow 有两种常见的跨 DAG 协调方式。

## **6.1 TriggerDagRunOperator**

一个 DAG 主动触发另一个 DAG。

```
from airflow.sdk import dagfrom airflow.providers.standard.operators.trigger_dagrun import TriggerDagRunOperatorimport pendulum@dag(    dag_id="parent_dag",    start_date=pendulum.datetime(2026, 1, 1),    schedule="@daily",    catchup=False)def parent_dag():    trigger_child = TriggerDagRunOperator(        task_id="trigger_child_dag",        trigger_dag_id="child_dag",        wait_for_completion=True,        conf={            "source": "parent_dag"        }    )parent_dag()
```

参数解释：

|Parameter|Meaning|
|---|---|
|trigger_dag_id|被触发的 DAG|
|wait_for_completion|是否等待 Child DAG 完成|
|conf|传递给 Child DAG 的配置参数|
|reset_dag_run|是否重置已存在的对应 DAG Run，具体行为受版本及配置影响|

当：

```
wait_for_completion=True
```

Parent DAG 会等待 Child DAG 完成后才继续。

当：

```
wait_for_completion=False
```

Parent DAG 在成功发起触发请求后就可以继续执行，不等待 Child DAG 完成。

### **面试问题**

**Q. How can you trigger one DAG from another DAG?**

**Answer:**

I can use TriggerDagRunOperator.

It allows one DAG to trigger another DAG and optionally wait for the child DAG to complete.

I can also pass parameters through the `conf` argument so the child DAG knows which upstream workflow triggered it.

## **6.2 ExternalTaskSensor**

如果一个 DAG 不主动触发另一个 DAG，而是等待另一个 DAG 的执行结果，可以使用 ExternalTaskSensor。

```
from airflow.providers.standard.sensors.external_task import ExternalTaskSensorwait_for_upstream = ExternalTaskSensor(    task_id="wait_for_upstream",    external_dag_id="upstream_dag",    external_task_id="load_data",    mode="reschedule",    poke_interval=60,    timeout=3600)
```

这里：

- `external_dag_id`：需要等待的 DAG。
    
- `external_task_id`：需要等待的 Task。
    
- `mode="reschedule"`：等待期间释放 Worker Slot。
    
- `poke_interval`：检查间隔。
    
- `timeout`：最大等待时间。
    

### **TriggerDagRunOperator vs ExternalTaskSensor**

|Feature|TriggerDagRunOperator|ExternalTaskSensor|
|---|---|---|
|Main purpose|Trigger another DAG|Wait for another DAG/task|
|Creates a new DAG Run|Yes|No|
|Waits for existing run|Can wait for the triggered run|Yes|
|Typical use|Parent-child orchestration|Independent DAG coordination|

### **面试问题**

**Q. When would you use ExternalTaskSensor instead of TriggerDagRunOperator?**

**Answer:**

I would use ExternalTaskSensor when a DAG needs to wait for an existing task or DAG run in another workflow.

I would use TriggerDagRunOperator when I want the current DAG to explicitly start another DAG.

One important consideration is aligning the logical dates or data intervals between the two DAGs to avoid waiting for the wrong upstream run.

# **Part 7. Connections and Hooks**

## **7.1 Connections**

Connection 用于保存 Airflow 访问外部系统所需的连接信息。

例如：

```
Airflow
   |
   +---- PostgreSQL
   |
   +---- AWS S3
   |
   +---- Databricks
   |
   +---- BigQuery
   |
   +---- Snowflake
```

一个 Connection 通常包括：

|Field|Purpose|
|---|---|
|Conn Id|Connection 唯一标识|
|Conn Type|数据源类型|
|Host|主机地址|
|Login|用户名|
|Password|密码|
|Schema|数据库或 Schema|
|Port|端口|
|Extra|额外连接参数|

例如：

```
conn_id = postgres_default
conn_type = postgres
host = postgres.example.com
login = airflow_user
password = ********
port = 5432
```

在 Python 中：

```
from airflow.sdk import Connection
```

在实际 DAG 中，通常通过 Provider Hook 或 Operator 使用 Connection，而不是在业务代码中直接硬编码密码。

### **面试问题**

**Q. How do you manage credentials in Airflow?**

**Answer:**

I use Airflow Connections rather than hardcoding credentials in DAG files.

For production environments, I prefer integrating Airflow with a secrets backend, such as AWS Secrets Manager, Google Secret Manager, or HashiCorp Vault.

This improves security and allows credential rotation without modifying DAG code.

## **7.2 Hooks**

Hook 是连接外部系统的抽象接口。

例如：

- PostgresHook
    
- S3Hook
    
- BigQueryHook
    
- DatabricksHook
    

Hook 主要负责封装与外部系统的通信逻辑。

示例：

```
from airflow.providers.postgres.hooks.postgres import PostgresHookdef extract_data():    hook = PostgresHook(        postgres_conn_id="postgres_default"    )    records = hook.get_records(        "SELECT * FROM orders"    )    return records
```

### **Operator vs Hook**

|Operator|Hook|
|---|---|
|定义一个 Task|负责连接外部系统|
|负责编排执行|负责通信和操作|
|通常出现在 DAG 中|通常被 Operator 或 Python 代码使用|
|例如 PythonOperator|例如 PostgresHook|

### **面试问题**

**Q. What is the difference between an Operator and a Hook?**

**Answer:**

An Operator represents a unit of work in a DAG, while a Hook provides an interface for communicating with an external system.

For example, a database Operator can execute a SQL task, while a PostgresHook provides the underlying database connection and query functionality.

# **Part 8. Data-Aware Scheduling — Assets**

重要：Airflow 2.4+ / Airflow 3

传统 Airflow Scheduling 主要基于时间：

```
Every Day at 00:00
       |
       v
   DAG Run
```

但实际 Data Engineering 项目中，有时更关心：

**上游数据是否已经准备好，而不是当前时间是否到达。**

这就是 Data-Aware Scheduling 的意义。

Airflow 2.4 引入 Dataset Scheduling，Airflow 3 使用更广泛的 Asset 概念。

## **8.1 Asset 是什么？**

Asset 表示一个逻辑数据资源。

例如：

- S3 中的订单数据。
    
- BigQuery 中的 Customer Table。
    
- Snowflake 中的 Sales Table。
    
- Databricks 中的 Delta Table。
    

可以理解为：

```
DAG A
  |
  | Produces
  v
Orders Asset
  |
  | Triggers
  v
DAG B
  |
  v
Analytics
```

## **8.2 Producer DAG**

Airflow 3 示例：

```
from airflow.sdk import dag, task, Assetimport pendulumorders_asset = Asset(    "s3://my-bucket/orders/")@dag(    dag_id="producer_dag",    start_date=pendulum.datetime(2026, 1, 1),    schedule="@daily",    catchup=False)def producer_dag():    @task(outlets=[orders_asset])    def create_orders():        print("Create orders data")    create_orders()producer_dag()
```

这里：

```
outlets=[orders_asset]
```

表示该 Task 负责生产这个 Asset。

当 Task 成功完成后，Airflow 会记录对应的 Asset Event。

## **8.3 Consumer DAG**

```
from airflow.sdk import dag, task, Assetimport pendulumorders_asset = Asset(    "s3://my-bucket/orders/")@dag(    dag_id="consumer_dag",    schedule=[orders_asset],    start_date=pendulum.datetime(2026, 1, 1),    catchup=False)def consumer_dag():    @task    def analyze_orders():        print("Analyze latest orders")    analyze_orders()consumer_dag()
```

当 Producer DAG 中的 Task 成功更新 Asset 后，Consumer DAG 可以被触发。

### **重要注意事项**

**Airflow Asset 不是对 S3、BigQuery 或 Databricks 数据变化的自动监听器。**

例如：

```
Someone updates BigQuery table
           |
           X
     Airflow does not
     automatically know
```

Airflow 需要接收到 Asset Event 才能进行相应调度。

通常由 Airflow Task 在完成数据生产后产生 Asset Event，也可以通过适当的外部事件集成将更新通知 Airflow。

另外：

```
outlets=[orders_asset]
```

最好只声明 Task 实际负责更新的 Asset。

否则可能产生错误的下游触发。

## **8.4 Dataset / Asset vs TriggerDagRunOperator**

|Feature|Asset Scheduling|TriggerDagRunOperator|
|---|---|---|
|Dependency|Data dependency|Workflow dependency|
|Trigger condition|Asset update event|Explicit trigger|
|Coupling|Relatively loose|More direct|
|Typical use|Data producer → consumer|Parent → child workflow|
|Data readiness|Asset update signal|Depends on upstream logic|

### **面试问题**

**Q1. What is Data-Aware Scheduling in Airflow?**

**Answer:**

Data-Aware Scheduling allows DAGs to be triggered by updates to data assets rather than relying only on time-based schedules.

For example, a downstream analytics DAG can be triggered when an upstream ingestion DAG successfully updates a BigQuery table or an S3 dataset.

This makes pipelines more event-driven and reduces unnecessary polling.

**Q2. Does Airflow automatically detect changes in BigQuery or S3?**

**Answer:**

No. Declaring an Asset does not automatically monitor the external data source.

Airflow needs an Asset Event to be emitted, typically by a successful producer task or an external event integration.

**Q3. What is the difference between Dataset in Airflow 2 and Asset in Airflow 3?**

**Answer:**

Dataset was the earlier abstraction for data-aware scheduling.

Asset is the broader Airflow 3 concept, representing a data resource and supporting more expressive data-aware and event-driven workflows.

# **Part 9. Celery Monitoring — Flower**

[Monitoring and Management Guide — Celery 3.1.7 文档](https://images.openai.com/static-rsc-4/9SqKSvvRLlfcgtLTyWq8v6W-TEqm0sullK-6ZqHhi7qhQC9ZBsXO3TCMjxZk3VnidF1_7bYVleZvBpEaExYh62Qb6p8DFgdWcDyBxKncdp71PdrinYUhpLw7DN-IvQEHl-vyH_JhRm6B5TYnFa4LNuO-Ffwkj3fSi7wTooXW3Rw?purpose=inline)

[docs.jinkan.org](https://docs.jinkan.org/docs/celery/userguide/monitoring.html?utm_source=chatgpt.com)

## **9.1 What is Celery?**

Celery 是一个分布式 Task Queue Framework。

Airflow 可以使用 CeleryExecutor 将 Task 分发给多个 Celery Workers。

```
Airflow Scheduler
       |
       v
CeleryExecutor
       |
       v
Redis / RabbitMQ
       |
       v
Celery Workers
```

Celery 的核心组件：

|Component|Responsibility|
|---|---|
|Producer|发送任务消息|
|Broker|传递和暂存任务消息|
|Worker|消费并执行任务|
|Result Backend|可选的任务结果存储|
|Flower|Worker 和任务监控|

注意：

Airflow Metadata DB 和 Celery Result Backend 是不同的概念。Airflow 自己维护 DAG Run 和 Task Instance 的状态。

## **9.2 Flower**

Flower 是 Celery 的 Web-based Monitoring Tool。

它可以监控：

- Worker 是否在线。
    
- Worker 正在执行什么任务。
    
- Task 的执行状态。
    
- Queue 中的任务。
    
- Worker 负载。
    
- Worker 相关事件。
    

例如：

```
Flower Dashboard
       |
       +---- Worker 1: Online
       |
       +---- Worker 2: Online
       |
       +---- Queue: compute_heavy_queue
       |
       +---- Active Tasks
       |
       +---- Pending Tasks
```

### **面试问题**

**Q. What is Flower and why is it useful in Airflow?**

**Answer:**

Flower is a web-based monitoring tool for Celery.

When Airflow uses CeleryExecutor, Flower helps monitor Celery workers, task execution, and worker availability.

It is useful for diagnosing worker issues and understanding task distribution.

**补充：** Flower 不是 Airflow 的必需组件，也不是 Airflow Web UI 的替代品。

Airflow UI 关注 DAG 和 Task Instance 的工作流状态；Flower 更关注 Celery 系统本身。

# **Part 10. Concurrency and Resource Management**

这是原始笔记中缺少、但实际 Data Engineer 面试非常容易出现的一块。

## **10.1 Airflow Parallelism**

Airflow 中有多个层级的并发限制，不能只靠 Worker 数量决定并发。

|Configuration|Meaning|
|---|---|
|`parallelism`|整个 Airflow 部署中允许的并发 Task Instances 数量上限（受 Executor 和版本机制影响）|
|`max_active_tasks`|单个 DAG 的最大并发 Task 数|
|`max_active_runs`|单个 DAG 同时运行的 DAG Run 数量|
|`max_active_tis_per_dag`|某个 Task 在同一 DAG 内允许同时运行的实例数|
|`max_active_tis_per_dagrun`|某个 Task 在单次 DAG Run 内允许同时运行的实例数|
|`pools`|对共享资源设置并发限制|

示例：

```
@dag(    dag_id="etl_pipeline",    max_active_runs=2,    max_active_tasks=5)def etl_pipeline():    ...
```

含义：

- 最多两个 DAG Runs 同时活动。
    
- 该 DAG 最多五个 Task Instances 同时活动。
    

## **10.2 Pools**

Pool 用来限制某些共享资源的并发使用量。

例如：

假设外部 PostgreSQL 数据库只能支持 5 个并发查询。

创建一个：

```
Pool: postgres_pool
Slots: 5
```

然后：

```
@task(    pool="postgres_pool",    pool_slots=1)def query_postgres():    ...
```

即使 Airflow 有 50 个 Worker，也不能让这个 Pool 中超过 5 个 Slot 同时被占用。

如果某个任务：

```
pool_slots=2
```

那么它会占用两个 Pool Slots。

### **为什么需要 Pools？**

避免：

- 数据库连接数过多。
    
- API Rate Limit。
    
- 外部系统过载。
    
- 多个 DAG 同时抢占有限资源。
    

### **面试问题**

**Q1. How do you control concurrency in Airflow?**

**Answer:**

I use several levels of concurrency controls.

At deployment level, I configure `parallelism`. At DAG level, I use `max_active_runs` and `max_active_tasks`.

For individual tasks, I can use task-level concurrency limits and Pools to protect shared resources such as databases and external APIs.

**Q2. What is the difference between Pools and Queues?**

**Answer:**

A Queue determines where a task is routed for execution, particularly when using CeleryExecutor.

A Pool limits how many tasks can use a shared resource concurrently.

For example, I can route a task to a high-memory worker queue while also restricting it to a database pool with five available slots.

# **Part 11. Reliability, Retry and Idempotency**

这部分是实际生产环境中非常重要的知识，也是荷兰中高级 Data Engineer 面试经常会考察的内容。

## **11.1 Retry**

当 Task 失败时，Airflow 可以自动重试。

```
from datetime import timedelta@task(    retries=3,    retry_delay=timedelta(minutes=5))def extract_data():    ...
```

含义：

- 最多重试 3 次。
    
- 每次失败后等待 5 分钟。
    
- 不包括第一次执行，因此最多执行 4 次。
    

还可以配置：

```
@task(    retries=3,    retry_exponential_backoff=True,    max_retry_delay=timedelta(minutes=30))def extract_data():    ...
```

指数退避可以逐渐增加重试间隔，避免连续请求失败的外部服务。

例如：

```
First failure  → Wait 1 min
Second failure → Wait 2 min
Third failure  → Wait 4 min
```

实际间隔受到 Airflow 的指数退避算法和最大延迟限制影响。

## **11.2 Idempotency**

非常重要的面试知识

Idempotency（幂等性）意味着：

**同一个操作执行一次或多次，最终结果保持一致。**

例如：

一个 ETL Task 处理：

```
2026-11-13 orders
```

如果执行失败，Airflow 可能重新执行该 Task。

如果每次执行都是：

```
INSERT INTO target_table
SELECT * FROM source_table;
```

那么可能出现重复数据。

### **更好的实现方式**

使用 MERGE：

```
MERGE INTO target_table AS target
USING staging_table AS source
ON target.order_id = source.order_id

WHEN MATCHED THEN
    UPDATE SET
        target.amount = source.amount

WHEN NOT MATCHED THEN
    INSERT (
        order_id,
        amount
    )
    VALUES (
        source.order_id,
        source.amount
    );
```

或者：

1. 先删除当前数据区间。
    
2. 再重新插入当前区间。
    
3. 使用 Transaction 保证一致性（如果目标数据库支持）。
    

```
DELETE FROM target_table
WHERE order_date >= :start_date
  AND order_date < :end_date;

INSERT INTO target_table
SELECT *
FROM staging_table;
```

实际生产中还需要考虑事务边界，避免 Delete 成功但 Insert 失败导致数据丢失。

### **面试问题**

**Q1. How do you make Airflow tasks idempotent?**

**Answer:**

I design tasks so that executing the same task multiple times produces the same final result.

For example, for incremental ETL, I can use a deterministic data interval and perform a MERGE operation based on business keys.

Alternatively, I can overwrite a specific partition rather than blindly appending records.

This is important because Airflow may retry failed tasks or rerun historical DAG runs.

**Q2. Does Airflow guarantee exactly-once execution?**

**Answer:**

No. Airflow should not be treated as an exactly-once processing engine.

Tasks can be retried, and failures can happen between an external operation completing and Airflow recording its success.

Therefore, I design downstream operations to be idempotent and use transactions, unique keys, or deduplication where appropriate.

## **11.3 Timeouts**

需要区分：

|Parameter|Purpose|
|---|---|
|execution_timeout|单个 Task Instance 的最大执行时间|
|dagrun_timeout|一个 DAG Run 的最大执行时间|
|sensor timeout|Sensor 等待条件的最大时间|

示例：

```
from datetime import timedelta@task(    execution_timeout=timedelta(minutes=30))def process_data():    ...
```

如果任务运行超过 30 分钟，就会触发超时处理。

### **面试问题**

**Q. How do you prevent a task from running indefinitely?**

**Answer:**

I configure `execution_timeout` for individual tasks and `dagrun_timeout` for the overall DAG run.

For Sensors, I also configure an appropriate timeout to prevent them from waiting indefinitely.

# **Part 12. Logging, Monitoring and Error Handling**

## **12.1 Logs**

Airflow 记录每个 Task Instance 的执行日志。

例如：

```
logs/
  dag_id=daily_etl/
    run_id=scheduled__2026-11-13/
      task_id=extract/
        attempt=1.log
```

日志可以帮助排查：

- Task 为什么失败。
    
- API 请求是否成功。
    
- SQL 是否执行。
    
- Task 执行时间。
    
- Retry 的情况。
    

生产环境中通常建议使用 Remote Logging。

例如：

```
Airflow Worker
      |
      v
Remote Log Storage
      |
      +---- S3
      |
      +---- GCS
      |
      +---- Azure Blob Storage
```

这样即使 Worker 被销毁，日志仍然可以保留。

## **12.2 Callbacks**

Airflow 支持在任务或 DAG 状态变化时触发 Callback。

常见 Callback：

|Callback|Trigger|
|---|---|
|on_success_callback|Task 成功|
|on_failure_callback|Task 失败|
|on_retry_callback|Task 重试|
|on_execute_callback|Task 即将执行|
|on_skipped_callback|Task 被跳过|

例如：

```
def notify_failure(context):    print("Task failed!")@task(    on_failure_callback=notify_failure)def extract_data():    ...
```

实际项目中可以通过 Callback 发送：

- Slack Notification。
    
- Microsoft Teams Notification。
    
- Email Alert。
    
- PagerDuty Alert。
    

注意：Callback 是补充通知机制，不能代替完整的监控系统。不同 Callback 对应的触发时机也不完全相同。

### **面试问题**

**Q1. How do you monitor Airflow pipelines in production?**

**Answer:**

I would combine Airflow's UI and task logs with centralized monitoring.

I would monitor DAG run failures, task duration, retries, queue delays, worker health, and scheduling latency.

I would also integrate notifications with tools such as Slack or PagerDuty and use remote logging to retain logs beyond worker lifecycles.

**Q2. How do you handle task failures?**

**Answer:**

First, I classify the failure.

For transient failures, such as temporary network issues or API rate limits, I configure retries with exponential backoff.

For permanent failures, such as invalid data or schema changes, I prefer failing early and notifying the responsible team.

I also make sure the task is idempotent so that retries do not produce duplicated or inconsistent data.

# **Part 13. Production Deployment and CI/CD**

这一部分是 Data Platform Engineer 和 Cloud Data Engineer 面试的重要补充。

## **13.1 DAG Deployment**

实际生产中，不建议通过手动修改生产环境中的 DAG 文件进行部署。

推荐：

```
Developer
    |
    v
GitHub Repository
    |
    v
Pull Request
    |
    v
Code Review
    |
    v
CI Pipeline
    |
    +---- Syntax Validation
    |
    +---- DAG Import Test
    |
    +---- Unit Test
    |
    v
CD Pipeline
    |
    v
Airflow Environment
```

常见部署方法：

- Git Sync。
    
- Docker Image。
    
- Kubernetes / Helm。
    
- CI/CD 自动发布 DAG Bundle。
    

## **13.2 Testing**

可以使用 pytest 测试 Task 逻辑：

```
def transform_data(data):    return [        item.upper()        for item in data    ]def test_transform_data():    result = transform_data(["a", "b"])    assert result == ["A", "B"]
```

还可以进行：

- DAG Import Tests。
    
- DAG Structure Tests。
    
- Operator Tests。
    
- Integration Tests。
    
- Data Quality Tests。
    

### **面试问题**

**Q. How would you deploy Airflow DAGs to production?**

**Answer:**

I would use Git-based version control and CI/CD.

When a developer opens a pull request, the pipeline runs syntax checks, DAG import tests, and unit tests.

After approval, the deployment pipeline publishes the DAG files through Git Sync, container images, or another supported DAG deployment mechanism.

I would also separate development, testing, and production environments and manage environment-specific configurations securely.

# **Part 14. Important Airflow Concepts You Should Also Know**

下面是原始笔记没有覆盖，但建议在荷兰 Data Engineer 面试前补充的知识点。

## **14.1 Dynamic Task Mapping**

当任务数量在运行时才确定时，可以使用 Dynamic Task Mapping。

例如：

需要处理 5 个客户文件，但文件数量并不是固定的。

```
from airflow.sdk import dag, task@dag(...)def dynamic_mapping_dag():    @task    def get_files():        return [            "file1.csv",            "file2.csv",            "file3.csv"        ]    @task    def process_file(file):        print(f"Processing {file}")    files = get_files()    process_file.expand(file=files)dynamic_mapping_dag()
```

Airflow 会根据输入列表动态创建 Task Instances。

```
          Get Files
              |
              v
       Dynamic Mapping
        /     |     \
       v      v      v
    File 1  File 2  File 3
```

注意：

- DAG Parsing 阶段不需要预先知道全部 Task 数量。
    
- 运行时根据输入生成 Mapped Task Instances。
    
- 适合文件处理、批量 API 请求和分区处理。
    

### **面试问题**

**Q. What is Dynamic Task Mapping?**

**Answer:**

Dynamic Task Mapping allows Airflow to create multiple task instances at runtime based on upstream output.

For example, if an upstream task discovers 100 files, Airflow can dynamically create 100 mapped task instances to process them in parallel.

This avoids having to define every task statically in the DAG.

## **14.2 Pools vs Priority Weight**

除了 Pool，还需要知道 Task Priority。

```
@task(    priority_weight=10,    pool="database_pool")def important_task():    ...
```

- Pool：限制资源并发。
    
- Priority Weight：影响任务调度优先级。
    
- Queue：决定任务发送到哪个执行队列。
    

三者不要混淆。

## **14.3 Variables vs Params**

|Concept|Purpose|
|---|---|
|Variables|全局配置|
|Params|DAG Run 的参数|
|XCom|Task 间传递数据|
|Connections|外部系统认证和连接信息|

例如：

```
@dag(    params={        "environment": "dev"    })def my_dag():    ...
```

Params 可以在触发 DAG 时传递不同的运行参数。

## **14.4 Sensors vs Assets**

|Sensor|Asset|
|---|---|
|等待一个条件|表示一个数据资源|
|常用于轮询外部系统|常用于数据更新事件驱动|
|可能占用 Worker|可以基于事件触发下游|
|可使用 Deferrable 模式|依赖 Asset Events|

例如：

- 等待 S3 文件：S3KeySensor。
    
- 等待 BigQuery 表生产完成：可以通过 Asset Event 实现数据依赖。
    
- 等待外部系统任务完成：可以使用相应 Sensor 或 Deferrable Operator。
    

# **Part 15. Airflow Interview 综合场景题**

这一部分建议重点练习，因为荷兰 Data Engineer 面试通常不仅考定义，还会通过实际项目场景判断你是否真正理解 Airflow。

## **15.1 Architecture 场景题**

**Q1. Explain the complete lifecycle of an Airflow task, from DAG definition to execution.**

必会

**Answer:**

1. A developer writes a DAG Python file and deploys it to the DAG bundle.
    
2. The DAG Processor discovers and parses the DAG file.
    
3. The parsed DAG structure is serialized and stored in the Metadata Database.
    
4. The Scheduler reads the serialized DAG and creates DAG Runs according to the schedule.
    
5. The Scheduler evaluates task dependencies, trigger rules, and concurrency limits.
    
6. Eligible tasks are submitted to the Executor.
    
7. Depending on the Executor, tasks run locally, on Celery Workers, or in Kubernetes Pods.
    
8. Workers execute the task and report execution status through Airflow's execution mechanism.
    
9. The Metadata Database stores the updated task state, and users can monitor the result through the API Server and UI.
    

**Q2. Your Airflow Scheduler is overloaded. How would you troubleshoot it?**

**Answer:**

I would investigate several potential bottlenecks:

- Excessive DAG parsing due to expensive top-level Python code.
    
- Too many DAG files or excessive DAG complexity.
    
- Too many concurrent DAG runs and task instances.
    
- Metadata Database performance and connection contention.
    
- Excessive scheduling activity caused by frequent schedules.
    

I would also review Scheduler metrics, DAG Processor performance, database query latency, and task queue delays.

Possible improvements include optimizing DAG parsing, adjusting parsing concurrency, reducing unnecessary scheduling frequency, and scaling the relevant Airflow components.

## **15.2 Execution 场景题**

**Q3. You have 1,000 tasks that need to execute in parallel. How would you design the Airflow architecture?**

**Answer:**

I would first estimate the CPU, memory, and execution time requirements of the tasks.

For distributed execution, I would consider CeleryExecutor or KubernetesExecutor.

With CeleryExecutor, I can add multiple workers and distribute tasks through queues.

With KubernetesExecutor, each task can run in its own Pod with dedicated resource requests and limits.

I would also configure:

- Global parallelism.
    
- DAG-level concurrency.
    
- Pools.
    
- Worker capacity.
    
- Database connection limits.
    

I would avoid launching too many tasks simultaneously if downstream systems cannot handle the load.

**Q4. A task is waiting for an external API response for 30 minutes. How would you optimize it?**

**Answer:**

I would consider using a Deferrable Operator.

Instead of occupying a Worker Slot while waiting, the task can defer itself and transfer its waiting logic to the Triggerer.

When the API response becomes available, the task is rescheduled and resumes execution.

This improves Worker utilization, especially when many tasks are waiting for external events.

## **15.3 Data Engineering 场景题**

**Q5. How would you implement incremental data loading using Airflow?**

**Answer:**

I would use a time-based DAG with `data_interval_start` and `data_interval_end`.

The extraction query would use a half-open interval:

```
SELECT *
FROM source_table
WHERE updated_at >= :start_date
  AND updated_at < :end_date;
```

I would then load the data into a staging table and perform a MERGE into the target table.

I would ensure the process is idempotent so that retries and historical backfills do not create duplicated records.

For late-arriving data, I would also consider a lookback window or a separate reconciliation process.

**Q6. Your upstream DAG fails. How do you prevent the downstream DAG from processing incomplete data?**

**Answer:**

I would establish an explicit dependency between the upstream and downstream workflows.

Depending on the architecture, I could use:

- TriggerDagRunOperator.
    
- ExternalTaskSensor.
    
- Asset-based scheduling.
    

The downstream workflow should only run after the required upstream task or data asset has been successfully completed.

I would also validate data completeness before publishing the final dataset.

**Q7. A DAG failed halfway through. How would you recover it?**

**Answer:**

I would first identify the failed task and determine whether the failure was transient or caused by a permanent issue.

For transient failures, I would use retries.

For permanent failures, I would fix the underlying problem and clear or rerun the failed task.

I would also verify whether upstream tasks need to be rerun and whether the downstream operations are idempotent.

For historical data recovery, I could use Airflow backfill to process the missing data intervals.

**Q8. How would you handle late-arriving data?**

**Answer:**

I would use a lookback window to reprocess a limited range of previous data intervals.

For example, if today's pipeline processes the previous day's data, I could also reprocess the last three days to capture late-arriving records.

I would use MERGE or partition overwrite to avoid duplicates.

For critical pipelines, I would add reconciliation and data quality checks to identify missing records.

## **15.4 Production 场景题**

**Q9. How would you prevent Airflow from overwhelming an external database?**

**Answer:**

I would configure an Airflow Pool to limit the number of concurrent tasks accessing that database.

I would also consider task-level concurrency limits, connection pooling, retry backoff, and API or database rate limits.

This allows Airflow to run tasks concurrently without exceeding downstream system capacity.

**Q10. What happens if the Metadata Database becomes unavailable?**

**Answer:**

Airflow depends heavily on the Metadata Database to coordinate DAG and task states.

If it becomes unavailable, scheduling, task state updates, and UI/API operations may be disrupted.

I would investigate database availability, connection limits, disk usage, and query performance.

For production, I would use a highly available database configuration, backups, monitoring, and a tested recovery strategy.

**Q11. How would you design an Airflow pipeline for a large Databricks ETL project?**

**Answer:**

I would use Airflow as the orchestration layer and Databricks as the data processing engine.

For example:

```
Airflow
   |
   v
Check Source Availability
   |
   v
Submit Databricks Job
   |
   v
Wait for Job Completion
   |
   v
Data Quality Validation
   |
   v
Publish Delta Tables
   |
   v
Trigger Downstream DAG
```

I would use Databricks operators or APIs to submit and monitor jobs.

I would pass execution parameters such as data intervals to Databricks, use Airflow Connections or a secrets backend for credentials, and make the data processing idempotent.

For large workloads, I would avoid processing large datasets directly inside Airflow workers.