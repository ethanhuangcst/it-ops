# Go-Beyond VPN 现状与技术规格

更新时间：2026-10-24

## 地址变更记录

用户提供 Go-Beyond 新增公网 IPv4 地址：`68.64.176.178` 和 `68.64.177.64`。

`38.55.192.141` 仍然可用，因此它不是已失效的历史地址。当前三个地址分别承担主地址、备用地址、附加地址、IPv4 地址段或其他网络用途，尚未通过服务器登录核实。

## 结论

野草云2（Go-Beyond）此前运行的是单节点 k0s Kubernetes 上的 Xray 服务。VPN 协议是 VLESS，传输层是 TCP，伪装层是 REALITY，公网入口是 TCP 443。新地址上的服务状态、路由和端口映射尚未重新核验。

Asus home 的地址是 `10.0.50.1`。本次调查只能确认设备在局域网中曾响应 HTTP 管理入口，未能稳定打开登录页，因此没有确认 Asus 的型号、固件版本、VPN 协议、客户端列表、分流规则或端口转发配置。

## 野草云2 服务器

| 项目 | 已确认值 |
| --- | --- |
| 主机名 | `go-beyond` |
| 仍可用公网 IPv4 | `38.55.192.141/24` |
| 公网 IPv6 | `2001:df1:7880:3::a7e/64` |
| 操作系统 | Ubuntu 24.04.4 LTS |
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
- Pod 地址：当前为 `10.244.0.35`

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
| Short ID | 空值和一个 16 位十六进制值 |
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

调查时服务状态如下：

- Pod `xray-864df54bdc-bcsbr`：`Running`，`1/1 Ready`。
- Deployment：`1/1 Available`。
- 在 `38.55.192.141` 上的调查日志显示客户端从公网地址建立连接。
- 在 `38.55.192.141` 上的调查日志显示成功访问 `www.google.com:80` 和 `www.google.com:443`。
- 新地址 `68.64.176.178` 和 `68.64.177.64` 尚未完成 SSH 登录、Xray 配置、端口监听和连接日志核验。
- 日志显示使用 XTLS Vision padding，并完成 TLS 1.3 连接。
- 主机运行时间约 6 天 12 小时。
- 当前没有发现宿主机上的 WireGuard、OpenVPN 或独立 Xray systemd 服务。
- Docker 没有运行中的业务容器，Xray 由 k0s 管理。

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

上述端口是主机监听结果，不等同于每个端口都能从互联网访问。当前未完成外部端口扫描和云防火墙核对。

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

## Asus home 调查结果

### 已确认

- 管理地址：`10.0.50.1`。
- 当前登录账号：`ethan`，密码不写入报告。
- 设备 MAC 地址：`60:cf:84:fe:35:50`。
- 型号：ASUS `RT-BE88U`。
- 固件主版本字段：`3.0.0.6`，完整 build 号尚未提取。
- 管理入口：HTTP 80，登录后可读取管理页面。
- 固件支持 VPN Server：PPTP、OpenVPN、IPSec、WireGuard。
- 固件支持 VPN Client / VPN Fusion。
- VPN Fusion 最大规则连接数：`2`。
- 固件支持 DDNS，当前页面显示 DDNS 未启用，未发现已注册的 ASUS DDNS 主机名。

### 尚未确认

- 当前 VPN Server 是否启用，以及具体监听端口。
- 当前 VPN Client / VPN Fusion 是否启用，以及实际配置文件。
- WireGuard、OpenVPN 或 IPSec 的当前连接状态。
- WAN 地址、上游网关和运营商连接方式。
- AiMesh、双 WAN、远程管理和端口转发状态。
- DNS 设置、策略路由和分流规则。
- 到野草云2 的实际客户端配置。

### 与野草云2 的兼容性判断

- RT-BE88U 原厂固件支持 WireGuard、OpenVPN 和 IPSec，但没有发现原厂页面支持 VLESS + REALITY。
- 当前野草云2 的 Xray VLESS + REALITY 不能直接作为 RT-BE88U 原厂 VPN Client 配置导入。
- 如果目标是让整个家庭网络经过野草云2，优先评估在野草云2 新增 WireGuard 服务，再使用 RT-BE88U 的 VPN Fusion 导入 WireGuard 配置。
- 不应为了“隐藏源站 IP”先改 Cloudflare 域名。先建立第二种协议入口，再做连接质量对比。

### 下一次现场核查清单

1. 登录 `http://10.0.50.1`，记录型号、固件版本和系统时间。
2. 导出配置备份，但不要把备份文件提交到 Git。
3. 查看 VPN 页面，分别记录 Server 和 Client 的协议、监听端口、地址池、加密参数和客户端数量。
4. 查看 WAN、DDNS、端口转发和防火墙规则。
5. 查看 LAN DHCP、DNS、静态租约和默认网关。
6. 查看是否存在将指定域名或网段转发到野草云2 的策略。
7. 检查远程管理是否开启。没有明确需求时关闭 WAN 侧管理。
8. 核查 VPN 出口的公网地址，确认客户端实际经过 Asus 还是直接连接野草云2。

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
- Asus home 的 VPN 能力尚未核实，不能直接假定它支持 VLESS + REALITY。改配置前必须确认路由器固件和 VPN Client 类型。

### 建议

1. 不要直接把现有 Asus VPN 地址改成 Cloudflare 橙云域名。这个改动大概率导致连接失败。
2. 先用多入口验证问题：保留当前入口，增加一个不同网络、不同运营商或不同地区的 VPS 入口，比较丢包、握手成功率和延迟。
3. 如果目标是保护家庭网络地址，使用 Cloudflare Tunnel 或 WARP 方案重新设计，不要把它当作现有 VLESS + REALITY 的 DNS 替换。
4. 如果坚持使用 Cloudflare 承载 TCP，先确认 Spectrum 的产品资格、费用、监听端口和源站协议，再做小范围验证。
5. 无论选哪种方案，都要先收紧野草云2 的 Kubernetes 管理端口。当前公网监听面过大，优先级高于更换域名。

## Git 与敏感信息

- 已在工作区 `.gitignore` 中忽略 `.secret`、`.secrets` 及其目录和匹配文件。
- 当前工作区没有检测到 Git 仓库，因此本次没有提交，也没有推送。
- 本报告不包含 SSH 密码、路由器密码、Xray UUID、REALITY 私钥、公钥、API 密钥或完整客户端链接。
