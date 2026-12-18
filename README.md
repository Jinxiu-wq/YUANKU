# YUANKU · 单页入源库监控看板

Live：https://jinxiu-wq.github.io/YUANKU/

## 同事（本机 Key + 本机桥 · 推荐）

不依赖业主机桥、不依赖线上归档做主数据源。

1. 解压同事包 `colleague-local-fetch.zip`（或 `local-source-fetch`）到本机，**扁平一层**
2. `secrets\api.key.example` → `secrets\api.key`，整文件只留**你自己的**一行只读 Key
3. 双击 **`START.bat`**（起 `127.0.0.1:8766` 桥并打开看板；也可硬刷新打开 Live Pages）
4. 页面默认桥主机 **`127.0.0.1`**、Mode **`both`**（含 `products.byLang`，供产品去重）
5. 点 **「查询」**（会向前多拉一个等长上一周期供环比；KPI/图仍按日期框过滤）
6. Chrome 若弹出「允许访问本地网络」→ 点允许

### KPI 口径

- **产品总数**：筛选下按 `productId` **跨语种/跨日去重**（需 Mode both 明细）
- **语种总数**：筛选内语种入库 count 合计（不去重）
- **周期环比**：主数字为百分比；有逐日明细时按去重产品数，否则入库量（副说明标注）

桥离线时才会临时读线上 `data/bi-data.json`，状态栏会提示 **「桥离线·归档兜底」**（归档常无明细）。

## 可选：局域网共享机主桥

仅当需要一人开桥、多人同网段查询时：机主 `bindHost=0.0.0.0`，发布 `data/bridge-config.json` 的 LAN IP；同事在「拉数高级」改主机 IP。默认路径仍是每人本机桥。

网页与仓库：**无 Cookie、无 API Key、无桥口令明文**。
