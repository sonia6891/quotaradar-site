# 額度雷達 QuotaRadar 官網

額度雷達（QuotaRadar）App 的介紹網頁，預計用 GitHub Pages 公開在 https://quotaradar.pocketjoystudio.com/ （`CNAME` 檔不要刪；pocketjoystudio.com 是工作室共用網域，這裡只用 quotaradar 子網域）。這個 repo 只有網頁檔案（HTML、CSS、圖片），沒有 App 的程式。App 本身在 `D:\dev\ai-quota`。

| 網址 | 內容 |
|---|---|
| `/` | 繁體中文（第一次來會照瀏覽器語言轉到簡中、英文、日文或韓文版） |
| `/zh-hans/` | 简体中文 |
| `/en/` | English |
| `/ja/` | 日本語 |
| `/ko/` | 한국어 |
| `/privacy/` | 隱私權政策（中英對照） |
| `/support/` | 支援與常見問題（中英對照） |

- 首頁和功能總覽（五個語言的 `index.html`、`features.html`）用 `assets/v2.css`；三篇文章（`ai-usage-*.html`、`avoid-hitting-ai-limits.html`）和隱私權、支援頁還是用 `assets/style.css`。沒有外部字型、沒有追蹤碼、不需要 build。
- 截圖（`assets/shots/`）、首屏手機圖（`assets/img/hero-*.jpg`）來自 App repo 的 `store/screenshots/ios/`（各語言子資料夾），縮成 540 寬 JPEG。分享預覽圖是 `assets/img/og-*.jpg`（1200×630）。
- 隱私權政策、支援頁是從 App repo 的 `site/privacy/index.html`、`site/support/index.html` 原文照搬（只多加 favicon）。App 改了政策，要把新的檔案複製過來，不要自己改字。
- 舊網址 → 新網址：
  - https://sonia6891.github.io/quotaradar-app/ → https://quotaradar.pocketjoystudio.com/
  - https://sonia6891.github.io/quotaradar-app/privacy/ → https://quotaradar.pocketjoystudio.com/privacy/
  - https://sonia6891.github.io/quotaradar-app/support/ → https://quotaradar.pocketjoystudio.com/support/
  - App 裡的隱私權政策連結（`src/core/purchases.ts` 的 `PRIVACY_URL`）還指向舊網址；換網址時 App 和 App Store Connect 的隱私權政策／支援網址要一起改。

## 數字從哪裡來（App 改了，這裡要一起改）

| 網頁上的數字 | 來源（`D:\dev\ai-quota`） |
|---|---|
| 完整版 NT$199（只寫在繁中版；其他語言只寫「一次買斷」） | `store/listing.md:10`、`src/app/paywall.tsx:25` |
| 沒有免費版：試用 3 天後鎖住，一次買斷才能繼續用（1.2 起；1.3.1 起沒有年訂閱、沒有電腦版） | `src/core/gating.ts`、`src/core/plans.ts`、`store/listing.md` 開頭 |
| 完整版免費試用 3 天 | `src/core/gating.ts:11`（`TRIAL_DAYS`） |
| 剩 20%、5% 時通知 | `src/core/forecast.ts:106`（`LOW_LEVELS`）、`store/listing.md:55` |
| 7 天統計 | `store/listing.md:69`、`src/i18n.ts:343` |
| 三種外觀主題 | `store/listing.md:72-73` |
| 支援的 AI（35 家，其中 30 家標 β 測試中） | `src/core/providers/index.ts`（12 家）＋`src/core/providers/more.ts`（23 家）；`beta: true` 的是 β |
| App Store ID 6836609602 | `config/brand.json` |

1.0.2 到 1.1 有過「免費版最多 3 家」，1.2 起拿掉了；網頁不要再寫免費版。

## 上架、改版時要改的地方

- **Google Play**：五個語言的首頁和功能總覽都已經放可以按的 Google Play 按鈕，並寫「iPhone・Android」。如果 Google Play 其實還沒公開，要先把按鈕和這幾句拿掉。
- App Store 按鈕：繁中連台灣商店、英文連美國商店，簡中／日文／韓文用 `https://apps.apple.com/app/id6836609602`（會自己轉到使用者所在地區）。
- 改價格、免費額度、試用天數、支援的 AI：照上表找到 App 的新數字，五個語言一起改。
- 搜尋用的地方也要一起改：五個首頁 `<head>` 裡的兩段 JSON-LD（App 資料、常見問題；常見問題要跟頁面上的問答一字不差，價格 `offers` 只放繁中版）、功能總覽的常見問題 JSON-LD、根目錄的 `llms.txt`（給 AI 搜尋看的 App 簡介）。新增或改網址時，`sitemap.xml` 也要加，首頁和功能總覽要附上五個語言的對照連結。
- 如果 Google Play 其實還沒公開，首頁 JSON-LD 的 `downloadUrl`／`sameAs` 和 `llms.txt` 裡的 Google Play 也要拿掉。
