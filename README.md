# YUANKU · 单页入源库监控看板

Live：https://jinxiu-wq.github.io/YUANKU/

## 同事（零下载 · 同公司局域网）

1. 打开上面 Pages
2. 选日期区间与语种 → 点 **「查询」**
3. 首次在「主机高级」填业主给的**桥口令**（非 API Key）；主机 IP 一般已由 `data/bridge-config.json` 填好
4. 无需下载脚本、无需 API Key

## 业主机（局域网桥）

1. 本机 `local-source-fetch`：`secrets\api.key` + `refresh-agent.config.json`（`bindHost`=`0.0.0.0` 或 LAN IP，`token`=桥口令）
2. 防火墙放行 TCP **8766**；必要时 `netsh http add urlacl url=http://+:8766/ user=%USERNAME%`
3. 把本机局域网 IP 写入并推送 `data/bridge-config.json`（仅 host+port，无密钥）
4. 启动 `start-refresh-agent.bat`（或登录自启）
5. 保持开机；同事同网段即可查询

网页与仓库：**无 Cookie、无 API Key、无桥口令**。
