# 顏柏羽 — Frontend Engineer

> 專注 **React / Next.js** 生態系的前端工程師｜曾任團隊唯一前端，獨立交付 **4 個企業級監控與備份平台（0→1）**。  
> 擅長元件系統模組化、大量即時數據效能優化，以及 **Vitest / Playwright / MSW** 自動化測試導入。

📍 **台灣屏東（接受遠端工作）** ｜ 📧 **[z82529371@gmail.com](mailto:z82529371@gmail.com)**

---

## 核心亮點（At a Glance）

- **0→1 獨立交付能力**：曾擔任團隊唯一前端工程師，獨立完成 4 個企業級平台架構設計、開發與上線。
- **效能與品質兼顧**：實作虛擬列表（Virtualization）與狀態切分解決大量即時數據卡頓，並導入 Vitest / Playwright / MSW 自動化測試。
- **100% AI 協作與規格驅動開發**：開發前透過領域詞彙表與架構決策紀錄（ADR）對齊前後端規格與 Edge Case，將防呆做在實作前。
- **產品與用戶思維**：經營 2,000+ 追蹤者情報社群，並從真實使用者痛點出發獨立開發雙向檢索資料庫應用。

---

## Skills（技術棧）

| 領域 | 核心技術與工具 |
| :--- | :--- |
| **Frontend Core** | `React.js` `Next.js` `JavaScript (ES6+)` `HTML5` `CSS3` `SCSS` `RWD` |
| **UI & Visualization** | `MUI` `MUI DataGrid` `Bootstrap 5` `ECharts` `Chart.js` `react-konva` `i18n` |
| **State & Forms** | `React Query` `Zustand` `React Hook Form` `Zod` |
| **API & Real-time** | `RESTful API` `GraphQL` `WebSocket` `Server-Sent Events (SSE)` |
| **Testing & Workflow** | `Vitest` `Playwright` `MSW` `Storybook` `Git / GitHub` `Spec-Driven & 100% AI 協作` |
| **Back-end & DB** | `Node.js` `Express.js` `MySQL` `PHP` `phpMyAdmin` |

---

## Work Experience（工作經歷）

### 前端工程師｜雲沛科技股份有限公司
`Sep 2024 – Mar 2026（1 年 7 個月）` ｜ 台北市

- **0→1 產品獨立交付**：擔任團隊唯一前端工程師，主導完整開發生命週期，準時交付 **4 個企業級監控與備份平台**。
- **元件系統模組化**：導入 **MUI** 並建立統一元件規範，模組化重用登入、表單與複雜 **MUI DataGrid** 表格，維持跨系統操作一致性並降低開發冗餘。
- **大量即時數據效能優化**：針對後台大量即時資料渲染造成的卡頓，透過**虛擬列表（Virtualization）**、狀態切分與高效資料流管理，顯著降低系統延遲。
- **自動化測試防呆**：主動導入 **Vitest、Playwright 與 MSW** 建立自動化測試流程，確保單人開發下的系統穩定度並降低後續維護成本。
- **跨端規格對齊**：開發前即與後端對齊 **RESTful API、GraphQL、WebSocket 與 SSE** 規格及異常邊緣情境（Edge Case），減少來回修改。

### 倉儲物流人員｜群創光電股份有限公司
`Jul 2019 – Sep 2022（3 年 3 個月）` ｜ 台南市

- **流程防呆與數據管理**：負責產線物料調度、供應鏈排程與瑕疵品盤點，確保帳物一致並協助產線降低非預期停工時間。
- **跨部門溝通協作**：擔任產線與物流單位間的溝通窗口，累積嚴謹的專案節奏控管與異常排查習慣。

---

## Featured Projects（精選專案）

### 1. Official髭男dism LIVE ARCHIVE｜雙向現場演出檔案庫
`Sep 2026 – Present` ｜ **獨立開發（Static-First PWA）**

[![Live Demo](https://img.shields.io/badge/Live_Demo-Cloudflare_Workers-F38020?style=for-the-badge&logo=cloudflareworkers&logoColor=white)](https://higedan-setlist.higedan-live.workers.dev/#/)
[![GitHub Repo](https://img.shields.io/badge/GitHub-higedan--setlist-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/z82529371/higedan-setlist)

<img src="assets/higedan-live-archive.jpg" width="760" alt="Official髭男dism LIVE ARCHIVE 首頁預覽" />

- **解決痛點**：過往演出歌單散落於社群貼文與零散筆記，樂迷難以交叉追查特定歌曲的歷年登場軌跡與巡演限定編曲差異。
- **靜態優先與雙向檢索架構**：採用零後端純靜態架構與 **PWA 離線快取**，收錄 2012 年至今 **555 場公開演出、108 首原創曲目、315 處歷史場館**，支援**繁中／日／英／韓四語系跨語檢索**與「歌曲 ↔ 場次」即時互查。
- **Setlist Diff 與編譯管線**：設計「共識模板＋場次差異（Diff）」演算法自動比對巡演定番與輪換曲目，透過結構化 JSON 與 `sync-data.mjs` 編譯前端靜態資料包。
- **互動視覺與離線票夾**：實作日本 47 都道府縣與海外巡演動態地圖、出勤排行榜，以及純瀏覽器本地運算的個人巡演票夾（支援一鍵匯出 540px 紀念明信片 PNG）。
- **技術棧**：`React` `JavaScript (ES6+)` `PWA` `i18n (4 語系)` `Canvas / PNG 匯出` `Cloudflare Workers` `pnpm` `100% AI 協作`

---

### 2. 只欠東風｜麻將主題線上平台（EastWind）
`Aug 2024 – Sep 2024` ｜ **四人協作（負責首頁、主視覺、多元登入與會員中心全模組）**

[![YouTube Demo](https://img.shields.io/badge/YouTube-解說影片-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://www.youtube.com/watch?v=ShKpGRHOTjE&feature=youtu.be)
[![GitHub Repo](https://img.shields.io/badge/GitHub-EastWind-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/z82529371/EastWind)

<img src="assets/eastwind.jpg" width="760" alt="只欠東風（EastWind）首頁預覽" />

- **主視覺與共用介面**：統籌網站色彩與字體規範、製作 Loading 動畫，並完成首頁動態呈現、Header / Footer 及全模組 RWD 切版與 Figma 設計。
- **多元身分驗證**：實作帳號密碼登入、**Google / LINE 第三方登入**、註冊與忘記／重設密碼（含信箱驗證流程）。
- **會員中心全功能**：開發個人資料檢視與修改（表單驗證、大頭貼、信用卡管理）、訂桌紀錄（多狀態篩選排序、取消訂桌郵件通知）、揪團紀錄、我的最愛與優惠券領取／新會員自動發放。
- **後端 API 與資料庫**：負責對應模組之 RESTful API 路由設計、Node.js 資料串接與 MySQL 資料表設計。
- **技術棧**：`React` `Next.js` `JavaScript (ES6+)` `HTML5 / CSS3` `Bootstrap 5` `Node.js` `MySQL`

---

## Community & Education（社群與學歷）

- **Official髭男dism 粉絲情報社群經營**（`Oct 2024 – Present`）：透過演唱會速報與歌詞解析自然累積 **2,000+ 活躍同好追蹤**，培養對資訊架構、排版配色與使用者痛點的敏銳度。
- **中信科技大學｜資訊工程系 學士**（`Jul 2019 – Jul 2023`）
