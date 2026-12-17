
这五个故事分别体现不同层次的 Data Engineering 能力：

**你的项目能力结构**

**1. Large-scale ETL Performance Optimization**

30% faster

Dataproc · Spark · Airflow · Elasticsearch · Resource Scheduling

**2. Airflow 2 → 3 Migration & Orchestration Reliability**

DAG Parsing · REST API · Idempotency · Distributed Orchestration

**3. Airflow Runtime Observability & BigQuery Analytics**

REST Pagination · BigQuery · MERGE · Metadata Engineering

**4. Production Infrastructure & Disk Optimization**

Linux · GCSFuse · Disk Management · Airflow Reliability

**5. Resilient Retry & Failure Recovery**

Deterministic Jitter · SHA-256 · Retry Backoff · Elasticsearch

我的建议是：Story 1 和 Story 2 作为简历最主要的两个项目亮点；Story 3 和 Story 4 展现你具备平台工程能力；Story 5 作为一个很好的分布式系统设计面试案例。

下面我按照欧洲 Data Engineer / Data Platform Engineer 面试的标准，分别整理每个故事的：

1. 项目背景和真实困难（Problem）。
    
2. 技术挑战和设计取舍（Engineering Challenge）。
    
3. 技术实现（Implementation）。
    
4. 简历英文描述（Resume Bullets）。
    
5. 面试可能的问题及回答思路（Interview Questions）。
    

# **Story 1 — Large-scale ETL Performance Optimization & Elasticsearch Load Balancing**

30% runtime reduction

25% lower ES peak load

## **1. 项目背景（Problem）**

你维护的是一个面向 100 多个国家的数据处理平台。

不同国家的数据量差异很大，但是多个国家共享同一套 GCP Dataproc 资源。

随着新的业务数据接入，原来的 ETL pipeline 出现了性能问题：

- 数据处理量增加，Spark jobs 执行时间变长。
    
- 不同国家的数据量不均衡，部分任务消耗更多 executor 和 memory。
    
- 多个 ETL 任务共享 Dataproc，容易出现资源竞争。
    
- ETL 完成后，还需要将处理结果加载到 Elasticsearch。
    

这里存在一个关键的架构约束：

**Elasticsearch 同时被 Nightly Build 和 FVS Engine 使用。**

因此，ETL 不能单纯追求最高并发量。即使 Dataproc 可以同时处理更多数据，也不代表 Elasticsearch 能够承受相同的写入吞吐量。

这是一个典型的生产环境问题：

**How do you maximize ETL throughput without overwhelming downstream systems?**

## **2. 核心技术挑战（Engineering Challenges）**

我认为这个故事最值得强调的是三个层次的资源管理。

### **Challenge A：Dataproc 资源与 Airflow 并发控制**

提高 Airflow concurrency 可以增加任务并行度，但如果 Dataproc 的资源有限，会导致：

- Executor 分配不足。
- Pending memory 增加。
- YARN memory pressure。
- Spark stages 执行变慢。
- 多个 Spark jobs 相互竞争。

所以需要协调两个层次：

|层次|控制目标|关键配置|
|---|---|---|
|Airflow DAG|控制整体任务并发|`max_active_runs`|
|Airflow Tasks|控制活跃任务数量|`max_active_tasks`|
|Airflow Pools|控制不同资源类型的任务|`pool`, `pool_slots`|
|Dataproc|控制 Spark 资源|Executors、Memory、Autoscaling|

你的配置逻辑：

```
max_active_runs = 1 max_active_tasks = etl_concurrency
```

这里要注意：

`max_active_runs=1` 控制同一个 DAG 同时运行的 DAG Run 数量。

`max_active_tasks` 控制同一个 DAG 的活跃任务数量，而不是整个 Airflow 环境的全局任务数量。

`etl_concurrency` 则可以根据不同环境配置不同的吞吐量上限。

### **Challenge B：Elasticsearch 下游背压（Backpressure）**

这是整个故事最有价值的部分。

你不是简单地限制所有 Elasticsearch task，而是根据不同任务的资源消耗进行分类。

**Airflow Pool Resource Allocation**

**Pool 1 — Dataproc Tasks**

控制 Spark / Dataproc job 的并发，避免计算资源竞争。

**Pool 2 — Normal Elasticsearch Load**

控制普通 transaction indexing 的写入并发。

**Pool 3 — Heavy Elasticsearch Load**

控制大型 document、mapping 和 segment 压力较高的任务。

每个 Pool 设置独立的 slot capacity，任务根据资源消耗占用相应 slot。

为什么需要分开？

因为两种 Elasticsearch workload 的资源特征不一样：

|Workload|资源特征|主要风险|
|---|---|---|
|Transaction tasks|高吞吐、持续写入|Bulk queue 和 write pressure|
|Case tasks|大型 document、复杂 mapping|JVM heap、segment、merge pressure|

==🔴如果两种任务共享同一个 pool：==

- ==🔴普通任务可能被大型任务占满的 slot 阻塞。==
    
- ==🔴大型任务可能和 transaction workload 同时争夺 Elasticsearch 资源。==
    
- ==🔴无法针对不同 workload 单独调节吞吐量。==
    

==🔴因此，使用独立 pools 和 slots 实现 workload isolation。==

==🔴同时，对关键的 heavy tasks 设置较高的 `priority_weight`，在队列竞争时优先调度关键任务。==

==🔴这里需要注意：Airflow priority weight 影响调度优先级，并不意味着可以突破 pool slot 限制。==

### **Challenge C：监控整个资源链，而不是只看 ETL 时间**

你实际监控了四个层次。

|监控层次|监控指标|用途|
|---|---|---|
|Airflow|Queue time、Task duration、DAG runtime|判断调度瓶颈|
|Dataproc / Spark|Executor count、Pending memory、YARN pressure、Spark stages|判断计算瓶颈|
|Airflow Cloud SQL|CPU、Memory|判断 Metadata DB 压力|
|Elasticsearch|JVM heap、CPU、GC、Bulk rejected、Cluster health|判断下游写入瓶颈|

其中 Elasticsearch 的监控尤其重要：

- JVM heap：判断内存压力。
    
- CPU：判断节点计算压力。
    
- GC time：判断垃圾回收是否影响响应。
    
- Bulk rejected：判断写入请求是否被拒绝。
    
- Cluster health：判断集群整体状态。
    

### **Challenge D：根据监控结果动态调整吞吐量**

你使用的规则：

- Bulk rejected 超过阈值。
    
- JVM heap 超过 75%。
    
- CPU 超过 70%。
    

触发资源调整时，降低对应 pool slots，限制 Elasticsearch 写入并发。

每次修改后等待约 30 分钟，观察集群是否恢复稳定，再进行下一次调整。

这实际上是一种基于监控反馈的人工闭环控制策略。

```

Observe system metrics
        |
        v
Identify bottleneck
        |
        +---- Dataproc pressure?
        |         |
        |         v
        |    Tune executor resources
        |    Adjust scale-down fraction
        |
        +---- Elasticsearch pressure?
                  |
                  v
             Reduce pool slots
                  |
                  v
             Wait for stabilization
                  |
                  v
             Evaluate throughput
                  |
                  v
             Repeat
```

==🔴降低 Dataproc autoscaling 的 scale-down fraction。对于cache很多的job避免删除node导致cache消失==

这需要在面试中解释准确：它的作用是控制缩容幅度，避免集群过于激进地释放 executor，造成反复扩缩容和任务执行抖动。具体效果要结合你使用的 Dataproc autoscaling policy 配置来说明。

最后，将运行日志和性能指标存储到 BigQuery，结合历史运行数据分析不同 concurrency 配置下的实际吞吐量。

**最终目标不是追求最高并发，而是找到系统稳定的 optimal throughput。**

## **3. 简历英文描述**

**Large-scale ETL Performance Optimization & Elasticsearch Load Balancing**

- Optimized multi-country ETL pipelines serving 100+ countries by tuning GCP Dataproc resources, Spark execution, and Airflow concurrency, reducing end-to-end processing time by **30%**.
    
- Designed workload-aware scheduling using dedicated Airflow pools, configurable pool slots, and task prioritization to isolate Dataproc processing, standard Elasticsearch ingestion, and resource-intensive indexing workloads.
    
- Implemented monitoring-driven backpressure controls using Elasticsearch JVM heap, CPU, GC, bulk rejections, and cluster health metrics to dynamically adjust ingestion concurrency, reducing peak Elasticsearch loading pressure by **25%**.
    
- Monitored Spark executor utilization, YARN memory pressure, Airflow queue times, and Cloud SQL resource consumption to identify bottlenecks across the processing and orchestration layers.
    
- Analyzed historical execution metrics in BigQuery to identify sustainable system throughput and balance ETL completion SLAs against shared Elasticsearch capacity.


## ==🔴**如何把监控和 Airflow 调度连接起来？**==

一种典型架构如下：

```
Elasticsearch
     |
     | Nodes Stats API
     v
Monitoring Collector
     |
     | Heap / CPU / GC / Rejections
     v
Backpressure Decision Logic
     |
     | Determine concurrency level
     v
Airflow Pool Configuration
     |
     | Update pool slots
     v
ES Ingestion Tasks
     |
     v
Elasticsearch
```
```python
def calculate_es_capacity(metrics):

    heap = metrics["heap_used_percent"]
    cpu = metrics["cpu_percent"]
    rejections = metrics["bulk_rejections"]

    if rejections > 0 or heap > 85 or cpu > 80:
        return 2

    if heap > 75 or cpu > 70:
        return 3

    return 6
```

1. `bulk_rejections` 应当使用一段时间内的增量，而不是历史累计值，否则一次 rejection 就可能让系统一直保持低并发。
    
2. 需要设置恢复策略，例如压力降低并持续稳定一段时间后，逐步将 slots 从 2 恢复到 3、4、6，而不是立即恢复最大并发。

可以通过 Elasticsearch Nodes Stats API 获取：

```http
GET /_nodes/stats/jvm,process,thread_pool
```

其中：

```json
{
  "nodes": {
    "node-1": {
      "jvm": {
        "mem": {
          "heap_used_percent": 78
        }
      },
      "process": {
        "cpu": {
          "percent": 75
        }
      },
      "thread_pool": {
        "write": {
          "active": 20,
          "queue": 150,
          "rejected": 35
        }
      }
    }
  }
}
```

注意：不同 Elasticsearch 版本和线程池配置下，Bulk 写入可能对应 `write` 或其他线程池；需要根据实际版本检查。

Decision Logic 是独立的定时任务

## **4. 面试可能的问题**

|面试问题|你应该重点回答什么|
|---|---|
|How did you optimize ETL performance?|Dataproc resources、Spark executors、Airflow concurrency|
|Why not simply increase Airflow concurrency?|Downstream Elasticsearch capacity is the bottleneck|
|What is an Airflow Pool?|Resource-aware task concurrency control|
|What is the difference between `max_active_runs` and `max_active_tasks`?|DAG Run concurrency vs active task concurrency|
|How did you handle backpressure?|Monitor ES metrics and reduce pool slots|
|How did you identify Spark bottlenecks?|Executor utilization、YARN memory、Spark stages|
|Why separate normal and heavy ES tasks?|Different document sizes and resource consumption|
|What is the difference between throughput and concurrency?|Parallel execution count vs completed work per unit time|
|How did you validate the 30% improvement?|Comparable workloads、historical runtime、execution metrics|

**特别建议准备：**

面试官很可能会问：

_If Elasticsearch becomes overloaded, why not just stop all ETL jobs?_

你的回答应该是：

因为不是所有任务对 Elasticsearch 的压力都相同。完全停止会影响所有业务的交付时效。我通过 workload isolation、pool slots 和 priority scheduling，优先保护关键任务，同时限制资源密集型任务的并发，实现有控制的吞吐量，而不是简单地全部停止。

# **Story 2 — Airflow 2 to Airflow 3 Migration & Reliable Orchestration**

Platform engineering

这个故事是你最能体现技术深度的故事之一。

它包含三个非常好的技术问题：

1. DAG parsing instability。
    
2. ORM-to-REST API migration。
    
3. Asynchronous and idempotent DAG triggering。
    

## **1. 项目背景（Problem）**

负责参与 Airflow 2 到 Airflow 3 的平台升级。

升级后出现了两类主要问题：

- 部分 DAG 不断重新加载，Scheduler 和 Metadata DB 压力增加。
- 原来依赖 ORM / SDK 的平台操作需要迁移到 REST API。

此外，部分业务 DAG 非常大，使用同步 SDK 触发下游 DAG 时容易出现 timeout。

因此，这个项目不只是 API 替换，而是需要重新设计部分 orchestration mechanism。

## **2. Challenge A：解决 DAG 不断重新解析的问题**

### **问题根因**

原来的代码在 DAG definition 阶段使用：

```python
from datetime import datetime
output_path = (f"gs://bucket/output/" f"{datetime.now().strftime('%Y%m%d')}")
```

这里的问题在于：

Airflow Scheduler 会反复解析 DAG 文件。

每次解析时：

```python
datetime.now()
```

都会产生新的值。

因此，同一个 DAG 文件每次解析出来的定义可能不同。

例如：

```
First parse:
gs://bucket/output/20261211

Second parse:
gs://bucket/output/20261212
```

如果这个动态值参与 DAG 结构或相关定义，Airflow 就可能认为 DAG definition 发生变化。

结果：

- DAG refresh frequency 增加。
- Scheduler 持续处理 DAG 更新。
- Metadata DB 写入压力增加。
- Memory allocation 增加。

### **解决方案：将动态值从 Parse Time 移动到 Runtime**

使用 Jinja template：

```python
output_path = ("gs://bucket/output/" + "{{ ts.nodash }}")
```

这样：

DAG parsing 阶段保持定义稳定，只有 Task Runtime 才解析实际时间。

```python
# Before: dynamic value during DAG parsing
output_path = (    f"gs://bucket/output/"    f"{datetime.now().strftime('%Y%m%d')}")
# After: resolve the value at task runtime
output_path = (    "gs://bucket/output/"    "{{ ts.nodash }}")
```

这里有一个重要的工程思想：

**DAG definition should be deterministic; runtime parameters should be resolved at execution time.**

你的贡献是从资源告警、DAG parsing logs 和 DAG definition differences 入手，定位到具体代码中的动态值，并通过最小代码改动解决问题。

Deterministic Run ID如何关联父子dag
### **方法一：通过命名规则（Deterministic Run ID）关联**

Parent DAG 根据自己的 `run_id` 生成 Child DAG 的 `run_id`。

```
TriggerDagRunOperator(    task_id="trigger_child",    trigger_dag_id="child_dag",    trigger_run_id="child__{{ run_id }}")
```

例如：

```
Parent run_id:
scheduled__2026-12-16

Child run_id:
child__scheduled__2026-12-16
```

之后 Parent 可以根据这个命名规则查询对应的 Child DagRun。

注意：不是通过 DAG 名称筛选，而是通过 **Run ID 命名规则**定位具体的 Child DagRun。

### **方法二：通过 conf 传递 Parent 信息**

Parent 主动将自己的 DAG ID 和 Run ID 传给 Child：

```
TriggerDagRunOperator(    task_id="trigger_child",    trigger_dag_id="child_dag",    conf={        "parent_dag_id": "{{ dag.dag_id }}",        "parent_run_id": "{{ run_id }}"    })
```

Child 读取：

```
@taskdef get_parent_info(**context):    conf = context["dag_run"].conf    parent_dag_id = conf.get("parent_dag_id")    parent_run_id = conf.get("parent_run_id")
```

这样 Child 可以主动知道是谁触发了自己。

### **两种方法对比**

|对比|Run ID 命名规则|conf 传递|
|---|---|---|
|信息存在哪里|Child 的 `run_id`|Child 的 `dag_run.conf`|
|谁获取信息|Parent 查询 Child|Child 自己读取|
|主要用途|Parent 定位 Child|Child 追踪 Parent|
|是否可以用于幂等|可以，配合重复触发处理|单独不能保证|

### **实际项目中推荐：两者结合**

```
TriggerDagRunOperator(    task_id="trigger_child",    trigger_dag_id="child_dag",    trigger_run_id="child__{{ run_id }}",    conf={        "parent_dag_id": "{{ dag.dag_id }}",        "parent_run_id": "{{ run_id }}"    },    wait_for_completion=True)
```

这样：

- Parent 通过确定性的 Child `run_id` 找到对应 Child Run。
    
- Child 通过 `conf` 知道自己的 Parent 是谁。
    
- Parent Retry 时可以生成相同的 Child Run ID，配合 duplicate handling 实现幂等触发。
## **3. Challenge B：从 ORM / SDK 操作迁移到 REST API**

### **为什么要迁移？**

原来平台工具中存在直接通过 ORM / SDK 操作 Airflow Metadata 的逻辑。

Airflow 3 的平台架构和公共 API 使用方式发生变化，原来依赖内部 metadata ORM 的实现不再适合继续使用。

因此，你设计了一套统一 REST API utility layer。

主要解决：

- Token acquisition。
- Token caching。
- 401/403 recovery。
- Pagination。
- DAG Run 查询和创建。
- Task Instance 查询。
- 不同部署模式下的服务访问。

### **实现一：统一 Token Management**

你采用了缓存 Token 的策略：

```python
def api_request(method, url, **kwargs):    
	token = get_cached_token()    
	response = session.request(method,
		url, 
		headers={"Authorization": f"Bearer {token}"},
		**kwargs)    
	if response.status_code in (401, 403):        
		token = refresh_token()        
	
	response = session.request(method, 
		url,           
		headers={"Authorization": f"Bearer {token}"},            
		**kwargs)    
	response.raise_for_status()    
	return response
```

整体思路：

1. 优先使用缓存 Token。
2. 发送 REST API 请求。
3. 收到 401/403 后重新获取 Token。
4. 使用新 Token 重试。
5. 将认证逻辑从具体业务 API 调用中抽离。

这里面试时需要补充一个安全边界：401 通常表示认证失败或 Token 失效，403 通常表示权限不足。只有确认是 Token 问题时才应刷新；如果是实际权限不足，不应该无限重试。

### **实现二：处理 Loopback / Proxy 问题**

在 API migration 中，你还解决了一个容易被忽略的问题：

**服务内部调用自身 API 时，HTTP 请求被错误地路由到了代理服务器。**

例如：

```python
session.trust_env = False
```

或者显式配置：

```python
session.proxies.update({"http": None, "https": None})
```

具体配置要结合使用的 HTTP client 和环境代理变量验证。

另外，你统一使用 Load Balancer 地址，通过环境变量注入 API endpoint。

这样能够支持：

- Single-node deployment。
- Multi-node deployment。
- 不同环境之间的 endpoint 切换。

这体现的是平台工具的可移植性，而不是将某个节点的地址硬编码在代码中。

## **4. Challenge C：大 DAG 的异步触发与幂等性**

这是整个 Story 2 中我最建议你深入准备的技术内容。

### **原来的问题**

使用 SDK 同步触发大 DAG 时，可能遇到：

- API request timeout。
- 大 DAG 触发过程阻塞。
- Parent DAG 等待时间过长。
- Retry 时可能重复触发 Child DAG。

你的解决思路：

**将 Trigger 和 Monitor 分离。**

### **实现一：使用 Parent Run ID 生成 Child Run ID**

```python
parent_run_id = (context.get("run_id") or uuid.uuid4().hex)
run_id = (f"{parent_run_id}_{target_dag_id}")
```

为什么这样设计？

假设 Parent DAG：

```
nightly_build
run_id = scheduled__2026-12-12
```

触发两个 Child DAG：

```
child_txn
run_id = scheduled__2026-12-12_child_txn

child_case
run_id = scheduled__2026-12-12_child_case
```

同一个 Parent Run 重试时，仍然使用相同的 Child Run ID。

因此可以实现基于业务上下文的幂等触发。

### **实现二：GET First, POST Second**

```python
existing = api_request( "GET",
f"/api/v2/dags/{target_dag_id}/dagRuns/{run_id}")

if existing.status_code == 200:    
	state = existing.json().get("state")    

if state in ("queued", "running", "success"):        
	returnbody = {    "dag_run_id": run_id,    "conf": conf}

response = api_request("POST", f"/api/v2/dags/{target_dag_id}/dagRuns",    json=body)
```

这里要注意：真实实现还需要处理 404、失败状态、API 版本和重试语义。GET 检查和 POST 创建不是原子操作，两个请求仍可能同时发现 Run 不存在。

### **实现三：处理 HTTP 409 Conflict**

考虑这种并发情况：

```
Request A: GET → 404
Request B: GET → 404

Request A: POST → 200 Created
Request B: POST → 409 Conflict
```

Request B 收到 409，不一定代表业务失败。

它可能只是因为另一个并发请求已经创建了同一个 DAG Run。

因此：

- 记录 conflict log。
- 重新 GET 查询目标 DAG Run。
- 如果已经存在并处于有效状态，将其视为成功触发。
- 如果不存在或状态不符合预期，则进行有限重试或报错。

这也是为什么不能简单地将所有 409 都视为可忽略异常。

### **实现四：Trigger 和 Monitor 分离**

Trigger Operator 负责创建 Child DAG Run。
Monitor Operator 负责查询执行状态。

```python
def monitor_operator( dag_id, await_eventual_success=True):    
	return PythonOperator(        
		task_id=f"monitor_{dag_id}", 
		python_callable=func_monitor_dag_status,        
		op_kwargs={"trigger_dag_id": dag_id },        
		retries=1000 if await_eventual_success else 0,        
		retry_exponential_backoff=True    
	)
```

Monitor 的逻辑：

```python
def func_monitor_dag_status(trigger_dag_id, poke_interval=60):    
	while True:        
		sleep(poke_interval)        
		dag_run = func_get_latest_dagrun(trigger_dag_id)        
	if dag_run is None:            
		continue        
	if dag_run.state == "success":            
		return        
	if dag_run.state == "failed":            
		raise Exception("Child DAG failed")
```

这里有一个需要优化的地方：生产实现应该查询准确的 `dag_id + dag_run_id`，而不是只查询 latest DAG Run，否则多个 Parent Run 并行时可能监控错对象。

另外，Monitor 的长时间循环会占用 Airflow Worker Slot。实际部署时要考虑使用 deferrable operator、reschedule 模式或其他非阻塞等待方式。

### **实现五：使用 Jinja Runtime Rendering 传递 conf**

使用：
```python
op_kwargs = {"conf": "{{ dag_run.conf }}"}
```

让运行时动态获取 Parent DAG 的配置，再传递给 Child DAG。

这里的价值是：

- 不需要在 DAG parsing 阶段固定业务参数。
- Parent DAG 可以动态传递运行配置。
- Trigger utility 与业务逻辑解耦。

## **5. 简历英文描述**

**Airflow 2-to-3 Migration & Reliable DAG Orchestration**

- Contributed to the Airflow 2-to-3 migration by diagnosing unstable DAG re-parsing caused by non-deterministic parse-time values, replacing dynamic timestamps with Jinja runtime templating to stabilize DAG definitions and reduce unnecessary scheduler and metadata database pressure.
    
- Developed reusable REST API utilities to replace legacy ORM/SDK-based platform operations, implementing centralized token caching, authentication recovery, pagination, proxy handling, and configurable load-balancer endpoints.
    
- Redesigned large-DAG orchestration using asynchronous REST-based triggering, deterministic run IDs derived from parent execution context, and GET-before-POST duplicate checks to make DAG triggering idempotent across retries.
    
- Implemented HTTP 409 conflict handling and decoupled DAG triggering from execution monitoring, improving orchestration resilience and avoiding synchronous SDK timeout bottlenecks.
    

## **6. 面试可能的问题**

|Question|重点|
|---|---|
|Why did Airflow continuously re-parse your DAGs?|Parse-time dynamic values|
|What is the difference between DAG parsing and task execution?|Scheduler parsing vs worker runtime|
|Why use Jinja templates?|Runtime rendering and deterministic definitions|
|Why migrate from ORM to REST APIs?|Avoid internal metadata DB coupling|
|How did you implement token refresh?|Cached token and controlled authentication recovery|
|What is an idempotent API operation?|Repeated request has the same intended effect|
|Why use a customized run ID?|Parent-child execution correlation|
|How do you handle HTTP 409?|Concurrent creation and duplicate detection|
|Why GET before POST?|Avoid unnecessary duplicate creation|
|Is GET + POST fully race-condition safe?|No; 409 reconciliation is also needed|
|Why separate trigger and monitor?|Avoid blocking trigger request|
|How do you monitor multiple child DAGs?|Exact child run ID, not latest run|

**特别值得准备的追问：**

_What happens if the Parent DAG retries after the Child DAG has already started?_

建议回答：

The child DAG run ID is derived from the parent run ID and target DAG ID. Therefore, retries reuse the same identifier. Before creating a new run, the trigger utility checks whether the run already exists. If a concurrent request creates it first, the second request handles HTTP 409 by retrieving the existing run instead of creating another one.

这能体现你真正理解了 distributed orchestration，而不只是知道 Airflow Operator 的用法。

# **Story 3 — Airflow Runtime Observability & BigQuery Metadata Engineering**

Reusable monitoring framework

这个故事适合申请 Data Engineer，因为它直接涉及数据采集、数据建模、增量更新、幂等写入和分析。

## **1. 项目背景（Problem）**

随着 DAG 数量、Task 数量和业务复杂度增加，平台需要了解：

- 哪些 DAG 执行时间最长？
- 哪些 Task 经常排队？
- 哪些任务执行时间持续增加？
- 哪些 DAG 的运行时间受到其他任务影响？
- Airflow 升级前后，性能是否发生变化？

原来的 Airflow UI 可以查看单次运行情况，但不方便长期保留和分析历史数据。

因此，你设计并实现了一个可复用的 Airflow Runtime Metadata Collection Framework。

目标是：

**Collect Airflow execution metadata and transform it into an analytical dataset in BigQuery.**

## **2. Challenge A：如何高效获取大量 DAG 和 Task Instance 元数据？**

你没有直接访问 Airflow Metadata Database，而是通过 REST API 获取数据。

主要分成两条独立的数据采集路径：

**Airflow REST API**

**DAG Run Collector**

DAG execution metadata

Run ID、State、Queued At、Start Date、End Date、Run Type

**Task Instance Collector**

Task execution metadata

Task ID、DAG ID、State、Duration、Start Date、End Date

**Pagination & Data Normalization**

**BigQuery Staging Tables**

**MERGE / UPSERT**

**Historical Runtime Analytics**

你分别维护：

- DAG Run metadata table。
- Task Instance metadata table。

这样可以分别分析 DAG 级别和 Task 级别的执行性能。

采集过程中使用 REST API pagination，避免一次请求返回过多数据。

同时保留：

- `workspace_name`
    
- `instance_id`
    
- `dag_id`
    
- `run_id`
    
- `task_id`
    
- `state`
    
- `queued_at`
    
- `execution_date` / `logical_date`
    
- `start_date`
    
- `end_date`
    

这些字段有助于区分不同 workspace、不同 DAG 和不同执行实例。

注意：你实际代码里的字段名称应当以对应 Airflow API response schema 为准，不同 Airflow API 版本可能有所区别。

## **3. Challenge B：如何保证 BigQuery 写入幂等？**

这是这个故事的核心。

假设一次 metadata collection 任务运行失败：

```
First run:
    Load 1000 records
    MERGE partially? 
    Job failed / client timed out

Retry:
    Collect the same 1000 records again
```

如果直接 INSERT：

可能产生重复记录。

你的设计是：

**Staging Table + MERGE INTO + Cleanup**

### **Step 1：写入 Staging Table**

每次运行生成独立的 staging table：

```python
staging_table_name = ( f"{table_id}_staging_" f"{run_timestamp}")
```

然后把本次获取的 metadata 写入 staging。

### **Step 2：通过业务主键进行 MERGE**

例如 DAG Run：

```SQL
MERGE INTO target AS T
USING staging AS S
ON
    T.workspace_name = S.workspace_name
    AND T.instance_id = S.instance_id
    AND T.dag_id = S.dag_id
    AND T.run_id = S.run_id

WHEN MATCHED THEN
    UPDATE SET
        state = S.state,
        start_date = S.start_date,
        end_date = S.end_date

WHEN NOT MATCHED THEN
    INSERT (
        workspace_name,
        instance_id,
        dag_id,
        run_id,
        state,
        start_date,
        end_date
    )
    VALUES (
        S.workspace_name,
        S.instance_id,
        S.dag_id,
        S.run_id,
        S.state,
        S.start_date,
        S.end_date
    );
```

为什么使用 MERGE？

因为 DAG Run 和 Task Instance 都可能经历状态变化：

```
queued → running → success
```

如果只 INSERT，就无法更新之前已经写入的记录。

MERGE 可以：

- 已存在的记录执行 UPDATE。
    
- 新记录执行 INSERT。
    
- 相同数据重复提交不会产生重复主键记录（前提是源数据和目标数据满足唯一性约束）。
    

### **Step 3：清理 Staging Table**

```python
client.delete_table(staging_table_ref,    not_found_ok=True)
```

另外，你设置了 staging table 一天的 TTL。

它有两个好处：

1. 正常情况下完成 MERGE 后主动删除。
2. 如果任务中途失败，staging 数据仍然可以保留一段时间，方便排查问题。

### **为什么不用 DELETE + INSERT？**

假设采用：

```SQL
DELETE FROM target
WHERE ...

INSERT INTO target
SELECT ...
FROM staging;
```

如果 DELETE 成功而 INSERT 失败，就可能留下数据缺失。

单条 BigQuery MERGE DML 语句具有原子性：语句成功则提交，失败则回滚。

需要准确区分的是：前面的 staging load 和后面的 MERGE 并不是一个跨操作事务。它们是分阶段执行的，但通过可重试的 staging 和 MERGE 设计，可以实现可靠的数据同步。

### **Step 4：支持回放和故障恢复**

例如：

```
Load staging succeeds
        |
        v
MERGE fails
        |
        v
Staging remains available
        |
        v
Retry MERGE
        |
        v
Target table updated
        |
        v
Cleanup staging
```

这个设计特别适合生产级 metadata ingestion。

另外要注意一个细节：如果目标表允许同一个业务主键出现重复记录，MERGE 可能因为 source 多条记录匹配同一 target 而报错。因此，生产实现需要保证 staging source 在 MERGE key 上唯一。

## **4. 简历英文描述**

**Airflow Runtime Observability & BigQuery Metadata Engineering**

- Designed and implemented a reusable Airflow runtime metadata collection framework using paginated REST APIs to extract DAG-run and task-instance execution metrics across platform environments.
    
- Built separate BigQuery ingestion pipelines for DAG-run and task-instance metadata, implementing staging-table-based `MERGE` upserts to support idempotent retries and maintain consistent historical execution records.
    
- Implemented temporary staging-table lifecycle management with one-day expiration for failure recovery, debugging, and auditability.
    
- Enabled historical runtime analysis to identify slow-running DAGs, task scheduling bottlenecks, and execution trends, supporting platform performance optimization and capacity planning.
    

## **5. 面试可能的问题**

|Question|重点|
|---|---|
|Why collect Airflow metadata through REST API?|API decoupling and platform compatibility|
|Why separate DAG Run and Task Instance tables?|Different data granularity|
|Why use pagination?|Large metadata volume|
|Why use staging tables?|Isolate ingestion from target|
|Why MERGE instead of INSERT?|Upsert and idempotency|
|What happens if MERGE fails?|Atomic rollback of the DML statement|
|Why use a one-day TTL?|Debugging and automatic cleanup|
|What are the merge keys?|Workspace + instance + DAG/run/task identifiers|
|How do you avoid duplicate records?|Unique staging source and merge keys|
|How would you calculate task duration?|End time minus start time, with null handling|
|How would you analyze performance regression?|Historical duration comparison and percentiles|

**建议你额外准备一个 SQL 分析案例：**

```SQL
SELECT
    dag_id,
    APPROX_QUANTILES(
        TIMESTAMP_DIFF(
            end_date,
            start_date,
            SECOND
        ),
        100
    )[OFFSET(95)] AS p95_runtime_seconds
FROM dag_run_metadata
WHERE state = 'success'
  AND start_date IS NOT NULL
  AND end_date IS NOT NULL
GROUP BY dag_id
ORDER BY p95_runtime_seconds DESC;
```

这可以自然引出你为什么采集 runtime metadata：不仅是保存日志，而是建立可用于性能分析的历史数据集。

# **Story 4 — Airflow Production Infrastructure & Disk Optimization**

Production stability

这个故事虽然不像前面几个涉及复杂的数据处理算法，但非常有价值。

因为 Data Engineer 在生产环境中也必须理解 Linux、磁盘、日志、依赖包和运行环境的资源管理。

## **1. 项目背景（Problem）**

在生产环境中，你从 Airflow VM 的 error logs 中发现：

Airflow 服务因为磁盘空间被持续消耗，最终出现磁盘不足导致的运行故障。

进一步排查发现有两个主要问题：

**问题 A：Airflow Logs 占用过多本地磁盘**

随着 DAG 和 Task 数量增加，任务日志持续积累。

本地磁盘空间有限，日志增长可能导致：

- Disk usage 持续增加。
    
- 无法正常创建新文件。
    
- Airflow 服务或相关组件出现异常。
    
- 生产任务失败。
    

**问题 B：Scoring 团队不断增加业务逻辑和依赖包**

随着 Scoring 业务持续扩展，新的 ETL JAR 包不断安装。

大量重复安装的 JAR 包占用了 Airflow VM 的磁盘空间。

最终可能导致：

- 磁盘空间不足。
    
- 部署失败。
    
- Airflow 整体服务受到影响。
    

这两个问题的共同点是：

**Shared infrastructure resources were not properly isolated.**

## **2. Challenge A：将 Airflow Logs 从本地磁盘迁移**

你采用 GCSFuse 将日志存储迁移到 GCS 对应的挂载路径。

原来：

```
Airflow VM
    |
    +-- Local Disk
          |
          +-- airflow logs
          +-- task logs
          +-- temporary files
```

调整后：

```
Airflow VM
    |
    +-- GCSFuse Mount
    |      |
    |      +-- GCS Bucket
    |             |
    |             +-- Airflow logs
    |
    +-- Local Disk
           |
           +-- Runtime files
           +-- Temporary files
           +-- System files
```

这样可以减少本地磁盘被长期积累的日志占满的风险。

这里有一个面试时需要特别说明的点：

GCSFuse 是对象存储的文件系统接口，并不等于本地 POSIX 文件系统。它有自己的缓存、文件操作和一致性行为。

因此生产环境需要确认：

- Airflow logging handler 是否适配该挂载方式。
    
- 文件创建、追加、读取和关闭是否符合 Airflow 日志写入模式。
    
- Mount 是否稳定。
    
- GCS API 权限是否正确。
    
- 网络或 GCS 暂时不可用时如何处理。
    

如果实际采用的是 Airflow remote logging，只是日志最终存储在 GCS，而不是直接通过 GCSFuse 写入，也要在简历中区分这两种架构。不要把两种方式混为一谈。

## **3. Challenge B：隔离 ETL JAR 包的磁盘资源**

针对 Scoring 团队持续增加业务逻辑的问题，你提出了将 ETL JAR 包放在独立磁盘或独立挂载点的方案。

例如：

```
/
├── airflow/
├── var/
├── tmp/
└── mnt/
    └── etl-jars/
         ├── job_a.jar
         ├── job_b.jar
         └── job_c.jar
```

原本所有 JAR 包都在 Airflow VM 的系统磁盘中，导致业务依赖不断增长时，系统盘也不断被消耗。

调整后：

- 将 ETL JAR 包放到独立挂载磁盘。
- 将业务依赖文件与 Airflow 系统运行环境隔离。
- 降低业务依赖增长对 Airflow VM 系统盘的影响。

这里体现的是 Disk Isolation 和 Capacity Planning。

**重要的是：独立挂载点不等于独立物理磁盘。** 面试时要按照你真实使用的 GCP 磁盘配置解释。

## **4. 简历英文描述**

**Airflow Production Infrastructure & Disk Optimization**

- Diagnosed production Airflow failures caused by local disk exhaustion through log and resource analysis, identifying accumulated task logs and growing ETL dependencies as major contributors.
    
- Migrated Airflow log storage to GCS-backed storage using GCSFuse, reducing persistent local disk consumption and improving production stability.
    
- Proposed and implemented dedicated disk allocation and mount-point isolation for ETL JAR dependencies to prevent growing business workloads from exhausting the Airflow VM system disk.
    
- Improved infrastructure resource isolation and disk capacity management, reducing the risk of service disruption caused by uncontrolled log and dependency growth.
    

## **5. 面试可能的问题**

|Question|重点|
|---|---|
|How did you troubleshoot disk exhaustion?|`df -h`、`du`、`df -i`、日志分析|
|What is the difference between disk capacity and inode exhaustion?|Blocks vs inodes|
|Why move logs to GCS?|Reduce local persistent storage consumption|
|What is GCSFuse?|Object storage filesystem interface|
|Is GCSFuse equivalent to a local filesystem?|No, different semantics and caching|
|Why isolate JAR files on another disk?|Prevent dependency growth from consuming system disk|
|What is a mount point?|Filesystem attachment location|
|What happens if the mounted disk becomes unavailable?|Runtime dependency and failure handling|
|How would you monitor disk usage?|Disk usage、inode usage、growth rate、alerts|

这里你可以额外准备 Linux 命令：

```
df -h
df -i
du -sh /var/log/*
du -sh /mnt/etl-jars/*
lsblk
findmnt
```

面试官如果问：

_Why didn't you just increase the disk size?_

可以回答：

Increasing disk capacity could temporarily mitigate the issue, but it would not address the underlying resource allocation problem. I separated persistent logs and growing ETL dependencies from the system disk to improve resource isolation and make capacity management more predictable.

# **Story 5 — Resilient Retry Strategy with Deterministic Jitter**

Distributed systems

这个故事不需要单独占据太多简历篇幅，但是很适合用来体现你对分布式系统故障恢复的理解。

## **1. 项目背景（Problem）**

你的系统有很多 Elasticsearch ingestion jobs。

当 Elasticsearch 短暂出现故障或者压力过高时：

- 多个任务同时失败。
    
- Airflow 开始重试。
    
- 大量任务使用相同的 retry delay。
    
- 它们可能在相同时间再次请求 Elasticsearch。
    
- Elasticsearch 还没有恢复，就又收到大量请求。
    

这就是典型的：

**Thundering Herd Problem（羊群效应）。**

```

Time 0:
Task A fails
Task B fails
Task C fails
Task D fails

Time +60s:
Task A retries
Task B retries
Task C retries
Task D retries

Elasticsearch is still overloaded
        |
        v
More failures
        |
        v
Another synchronized retry wave
```

## **2. 技术实现：Deterministic Jitter**

传统 retry：

```
retry_delay = 60
```

所有任务失败后等待相同时间。

你采用的是：

```python
import hashlib
def calculate_retry_delay(dag_id, task_id, min_sec, delay_range):
	key = f"{dag_id}:{task_id}"    
	
	digest = hashlib.sha256(key.encode()).hexdigest() 
	jitter = (int(digest, 16) % delay_range)    
	return min_sec + jitter
```

假设：

```
min_sec = 60
delay_range = 120
```

不同 task 计算出来的 delay：

|Task|Retry delay|
|---|---|
|Task A|73 seconds|
|Task B|105 seconds|
|Task C|142 seconds|
|Task D|88 seconds|

这样任务的重试时间会被分散。

### **为什么使用 SHA-256，而不是 random？**

普通随机数：

```
random.randint(60, 180)
```

每次重试可能得到不同的等待时间。

Deterministic jitter：

```
SHA256(dag_id + task_id)
```

相同的任务每次计算都会获得相同的 jitter。

好处：

- 避免所有任务同时重试。
    
- 重试时间可以复现。
    
- 方便测试和 Debug。
    
- 不依赖外部随机状态。
    

这里要明确一个概念：

你的算法实现的是 **per-task deterministic jitter**。

它保证同一个任务得到相同的 jitter，不保证不同任务一定拥有不同的 delay，因为哈希结果取模后仍可能碰撞。

另外，如果使用的是 Airflow 原生 retry 机制，需要确认你的实现如何与 `retry_delay` 和 `retry_exponential_backoff` 配合。不要让固定 jitter 意外抵消指数退避效果。

更成熟的设计可以将指数退避和确定性 jitter 结合：

\[ D_n = \min(D_{\max},D_0 \cdot 2^n) + J \]

其中：

- \(D_0\)：初始等待时间。
    
- \(n\)：重试次数。
    
- \(J\)：确定性的任务级 jitter。
    

## **3. 简历英文描述**

**Resilient Retry Strategy for Elasticsearch Ingestion**

- Implemented deterministic retry jitter for Elasticsearch ingestion tasks using SHA-256-based task identifiers to distribute retry requests and mitigate synchronized retry storms during downstream outages.
    
- Improved retry reproducibility by generating stable task-specific delays, simplifying failure analysis, debugging, and retry behavior validation across repeated executions.
    

## **4. 面试可能的问题**

|Question|重点|
|---|---|
|What is the thundering herd problem?|Many clients retry simultaneously|
|What is jitter?|Randomized or distributed retry delays|
|Why use deterministic jitter?|Reproducibility|
|Why SHA-256?|Stable hash distribution|
|What is the difference between random and deterministic jitter?|Different retry sequences vs stable task-specific delay|
|Can two tasks get the same delay?|Yes, modulo collisions|
|How does exponential backoff work?|Increasing delay after failures|
|How would you avoid retry storms across multiple workers?|Backoff、jitter、rate limits、backpressure|

# **6. 最终整合：欧洲 Data Engineer 简历应该怎么写？**

上面五个故事并不意味着你需要在简历中放五个独立项目。

对于你目前的工作经历（约 2 年 Data Engineering 经验），我建议采用：

- 1 个核心项目名称。
    
- 5–6 条高质量 bullet points。
    
- 每条突出一个独立的工程能力。
    
- 尽可能用实际指标量化结果。

## **推荐最终简历版本**

这是我最推荐你放在 HSBC 工作经历下面的版本。

### HSBC — Data Engineer

**Data Platform Engineering, Performance Optimization & Reliability**

- **ETL Performance Optimization:** Optimized large-scale ETL/ELT pipelines serving 100+ countries by tuning GCP Dataproc resources, Spark execution, and Airflow concurrency, reducing end-to-end pipeline runtime by **30%** while maintaining production SLAs.
    
- **Elasticsearch Load Balancing:** Designed workload-aware scheduling using dedicated Airflow pools, configurable pool slots, and task prioritization to isolate Dataproc processing, standard indexing, and resource-intensive Elasticsearch workloads. Implemented monitoring-driven backpressure controls using JVM heap, CPU, GC, and bulk rejection metrics, reducing peak Elasticsearch loading pressure by **25%**.
    
- **Airflow Platform Migration:** Contributed to the Airflow 2-to-3 migration by diagnosing unstable DAG re-parsing caused by non-deterministic parse-time values and replacing dynamic timestamps with Jinja runtime templating. Developed reusable REST API utilities to replace legacy ORM/SDK-based operations, including token caching, authentication recovery, pagination, and configurable load-balancer endpoints.
    
- **Reliable DAG Orchestration:** Redesigned large-DAG triggering using asynchronous REST APIs, deterministic run IDs, duplicate-run detection, and HTTP 409 conflict handling. Decoupled DAG triggering from execution monitoring to improve retry safety and avoid synchronous SDK timeout bottlenecks.
    
- **Data Observability & BigQuery Engineering:** Built reusable Airflow runtime metadata collectors using paginated REST APIs to capture DAG-run and task-instance metrics. Implemented staging-table-based BigQuery MERGE upserts for idempotent ingestion, historical runtime analysis, and pipeline performance monitoring.
    
- **Production Infrastructure & Resilience:** Resolved Airflow VM disk exhaustion by migrating log storage to GCS-backed storage using GCSFuse and isolating growing ETL JAR dependencies on dedicated storage. Implemented SHA-256-based deterministic retry jitter to mitigate synchronized Elasticsearch retry storms during downstream outages.
    

这版的优势是，每条 bullet 都有一个明确的技术主题，而且覆盖了欧洲 Data Engineer 招聘中比较有价值的能力：

|技术方向|你的实际经验|
|---|---|
|Cloud Data Engineering|GCP、Dataproc、BigQuery|
|Distributed Processing|Spark、YARN、Executor tuning|
|Workflow Orchestration|Airflow、DAG、REST API|
|Performance Engineering|Concurrency、Backpressure、Throughput|
|Data Reliability|Idempotency、Retry、MERGE|
|Platform Engineering|Airflow migration、API utilities|
|Infrastructure|Linux、GCSFuse、Disk management|
|Observability|Runtime metadata、Monitoring、Historical analysis|

# **7. 针对欧洲 Data Engineer 岗位，哪些内容最值得强调？**

不同岗位的关注点不一样。我建议根据 JD 调整简历中的 bullet 顺序。

**Data Engineer**

优先推荐

- Spark / Dataproc performance tuning
    
- ETL pipeline optimization
    
- BigQuery data ingestion
    
- Idempotent data loading
    
- Runtime monitoring


**Data Platform Engineer**

非常匹配

- Airflow 2 → 3 migration
    
- REST API abstraction
    
- DAG orchestration
    
- Resource management
    
- Infrastructure reliability
    

**Cloud Data Engineer**

- GCP Dataproc / BigQuery
    
- GCS storage
    
- Linux disk management
    
- Cloud resource optimization
    
- Production troubleshooting
    

## **8. 我认为你还需要重点准备的 8 个深度面试问题**

这些问题比单纯询问 Airflow 或 Spark 的定义更重要，因为它们能区分真正参与过生产系统优化的人和只了解技术概念的人。

|#|面试问题|对应故事|
|---|---|---|
|1|How would you identify whether the bottleneck is in Spark, Airflow, or Elasticsearch?|Story 1|
|2|How do you find the optimal concurrency level for a shared downstream system?|Story 1|
|3|Why can dynamic values during DAG parsing cause scheduler instability?|Story 2|
|4|How would you design an idempotent distributed DAG triggering mechanism?|Story 2|
|5|How do you handle race conditions when two requests trigger the same DAG simultaneously?|Story 2|
|6|How do you guarantee idempotent ingestion into BigQuery?|Story 3|
|7|How would you troubleshoot a Linux server with sufficient disk space but failing file creation?|Story 4|
|8|What is the difference between exponential backoff, random jitter, and deterministic jitter?|Story 5|

# **9. 最后，我建议你补充确认的几个细节**

这些信息会直接影响简历的可信度和技术深度。

**项目经历准确性确认**

这几个问题用于把简历中的技术描述进一步打磨成面试时能够经得起追问的版本。

**1****.** **30% ETL runtime reduction 的计算范围是什么？**

整个 nightly pipeline

部分国家 / 特定 DAG

特定 Spark jobs