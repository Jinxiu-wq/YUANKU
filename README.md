# YUANKU · 单页入源库监控看板

Live（可选）：https://jinxiu-wq.github.io/YUANKU/

## 最稳打开方式（推荐）

Chrome 从 **GitHub Pages（公网 https）** 访问 **本机/局域网 http 桥** 常被「本地网络访问」拦截，即使站点权限已允许也可能失败。

**请用桥同源看板（绕过该限制）：**

- 本机：先起桥，再打开 **http://127.0.0.1:8766/dashboard/**
- 机主桥：机主 `0.0.0.0:8766` 在线后，同事打开 **http://机主LAN:8766/dashboard/**

`START.bat` 已改为自动打开上述本机地址。

---

## 两种同事用法

### A) 本机 Key + 本机桥

1. 解压 `colleague-local-fetch.zip`，放好 `secrets\api.key`
2. 双击 **`START.bat`**
3. 在打开的 **http://127.0.0.1:8766/dashboard/** 点「查询」（Mode both）

### B) 不配 Key · 机主 LAN 桥

1. 机主桥在线（`bindHost=0.0.0.0`，Mode both）
2. 同事打开 **http://机主IP:8766/dashboard/**（Pages 顶栏切「机主桥」易被 Chrome 拦，不推荐）
3. 点「查询」

### 状态栏

| 显示 | 含义 |
| --- | --- |
| 本机桥·实时 / 机主桥·实时 | 刚经桥拉取 |
| 归档兜底（非小时最新） | 桥失败或被拦截；线上旧 JSON ≠ 小时任务最新 |

网页与仓库：**无 API Key**。
