
# Core concept

Cluster（等于一个kubernetes集群）
│
├── Node 1
│     ├── frontend Pod (一个pod里可以有多个container)
│     └── backend Pod
│
├── Node 2
│     ├── frontend Pod
│     └── worker Pod
│
└── Node 3
└── frontend Pod

Node 通常就是一台云服务器（VM）或者物理机

replicaset如果扩pod, 可能扩到其他的node里

不同 Cluster = 不同“独立 Kubernetes 环境”

## YAML in Kubernetes

| Kind | Version |
| --- | --- |
| Pod | v1 |
| Service | v1 |
| ReplicaSet | apps/v1 |
| Deployment | apps/v1 |

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: myapp-pod #必须
  labels: #可选
    app: myapp
    type: front-end

spec:
  containers:
    - name: nginx-container
      image: nginx
```

`kubectl create -f pod-definition.yml`

`kubectl get pods`

`kubectl describe pod myapp-pod`

`kubectl delete pod myapp-pod`

kubectl delete pod --all

`kubectl run nginx --image=nginx`

创建一个名字叫 nginx 的 Pod，并且里面使用 nginx image

`kubectl describe pod`

`kubectl describe pod new-pod | grep -i ‘node’`

grep 查找

## **ReplicaSet**

```yaml
apiVersion: v1
kind: ReplicationController
metadata:
	name: myapp-rc
	labels: 
		app: app
		type: front-end
spec: # replication controller
	template:
		metadata:
		  name: myapp-pod
		  labels:
		    app: myapp
		    type: front-end

		spec: #pod
		  containers:
			  - name: nginx-container
		      image: nginx
	replicas: 3

```

kubectl get replicationset

kubectl get pods

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
	name: myapp-rcs
	labels: 
		app: app
		type: front-end
spec: # replication controller
	template:
		metadata:
		  name: myapp-pod
		  labels:
		    app: myapp
		    type: front-end

		spec: #pod
		  containers:
			  - name: nginx-container
		      image: nginx
	replicas: 3
	selector: 
		mathchlabels:
			type: front-end
```


`kubectl apply -f replicaset-definition.yml
✅ 不只是 create

✅ update

`kubectl replace -f replicaset-definition.yml`

“用新的 YAML 完全替换现有资源”

`kubectl edit replicaset new-replica-set`

直接打开 Kubernetes 里的资源，让你在线编辑

`kubectl scale --replicas=6 -f replicaset-definition.yml`

`kubectl scale --replicas=6 replicaset myapp-replicaset`

ReplicaSet：不只是“创建” Pod，还会“接管/匹配”已经存在的 Pod

“管理符合 selector 的 Pod” 而不是“只管理自己创建的 Pod”

那为什么还需要 template？如果数量不够，ReplicaSet 需要知道“新 Pod 怎么创建”

**ReplicaSet 不会修改已经存在的 Pod 的 Container Image。只有它根据 Template 新创建的 Pod，才会使用 Template 中指定的 Image。**
## Deployment

| Kubernetes | 类比 |
| --- | --- |
| Pod | 工人 |
| ReplicaSet | 工头（保证人数） |
| Deployment | 项目经理（升级、替换、回滚） |

一个“独立运行的应用/服务”，就会有一个 Deployment、

所以很多情况下：一个微服务 = 一个 Deployment

| 服务 | 是否一个 Deployment |
| --- | --- |
| frontend | ✅ |
| backend-api | ✅ |
| auth-service | ✅ |
| recommendation-service | ✅ |
| worker | ✅ |
| nginx gateway | ✅ |

```yaml
apiVersion: apps/v1
kind: Deployment 
metadata:
	name: myapp-rcs
	labels: 
		app: app
		type: front-end
spec: # replication controller
	template:
		metadata:
		  name: myapp-pod
		  labels:
		    app: myapp
		    type: front-end

		spec: #pod
		  containers:
			  - name: nginx-container
			    image: nginx
	replicas: 3
	selector: 
		mathchlabels:
			type: front-end
```

`kubectl get deployments`

`kubetcl get all`

获取所有pod, replicaset, deployments…

`kubectl set image deployment/nginx-deployment nginx=nginx:1.25`

`kubectl rollout undo deployment/nginx-deployment`

恢复旧版本 Pod

kubectl rollout undo deployment/nginx-deployment --to-revision=1

## Namespacecs

![image.png](Kubernetes/image.png)

namespace-isolation

1. **资源隔离，环境划分**

比如一个公司：

- 开发环境（dev）
- 测试环境（test）
- 生产环境（prod）

都在同一个 cluster 里。

这时候可以：

```
dev namespace
test namespace
prod namespace
```

这样资源不会混在一起

1. **权限控制（RBAC）**
    
    可以限制：某团队只能访问 dev namespace不能碰 prod
    
2. **quota限制（资源限制）**

[https://app.notion.com](https://app.notion.com)

Namespace：

✅ 逻辑隔离
❌ 不是物理隔离

共享同一个 Kubernetes cluster

`kuberctl get namespaces`

`kuberctl get pods --namespace=kube-system`

`-n kube-system`

`kuberctl create -f pod-denfination.yaml --namespace=dev`

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: myapp-pod
  namespace: dev # namespace
  labels:
    app: myapp
    type: front-end

spec:
  containers:
    - name: nginx-container
      image: nginx
```

create namespace

```yaml
apiVersion: v1

kind: Namespace

metadata:
  name: dev
```

`kubectl create namesapce dev`

switch the default namespace

`kubectl config set-context $(kubectl config current-context) --namespace=dev`

`kubectl config set-context --current --namespace=elastic-stack`

show all pods in all namespaces

`kubectl get pods --all-namespaces`

DNS

mysql.connect(”db-service.dev.svc.cluster.local”)

## Services

service types

NodePort

ClusterIP

LoadBalancer

`kubectl get services`

### NodePort

给外部用，连接的

NodePort是：Service 增加了一个“外部入口”

range: 30000-32767

```yaml
apiVersion: v1
kind: Service
metadata:
  name: myapp-service

spec:
	type: NodePort
  ports:
    - targetPort: 80
			port: 80
      nodePort: 30008
  selector:
		app: myapp
		type: front-end
```

![image.png](Kubernetes/image%201.png)

curl http://192.168.1.2:30008

### ClusterIP

![image.png](Kubernetes/image%202.png)

```yaml
apiVersion: v1
kind: Service
metadata:
  name: back-end

spec:
	type: ClusterIP #不写，默认就是
  ports:
    - targetPort: 80
			port: 80
 
  selector:
		app: myapp
		type: back-end
```

### Kube helper doc (Imperative command)

`kubectl api-resources`

kubectl api-resources | grep replicaset -i

grep 关键词 -i忽略大小写

`kubectl explain pod`

kubectl explain pod | grep VERSION

kubectl explain pods.spec

kubectl explain pods --recursive

# Configuration

## commands and arguments

```yaml
apiVersion: v1

kind: Pod

metadata:
  name: ubuntu-sleeper-pod
spec:
  containers:
    - name: ubuntu-sleeper
      image: ubuntu-sleeper
	    command: ["sleep","5000"] # =entrypoint in dockerfile
#	    command:
#	      - "sleep"
#	      - "1200"
	    args: ["10"] # =CMD in dockerfile
```

## ENV Variables in Kube

Type

Plain Key Value

ConfigMap

Secrets

![image.png](Kubernetes/image%203.png)

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: simple-webapp-color

spec:
  containers:
    - name: simple-webapp-color
      image: simple-webapp-color
      ports:
        - containerPort: 8080
      env:
        - name: APP_COLOR
          value: blue
        - name: APP_MODE
          value: prod
```

ConfigMaps

creating:

![image.png](Kubernetes/image%204.png)

1. imperative (↑)
    1. kubectl create configmap
2. declarative (↓)
    1. kubectl create -f

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
	APP_COLOR: blue
	APP_MODE: prod
```

kubectl get configmaps

```yaml
apiVersion: v1
kind: Pod

metadata:
  name: simple-webapp-color

spec:
  containers:
    - name: simple-webapp-color
      image: simple-webapp-color
      envFrom:
        - configMapRef:
	          name: app-config
#      env:
#        - name: APP_COLOR
#          valueFrom:
#            configMapKeyRef:
#              name: webapp-config-map
#              key: APP_COLOR
```

![image.png](Kubernetes/image%205.png)

改env 参数

kubectl run webapp-color \
--image=simple-webapp-color \
--labels="name=webapp-color" \
--env="APP_COLOR=green"

## Secrets

store sensitive information: keys, password

creating secrets

1. imperative

```shell
kubectl create secret generic db-secret \
  --from-literal=username=admin \
  --from-literal=password='mypassword'
```

2. declarative

```shell
kubectl create secret generic db-secret \
  --from-file=username=./username.txt \
  --from-file=password=./password.txt

```
    If you define secrets in YAML manually, remember the values must be `base64-encoded`
    

### Encoding secrets

`echo -n ‘mysql’ | base64`

-n 不自动加换行

### Decoding secrets

`echo -n ‘bXlzcWw=’ | base64 --decode`

mysql

### Secrets in Pods

![image.png](Kubernetes/image%208.png)

![image.png](Kubernetes/image%209.png)

### Encrypting Secret Data at Rest

[https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

## Security Context

**docker**

```yaml
FROM ubuntu

USER 1000
```

| 机制 | 作用 | 简单理解 |
| --- | --- | --- |
| **Namespace** | 隔离进程、网络、文件系统等 | container 只能看到“自己的世界” |
| **Cgroup** | 限制 CPU、内存等资源 | 防止一个 container 吃光机器资源 |
| **Capabilities** | 限制 root 权限 | root 也不是完整 root |
| **User** | 用非 root 用户运行 | 降低被攻破后的危害 |
| **Seccomp** | 限制系统调用 | 禁止危险 syscall |
| **AppArmor / SELinux** | 强制访问控制 | 再加一层权限规则 |

docker run --user=1001 ubuntu

让 container 不用 root 跑, 而是user1000

公司通常会在 Dockerfile 和 Kubernetes 配置里强制 container 用非 root 用户运行

**Kubenetes security context**

container.securityContext 优先级比 pod.securityContext 更高

pod level:

```yml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000
    fsGroup: 2000

  containers:
    - name: webapp
      image: ubuntu
      command: ["sleep", "3600"]
```

sample: container level
```yml
apiVersion: v1
kind: Pod
metadata:
  name: webapp-pod
spec:
  securityContext:
    runAsUser: 1000
    runAsGroup: 3000

  containers:
    - name: webapp
      image: ubuntu
      command: ["sleep", "3600"]

      securityContext:
        runAsUser: 1001
        runAsGroup: 4000
```

```yml
apiVersion: v1
kind: Pod
metadata:
  name: secure-webapp
spec:
  securityContext:
    runAsNonRoot: true
    runAsUser: 1000
    runAsGroup: 3000
    seccompProfile:
      type: RuntimeDefault

  containers:
    - name: webapp
      image: myapp:latest

      securityContext:
        allowPrivilegeEscalation: false
        readOnlyRootFilesystem: true
        privileged: false
        capabilities:
          drop:
            - ALL
```

`kubectl get pod webapp-pod -o yaml > webapp-pod.yaml`

-o wide 输出更多一些的信息

describe 输出特别详细的信息

| 部分 | 意思 |
| --- | --- |
| `kubectl get pod webapp-pod` | 获取这个 pod |
| `-o yaml` | 输出成 YAML 格式 |
| `>` | 重定向输出到文件 |
| `webapp-pod.yaml` | 文件名 |

echo hello > a.txt

`kubectl exec ubuntu-sleeper -- whoami`

`kubectl exec -it ubuntu-sleeper -- sh`

whoami

exit

## Resource Requirements

requests / limits 本质上是 container 级别资源限制

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
    type: front-end

spec:
  containers:
    - name: nginx-container
      image: nginx
      resources: 
	      requests:
		      memory: "4Gi"
		      cpu: 2
	      limits:
		      memory: "2Gi"
		      cpu: 2
```

cpu: 1 means

1 AWS vCPU

1 GCP Core

1 Azure Core

1 Hyperthread

![image.png](Kubernetes/image%2012.png)

| 字段 | 意思 |
| --- | --- |
| requests | “至少保证给我多少资源” |
| limits | “最多只能用多少资源” |

scheduler（调度器）会根据 requests 决定：“这个 Pod 能不能放到某个 Node 上”

CPU 超了会变慢；Memory 超了会死，所以 memory limit 要根据真实使用量设置，并留 buffer 

### LimitRange

`LimitRange` 本身就是创建在某个 namespace 里的, 给整个 namespace 设置“资源默认规则”和上下限规则”

```yaml
apiVersion: v1
kind: LimitRange

metadata:
  name: cpu-resource-constraint
  namespace: dev # 属于哪个 namespace

spec:
  limits:
    - type: Container   # 规则作用于每个 container

      # 如果 container 没写 limits.cpu
      # 默认自动设置为 500m
      default:
        cpu: 500m

      # 如果 container 没写 requests.cpu
      # 默认自动设置为 500m
      defaultRequest:
        cpu: 500m

      # container 最大只能申请 1 CPU
      # 超过会创建失败
      max:
        cpu: "1"

      # container 最少要申请 100m CPU
      # 小于这个值会报错
      min:
        cpu: 100m

```

kubectl apply -f limit-range.yaml -n dev

kubectl get limitrange -n dev

Only affect after create pods , not pods before

### Resource Quatas

```yaml
apiVersion: v1
kind: ResourceQuota

metadata:
  name: my-resource-quota

spec:
  hard:

    # 整个 namespace 所有 Pod 的 requests.cpu 总和
    # 最多只能是 4 CPU
    requests.cpu: 4

    # 整个 namespace 所有 Pod 的 requests.memory 总和
    # 最多只能申请 4Gi 内存
    requests.memory: 4Gi

    # 整个 namespace 所有 Pod 的 limits.cpu 总和
    # 最多只能设置 10 CPU
    limits.cpu: 10

    # 整个 namespace 所有 Pod 的 limits.memory 总和
    # 最多只能设置 10Gi
    limits.memory: 10Gi
```

## Service account

Consist of:

1. User (Admin, Developer-human use)
2. Service (robot use)

`kubectl create serviceaccount dasdboard-sa`

`kubectl get serviceaccount`

`kubectl describe serviceaccount dasdboard-sa`

Show Tokens

`kubectl describe secret dashboard-sa-token-kbbdm`

Mounts:

/var/run/secrets/kubernetes.io/serviceaccount from default-token-j4hkv (ro)

`kubectl exec -it my-kubernetes-dashboard -- ls /var/run/secrets/kubernetes.io/serviceaccount`

`kubectl exec -it my-kubernetes-dashboard -- cat /var/run/secrets/kubernetes.io/serviceaccount/token`

Kubernetes 自动做的：给 Pod 注入 ServiceAccount 凭证

Pod 创建后：

Kubernetes 会：

1. 创建/使用 ServiceAccount
2. 生成 token Secret
3. 自动 mount 到 Pod里

Secret -> Secret Volume -> mount 到 container

为什么是volumn:

Volume 是：Kubernetes 提供数据给 Pod 的统一机制

![image.png](Kubernetes/image%2013.png)

以上就是临时的JWT token（TokenRequest API）

use RBAC to add or remove permissions

| 特点 | TokenRequest API |
| --- | --- |
| 临时 token | ✅ |
| 自动过期 | ✅ |
| 更安全 | ✅ |
| 不长期存储 | ✅ |
|  |  |

![image.png](Kubernetes/image%2014.png)

如果你还要secret,，并且永远不变，像老式一样：

![image.png](Kubernetes/image%2015.png)

(这个secret就会associate with 这个service account)

但尽量不要手动创建长期有效（non-expiring）的 ServiceAccount token Secret，除非你真的没法用 TokenRequest API

给deployment换一个service account:

`kubectl edit deployment web-dashboard`

spec.template.spec加一个：

serviceAccountName: dashboard-sa

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-dashboard
  namespace: default

spec:
  replicas: 1

  selector:
    matchLabels:
      name: web-dashboard

  template:
    metadata:
      labels:
        name: web-dashboard

    spec:
      serviceAccountName: dashboard-sa
      automountServiceAccountToken: false

      containers:
        - name: web-dashboard
          image: gcr.io/kodekloud/customimage/my-kubernetes-dashboard

          volumeMounts:
            - name: token
              mountPath: /var/run/secrets/kubernetes.io/serviceaccount
              readOnly: true

      volumes:
        - name: token
          projected:
            sources:
              - serviceAccountToken:
                  path: token
                  expirationSeconds: 3600

              - configMap:
                  name: kube-root-ca.crt
                  items:
                    - key: ca.crt
                      path: ca.crt

              - downwardAPI:
                  items:
                    - path: namespace
                      fieldRef:
                        fieldPath: metadata.namespace
```

![image.png](Kubernetes/image%2016.png)

![image.png](Kubernetes/image%2017.png)

**Part 2: Configure projected volume on the Deployment**

![image.png](Kubernetes/image%2018.png)

![image.png](Kubernetes/image%2019.png)

This approach is more secure than the default automatic token mounting because it gives you explicit control over which pods receive API credentials.

**默认关闭自动 token 注入**

`automountServiceAccountToken: false`

**只有真正需要 API 的 Pod**

再：

```
projected:
  sources:
  - serviceAccountToken:
```

手动声明

现代 Kubernetes 不会默认给每个 ServiceAccount 自动创建这种长期有效的 Token Secret
如果只是想手动获取一个短期 Token，可以使用：

```
kubectl create token dashboard-sa
```

也可以指定有效期：

```
kubectl create token dashboard-sa --duration=10m
```
给 Dashboard 授予读取 Pod 的权限：

```yml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role

metadata:
  namespace: default
  name: pod-reader

rules:
  - apiGroups: [""]
    resources: ["pods"]
    verbs: ["get", "list", "watch"]
```

再通过 RoleBinding 绑定：

```yml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding

metadata:
  name: dashboard-pod-reader
  namespace: default

subjects:
  - kind: ServiceAccount
    name: dashboard-sa
    namespace: default

roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```

现在 Dashboard 才有读取 `default` Namespace 中 Pod 的权限。
## Taints and Tolerations

remove tains:

kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-

```shell
kubectl taint nodes <node-name> <key>=<value>:<effect>
```

-表示remove

| Concept | Applied To | Meaning |
| --- | --- | --- |
| Taint | Node | Reject unwanted Pods |
| Toleration | Pod | Allow Pod to tolerate taint |

| Taint Effect | Behavior |
| --- | --- |
| NoSchedule | New Pods without toleration cannot be scheduled |
| PreferNoSchedule | Try not to schedule Pods |
| NoExecute | Unscheduled Pods blocked + existing Pods evicted |

| Command | Purpose |
| --- | --- |
| `kubectl taint nodes node1 app=myapp:NoSchedule` | Add taint to node |

![image.png](Kubernetes/image%2020.png)

| Taint on Node | Pod Toleration | Result |
| --- | --- | --- |
| `app=blue:NoSchedule` | ❌ No | Pod cannot run on node |
| `app=blue:NoSchedule` | ✅ Yes | Pod can run on node |

| YAML Field | Meaning |
| --- | --- |
| `key` | Taint key |
| `value` | Taint value |
| `effect` | Taint behavior |
| `operator: Equal` | Must exactly match key/value |

| Operator | Meaning | Example |
| --- | --- | --- |
| `Equal` | key 和 value 必须完全匹配 | `app=blue` |
| `Exists` | 只检查 key 是否存在，不检查 value | 只要有 `app` 就行 |

## Node selectors

kubectl label nodes node1 disktype=ssd

kubectl get nodes --show-labels

kubectl label nodes node1 disktype- 删除

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod

spec:
  containers:
  - name: nginx
    image: nginx

  nodeSelector:
    disktype: ssd
```

| Feature | Purpose |
| --- | --- |
| Taint | Push Pods away |
| Toleration | Allow exception |
| nodeSelector | Pull Pod to matching nodes |

| nodeSelector Can | nodeSelector Cannot |
| --- | --- |
| Exact match | OR condition |
| Simple scheduling | Complex expressions |

## Node Affinity

| Concept | Meaning | Example |
| --- | --- | --- |
| Node Affinity | Advanced version of nodeSelector | More flexible scheduling |
| requiredDuringSchedulingIgnoredDuringExecution | Must match | Hard rule |
| preferredDuringSchedulingIgnoredDuringExecution | Try to match | Soft rule |

| Type | Result |
| --- | --- |
| required... | Pod will NOT schedule if no match |
| preferred... | Scheduler tries best, but may ignore |

Required Affinity (Hard Rule)

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod

spec:
  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: disktype
            operator: In
            values:
            - ssd

  containers:
  - name: nginx
    image: nginx
```

**Preferred Affinity (Soft Rule)**

```yaml
affinity:
  nodeAffinity:
    preferredDuringSchedulingIgnoredDuringExecution:
    - weight: 1
      preference:
        matchExpressions:
        - key: disktype
          operator: In
          values:
          - ssd
```

| Operator | Meaning |
| --- | --- |
| In | Value must match one of list |
| NotIn | Value must NOT match |
| Exists | Key exists |
| DoesNotExist | Key does not exist |
| Gt | Greater than |
| Lt | Less than |

| Keyword | Meaning |
| --- | --- |
| required | Hard requirement |
| preferred | Soft preference |
| IgnoredDuringExecution | Running Pod won't be evicted later |

“`IgnoredDuringExecution` means Kubernetes only checks the rule when scheduling the Pod. After the Pod is running, changes to node labels will not evict the Pod.”

### Best Practice

- Taint:
阻止其他 Pod 进入

通常一起用：

- Affinity:
指定 Pod 去正确节点

kubectl taint nodes gpu-node gpu=true:NoSchedule

```yaml
tolerations:
- key: "gpu"
  operator: "Equal"
  value: "true"
  effect: "NoSchedule"

affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
      - matchExpressions:
        - key: gpu
          operator: In
          values:
          - "true"
```

Create another pod named `bee` with the `nginx` image, which has a toleration set to the taint `mortein`.

`kubectl run bee --image=nginx --dry-run=client -o yaml > bee.yaml`

kubectl get pod <pod-name> -o yaml

`--dry-run=client`: 只在本地生成 Kubernetes object，不真正创建

`kubectl create deployment blue --image=nginx --replicas=3`

直接用 edit，不要 apply 本地旧文件(修改deployment或者其他任何资源)

`kubectl edit deployment blue`

`kubectl get pods/deployments -o wide`

`-o wide` displays additional information such as Pod IP address and the node where the Pod is running

# Multi-Container Pods

![image.png](Kubernetes/image%2021.png)

![image.png](Kubernetes/image%2022.png)

![image.png](Kubernetes/image%2023.png)

![image.png](Kubernetes/image%2024.png)

普通 initContainer

= Run and Exit

Sidecar(initContainer + Always)

= Run and Stay Alive

`kubectl logs <pod-name>`

# Observability

## Readiness Probes

pod conditions and status

Status:       Running

Conditions:
Type              Status
Initialized       True
Ready             True
ContainersReady   True
PodScheduled      True

| Probe | 作用 |
| --- | --- |
| readinessProbe | 能不能接流量 |
| livenessProbe | 要不要重启 |

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: simple-webapp
  labels:
    name: simple-webapp
spec:
  containers:
  - name: simple-webapp
    image: simple-webapp
    ports:
    - containerPort: 8080
    # here
    readinessProbe:
      httpGet:
        path: /api/ready
        port: 8080
```

```yaml
readinessProbe: 
  httpGet:
    path: /api/ready
    port: 8080
  initialDelaySeconds: 10 #Pod 启动后先等 10 秒，再开始第一次检查
  periodSeconds: 5 # 每隔 5 秒检查一次
  failureThreshold: 8 # 连续失败 8 次才判定 Not Ready
---
readinessProbe:
  tcpSocket:
    port: 3306
---
readinessProbe:
  exec:
    command:
      - cat
      - /app/is_ready
```

## **Liveness probes**

```yaml
Probe Fail
    ↓
Kubelet认为容器挂了
    ↓
Kill Container
    ↓
Restart Container
```

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 60
  periodSeconds: 5
  failureThreshold: 8
```

修改pod:

```yaml
kubectl get pod xxx -o yaml > pod.yaml
vi pod.yaml

kubectl delete pod xxx
kubectl apply -f pod.yaml
# 或者直接
kubectl replace --force -f pod.yaml
```

## Logging

```bash
kubectl logs -f event-simulator-pod event-simulator
```

kubectl logs <pod> <container>

| 部分 | 意思 |
| --- | --- |
| `logs` | 查看日志 |
| `-f` | follow，持续追踪（像 `tail -f`） |
| `event-simulator-pod` | Pod 名 |
| `event-simulator` | Container 名 |

## Monitoring Kubernetes Cluster Components

| 工具 | 特点 | 适用场景 |
| --- | --- | --- |
| **Metrics Server** | 轻量级、核心指标采集（CPU / 内存 / 磁盘）、仅支持`kubectl top` | 基础资源监控、集群调度（HPA/VPA） |
| **Prometheus** | 开源时序数据库、支持多维数据模型、强大的查询语言（PromQL） | 全栈监控、告警、自定义指标 |
| **Elastic Stack (ELK)** | 日志 + 指标一体化、全文检索、可视化分析 | 日志集中管理、全链路追踪 |
| **Datadog** | 云原生 SaaS 平台、开箱即用、支持多环境监控 | 企业级多云监控、托管式运维 |
| **Dynatrace** | AIOps 驱动、自动发现依赖、全栈性能分析 | 复杂微服务架构、SRE 自动化运维 |
|  |  |  |

| 维度 | Heapster | Metrics Server |
| --- | --- | --- |
| 状态 | 已废弃（K8s 1.11 后不再维护） | 官方推荐、持续迭代 |
| 定位 | 早期集群监控聚合器 | 轻量级核心指标采集器 |
| 功能 | 支持多后端存储（InfluxDB/Graphite）、兼容第三方工具 | 仅提供核心资源指标，无持久化存储 |
| 架构 | 独立组件，需单独部署 | 与 Kubelet 集成，作为集群核心组件运行 |

新项目**必须使用 Metrics Server**替代 Heapster，它是`kubectl top`命令的基础依赖

```bash
Container
   ↓
cAdvisor（嵌在 kubelet）
   ↓
Kubelet metrics endpoint
   ↓
Prometheus（抓取）
   ↓
持久化存储（PV / Thanos / VictoriaMetrics）
```

Kubelet 内置 cAdvisor 本身不负责持久化

它只负责实时采集并暴露指标（metrics）

如果想长期保存，要接别的存储系统

**Metrics Server 部署方式**

Minikube 快速部署（开发测试环境）

```bash
# 启用Metrics Server插件
minikube addons enable metrics-server
```

通用 K8s 集群部署（生产环境）

```bash
# 1. 克隆官方仓库
git clone https://github.com/kubernetes-sigs/metrics-server.git

# 2. 进入部署目录并安装（根据K8s版本选择对应目录，如deploy/1.8+/）
kubectl create -f metrics-server/deploy/1.8+/
```

`kubectl apply -f [https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml](https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml)`

部署成功后，会自动创建以下资源：

- ClusterRole/ClusterRoleBinding：权限配置
- APIService：注册指标 API
- Deployment/Service：Metrics Server 实例
- ServiceAccount：服务账号

查看节点资源使用情况

```bash
kubectl top node
```

```bash
kubectl top pod
```

# POD Design

1. Node（节点）

本质：集群中的一台物理机 / 虚拟机，是 Kubernetes 集群的计算载体。

角色：集群的底层硬件资源，所有容器都运行在 Node 上。

分类：

- Master Node：控制节点，负责调度、管理集群（不运行业务 Pod）
- Worker Node：工作节点，真正运行业务容器 / Pod

2. Pod（容器组）

本质：K8s 最小调度单元，不是虚拟机 / 物理机。

组成：一个或多个紧密耦合的容器 + 共享存储、网络、命名空间。

特点：同一 Pod 内容器共享 IP、端口、网络栈，通常用于主辅容器协作（如业务容器 + 日志采集容器）。

## Labels, Selectors and Annotations

### Label

给资源打标签。

```yaml
labels:
  app: App1
  function: Front-end
```

---

### Selector

按标签查资源。

```bash
kubectl get pods -l app=App1
kubectl get pods --selector app=App1
```

---

ReplicaSet

```
ReplicaSet
 ↓ selector
Pod labels
```

```yaml
# File: replicaset-definition.yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: simple-webapp
  labels:
    app: App1
    function: Front-end
spec:
  replicas: 3
  selector:
    matchLabels:
      app: App1
  template:
    metadata:
      labels:
        app: App1
        function: Front-end
    spec:
      containers:
        - name: simple-webapp
          image: simple-webapp
```

### Annotation

记录信息，不参与筛选。

```yaml
annotations:
  buildVersion: 1.34
```

---

`kubectl get all --selector env=prod`

`kubectl get pod --selector env=prod,bu=finance,tier=frontend`

## Deployment Updates and Rollback

---

Core Concepts

- **Deployment**: The primary Kubernetes resource for managing stateless applications, supporting **rolling updates** and **rollbacks**.
- **Rollout**: The process of gradually replacing old Pods with new ones after a configuration change.
- **Revision**: Each rollout generates a version record, which is retained for rollback purposes.

---

1. **Check Rollout Status**
    
    ```bash
    kubectl rollout status deployment <name>
    ```
    
2. **View Rollout History**
    
    ```bash
    kubectl rollout history deployment/<name>
    ```
    
    *Note: Use `--record=true` to log the change cause.*
    
3. **Perform a Rollback**
    
    ```bash
    # Rollback to the previous version
    kubectl rollout undo deployment <name>
    
    # Rollback to a specific revision
    kubectl rollout undo deployment <name> --to-revision=1
    ```
    

---

Default strategy is **rolling update**, enabling zero-downtime deployments. 

![image.png](Kubernetes/image%2025.png)

(nginx是container name, set image那 container name(nginx) = image name(nginx: 1.9.1))

## **Deployment Strategy**

### Recreate and rollingUpdate

- **Recreate**：全删 v1 → 全启 v2 → 有 downtime
- **Rolling Update**：边删边启，混着来
- **Blue/Green**：两套环境，切换 Service
- **Canary**：v1 留大部分，v2 拿一小部分流量，慢慢扩

### Blue/Green deployment

![image.png](Kubernetes/image%2026.png)

修改 `service-definition.yaml`，将 `selector` 改为 `version:v2`：

```bash
spec:
  selector:
    version: v2
```

### Canary deployment

![image.png](Kubernetes/image%2027.png)

## Jobs

Since the container finishes its task, the Pod status is `Completed`, but it keeps restarting because the default `restartPolicy` for a Pod is `Always`

You can set it as Never

```yaml
apiVersion: batch/v1
kind: Job
metadata:
  name: math-add-job
spec:
	backoffLimit: 15 # 最多重试 3 次
  completions: 3 #总共要成功跑完 3 个 Pod，Job 才算完成
  parallelism: 3 #同一时间最多跑 3 个 Pod（并发数）
  template:
    spec:
      containers:
      - name: math-add
        image: ubuntu
        command: ['expr', '3', '+', '2']
      restartPolicy: Never
```

- 长期运行服务（Web、API）→ Deployment（管理 Pod）
- 一次性任务、批处理 → Job
- 定时一次性任务 → CronJob
- 裸 Pod：尽量别用，除非临时调试

- `restartPolicy: Never`：一个 Pod 失败 → 算 1 次，建新 Pod
- `restartPolicy: OnFailure`：Pod 里容器反复重启，但 Pod 本身不重建 → 不算 backoffLimit 次数

`kubectl logs -f jobs/throw-dice-job`

### CronJob

```yaml
apiVersion: batch/v1
kind: CronJob
metadata:
  name: reporting-cron-job
spec:
  schedule: "*/1 * * * *"
  jobTemplate:
    spec:
      completions: 3
      parallelism: 3
      template:
        spec:
          containers:
          - name: reporting-tool
            image: reporting-tool
          restartPolicy: Never
```

This is the cron schedule syntax: `1 * * * *` means **“run every 1 minute”**.

Breakdown of cron fields: `minute hour day month weekday`

# Services and Networking

Traffic flow

**Ingress**：谁能进集群、怎么进、从哪个端口进

**Egress**：集群里的 Pod 能去哪、能访问哪些外部服务

## Network Policies

| 状态 | 表现 | 风险 |
| --- | --- | --- |
| **无 NetworkPolicy（All Allow）** | 所有 Pod 互相连通 | 极高，缺乏隔离，容易横向渗透 |
| **配置 NetworkPolicy** | 只有被允许的 Pod 才能通信 | 可控，实现了微服务级别的网络隔离 |

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: allow-frontend-to-backend
  namespace: default
spec:
  podSelector:
    matchLabels:
      app: backend
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocal: TCP
	    port: 3306
```

支持网络策略：

Kube-router、Calico、Romana

原生不支持网络策略：

Flannel

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
	name: db-policy
spec:
	podSelector:
		matchLabels:
			role: db
	policyTypes:
	- Ingress
	ingress:
	- from:
	  - podSelector:
	      matchLabels:
	        name: api-pod
	    namespaceSelector:
	      matchLabels:
	        kubernetes.io/metadata.name: prod
		- ipBlock:
		    cidr: 192.168.5.10/32 # 允许来自这个 IP 的流量进入
		ports:
		- protocol: TCP
		  port: 3306
```

第一组：必须同时满足两个条件 → 来自 `prod` 命名空间且标签为 `name: api-pod` 的 Pod

第二组：来自 IP `192.168.5.10`

![image.png](Kubernetes/image%2028.png)

同层级  开头的选择器是 OR 关系（满足一个就行）

嵌套在同一个  下的选择器是 AND 关系（必须同时满足）

![image.png](Kubernetes/c0d694a1-5baf-4c2b-ad6b-1cecc658c30b.png)

egress:

```yaml
  policyTypes:
  - Egress
  - Ingress
  ingress:
    - {}
  egress:
  - to:
    - podSelector:
        matchLabels:
          name: mysql
    ports:
    - protocol: TCP
      port: 3306

  - to:
    - podSelector:
        matchLabels:
          name: payroll
    ports:
    - protocol: TCP
      port: 8080

  - ports:
    - port: 53
      protocol: UDP
    - port: 53
      protocol: TCP
```

## Ingress

![image.png](Kubernetes/image%2029.png)

| 维度 | 之前架构（多 LoadBalancer） | 当前 Ingress 架构 |
| --- | --- | --- |
| **入口数量** | 2 个独立 LoadBalancer | 1 个统一 Ingress 入口 |
| **端口管理** | 需暴露 30080/30082 等多个端口 | 统一使用 80/443 端口 |
| **路由粒度** | 仅基于服务级别的流量分发 | 可基于路径 / 域名 / Header 精细化路由 |
| **安全管理** | 需分别为每个 LoadBalancer 配置 TLS | 集中在 Ingress 层配置 TLS，简化管理 |

![image.png](Kubernetes/image%2030.png)

### Ingress Controller, Ingress Resources

![image.png](Kubernetes/image%2031.png)

![image.png](Kubernetes/image%2032.png)

![image.png](Kubernetes/image%2033.png)

![image.png](Kubernetes/image%2034.png)

![image.png](Kubernetes/image%2035.png)

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: store-ingress
spec:
	# 这个 Ingress 规则，交给哪个 Ingress Controller 来处理
	ingressClassName: nginx
  rules:
  - host: www.my-online-store.com
    http:
      paths:
      - path: /wear
        pathType: Prefix
        backend:
          service:
            name: wear-service
            port:
              number: 80
      - path: /watch
        pathType: Prefix
        backend:
          service:
            name: watch-service
            port:
              number: 80
      - path: /
        pathType: Prefix
        backend:
          service:
            name: 404-service
            port:
              number: 80
  - host: www.wear.my-online-store.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: wear-service
            port:
              number: 80
  - host: www.watch.my-online-store.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: watch-service
            port:
              number: 80
```

![image.png](Kubernetes/image%2036.png)

kubectl get deployment ingress-nginx-controller -n ingress-nginx

kubectl edit ing ingress-wear-watch -n app-space

**annotations**: `rewrite-target`

```yaml
---
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: critical-ingress
  namespace: critical-space
  annotations:
	  # 不管用户访问什么路径，全都去掉前缀，直接访问服务的根
    nginx.ingress.kubernetes.io/rewrite-target: /
    # Redirect all HTTP requests to HTTPS, 
    # 用户访问 HTTP 的时候，自动强制跳转到 HTTPS
    nginx.ingress.kubernetes.io/ssl-redirect: "true"
spec:
	tls:
  - hosts:
      - app.kodekloud.local
    secretName: app-tls
  rules:
  - http:
      paths:
      - path: /pay
        pathType: Prefix
        backend:
          service:
           name: pay-service
           port:
            number: 8282
```

kubectl get ingressclass

TLS = HTTPS 加密

secretName: app-tls = 用这个证书文件

# State Persistence

## Docker Storage

容器 = 临时运行环境：数据跟着容器走，容器没了数据就没了。

Volume = 持久数据仓库：数据独立存在，容器随便删、随便换，数据都在

| 维度 | Storage Driver（存储驱动） | Volume Driver（卷驱动） |
| --- | --- | --- |
| **管理对象** | 镜像分层 + 容器可写层 | 数据卷（Volume） |
| **数据生命周期** | 与镜像 / 容器绑定：容器删除后，可写层数据丢失 | 独立于容器：容器删除后，卷数据依然保留 |
| **核心用途** | 存储镜像本身、容器运行时的临时文件系统 | 存储需要持久化、可共享的业务数据（如数据库、日志） |
| **典型场景** | 运行容器、分发镜像 | 数据库数据持久化、多容器共享配置 / 数据 |
| **默认实现** | `overlay2`（最常用） | `local`（默认，存储在宿主机） |
| **存储位置** | Docker 内部目录（如 `/var/lib/docker/overlay2/`） | 宿主机指定目录或远程存储（如云存储、NFS） |

Kubes’s kind type:

跑应用：`Deployment`（无状态）、`StatefulSet`（有状态）、`DaemonSet`（每节点）、`Job`（一次性）。

访问：`Service`（四层）、`Ingress`（七层）。

存储：`PVC`（申请）→ `PV`（资源）→ `StorageClass`（动态创建）。

配置 / 安全：`ConfigMap`、`Secret`、`ServiceAccount`、`Role`/`ClusterRole`。

集群：`Namespace`、`Node`、`HPA`。

![image.png](Kubernetes/image%2037.png)

## Volumes

![image.png](Kubernetes/image%2038.png)

```yaml
volumes:
  - name: webapp-volume
    hostPath:
      path: /var/log/webapp
      type: DirectoryOrCreate  # 自动创建目录（如果不存在）
```

volumeMounts

![image.png](Kubernetes/image%2039.png)

![image.png](Kubernetes/image%2040.png)

关于 `hostPath` 类型的 Volume

- 直接把节点（Node）本机的一个目录，挂载到容器里的 `/log` 路径。
- 你不需要在 Kubernetes 里先创建 PV/PVC，`hostPath` 是直接定义在 Pod 里的「临时 Volume」
- 如果改成 `type: DirectoryOrCreate`
- `hostPath` 是节点本地存储，Pod 漂移到其他节点后，会看不到之前节点上的日志。
- 生产环境不推荐用 `hostPath`，建议用 PV/PVC + 云存储（如 GCE PD）或分布式存储来持久化日志

## Persistent Volume

![image.png](Kubernetes/image%2041.png)

![image.png](Kubernetes/image%2042.png)

![image.png](Kubernetes/image%2043.png)

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-log
spec:
  persistentVolumeReclaimPolicy: Retain
  accessModes:
    - ReadWriteMany
  capacity:
    storage: 100Mi
  hostPath:
    path: /pv/log
```

kubectl get persistentvolume

## Persistent Volume Claims with binding

- PersistentVolume (PV)：就是集群里的「共享硬盘池」，是管理员提前准备好的一块或多块存储资源（比如云盘、本地磁盘、NFS 等），它是独立于 Pod 存在的，不会因为 Pod 销毁而丢失数据。
- PersistentVolumeClaim (PVC)：就是用户（开发者）向集群「申请存储的请求」，你在里面写清楚 “我要多大空间、要什么读写权限”，然后集群会把合适的 PV 绑定给你。

![image.png](Kubernetes/image%2044.png)

pv 绑到pod的方式

![image.png](Kubernetes/image%2045.png)

![image.png](Kubernetes/image%2046.png)

| 策略 | 含义 | 行为 |
| --- | --- | --- |
| **Retain**（保留） | 保留 PV 和数据 | PVC 删除后，PV 依然存在，数据也不会丢失，只是状态变为 `Released`，需要手动处理才能再次被绑定。 |
| **Delete**（删除） | 删除 PV | PVC 删除后，PV 会被自动删除，**底层存储资源（如 EBS、云盘）也会被一起删除**，数据彻底丢失。 |
| **Recycle**（回收，已弃用） | 清理数据后复用 | PVC 删除后，会先清除 PV 里的所有数据（`scrubbed`），然后把 PV 变回 `Available` 状态，供新的 PVC 绑定使用。这个策略在新版本 K8s 中已被弃用，推荐用 `Delete` 或动态 provisioning 替代。 |

`kubectl delete persistentvolumeclaim myclaim`

执行这条命令后，PVC 会被删除。关联的 PV 会如何，完全由 PV的`persistentVolumeReclaimPolicy`决定

如果是retain, 删pvc显示terminating是因为还有pod在使用

`kubectl exec webapp -- cat /log/app.log`

## Storage Class

在 GCP (Google Cloud Platform) 环境下，如何创建一个 PersistentVolume (PV) 并关联到 GCE 持久盘（PD）的完整流程

![image.png](Kubernetes/image%2047.png)

![image.png](Kubernetes/image%2048.png)

上面的写错了

`volumes` 不是 `containers` 里面某个 container 的字段，而是和 `containers` 同级，属于 `spec`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx

spec:
  containers:
    - name: nginx
      image: nginx:alpine

      volumeMounts:
        - name: pod-v
          mountPath: /var/www/html

  volumes:
    - name: pod-v
      persistentVolumeClaim:
        claimName: local-pvc
```

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: google-storage
provisioner: kubernetes.io/gce-pd
volumeBindingMode: WaitForFirstConsumer
parameters:
  type: pd-standard [ pd-standard | pd-ssd ]
  replication-type: none [ none | regional-pd ]
```

这个 `StorageClass` 定义了一套动态存储供给模板：

1. 当 PVC 指定 `storageClassName: google-storage` 时
2. Kubernetes 会自动调用 `gce-pd` 驱动，在 GCP 上创建符合参数的 PD 磁盘
3. 自动生成对应的 PV 并绑定到 PVC，无需手动创建 PV 或底层磁盘
4. 你可以通过修改 `type` 和 `replication-type` 快速切换存储性能与可用性

“不支持动态” 的 SC 

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: static-hostpath
provisioner: ""  # 空字符串 = 不支持动态
# 或 kubernetes.io/no-provisioner
reclaimPolicy: Retain
mountOptions:
  - dir_mode=0755
  - file_mode=0644
```

对比：动态 SC → PVC → K8s 自动创建 PV → 绑定；
静态 SC → PVC → 绑定管理员预先创建的 PV

- StorageClass 本来就是为动态创建而生 ✅
- 但 Kubernetes 允许它降级当分类器用
- 所以才会出现：SC 存在，但不支持动态 provisioning

`volumeBindingMode` 决定 PVC 何时与 PV 绑定 / 创建，核心区别是：绑定时机是否等 Pod 调度Kubernetes

| 模式 | 绑定时机 | 核心行为 | 适用场景 | 你的 SC 示例 |
| --- | --- | --- | --- | --- |
| Immediate（默认） | PVC 创建后立即创建 / 绑定 PV | 不管 Pod 在哪，先把卷建好 | 无拓扑限制、跨节点可用的存储（如云盘、NFS） | `portworx-io-priority-high` |
| WaitForFirstConsumer | 等第一个使用 PVC 的 Pod 被调度后，才创建 / 绑定 PV | 按 Pod 所在节点 / 区域创建卷，保证可挂载 | 有拓扑限制的存储（本地盘、特定区域云盘） | `local-path`、`local-storage` |

| 字段 | 正确层级 |
| --- | --- |
| `volumes` | Pod ✅ |
| `volumeMounts` | Container ✅ |
| `resources` | Container ✅ |
| `ports` | Container ✅ |
| `env` | Container ✅ |
| `livenessProbe` | Container ✅ |
| `nodeSelector` | Pod ✅ |
| `affinity` | Pod ✅ |
| `serviceAccountName` | Pod ✅ |
| `imagePullSecrets` | Pod ✅ |

## Stateful sets

Kubernetes 中 StatefulSets 用于管理有状态应用，提供稳定网络标识、持久存储绑定和有序启停，保障数据库等状态服务的可靠运行

create one pod at one time

StatefulSet 通常需要一个 Headless Service 来负责 Pod 的网络标识

![image.png](Kubernetes/image%2049.png)

![image.png](Kubernetes/image%2050.png)

![image.png](Kubernetes/image%2051.png)

![image.png](Kubernetes/image%2052.png)

同时创建/删除pod： parallel

![image.png](Kubernetes/image%2053.png)

## Headless service

Headless Service 是 Kubernetes 中一种不分配集群 IP（ClusterIP）的特殊 Service，它的核心作用是直接解析到后端 Pod 的 IP 地址，而非做负载均衡。

---

✨ 核心特点

- 无 ClusterIP：`spec.clusterIP: None`，不会生成虚拟 IP。
- DNS 解析直连 Pod：
    - 普通 Service：解析为 Service 的 ClusterIP → 负载均衡到任意 Pod。
    - Headless Service：解析为所有后端 Pod 的 IP 列表，或按 Pod 名解析（如 `statefulset-0.service-name.namespace.svc.cluster.local`）。
- 不做负载均衡：由客户端自己决定连接哪个 Pod，适合需要点对点通信或节点发现的场景。

---

🎯 典型用途

1. 配合 StatefulSet：为有状态应用的每个 Pod 提供稳定的 DNS 域名，实现节点间固定寻址（如数据库主从发现）
2. 分布式系统：Kafka、ZooKeeper、Elasticsearch 等需要节点间直接通信的集群
3. 自定义负载均衡：让客户端自己实现连接策略，而非依赖 Service 的默认负载均衡

Headless Service + StatefulSet 联动

```yaml
apiVersion: v1
kind: Service
metadata:
  name: mysql-h  # Service 名称，将作为 StatefulSet 的服务名
spec:
  ports:
  - port: 3306    # 暴露 MySQL 端口
  selector:
    app: mysql     # 匹配标签为 app=mysql 的 Pod
  clusterIP: None # ✅ 关键：声明为 Headless Service（无集群IP）
```

- `clusterIP: None`：这是 Headless Service 的核心标识，它不会分配虚拟 IP，DNS 会直接解析到后端 Pod 的真实 IP。
- `selector: app: mysql`：该 Service 会发现所有带有 `app: mysql` 标签的 Pod。
- 名称 `mysql-h` 会被 StatefulSet 引用，用于生成稳定的 DNS 域名

```yaml
apiVersion: apps/v1
kind: StatefulSet  # 正确类型：StatefulSet（管理有状态应用）
metadata:
  name: mysql-deployment
  labels:
    app: mysql
spec:
  serviceName: mysql-h  # ✅ 关键：关联左侧的 Headless Service 名称
  replicas: 3            # 3 个副本
  matchLabels:
    app: mysql
  template:
    metadata:
      name: myapp-pod
      labels:
        app: mysql
    spec:
      containers:
      - name: mysql
        image: mysql
```

## Storage in StatefulSet

![image.png](Kubernetes/image%2054.png)

volumeClaimTemplate

![image.png](Kubernetes/image%2055.png)

![image.png](Kubernetes/image%2056.png)

✅ 结论：`volumeClaimTemplate` 是 StatefulSet 专属 的字段，其他工作负载（Deployment、DaemonSet、Job 等）不能直接使用

`volumeClaimTemplate` 的设计目的，就是为了给 StatefulSet 里每个 Pod 分配独立的持久卷声明（PVC）：

- StatefulSet 的 Pod 是有稳定身份的（比如 `mysql-0`、`mysql-1`、`mysql-2`），每个 Pod 会根据模板自动创建并绑定一个专属 PVC，Pod 重建时也会重新挂载同一个 PVC，保证数据不丢失。
- 其他工作负载（如 Deployment）的 Pod 是无状态、可替换的，没有固定身份，也不需要为每个 Pod 单独分配持久卷，因此 Kubernetes 没有为它们设计 `volumeClaimTemplate` 字段。

![image.png](Kubernetes/image%2057.png)

![image.png](Kubernetes/image%2058.png)

# Security

## Security Primitives

### Secure Hosts

Kubernetes 安全的核心入口控制：所有对集群的操作，都必须通过 kube-apiserver 这个唯一网关，这是 Kubernetes 安全架构的基础

![image.png](Kubernetes/image%2059.png)

`kubectl config view`

![image.png](Kubernetes/image%2060.png)

`current-context` 是 KubeConfig 里的当前生效上下文，它决定了你执行 `kubectl` 命令时，默认使用哪套集群 + 用户 + 命名空间组合

kubectl config use-context prod-user@production

- **`use-context`**：切换当前生效的上下文（current-context）
- **`prod-user@production`**：要切换到的上下文名称（格式通常为 `用户名@集群名`）

```bash
# 查看当前生效的上下文
kubectl config current-context

# 切换到其他上下文
kubectl config use-context prod-user@production

# 查看所有上下文
kubectl config get-contexts

# 显式指定要查看的配置文件为当前目录下的 my-custom-config，而不是默认的 ~/.kube/config
kubectl config view --kubeconfig=my-custom-config

# see help
kubectl config -h
```

namespace

![image.png](Kubernetes/image%2061.png)

certificates

![image.png](Kubernetes/image%2062.png)

![image.png](Kubernetes/image%2063.png)

ls -a

列出当前目录下所有文件和文件夹，包括隐藏文件

| 命令名称 | 核心功能 | 高频使用示例 |
| --- | --- | --- |
| `kubectl config view` | 查看 KubeConfig 配置内容，支持指定自定义文件、精简输出、隐藏敏感数据 | 1. 查看默认配置：`kubectl config view`2. 查看自定义文件：`kubectl config view --kubeconfig=my-custom-config`3. 仅看当前上下文精简内容：`kubectl config view --minify` |
| `kubectl config use-context` | 切换当前生效的上下文，决定后续 `kubectl` 命令默认使用的「集群 + 用户」组合 | 1. 切换到生产环境：`kubectl config use-context prod-user@production`2. 切换到开发环境：`kubectl config use-context dev-user@development` |
| `kubectl config get-contexts` | 列出所有已配置的上下文，自动标注当前正在生效的环境 | `kubectl config get-contexts` |
| `kubectl config current-context` | 快速查看当前生效的上下文名称，确认当前操作的集群 / 用户环境 | `kubectl config current-context` |
| `kubectl config set-context` | 创建新上下文，或修改已有上下文的绑定关系（集群、用户、默认命名空间） | 1. 创建新上下文：`kubectl config set-context test-context --cluster=test-cluster --user=test-user --namespace=default`2. 修改生产上下文默认命名空间：`kubectl config set-context prod-context --namespace=prod` |
| `kubectl config set-cluster` | 添加新集群信息，或修改已有集群的 API 地址、CA 证书等配置 | `kubectl config set-cluster my-cluster --server=https://api.mycluster.com --certificate-authority=ca.crt` |
| `kubectl config set-credentials` | 添加新用户凭证，或修改已有用户的认证信息（证书、Token、密码等） | 1. 证书认证用户：`kubectl config set-credentials my-user --client-certificate=user.crt --client-key=user.key`2. Token 认证用户：`kubectl config set-credentials my-user --token=xxx-token-xxx` |
| `kubectl config delete-context` | 删除指定的上下文，清理无用的环境配置 | `kubectl config delete-context old-test-context` |
| `kubectl config delete-cluster` | 删除指定的集群信息，清理无效的集群配置 | `kubectl config delete-cluster deprecated-cluster` |
| `kubectl config delete-user` | 删除指定的用户凭证，清理无效的用户信息 | `kubectl config delete-user former-user` |
| `kubectl config -h / --help` | 查看所有子命令的帮助信息，快速查询命令用法 | `kubectl config -h` |

`kubectl config --kubeconfig=/root/my-kube-config use-context research`

`kubectl config set-context dev-user@test-cluster-1 --cluster=test-cluster-1 --user=dev-user`

`kubectl config use-context dev-user@test-cluster-1`

我们不想每次敲 kubectl 都手动加 --kubeconfig 参数。

把my-kube-config这个文件设为默认的 kubeconfig，并且满足这些要求：

- 永久生效（重启、新开终端都有效）
- 不要覆盖原来的～/.kube/config
- 最后要 `source` 一下让当前终端立刻生效

把 `my-kube-config` 加入环境变量，使其成为默认 kubeconfig，永久生效且不覆盖原有 `~/.kube/config`

1. 编辑 shell 配置文件

```bash
vi ~/.bashrc
```

1. 在文件末尾添加一行

```bash
export KUBECONFIG=$HOME/my-kube-config
```

1. 让配置立即生效

```bash
source ~/.bashrc # 让当前终端立刻读取并生效配置文件里的内容
```

- 新开会话、重启后依然有效
- 不再需要每次加 `-kubeconfig` 参数
- 原 `~/.kube/config` 保持不变

改了 `my-kube-config` 文件内容, kubectl 下次执行命令时会自动读取最新内容，不需要再 source

- 改文件内容 → 自动生效，下次 kubectl 就用新的
- 改了 KUBECONFIG 这个环境变量本身 → 要 source 一下

## API Groups

curl https://kube-master:6443/version

`/version`：API Server 暴露的版本信息接口

![image.png](Kubernetes/image%2064.png)

![image.png](Kubernetes/image%2065.png)

![image.png](Kubernetes/image%2066.png)

API Server 是 Kubernetes 的核心中枢，`/version` 是检查它版本的简易接口，`kube-master:6443` 是访问它的标准地址

集群里所有组件（`kubelet`、`kube-scheduler`、`kube-controller-manager`、`etcd` 等）都不直接互相通信，所有操作都必须通过 API Server（`kube-apiserver`） 中转

![image.png](Kubernetes/image%2067.png)

![image.png](Kubernetes/image%2068.png)

## Authorization

![image.png](Kubernetes/image%2069.png)

### Authorization Mechanisms

![image.png](Kubernetes/image%2070.png)

| 授权机制 | 全称 / 核心思想 | 适用对象 | 优点 | 缺点 | 推荐度 |
| --- | --- | --- | --- | --- | --- |
| **Node** | 节点专属授权 | kubelet 等节点组件 | 权限精准、安全隔离、无需额外配置 | 仅适用于节点组件，无法给普通用户授权 | ⭐⭐⭐⭐ |
| **ABAC** | Attribute-Based Access Control基于属性匹配 | 早期集群、简单场景 | 策略灵活、可细粒度控制 | 策略文件修改需重启 API Server，运维复杂 | ⭐ |
| **RBAC** | Role-Based Access Control基于角色绑定 | 所有用户 / 服务账号 | 动态生效、权限可复用、易扩展、原生支持 | 初始配置稍复杂 | ⭐⭐⭐⭐⭐（官方推荐） |
| **Webhook** | 外部回调授权 | 企业级统一权限管理 | 高度灵活、可复用现有权限系统 | 依赖外部服务可用性、增加运维复杂度 | ⭐⭐⭐ |
- 日常集群管理：优先用 RBAC，它是 Kubernetes 权限管控的事实标准。
- 节点组件权限：配合 Node 授权，保障节点安全。
- 企业级集成：用 Webhook 对接现有 IAM 系统。
- ABAC：仅在遗留老集群中存在，新集群不建议使用。

### Authorization Mode

AlwaysAllow

--authorization-mode=Node,RBAC,Webhook

![image.png](Kubernetes/image%2071.png)

指定 Kubernetes API Server 启用的授权检查模式，多个模式用逗号分隔，按顺序校验

- 先执行 `Node` 授权 → 专门校验 kubelet 等节点组件的权限。
- 若 `Node` 未通过，再执行 `RBAC` 授权 → 基于角色的标准权限校验。
- 若 `RBAC` 仍未通过，最后执行 `Webhook` 授权 → 委托外部服务做权限判断。
- 只要任意一个模式允许（Allow），请求就会被放行；全部拒绝才会返回 403 错误。

AlwaysDeny

### Role-Based Access Control (RBAC)

![image.png](Kubernetes/image%2072.png)

![image.png](Kubernetes/image%2073.png)

kubectl get roles

kubectl get rolebindings

kubectl describe role developer

![image.png](Kubernetes/image%2074.png)

![image.png](Kubernetes/image%2075.png)

```bash
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: developer
rules:
- apiGroups: [""]          # 核心 API 组（对应 /api/v1）
  resources: ["nodes"]     # 资源类型：节点
  verbs: ["get", "create", "delete"]  # 允许的操作
  resourceNames: ["blue", "orange"]   # 仅对名为 blue 和 orange 的节点生效
```

Use the command `kubectl describe pod kube-apiserver-controlplane -n kube-system` and look for `--authorization-mode`

`ube-apiserver-controlplane`这是 apiserver 这个 Pod 的名字, 每个集群 master 节点上的 apiserver 一般都叫这个

`-n kube-system`
意思是：在 kube-system 这个命名空间里找， 因为 master 组件全都跑在 kube-system 下。

`kubectl describe rolebinding kube-proxy -n kube-system`

see kubeconfig

cat ~/.kube/config

### Cluster Roles

| Role | ClusterRole |
| --- | --- |
| 某个 namespace 有效 | 整个集群有效 |
| 只能管 namespace 里的资源 | 能管集群级资源：nodes, namespaces, pv, clusterroles… |
| 必须配合 RoleBinding | 可配合 RoleBinding（限定某个 ns）或 ClusterRoleBinding（全集群） |

```bash
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: cluster-admin-role
rules:
- apiGroups: [""]
  resources: ["nodes", "namespaces", "persistentvolumes"]
  verbs: ["get", "list", "watch", "create", "delete"]
  # verbs: ["*"]  代表所有动词
```

![image.png](Kubernetes/image%2076.png)

![image.png](Kubernetes/image%2077.png)

--no-headers | wc -l 数行数

ClusterRole 不属于任何 namespace，它是集群级（非命名空间）资源； 而Role有

## Admission Controllers

![image.png](Kubernetes/image%2078.png)

- RBAC Role（你之前学的）：控制谁能对 Kubernetes 资源做什么操作（比如 “用户 A 能不能创建 Pod”）。
- Pod 安全 / 准入控制（图里橙色部分）：控制Pod 本身能怎么运行（比如 “Pod 能不能以 root 运行”、“能不能用公共镜像”）。
- 两者是互补的：RBAC 管 “操作权限”，准入控制管 “Pod 运行安全”

![image.png](Kubernetes/image%2079.png)

| 环节 | 作用 | 解决的问题 |
| --- | --- | --- |
| **Authentication** | 验证 “你是谁” | 防止匿名访问 |
| **Authorization (RBAC)** | 验证 “你能做什么” | 比如 “用户 A 能不能创建 Pod” |
| **Admission Controllers** | 验证 “这个资源能不能这么创建” | 比如 “Pod 能不能以 root 运行”、“能不能用公共镜像” |

这张图直观展示了 Admission Controllers 不仅能拒绝不安全的请求，还能自动处理、修改请求（比如自动创建命名空间），是 Kubernetes 自动化运维和策略 enforcement 的核心组件

```bash
sudo vi /etc/kubernetes/manifests/kube-apiserver.yaml

spec:
  containers:
  - command:
    - kube-apiserver
    - --authorization-mode=Node,RBAC
    - --enable-admission-plugins=NodeRestriction,NamespaceAutoProvision  # 新增这行

保存退出，kubelet 会自动重启 apiserver Pod

or 另一种方法

sudo vi /etc/systemd/system/kube-apiserver.service

ExecStart=/usr/local/bin/kube-apiserver \
  ...
  --enable-admission-plugins=NamespaceAutoProvision
  
sudo systemctl daemon-reload
sudo systemctl restart kube-apiserver

```

Reconfigure the API server to enable the `ImagePolicyWebhook` admission plugin and ensure it can access the configuration files.

Edit the kube-apiserver manifest:

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```

**Step 1:** Update the admission plugins line:

```bash
    - --enable-admission-plugins=NodeRestriction,ImagePolicyWebhook
```

**Step 2:** Add the admission control config file flag:

```bash
    - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission-configuration.yaml
# - --admission-control-config-file=/etc/kubernetes/imgvalidation/admission_config.yaml
# 指定 Webhook 准入控制器的配置文件路径
# 这个文件里会定义：向哪个 Webhook 服务发送请求、用什么证书认证、校验规则等
```

**Step 3:** Add to `volumes`:

挂载宿主机目录到 Pod

因为 `kube-apiserver` 是静态 Pod，运行在容器里，需要把宿主机上的配置目录挂载进去

这样 `kube-apiserver` 就能读取宿主机上 `/etc/kubernetes/imgvalidation` 里的 Webhook 配置和证书

| 视角 | 宿主机（Host） | 容器（Container） |
| --- | --- | --- |
| 本质 | 真实的物理机 / 虚拟机，有完整操作系统 | 宿主机上的一个隔离进程组，共享宿主机内核 |
| 文件系统 | 有自己的 `/etc`、`/var`、`/home` 等目录 | 有自己的 “虚拟文件系统”，默认看不到宿主机的文件 |
| 网络 | 有真实网卡和 IP | 有虚拟网卡，默认通过宿主机转发网络 |
| 生命周期 | 只要机器不关，就一直运行 | 容器销毁后，内部文件默认丢失 |

```
- name: imgvalidation
  hostPath:
    path: /etc/kubernetes/imgvalidation
    type: Directory
```

Add to `volumeMounts`:

```bash
    - name: imgvalidation
    # 两个 path 一样，是为了让宿主机和容器里的路径保持一致，方便运维和排查，不是 Kubernetes 要求的，只是一个最佳实践
      mountPath: /etc/kubernetes/imgvalidation
      readOnly: true
```

只要是 kube-apiserver 这种放在
/etc/kubernetes/manifests/ 下面的 静态 Pod（static Pod）
你只要改了 yaml 文件，它就会自动重启

改 manifests 里的 yaml → 自动重启 Pod，不用你管

## Validating and Mutating Admission Controllers

Mutating Admission Controllers 的典型作用：

- 不仅能校验资源是否合法，还能自动修改 / 补全资源配置（比如自动绑定默认存储类）
- `DefaultStorageClass` 是一个 Mutating Admission Controller（修改型），它会在 PVC 创建时自动补全存储类信息，简化用户操作

![image.png](Kubernetes/image%2080.png)

最后两个是动态准入控制的核心入口，让你可以**自定义准入逻辑**：

1. MutatingAdmissionWebhook（修改型准入 Webhook）
作用：在资源写入 etcd 之前，主动修改资源的配置
典型场景：
自动注入 Sidecar 容器（比如 Istio 代理、监控 Agent）
自动添加标签 / 注解
自动设置默认的资源限制（CPU / 内存）
自动补全存储类、ServiceAccount 等字段
执行时机：先于 Validating 阶段，先修改再校验
2. ValidatingAdmissionWebhook（校验型准入 Webhook）
作用：只做校验，不修改资源配置，决定请求是否通过
典型场景：
禁止使用 latest 标签的镜像
检查 Pod 是否以 root 运行
验证所有资源都必须包含指定标签
限制命名空间下的资源数量
执行时机：在 Mutating 之后，最终决定是否允许创建 / 更新资源

这是一个最小可用的 Webhook 服务模板，用来接收 Kubernetes 的准入请求，做自定义校验或修改，然后返回允许 / 拒绝的结果。它是实现 `MutatingAdmissionWebhook` / `ValidatingAdmissionWebhook` 的起点

![image.png](Kubernetes/image%2081.png)

![image.png](Kubernetes/image%2082.png)

- 左边是跑起来的服务
- 右边是告诉 Kubernetes：“我在这，要管 Pod 创建这件事”

kubectl -n webhook-demo create secret tls webhook-server-tls \
--cert="/root/keys/webhook-server-tls.crt" \
--key="/root/keys/webhook-server-tls.key"

kubectl exec <pod-name> -- whoami

kubectl exec <pod-name> -- id

--加空格, 是容器里的命令

## **API Versions/Deprecations**

kubectl api-resources

In Kubernetes versions : X.Y.Z

Where X stands for major, Y stands for minor and Z stands for patch version.

![image.png](Kubernetes/image%2083.png)

![image.png](Kubernetes/image%2084.png)

| 版本类型 | 命名示例 | 特点 | 生产建议 |
| --- | --- | --- | --- |
| **Alpha** | `v1alpha1`、`v2alpha2` | 实验性、默认禁用、随时可能删改、兼容性无保障Kubernetes | ❌ 严禁生产 |
| **Beta** | `v1beta1`、`v2beta3` | 功能基本稳定、默认启用、后续可能微调、尽量兼容Kubernetes | ⚠️ 仅测试环境 |
| **Stable** | `v1`、`v2` | 稳定、长期兼容、不会随意删改、生产首选Kubernetes | ✅ 推荐生产 |

| 规则编号 | 核心内容 | 通俗解读 | 保障目标 |  |
| --- | --- | --- | --- | --- |
| **Rule #1** | API 元素只能通过**提升 API 组版本号**来移除，同版本号内只能新增不能删除 | 同一个版本（如 `v1beta1`）里不能删东西，要删就必须发新版本（如 `v1beta2`） | 保证同一版本 API 的兼容性，避免用户同版本内功能突然失效 |  |
| **Rule #2** | 同一发行版中，API 对象必须能在不同版本间**无损往返转换**（round-trip），仅资源不存在时除外 | 用 `v1beta1` 创建的对象，转成 `v1` 再转回来，数据和语义必须完全一致 | 保障版本迁移时数据不丢失、不变形，平滑过渡 |  |
| **Rule #3** | 必须先发布**稳定性至少相当**的新版本，才能废弃旧版本 | 想废 `v1beta1`，得先有 `v1beta2` 或 `v1`；想废 `v1`，得先有 `v2`（GA 级） | 确保用户永远有稳定替代方案，不会无 API 可用 |  |
| **Rule #4a** | 废弃后支持时长：・GA：12 个月或 3 版本（取长）・Beta：9 个月或 3 版本（取长）・Alpha：0 版本 | 稳定版给最长迁移窗口，测试版次之，实验版无保障 | 按成熟度分级给用户充足缓冲时间 |  |
| **Rule #4b** | 必须先发布**同时兼容新旧版**的 K8s 版本，之后才能升级「首选版本」或「存储版本」 | 先出兼容版，再改存储 / 首选版，保证集群始终能双向兼容 | 避免版本迭代时集群出现读写断裂或业务中断 |  |

Kube Convert

`kubectl convert -f old-deployment.yaml --output-version apps/v1 -o yaml > new-deployment.yaml`

将 Kubernetes 清单文件在不同 API 版本之间转换

```bash
# # 安装 convert 插件
kubectl krew install convert
```

`vi /etc/kubernetes/manifests/kube-apiserver.yaml`

## Custom Resource Definitions (CRD)

Kubernetes 自定义资源（CR）+ Controller

![image.png](Kubernetes/image%2085.png)

how to achieve: 

![image.png](Kubernetes/image%2086.png)

![image.png](Kubernetes/image%2087.png)

```yaml
versions:
  - name: v1       # 版本号（比如 v1、v1beta1）
    served: true   # 是否对外提供这个版本的 API（true=可访问）
    storage: true  # 是否用这个版本存储到 etcd（**只能有一个版本设为 true**）
    schema:
      openAPIV3Schema: ... # 这个版本的字段校验规则（必填字段、类型等）
```

![image.png](Kubernetes/image%2088.png)

![image.png](Kubernetes/image%2089.png)

## Custom Controllers

[https://github.com/kubernetes/sample-controller](https://github.com/kubernetes/sample-controller)

![image.png](Kubernetes/image%2090.png)

在完成 `go build` 生成二进制文件后，接下来要把 Controller 打包成镜像、部署到 K8s 集群中

![image.png](Kubernetes/image%2091.png)

## Operator Framework

Operator 就是把复杂系统的运维经验写成 Kubernetes Controller，让集群自动完成部署、扩容、升级、恢复等生命周期管理。

![image.png](Kubernetes/image%2092.png)

- Operator Framework：是开发、打包、部署 Operator 的工具集（比如 Operator SDK），帮你快速把 CRD + Controller 整合成一个可分发的 Operator
- `kubectl create -f flight-operator.yaml`：
    - 把整个 Operator（CRD + Controller + RBAC 等）打包成一个 YAML 文件
    - 一条命令就能在集群里部署好整个「机票管理系统」

实际用 Operator 通常有两种情况：

1. 使用别人写好的 Operator（最常见）
2. 自己开发 Operator（偏进阶）

![image.png](Kubernetes/image%2093.png)

![image.png](Kubernetes/image%2094.png)

以前：

```
写 Deployment
写 Service
写 PVC
写 Secret
自己维护升级
```

用 Operator：

```
安装 Operator
↓

创建一个 CR（Custom Resource）

↓

自动创建数据库集群
```

|  | Helm | Operator |
| --- | --- | --- |
| 本质 | 包管理器 | 控制器（Controller） |
| 核心思想 | 模板生成 YAML | 持续监听并自动修正 |
| 工作方式 | 一次性执行 | 一直运行 |
| 安装 | `helm install` | 安装 Operator + 创建 CR |
| 升级 | `helm upgrade` | 改 spec 自动升级 |
| 故障恢复 | 通常不管 | 自动恢复 |
| 复杂运维 | 弱 | 强 |
| 类比 | apt / npm | 自动驾驶运维 |

```yaml
Operator（程序/逻辑）
↓
打包成 Docker Image
↓
运行成 Pod
↓
持续监听 Kubernetes
```

# Helm

![image.png](Kubernetes/image%2095.png)

这张图直观体现了 Helm 的价值：将分散的 Kubernetes 资源（Deployment、Service、PVC、Secret 等）封装成一个可复用的 “应用包”，让复杂应用的部署和管理变得简单高效，就像用包管理器安装软件一样

helm install wordpress ...
helm upgrade wordpress ...
helm rollback wordpress ...
helm uninstall wordpress ...

## Helm Install and Use

| 方式 | 优点 | 缺点 |
| --- | --- | --- |
| 纯 YAML | 直观、无依赖 | 重复代码多、多环境管理麻烦、无版本控制 |
| Helm Chart | 模板化、版本管理、多环境支持、一键部署 | 有学习成本 |

[https://helm.sh/docs/intro/install/#from-apt-debianubuntu](https://helm.sh/docs/intro/install/#from-apt-debianubuntu)

e.g:

```bash
sudo apt-get install curl gpg apt-transport-https --yes
curl -fsSL https://packages.buildkite.com/helm-linux/helm-debian/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/helm.gpg > /dev/null
echo "deb [signed-by=/usr/share/keyrings/helm.gpg] https://packages.buildkite.com/helm-linux/helm-debian/any/ any main" | sudo tee /etc/apt/sources.list.d/helm-stable-debian.list
sudo apt-get update
sudo apt-get install helm
```

`helm --help`

`helm --debug --help`

`helm version`

最简 Helm 结构，用来部署 **2 个 Deployment:**

我直接给你一套**能复制粘贴就能用**的最简 Helm 结构，用来部署 **2 个 Deployment**，你完全不用改别的，直接跑就行。

---

**1. 先建一个 Chart 文件夹**

执行这条命令：

```bash
helm create my-two-deploys
```

会生成一个目录：

```
my-two-deploys/
  Chart.yaml
  values.yaml
  templates/
    deployment.yaml  # 自带的，我们不用
    service.yaml      # 自带的，我们不用
    ...其他
```

---

**2. 清空 templates，只放我们的 2 个 Deployment**

进入 `templates` 文件夹，**删掉里面所有文件**，然后新建两个文件：

① templates/deploy-a.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-a
spec:
  replicas: {{ .Values.deployA.replicas }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-a
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-a
    spec:
      containers:
      - name: app-a
        image: {{ .Values.deployA.image }}
        ports:
        - containerPort: 80
```

② templates/deploy-b.yaml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}-b
spec:
  replicas: {{ .Values.deployB.replicas }}
  selector:
    matchLabels:
      app: {{ .Release.Name }}-b
  template:
    metadata:
      labels:
        app: {{ .Release.Name }}-b
    spec:
      containers:
      - name: app-b
        image: {{ .Values.deployB.image }}
        ports:
        - containerPort: 80
```

---

**3. 填写 values.yaml**

打开根目录的 `values.yaml`，**全部删掉**，换成下面内容：

```yaml
# 第一个 Deployment
deployA:
  replicas: 2
  image: nginx:alpine

# 第二个 Deployment
deployB:
  replicas: 1
  image: httpd:alpine
```

---

**4. 部署（一条命令搞定两个 Deployment）**

回到 Chart 所在目录，执行：

```bash
helm install my-app ./my-two-deploys
```

---

**5. 查看结果**

```bash
helm list

kubectl get deploy
```

你会看到两个 deploy：

- `my-app-a`
- `my-app-b`

---

**6. 常用操作**

修改配置后升级

`helm upgrade my-app ./my-two-deploys`

回滚

`helm rollback my-app 1`

卸载（两个 Deployment 一起删）

`helm uninstall my-app`

---

- 以前：2 个 YAML 手动 `kubectl apply -f`
- 现在：2 个模板 + 1 个配置文件，一条命令部署/升级/删除

## Helm concept

Chart 就是把一堆 Kubernetes YAML 打包成一个 “安装包”，方便分发、重复部署、版本管理

![image.png](Kubernetes/image%2096.png)

| 命令 | 作用 |
| --- | --- |
| `helm search hub wordpress` | 在 Helm Hub（公共 Chart 中心）搜索所有名为 `wordpress` 的 Chart |
| `helm repo add bitnami <URL>` | 添加一个名为 `bitnami` 的 Chart 仓库到本地配置 |
| `helm search repo wordpress` | 在已添加的本地仓库中搜索 `wordpress` Chart |
| `helm repo list` | 列出当前已添加的所有 Chart 仓库 |

![image.png](Kubernetes/image%2097.png)

`helm install [release-name] [chart-name]`

helm install bravo bitnami/drupal

| 命令 | 作用 |
| --- | --- |
| `helm list` | 列出当前集群中所有已部署的 Helm Release（包含名称、命名空间、版本、状态等信息） |
| `helm uninstall my-release` | 卸载名为 `my-release` 的 Release，删除其所有相关 Kubernetes 资源 |
| `helm pull --untar  bitnami/apache --version 10.1.1` | 从 `bitnami` 仓库拉取 `apache` Chart 到本地，并自动解压为文件夹 |
| `ls wordpress` | 查看解压后的 `wordpress` Chart 目录结构 |
| `helm install release-4 ./wordpress` | 从本地`./wordpress` Chart 目录部署一个名为 `release-4` 的新 Release |
- `helm pull --untar`：可以把远程 Chart 下载到本地，方便你查看、修改模板或配置后再部署
- `helm install ./wordpress`：支持从本地目录安装 Chart，适合自定义修改后的部署场景

`helm search repo joomla` and look at the `APP VERSION` column