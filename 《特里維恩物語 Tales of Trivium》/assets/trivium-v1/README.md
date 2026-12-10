# 《特里維恩物語》獨立美術 v1

每個檔案只含一個可單獨使用的元件。PNG 保留透明原畫；WebP 用於網頁，僅移除多餘透明邊緣、等比縮小，不以放大低解析圖充數。尺寸、重量及透明邊界資料見 [manifest.json](manifest.json)。

| 元件 | PNG 原稿 | WebP 網頁版 | 裝配方式 |
|---|---|---|---|
| 正文角飾 | [1254×1254](reading-corner.png) | [382×390](reading-corner.webp) | 固定比例、鏡射用於四角 |
| 手札角飾 | [1254×1254](journal-corner.png) | [285×273](journal-corner.webp) | 固定比例、鏡射用於四角 |
| 邊飾 | [1374×1145](rail.png) | [600×38](rail.webp) | 只沿長軸重複，垂直版轉 90° |
| 羊皮紙細紋 | [1254×1254](paper.png) | [768×768](paper.webp) | 疊於暖象牙底色，可平鋪 |
| 標題牌 | [2172×724](title.png) | [1500×383](title.webp) | 文字放中間 55% 寬 |
| 頁籤 | [2172×724](tab.png) | [450×99](tab.webp) | 一張只放一個頁籤；文字放中間 65% |
| 行動按鈕 | [2172×724](button.png) | [660×206](button.webp) | 文字放中間 65% 寬 |
| 思考雲朵 | [1881×836](thought.png) | [1080×482](thought.webp) | 固定比例，供短提示 |
| 分隔線 | [2172×724](divider.png) | [1500×132](divider.webp) | 等比使用，不延展 |
| 工具列底板 | [724×2172](toolbar.png) | [162×628](toolbar.webp) | 桌面直向，圖示另由 HTML 裝配 |

在本機 Chromium 以 1440、390、320 CSS px 檢查正文和人物手札的長短內容，共 12 種版面。素材外形、文字安全區、頁籤、載入與溢出均已檢查；這不是 LunaTalk 實機整合或 GitHub Pages 部署證明。
