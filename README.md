# Cloudflare Tunnel 部署与保活笔记

一份自己部署 Cloudflare Tunnel 的实操笔记：把本地服务挂到自己的域名上，并让它在后台长期稳定运行。

## 这份笔记覆盖什么

- 建隧道：用 Cloudflare 官方命名隧道（Named Tunnel）把本地端口暴露出去，不用在路由器上开端口。
- DNS：给子域名建 DNS 记录指向隧道，子域名挂载，不走路径挂载。
- 鉴权：面向浏览器的服务用页面账号登录；给 API / 脚本用的请求头密钥另行保管，不写进仓库。
- 保活：systemd 常驻 + 定时巡检 hook，发现隧道或服务掉了就拉起来。
- 验活：公网访问时，无凭证应被挡下，有凭证才能进；只看 curl 全绿不够，面向浏览器的服务要用浏览器验。

## 后续

- `NOTES.md`（下一步补充）：部署步骤、保活 hook 的做法、常见排障对照表。

## 提醒

- 本仓库不含任何真实密钥、token、密码。密钥只存在安全的地方，不要提交到 Git。

## 使用示例

以一个跑在本地 8080 端口的服务为例：

```bash
# 1. 建一条命名隧道（只需做一次）
cloudflared tunnel create my-tunnel

# 2. 把子域名指向隧道（只需做一次）
cloudflared tunnel route dns my-tunnel app.example.com

# 3. 启动隧道，把本地 8080 端口暴露出去
cloudflared tunnel run --url http://localhost:8080 my-tunnel

# 4. 检查隧道是否在线
cloudflared tunnel info my-tunnel
```

之后在浏览器打开 `https://app.example.com`，无凭证应被登录页挡下，登录后才能看到服务。
