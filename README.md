# YUANKU · 单页入源库监控看板

Live：https://jinxiu-wq.github.io/YUANKU/

## 同事（零下载 · 默认免口令）

1. 打开上面 Pages，**务必硬刷新**（Windows：`Ctrl+F5` / `Ctrl+Shift+R`；Mac：`Cmd+Shift+R`），避免缓存旧版仍显示「数据月份」
2. 默认日期筛选为 **当月 1 号～今天**（底层归档应覆盖「上一等长周期起～今天」；当前若发布档只有当月，打开时会自动向主机桥补拉上期）
3. 改区间后点 **「查询」**（也会向前多拉一个等长上一周期，供周期环比）。KPI 口径：
   - **产品总数**：当前日期 + 语种勾选下，按 `products.byLang` 的 `productId` **跨语种/跨日去重**（需 Mode both 拉明细；仅有 stat 归档且无明细时，仅在筛选覆盖整份拉数且勾选全部已载入语种时用 API totals 去重值，否则显示 —）
   - **语种总数**：筛选内各语种入库 count **合计（不去重）**，与下方语种对比同源
   - **周期环比**：主数字为百分比；有逐日商品明细时按**去重产品数**环比，否则回退已选语种**入库量**环比（副说明会标注口径）
4. **Chrome 若弹出「允许访问本地网络 / 专用网络」→ 必须点允许**（与「通知」权限无关）。若曾点过拒绝：地址栏锁图标 → 网站设置 → **本地网络访问** → 允许，再点一次「查询」或刷新
5. 成功后数据源应为「本机拉数桥」，不是月度归档 JSON
6. 无需下载、无需「主机高级」、无需桥口令、无需 API Key

## 业主机（局域网桥）

1. 本机 `local-source-fetch`：`secrets\api.key` + `refresh-agent.config.json`（`bindHost`=`0.0.0.0` 或 LAN IP；**`token` 默认空**）
2. 防火墙放行 TCP **8766**；必要时 `netsh http add urlacl url=http://+:8766/ user=%USERNAME%`
3. 已发布 `data/bridge-config.json`（仅 **真实局域网 IP** + port，无密钥）。IP 变更时再改 host 并推送；勿写入 token/api.key
4. 启动 `start-refresh-agent.bat`（或登录自启）；换新 zip 后需重启桥
5. 保持开机；同事同网段即可查询
6. 发布 `data/bi-data.json` 时尽量覆盖「当月 1 号～今天」的上一等长周期起（否则无桥时环比上期为 0）

可选：在桥配置设 `token` 后，同事才需在「主机高级」选填口令（非 API Key）。

网页与仓库：**无 Cookie、无 API Key、无桥口令**。
