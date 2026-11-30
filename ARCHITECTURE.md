# 系統架構文件（ARCHITECTURE）

本文件依據 `index.html` 原始碼整理「春風駅 / Harukaze Station — 3D Diorama」的整體架構、模組職責與資料／渲染流程。

## 1. 系統總覽

系統為單頁純前端 3D Web 應用，核心邏輯封裝於 `index.html` 的 `<script type="module">` 中，直接透過瀏覽器原生 `importmap` 載入 `three@0.160.0` 及其官方外掛模組：

- **渲染管線**：`THREE.WebGLRenderer`（啟用反鋸齒、`PCFSoftShadowMap` 軟陰影、`localClippingEnabled`、`SRGBColorSpace`）包覆於 `OutlineEffect` 執行卡通描邊輸出。
- **效能策略**：
  - 靜態場景依材質分桶後，以 `BufferGeometryUtils.mergeGeometries()` 合併為少量 `THREE.Mesh`，大幅減少 Draw Call。
  - 460 片櫻花花瓣以單一 `THREE.InstancedMesh` 批次繪製。
  - 所有貼圖皆於啟動時透過離屏 `<canvas>` 程序化生成，無外部圖片素材請求。
  - 透過固定種子的 Mulberry32 PRNG 確保每次載入皆呈現一致的場景細節。

```mermaid
flowchart TB
  subgraph Init["初始化階段 (Bootstrapping)"]
    PRNG["1. Seeded Random (Mulberry32)"]
    Motion["2. prefers-reduced-motion 偵測"]
    Core["3. Scene / Camera / Renderer / OutlineEffect / OrbitControls"]
    Tex["4. 3-Step Toon Gradient & Canvas 2D 貼圖生成"]
    Mat["5. 材質庫 (materials) & 幾何分桶 (geoBuckets)"]
  end

  subgraph Builders["場景建構層 (Scene Builders)"]
    Static["6. 靜態微縮場景 (staticRoot)\n地形 / 軌道 / 隧道 / 月台 / 站房 / 平交道 / 架空線 / 建築 / 櫻花樹"]
    Train["7. 雙節通勤列車 (trainGroup)\n車體 / 隧道裁切平面 / stationSideDoors / 車頭燈"]
    Petals["8. 櫻花花瓣系統 (InstancedMesh x 460)"]
    Stars["9. 夜間星空 (Points x 260)"]
    Lights["10. 光源系統 (HemisphereLight / DirectionalLight / PointLights)"]
  end

  subgraph Runtime["執行期循環與互動 (Runtime Loop & UI)"]
    UI["12. UI 控制與事件\nDay-Night / Orbit / Train / Resize"]
    Loop["13. requestAnimationFrame 主迴圈 (animate)"]
    Timeline["11. 時間軸更新 (updateTrainAndCrossing)\n30s 循環: 列車位移 / 車門滑動 / 平交道柵欄與閃燈"]
    PetalUpd["花瓣物理更新 (updatePetals)"]
    Render["OutlineEffect.render(scene, camera)"]
  end

  PRNG --> Tex --> Mat --> Static
  Motion --> Core
  Core --> Static & Train & Petals & Stars & Lights
  UI -->|"切換 isNight / isOrbiting / cycleTime"| Timeline
  UI -->|"更新材質發光與燈光強度"| Lights
  Loop -->|"dt, elapsed, cycleTime"| Timeline
  Loop -->|"elapsed, dt"| PetalUpd
  Timeline -->|"更新位置與旋轉"| Train
  Timeline -->|"更新柵欄與閃燈"| Static
  PetalUpd -->|"setMatrixAt"| Petals
  Timeline & PetalUpd --> Render
```

---

## 2. 模組劃分與職責

原始碼依初始化與執行順序分為 13 個功能區段：

| 編號 | 模組名稱 | 核心函式／物件 | 職責說明 |
| --- | --- | --- | --- |
| 1 | 確定性亂數產生器 | `createSeededRandom`, `rand`, `randRange` | 實作 Mulberry32 演算法（種子 `19890412`），供岩塊、山丘、花瓣、樹木與星空使用，確保畫面重現一致。 |
| 2 | 動態偏好偵測 | `reducedMotionQuery`, `prefersReducedMotion` | 讀取並監聽 `prefers-reduced-motion: reduce`，自動停用自動旋轉、減緩花瓣飄落速度並改為常亮平交道警燈。 |
| 3 | 核心渲染與相機控制 | `scene`, `camera`, `renderer`, `effect`, `controls` | 建立透視相機、WebGL 渲染器、`OutlineEffect` 卡通描邊與 `OrbitControls` 阻尼軌道控制。 |
| 4 | 著色表與程序化貼圖 | `createToonGradientMap`, `createGrassTopTexture`, `createRoadTexture`, `createStationBuildingSignTexture`, `createStationNameBoardTexture`, `createClockTexture`, `createGlowTexture` | 產生 3 階 `DataTexture` 卡通階調，以及 6 張 Canvas 2D 紋理（草地／落櫻、道路與 `止まれ`、春風駅招牌、月台站名牌、類比時鐘、夜間光暈）。 |
| 5 | 材質庫與幾何分桶 | `makeToonMat`, `materials`, `geoBuckets`, `addPart` | 管理靜態場景的 `MeshToonMaterial` 與 `MeshBasicMaterial`；`addPart()` 將基本幾何體套用轉換矩陣並正規化為非索引幾何後推入對應材質桶。 |
| 6 | 靜態場景建構器 | `buildTunnelHill`, `buildBench`, `buildCrossingAssembly`, `addSaggingWire`, `buildLampPost`, `buildVillageHouse`, `buildCherryTree`, `staticRoot` | 建構 6.1–6.10 所有靜態設施並於 6.11 透過 `BufferGeometryUtils.mergeGeometries` 合併；同時產出需動態更新的平交道組件（`crossingArms`, `crossingLampMeshes`）與夜間燈具（`nightLampLights`, `nightGlowSprites`）。 |
| 7 | 雙節通勤列車 | `trainClippingPlanes`, `trainMats`, `buildDoorLeaf`, `buildTrainCar`, `stationSideDoors`, `trainGroup` | 建構兩節車廂與連接風擋，透過 `x = ±7.82` 雙裁切平面隱藏隧道內車體；靠站側（`-Z`）採用內縮車體核心（`pocketDepth = 0.06`）與外牆門洞夾層（戶袋）結構，讓前後雙開拉門滑入車廂壁內，並將門組註冊至 `stationSideDoors` 與配置車廂內部開口材質 `cabinInterior`。 |
| 8 | 櫻花花瓣粒子系統 | `petalMesh`, `petalData`, `updatePetals` | 以 `InstancedMesh` 管理 460 片花瓣的位置、風速、正弦擺動與旋轉矩陣，落地後循環重生。 |
| 9 | 夜間星空 | `starField`, `starMat` | 以球座標隨機分布 260 顆星點，日夜切換時調整透明度。 |
| 10 | 場景光源 | `hemiLight`, `dirLight` | 配置半球環境光與投射 2048×2048 陰影的主方向光。 |
| 11 | 列車與平交道時間軸 | `CYCLE_DURATION`, `cycleTime`, `updateTrainAndCrossing` | 以 30 秒為一個週期，驅動列車進離站位置、靠站側車門開關、平交道柵欄角度與交替閃爍紅燈。 |
| 12 | UI 控制與響應式處理 | `applyDayNightState`, `updateOrbitState`, `handleResize`, 按鈕監聽器 | 處理日夜切換、自動環繞開關、呼叫／發車控制與視窗尺寸變更時的相機 FOV 調整。 |
| 13 | 主動畫迴圈 | `clock`, `animate` | 每幀計算 `dt`（上限 `0.1s`）與累積時間，依序推進 `cycleTime`、更新列車／平交道與花瓣、更新 `OrbitControls` 並呼叫 `effect.render()`。 |

---

## 3. 核心資料流程

### 3.1 幾何建構與批次合併流程

```text
基本幾何體 (unitBox / unitCyl / unitCone / unitSphere)
  └─▶ addPart(bucketKey, geo, pos, rot, scale)
        ├─ 套用 Matrix4 變換
        ├─ 轉為 non-indexed 並補齊 UV
        └─ 存入 geoBuckets[bucketKey]
              └─▶ BufferGeometryUtils.mergeGeometries(list)
                    └─▶ 建立單一 Mesh(merged, materials[key]) 加入 staticRoot
                          └─▶ 釋放暫存子幾何 (g.dispose())
```

### 3.2 列車與平交道時間軸（30 秒週期）

`cycleTime` 於主迴圈中持續遞增並以 `CYCLE_DURATION = 30.0` 取餘數，所有動態物件皆由 `updateTrainAndCrossing(cycleTime, elapsed)` 以純函式方式計算當幀狀態（便於「Train」按鈕直接跳轉 `cycleTime` 而無殘留狀態）：

| 時間區間 (`cycleTime`) | 列車狀態 (`trainGroup.position.x`) | 靠站側車門 (`stationSideDoors`) | 平交道狀態 (`crossingArms` / `crossingLampMeshes`) |
| --- | --- | --- | --- |
| `0.0s – 2.0s` | 隱藏於西側隧道（`-12.2`） | 關閉（`0.0`） | 柵欄升起、警燈熄滅 |
| `2.0s – 4.0s` | 隱藏於西側隧道（`-12.2`） | 關閉（`0.0`） | `2.0s` 警燈開始交替閃爍；`2.5s – 4.2s` 柵欄平滑放下 |
| `4.0s – 10.5s` | 由 `-12.2` 以 `easeOutCubic` 減速進站至 `-2.0` | 關閉（`0.0`） | 柵欄全閉、警燈持續閃爍 |
| `10.5s – 10.7s` | 停妥於月台（`-2.0`） | 關閉（`0.0`） | 柵欄全閉、警燈持續閃爍 |
| `10.7s – 11.4s` | 停靠月台（`-2.0`） | `smoothstep` 左右拉開（`0 → 1`） | 柵欄全閉、警燈持續閃爍 |
| `11.4s – 13.4s` | 停靠月台（`-2.0`） | **維持全開 2.0 秒**（`1.0`） | 柵欄全閉、警燈持續閃爍 |
| `13.4s – 14.1s` | 停靠月台（`-2.0`） | `smoothstep` 平滑關閉（`1 → 0`） | 柵欄全閉、警燈持續閃爍 |
| `14.1s – 15.0s` | 停靠月台準備發車（`-2.0`） | 關閉（`0.0`） | 柵欄全閉、警燈持續閃爍 |
| `15.0s – 22.5s` | 由 `-2.0` 以 `easeInQuad` 加速離站，通過平交道進入東側隧道（`+12.2`） | 關閉（`0.0`） | `22.0s – 23.6s` 柵欄升起；`23.4s` 警燈熄滅 |
| `22.5s – 30.0s` | 重置於西側隧道外（`-12.2`，`visible = false`） | 關閉（`0.0`） | 恢復平靜等待下一週期 |

### 3.3 狀態與互動資料流

- **日夜模式 (`isNight`)**：點擊 `#btn-mode` 後呼叫 `applyDayNightState()`，一次同步更新：
  1. DOM：`body.classList.toggle('night', isNight)`（切換 CSS 變數與背景漸層）及按鈕圖示文字。
  2. 環境光源：`hemiLight`、`dirLight` 顏色與強度。
  3. 材質發光：`materials.windowLit`、`materials.lampBulb`、`trainMats.windowGlass`、`trainMats.cabinInterior`、`trainMats.headlight`。
  4. 夜間輔助元件：`nightLampLights`、`nightGlowSprites`、`trainHeadLight`、`trainHeadlightGlows`、`starMat.opacity`、`petalMat.color`。
- **手動呼叫／發車 (`#btn-train`)**：依目前 `cycleTime` 直接調整週期指標：
  - 若列車停靠中（`10.2s ≤ cycleTime < 14.8s`）：跳至 `14.9s`（車門關閉並準備離站）。
  - 若列車未進站或已離去（`cycleTime < 2.5s` 或 `> 22.0s`）：跳至 `2.6s`（觸發平交道放下與列車進站）。
  - 其餘區段：跳至 `3.8s`（即將駛出隧道）。

---

## 4. 關鍵空間座標參考

| 物件 | 世界座標 (`x`, `y`, `z`) | 備註 |
| --- | --- | --- |
| 地形底座頂面 | `x ∈ [-10, 10]`, `y = 0`, `z ∈ [-5.5, 5.5]` | 寬 `20`、深 `11` |
| 鐵道中心線 | `z = -0.3` | 沿 `X` 軸貫穿東西兩側 |
| 東西隧道口／裁切平面 | `x = ±7.85`（裁切於 `x = ±7.82`） | 列車超出此範圍自動裁切隱藏 |
| 月台主體 | 中心 `(-2.0, 0.42, -1.55)`，`z ∈ [-2.15, -0.92]` | 位於軌道北側（`-Z`），對應列車靠站側車門 |
| 車站站房 | `(-4.85, 0, -3.25)` | 連接月台西側斜坡與剪票口 |
| 道路與平交道 | `x = 3.2`, `z ∈ [-5.5, 5.5]` | 兩座柵欄機座位於 `(1.82, -1.22)` 與 `(4.58, 0.62)` |
| 列車停靠中心 | `trainGroup.position = (-2.0, 0.18, -0.3)` | 兩節車廂偏移 `±1.56`，單節長 `2.95`、寬 `0.84` |
