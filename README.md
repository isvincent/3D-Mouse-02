# 🖱️ i滑鼠｜3D 拆解實驗室

以可拆解的 3D 模型認識光學滑鼠。從手指按下的那一刻，到螢幕上的游標移動——在實驗中探索光學感測器、微動開關與滾輪編碼器。

> 原始檔：`滑鼠介紹2.html`

## ✨ 功能特色

- **結構拆解**：8 個零件（上殼與掌托、左右鍵帽、滾輪與編碼器、微動開關、電路板與控制晶片、光學感測模組、電池與電源、底殼與鼠腳），3D 模型上的編號熱點可直接點選；拆解滑桿與「播放拆解／組裝」動畫、「看底部」視角。
- **原理實驗**：切換 CPI（400～3200）、桌面材質（滑鼠墊／玻璃）、傳輸方式（USB／2.4 GHz／藍牙）、感測器高度；在模擬區拖曳或用方向鍵移動，觀察前後影像幀、X／Y 計數、按鍵與捲動訊號。
- **操作指南**：連線方式、單擊／雙擊／拖曳／捲動、Windows 11 設定與故障排除、常見滑鼠類型。
- **自我檢測**：5 題測驗，附解說。
- **學習進度**：自動記錄已探索零件、實驗次數與最佳成績（存在瀏覽器 localStorage）。
- **請教助教**：依目前分頁給出實驗提示；可開關音效。
- **無 WebGL 時**仍可使用零件說明、模擬與測驗。
- **完全離線**：Three.js 已打包在 `js/app.js` 內，不依賴任何 CDN。

## 🛠️ 本次優化內容

| 項目 | 說明 |
| --- | --- |
| 檔案結構 | 單一 HTML（約 575 KB）拆成 `index.html`、`css/style.css`、`js/app.js`；HTML 只剩約 9 KB，樣式與程式可被瀏覽器獨立快取 |
| 文件結構 | 補上完整的 `<head>`／`<body>` 標準結構 |
| RWD | 新增手機橫向左右並排、超小螢幕（≤ 360px）單欄、大螢幕（≥ 1600px）放寬、瀏海安全區、`dvh` 動態高度、觸控按鈕 44px |
| 列印 | 列印時隱藏 3D 與按鈕，保留教學文字 |
| SEO／分享 | 加入 Open Graph、theme-color |
| 授權 | Three.js MIT 授權聲明保留於 `js/app.js` 檔頭 |

## 🚀 上傳到 GitHub 並發佈成網站（GitHub Pages）

### 方法 A：網頁操作（不需安裝任何軟體）

1. 登入 GitHub，按右上角 **＋ → New repository**，Repository name 填 `mouse-teardown-lab`，選 **Public**，按 **Create repository**。
2. 在新倉庫頁面點 **uploading an existing file**，把本資料夾**裡面的所有檔案與資料夾**（不是資料夾本身）拖曳上去，按 **Commit changes**。
   > `.nojekyll`、`.gitignore` 是隱藏檔，若拖曳時沒帶上，可在 GitHub 上用 **Add file → Create new file** 建立（`.nojekyll` 內容留空即可）。
3. 進入 **Settings → Pages**，Source 選 **Deploy from a branch**，Branch 選 `main`、資料夾選 `/ (root)`，按 **Save**。
4. 約 1～2 分鐘後，網址會是：`https://<你的帳號>.github.io/mouse-teardown-lab/`

### 方法 B：使用 Git 指令

```powershell
cd mouse-teardown-lab
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/<你的帳號>/mouse-teardown-lab.git
git push -u origin main
```

推送後同樣到 **Settings → Pages** 啟用。

## 💻 在本機預覽

Service Worker 只能在 `http://localhost` 或 `https://` 下運作，直接雙擊 `index.html` 會看不到 PWA 功能。請在本資料夾執行：

```powershell
python -m http.server 8000
```

再用瀏覽器開啟 <http://localhost:8000/>。（也可用 VS Code 的 Live Server 擴充功能。）

## 📱 PWA（安裝成 App、離線使用）

- **安裝**：Chrome／Edge 網址列右側會出現「安裝」圖示，頁面上方也會跳出「安裝」提示；Android 可用選單 →「加到主畫面」；iPhone／iPad 請用 Safari 的 **分享 → 加入主畫面**。
- **離線**：第一次連網開啟後，網站檔案會存入快取，之後沒有網路也能開啟。
- **發佈新版本**：修改內容後，請把 `sw.js` 第一行附近的 `const VERSION = 'v1';` 改成 `'v2'`（依序遞增），使用者下次開啟時會收到「網站已更新」提示。

## 📐 RWD 響應式設計

| 裝置 | 版面 |
| --- | --- |
| 手機直向（≤ 700px） | 3D 舞台在上、操作面板在下，單欄捲動 |
| 手機橫向（高度 ≤ 500px） | 3D 舞台與面板左右並排，舞台高度隨視窗調整 |
| 平板（701～930px） | 舞台與 315px 側欄並排 |
| 桌機（> 930px） | 舞台與 360px 側欄並排 |
| 大螢幕（≥ 1600px） | 版面放寬到 1560px，側欄 420px |

另外支援：瀏海／動態島安全區（`viewport-fit=cover` + `env(safe-area-inset-*)`）、手機網址列伸縮（`100dvh`）、觸控裝置加大按鈕、「減少動態效果」系統設定。

## 📁 檔案結構

```
mouse-teardown-lab/
├── index.html              # 首頁（頁面結構）
├── manifest.webmanifest    # PWA 設定
├── sw.js                   # Service Worker（離線快取）
├── css/
│   └── style.css           # 原始樣式 + RWD 強化
├── js/
│   ├── app.js              # 主程式（含 Three.js 打包）
│   └── pwa.js              # 註冊 Service Worker、安裝／更新提示
├── icons/                  # App 圖示
├── .nojekyll
├── .gitignore
└── README.md
```

## 🧰 使用技術

[Three.js](https://threejs.org/)（MIT，已打包）· Web Audio API · localStorage · 原生 HTML／CSS／JavaScript

## 📚 教學資料來源

- Agilent 光學位移感測器規格書（ADNS-2051）
- Microsoft 支援：變更滑鼠設定
- Logitech M185 無線光學滑鼠技術規格
