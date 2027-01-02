# Leo 3D Viewer — 專案架構與防雷維護手冊

> **定位**：本文件是 [Leo 3D Viewer.html](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/Leo%203D%20Viewer.html) 的權威架構地圖與耦合防雷參考。
> 所有程式碼定位均採「**精確符號名稱＋參考行號**」雙重錨定；動手修改前請先閱讀根目錄 [AGENTS.md](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/AGENTS.md) 紅線，再依任務查閱對應章節。

- **唯一原始碼**：`Leo 3D Viewer.html`（單檔離線 CAD 3D 檢視器，9,418 行、12,045,573 bytes）
- **支援格式**：`.STEP` / `.STP` / `.IGES` / `.IGS`（內建 OpenCASCADE WASM 解析器 `occt-import-js@0.0.22`）
- **開發環境備註**：目前工作目錄尚未初始化 Git，無建置流程（無 Vite / Node.js / Tailwind CDN），所有樣式與腳本均內嵌於單檔 HTML 內。

---

## §1 檔案解剖與安全讀取指南

### 1.1 檔案區段總覽

| 區段 | 參考行號 | 大小 | 內容與角色 | 修改風險 |
|---|---|---|---|---|
| HTML `<head>` | L1–L7 | ~0.7 KB | 語系 `zh-Hant`、viewport、SVG Favicon | 低 |
| 離線靜態 `<style>` | L8–L890 | ~36 KB | 手工收錄之離線 Tailwind utility 替代層、CAD 滑桿／游標／停靠樣式、Space 手機版底部避讓 | **中（白名單限制，見 §5.5）** |
| UI 標記 `<body>` | L892–L1546 | ~56 KB | 分頁列、3D 畫布容器、拖曳遮罩、左側工具列、上方視角／顯示／基準面列、4 組底部工具條、零件側欄、配色膠囊、截圖彈窗、Toast | **中（DOM ID 與互斥／匯出綁定）** |
| **Vendor 1：Three.js** | **L1549（單行）** | **1.15 MB** | Base64 `data:application/javascript`，匯出 `globalThis.THREE`（含 `OrbitControls`、`MapControls`、`GLTFLoader`、`RoomEnvironment`、`EffectComposer`、`CSS2DRenderer`、`BufferGeometryUtils` 等） | **⛔ 禁區：禁止讀入或修改** |
| **Vendor 2：TransformControls** | **L1550（單行）** | **15.7 KB** | Base64 `data:application/javascript`，客製 classic-script 版 `THREE.TransformControls` | **⛔ 禁區：禁止讀入或修改** |
| 應用主 `<script>`（前段） | L1551–L1743 | ~9 KB | DOM 參照、爆炸／移動常數、多色主題 `MULTI_COLOR_THEMES`、`cmykToHex` / `hexToCmyk`、`OCCT_SOURCES` 開頭 | 中 |
| **Vendor 3：occt-import-js** | **L1744（單行）** | **10.43 MB** | Base64 `data:application/javascript`，內嵌 `occt-import-js@0.0.22` JS + WASM | **⛔ 禁區：禁止讀入或修改** |
| 應用主 `<script>`（主體） | L1745–L9416 | ~319 KB | 全部 10 大子系統、86 個頂層 `let` 狀態、事件處理、渲染迴圈與啟動初始化 | **高（跨功能耦合，見 §5）** |

### 1.2 安全讀取此 12 MB 單檔的 PowerShell 範例

**嚴禁**整檔讀取或對全文執行未過濾的文字搜尋（會把 `L1549`、`L1550`、`L1744` 共 11.6 MB 的 Base64 塞入上下文）。請在 Windows PowerShell 5.1 中永遠排除這 3 行（0-based index `1548, 1549, 1743`）：

```powershell
# 安全搜尋關鍵字（排除三行 Base64）
$lines = [System.IO.File]::ReadAllLines('Leo 3D Viewer.html', [System.Text.Encoding]::UTF8)
for ($i = 0; $i -lt $lines.Length; $i++) {
  if ($i -in 1548, 1549, 1743) { continue }
  if ($lines[$i] -match 'switchTab|exitOtherFunctions') {
    Write-Output ("L{0}: {1}" -f ($i + 1), $lines[$i].Trim())
  }
}

# 檢查某個 Tailwind utility class 是否已收錄在離線 <style>（L8-L890）
$css = ($lines[7..889]) -join "`n"
$css -match '\.gap-2\.5\b'
```

---

## §2 渲染引擎與三場景架構

本專案在單一頁面內同時驅動 **3 個獨立 `THREE.Scene` 與 3 個 `WebGLRenderer`**，並在單一 `animate()`（L9333）迴圈中同步繪製：

```mermaid
flowchart LR
  subgraph Main["主視窗畫布 (#canvas-container)"]
    R1["renderer (preserveDrawingBuffer: true, alpha: true)"]
    SC["scene (主場景)"]
    OC["orthoCamera (預設)"]
    PC["perspCamera"]
    AC["activeCamera 指標"]
    ORB["controls (OrbitControls)"]
    TC["transformControl (平移 / 旋轉)"]
    RC["rotateControl (旋轉環)"]
    OC --> AC
    PC --> AC
    AC --> R1
    SC --> R1
    AC --> ORB
    AC --> TC
    AC --> RC
  end

  subgraph Triad["左下角座標軸 (#triad-container)"]
    R2["triadRenderer"]
    SC2["triadScene / triadAxes"]
    C2["triadCamera"]
    SC2 --> R2
    C2 --> R2
  end

  subgraph VC["右上角互動方塊 (#viewcube-container)"]
    R3["vcRenderer"]
    SC3["vcScene / vcCube"]
    C3["vcCamera"]
    VR["vcRaycaster"]
    SC3 --> R3
    C3 --> R3
    VR --> SC3
  end

  AC -- "quaternion.invert() 每幀同步" --> SC2
  AC -- "quaternion.invert() 每幀同步" --> SC3
```

### 關鍵渲染與場景掛載點（L2892–L3188）
- **雙相機切換**：預設 `projectionMode = 'ortho'`（`activeCamera = orthoCamera`）；`setProjectionMode(mode)`（L5407）同步更新 `controls.object`、`transformControl.camera` 與 `rotateControl.camera`。
- **主場景 `scene` 內固定子樹**（L3050–L3063）：
  - `modelGroup`（當前分頁模型根群組，切分頁時由 `switchTab()` 替換）
  - `movePivot`（平移／旋轉共用樞紐 `THREE.Object3D`，其內掛載 `rotateGuideGroup`（L2860–L2890，三色旋轉輔助軸＋灰球，於 `clearMoveSelection()` / `syncMovePivot()` 動態切換顯隱））、`transformControl`、`rotateControl`
  - `viewSelectorGroup`（3D 視圖選擇器玻璃球／面板）
  - `sectionCapGroup`（剖面封蓋）、`sectionPlaneHelper`（剖面半透明提示面＋邊框）、`sectionAxisGizmo`（剖面中心 XYZ 可點座標軸）
  - `datumGroup`（SolidWorks 風格前／上／右基準面）
  - `moveGhostGroup`（移動原位幽靈）
  - `explodeLinesGroup`、`explodeGhostGroup`、`explodeLabelsGroup`（爆炸輔助視覺）
  - `measureGroup`（量測標註與箭頭）、`hoverPreviewGroup`（量測懸停高亮預覽）
- **打光設計（Autodesk 風）**：半球光＋主方向光＋前／左補光（L3065 起），確保背光面的原色零件仍維持約六成亮度，不會整片發灰。
- **`animate()` 每幀更新順序**（L9333–L9378）：
  1. `controls.update()`
  2. 剖面邊界警示（正常為綠色 `sectionHatchTexGreen`，達軸向極限轉紅色 `sectionHatchTexRed` 閃爍）與 `updateSectionAxisGizmoScale()`
  3. 同步 `triadAxes.quaternion` 與 `vcCube.quaternion` 為 `activeCamera.quaternion` 之反轉
  4. 若 `viewSelectorEnabled` 開啟，將 `viewSelectorGroup.position` 對齊當前 `modelGroup` 包圍盒中心
  5. 依序呼叫 `renderer.render`、`triadRenderer.render`、`vcRenderer.render`
- **啟動初始化順序**（L9406–L9415）：`initDockableBars()` → `initDraggableAside()` → `createDemoModel()` → `createTab('簡易機構示意', demoGroup)` → `setProjectionMode('ortho')` → `updateMeasureResultText()` → `updateMeasureUndoBtn()` → `animate()`。

---

## §3 十大核心子系統邊界地圖

| # | 子系統 | 核心職責 | 關鍵符號與參考行號 | 主要 DOM ID | 3D 物件／Group | 進入／退出函式 |
|---|---|---|---|---|---|---|
| 1 | **CAD 匯入與 STEP 原色解析** | 載入 `occt-import-js`（Base64 優先、CDN 備援）、解析 `.step/.stp/.iges/.igs`、補讀 STEP 實例層級顏色、建立零件 Mesh 與自動爆炸群組、桌面拖曳匯入 | `OCCT_SOURCES` (L1743)、`loadOcctScript` (L1751)、`createOcctInstance` (L1768)、`getOcctInstance` (L1786)、`parseStepPartColors` (L1802)、`buildGroupFromOcctResult` (L2023)、`assignAutoExplodeGroups` (L2189)、`importCadFile` (L2243) | `#btn-open`, `#file-input`, `#drop-overlay` | 新建 `THREE.Group` 交給 `createTab()` | `importCadFile(file)` |
| 2 | **多分頁與模型生命週期** | 管理多模型分頁、建立初始示意模型、切分頁時保存 `colorMode` 並清理各功能暫存狀態 | `createDemoModel` (L4849)、`renderTabs` (L6897)、`switchTab` (L6932)、`createTab` (L6973)、`getActiveTabName` (L5430)、`getModelMeshes` (L4843) | `#tab-bar`, `#tabs-list`, `#btn-tab-add`, `#status-text` | `modelGroup`（於 `scene` 中動態置換） | `createTab()` / `switchTab()` |
| 3 | **視角、投影、ViewCube、視圖選擇器與基準面** | 正交／透視切換、標準 7 視圖、自動框選全覽、右上 3D ViewCube、空白鍵 3D 視圖選擇器、SolidWorks 風前／上／右基準面與點面正視 | `setProjectionMode` (L5407)、`fitCameraToModel` (L5194)、`fitCameraToOverallBox` (L5323)、`animateCameraToDir` (L6400)、`vcScene` (L3141)、`rebuildViewSelector3D` (L3376)、`setViewSelectorEnabled` (L3569)、`updateDatumPlanes` (L2743)、`syncDatumToggleUI` (L8940)、`clearRefPlaneSelection` (L6443) | `#top-toolbar`, `#btn-view-toggle`, `#view-dropdown`, `#btn-proj-ortho`, `#btn-proj-persp`, `#btn-view-selector`, `#btn-normal-to`, `#btn-datum-toggle`, `#viewcube-container`, `#triad-container` | `orthoCamera`, `perspCamera`, `controls`, `vcScene`, `triadScene`, `viewSelectorGroup`, `datumGroup` | `setViewSelectorEnabled()` / `syncDatumToggleUI()` |
| 4 | **顯示樣式與配色系統** | 3 種顯示樣式（帶邊塗彩／塗彩／移除隱藏線）、3 種配色模式（原色／多色 4 主題＋隨機還原／單色 5 預設＋自訂色票＋隨機）、CMYK↔Hex 換算 | `applyStyleToMesh` (L3848)、`applyStyleAll` (L3917)、`applyMultiTheme` (L1661)、`modelHasOriginalColors` (L3921)、`effectiveColorHex` (L3926)、`syncColorModeUI` (L8594)、`setColorMode` (L8642)、`positionColorPopover` (L8655)、`showColorStage` (L8676)、`cmykToHex` (L1694)、`hexToCmyk` (L1705)、`addEdgesToMesh` (L4830) | `#btn-display-mode`, `#display-mode-dropdown`, `#btn-color-mode`, `#label-color-mode`, `#color-palette-popover`, `#color-mode-row`, `#color-multi-row`, `#color-mono-row`, `#mono-custom-picker` | 各零件 `mesh.material` 與 `mesh.userData.edgeLine` | `setColorMode()` / `closeAuxPanels()` |
| 5 | **零組件清單與零件快顯選單** | 零件樹清單、單件選取高亮、顯示／隱藏、孤立檢視、半透明切換、單件調色（Hex/CMYK）、釘住不動、軟刪除與一鍵還原 | `selectPart` (L4888)、`rebuildPartsList` (L4903)、`refreshPartColorDots` (L3944)、`syncCmykFromHex` (L4945)、`applyPartHexColor` (L4953)、`closePaletteRow` (L4972)、`updateRestoreButton` (L5184)、`showPartQuickMenu` (L2370)、`hidePartQuickMenu` (L2364) | `#btn-parts`, `#parts-panel`, `#parts-list`, `#btn-parts-restore`, `#btn-parts-show-all`, `#btn-parts-clear-all` | `modelGroup` 子 Mesh（`visible`、`transparentMode`、`deletedMeshes`） | `btnParts` click / `closeAuxPanels()` |
| 6 | **動態剖面系統** | 沿 X/Y/Z 或自訂面法線（`custom`）動態剖切模型、計算剖面封蓋、畫布直接拖曳剖面、輕點中心 XYZ 座標軸切換方向、點模型面或基準面正視並對齊剖切 | `clipPlane` (L2491)、`createSectionHatchTexture` (L2504)、`pickSectionAxis` (L2674)、`switchSectionAxis` (L2694)、`getSectionBounds` (L3266)、`syncSectionSliderRange` (L3303)、`setSectionOffsetMm` (L3586)、`rebuildSectionCaps` (L3598)、`updateClipPlane` (L3745)、`applySectionNormalTo` (L6412)、`applySectionFaceNormal` (L6434)、`syncSectionAxisUI` (L8767)、`setSectionEnabled` (L8783) | `#btn-section`, `#section-bar`, `#section-slider`, `#section-input`, `#section-range-label`, `#section-unit-label`, `#btn-section-minus`, `#btn-section-plus`, `#btn-section-zero`, `#btn-section-flip` | `clipPlane`, `sectionCapGroup`, `sectionPlaneHelper`, `sectionPlaneMesh`, `sectionPlaneBorder`, `sectionAxisGizmo` | `setSectionEnabled()` / `exitSectionFunction()` |
| 7 | **爆炸圖系統** | 自動分層與手動群組爆炸、正反播放／往返循環／倍速控制、爆炸輔助線、原位幽靈、零件層級標籤、爆炸狀態下手動拖曳微調零件（共用 `transformControl`）、逐層復原 | `ExplodeSystem` (L3954–L4460)、`isExplodeActive` (L2222)、`getExplodeGroupMembers` (L2227)、`countExplodeGroups` (L2234)、`clearExplodeLines` (L4463)、`ensureExplodeVisualsCache` (L4495)、`updateExplodeLines` (L4613)、`replanExplode` (L4677)、`fitCameraToExplodedBounds` (L5226) | `#btn-explode`, `#explode-bar`, `#btn-explode-play`, `#btn-explode-reverse`, `#btn-explode-loop`, `#explode-slider`, `#explode-val`, `#explode-speed`, `#btn-explode-lines`, `#btn-explode-ghost`, `#btn-explode-labels`, `#btn-explode-group`, `#btn-explode-ungroup`, `#btn-explode-reset` | `explodeLinesGroup`, `explodeGhostGroup`, `explodeLabelsGroup`；寫入零件 `position` 與 `explodeManualOffset` | `btnExplode` click / `exitExplodeFunction()` |
| 8 | **智慧量測與標註系統** | 5 模式（`p2p` 點對點頂點吸附、`f2f` 面對面、`l2l` 線對線、`h2h` 孔對孔、`hole` 線長／孔徑／弧長自動判斷）、2D/3D 圓擬合與特徵向量圓柱偵測、快速整體長寬高 L×W×H、mm/in 單位、可拖曳 3D 標註、自動對齊、刪除與復原 | `setMeasureEnabled` (L7997)、`setMeasureMode` (L7981)、`setMeasureUnit` (L7969)、`handleMeasureClick` (L7739)、`clearMeasure` (L7948)、`clearMeasureTempState` (L7624)、`updateMeasureHoverHint` (L5450)、`getSnappedPoint` (L5504)、`classifySmartMeasure` (L7406)、`detectCylinderFromHit` (L7326)、`fitCircle2D` (L7216)、`fitCircle3D` (L7242)、`addOverallDimension` (L5730)、`autoArrangeMeasureLabels` (L5873)、`deleteSelectedAnnotation` (L5848)、`undoDeleteAnnotation` (L5860) | `#btn-measure`, `#measure-bar`, `#measure-hover-tooltip`, `#measure-info`, `#measure-deltas`, `#delta-x`, `#delta-y`, `#delta-z`, `#btn-unit-mm`, `#btn-unit-in`, `#btn-measure-pin`, `#btn-measure-quick`, `#btn-measure-auto`, `#btn-measure-undo`, `#btn-measure-clear` | `measureGroup`, `hoverPreviewGroup`, `measureDragPlane` | `setMeasureEnabled()` / `exitMeasureFunction()` |
| 9 | **零件移動與旋轉系統** | 4 模式（`free` 任意拖曳、`translate` 平移、`rotate` 旋轉、`both` 平移+旋轉）、多選零件共用 `movePivot`、增量 Δ／絕對數值輸入、角度增量步進按鈕、原位幽靈參照、動畫歸位 | `clearMoveSelection` (L6182)、`syncMovePivot` (L6191)、`updateMoveInputsDisplay` (L6277)、`recordMovedTransforms` (L6330)、`applyHomeFromMovedIfNeeded` (L6366)、`updateFreeDragCursor` (L6386)、`transformControl` (L2946)、`rotateControl` (L3019) | `#btn-move`, `#move-bar`, `#move-selected-count`, `#move-live-readout`, `#btn-move-unit-mm`, `#btn-move-unit-in`, `#btn-move-clear-sel`, `#btn-move-coord-mode`, `#btn-move-both-toggle`, `#btn-move-ghost`, `#btn-move-reset-all`, `#move-input-x/y/z`, `#btn-move-apply`, `#move-rotate-step-row`, `#move-rot-step`, `#btn-rot-x/y/z-minus/plus` | `movePivot`, `transformControl`, `rotateControl`, `moveGhostGroup`, `freeDragPlane` | `btnMove` click / `exitMoveFunction()` |
| 10 | **UI 外殼、停靠工具列、截圖標記與單檔匯出** | 功能互斥與面板自動收合、4 條底部控制條可拖曳停靠／釘選／鎖定、左側工具列可拖曳貼頂轉橫向、PNG 截圖與標記編輯器（選取／鉛筆／箭頭／OneNote 風格圖案選單〔線條與基本圖案〕／文字／顏色／線粗／退回重做／`Ctrl` 複選／`Ctrl+A`／AutoCAD 藍綠雙向框選）並合成複製下載、匯出免安裝單檔 HTML、Toast 提示 | `closeAuxPanels` (L5903)、`exitOtherFunctions` (L5978)、`featureTriggerMap` (L5990)、`autoHidePanels` (L6047)、`consumeHoverRecallClick` (L6030)、`initDockableBars` (L6448)、`initDraggableAside` (L6748)、`showToast` (L2461)、`btnShot`、`renderMarkupCanvas`、`btnShareHtml` | `#export-modal`, `#markup-canvas`, `#markup-text-input`, `#export-preview-img`, `#btn-export-close`, `#btn-export-copy`, `#btn-export-download`, `#btn-shot`, `#btn-share-html`, `#toast` | 讀取 `renderer.domElement.toDataURL('image/png')` 並於 `#markup-canvas` 合成標記 | `initDockableBars()` / `initDraggableAside()` |

> **實碼備註（避免 AI 誤判）**：
> 1. `showPartQuickMenu`（L2370）與其相關按鈕事件（`pqmPin`/`pqmTrans`/`pqmIso`/`pqmHide`）已定義，但目前實碼中無畫布右鍵呼叫點；若未來要接上右鍵快顯選單，需注意與 `OrbitControls` 右鍵平移（`RIGHT: THREE.MOUSE.PAN`）的衝突。
> 2. 量測標註採兩段式刪除：首次單擊選取標註並提示「已選取標註（再點一下或按 Delete 可刪除）」，再次單擊已選取標註或按 `Delete` / `Backspace`（已排除輸入框焦點）即刪除該標註。
> 3. **待辦註記（正視於 `#btn-normal-to` 手機版體驗）**：目前一般模式點模型表面（`faceHit?.face`）尚未寫入 `selectedRefPlane`，且 `releaseSectionDrag` 點擊容差為固定 `4px`（手機觸控容易誤判為拖曳）。未來修改時可補上點面記錄 `selectedRefPlane` 並將觸控容差放寬至 `12px`。

---

## §4 狀態歸屬清冊（State Ownership Registry）

### 4.1 全數 86 個頂層可變變數（`let`）歸屬表

> 以下涵蓋 `Leo 3D Viewer.html` 內所有 4 空格頂層 `let` 宣告（經腳本掃描確認共 86 個、頂層 `var` 為 0 個）。「切分頁重置」欄標示 `switchTab()` 是否主動處理該變數。

#### A. 分頁、模型、顯示與配色（12 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `tabs` | L2468 | `[]` | `createTab`, `renderTabs` (關閉) | `switchTab`, `getActiveTabName` | 否（跨分頁集合） |
| `activeTabId` | L2469 | `null` | `switchTab` | `renderTabs`, `getActiveTabName` | **切換更新** |
| `modelGroup` | L2470 | `new THREE.Group()` | `switchTab` | 全體子系統 (`getModelMeshes`) | **置換為目標分頁** |
| `displayMode` | L2471 | `'shadedEdges'` | `importCadFile`, `.dmode-btn` | `applyStyleToMesh` | 否（全域保留） |
| `colorMode` | L2472 | `'multi'` | `importCadFile`, `setColorMode`, `switchTab` | `applyStyleToMesh`, `syncColorModeUI` | **每分頁獨立存取** |
| `selectedMonoColor` | L2475 | `0xC8A98B` | `.swatch-btn`, `#mono-custom-picker`, `#btn-mono-shuffle` | `effectiveColorHex`, `applyStyleToMesh` | 否 |
| `activeMultiTheme` | L1659 | `'morandi'` | `applyMultiTheme` | `.multi-theme-btn` 高亮 | 否 |
| `colorPopoverStage` | L1574 | `'mode'` | `showColorStage` | `positionColorPopover`, 配色按鈕 | 否（面板關閉） |
| `isolatedMesh` | L2488 | `null` | 零組件面板孤立鈕, `pqmIso`, `switchTab` | `rebuildPartsList`, 孤立切換 | **是（歸 `null`）** |
| `highlightedMesh` | L2489 | `null` | `selectPart`, `switchTab` | `applyStyleToMesh`, `pointerup` 點空白 | **是（歸 `null`）** |
| `deletedMeshes` | L2490 | `[]` | 零組件刪除／清空／還原鈕、`switchTab` | `updateRestoreButton` | **每分頁獨立存取**（`group.userData.deletedMeshes`） |
| `occtInstancePromise` | L1740 | `null` | `getOcctInstance` | `importCadFile` | 否（全域單例快取） |

#### B. 視角、投影、ViewCube、視圖選擇器與基準面（18 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `projectionMode` | L2476 | `'ortho'` | `setProjectionMode` | 投影按鈕 UI, `fitCameraToOverallBox` | 否 |
| `activeCamera` | L2912 | `orthoCamera` | `setProjectionMode` | `animate`, `raycaster`, `controls`, `TransformControls` | 否 |
| `viewSelectorEnabled` | L2844 | `false` | `setViewSelectorEnabled` | `keydown(Space/Esc)`, `pointerdown/move`, `animate` | 否（若開啟則重建） |
| `selectedRefPlane` | L2845 | `null` | 點擊基準面, `clearRefPlaneSelection` | `#btn-normal-to` | **是（`clearRefPlaneSelection`）** |
| `viewSelectorTargets` | L2848 | `[]` | `clearViewSelector3D`, `rebuildViewSelector3D` | `pickViewSelectorTarget`, `animate` | 若開啟則重建 |
| `hoveredViewSelectorObj` | L2849 | `null` | `setHoveredViewSelectorObj` | `pointermove`, `pointerleave` | 間接清除 |
| `datumPlanesEnabled` | L2715 | `false` | `#btn-datum-toggle`, `switchTab` | `syncDatumToggleUI`, `updateDatumPlanes` | **是（歸 `false`）** |
| `datumPickTargets` | L2716 | `[]` | `updateDatumPlanes` | `pointerdown`, `pointermove` | 重建隱藏 |
| `pendingDatumHit` | L2717 | `null` | `pointerdown`, `releaseSectionDrag` | `releaseSectionDrag` | 放開清除 |
| `hoveredDatumFill` | L2718 | `null` | `pointermove`, `updateDatumPlanes` | `pointermove` | 隱藏重置 |
| `vcDragging` | L3183 | `false` | `vcRenderer` `pointerdown`/`finishVcPointer` | `vcRenderer` `pointermove` | 否 |
| `vcMoved` | L3184 | `false` | `vcRenderer` `pointerdown`/`pointermove` | `finishVcPointer` | 否 |
| `vcLastX` | L3185 | `0` | `vcRenderer` `pointerdown`/`pointermove` | `vcRenderer` `pointermove` | 否 |
| `vcLastY` | L3186 | `0` | `vcRenderer` `pointerdown`/`pointermove` | `vcRenderer` `pointermove` | 否 |
| `vcHoveredIdx` | L3187 | `-1` | `vcRenderer` `pointermove`/`pointerleave` | ViewCube 面反白 | 否 |
| `lastMiddleDownAt` | L9022 | `0` | `renderer.domElement` `pointerdown` (L9023) | 中鍵雙擊歸位判定 | 否 |
| `lastTwoFingerTapAt` | L9039 | `0` | `renderer.domElement` `touchend` | 雙指雙擊歸位判定 | 否 |
| `twoFingerStartAt` | L9040 | `0` | `renderer.domElement` `touchstart`/`touchend` | 雙指輕觸時長判定 | 否 |

#### C. 動態剖面（11 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `sectionEnabled` | L2477 | `false` | `setSectionEnabled` | `updateClipPlane`, `pointerdown/move/up`, `animate` | 僅點擊 `#tabs-list` 時由 `exitOtherFunctions` 關閉（⚠️ `switchTab()` 本身不重置，拖曳匯入會繞過） |
| `sectionAxis` | L2478 | `'x'` | `switchSectionAxis`, `applySectionNormalTo`, `.axis-btn` | `getSectionBounds`, `updateClipPlane`, `pointermove` | 否（保留上次軸向） |
| `sectionCustomNormal` | L2479 | `null` | `applySectionNormalTo`, `switchSectionAxis` | `getSectionBounds`, `updateClipPlane`, `pointermove` | 否 |
| `sectionOffsetMm` | L2480 | `0` | `setSectionOffsetMm`, `applySectionNormalTo`, `#btn-section-zero` | `updateClipPlane`, `animate`, `pointerdown` | `updateClipPlane` 重算 |
| `sectionFlip` | L2481 | `1` | `#btn-section-flip`, `applySectionNormalTo` | `updateClipPlane` | 否 |
| `sectionOutOfBounds` | L2482 | `false` | `setSectionOffsetMm` | `animate` (紅綠警示切換) | 否 |
| `isSectionPlaneDragging` | L2483 | `false` | `pointerdown`, `releaseSectionDrag`, `exitSectionFunction` | `pointermove`, `isDraggingForPanel`, 雙指讓渡 | 退出清除 |
| `sectionDragStartOffsetMm` | L2487 | `0` | `pointerdown` | `pointermove`, `releaseSectionDrag` | 放開無效 |
| `sectionCapLastKey` | L2502 | `''` | `rebuildSectionCaps`, `updateClipPlane` | `rebuildSectionCaps` 快取比對 | 重繪更新 |
| `hoveredSectionAxis` | L2570 | `null` | `pointermove`, `pointerleave`, `exitSectionFunction` | `syncSectionAxisGizmoHighlight` | 退出清除 |
| `pendingSectionAxisTap` | L2571 | `null` | `pointerdown`, `pointermove`, `releaseSectionDrag`, `exitSectionFunction` | `releaseSectionDrag` | 放開／退出清除 |

#### D. 爆炸圖（6 個，另加 `ExplodeSystem` 單例內部欄位）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `explodeEnabled` | L1603 | `false` | `btnExplode`, `exitExplodeFunction`, `switchTab` | `isExplodeActive`, `autoHidePanels` | **是（歸 `false`）** |
| `explodeGroupSeq` | L1604 | `0` | `#btn-explode-group` | 產生手動群組序號 | 否 |
| `showExplodeLines` | L1605 | `true` | `#btn-explode-lines` | `updateExplodeLines` | 否 |
| `showExplodeGhost` | L1606 | `true` | `#btn-explode-ghost` | `ensureExplodeVisualsCache`, `ExplodeSystem.applyProgress` | 否 |
| `showExplodeLabels` | L1607 | `false` | `#btn-explode-labels` | `ensureExplodeVisualsCache`, `ExplodeSystem.applyProgress` | 否 |
| `explodeVisualsBuiltGroup` | L1610 | `null` | `clearExplodeLines`, `ensureExplodeVisualsCache` | `ensureExplodeVisualsCache` 快取判定 | **是（`clearExplodeLines` 歸 `null`）** |

> 另請注意：`ExplodeSystem`（`const`，L3954）本身亦持有可變狀態 `plannedGroup`、`layers`、`overrides` (Map)、`progress`、`direction`、`isPlaying`、`loop`、`lastTime`、`rafId`、`guideSpan`；切分頁時由 `switchTab()` 呼叫 `ExplodeSystem.resetImmediately()` + `invalidate()` + `captureBaseTransforms()`。

#### E. 智慧量測與標註（19 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `measureEnabled` | L2810 | `false` | `setMeasureEnabled` | `pointerdown/move/up`, `autoHidePanels` | 僅點擊 `#tabs-list` 時由 `exitOtherFunctions` 關閉（⚠️ `switchTab()` 本身不重置，拖曳匯入會繞過） |
| `measureMode` | L2811 | `'p2p'` | `setMeasureMode` | `handleMeasureClick`, `updateMeasureHoverHint` | 否 |
| `measureUnit` | L2812 | `'mm'` | `setMeasureUnit` | `formatDist` | 否 |
| `keepAnnotations` | L2813 | `true` | `#btn-measure-pin` | `handleMeasureClick` | 否 |
| `measurePoints` | L2814 | `[]` | `handleMeasureClick`, `clearMeasureTempState` | `handleMeasureClick` (`p2p`) | **是（`clearMeasure`）** |
| `measureFaces` | L2815 | `[]` | `handleMeasureClick`, `clearMeasureTempState` | `handleMeasureClick` (`f2f`) | **是（`clearMeasure`）** |
| `measureLines` | L2816 | `[]` | `handleMeasureClick`, `clearMeasureTempState` | `handleMeasureClick` (`l2l`) | **是（`clearMeasure`）** |
| `measureHoles` | L2817 | `[]` | `handleMeasureClick`, `clearMeasureTempState` | `handleMeasureClick` (`hole`) | **是（`clearMeasure`）** |
| `measureHoleToHoles` | L2818 | `[]` | `handleMeasureClick`, `clearMeasureTempState` | `handleMeasureClick` (`h2h`) | **是（`clearMeasure`）** |
| `lastSmartMeasureText` | L2819 | `''` | `handleMeasureClick`, `clearMeasure` | `updateMeasureResultText` | **是（`clearMeasure`）** |
| `smartMeasureCache` | L2820 | `null` | `updateMeasureHoverHint`, `clearHoverPreview` | `handleMeasureClick` (`hole` 快取) | **是** |
| `measureLabels` | L2822 | `[]` | `addMeasureCallout`, `addOverallDimension`, `deleteSelectedAnnotation`, `clearMeasure` | `pointerdown` 標註點擊命中, `autoArrangeMeasureLabels` | **是（`clearMeasure`）** |
| `measureAnnotations` | L2823 | `[]` | 量測建立／刪除／復原／清除 | `autoArrangeMeasureLabels`, 標註管理 | **是（`clearMeasure`）** |
| `selectedAnnotation` | L2824 | `null` | `setSelectedAnnotation` | `deleteSelectedAnnotation`, `#btn-measure-clear`, `releaseSectionDrag` | **是（`clearMeasure`）** |
| `measureUndoStack` | L2825 | `[]` | `deleteSelectedAnnotation`, `undoDeleteAnnotation`, `clearMeasure` | `updateMeasureUndoBtn` | **是（`clearMeasure`）** |
| `currentAnnotationGroup` | L2826 | `null` | `handleMeasureClick`, `clearMeasureTempState` | 標註建構函式 | **是（`clearMeasure`）** |
| `pendingP2PMarker` | L2827 | `null` | `handleMeasureClick`, `clearMeasureTempState` | `p2p` 第 1 點暫存標記 | **是（`clearMeasure`）** |
| `draggingMeasureLabel` | L2828 | `null` | `pointerdown`, `releaseSectionDrag` | `pointermove`, `isDraggingForPanel` | 放開清除 |
| `measureLabelDragMoved` | L2829 | `false` | `pointerdown`, `pointermove`, `releaseSectionDrag` | `releaseSectionDrag` (區分拖曳 vs 點擊刪除) | 放開清除 |

#### F. 零件移動、旋轉與 Gizmo（13 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `moveEnabled` | L2833 | `false` | `btnMove`, `exitMoveFunction` | `pointerdown`, `transformControl`/`rotateControl`, `autoHidePanels` | 僅點擊 `#tabs-list` 時由 `exitOtherFunctions` 關閉（⚠️ `switchTab()` 本身不重置，拖曳匯入會繞過） |
| `currentMoveMode` | L2834 | `'translate'` | `.movemode-btn`, `#btn-move-both-toggle` | `syncMovePivot`, `pointerdown`, `updateFreeDragCursor` | 否 |
| `bothActiveGizmo` | L2835 | `'translate'` | `.movemode-btn`, `#btn-move-both-toggle` | `syncMovePivot` | 否 |
| `moveInputIsDelta` | L2836 | `true` | `#btn-move-coord-mode` | `updateMoveInputsDisplay`, `applyLiveMoveInputs`, `#btn-move-apply` | 否 |
| `showMoveGhost` | L2837 | `true` | `#btn-move-ghost` | `recordMovedTransforms`, `moveGhostGroup.visible` | 否 |
| `selectedMoveMeshes` | L2838 | `[]` | `clearMoveSelection`, `pointerdown` (Move / Explode), `btnMove` | `syncMovePivot`, `transformControl`, `rotateControl`, `#btn-explode-group` | **是（`clearMoveSelection`）** |
| `isFreeDragging` | L2839 | `false` | `pointerdown`, `releaseSectionDrag`, `exitMoveFunction` | `pointermove`, `isDraggingForPanel` | 退出清除 |
| `freeDragBasePositions` | L2843 | `new Map()` | `pointerdown`, `releaseSectionDrag`, `exitMoveFunction` | `pointermove` | 退出清除 |
| `lastLiveMoveVals` | L1635 | `{ x: 0, y: 0, z: 0 }` | `updateMoveInputsDisplay`, `applyLiveMoveInputs` | 數值框即時套用差值計算 | 選取變更重置 |
| `isTranslateDragging` | L2949 | `false` | `transformControl` `dragging-changed` | `syncGizmoDragState`, `objectChange` | 放開歸 `false` |
| `isRotateDragging` | L2950 | `false` | `transformControl`/`rotateControl` `dragging-changed` | `syncGizmoDragState`, `objectChange` | 放開歸 `false` |
| `isGizmoDragging` | L2951 | `false` | `syncGizmoDragState` | `pointerdown`, `releaseSectionDrag`, `isDraggingForPanel` | 放開歸 `false` |
| `moveResetAnimId` | L9191 | `null` | `#btn-move-reset-all` | 取消前一段歸位動畫 `cancelAnimationFrame` | 否 |

#### G. 通用畫布互動、拖曳上傳與 UI 外殼（7 個）

| 變數名 | 參考行號 | 初始值 | 主要寫入者 | 主要讀取者 | 切分頁重置 |
|---|---|---|---|---|---|
| `pendingMeasureHit` | L2895 | `null` | `pointerdown`, `releaseSectionDrag` | `releaseSectionDrag` | 放開清除 |
| `pendingFaceHit` | L2896 | `null` | `pointerdown`, `releaseSectionDrag` | `releaseSectionDrag` | 放開清除 |
| `pendingEmptyClick` | L2897 | `false` | `pointerdown`, `releaseSectionDrag` | `releaseSectionDrag` | 放開清除 |
| `dragCounter` | L2316 | `0` | `window` `dragenter`/`dragleave`/`drop` | 控制 `#drop-overlay` 顯隱 | 否 |
| `quickMenuMesh` | L2362 | `null` | `showPartQuickMenu`, `hidePartQuickMenu` | 快顯選單按鈕 | 否 |
| `toastTimer` | L2460 | `null` | `showToast` | 重置 Toast 隱藏計時器 | 否 |
| `lastPanelPointerPos` | L6104 | `null` | `document` `pointermove` (L6130) | `schedulePanelAutoHide` (120px 緩衝圈判定) | 否 |

*(核計：A:12 + B:18 + C:11 + D:6 + E:19 + F:13 + G:7 = **86 個**頂層 `let`，100% 覆蓋。)*

---

### 4.2 `userData` Schema 完整清冊（35 個欄位）

#### 零件 Mesh (`mesh.userData`)
| 欄位 | 類型／用途 | 寫入點 | 讀取／依賴方 |
|---|---|---|---|
| `basePos` | `THREE.Vector3`：零件原始基準位置（同時亦掛於 ViewSelector 物件） | `buildGroupFromOcctResult` (L2173), `ExplodeSystem.captureBaseTransforms`, `rebuildViewSelector3D` | `ExplodeSystem`, `Move` (`recordMovedTransforms`, 歸位, 數值顯示) |
| `baseQuat` | `THREE.Quaternion`：零件原始基準旋轉 | `buildGroupFromOcctResult` (L2174), `ExplodeSystem.captureBaseTransforms` | `ExplodeSystem`, `Move` 歸位與旋轉計算 |
| `baseScale` | `THREE.Vector3`：零件原始基準縮放 | `buildGroupFromOcctResult` (L2175), `ExplodeSystem.captureBaseTransforms` | `ExplodeSystem`, `Move` 幽靈生成 |
| `originalColor` | `number` (Hex)：STEP/IGES 檔案原色 | `buildGroupFromOcctResult` (L2170) | `effectiveColorHex`, `applyStyleToMesh` |
| `hasFaceColors` | `boolean`：該 Mesh 是否含逐面頂點色 | `buildGroupFromOcctResult` (L2171) | `applyStyleToMesh` (決定是否啟用 `vertexColors`) |
| `multiColor` | `number` (Hex)：多色分件指派色 | `applyMultiTheme` (L1673), `createDemoModel` | `effectiveColorHex`, `refreshPartColorDots` |
| `transparentMode` | `boolean`：單件半透明狀態 | 零組件面板／`pqmTrans` (L5117) | `applyStyleToMesh` |
| `edgeLine` | `THREE.LineSegments`：快取的邊線子物件 | `addEdgesToMesh`, `applyStyleToMesh` (L3905) | `applyStyleToMesh`（切換 `shadedEdges`/`shaded`/`hiddenRemoved`） |
| `explodeDir` | `THREE.Vector3`：爆炸位移單位方向向量 | `ExplodeSystem.analyze` (L4220), `createDemoModel` | `ExplodeSystem.applyProgress` |
| `explodeScale` | `number`：爆炸距離倍率 | `ExplodeSystem.analyze` (L4221) | `ExplodeSystem.applyProgress` |
| `explodeLayer` | `number`：自動爆炸分層索引 | `ExplodeSystem.analyze` (L4298) | `ExplodeSystem` 逐層復原與標籤 |
| `explodeE` | `number`：當前該件實際爆炸進度係數 | `ExplodeSystem.applyProgress` | `transformControl` 爆炸拖曳偏移反算 (L3008) |
| `explodeManualOffset` | `THREE.Vector3`：爆炸狀態下手動拖曳累積偏移 | `transformControl` `objectChange` (L3010) | `ExplodeSystem.applyProgress`；`resetImmediately` / 解散群組時刪除 |
| `explodeGroupId` | `string`：爆炸群組 ID（自動或手動） | `assignAutoExplodeGroups` (L2214), `#btn-explode-group` | `getExplodeGroupMembers`, `countExplodeGroups`, `ExplodeSystem.analyze` |
| `explodeGroupName` | `string`：爆炸群組顯示名稱 | `assignAutoExplodeGroups` (L2215), `#btn-explode-group` | 群組識別與提示 |
| `_smartEdgeData` | 快取之邊拓撲結構（智慧量測用） | `smartEdgeData` (L7104) | `smartWorldEdges`, `expandSmartEdgeChain`, `classifySmartMeasure` |

#### 模型根群組 (`group.userData`)
| 欄位 | 類型／用途 | 寫入點 | 讀取／依賴方 |
|---|---|---|---|
| `colorMode` | `'original' \| 'multi' \| 'mono'`：分頁個別配色記憶 | `createTab`, `switchTab` (L6938) | `switchTab` 切回還原配色 |
| `deletedMeshes` | `Array<{ mesh, parent }>`：分頁個別已刪除零件還原清單 | `switchTab` | `switchTab` 切回還原清單與「還原」按鈕計數 |
| `hasOriginalColors` | `boolean`：此模型是否具備檔案原色 | `buildGroupFromOcctResult` (L2180) | `modelHasOriginalColors`, `importCadFile`, `switchTab`, `setColorMode` |
| `originalColorCount` | `number`：偵測到含原色之零件數 | `buildGroupFromOcctResult` (L2181) | 診斷與匯入統計 |

#### 互動輔助物件 (`userData`)
| 對象 | 欄位 | 用途 |
|---|---|---|
| **爆炸線／標籤** | `anchor`, `anchorTop`, `halfSize` | `ensureExplodeVisualsCache` (L4565–L4607) 儲存零件錨點與半尺寸，供 `updateExplodeLines` 即時重算線段與標籤位置 |
| **量測標註／箭頭** | `annotation`, `anchorPt`, `leaderLine`, `showLeaderOnDrag`, `arrowHeight` | 標註 `Sprite` 與引線連結、`pointerdown`/`pointermove` 拖曳標註與點擊刪除、箭頭高度縮放（L5606–L5808） |
| **基準面** | `datum` | `{ key, label, normal, center }`，供 `pointerdown`/`pointermove` 判斷點選與懸停哪一個基準面（L2781） |
| **3D 視圖選擇器** | `viewDir`, `label`, `basePos`, `baseColor`, `baseOpacity`, `hoverOpacity`, `hoverScale`, `hoverDist` | `rebuildViewSelector3D` (L3517, L3548) 以物件字面值設定 26 方位面板之視角方向、名稱與懸停浮起動畫參數 |

---

### 4.3 `localStorage` 持久化清冊

| Key | 讀寫函式 | 儲存格式 | 重設方式 |
|---|---|---|---|
| `leo_3d_viewer_dock_v1` | `initDockableBars` (L6450) | JSON 物件，依底部工具條 ID（`#move-bar`、`#section-bar`、`#explode-bar`、`#measure-bar`）記錄 `{ pinned, x, y, locked }` | 在控制條空白處**雙擊（`dblclick`）**解除釘選並清回預設排版 |
| `leo_3d_viewer_aside_pos_v1` | `initDraggableAside` (L6752) | JSON 物件 `{ x, y, horizontal }`（拖到頂部自動轉橫向工具列） | 在左側工具列空白處**雙擊（`dblclick`）**還原至左側預設位置 |
| `leo_3d_viewer_cursor_fx_v1` | `initCursorFx` | 字串 `'on' \| 'off'`（情境連動游標卡尺開關：平常卡尺、量測張開微縮、爆炸轉齒輪、剖面指向剖面法線） | 點擊頂部 `#btn-cursor-fx` 一鍵開關 |

---

## §5 六大「改 A 死 B」耦合熱點詳解

### 熱點 1：功能互斥狀態機（Capture 階段）＋ 面板自動收合（L5902–L6180）

```mermaid
flowchart TD
  Click["使用者點擊任一按鈕"] --> Cap["document capture click (L5999)"]
  Cap --> InMap{"按鈕 ID 在 featureTriggerMap?"}
  InMap -- "是 (例如 btn-measure)" --> Exit["exitOtherFunctions('measure') 先退出其他功能並關所有輔助面板"]
  InMap -- "點到 #tabs-list" --> ExitAll["exitOtherFunctions(null)"]
  InMap -- "否" --> Bub["進入目標按鈕自身 click handler"]
  Exit --> Bub
  Bub --> Guard{"consumeHoverRecallClick(btnId) 為 true (< 800ms)?"}
  Guard -- "是" --> Keep["視為叫回面板，不退出功能！"]
  Guard -- "否" --> Hidden{"功能已開但面板 hidden?"}
  Hidden -- "是" --> Show["只重新顯示面板，保留功能狀態"]
  Hidden -- "否" --> Toggle["正常開關功能 (開 or exit*Function)"]
```

- **為什麼容易壞**：
  1. **面板隱藏 (`hidden`) ≠ 功能關閉 (`*Enabled`)**：`measureBar`、`moveBar`、`explodeBar`（以及 `viewDropdown`、`displayModeDropdown`）在滑鼠移到非功能區後，經過 `PANEL_AUTO_HIDE_MS`（300ms）且不在面板 120px 緩衝圈內、且不在拖曳或 `<input>` 輸入中，會自動加上 `hidden` 隱藏面板，但 `*Enabled` 仍為 `true`。
  2. **特例**：`sectionBar` **刻意不放入 `autoHidePanels`**（L6069 註解：剖面滑桿需隨時點得到）。
  3. **0.8 秒防誤關保護**：滑鼠滑回功能按鈕會自動叫回面板並寫入 `panelHoverRecalledAt`；緊接著 800ms（`PANEL_HOVER_RECALL_CLICK_GUARD_MS`）內若使用者習慣性點按鈕，`consumeHoverRecallClick()` 會吞掉這次點擊避免把功能關掉。
- **正確改法**：新增頂層功能按鈕或面板時，必須**同時更新 4 處**：`featureTriggerMap`、`exitOtherFunctions()`、`closeAuxPanels()`，以及（若需自動收合）`autoHidePanels` + 按鈕 handler 開頭的 `consumeHoverRecallClick()` 與 hidden 叫回判斷。

---

### 熱點 2：畫布滑鼠／觸控「8 層搶權優先序鏈」（L8135–L8564）

```mermaid
flowchart TD
  PD["renderer.domElement pointerdown"] --> Pre["預先記錄 pendingFaceHit / pendingDatumHit / pendingEmptyClick (僅非量測且非移動)"]
  Pre --> Multi{"isSectionPlaneDragging 且 !e.isPrimary?"}
  Multi -- "是 (第二指落下)" --> Yield["取消剖面拖曳，歸還 OrbitControls"]
  Multi -- "否" --> Sec{"1. 剖面開 + 左鍵/單指命中 中心軸 或 剖面提示面?"}
  Sec -- "是" --> SecDrag["設 isSectionPlaneDragging=true, controls.enabled=false (若點軸加設 pendingSectionAxisTap 並清 pendingFace/Datum/Empty) → return"]
  Sec -- "否" --> Lbl{"2. 命中 measureLabels?"}
  Lbl -- "是" --> LblDrag["設 draggingMeasureLabel, controls.enabled=false → return"]
  Lbl -- "否" --> VS{"3. viewSelectorEnabled 且命中 3D 面板?"}
  VS -- "是" --> VSCam["animateCameraToDir + 關視圖選擇器 → return"]
  VS -- "否" --> Model{"4. 命中可見模型 Mesh?"}
  Model -- "否" --> Desel["取消選取標註 → return"]
  Model -- "是" --> Meas{"5. measureEnabled?"}
  Meas -- "是" --> PMeas["存 pendingMeasureHit (等 pointerup 位移 ≤ 4px 才觸發) → return"]
  Meas -- "否" --> Mov{"6. moveEnabled (且 !isGizmoDragging)?"}
  Mov -- "是" --> MovSel["單選/多選 + syncMovePivot; 若 free 模式設 isFreeDragging=true, controls.enabled=false"]
  Mov -- "否" --> Exp{"7. isExplodeActive() (且非量測/剖面/Gizmo)?"}
  Exp -- "是" --> ExpSel["選取爆炸群組成員 + syncMovePivot (掛平移把手；未清 pendingFaceHit，放開仍執行 selectPart 無 Toast)"]
  Exp -- "否" --> Fin["8. 交由 pointerup 依位移 ≤ 4px 處理點基準面/點面正視/選取零件/點空白取消"]
```

- **為什麼容易壞**：
  1. `pointerdown` 只要進到拖曳分支就會關掉 `controls.enabled = false`；所有結束路徑都集中由 `window` 的 `pointerup` / `pointercancel` → `releaseSectionDrag()` 統一收尾（還原 `controls.enabled = !isGizmoDragging` 並清理全部 5 個 `pending*` 旗標）。
  2. 門檻差異刻意設計：剖面軸輕點容許位移 **≤ 10px**（超過才轉純拖剖面）；一般點面／量測／點空白容許位移 **≤ 4px**；標註拖曳移動門檻 **> 0.25**（世界距離）。
  3. 零件面與基準面重疊時，以距離判定（`datumHits[0].distance < pendingFaceHit.distance - 0.01`）確保模型表面的點擊不會被後方的基準面搶走。
- **正確改法**：任何新互動插入此鏈時，必須確認它位於哪一層、是否會與剖面／量測／移動同時啟用、在 `pointerup` 與 `pointercancel` 是否保證恢復 `controls.enabled`、以及是否清掉互斥的 `pending*` 旗標。

---

### 熱點 3：零件變換座標的多方爭奪（Explode × Move × TransformControls）

- **共用資源**：`mesh.position`、`mesh.quaternion`、`mesh.userData.basePos/baseQuat/baseScale`、`selectedMoveMeshes`、`movePivot`、`transformControl`。
- **最危險的 3 個交互點**：
  1. **移動後再開／關爆炸**：`exitExplodeFunction()`（L5962）在呼叫 `ExplodeSystem.resetImmediately()` 前，**必須先檢查 `wasActive`**（`explodeEnabled || ExplodeSystem.isPlaying || ExplodeSystem.progress > 0`），否則從「移動」切換到別的功能時，若誤跑爆炸復原會把剛移動好的零件全部彈回原位！
  2. **爆炸中也能拖曳零件**：`transformControl`（L2946）同時服務「移動模式」與「爆炸中手動微調」：
     - `moveEnabled === true`：拖曳呼叫 `recordMovedTransforms()` 更新移動幽靈與數值輸入框。
     - `moveEnabled === false && isExplodeActive()`：開始拖曳先呼叫 `ExplodeSystem.pause()`，移動差值反算寫入 `mesh.userData.explodeManualOffset` 並更新 `updateExplodeLines()`；爆炸復原時才會刪除 `explodeManualOffset`。
  3. **移動全部歸位**：`applyHomeFromMovedIfNeeded()`（L6366）會清除 `moveGhostMap` 並重新呼叫 `ExplodeSystem.captureBaseTransforms()` + `ExplodeSystem.invalidate()`，讓爆炸基準與新歸位狀態對齊。

---

### 熱點 4：多分頁切換狀態清理契約（`switchTab`，L6932–L6971）

切換分頁時，`switchTab(id)` 嚴格分為 3 類處理：
1. **每分頁獨立保留**：`prevTab.group.userData.colorMode = colorMode`（離開存檔）→ 切入目標分頁還原 `target.group.userData.colorMode`（若為 `'original'` 但模型無原色則降級為 `'multi'`）。
2. **強制清理歸零**：
   - `ExplodeSystem.resetImmediately()` + `invalidate()` + 關閉爆炸面板與 `explodeEnabled = false`
   - `isolatedMesh = null`、`highlightedMesh = null`
   - `transformControl.detach()`、`clearMoveSelection()`
   - `clearMeasure()`、`clearRefPlaneSelection()`、`clearExplodeLines()`
   - `datumPlanesEnabled = false` + `syncDatumToggleUI()`
3. **依新 `modelGroup` 重建**：`ExplodeSystem.captureBaseTransforms()`、`applyStyleAll()`、`syncColorModeUI()`、`rebuildPartsList()`、`renderTabs()`、`fitCameraToModel()`、`updateClipPlane()`，以及（若 `viewSelectorEnabled` 開著）`rebuildViewSelector3D()`。
- **已補強之分頁隔離**：
  1. 桌面拖曳匯入（`window` `drop`）於呼叫 `importCadFile` 前會先執行 `exitOtherFunctions(null)`，與按鈕開檔／切分頁一致，不殘留 `sectionEnabled` / `measureEnabled` / `moveEnabled`。
  2. `deletedMeshes` 於 `switchTab()` 依分頁存取至 `group.userData.deletedMeshes` 並同步 `updateRestoreButton()`；`moveGhostMap` / `moveGhostGroup` 於 `switchTab()` 透過 `clearMoveGhosts()` 清理，避免跨分頁殘留。

---

### 熱點 5：離線靜態 Tailwind CSS 白名單陷阱（L8–L890）

- 頁面完全離線運作，`<style>`（L8–L890）內只有**預先靜態生成的固定 utility class 子集**（沒有 Tailwind runtime/compiler）。
- **常見踩坑**：
  - 寫了 `<style>` 沒定義的 class（例如新的 `gap-3.5`、`w-80`、`bg-emerald-50`、`z-45`）→ 瀏覽器靜默忽略、樣式失效。
  - JS 動態切換面板顯隱固定成對操作 `hidden` 與 `flex`（例如 `hideBarOnly` / `showBarOnly`），因為 `.hidden { display: none; }` 與 `.flex { display: flex; }` 在靜態表中的宣告順序會互相覆蓋。
  - 停靠與鎖定樣式（L487–L699）依賴特定 ID 選擇器（`#move-bar`、`#section-bar`、`#explode-bar`、`#measure-bar`）與 `.is-dock-locked` / `.is-dock-pinned` / `.is-aside-pinned` 狀態 class；底部手機避讓樣式（L874–L889 `Space 預覽適配`）則依賴 `footer.fixed` 與 `#triad-container`，不可隨意更名 DOM ID 或標籤結構。

---

### 熱點 6：單檔自體匯出（`btn-share-html`）與已鎖定不變量

- **自體匯出機制（L9084–L9094）**：
  - 點擊 `#btn-share-html` 直接執行 `'<!DOCTYPE html>\n' + document.documentElement.outerHTML` 並下載為 `<分頁名>_share.html`。
  - **風險**：若執行期動態把暫時性 DOM 節點（例如開啟中的彈窗、已展開的分頁列表、停靠拖曳產生的 inline style）寫入 DOM 卻沒在初始化時重置，這些狀態會被一起存進匯出檔。此外，若破壞了 L1549/L1550 的 Base64 `<script>` 標籤或主 `<script>` 內 `OCCT_SOURCES` 的 L1744 Base64 條目，匯出檔就會失去離線執行能力。
- **`OCCT_SOURCES` 載入優先序（L1743–L1749）**：陣列第 1 筆為內嵌 Base64（L1744），第 2 筆為 `cdn.jsdelivr.net` 備援。切勿把 CDN 調到第 1 筆，否則離線環境會變慢或被沙盒 iframe 阻擋。
- **已鎖定不變量（L8566）**：標註 `// [LOCKED / DO NOT MODIFY]` 之快速鍵區塊不可更改或覆寫其行為（見 §6）。

---

## §6 鍵盤快速鍵、滑鼠與觸控操作契約

### 6.1 鍵盤快速鍵

| 按鍵 | 鎖定狀態 | 行為 | 輸入框豁免條件 | 實碼位置 |
|---|---|---|---|---|
| `Space` | **🔒 LOCKED（禁止更動）** | 切換 3D 視圖選擇器（`setViewSelectorEnabled(!viewSelectorEnabled)`），無修飾鍵時觸發 | 焦點在 `INPUT`/`TEXTAREA`/`SELECT`/`contentEditable` 時不觸發 | L8566–L8575 |
| `Escape` | **🔒 LOCKED（禁止更動）** | 當 `viewSelectorEnabled` 開啟時關閉 3D 視圖選擇器 | 同上 | L8576–L8580 |
| `Ctrl+7` / `Cmd+7` | **🔒 LOCKED（禁止更動）** | 切換至等角視圖（`dir = (1, 0.85, 1)`，支援主鍵盤 `Digit7` 與數字鍵盤 `Numpad7`），關閉視角下拉選單並顯示 Toast | 同上（且 `!e.altKey`） | L8582–L8593 |
| `F` / `f` | 一般 | 視角歸位全覽（`fitCameraToModel()`） | 焦點在 `INPUT`/`TEXTAREA`/`SELECT`/`contentEditable` 時不觸發 | L9033 |
| `Delete` / `Backspace` | 一般 | 主畫面：刪除目前選取的量測標註（`selectedAnnotation` 非空時）；截圖標記彈窗開啟時：刪除已選取之標記 | 焦點在 `INPUT`/`TEXTAREA`/`SELECT`/`contentEditable` 時不觸發 | L9033 / 標記區塊 |
| `Ctrl+A` / `Cmd+A` | 一般（僅截圖標記彈窗） | 全選截圖標記畫布上的所有標記並切至選取模式 | 同上 | 標記區塊 |

### 6.2 滑鼠與觸控手勢

| 操作 | 行為 | 實碼位置 |
|---|---|---|
| 畫布左鍵拖曳／單指拖曳 | 旋轉模型（`OrbitControls`：`LEFT: ROTATE`, `ONE: ROTATE`） | L2936–L2944 |
| 畫布中鍵拖曳 | 旋轉模型（`MIDDLE: ROTATE`，並透過 `auxclick` + `mousedown` 阻擋瀏覽器預設自動捲動） | L2938, L8557–L8564 |
| 畫布中鍵雙擊 | 視角歸位全覽（`fitCameraToModel()`） | L9022–L9032 |
| 畫布右鍵拖曳 | 平移畫面（`RIGHT: PAN`） | L2939 |
| 雙指捏合／雙指拖曳 | 縮放＋平移（`TWO: DOLLY_PAN`）；若剖面正在拖曳會自動讓渡給 `OrbitControls` | L2943, L8173–L8178 |
| 雙指雙擊（觸控） | 視角歸位全覽（單次輕觸 ≤ 300ms、兩次間隔 < 500ms） | L9039–L9055 |
| `Ctrl` / `Shift` / `Cmd` + 點零件 | 移動模式：複選零件；爆炸狀態：複選以建立群組 | L8268, L8295 |
| 底部控制條／左側工具列雙擊空白處 | 解除釘選並重設停靠位置（清除對應 `localStorage` 座標） | L6726, L6880 |

---

## §7 改動影響矩陣（Change-Impact Matrix）

動手改任何功能前，請先查對下表確認連動檢查點：

| 開發任務情境 | 主要修改點 | 必須連動檢查點 | 常見雷區 |
|---|---|---|---|
| **新增頂層工具列按鈕或底部／輔助面板** | `<body>` HTML、左側 `<aside>`（`asideToolbar`）或 `#top-toolbar`、對應事件監聽 | `featureTriggerMap`、`exitOtherFunctions()`、`closeAuxPanels()`、`autoHidePanels`、離線 `<style>`、若可停靠需加入 `initDockableBars()` | 忘記加進 `featureTriggerMap` 導致面板重疊；忘記 `consumeHoverRecallClick()` 導致滑回點一下反而關掉功能 |
| **修改畫布點擊、懸停或拖曳互動** | `renderer.domElement` `pointerdown` (L8137)、`window` `pointermove` (L8312)、`releaseSectionDrag` (L8450) | 所有 `pending*` 旗標、雙指讓渡 (`!e.isPrimary`)、`controls.enabled` 還原、`isDraggingForPanel()` | `pointercancel` 或提早 `return` 漏還原 `controls.enabled`，造成視角永遠卡死無法旋轉 |
| **調整動態剖面功能** | `setSectionEnabled`、`updateClipPlane`、`rebuildSectionCaps`、`switchSectionAxis`、`animate()` 紅綠警示 | `pointerdown` 中心軸與剖面拖曳分支、基準面／零件面點擊對齊、`switchTab()` 呼叫 `updateClipPlane()` | 把 `sectionBar` 誤加進 `autoHidePanels`；或忘記點中心軸時清除 `pendingFaceHit/pendingDatumHit` 導致放開被點面正視覆蓋 |
| **調整爆炸圖功能** | `ExplodeSystem`、`replanExplode`、`updateExplodeLines`、`ensureExplodeVisualsCache` | `exitExplodeFunction()` 的 `wasActive` 守衛、`transformControl` 的 `explodeManualOffset` 反算、`switchTab()` 的 `resetImmediately()` + `invalidate()` | 未檢查 `wasActive` 就復原零件座標，導致把「移動模式」移好的零件誤重置 |
| **新增或修改量測模式／標註** | `setMeasureMode`、`handleMeasureClick`、`updateMeasureHoverHint`、`classifySmartMeasure`、`addMeasureCallout` | `clearMeasureTempState()`、`clearMeasure()`、`measureLabels` / `measureAnnotations` / `measureUndoStack`、`pointerdown` 標註拖曳與 `switchTab()` | 新增暫存陣列卻漏清於 `clearMeasureTempState()`，造成切模式或切分頁殘留幽靈線／點 |
| **調整零件移動／旋轉功能** | `syncMovePivot`、`transformControl`、`rotateControl`、`recordMovedTransforms`、`applyHomeFromMovedIfNeeded` | `exitMoveFunction()`、`selectedMoveMeshes`、`bothActiveGizmo`、爆炸狀態共用 `transformControl` 分支、`isGizmoDragging` | 改動 `transformControl` `objectChange` 時破壞 `!moveEnabled && isExplodeActive()` 分支 |
| **新增每分頁或每零件狀態** | 狀態變數或 `mesh.userData` / `group.userData`、`buildGroupFromOcctResult`、`createDemoModel` | `switchTab()` 存取／重置邏輯、`applyStyleToMesh()`、`rebuildPartsList()` | 新狀態未在 `switchTab()` 處理，導致 A 分頁設定外洩到 B 分頁 |
| **調整 UI 樣式、RWD 或 HTML 匯出** | `<style>` (L8–L890)、`<body>` (L892–L1546)、`btnShareHtml` | 確認所有用到的 class 均存在 `<style>`、`hidden`/`flex` 切換配對、停靠樣式 (L487–L699) 與 Space 手機避讓規則 (L874–L889)、`outerHTML` 匯出後重新開啟測試 | 使用未收錄的 Tailwind class 靜默失效；更改既有 DOM ID 破壞 `initDockableBars` 或 CSS 選擇器 |
| **新增或調整鍵盤快速鍵** | `window` `keydown` 監聽器 | 避開 L8566 `[LOCKED / DO NOT MODIFY]` 區塊（`Space`/`Esc`/`Ctrl+7`）、加入 `INPUT/TEXTAREA/SELECT/contentEditable` 輸入豁免 | 在數值框輸入數字或空白時誤觸快速鍵 |

---

## §8 手動回歸驗證清單（Regression Checklist）

每次修改 `Leo 3D Viewer.html` 後，請在瀏覽器直接開啟檔案並至少跑完與異動相關的項目（大改動則全跑）：

- [ ] **1. 檔案開啟與多頁隔離**：雙擊離線開啟無 Console 報錯 → 拖曳匯入一個含原色 `.STEP`（自動進「原色」模式）→ 再開第二個分頁切換配色為「單色」→ 切回第一分頁確認配色自動回復「原色」，且未殘留量測／爆炸／基準面。
- [ ] **2. 功能互斥與自動收合**：開啟「量測」→ 滑鼠移到模型空白處等 > 0.3 秒確認面板自動收合但仍可量測 → 滑回「量測」按鈕叫回面板後 0.8 秒內點按鈕，確認**不會**誤關功能 → 直接改點「剖面」，確認量測狀態與暫時預覽立即清除且面板不重疊。
- [ ] **3. 剖面互動不打架**：開啟剖面 → 在畫布左鍵拖曳剖面提示面（確認模型不旋轉、放開後視角可正常旋轉）→ 輕點中心 X/Y/Z 軸（確認切換軸向且不被點面正視覆蓋）→ 點零件面確認正視並對齊剖切 → 拉到軸向極限確認提示面轉紅閃爍。
- [ ] **4. 爆炸 × 移動座標保護**：進入「移動」平移某零件並確認出現原位幽靈 → 切換到「爆炸」不拉動進度直接退出，或拉動爆炸後在爆炸中拖曳零件再按「復原」→ 確認移動結果與爆炸復原互不誤傷；測試 `Ctrl` 複選兩零件按「群組」與「解散」。
- [ ] **5. 量測 5 模式與標註管理**：依序測點對點（頂點吸附＋ΔX/ΔY/ΔZ）、面對面、線對線、孔對孔、線長／孔徑／弧長自動判斷 → 點「快速標註」出整體 L×W×H → 拖曳標註文字確認引線跟著動 → 單擊標註（不拖曳）刪除並按「復原」→ 切換 `mm` / `in` 確認數值換算正確。
- [ ] **6. 鎖定快速鍵與視角控制**：按 `Space` 開啟 3D 視圖選擇器、點任一面轉視角、按 `Esc` 關閉；按 `Ctrl+7` 切等角視圖；按 `F` 與滑鼠中鍵雙擊確認全覽歸位；把焦點點進任一數字 `<input>` 按 `Space` / `F` 確認不誤觸。
- [ ] **7. 零組件面板與顯示樣式**：測試單件隱藏／全部顯示、孤立檢視、半透明、單件改色（CMYK/Hex）、刪除與「還原」；切換「帶邊塗彩／塗彩／移除隱藏線」與基準面（前／上／右）。
- [ ] **8. 截圖與單檔 HTML 匯出**：點透明背景截圖確認預覽正常可下載 PNG；點「匯出單檔檢視器」下載 `_share.html`，**重新於新分頁離線開啟**確認能正常渲染模型並匯入 `.STEP`。

---

## §9 文件同步維護協議

為了避免這套文件隨未來迭代失真，每次修改 `Leo 3D Viewer.html` 時須遵守以下同步規則：

1. **必須同步更新 `docs/ARCHITECTURE.md` 的時機**：
   - 新增／刪除頂層 `let` 狀態變數或 `userData` 欄位 → 更新 **§4**。
   - 新增／移除功能按鈕、面板、子系統或 `localStorage` 鍵值 → 更新 **§3、§4.3、§5.1、§7**。
   - 調整 `pointerdown/move/up` 事件順序、互斥邏輯或 `switchTab()` 清理項目 → 更新 **§5** 對應熱點與流程圖。
   - 新增／修改鍵盤快速鍵或手勢 → 更新 **§6**。
2. **需要更新 `AGENTS.md` 的時機（極少）**：僅當新增／解除「絕對禁區」、新增跨全站的結構紅線，或調整 `docs/ARCHITECTURE.md` 章節編號時才更新，並維持 `AGENTS.md` **≤ 120 行**。
3. **行號校對時機**：一般小修無須為了差幾行頻繁重寫全部行號（符號名稱才是主錨點）；但當單次改動超過 100 行或大區塊搬移時，請用 §1.2 的 PowerShell 腳本重新校對主要區段行號。
