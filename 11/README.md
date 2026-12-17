# 軟體工程 · 期末統整

115 學年上學期「軟體工程」課程的期末統整網站，收錄 `_se`（課程筆記）與 `_sehw`（作業成果）兩個資料夾的一學期學習成果。

## 開啟網站

https://wuulu.github.io/sefinal/#course


這是一個純靜態單頁網站，不需要安裝任何套件，也不需要伺服器。用瀏覽器開啟 `index.html` 即可看到完整內容。

若想用本機伺服器預覽，可在這個資料夾執行：

```bash
npx serve .
```

或在 Python 環境下執行：

```bash
python -m http.server 8000
```

然後開啟 <http://localhost:8000>。

## 網站內容

| 區塊 | 說明 |
| --- | --- |
| 作業成果 | 以卡片呈現 `_sehw` 的 01–13 號作業與 `lean-minilib`，可依前端、後端、工具、文件分類篩選。 |
| 課程筆記 | 統整 `_se` 的 Docker 容器化、Rust 三層測試（13 項單元、8 項系統、8 項 E2E）與 Git 版本控制。 |
| 技能圖譜 | 以進度條呈現前端、後端、測試、部署與形式化驗證等能力的累積。 |
| 學習歷程 | 從 HTTP 協定、選課系統、記帳應用，到 Cloudflare 部署、Agent 設計與 Lean 證明的時間軸。 |

## 資料來源

- `_se/06`：Docker 容器化筆記與 docker-compose 微服務範例（api-node、nginx、service-python、service-rust、web）
- `_se/07`：Rust axum 記帳伺服器與單元／系統／E2E 三層測試
- `_se/test`：Git branch 筆記
- `_sehw/01`：minicurl，以 Node.js 標準庫實作的輕量 HTTP 工具
- `_sehw/02`：大學選課系統，三種角色與 Bearer Token API
- `_sehw/03`：wuulu 記帳，純前端 localStorage 應用
- `_sehw/06`、`_sehw/08`：大型前端專案與時光二手交易平台
- `_sehw/09`–`_sehw/11`：抽籤系統、npm 套件封裝與案件解說報告
- `_sehw/12`：Agent 系統設計（HITL、沙箱、Prompt Injection 防護、Observability 與 Evals）
- `_sehw/13`、`_sehw/lean-minilib`：Lean 定理證明與不依賴 Mathlib 的函式庫

## 檔案結構

```text
11/
├── index.html   期末統整網站（HTML、CSS、JavaScript 全在單一檔案）
└── README.md    本說明文件
```

## 技術

HTML5、CSS3（CSS 變數、Grid / Flexbox、漸層、動畫、media query）、原生 JavaScript（IntersectionObserver、資料篩選、計數動畫）。沒有任何外部套件與依賴。

