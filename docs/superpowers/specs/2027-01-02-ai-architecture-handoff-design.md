# Leo 3D Viewer — AI 接手架構與防雷手冊設計規格

- **日期**：2027-01-02
- **狀態**：已確認並完成實作與驗收
- **目標專案**：[Leo 3D Viewer.html](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/Leo%203D%20Viewer.html)（單檔離線 CAD 3D 檢視器，約 12.02 MB、9,418 行）

---

## 1. 意圖與背景（Why）

`Leo 3D Viewer.html` 目前是一個高度功能化的單檔離線 CAD 檢視器（支援 `.STEP / .STP / .IGES / .IGS`、多分頁、配色系統、動態剖面、爆炸圖、5 模式智慧量測、零件移動旋轉、基準面、ViewCube、3D 視圖選擇器、截圖與單檔 HTML 匯出）。

使用者目前**暫不拆分程式碼結構**，但希望在未來交由 AI（或開發者）接手修改功能、修 Bug 時，能有一份權威且可執行的「專案架構與防雷手冊」。原因在於該檔案把約 7,865 行業務邏輯與 86 個頂層可變全域狀態（`let`）放在單一 `<script>` 內，且存在多處隱性耦合（事件搶權、互斥狀態機、座標覆蓋、靜態 CSS 白名單、自體 HTML 匯出）。若缺乏清楚的邊界與紅線文件，任何新對話接手都很容易出現「改 A 死 B、Bug 亂飛」的回歸災難。

---

## 2. 目標、非目標與反目標

### 目標（Goals）
1. **每次新對話自動載入防雷紅線**：建立極精簡的根目錄入口規則檔，讓 AI 接手時第一時間就看到不可違反的紅線與任務查閱路徑，不依賴使用者每次口頭提醒。
2. **完整且可驗證的架構與耦合地圖**：建立深度架構參考手冊，完整盤點檔案解剖、渲染架構、10 大子系統邊界、86 個全域狀態與 `userData` 歸屬、以及 6 大「改 A 死 B」耦合熱點。
3. **可執行的修改前檢查與回歸驗證**：提供「改 X 必查 Y」的異動影響矩陣，以及覆蓋跨功能互動的手動瀏覽器回歸測試劇本。
4. **耐行號偏移與可持續維護**：所有程式碼定位皆採用「**精確符號名稱（函式／變數／DOM ID）＋ 參考行號區間**」雙重錨定，並明定未來修改程式後的文件同步規則。

### 非目標（Non-Goals）
- **不動任何一行 `Leo 3D Viewer.html`**：該檔案在本次任務中為嚴格唯讀來源（0 位元組變更）。
- **不做程式碼模組化拆分或導入建置工具**：不引入 Node.js、Vite、npm 或重構 HTML 結構。
- **不撰寫終端使用者教學手冊**：本文件讀者為接手維護的 AI Agent 與開發者，不是一般終端用戶。
- **不深入拆解第三方內嵌套件內部實作**：`three.js`（L1549）與 `occt-import-js`（L1744）僅記錄版本、載入方式、對外整合邊界與 Base64 保護規範。

### 反目標（Anti-Goals）
- 把根目錄規則檔寫成冗長長文（超過 120 行），導致 AI 略讀或浪費 context token；或在多個入口檔重複貼上規則造成內容漂移。
- 寫出空泛的通用工程建議（例如「注意命名規範」），卻沒點名實際符號（如 `featureTriggerMap`、`exitOtherFunctions`、`autoHidePanels`、`consumeHoverRecallClick`、`ExplodeSystem`、`switchTab`、`pending*` 旗標）。
- 只寫行號不寫符號名稱，導致後續改動幾行後整份文件定位失效。
- 憑記憶推測或遺漏實碼中的全域狀態、`userData` 欄位、`localStorage` 鍵值或 `[LOCKED / DO NOT MODIFY]` 行為。

---

## 3. 環境與實作約束

1. **原始碼保護**：`Leo 3D Viewer.html` 全程不得被修改（完工後須驗證檔案雜湊／大小與原本一致）。
2. **三大巨型 Base64 單行禁區**：
   - `L1549`（約 1.15 MB）：打包版 Three.js + Addons
   - `L1550`（約 15.7 KB）：客製 classic-script `TransformControls`
   - `L1744`（約 10.43 MB）：內嵌 `occt-import-js@0.0.22`（JS + WASM）
   - 撰寫文件與未來維護皆禁止整檔讀取或用全文工具掃入這三行原始內容。
3. **本機環境現況**：目前工作目錄尚未初始化 Git，PATH 中未偵測到 Node.js／npm／Git，因此規格與交付物均為純 Markdown 文件，且所有回歸驗證預設為可直接在瀏覽器開啟執行的手動驗證劇本，並使用 Windows PowerShell 做唯讀內容比對與驗證。
4. **語言與命名約定**：說明文字使用繁體中文（台灣慣用工程用語）；所有函式名、變數名、DOM ID、CSS class、事件名稱與 `localStorage` 鍵值必須與原始碼**逐字一致**。

---

## 4. 方案比較與選型（Approaches）

| 方案 | 結構 | 優點 | 缺點／取捨 |
|---|---|---|---|
| **方案 A（採用）**：雙層結構 | 根目錄 `AGENTS.md`（精簡紅線與路由）＋ `GEMINI.md`（極簡指標）＋ `docs/ARCHITECTURE.md`（完整架構與耦合地圖） | 新對話自動載入關鍵紅線、不浪費 context、深度細節完整保留且單一真相來源（不重複貼規則） | 大幅改動架構時須同步檢查兩個層級（但 `AGENTS.md` 紅線極穩定） |
| 方案 B：單一完整手冊 | 僅 `ARCHITECTURE.md` | 只有一個檔案，最無同步成本 | 新開對話時多數 AI harness 不會自動預載，必須每次口頭提醒讀取 |
| 方案 C：雙層＋多份模組卡 | `AGENTS.md` + `docs/ARCHITECTURE.md` + `docs/modules/*.md` | 單檔更短、適合多檔案大型團隊專案 | 程式碼仍在單一 HTML 內，拆太多文件會割裂跨模組耦合脈絡並加重維護負擔 |

**選型理由**：方案 A 直接對應使用者「讓 AI 接手時立刻知道架構與防雷、不改 A 死 B」的核心目的；同時透過「`GEMINI.md` 僅指向 `AGENTS.md`，不複製規則」的設計，兼顧 Gemini／Antigravity 與其他通用 Agent 工具的自動載入，且完全避免規則雙份漂移。（此 `AGENTS.md`＋極簡 `GEMINI.md` 雙入口配置為設計師建議方案，交付時一併請使用者確認。）

---

## 5. 交付物詳細規格

本次將產出以下 **3 個檔案**（均位於工作區根目錄 `C:\Users\leo\OneDrive\桌面\Leo 3D Viewer\` 之下）：

### 5.1 `AGENTS.md`（根目錄自動載入防雷規則與任務路由）
- **篇幅上限**：嚴格控制在 **80–120 行以內**，確保任何 AI session 啟動時可完整消化不佔空間。
- **必含章節**：
  1. **專案定位一句話摘要**：說明 [Leo 3D Viewer.html](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/Leo%203D%20Viewer.html) 為單檔離線 CAD 檢視器及唯一原始碼位置。
  2. **絕對禁區（No-Touch Zones）**：明列 3 行 Base64 依賴（`L1549`、`L1550`、`L1744`）不可整行讀入或改寫；明列 `[LOCKED / DO NOT MODIFY]` 快速鍵區塊（`Space` 視圖選擇器、`Esc` 關閉、`Ctrl+7` 等角視圖）禁止變更。
  3. **6 條高壓紅線（Golden Rules）**：每條 1–2 行，直接點出核心機制與對應檔案錨點：
     - 靜態 CSS 白名單：使用任何 Tailwind utility class 前，必須先確認 `<style>` 內已定義，否則必須補寫。
     - 互斥與自動收合：新增頂層功能按鈕／面板必須同步登錄 `featureTriggerMap`、`exitOtherFunctions()`、`closeAuxPanels()` 與 `autoHidePanels`。
     - 畫布事件搶權鏈：修改 `renderer.domElement` 的 `pointerdown/move/up` 時，必須尊重既有 8 層優先序，並保證所有分支在結束／中斷時恢復 `controls.enabled` 與清理 `pending*` 旗標。
     - 座標寫入衝突：爆炸與移動共用 `mesh.position/quaternion` 與 `userData.basePos/baseQuat`，退出或復原前必須確認功能狀態，不可覆蓋另一功能的結果。
     - 分頁隔離：任何與單一模型綁定的狀態，必須在 `switchTab()` 完整存取或重置。
     - 自體 HTML 匯出純淨度：`btn-share-html` 直接輸出 `document.documentElement.outerHTML`，不可在 DOM 上留下會破壞匯出檔重新初始化的殘留狀態。
  4. **修改前任務路由表（Task Routing Table）**：以表格列出常見修改情境（加按鈕／面板、改滑鼠點擊或拖曳、改剖面、改爆炸、改量測、改移動、改分頁／匯入／配色、改樣式／版面、改快速鍵），對應到必須先閱讀的 `docs/ARCHITECTURE.md` 章節編號。
  5. **改碼後同步維護義務**：明定修改 `Leo 3D Viewer.html` 後必須執行對應回歸清單，並在新增全域狀態、子系統、事件分支或面板時同步更新 `docs/ARCHITECTURE.md`。

### 5.2 `GEMINI.md`（Gemini / Antigravity 薄指標）
- **篇幅上限**：**≤ 10 行**。
- **內容規範**：僅宣告本專案的開發規範與架構紅線以根目錄 `AGENTS.md` 為準，並要求在修改任何程式前先讀取 `AGENTS.md` 與對應的 `docs/ARCHITECTURE.md` 章節。**嚴禁複製任何具體規則內容**，確保單一真相來源。

### 5.3 `docs/ARCHITECTURE.md`（完整專案架構、耦合地圖與回歸驗證手冊）
- **定位**：AI 與開發者在動手改 `Leo 3D Viewer.html` 前按需查閱的權威工程地圖。
- **必含 9 大章節**：
  1. **§1 檔案解剖與安全讀取指南**
     - 完整區段表：`<head>` & `<style>`（離線 Tailwind CSS + 游標 + Space 手機適配）、`<body>`（所有主要 UI 容器與 DOM ID）、3 個 Base64 vendor script（內容、大小、暴露全域物件與版本）、主應用 `<script>`。
     - 明確提供「安全檢視此 12MB 單檔的指令範例」（跳過 `L1549/L1550/L1744` 的 PowerShell 搜尋方式），避免未來 AI 把 10MB Base64 塞爆上下文。
  2. **§2 渲染引擎與三場景架構**
     - 說明 3 個獨立 Three.js Scene（主場景 `scene`、左下角座標軸 `triadScene`、右上角互動方塊 `vcScene`）、2 組相機（`orthoCamera` / `perspCamera` 與 `activeCamera` 切換）、`OrbitControls`、2 組 `TransformControls`（`transformControl` 平移 + `rotateControl` 旋轉，使用 `movePivot`）、以及 `animate()` 渲染迴圈的更新順序。
     - 附一張 Mermaid 架構圖呈現 Scene / Camera / Controls / Overlay 之間的關係。
  3. **§3 十大核心子系統邊界地圖**
     - 逐一盤點以下 10 個子系統，每個子系統以統一格式列出「職責、核心符號與參考行號、操控的 DOM ID、操控的 3D 物件／Group、進入與退出函式」：
       1. CAD 匯入與 STEP 原色解析（`OCCT_SOURCES`、`createOcctInstance`、`parseStepPartColors`、`buildGroupFromOcctResult`、`importCadFile`）
       2. 多分頁與模型生命週期（`tabs`、`createTab`、`switchTab`、`renderTabs`、`createDemoModel`）
       3. 視角、投影、ViewCube、3D 視圖選擇器與基準面（`setProjectionMode`、`fitCameraToModel`、`animateCameraToDir`、`vcScene`、`rebuildViewSelector3D`、`setViewSelectorEnabled`、`updateDatumPlanes`）
       4. 顯示樣式與配色系統（`applyStyleToMesh`、`applyStyleAll`、`applyMultiTheme`、`setColorMode`、`syncColorModeUI`、`cmykToHex/hexToCmyk`）
       5. 零組件清單與零件快顯選單（`rebuildPartsList`、`selectPart`、`showPartQuickMenu`、`updateRestoreButton`、孤立／隱藏／半透明／釘住／刪除還原）
       6. 動態剖面系統（`clipPlane`、`setSectionEnabled`、`updateClipPlane`、`rebuildSectionCaps`、`switchSectionAxis`、`pickSectionAxis`、`applySectionFaceNormal`）
       7. 爆炸圖系統（`ExplodeSystem`、`assignAutoExplodeGroups`、`replanExplode`、`updateExplodeLines`、`ensureExplodeVisualsCache`、群組／解散／動畫／幽靈）
       8. 智慧量測與標註系統（`setMeasureEnabled`、`setMeasureMode`、`handleMeasureClick`、`classifySmartMeasure`、`detectCylinderFromHit`、`fitCircle2D/3D`、`addOverallDimension`、`autoArrangeMeasureLabels`、`deleteSelectedAnnotation`、`undoDeleteAnnotation`）
       9. 零件移動與旋轉系統（`syncMovePivot`、`clearMoveSelection`、`recordMovedTransforms`、`applyHomeFromMovedIfNeeded`、`updateMoveInputsDisplay`、`moveGhostGroup`、自由拖曳／平移／旋轉／增量步進）
       10. UI 外殼、停靠工具列、截圖與單檔匯出（`initDockableBars`、`initDraggableAside`、`btnShot`、`btnShareHtml`、`showToast`）
  4. **§4 狀態歸屬清冊（State Ownership Registry）**
     - **完整覆蓋所有頂層可變變數**（經程式掃描確認之全部 ~86 個頂層 `let`），按所屬子系統分表列出：變數名、初始值／型別、寫入者、讀取者、以及切分頁時是否重置。
     - **完整盤點 `userData` Schema**：區分掛在零件 `mesh.userData`（如 `basePos`、`baseQuat`、`baseScale`、`explodeManualOffset`、`explodeDir`、`explodeGroupId`、`multiColor`、`originalColor`、`transparentMode`、`edgeLine`、`_smartEdgeData` 等）、模型根節點 `group.userData`（如 `colorMode`、`hasOriginalColors`）與互動輔助物件 `userData`（如 `datum`、`viewDir`、`annotation`）的所有欄位。
     - **持久化儲存清冊**：列出全部 `localStorage` 鍵值（`leo_3d_viewer_dock_v1`、`leo_3d_viewer_aside_pos_v1`）及其資料格式與重設觸發方式（雙擊復位）。
  5. **§5 六大「改 A 死 B」耦合熱點詳解**
     - 針對前段分析確認的 6 個高風險熱點，逐一說明「運作機制 → 為什麼容易壞 → 正確改法與防呆檢查」：
       1. **功能互斥狀態機＋滑鼠自動收合**：含 `featureTriggerMap`（capture 階段）、`exitOtherFunctions()`、`closeAuxPanels()`、`autoHidePanels`、`PANEL_AUTO_HIDE_MS (300ms)`、`PANEL_HOVER_RECALL_CLICK_GUARD_MS (800ms)`、`consumeHoverRecallClick()` 的完整時序與狀態說明（附 Mermaid 流程圖）。
       2. **畫布滑鼠／觸控 8 層搶權優先序鏈**：精確列出 `pointerdown`、`pointermove`、`pointerup`、`pointercancel` 各分支優先序、所有 `pending*` 旗標生命週期、雙指手勢讓渡與 `controls.enabled` 還原契約（附 Mermaid 流程圖）。
       3. **零件變換座標多方爭奪（Explode × Move × Delete/Restore）**：釐清 `basePos/baseQuat` 基準點建立時機、為何 `exitExplodeFunction()` 必須先判斷 `wasActive` 才執行 `resetImmediately()`、移動歸位與爆炸復原各自的邊界。
       4. **多分頁切換狀態清理清單（`switchTab`）**：明確區分「每分頁保留（`colorMode`）」、「每分頁重建（`ExplodeSystem.captureBaseTransforms`、零件清單、相機、剖面）」與「全域強制歸零（爆炸、量測、選取、孤立、基準面）」三類狀態。
       5. **離線靜態 Tailwind CSS 白名單機制**：解釋 `<style>` 覆蓋規則、檢查某 class 是否存在的查詢方法、以及動態切換 class（如 `hidden`/`flex`、`bg-cadAccentSoft`）與 Space 手機版 media query 的注意事項。
       6. **單檔自體匯出（`btn-share-html`）與已鎖定不變量**：說明 `document.documentElement.outerHTML` 的副作用風險、`OCCT_SOURCES` 本地 Base64 優先＋CDN 備援機制，以及 `[LOCKED / DO NOT MODIFY]` 區塊的保護範圍。
  6. **§6 鍵盤快速鍵、滑鼠與觸控操作契約**
     - 完整列出所有 `keydown` / 滑鼠中鍵／右鍵／雙擊／雙指觸控綁定，明確標註「🔒 已鎖定（不可更動）」與「一般互動」，並註明編輯輸入框（`INPUT/TEXTAREA/SELECT/contentEditable`）時的豁免規則。
  7. **§7 改動影響矩陣（Change-Impact Matrix）**
     - 以查詢表列出至少 8 種高頻開發任務（「新增工具列按鈕或面板」、「修改畫布點擊／拖曳行為」、「調整剖面功能」、「調整爆炸功能」、「新增或修改量測模式」、「調整移動／旋轉功能」、「新增每分頁或每零件狀態」、「調整 UI 樣式或匯出」），明確列出「主要修改點」、「必須連動檢查點」、「常見雷區」。
  8. **§8 手動回歸驗證清單（Regression Checklist）**
     - 針對跨功能耦合設計的實戰測試劇本（以 Checkbox 條列，每項有操作步驟與預期結果），至少涵蓋：
       - 檔案匯入（STEP 含原色／無原色、多分頁切換無污染）
       - 互斥與自動收合（切功能不疊面板、滑離收合後滑回按鈕不誤關）
       - 剖面互動（拖曳剖面 vs 輕點中心軸切向 vs 點面正視 vs 雙指縮放不卡死）
       - 爆炸 × 移動交叉測試（先移動零件 → 開爆炸 → 關爆炸 → 確認移動位置未被誤復原；Ctrl 群組／解散）
       - 量測互動（5 模式取點、快速長寬高、拖曳標籤、刪除與復原、切換單位 mm/in）
       - 視角與鎖定快速鍵（`Space` 3D 視圖選擇器、`Esc` 關閉、`Ctrl+7` 等角、`F` 與中鍵雙擊歸位）
       - 截圖與單檔 HTML 匯出（匯出之 `_share.html` 離線重新開啟可正常運作）
  9. **§9 文件同步維護協議**
     - 明確規範後續每次修改 `Leo 3D Viewer.html` 後，哪些變動必須同步更新 `docs/ARCHITECTURE.md`（與極少數需要更新 `AGENTS.md` 的情況），以及定期校對行號區間的時機。

---

## 6. 交給實作者（Builder）自行決定的細節

以下細節由實作者於撰寫文件時直接決定，無須再回頭確認：
- Mermaid 圖表的節點命名與排版細節（須確保符合標準 Mermaid `flowchart TD/LR` 語法，節點含括號時加上雙引號）。
- 86 個頂層變數在 §4 中的分組方式與表格欄位精簡程度（前提是 **100% 全數涵蓋、無遺漏**）。
- 行號區間的顆粒度（例如記錄到函式或區段起迄行號），前提是每一項定位都同時附帶**精確符號名稱**。
- 安全 PowerShell 查詢指令的具體寫法（須符合 Windows PowerShell 5.1 語法）。

---

## 7. 驗收標準（Verification Criteria）

實作完成後，必須透過唯讀腳本與人工檢查驗證以下項目全數通過：
1. **原始碼零變更**：`Leo 3D Viewer.html` 的檔案大小（12,045,573 bytes）與 SHA-256 雜湊值與動工前完全一致。
2. **符號零幻覺**：`AGENTS.md` 與 `docs/ARCHITECTURE.md` 中所有引用的函式名、變數名、DOM ID、`userData` 欄位與 `localStorage` 鍵值，經腳本比對均真實存在於 `Leo 3D Viewer.html`（0 個不存在的名稱）。
3. **狀態 100% 覆蓋**：經腳本掃描 `Leo 3D Viewer.html` 全部頂層 `let/var` 與 `userData.*` 欄位，確認全數收錄於 `docs/ARCHITECTURE.md` §4。
4. **篇幅與單一真相合規**：`AGENTS.md` ≤ 120 行；`GEMINI.md` ≤ 10 行且不含重複規則。
5. **連結與格式正確**：所有檔案連結使用有效路徑，Mermaid 語法無非法標籤或未加引號之特殊字元。
