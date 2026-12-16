# 入源库监控看板（GitHub Pages · 共享主机）

Live：**https://jinxiu-wq.github.io/YUANKU/**  
仓库：[Jinxiu-wq/YUANKU](https://github.com/Jinxiu-wq/YUANKU)

浏览器**只读** `data/bi-data.json`。**无 API Key、无 Cookie、无 Authorization 输入。**

---

## 同事（零下载）

1. 打开 https://jinxiu-wq.github.io/YUANKU/  
2. 点 **「查询」**（重载已发布的 JSON）  
3. 无需安装脚本；忽略「主机高级」

---

## 业主机（保持开机）

在本机 `local-source-fetch`（Library zip，勿进本仓库）：

1. `secrets\api.key` + `config.json`  
2. 克隆本仓库，配置 `publish.config.json` → `repoDir`  
3. `schedule-fetch.bat hourly-publish`（定时拉数并 push `data/`）  
4. 可选：`install-refresh-agent-autostart.bat`  
5. 手动：`publish-to-pages.bat fetch`

看板 **「查询」**：Pages 上只重载本仓库已发布 JSON。  
**「主机高级」**：默认收起，仅业主机调试本机桥。

---

## 仓库布局（Pages = `main` / root）

```text
YUANKU/
  index.html
  README.md
  data/
    bi-data.json
    bi-data-YYYY-MM.json
    months.json
    sample-bi-data.json
```

**禁止提交**：`api.key`、secrets、Cookie、含 Authorization 的日志。

### Pages 设置（若站点未开）

Settings → Pages → Deploy from a branch → **`main`** → **`/ (root)`** → Save。

---

## 指标口径（摘要）

| 指标 | 口径 |
| --- | --- |
| 产品总数 | 跨语种去重 |
| 语种总数 | 当前勾选语种 count 相加（默认繁/英/韩/泰） |
| 日环比 | 筛选区间末日相对前日 |

Key 只放业主机 `secrets\api.key`，永不进本仓库 / Pages / 聊天。
