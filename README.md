# 春風駅 / Harukaze Station — 3D Diorama

以單一 HTML 檔案建構的互動式 3D 日系鄉村車站微縮場景（Three.js + WebGL），採用三階卡通著色（Toon Shading）搭配外框描邊（`OutlineEffect`），呈現春季櫻花紛飛的「春風駅（はるかぜ）」鐵道日常。

## 專案特色與功能

- **3D 微縮場景與靜態物件**
  - 懸浮分層地形底座（草地、土壤、黏土、岩層、深層岩石與外露低多邊形岩塊）。
  - 單線鐵道、東西兩側山丘與混凝土隧道口，搭配架空電車線與垂墜電線桿。
  - 混凝土月台（導盲磚、安全護欄、浪板候車棚、時鐘、長椅、藍紅自動販賣機、分類垃圾桶與「はるかぜ / 春風 • Harukaze」站名牌）。
  - 藍綠色人字屋頂木造小站房與「春風駅」站名招牌。
  - 道路與平交道（`止まれ` 標線、黃黑條紋欄杆、交叉警標、交替閃爍紅燈與自動升降柵欄）。
  - 鄉村房舍、高麗菜菜園、10 棵櫻花樹與灌木叢。
- **雙節通勤列車與自動開關門動畫**
  - 列車採 30 秒自動循環：由西側隧道駛出、減速停靠春風駅月台、離站通過平交道並駛入東側隧道，進出隧道時透過局部裁切平面（`localClippingEnabled`）自然隱沒。
  - 每節車廂前後皆設有雙開對拉式車門；停靠月台時，**靠近車站側（`-Z`）的前後車門會平滑左右滑入車廂壁內側的夾層中（維持開啟 2 秒後自動關門）**，隨後發車離站。
  - 車門開啟時透過外牆真實門洞可見車廂內部（日間為深色車廂內部，夜間同步亮起暖黃色車內燈光）。
- **環境動態效果**
  - 460 片使用 `THREE.InstancedMesh` 渲染的飄落櫻花花瓣。
  - 260 顆夜間星空粒子（`THREE.Points`）與路燈／月台燈／車頭燈夜間光暈。
- **互動控制與響應式設計**
  - **滑鼠／觸控操作**：拖曳旋轉視角、滾輪縮放（`OrbitControls`）。
  - **Day / Night**：切換日景與夜景，同步更新背景漸層、環境光與主光源、建築與列車窗燈、車廂內燈、路燈點光源、星空與花瓣色調。
  - **Orbit: On / Off**：切換自動環繞旋轉。
  - **Train**：列車停靠時點擊可立即發車，其餘時段點擊可快速呼叫下一班列車進站。
  - **無障礙與行動裝置支援**：偵測系統 `prefers-reduced-motion` 設定以降低動態效果，並依螢幕寬度自動調整相機視角（窄螢幕 `< 600px` 切換為 `46°` FOV）與工具列版面。

## 專案結構

```text
station/
├── index.html        # 完整應用程式（樣式、UI、Three.js 3D 場景與動畫邏輯）
├── README.md         # 專案介紹、功能與啟動方式
└── ARCHITECTURE.md   # 系統架構、模組說明與資料流程
```

## 啟動方式

本專案為純前端靜態頁面，無需安裝套件或建置步驟；因使用 ES Modules 與 `importmap` 從 jsDelivr CDN 載入 `three@0.160.0`，執行時需保持網路連線，並建議透過本地 HTTP 伺服器開啟：

### 方法一：使用 Python 內建伺服器（建議）

```bash
cd /Users/jasonhuang/Vibe/station
python3 -m http.server 8000
```

啟動後於瀏覽器開啟 `http://localhost:8000/`。

### 方法二：使用 VS Code Live Server

1. 以 VS Code 開啟 `station` 資料夾。
2. 對 `index.html` 按右鍵選擇 **Open with Live Server**。

## 技術堆疊

- **Three.js `0.160.0`**（透過 jsDelivr ES Module CDN 載入）
  - `OrbitControls`：相機軌道控制與阻尼旋轉
  - `OutlineEffect`：卡通風格黑色描邊後處理
  - `BufferGeometryUtils`：依材質合併靜態幾何以降低 Draw Call
- **HTML5 Canvas 2D API**：即時程序化繪製草地、柏油路標線、站名牌、時鐘與光暈貼圖
- **Vanilla CSS / JavaScript (ES Modules)**：毛玻璃控制介面與日夜主題切換
