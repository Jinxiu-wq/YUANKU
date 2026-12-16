# 入源库监控 · 静态网页看板（GitHub Pages）

**主入口**：仓库根目录 `index.html`。

浏览器**只读** JSON（`fetch ./data/` 或经本机刷新桥），**永不放 `api.key`**，也**不做**浏览器 Authorization 输入。已移除「本机载入」选文件/粘贴。  
仓库：[Jinxiu-wq/YUANKU](https://github.com/Jinxiu-wq/YUANKU) · Pages：`https://jinxiu-wq.github.io/YUANKU/`

口径：语种总数=当前勾选语种不去重合计（默认四语；「不限语种」=已载入 byLang 全量）；产品总数=unique；含月份选择、语种筛选、趋势/对比图。看板已移除「产品 ID 明细」面板。

---

## 仓库布局（Pages = `main` / root）

```text
YUANKU/
  index.html
  README.md
  data/
    bi-data.json
    bi-data-2026-12.json
    months.json
    sample-bi-data.json   ← 可选演示
```

**禁止提交**：`api.key`、含 Authorization 的日志、`secrets/`、Cookie。

### Pages 设置（若站点未开）

仓库 → **Settings → Pages**：

1. **Source**：Deploy from a branch  
2. **Branch**：`main`  
3. **Folder**：`/ (root)`  
4. Save → 约 1–2 分钟后访问 `https://jinxiu-wq.github.io/YUANKU/`

### 本机拉数后如何更新线上

1. 在本机 `local-source-fetch` 写好 `secrets\api.key`，执行 `run.bat`（推荐 **Mode=stat**）  
2. 拷贝：

```text
out\bi-data.json  →  （仓库）data\bi-data.json
                    →  （仓库）data\bi-data-YYYY-MM.json   ← 按月份再存一份
```

3. 编辑 `data/months.json`，例如：

```json
["2026-11", "2026-12"]
```

4. 提交并推送到 GitHub（仅结果 JSON，无 Key）→ Pages 自动更新；打开站点点「刷新」或切换「数据月份」。

---

## 页面行为

| 环境 | 行为 |
| --- | --- |
| **https Pages / 本地 http.server** | 自动 `fetch('./data/bi-data.json')`；可用「本机刷新」经桥重拉 |
| **数据月份** | 有选中 `YYYY-MM` 时先试 `./data/bi-data-YYYY-MM.json`，失败回退 `bi-data.json` |
| **months.json** | 可选；存在则填充下拉（并默认选列表最后一项） |
| **file:// 双击** | 无需另开本机 http：开桥后点「本机刷新」；`POST /refresh` 成功后**直接应用响应里的 `bi`** 出图（不读 `./data/bi-data.json`） |

筛选、趋势、语种对比、本机刷新桥（默认 Mode=stat）均保留。  
「产品 ID 明细」表（筛选 / 复制 / CSV）已整段移除；「是否已优化语种」区块 / KPI / 导出亦已移除。  
「本机载入」选文件 / 粘贴 JSON 已移除；本地数据请走 **本机刷新桥** 或上传到 `data/`。

---

## 指标口径

| 指标 | 口径 |
| --- | --- |
| **产品总数** | **跨语种产品去重**。优先 `totals.productUniqueCount` / API month `total`（约 **1139**）；无 totals 时若 JSON 仍含 products 行则回退去重。 |
| **语种总数** | **当前勾选语种不去重合计**（各语种 `count` **相加**）。默认四语（繁/英/韩/泰）；点 **不限语种** 则按已载入 JSON 的 `byLang` 全量相加，副标题为「已载入 N 语… / 全语种…」，不再写死「四语」。**不是**「有数据的语种个数」。可大于产品总数。 |
| **日环比** | 筛选区间内按日 `series.day` 末日相对前日变化率；旁侧迷你折线为区间每日入源量。 |
| **语种勾选** | 顶栏多选；**默认勾选繁/英/韩/泰**；可切 **不限语种**（图表/KPI 跟勾选走），或勾选全列表其它语种。若 JSON 的 `query.lang_id` 只有四语，需用 `config.example.json`→`config.json`（langs 1–20）或「本机刷新」重拉。 |
| **趋势图例快捷** | 「入源趋势」标题下、Chart.js 图例上方：**全选/非全选**（一键全开 ↔ 全关）、**四语**（仅繁中/英/韩/泰，id 2/4/5/8）。与顶栏语种勾选 / KPI / 语种对比 **同一套 `selectedLangs`**，不是仅藏折线。 |

~~是否已优化语种~~、~~不跨语种合计 / 跨语种去重~~、~~分语种卡片~~ 已移除。

---

## 零安装打开（Windows）

双击 `file://` 打开即可（**不必**再开 `python -m http.server`）：先开刷新桥，再点 **本机刷新**。桥的 `POST /refresh` 响应体含完整 `bi`，看板立刻出图；成功后状态为「本机刷新桥」，不会再提示「请用本机 http」。

## 本机刷新桥 + 定时拉数（可选 · Key 永不进网页）

两套能力**可同时用**，Key 只在本机 `secrets\api.key`：

| 能力 | 怎么开 | 作用 |
| --- | --- | --- |
| **本机刷新桥（登录自启·隐藏）** | 本机拉数包 `install-refresh-agent-autostart.bat` | 无黑窗监听 `127.0.0.1`；看板「本机刷新」 |
| **定时拉数（独立任务）** | 本机拉数包 `schedule-fetch.bat` | 每日/每小时写 `out\bi-data.json` + 月归档 |
| 临时前台调试桥 | 本机拉数包 `start-refresh-agent.bat` | 有窗口；关窗即停 |
| 卸载桥自启 | 本机拉数包 `uninstall-refresh-agent-autostart.bat` | 不影响小时拉数任务 |

推荐中文步骤（本机拉数包一次）：

1. 放好 `secrets\api.key`  
2. `install-refresh-agent-autostart.bat`（登录自启隐藏桥）  
3. `schedule-fetch.bat hourly`（可选，独立小时拉数）  
4. 打开本看板 → 选日期 → **本机刷新**

本机拉数包不在本仓库；Key 永不进 Git / Pages。

**Pages 注意**：远程 https Pages 里的 `127.0.0.1` 是**浏览者自己的电脑**。只有在这台电脑上开了刷新桥（且本机有 Key）时按钮才有用；纯远程同事看不到你的 Key，也无法替你拉数。优先在本机用 `file://` 打开看板 +「本机刷新」（响应内嵌 `bi`，无需本机 http）。定时任务写出的 JSON 若要上线，仍需自行上传仓库 `data/`（不要上传 Key）。

## 本地预览（可选 · Python）

```bash
python3 -m http.server 8765
# http://127.0.0.1:8765/
```

## 文件一览

| 路径 | 说明 |
| --- | --- |
| `index.html` | 单页：月份、筛选、KPI、趋势、语种对比；可选「本机刷新」 |
| `data/bi-data.json` | 默认结果（刷新优先） |
| `data/bi-data-YYYY-MM.json` | 按月结果 |
| `data/months.json` | 月份下拉列表 |
| `data/sample-bi-data.json` | 假数据演示 |

## 数据形状摘要

```json
{
  "generatedAt": "2026-12-11T18:00:00+08:00",
  "totals": {
    "productUniqueCount": 1139,
    "langCountSum": 1672,
    "langCountConfigured": 4
  },
  "langs": [{ "langId": 4, "name": "英语", "count": 541 }],
  "series": {
    "day": [{ "period": "2026-12-01", "byLang": { "4": 8, "2": 5, "8": 10, "5": 6 }, "sum": 29 }],
    "month": []
  }
}
```

Key 只放本机 `secrets\api.key`，禁止进网页 / 聊天 / Git / Pages。
