## **1. 项目整体背景与架构**

### **1.1 项目目标**

你负责维护企业数据平台的 Ingress Proxy Infrastructure。平台内部有多个服务，例如数据平台 Web UI、Dataproc/YARN 相关服务，需要通过统一入口让外部用户或调用方访问。

核心要求：

- 不直接暴露内部服务。
- 通过统一入口控制外部访问。
- 根据域名和 URL Path 将请求转发到不同内部服务。
- 正确处理客户端 IP、HTTPS 请求头和内部 DNS。
- 支持不同环境的配置。
- 支持标准化 VM 部署和滚动更新。
- 适配 Dataproc/YARN 的特殊网络需求。

### **1.2 架构升级：从双层 VM 到 GCP HTTPS LB**

**原始架构**

External Client

**Ingress Forward VM**

IP Whitelist / Forwarding

**Ingress Proxy VM**

NGINX Reverse Proxy / Routing

Internal Platform Services

入口访问控制和反向代理分别由两层 VM 承担，需要维护两层基础设施。

**升级后的架构**

External Client

Cloud DNS

**GCP HTTPS Load Balancer**

Cloud Armor Security Policy

**NGINX Proxy MIG**

3 NGINX Proxy VMs

Internal Platform Services

将入口安全控制迁移到 Cloud Armor，移除独立的 Ingress Forward VM，保留 NGINX 处理应用层代理和路由。

| 对比     | 原架构                        | 升级后                         |
| ------ | -------------------------- | --------------------------- |
| 入口访问控制 | Forward VM 上的 IP whitelist | Cloud Armor Security Policy |
| 流量入口   | 两层 VM 转发                   | GCP HTTPS Load Balancer     |
| 应用代理   | NGINX Proxy VM             | NGINX Proxy MIG             |
| 运维     | 维护 Forward 和 Proxy         | 移除 Forward VM               |
| 性能路径   | 多一层 VM 转发                  | 减少一层 VM 转发                  |

**升级的核心价值：**

- Security：将入口 IP 访问控制迁移到 Cloud Armor。
    
- Simplification：移除额外 Forward VM，减少基础设施维护。
    
- Performance：减少一层 VM 转发路径，改善访问和测试体验。
    

注意：减少了一层转发路径，用户测试体验有所改善。

### **1.3 完整请求链路**

```

External Client
      |
      | 1. DNS lookup
      v
Cloud DNS
      |
      | 2. Resolve ingress domain to LB IP
      v
GCP HTTPS Load Balancer
      |
      | 3. Cloud Armor security evaluation
      v
Forwarding Rule
      |
      v
Target HTTPS Proxy
      |
      v
URL Map
      |
      v
Backend Service
      |
      | 4. Backend traffic distribution
      v
Managed Instance Group
      |
      v
NGINX Proxy VM
      |
      | 5. Real IP restoration
      | 6. Host / Path routing
      | 7. Internal DNS resolution
      v
Internal Backend Services
```

这里要注意：Cloud Armor 是绑定在支持 Cloud Armor 的 Backend Service 上的安全策略，不是简单地作为一个独立网络跳点插在 Forwarding Rule 和 Target HTTPS Proxy 之间。上面的步骤表示请求经过 LB 时进行安全策略评估，而不是资源调用关系。

## **2. GCP Cloud Armor**

### **面试题：Cloud Armor 如何与 HTTPS Load Balancer 集成？Security Policy 如何关联 Backend Service？**

**核心答案：**

Cloud Armor 是 GCP 提供的边缘安全防护服务，可以在请求到达后端服务之前，根据 Security Policy 对流量进行检查和过滤。

它可以提供：

- IP allowlist / denylist
    
- 地理位置访问控制
    
- Layer 7 WAF 规则
    
- SQL injection / XSS 等攻击防护规则
    
- Rate limiting
    
- DDoS 防护相关能力

在你的项目中，主要目的是把原来 Forward VM 上的入口 IP whitelist 迁移到 Cloud Armor。

### **2.1 Cloud Armor 与 HTTPS LB 的关系**

[3 Google Cloud Armor features to protect your websites and applications | Google Cloud Blog](https://images.openai.com/static-rsc-4/DFJmBEOTGKQkis1aqPPtKKMioX_K2RfWIeg-QqSLSRqXUB_anPmR4dqpAQQ98wQa78snlzQq-H6Xfc9i6llvfEdXLQzkteMolNUDGO6TfNuyych1sD52-NLTzvDoaq008QRLsSRHw5PKO2ccgwl_ioRm7gCpImvtwo8XK_3_31w?purpose=inline)

[cloud.google.com](https://cloud.google.com/blog/products/identity-security/google-cloud-armor-features-to-protect-your-websites-and-applications?utm_source=chatgpt.com)

资源关系：

```
External Client
      |
      v
External HTTPS Load Balancer
      |
      v
URL Map
      |
      v
Backend Service <---- Cloud Armor Security Policy
      |
      v
MIG
```

重点：

- HTTPS Load Balancer 负责接收 HTTPS 流量和选择后端。
    
- URL Map 根据 Host 和 Path 等规则决定使用哪个 Backend Service。
    
- Backend Service 指向后端实例组。
    
- Cloud Armor Security Policy 关联 Backend Service，对到达该后端的请求执行安全检查。

### **2.2 Security Policy 如何关联 Backend Service？**

概念上可以理解为：

```
Security Policy
      |
      | attach
      v
Backend Service
      |
      v
MIG
```

例如使用 gcloud：

```
gcloud compute backend-services update BACKEND_SERVICE_NAME \
  --global \
  --security-policy=SECURITY_POLICY_NAME
```

移除策略：

```
gcloud compute backend-services update BACKEND_SERVICE_NAME \
  --global \
  --no-security-policy
```

这里的 `--global` 适用于 global backend service。Regional LB 对应资源需要使用 regional 参数和相应命令。

### **2.3 面试时要讲清楚的迁移逻辑**

原来：

```
Client
  |
  v
Forward VM
  |
  | NGINX allow / deny
  v
Proxy VM
```

升级后：

```
Client
  |
  v
HTTPS Load Balancer
  |
  | Cloud Armor Security Policy
  v
NGINX Proxy MIG
```

迁移后，Cloud Armor 承担入口安全控制，NGINX 仍然负责内部应用路由。

**容易被追问：Cloud Armor 和 NGINX 的 allow/deny 是否重复？**

不一定。它们可以在不同层承担不同职责：

- Cloud Armor：入口边缘安全策略。
    
- NGINX：应用代理层的访问控制和服务路由。


如果入口 IP 控制已经完全迁移到 Cloud Armor，NGINX 是否继续保留对应 whitelist，需要根据实际安全设计决定。不要假设两层一定使用完全相同的规则。

## **3. GCP Load Balancer**

### **面试题：Forwarding Rule、Target HTTPS Proxy、URL Map、Backend Service 分别做什么？**

这是 GCP HTTPS Load Balancer 最重要的资源链路。

```

Client
  |
  v
Forwarding Rule
  |
  v
Target HTTPS Proxy
  |
  v
URL Map
  |
  v
Backend Service
  |
  v
MIG
```

### **3.1 四个核心组件**

|组件|职责|可以理解成|
|---|---|---|
|Forwarding Rule|接收指定 IP、Port、协议的流量|入口门牌|
|Target HTTPS Proxy|处理 HTTPS 连接，关联 TLS Certificate 和 URL Map|HTTPS 接入层|
|URL Map|根据 Host、Path 选择后端服务|路由规则|
|Backend Service|定义后端、健康检查、负载均衡等行为|后端服务配置|

**① Forwarding Rule**

负责监听入口 IP 和端口，例如：

- External IP
    
- TCP
    
- Port 443
    
- 指向 Target HTTPS Proxy
    

它告诉 GCP：进入这个 IP 和端口的流量应该交给哪个 Target Proxy。

**② Target HTTPS Proxy**

负责 HTTPS 层面的代理配置。

主要关联：

- SSL Certificate
    
- URL Map

可以把它理解成 HTTPS 接入点，负责 TLS 相关配置并将请求交给 URL Map。

**③ URL Map**

负责根据请求内容选择后端。

例如：

```
https://data.example.com/login/
    -> Login Backend Service

https://data.example.com/yarn/
    -> YARN Backend Service

https://data.example.com/dataproc/
    -> Dataproc Backend Service
```

这里的 URL Map 是 GCP Load Balancer 层的路由规则，不等于 NGINX 的 `location`。

**④ Backend Service**

描述后端服务的配置，包括：

- Backend Instance Group / NEG
- Health Check
- Load Balancing Policy
- Session Affinity 等
- 可关联 Cloud Armor Security Policy

你的项目中 Backend Service 指向 NGINX 所在的 MIG。

### **3.2 面试追问：GCP LB 和 NGINX 都可以做路由，为什么两层都需要？**

GCP LB 负责入口流量分发和基础路由；NGINX 负责进入代理层后的应用级转发。

例如：

```
Client
  |
  v
GCP HTTPS LB
  |
  | Select NGINX backend
  v
NGINX
  |
  | /login/  -> Login Service
  | /yarn/   -> YARN Service
  | /api/    -> API Service
  v
Internal Services
```

如果 LB 只需要把所有请求转发给同一个 NGINX MIG，那么复杂的内部服务路由可以留在 NGINX。

但如果系统有多个独立后端，GCP URL Map 也可以直接进行 Host/Path 路由。

## **4. NGINX Reverse Proxy**

### **面试题：为什么还需要 NGINX？Cloud Armor 能否替代 NGINX？**

**不能。两者解决的是不同问题。**

| 能力                | Cloud Armor | NGINX       |
| ----------------- | ----------- | ----------- |
| IP 访问控制           | 是           | 是           |
| WAF 安全规则          | 是           | 需要额外模块或应用逻辑 |
| Rate limiting     | 是           | 是           |
| HTTP Host/Path 路由 | 不负责应用内部代理逻辑 | 是           |
| Reverse Proxy     | 否           | 是           |
| 内部 DNS 解析         | 否           | 可以          |
| 请求头修改和传递          | 不是主要用途      | 是           |
| `proxy_pass`      | 否           | 是           |
| `proxy_bind`      | 否           | 是           |
|                   |             |             |
|                   |             |             |

Cloud Armor 是安全防护层，不是通用 Reverse Proxy。

你的项目中保留 NGINX 的主要原因是：

1. 需要将请求转发到不同内部服务。
2. 需要根据 Host 和 URL Path 匹配服务。
3. 需要解析内部 Private DNS。
4. 需要控制请求头和代理行为。
5. 需要处理 Dataproc/YARN 特殊的网络路径和 URL 兼容问题。

### **4.1 NGINX 配置核心结构**

```
server {
    listen 443 ssl;

    server_name ${DNS_NAME};

    include whitelist-${ACCESS_LIST_ENV}.conf;

    client_max_body_size 10m;

    location ~ ^/login/ {
        proxy_pass https://${UPSTREAM_SERVICE};

        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Port $server_port;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;

        proxy_bind ${NIC_IP};
    }
}
```

### **4.2 每个配置的作用**

|配置|作用|
|---|---|
|`server`|定义一个虚拟服务器|
|`listen`|监听端口|
|`server_name`|匹配请求 Host|
|`include`|引入其他配置文件|
|`allow` / `deny`|IP 访问控制|
|`location`|根据 URL Path 匹配请求|
|`proxy_pass`|将请求转发到上游|
|`proxy_set_header`|设置转发给上游的 HTTP Header|
|`proxy_bind`|指定上游连接的本地源 IP|
|`client_max_body_size`|限制客户端请求 Body 大小|

### **4.3 IP Whitelist**

例如：

```
allow 128.161.xxx.xxx;
allow 10.10.0.0/16;

deny all;
```

执行逻辑：

- 匹配允许的 IP：允许访问。
    
- 不匹配任何允许规则：最终由 `deny all` 拒绝。
    

项目中还使用了环境变量选择 whitelist 文件：

```
include whitelist-${ACCESS_LIST_ENV}.conf;
```

这样不同环境可以使用不同的 IP 白名单配置，而不需要维护完全不同的 NGINX 基础模板。

### **4.4 Host-Based 与 Path-Based Routing**

**Host-Based Routing**

```
server {
    server_name data.example.com;
}
```

根据请求的 Host Header 匹配对应 server。

**Path-Based Routing**

```
location /login/ {
    proxy_pass https://login.internal;
}

location /yarn/ {
    proxy_pass https://yarn.internal;
}
```

根据 URL Path 将请求转发给不同的内部服务。

面试中要注意：`proxy_pass` 是否带 URI 部分，会影响转发到上游时 URI 的处理方式。不要简单地认为它总是原样保留路径。

## **5. Real IP：如何从 X-Forwarded-For 还原真实客户端 IP？**

这是你的项目中一个很重要的面试知识点，因为 NGINX 前面还有 GCP Load Balancer。

### **5.1 为什么需要 Real IP？**

假设客户端真实 IP 是：

```
203.0.113.10
```

请求经过 GCP Load Balancer 到达 NGINX。

NGINX 看到的 TCP 连接对端可能是 LB 的 IP，而不是客户端 IP。

```
Client
203.0.113.10
    |
    v
GCP Load Balancer
10.0.0.5
    |
    v
NGINX
```

如果直接使用：

```
allow 203.0.113.10;
deny all;
```

但 NGINX 的 `$remote_addr` 实际是 LB IP，那么访问控制就可能无法按真实客户端 IP 工作。

### **5.2 X-Forwarded-For 的作用**

LB 会通过 HTTP Header 传递客户端来源 IP：

```
X-Forwarded-For: 203.0.113.10
```

NGINX Real IP Module 可以根据可信代理的 Header 还原客户端 IP。

示例：

```
set_real_ip_from 10.0.0.0/24;
real_ip_header X-Forwarded-For;
real_ip_recursive on;
```

说明：

| 配置                  | 应该设置什么            | 含义                           |
| ------------------- | ----------------- | ---------------------------- |
| `set_real_ip_from`  | LB 的可信来源 IP/CIDR  | 告诉 NGINX 哪些代理可信（LB ip）       |
| `real_ip_header`    | `X-Forwarded-For` | 告诉 NGINX 从哪个 Header 获取客户端 IP |
| `real_ip_recursive` | `on` 或 `off`      | 控制代理链递归解析方式                  |


之后：

```
$remote_addr
```

会变成 Real IP 模块处理后的客户端地址。

### **5.3 为什么不能信任所有 IP？**

错误示例：

```
set_real_ip_from 0.0.0.0/0;
```

这相当于信任所有来源都可以提供可信的转发头。

攻击者可能直接发送：

```
X-Forwarded-For: 128.161.xxx.xxx
```

伪造自己是白名单 IP。

因此应该：

1. 只信任 GCP Load Balancer 或可信代理的来源网段。
    
2. 确保后端不能被不可信来源绕过 LB 直接访问。
    
3. 确保代理链和 Header 的处理方式是明确的。
    
4. 再使用恢复后的客户端 IP 进行 NGINX whitelist 判断。
    

### **5.4** `X-Forwarded-For` **和** `$proxy_add_x_forwarded_for`

```
proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
```

这个变量的作用是：

- 如果请求已有 `X-Forwarded-For`，在后面追加当前连接的客户端地址。
    
- 如果没有，则使用当前客户端地址创建 Header。
    

例如：

```
原始 X-Forwarded-For:
203.0.113.10

经过 NGINX 后:
203.0.113.10, 10.0.0.5
```

注意：Header 中可能有多个 IP，不能随意取第一个或最后一个就认定为真实客户端。必须根据可信代理链确定信任边界。

**面试回答总结：**

> Since NGINX sits behind a GCP Load Balancer, the TCP peer address seen by NGINX may be the load balancer rather than the original client. I used the Real IP module to restore the client IP from the X-Forwarded-For header. I configured set_real_ip_from to trust only the load balancer's source IP ranges, so that the restored address could be used for IP-based access control without blindly trusting client-supplied headers.

## **6. DNS：客户端 DNS 与 NGINX 内部 DNS Resolver 有什么区别？**

这是项目里很容易讲混的地方。

**一句话：客户端 DNS 解决“用户访问哪个入口”；NGINX 内部 DNS 解决“代理应该连接哪个后端”。**

### **6.1 两个 DNS 的位置**

```
External Client
      |
      | DNS lookup: ingress.example.com
      v
Cloud DNS
      |
      | Returns Load Balancer IP
      v
GCP HTTPS Load Balancer
      |
      v
NGINX Proxy
      |
      | DNS lookup: service.hsbc.private
      v
Internal DNS Resolver
      |
      | Returns Internal Service IP
      v
Internal Backend Service
```

### **6.2 客户端 DNS**

例如：

```
ingress.example.com
       |
       v
34.x.x.x
```

它的作用是让外部用户知道应该连接哪个入口 IP。

通常由 Cloud DNS 管理 DNS Record。

例如：

```
A Record:
ingress.example.com -> Load Balancer IP
```

### **6.3 NGINX 内部 DNS Resolver**

NGINX 需要访问内部服务，例如：

```
yarn.hsbc.private
dataproc.hsbc.private
```

这些域名只能通过企业内部 DNS Resolver 解析。

你的项目中使用内部 DNS forwarding IP，例如笔记中的：

```
192.168.16.60
```

它负责解析内部 Private DNS。

NGINX 配置示意：

```
resolver 192.168.16.60 valid=30s;
```

具体是否需要 `resolver` 指令取决于 NGINX 配置方式。例如使用变量形式的 `proxy_pass` 时，NGINX 需要配置 resolver 来解析动态 upstream 域名。

### **6.4 为什么不直接写死 IP？**

例如：

```
proxy_pass https://10.10.1.20;
```

问题：

- 服务 IP 可能改变。
- VM 重建可能导致 IP 变化。
- 不同环境的 IP 不一样。
- 维护多个环境的配置比较麻烦。

使用 Private DNS：

```
proxy_pass https://yarn.hsbc.private;
```

可以通过内部 DNS 管理服务地址。

**面试回答总结：**

> Client-side DNS resolves the public ingress hostname to the external HTTPS Load Balancer IP. NGINX's internal DNS resolver is used later, when NGINX needs to resolve private upstream service names to internal IP addresses. The first DNS lookup gets traffic into the platform; the second enables the proxy to reach internal services.

## **7. MIG：如何使用 Packer Image 做 Rolling Update？**

这个问题要把 Packer、Ansible、systemd、MIG 串起来讲。

### **7.1 先理解每个工具负责什么**

|工具|负责什么|
|---|---|
|Ansible|安装 NGINX、配置系统、安装依赖|
|Packer|将配置好的 VM 构建成标准 Image|
|systemd|VM 启动时执行初始化逻辑|
|`envsubst`|根据环境变量渲染 NGINX 配置模板|
|MIG|管理一组 VM 实例和自动化替换|
|Rolling Update|分批用新 Image 替换旧实例|

### **7.2 完整部署流程**

```

Ansible
   |
   | Install NGINX / Dependencies
   v
Packer
   |
   | Build Standard VM Image
   v
GCP Image
   |
   | Update Instance Template
   v
MIG
   |
   | Rolling Update
   v
New VM Instances
   |
   v
systemd Pre-start
   |
   | Retrieve Environment Config / Certificates
   v
envsubst
   |
   | Render nginx.conf
   v
nginx -t
   |
   v
Start NGINX
   |
   v
Health Check
   |
   v
Receive Traffic
```

### **7.3 Packer Image 是什么？**

Packer 是一个 Image Builder。

例如：

- 安装 NGINX。
- 安装必要的 Linux packages。
- 创建系统用户和目录
- 安装初始化脚本。
- 放置 NGINX template。
- 配置 systemd service。

最后生成一个标准化的 GCP Compute Engine Image。

好处是每台 VM 都基于同一个 Image 创建，避免人工逐台安装和修改造成配置漂移。

### **7.4 为什么要通过 MIG Rolling Update？**

假设 MIG 里面有 3 台 NGINX VM：

```
Old Version:
VM-1  VM-2  VM-3
```

需要发布新版本：

```
New Version:
VM-1' VM-2' VM-3'
```

Rolling Update 的基本思想是：

1. 更新 MIG 使用的 Instance Template。
2. 指定新的 Packer Image。
3. MIG 按配置逐步替换实例。
4. 新实例启动并完成初始化。
5. 健康检查通过后，逐步替换剩余实例。

这样可以避免一次性删除所有旧实例导致服务完全不可用。

### **7.5 需要理解的部署策略**

- **Max Surge**：更新过程中允许额外创建多少新实例。
    
- **Max Unavailable**：更新过程中允许多少实例暂时不可用。
    
- **Minimal Action**：尽可能减少更新所需的实例操作。
    
- **Replacement Method**：决定如何替换实例。


对于生产环境，需要结合健康检查、后端容量和更新策略配置，不能简单认为任何 Rolling Update 都能保证零停机。

**面试回答总结：**

> We used Ansible to provision NGINX and its system dependencies, and Packer to build a standardized VM image. When a new version was released, we updated the MIG's instance template to reference the new image and performed a rolling update. New instances initialized their environment-specific configuration through systemd before starting NGINX, and health checks helped ensure that the instances were ready to receive traffic before the rollout proceeded.

## **8. Linux Networking：多网卡环境如何选择源 IP 和路由？**

这是你 Dataproc/YARN 项目里最有技术深度的部分。

### **8.1 为什么会有多张网卡？**

一台 VM 可能有多个 Network Interface：

```
                 Linux VM
                    |
          +---------+---------+
          |                   |
          v                   v
        NIC 1               NIC 2
        IP A                IP B
          |                   |
          v                   v
      Network A           Network B
          |                   |
          v                   v
   Internal Services     Proxy Network
```

不同网卡可能连接不同 VPC Subnet 或网络路径。

因此，VM 发出请求时，必须确保：

- 请求从正确的源 IP 发出。
- 请求通过正确的网关和网卡。
- 返回流量能够正确回到源地址。

### **8.2 两个关键控制层：Source IP 和 Route**

**第一层：NGINX** `proxy_bind`

```
proxy_bind ${NIC_IP};
```

指定 NGINX 创建上游 TCP 连接时绑定的本地源 IP。

例如：

```
NGINX
  |
  | proxy_bind 10.10.1.5
  v
Backend Service
```

上游连接使用 `10.10.1.5` 作为本地源 IP。

**第二层：Linux** `ip route`

```
ip route replace 199.36.153.4/30 \
    via "${ipGateway}" \
    dev "${device}"
```

它指定目标网络：

```
199.36.153.4/30
```

通过：

- 指定的 Gateway
    
- 指定的 Network Interface
    

进行访问。

### **8.3 两者有什么区别？**

|比较|`proxy_bind`|`ip route`|
|---|---|---|
|所属层|NGINX 应用层|Linux 网络层|
|控制内容|上游连接的源 IP|数据包发送路径|
|主要作用|选择本地 IP|选择 Gateway / NIC|
|是否能独立解决所有问题|不能|不能|

举个例子：

```
NGINX
  |
  | Source IP = 10.10.1.5
  |
  v
Linux Routing Table
  |
  | Destination = 199.36.153.4/30
  | Gateway = 10.10.1.1
  | Device = eth1
  v
eth1
  |
  v
Backend Network
```

即使 NGINX 绑定了正确源 IP，如果 Linux 路由表把流量送到错误的 NIC，也可能连接失败。

反过来，即使路由选择正确，如果源 IP 不符合目标网络的访问限制，也可能失败。

### **8.4 如何动态识别网卡？**

你笔记中的脚本：

```
local device=$(ip -o -4 addr list \
    | awk '{print $2, $4}' \
    | grep "${netProxy}" \
    | awk '{print $1}')
```

它的逻辑：

1. `ip -o -4 addr list`：列出 IPv4 地址和对应网卡。
    
2. `awk '{print $2, $4}'`：提取网卡名称和 IP/CIDR。
    
3. `grep "${netProxy}"`：匹配目标 IP 或网络参数。
    
4. `awk '{print $1}'`：提取网卡名称。
    

之后：

```
ip route replace 199.36.153.4/30 \
    via "${ipGateway}" \
    dev "${device}"
```

为指定目标网络更新路由。

实际生产脚本还应该处理匹配不到网卡、匹配到多个网卡、Gateway 不可达等情况，避免静默使用错误的设备。

### **8.5 面试官可能继续追问：如何检查路由？**

常用命令：

```
ip addr
```

查看网卡及其 IP。

```
ip route
```

查看路由表。

```
ip route get 199.36.153.4
```

查看到某个目标 IP 时，Linux 实际选择的路由、源 IP 和设备。

```
ip rule
```

查看 Policy Routing 规则。

```
ip route show table all
```

查看所有路由表。

```
ss -tnp
```

查看 TCP 连接。

```
tcpdump -i eth1 host 199.36.153.4
```

检查指定网卡上的网络流量。

### **8.6 面试回答总结**

> Some Dataproc/YARN workloads ran in environments with multiple network interfaces. The default routing configuration did not always select the network path required by the backend service. I worked on dynamically identifying the appropriate NIC and configuring destination-specific routes with Linux `ip route`. At the NGINX layer, I used `proxy_bind` to control the source IP of upstream connections. These two configurations addressed different parts of the networking problem: source address selection and packet routing.

## **9. systemd：为什么使用 Pre-start，而不是直接在 NGINX 配置文件里写环境变量？**

这是自动化部署设计中很重要的一点。

### **9.1 核心问题：NGINX 不会自动读取 Shell 环境变量**

假设你有一个 NGINX 模板：

```
server {
    server_name ${DNS_NAME};

    location / {
        proxy_pass https://${UPSTREAM_SERVICE};
    }
}
```

你可能希望 VM 在不同环境启动时自动使用不同的：

- DNS Name
    
- Upstream Service
    
- DNS Forwarding IP
    
- Access List Environment
    
- NIC IP
    
- Certificate
    

但 NGINX 并不会像 Shell 一样自动展开这些 `${VARIABLE}`。

例如，不能简单地认为：

```
server_name ${DNS_NAME};
```

NGINX 启动时就会自动从系统环境变量中读取 `DNS_NAME`。

因此，你需要在 NGINX 启动之前完成配置渲染。

### **9.2 你的项目采用的方案**

使用 systemd 的启动前逻辑执行初始化操作：

```
VM Boot
   |
   v
systemd
   |
   v
ExecStartPre
   |
   +--> Retrieve Environment Configuration
   |
   +--> Retrieve Certificates
   |
   +--> Load Environment Variables
   |
   +--> envsubst
   |
   +--> Generate nginx.conf
   |
   +--> nginx -t
   |
   v
ExecStart
   |
   v
Start NGINX
```

### **9.3** `envsubst` **的作用**

例如：

```shell
envsubst '$DNS_NAME $EGRESS_PROXY_IP $TARGET_PROJECT $DNS_FORWARDING_IP $ACCESS_LIST_ENV' \
  < /etc/nginx/nginx.template \
  > /etc/nginx/nginx.conf
```

它会把模板中的环境变量替换成实际值。

假设环境变量：

```shell
DNS_NAME=dev.example.com
ACCESS_LIST_ENV=dev
DNS_FORWARDING_IP=192.168.16.60
```

模板：

```
server_name ${DNS_NAME};

include whitelist-${ACCESS_LIST_ENV}.conf;
```

渲染后：

```
server_name dev.example.com;

include whitelist-dev.conf;
```

这就是 **Configuration Templating**。

### **9.4 为什么不直接把环境变量写在 NGINX 配置文件中？**

主要有三个原因。

**原因一：NGINX 配置本身不支持通用 Shell 环境变量展开**

NGINX 有自己的配置语法和变量系统，例如：

```
$host
$remote_addr
$scheme
```

这些是 NGINX 自己定义的变量，不等同于 Linux Shell 环境变量。

**原因二：同一个 Image 需要部署到不同环境**

例如：

|参数|DEV|PROD|
|---|---|---|
|DNS_NAME|dev.example.com|prod.example.com|
|ACCESS_LIST_ENV|dev|prod|
|DNS_FORWARDING_IP|Dev DNS|Prod DNS|
|Certificate|Dev Cert|Prod Cert|

如果把环境配置硬编码在 Image 里面，每个环境都可能需要构建不同的 Image。

使用模板渲染后：

- Image 保持一致。
    
- 环境参数在启动时获取。
    
- 同一个 Image 可以部署到不同环境。
    

**原因三：环境配置和基础镜像分离**

Packer Image 负责提供通用运行环境：

- NGINX
- Linux packages
- Scripts
- systemd service
- Configuration templates

VM 启动时再注入：

- Environment variables
- Certificates
- Whitelist selection
- DNS configuration
- Network parameters

这就是将 **Build-time Configuration** 和 **Runtime Configuration** 分离。

### **9.5 systemd Pre-start 的实际写法**

概念示例：

```serivce
[Unit]
Description=NGINX Reverse Proxy
After=network-online.target
Wants=network-online.target

[Service]
Type=forking

ExecStartPre=/usr/local/bin/prepare-nginx-config.sh
ExecStartPre=/usr/sbin/nginx -t

ExecStart=/usr/sbin/nginx
ExecReload=/usr/sbin/nginx -s reload
ExecStop=/usr/sbin/nginx -s quit

[Install]
WantedBy=multi-user.target
```

其中：

```
ExecStartPre=/usr/local/bin/prepare-nginx-config.sh
```

负责：

1. 获取环境参数。
2. 获取证书。
3. 渲染 NGINX 配置。
4. 准备依赖文件。

然后：

```
ExecStartPre=/usr/sbin/nginx -t
```

检查配置语法。

只有前置命令成功后，systemd 才会继续执行 `ExecStart`。

注意：上面是帮助理解的示意配置，不代表你当时的 service 文件一定使用了这些完全相同的参数。实际服务类型也要与 NGINX 的运行方式匹配。

### **9.6 如果 Pre-start 失败会怎样？**

假设：

- 环境变量没有获取成功。
    
- Certificate 下载失败。
    
- 模板渲染失败。
    
- NGINX 配置语法错误。
    

那么 `ExecStartPre` 失败后，NGINX 不会正常启动。

这能避免实例使用不完整或错误的配置接收流量。

**面试回答总结：**

> We used systemd pre-start initialization because NGINX does not automatically expand arbitrary Linux environment variables in its configuration files. The same Packer image needed to support multiple environments with different DNS names, certificates, whitelist configurations and network parameters. Before starting NGINX, the initialization script retrieved the required runtime configuration, used envsubst to render the template, and validated the generated configuration. This separated the reusable VM image from environment-specific settings.

## **10. Dataproc/YARN：URL Rewriting 与内部服务兼容性**

这部分是你项目中除了多网卡以外，另一个值得准备的高级技术点。

### **10.1 为什么会出现 URL 兼容性问题？**

假设用户通过统一入口访问：

```
https://ingress.example.com/yarn/
```

但 YARN 服务内部生成的页面或响应中，可能包含内部地址：

```
http://yarn-node.internal:8088/
```

浏览器收到响应后，如果页面直接使用内部地址，就可能出现：

- 浏览器无法解析内部域名。
    
- 浏览器无法直接访问内部网络。
    
- 用户跳转到了错误的 Host。
    
- HTTPS 页面跳转到 HTTP，产生 Mixed Content 问题。
    
- 页面中的静态资源请求无法通过统一入口。
    

### **10.2 NGINX 可能需要做什么？**

需要根据实际应用的 URL 生成方式调整代理配置，例如：

- 保留正确的 Host Header。
    
- 传递 `X-Forwarded-Proto`。
    
- 配置应用的 external/base URL。
    
- 必要时对响应中的 URL 做重写。
    
- 配置正确的 Path Prefix 和 URI 转发行为。
    

NGINX 有一些相关指令：

```
proxy_set_header Host $host;
proxy_set_header X-Forwarded-Proto $scheme;

proxy_redirect http://yarn-node.internal:8088/ \
               https://ingress.example.com/yarn/;
```

这里的 `proxy_redirect` 是一个示意例子，用于说明如何调整上游响应中的重定向地址。它不是对所有 HTML 页面内容进行通用替换的功能。

如果问题出在 HTML、JavaScript 或其他响应 Body 中的绝对 URL，可能还需要应用自身的 external URL 配置，或者其他专门的内容改写方案。

### **10.3 面试时怎么讲？**

> Some Dataproc/YARN applications generated internal service URLs in their responses. When users accessed these applications through the centralized ingress endpoint, those internal URLs were not necessarily reachable from the client network. I worked on the NGINX proxy configuration and URL rewriting to make the external ingress URL compatible with the internal service endpoints, while preserving the required request headers and network connectivity.

这里不要把 `proxy_redirect` 说成你一定使用过的具体实现，除非你确认实际配置就是这样。你的笔记只明确支持“实现 URL content rewriting 和 proxy configuration adjustments”。

## **11. 项目整体自动化：把所有组件串起来**

你可以用下面这张图来复习整个项目，而不是孤立记忆每个技术名词。

- **Ansible：** 自动配置 VM。
    
- **Packer：** 生成标准镜像。
    
- **MIG：** 管理和替换 VM。
    
- **systemd：** 处理 VM 启动初始化。
    
- **envsubst：** 注入环境配置。
    
- **NGINX：** 提供反向代理服务。
    
- **Health Check：** 确认实例是否可以接收流量。
    

## **12. 面试复习问题清单**

下面是建议你练习到能够脱离笔记回答的题目。

**面试题自测**

0/24 已掌握

全部

Cloud Armor 是什么？在你的项目中为什么引入它？

GCP Cloud Armor

Cloud Armor Security Policy 如何关联 Backend Service？

GCP Cloud Armor

Cloud Armor 和 NGINX 的 IP whitelist 有什么区别？

GCP Cloud Armor

Forwarding Rule、Target HTTPS Proxy、URL Map、Backend Service 分别负责什么？

GCP Load Balancer

HTTPS Load Balancer 如何将请求转发到 MIG？

GCP Load Balancer

为什么引入 Cloud Armor 后仍然需要 NGINX？

NGINX

NGINX 如何通过 server_name 和 location 实现路由？

NGINX

proxy_pass、proxy_set_header、proxy_bind 分别做什么？

NGINX

为什么 NGINX 默认看到的 remote_addr 可能不是客户端 IP？

Real IP

set_real_ip_from、real_ip_header、real_ip_recursive 分别做什么？

Real IP

为什么不能信任所有来源提供的 X-Forwarded-For？

Real IP

客户端 DNS 和 NGINX 内部 DNS Resolver 有什么区别？

DNS

为什么使用内部域名，而不是把 upstream IP 写死？

DNS

Packer、Ansible、MIG 分别负责什么？

MIG

如何使用新 Packer Image 执行 MIG Rolling Update？

MIG

Max Surge 和 Max Unavailable 分别代表什么？

MIG

多网卡 VM 为什么可能出现请求走错网卡的问题？

Linux Networking

proxy_bind 和 ip route 的区别是什么？

Linux Networking

如何检查到指定目标 IP 实际使用的路由和源 IP？

Linux Networking

为什么需要 systemd pre-start？

systemd

envsubst 的作用是什么？

systemd

如果配置渲染或 nginx -t 失败，应该发生什么？

systemd

为什么应用通过 Ingress 访问时可能出现内部 URL 无法访问的问题？

Dataproc/YARN

如何区分请求头、重定向 URL 和响应 Body 的 URL 改写？

Dataproc/YARN

重置进度

## **13. 如何把项目讲成一个完整的面试故事？**

建议准备一个 **2–3 分钟英文版本**，先讲项目整体，再根据面试官的兴趣深入某个技术点。

### **13.1 英文项目介绍**

  

**Data Platform Ingress Proxy & Network Infrastructure**

I worked on maintaining and improving the ingress infrastructure for an enterprise data platform hosted on GCP.

The original architecture used two VM layers: an Ingress Forward VM for IP-based access control and an Ingress Proxy VM running NGINX to route requests to internal platform services.

As part of the infrastructure modernization, we moved the entry-level access control to GCP Cloud Armor, integrated it with the HTTPS Load Balancer, and removed the dedicated Forward VM. The NGINX proxy instances remained behind the load balancer and were managed through a Managed Instance Group.

My main responsibilities included developing and maintaining NGINX configurations for IP whitelisting, real client IP restoration, Host- and Path-based routing, internal DNS resolution, and upstream request forwarding.

I also worked on infrastructure automation. We used Ansible to provision the VM environment and Packer to build standardized images. At startup, systemd initialization scripts retrieved environment-specific configurations and certificates, rendered NGINX templates using envsubst, and validated the generated configuration before starting NGINX. We then used MIG rolling updates to deploy new image versions.

Another challenging area was supporting Dataproc and YARN services in multi-NIC environments. I worked on dynamically identifying network interfaces, configuring Linux routes, binding NGINX upstream connections to the required source IP, and handling URL compatibility between external ingress endpoints and internal services.

Overall, this work helped simplify the ingress architecture, strengthen entry-level security, standardize deployment, and improve the maintainability of the data platform's network infrastructure.

### **13.2 三个最值得深入讲的故事**

|故事|重点考察能力|建议准备时间|
|---|---|---|
|Ingress 架构升级|GCP、Cloud Armor、NGINX、网络架构|2 分钟|
|自动化部署|Ansible、Packer、systemd、MIG|2 分钟|
|Dataproc/YARN 多网卡|Linux Networking、TCP/IP、Routing|3 分钟|

如果面试官是 Data Engineer，可以重点讲第二和第三个故事，突出你不仅能写 ETL，也理解数据平台的基础设施。

如果是 Platform Engineer 或 Cloud Engineer，可以重点讲第一个和第二个故事。

### **13.3 面试时需要避免的几个表达问题**

| 不建议这样说                                           | 更准确的表达                                                                                                  |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| Cloud Armor replaces NGINX.                      | Cloud Armor handles edge security, while NGINX handles reverse proxying and internal routing.           |
| DNS forwards the request to NGINX.               | DNS resolves the hostname to the load balancer IP; the load balancer receives and forwards the traffic. |
| `proxy_bind` selects the network route.          | `proxy_bind` selects the local source IP; Linux routing determines the outgoing path.                   |
| Packer deploys VMs.                              | Packer builds images; MIG creates and manages VM instances from instance templates.                     |
| NGINX automatically reads environment variables. | systemd initialization renders the NGINX template before the service starts.                            |
| `X-Forwarded-For` is always trustworthy.         | It must be interpreted within a trusted proxy chain.                                                    |

另外，讲述个人贡献时要区分：

- **I implemented / configured / maintained**：你亲自实施、配置或维护。


这能让项目经历既有技术深度，又不会夸大个人职责。

## **14. 我建议你的复习顺序**

不要从第一题开始死记。建议按照请求实际运行的顺序复习：

1. **整体架构和请求流量**
    
    先能够画出原架构和升级后的架构，解释为什么移除 Forward VM。
    
2. **GCP HTTPS Load Balancer + Cloud Armor**
    
    理解资源链路、Backend Service 和 Security Policy 的关系。
    
3. **NGINX + Real IP + DNS**
    
    重点理解客户端请求如何进入 NGINX，再到达内部服务。
    
4. **Ansible + Packer + systemd + MIG**
    
    能够解释从构建镜像到 VM 启动、配置渲染、健康检查和 Rolling Update 的完整生命周期。
    
5. **Linux Networking + Dataproc/YARN**
    
    重点理解多网卡、源 IP、路由表、Gateway 和 URL 兼容问题。
    

**最终你应该能独立回答三个核心问题：**

1. 一个外部 HTTPS 请求是如何经过 GCP Load Balancer 和 NGINX，最终访问内部数据平台服务的？
    
2. 一台新的 NGINX VM 是如何通过 Packer Image、MIG 和 systemd 自动启动并获得正确环境配置的？
    
3. 当 Dataproc/YARN 在多网卡环境中无法访问时，你如何判断是源 IP、路由、DNS 还是代理 URL 的问题？