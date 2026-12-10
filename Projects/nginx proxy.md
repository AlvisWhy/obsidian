![[Pasted image 20261209221301.png]]

**场景 A：**

```
User → GCP LB → NGINX → Internal API
```

这是 Ingress 流量，NGINX 扮演 Reverse Proxy。

**场景 B：**

```
Internal Server → Egress Proxy → Internet
```

这是 Egress 流量，Proxy 扮演 Forward Proxy。

但还有一个很重要的知识点：

**同一个 NGINX 既可以处理 Ingress，也可以配置成 Egress Proxy。**

## **NGINX 是不是 Load Balancer？**

是的，但需要区分两个概念：

- NGINX 本身具备 Load Balancing 能力。
    
- Load Balancer 是一种功能或基础设施角色，不一定由 NGINX 实现。

获取dns name，dns forwarding ip，

白名单定义：
外部谁可以访问private subnet
```conf
allow  128.161.xxx
deny all

```
验证loadbalancer转化到X-Forward-For的ip作验证
set_real_ip_from ${TRUSTED_IP_NETWORKS}
real_ip_header X-Forward-For

路由规则定义
```template
server{

	listen 443;
	server_name  
	 include whitelist-${ACCESS_LIST_ENV}.conf
	client_max_body_size 10m


	 location ~ ^/login/ {
		 proxy_pass https:///
		 proxy_buffers
		 proxy_buffer_size
		 proxy_set_header Host $host
		 proxy_set_header X-Forward-PORT $server_port #告诉后端的打进来的端口
		 proxy_set_header X-Forward-Schema $schema #告诉后端的打进来的协议
		 proxy_set_header X-Forward-For $proxy_add_x_forward_for #告诉后端打进来ip
		 proxy_bind ${NIC_IP} #指定网卡
	 }

}
```

将nginx.conf 存到etc/nginx/nginx.conf
```shell
envsubst '$DNS_NAME $EGRESS_PROXY_IP $TARGET_PROJECT $DNS_FORWARDING_IP $ACCESS_LIST_ENV'< etc/nginx/nginx.template > etc/nginx/nginx.conf

```

双NIC配置方式

```shell
local device = $(ip -o -4 addr list | awk '{print $2, $4}' | grep ${netProxy} | awk'{BEGIN{FS=" "}{print $1}}')
ip route replace 199.36.153.4/30 via ${ipGateway} dev $(device)
```
### **DNS 解析：客户端 DNS**

用户访问：

```
https://api.company.com
```

客户端需要知道 `api.company.com` 对应的 IP 地址。

于是：

```
Client
   |
   | DNS Query: api.company.com
   v
DNS Server
   |
   | DNS Response: 35.x.x.x
   v
Client
```

然后客户端才向这个 IP 发起 HTTPS 请求。

注意，DNS 只告诉客户端去哪里，真正的 HTTPS 请求仍然是客户端直接发送给 GCP LB。

### **DNS 解析：NGINX 内部 DNS**

这是你原图中比较关键的部分。

假设 NGINX 配置：

```
location /api {
    proxy_pass https://orders.hsbс.private;
}
```

这里的 `proxy_pass` 使用的是域名，而不是 IP。

NGINX 必须先知道：

```
orders.hsbс.private
        |
        v
192.168.20.10
```

因此 NGINX 会向内部 DNS Resolver：

```
192.168.16.60
```

发起 DNS Query。

流程：

```
NGINX
  |
  | DNS Query:
  | orders.hsbс.private
  v
Internal DNS Resolver
  |
  | DNS Response:
  | 192.168.20.10
  v
NGINX
  |
  | HTTP/HTTPS Request
  v
192.168.20.10
```

这里要记住一个重要区别：

- DNS Query：询问域名对应哪个 IP。
    
- HTTP/HTTPS Request：真正访问这个 IP 对应的服务。

Loadbalancer setup

ingress-forwarding -> ingress-target-https-proxy->url_map -> backend service -> mig


create instance group

create backend service for ingress proxy

create compute target http proxy for ingress proxy backend

create forwarding rule for ingress proxy LB pointing to target http proxy

create dns for ingress proxy pointing to the ingress proxy LB for