# Cloudflare Tunnel 部署笔记

把本地服务通过 Cloudflare Tunnel 挂到自己的域名上，不用在服务器上开公网端口。

> 本文只记录流程与排障，不含任何真实密钥、token、密码。出现凭证的地方一律用占位符。

## 架构

```
浏览器 ──HTTPS──> Cloudflare 边缘 ──Tunnel──> cloudflared ──HTTP──> 本地服务 (127.0.0.1:端口)
```

- 隧道：`cloudflared tunnel create <隧道名>`，生成隧道 UUID 与凭证文件（`~/.cloudflared/<uuid>.json`，妥善保管，别提交进仓库）。
- DNS：把子域名（如 `app.example.com`）的 CNAME 指向 `<uuid>.cfargotunnel.com`，或用 `cloudflared tunnel route dns <隧道名> <域名>` 一步完成。
- 入口规则：`~/.cloudflared/config.yml` 里写 `ingress`，按 hostname 分流到不同本地端口，最后一条 `service: http_status:404` 兜底。

```yaml
tunnel: <隧道 UUID>
credentials-file: /home/<用户>/.cloudflared/<隧道 UUID>.json

ingress:
  - hostname: app.example.com
    service: http://127.0.0.1:8091
  - hostname: dsh.example.com
    service: http://127.0.0.1:8092
  - service: http_status:404
```

## 部署步骤

1. 安装 cloudflared（官方 release，按系统架构下载对应包）。
2. 登录授权：`cloudflared tunnel login`，按提示在浏览器里选 Cloudflare 账号，生成 `cert.pem`。
3. 建隧道：`cloudflared tunnel create <隧道名>`，记下 UUID。
4. 写 `config.yml`（见上），把域名 CNAME 指到隧道。
5. 跑起来验证：`cloudflared tunnel run <隧道名>`，浏览器打开域名看是否通。
6. 常驻：做成 systemd 单元（见下），`systemctl enable --now cloudflared`。

## systemd 常驻示例

```ini
[Unit]
Description=Cloudflare Tunnel
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<用户>
ExecStart=/usr/local/bin/cloudflared tunnel --config /home/<用户>/.cloudflared/config.yml run
Restart=always
RestartSec=5

[Install]
WantedBy=multi-user.target
```

## 保活 hook

隧道进程可能因网络抖动或主机重启掉线，靠 systemd `Restart=always` 只能兜底进程退出，
隧道本身“假活”（进程在、但边缘断连）需要主动巡检。

做法：每 60 秒跑一次巡检脚本：

- `systemctl is-active cloudflared`，非 active 则 `systemctl restart cloudflared`；
- `curl -fsS https://<域名>/health`（或任一轻量路径），连续失败则重启隧道；
- 巡检结果写日志，重启时记一条带时间戳的记录，方便事后对账。

```bash
#!/bin/bash
# keepalive.sh — 每 60 秒由 cron 或 systemd timer 调用
if ! systemctl is-active --quiet cloudflared; then
  systemctl restart cloudflared
  echo "$(date -Is) cloudflared restarted (not active)" >> /var/log/tunnel-keepalive.log
  exit 0
fi
if ! curl -fsS -m 10 https://app.example.com/ > /dev/null; then
  systemctl restart cloudflared
  echo "$(date -Is) cloudflared restarted (health check failed)" >> /var/log/tunnel-keepalive.log
fi
```

### 补充：巡检间隔与防抖

- 巡检间隔 60 秒是经验值：太短会频繁打健康检查、太长则断连发现得慢；内网服务可放宽到 120 秒。
- 重启后加冷却：一次重启后 5 分钟内不再重复重启，避免网络抖动时反复拉起进程、把日志刷爆。
- 日志要轮转：`/var/log/tunnel-keepalive.log` 用 logrotate 按天切分，保留 7 天即可，否则长期运行会把磁盘写满。
- 用 systemd timer 替代 cron 也可以，好处是 `systemctl list-timers` 能直接看到下次执行时间，排障更直观。

## DNS 要点

- 隧道域名用 CNAME 指到 `<uuid>.cfargotunnel.com`，Cloudflare 会自动处理，DNS 记录本身不需要开代理（橙色云）也能走隧道；按需决定是否代理。
- 改 DNS 后用 `dig <域名>` / `nslookup <域名>` 确认解析到了隧道地址，TTL 未过期前别急着判死刑。
- 同一隧道可以挂多个子域名，靠 `ingress` 的 hostname 分流。

## 排障表

| 现象 | 可能原因 | 处理 |
| --- | --- | --- |
| 浏览器报 1033 / `ERR_TUNNEL_CONNECTION_FAILED` | 隧道没连上边缘，或 ingress 没匹配到 hostname | `cloudflared tunnel info <隧道名>` 看连接数；检查 config.yml 的 hostname 拼写 |
| 502 Bad Gateway | cloudflared 在，但本地服务没起 | 检查本地服务端口是否监听：`ss -ltnp \| grep <端口>` |
| 域名解析不到 | DNS 记录未生效或 CNAME 指错 | `dig` 确认；Cloudflare 面板看记录状态 |
| 隧道反复掉线 | 网络抖动 / 主机重启 | 看保活 hook 日志；确认 systemd 单元 `Restart=always` 生效 |
| API 报 9109 / IP 白名单错误 | token 的客户端 IP 限制与出口 IP 不符 | 涉及出口 IP 会轮换的场景，白名单留空更稳妥 |
| 改了配置不生效 | 旧配置被缓存，或 cloudflared 没重启 | `systemctl restart cloudflared`；必要时到 Cloudflare 后台 Purge 缓存 |
| `cloudflared` 版本旧，提示升级 | systemd 单元带了 `--no-autoupdate` | 手动下载新版替换二进制后重启服务 |

## 安全提醒

- 隧道凭证文件（`<uuid>.json`）、`cert.pem`、API token 一律不进仓库、不进聊天记录。
- 面向浏览器的服务优先用“打开就能用”的页面登录，别只留请求头密钥鉴权。
- API token 权限按最小够用原则开；新增权限先列清单确认，不自行扩大。
