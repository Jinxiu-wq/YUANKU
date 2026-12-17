# YUANKU · 单页入源库监控看板

Live：https://jinxiu-wq.github.io/YUANKU/

## 同事（零下载 · 默认免口令）

1. 打开上面 Pages
2. 选日期区间与语种 → 点 **「查询」**
3. 无需下载、无需「主机高级」、无需桥口令、无需 API Key

## 业主机（局域网桥）

1. 本机 `local-source-fetch`：`secrets\api.key` + `refresh-agent.config.json`（`bindHost`=`0.0.0.0` 或 LAN IP；**`token` 默认空**）
2. 防火墙放行 TCP **8766**；必要时 `netsh http add urlacl url=http://+:8766/ user=%USERNAME%`
3. 已发布 `data/bridge-config.json`（仅 **真实局域网 IP** + port，无密钥）。IP 变更时再改 host 并推送；勿写入 token/api.key
4. 启动 `start-refresh-agent.bat`（或登录自启）；换新 zip 后需重启桥
5. 保持开机；同事同网段即可查询

可选：在桥配置设 `token` 后，同事才需在「主机高级」选填口令（非 API Key）。

网页与仓库：**无 Cookie、无 API Key、无桥口令**。
