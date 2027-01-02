# Leo 3D Viewer — AI 開發防雷規則（AGENTS.md）

> 本專案為單檔離線 CAD 3D 檢視器（支援 `.STEP / .STP / .IGES / .IGS`），唯一原始碼位於 [Leo 3D Viewer.html](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/Leo%203D%20Viewer.html)（9,418 行、無建置工具、無 Tailwind CDN）。
> **動手改任何程式碼前，必先遵守以下禁區與紅線，並依下方路由表查閱 [docs/ARCHITECTURE.md](file:///C:/Users/leo/OneDrive/桌面/Leo%203D%20Viewer/docs/ARCHITECTURE.md)。**

---

## ⛔ 絕對禁區（No-Touch Zones）

1. **三大巨型 Base64 單行依賴（嚴禁整行讀入、嚴禁全文覆寫或修改）**：
   - `L1549`（1.15 MB）：Three.js + Addons 打包檔（暴露 `globalThis.THREE`）
   - `L1550`（15.7 KB）：客製 classic-script `THREE.TransformControls`
   - `L1744`（10.43 MB）：內嵌 `occt-import-js@0.0.22`（JS + WASM）
   - 搜尋或掃描原始碼時，**永遠跳過 0-based 行索引 `1548, 1549, 1743`**（安全指令見 `docs/ARCHITECTURE.md` §1.2）。
2. **已鎖定快速鍵（`// [LOCKED / DO NOT MODIFY]`，L8566–L8593）**：
   - `Space`（切換 3D 視圖選擇器）、`Escape`（關閉視圖選擇器）、`Ctrl+7 / Cmd+7`（等角視圖）均已由使用者確認鎖定，**禁止修改、攔截或覆寫**。
3. **`OCCT_SOURCES` 載入順序（L1743）**：本地 Base64 必須保持第 1 順位，CDN 僅作備援，不可對調。

---

## 🚨 六條高壓紅線（防「改 A 死 B」）

1. **離線靜態 CSS 白名單**：`<style>`（L8–L890）只收錄有限的 Tailwind utility class，**沒有 Tailwind CDN**。使用任何新 class 前必先確認已定義，否則必須手動補進 `<style>`；面板顯隱須成對操作 `hidden`／`flex`。
2. **互斥狀態機＋自動收合同步登錄**：面板 `hidden` 不等於功能關閉（`*Enabled`）。新增頂層按鈕或面板必同步更新 `featureTriggerMap`、`exitOtherFunctions()`、`closeAuxPanels()`，若需自動收合再補上 `autoHidePanels` 與 `consumeHoverRecallClick()`（注意：`sectionBar` 刻意不自動收合）。
3. **畫布滑鼠／觸控 8 層搶權鏈**：修改 `renderer.domElement` 的 `pointerdown`／`pointermove`／`releaseSectionDrag`（`pointerup` / `pointercancel`）時，必須尊重既有優先序、保留雙指讓渡（`!e.isPrimary`），並保證所有結束與中斷分支都還原 `controls.enabled` 與清理 `pending*` 旗標。
4. **爆炸 × 移動座標互斥保護**：`ExplodeSystem` 與 `Move` 共用 `mesh.position / quaternion`、`userData.basePos / baseQuat` 與 `transformControl`。退出爆炸前必須維持 `wasActive` 守衛，避免誤把移動模式已移好的零件彈回原位；修改 `transformControl` 時須兼顧 `!moveEnabled && isExplodeActive()` 分支。
5. **分頁隔離契約**：凡與單一模型綁定的狀態或暫存物件，必須在 `switchTab()` 完整存取（如 `group.userData.colorMode`）或清理歸零，避免跨分頁污染。
6. **單檔自體匯出純淨度**：`btn-share-html` 直接匯出 `'<!DOCTYPE html>\n' + document.documentElement.outerHTML`。不可留下會導致匯出檔重開失敗的殘留 DOM 狀態，且不可隨意更改既有關聯 CSS／停靠邏輯的 DOM ID。

---

## 🗺️ 修改前任務路由表（必讀 `docs/ARCHITECTURE.md` 章節）

| 你準備修改的情境 | 動手前必讀章節 |
|---|---|
| 搜尋原始碼、確認檔案區段或安全讀取方式 | §1 檔案解剖與安全讀取指南 |
| 調整相機、投影、ViewCube、座標軸或 `animate()` | §2 渲染引擎與三場景架構 |
| 新增工具列按鈕、面板、下拉選單或調整自動收合 | §3、§5.1、§5.5、§7 |
| 調整畫布點擊、拖曳、懸停、雙指手勢或 `OrbitControls` | §5.2、§6.2、§7 |
| 修改動態剖面、基準面或點面正視 | §3 (#3, #6)、§4.1 C、§5.2 |
| 修改爆炸圖、零件移動／旋轉或 `TransformControls` | §3 (#7, #9)、§4.1 D/F、§4.2、§5.3 |
| 修改量測模式、吸附、圓孔偵測或 3D 標註 | §3 (#8)、§4.1 E、§5.2 |
| 修改 STEP/IGES 匯入、配色、零組件清單或多分頁 | §3 (#1, #2, #4, #5)、§4.1 A、§5.4 |
| 修改 CSS 樣式、RWD、停靠位置或單檔 HTML 匯出 | §4.3、§5.5、§5.6 |
| 新增或調整鍵盤快速鍵 | §6.1（並嚴守 L8566 鎖定區） |

---

## ✅ 改碼後必做驗證與文件同步

1. **手動回歸驗證**：修改 `Leo 3D Viewer.html` 後，依 `docs/ARCHITECTURE.md` §8 執行對應回歸項目（涉及互斥、事件鏈、座標或分頁時必測跨功能交叉劇本）。
2. **文件同步義務**：凡新增／刪除頂層 `let`、`userData` 欄位、`localStorage` 鍵值、功能面板、事件優先序或快速鍵，須依 `docs/ARCHITECTURE.md` §9 同步更新對應章節（本檔僅於紅線或架構章節變動時更新，並維持 ≤ 120 行）。
3. **修改前先徵詢同意**：所有主要功能必須保留；若發現功能有問題需修正或建議移除項目，必須先回報並取得使用者同意後才可動手修改。
4. **Commit 後提醒推上 GitHub**：每次改碼完成、經使用者確認並建立本機 Git commit 後，主動提醒使用者是否要同步 `Leo 3D Viewer.html` → `index.html` 並推上 GitHub（`origin/main` 供 GitHub Pages 部署；未經同意不主動 push）。
