# CMSI

SideProject - 建立網站

2021 年 10 月開始製作、2023 年 2 月加上自動部署的公司形象網站，網站名稱為「奇茂系統整合有限公司」。純靜態 HTML 頁面，以 Bootstrap 5.1.1 官方範例「Pricing」的版型為基礎改成（`pricing.css`、頁首的 Hugo `generator` 標記都來自該範例）。

## 功能

網站有五個頁面，頁首導覽列與頁尾在每頁都相同：

| 頁面 | 內容 |
|---|---|
| `index.html` 首頁 | 橫幅圖片，以及「雲應用整合」「基礎架構網路」「儲存系統」「資安應用」「AI大數據」五個解決方案圖示，下方連到解決方案頁 |
| `about.html` 公司簡介 | 一張圖片 |
| `product.html` 產品資訊 | 只有標題與一個空白的 4×4 表格 |
| `solution.html` 解決方案 | 一張解決方案圖片與同樣五個解決方案圖示 |
| `contact.html` 聯絡我們 | 地址、Email、電話文字與一張地圖圖片 |

頁尾列出服務專線與版權年份（2021）。

## 使用方式

不需要建置，直接把整個資料夾放到任何靜態網站主機即可。

`.github/workflows/` 裡的 GitHub Actions 會在推送到 `main` 分支（或對 `main` 開 Pull Request）時，把根目錄原封不動部署到 Azure Static Web Apps，部署權杖放在 GitHub Secrets。

本機預覽建議用靜態檔案伺服器在專案根目錄開啟，例如：

```bash
python3 -m http.server 8000
```

## 環境需求

- 任一靜態網站主機；不需要後端或資料庫。
- Bootstrap 5.1.1 的 CSS 與 JS 已放在 `assets/dist/`，不依賴 CDN；頁面目前只引用 CSS，沒有載入任何 JavaScript。

## 使用前注意

- 每頁引用 Bootstrap 的路徑是 `../assets/dist/css/bootstrap.min.css`。2023-02-16 把頁面從 `pricing/` 資料夾搬到根目錄後沒有改這個路徑。放在網站根目錄時瀏覽器會把它解析成 `/assets/...`，所以還能正常載入；但如果網站放在子路徑底下，或直接雙擊用 `file://` 開啟，就會找不到樣式表。
- `index.html` 的橫幅圖片路徑用了反斜線（`./image\首頁-Banner 1.jpg`），建議改成正斜線。
- 圖片檔名含空白與中文（例如 `1090 1.jpg`、`地圖-01 1.jpg`），部分主機或工具處理這類檔名時可能出問題。
- 「公司簡介」「產品資訊」頁面內容尚未完成：前者只有一張圖，後者是空白表格。（待作者補充：這兩頁預計放的內容）
- `image/` 中的 `Cisco-1-1280x620 1.jpg`、`Hewlett_Packard_Enterprise_logo 1.jpg`、`Z Cables彩色 1.jpg`、`logo_01 1.jpg` 目前沒有任何頁面使用。
- 聯絡資訊（地址、Email、電話）直接寫在 `contact.html` 與各頁頁尾的 HTML 裡，資料變動時要逐頁修改。
- 頁首的 `meta author` 仍是 Bootstrap 範例的作者資訊，`meta description` 是空的。
- 頁尾版權年份寫死為 2021。
