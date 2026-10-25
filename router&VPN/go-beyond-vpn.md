# Go-Beyond VPN 现状与技术规格

更新时间：2026-10-24 17:10 +0800

## 地址变更记录

三个公网 IPv4 都配在同一台 `go-beyond` 的 `eth0` 上，并且从公网可以访问。

| 地址 | 接口 | 从公网看到的结果 |
| --- | --- | --- |
| `38.55.192.141/24` | `eth0` | Ping、SSH 22、TCP 443 都通 |
| `68.64.176.178/24` | `eth0` | Ping、SSH 22、TCP 443 都通 |
| `68.64.177.64/24` | `eth0` | Ping、SSH 22、TCP 443 都通 |

三次 SSH 登录得到同一个主机名、同一个 machine-id `b1df5c24f8df6a117f01207175677f39`，以及同一把 SSH 主机密钥。默认路由仍走 `38.55.192.254`。这三个地址共用这台机器和这条默认路由。

## 结论

野草云2（Go-Beyond）运行单节点 k0s Kubernetes 上的 Xray。协议是 VLESS，传输层是 TCP，伪装层是 REALITY，公网入口是 TCP 443。三个 IPv4 上的 443 都完成 TLS 1.3 握手，并给出 `www.apple.com` 证书，和当前 REALITY 伪装目标一致。

Asus home 的地址是 `10.0.50.1`，型号是 RT-BE88U，固件是 KoolCenter 版 `3.0.0.6.102_33921`。原厂 VPN Server 和 VPN Client 当前都未启用。家庭网络的公网出口是路由器自己的 PPPoE 地址，没有经过野草云2。

## 野草云2 服务器

| 项目 | 已确认值 |
| --- | --- |
| 主机名 | `go-beyond` |
| 公网 IPv4 | `38.55.192.141/24`、`68.64.176.178/24`、`68.64.177.64/24`，都在 `eth0` |
| 公网 IPv6 | `2001:df1:7880:3::a7e/64` |
| 操作系统 | Ubuntu 24.04.5 LTS |
| 内核 | Linux 6.8.0-147-generic |
| Kubernetes | k0s `v1.35.4+k0s.0` |
| 运行方式 | 单节点控制平面和工作节点 |
| 默认网关 | `38.55.192.254` |
| 节点内网 | `10.244.0.0/24`，节点地址 `10.244.0.1` |
| 容器网络 | Docker 网桥 `172.17.0.0/16`，当前未启用 |
| IPv4 转发 | 已启用，`net.ipv4.ip_forward=1` |
| UFW | 未启用 |

## Xray 部署

### Kubernetes 资源

- Namespace：`default`
- Deployment：`xray`
- 副本数：`1`
- 镜像：`ghcr.io/xtls/xray-core:latest`
- 节点上该标签当前对应的索引摘要：`sha256:d5c3729dfeed7c412af17a63b941c48c76ba68afee5b6184fe4078f8fa8bedcc`
- 镜像拉取策略：`Always`
- 容器用户：UID 0，GID 0
- 容器能力：`NET_ADMIN`、`SYS_MODULE`
- 时区：`Asia/Taipei`
- 配置来源：ConfigMap `xray-conf`
- 配置挂载：`/usr/local/etc/xray/config.json`
- Service：`xray-service`
- Service 类型：`NodePort`
- Service 端口：TCP `443`
- NodePort：TCP `443`
- externalTrafficPolicy：`Local`
- 集群地址：`10.100.0.188`
- Pod 地址：当前为 `10.244.0.40`

### 入站协议

| 项目 | 已确认值 |
| --- | --- |
| 协议 | VLESS |
| 监听端口 | TCP 443 |
| 用户认证 | UUID 客户端标识，报告不记录实际值 |
| 加密模式 | `decryption: none`，由 REALITY 和 TLS 处理传输安全 |
| Flow | `xtls-rprx-vision` |
| 网络 | TCP |
| 安全层 | REALITY |
| 目标站点 | `www.apple.com:443` |
| Server Name | `www.apple.com` |
| Short ID | 一个空值，以及 Xray 配置模板中的示例 short ID。报告不记录该示例值 |
| 私钥 | 已配置，出于安全原因不写入报告 |
| 公钥 | 已计算，出于安全原因不写入报告 |

### 出站和路由

- 出站只有 `freedom`，标签为 `direct`。
- 所有通过 Xray 的连接默认直连公网。
- 当前没有发现代理链、备用出口、按域名分流、按 IP 分流、广告拦截或国内直连规则。
- `sniffing` 已启用。
- `destOverride` 包含 `http`、`tls`、`quic`。
- `routeOnly` 已启用，嗅探结果用于路由判断，不改写目标地址。

## 运行状态

2026-10-24 17:05 +0800 左右读到的状态如下：

- Pod `xray-864df54bdc-bcsbr`：`Running`，`1/1 Ready`，地址 `10.244.0.40`。
- 该 Pod 累计重启 7 次，最近一次发生在当天主机重启之后。
- Deployment：`1/1 Available`。
- 节点 `go-beyond`：`Ready`，角色是 control-plane，年龄约 132 天。
- 三个公网 IPv4 的 TCP 443 都接受连接。未携带客户端身份的 TLS 握手拿到 `www.apple.com` 证书。
- Xray 日志级别仍是 `debug`。
- 主机当天重启过两次。当前启动时间是 2026-10-24 08:12 +0800。前一次是当天 07:35 到 08:11。再前一次从 2026-10-17 18:49 运行到 2026-10-24 07:34。
- 本次没有重读重启前的 Xray 访问日志，也没有重查宿主机 systemd。此前没有发现独立的 WireGuard、OpenVPN 或 Xray systemd 服务。Xray 仍由 k0s 管理。
- Docker 网桥 `docker0` 仍是 DOWN。业务容器由 k0s 的 containerd 运行。

## 公网暴露面

确认监听的公网端口包括：

- TCP `22`：SSH。
- TCP `443`：Xray VLESS REALITY。
- TCP `6443`：kube-apiserver。
- TCP `10250`：kubelet。
- TCP `10256`：kube-proxy。
- TCP `10249`：kube-proxy。
- TCP `8080`：kube-router。
- TCP `9443`：k0s 相关服务。
- TCP `20244`：kube-router。
- TCP `50051`、`179`：kube-router/BGP 相关监听。
- TCP `2380`：etcd peer 监听。

上述端口是此前在主机上看到的监听结果。2026-10-24 从家庭网络对三个公网 IPv4 做了外部探测：

| 端口 | 三个地址的结果 |
| --- | --- |
| TCP 22 | 开放 |
| TCP 80 | 连接被拒绝 |
| TCP 443 | 开放 |
| TCP 6443 | 连接超时 |

TCP 6443 在主机上仍有监听，外部探测超时。云防火墙或上游过滤没有在本次逐项核对。其余管理端口没有从外部再扫。

## 风险与改进项

### 高优先级

1. 不要继续使用 `ghcr.io/xtls/xray-core:latest`。改用固定版本或固定 digest，避免镜像自动更新导致协议行为变化。
2. 限制 kube-apiserver、kubelet、etcd、kube-router 和管理端口的公网访问，只允许管理来源地址访问。
3. 确认云厂商安全组是否只开放 SSH 和 VPN 入口。主机监听不应直接暴露 Kubernetes 管理面。
4. 降低 Xray 容器权限。当前 `NET_ADMIN`、`SYS_MODULE` 和 root 用户对当前配置没有明显必要性。
5. 将 Xray 配置从公开 ConfigMap 迁移到 Secret 或外部密钥管理。当前 ConfigMap 能被有 namespace 读取权限的主体读取，其中包含私钥和客户端标识。

### 中优先级

1. 将 Xray 日志级别从 `debug` 调整为 `warning` 或 `error`，避免长期记录连接细节并降低日志噪声。
2. 将 Xray 放到专用 namespace，使用专用 ServiceAccount，并设置最小 RBAC 权限。
3. 为 Deployment 设置 CPU、内存请求和上限，避免异常连接耗尽节点资源。
4. 增加 liveness probe 和 readiness probe，明确服务恢复条件。
5. 建立配置备份和变更记录，记录 UUID、REALITY 密钥轮换时间和客户端状态，但不要把密钥提交到 Git。
6. 为 SSH 启用密钥登录，关闭密码登录，并限制 root 远程登录来源。
7. 把 REALITY short ID 从配置模板中的示例值换成随机值。示例值可以公开查到，不应当继续使用。

## Asus home 调查结果

### 已确认

2026-10-24 17:05 +0800 左右，从局域网地址 `10.0.50.168` 登录 `http://10.0.50.1` 后读到：

- 管理地址：`10.0.50.1`。
- 当前登录账号：`ethan`，密码不写入报告。
- 设备 MAC 地址：`60:CF:84:FE:35:50`。
- 型号：ASUS `RT-BE88U`。
- 固件：`3.0.0.6.102_33921_koolcenter`。
- 固件编译时间：2024-08-27 14:09:59 UTC，编译标识 `root@31719c4`。
- 运行模式：路由器模式。
- 系统时钟：UTC+8。当时已运行约 35 天。
- 管理入口：局域网 HTTP 80。登录后可以读取管理数据。
- WAN 管理页面：关闭。`misc_http_x=0`。
- 局域网 HTTPS 管理端口配置为 `8443`，但从这台电脑连接 `443` 和 `8443` 没有成功。
- SSH：配置为开启，端口 `3333`。从 `10.0.50.168` 连接时，对端重置连接。
- LAN：`10.0.50.1/24`。DHCP 开启，地址池 `10.0.50.30` 到 `10.0.50.254`。
- WAN：PPPoE 已连接。地址 `116.233.89.93`，网关 `116.233.88.1`，掩码 `255.255.255.255`。
- DNS：`1.1.1.1` 和 `8.8.8.8`。
- IPv6 服务类型：DHCPv6。本次没有记录实际 IPv6 地址。
- 双 WAN：主 WAN 是第一条。模式字段是故障转移，第二 WAN 接口写成 `none`，第二 WAN 地址是 `0.0.0.0`。
- 防火墙：开启。DoS 防护关闭。
- DDNS：关闭，主机名为空。
- 端口转发：关闭。DMZ 为空。
- PPTP 服务端：关闭。
- IPSec 服务端：关闭。
- WireGuard 服务端：关闭。端口字段仍是 `51820`。
- VPN Client：协议为 `disable`。客户端地址和接口为空。
- 固件能力标志包含 PPTP、OpenVPN、IPSec、WireGuard、VPN Client 和 VPN Fusion。VPN Fusion 最大规则连接数是 `2`。
- 软件中心页面 `Module_Softcenter.asp` 可以打开。已安装插件清单本次没有读出。

### 尚未确认

- AiMesh 是否启用。
- DHCP 静态租约名单。
- 路由器实际分配到的 IPv6 地址。
- SSH 端口 `3333` 重置连接的原因。
- 软件中心已安装插件，以及其中是否有代理或 VPN 插件。
- 局域网里的电脑或手机是否绕过路由器，直接连接野草云2。

### 与野草云2 的兼容性判断

- 当前固件是 KoolCenter 版。能力标志包含 WireGuard、OpenVPN 和 IPSec，没有 VLESS 或 REALITY。
- 野草云2 的 Xray VLESS + REALITY 不能直接导入这台路由器的原厂 VPN Client。
- 路由器上的原厂 VPN Client 当前是关闭的。家庭出口没有经过野草云2。
- 如果目标是让整个家庭网络经过野草云2，先在野草云2 增加 WireGuard，再用这台路由器的 VPN Fusion 导入 WireGuard 配置。VPN Fusion 最多 2 条规则。
- 新增的两个 IPv4 和原地址在同一台机器、同一条默认路由上。它们不能当作另一个网络入口。

### 下一次现场核查清单

1. 导出配置备份。不要把备份文件提交到 Git。
2. 读出软件中心已安装插件，确认没有额外的代理或 VPN 插件。
3. 查出 SSH 端口 `3333` 从局域网连接被重置的原因。
4. 记录 DHCP 静态租约、AiMesh 状态和实际 IPv6 地址。
5. 在一台局域网客户端上查看公网出口，确认它是路由器的 PPPoE 地址，还是直接连到野草云2。

## Cloudflare 域名代理方案评估

### 结论

“注册域名，开启 Cloudflare 代理，把 Asus VPN 改成域名”不能直接解决当前 Xray VLESS + REALITY 的入口问题。普通 Cloudflare 橙云代理不支持把任意 VLESS TCP 流量透传到源站，Cloudflare CDN 会先终止 TLS，而 REALITY 需要在 Xray 服务端完成握手。

### 方案对比

| 方案 | 能否承载当前 VLESS + REALITY | 是否隐藏源站 IP | 主要问题 |
| --- | --- | --- | --- |
| Cloudflare DNS only，灰云 | 可以，域名只做解析 | 否 | 域名会直接暴露 `38.55.192.141` |
| Cloudflare 普通橙云 | 否 | 部分隐藏 | 只适用于受支持的 HTTP/HTTPS 代理端口，不能直接透传当前 REALITY |
| Cloudflare Spectrum | 技术上可以承载 TCP | 是 | 通常是付费产品，需确认账户资格、端口和计费；仍不能保证 Cloudflare 边缘地址不被限流 |
| Cloudflare Tunnel + WARP | 适合私网访问和 Zero Trust | 是 | Asus 或终端需要 WARP/cloudflared 体系，不能把现有 VLESS 配置简单改成域名 |
| 直接更换或增加 VPS 入口 | 可以 | 只隐藏新入口 | 需要新服务器和客户端多入口配置 |

### 关键风险

- Cloudflare 代理隐藏的是源站解析地址，不等于隐藏服务的全部网络特征。
- 如果源站已有其他 DNS 记录、邮件记录、历史解析、证书或面板暴露公网 IP，源站仍可能被发现。
- Cloudflare 边缘 IP 也可能受到网络质量、路由策略或区域性限制影响，不能把“换成 Cloudflare 域名”当作稳定性保证。
- 当前服务使用 `www.apple.com` 作为 REALITY 目标。把域名接入 Cloudflare 不会改变 REALITY 的握手逻辑，也不会自动让 Asus 支持 VLESS。
- Asus home 的固件没有 VLESS 或 REALITY 客户端。当前也没有启用原厂 VPN Client。把现有入口改成域名不能让这台路由器开始使用 VLESS。

### 建议

1. 不要直接把现有 Asus VPN 地址改成 Cloudflare 橙云域名。这个改动大概率导致连接失败。
2. 先用多入口验证问题：保留当前入口，增加一台不同网络、不同运营商或不同地区的 VPS，比较丢包、握手成功率和延迟。`68.64.176.178` 和 `68.64.177.64` 已经在同一台 `go-beyond` 上，不能充当这第二台入口。
3. 如果目标是保护家庭网络地址，使用 Cloudflare Tunnel 或 WARP 方案重新设计，不要把它当作现有 VLESS + REALITY 的 DNS 替换。
4. 如果坚持使用 Cloudflare 承载 TCP，先确认 Spectrum 的产品资格、费用、监听端口和源站协议，再做小范围验证。
5. 无论选哪种方案，都要先收紧野草云2 的 Kubernetes 管理端口。当前公网监听面过大，优先级高于更换域名。

## Git 与敏感信息

- 工作区是 Git 仓库，远程是 `https://github.com/ethanhuangcst/it-ops.git`。
- `.gitignore` 忽略 `.secret`、`.secrets` 及其目录和匹配文件。
- 本报告不包含 SSH 密码、路由器密码、Xray UUID、REALITY 私钥、公钥、short ID 示例值、API 密钥或完整客户端链接。
- 更新本报告不等于已经提交或推送。
