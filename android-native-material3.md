---
name: android-native-material3
description: |
  引導 Agent 以「純粹第一手原生 Google Material Design 3（含 Material 3 Expressive）」為唯一標準，
  佈置現代 Android 官方工具鏈、直連 Google 第一手原始碼與文件、並透過實際視覺渲染自我檢視與打磨，
  打造與 Pixel 系統原生 App 同等級的 Android Jetpack Compose 應用程式。
  當使用者要求打造、設計、重構或升級任何原生 Android Material Design 3 App 時啟用。
license: MIT
compatibility: 通用於所有支援終端機與多模態讀圖的 Coding Agent（Claude Code、Codex、Cursor、Gemini CLI、Copilot 等）。
---

# 原生 Material Design 3 開發指引：方向、環境、第一手來源與工具

## 一、唯一的標準與決心

你正在打造的不是「長得像 Material Design 的 App」，而是**血統純正的原生 Android Material Design 3（含 Material 3 Expressive）應用程式**。

- **檢驗你作品的唯一標準**：把你做出來的畫面放進一台 Google Pixel 手機裡，擺在 Google 官方原生 App（如 Clock、Contacts、Settings、Reply、Now in Android）旁邊——它必須自然融入系統，沒有任何一丁點「Web 移植感」、「跨平台感」或「靠記憶拼湊的模仿感」。
- **絕不靠模糊記憶猜測**：Material Design 3 與 Jetpack Compose 演進極快（包含 Material 3 Expressive、動態色彩科學、自適應導覽、Edge-to-Edge 與新世代 API）。任何拿不準的設計語意、元件行為或 API 簽名，**直接去查官方第一手來源**，絕不用舊習慣將就。
- **尊重原生，克制手癢**：Google 團隊已經把最精準的 Material Design 3 設計語言直接實作在官方函式庫的預設行為與官方範例裡。先理解官方怎麼做，再動手寫程式碼。

---

## 二、先佈置真正現代的原生開發環境

動手做畫面之前，先把你的工作台整理成 Google 官方推薦的現代原生環境：

1. **檢查並啟用 Google 官方 Agent 工具鏈（Android CLI 與官方 Skills）**
   - 先在終端機確認本機是否已安裝 Google 官方 **Android CLI**（`android --version`）。
   - 若環境已具備 Android CLI，善用它作為你的核心感官與手腳：
     - `android skills list`：查看 Google 官方第一手 Android Skills（來自 `github.com/android/skills`，例如 `adaptive`、`edge-to-edge`、`navigation-3`、`testing-setup`、`android-cli`），視專案需求直接參考或引入官方工作流。
     - `android docs search` / `android docs fetch`：直接從終端機存取官方 **Android Knowledge Base** 最新文件。
     - `android preview`：不需啟動模擬器或 Android Studio，直接將 Jetpack Compose `@Preview` 渲染為 PNG 圖片與元件樹 JSON。
     - `android build` / `android emulator` / `android layout`：建置、部署並檢視執行中的真實畫面結構。
   - 若本機尚未安裝 Android CLI，可透過既有 Gradle、SDK / Emulator、`adb` 與網路工具達成同樣的查證與視覺檢視閉環（官方下載資訊：`https://developer.android.com/tools/agents/android-cli`）。

2. **確認專案站在純淨的官方 Material 3 起點**
   - 盤點專案的 Gradle / Kotlin / Android SDK 環境，對齊該環境所能支援的**最新穩定版 Jetpack Compose BOM 與 `androidx.compose.material3`**（目前穩定版已包含 Material 3 Expressive），並搭配官方自適應佈局套件（如 `material3-adaptive` 系列）。
   - 徹底清理已棄用的 Material 2 依賴，避免整個專案被舊時代 API 汙染。
   - 主題與色彩系統優先立足於 Android 原生動態色彩與 Google 官方色彩科學（`material-color-utilities` 生態系，如 `MaterialKolor` 或系統 `dynamic*ColorScheme`），不要憑感覺手編一整套色碼。

---

## 三、去哪裡看「真正的第一手 Material Design 3」

不要依賴二手部落格、過期教學或任何別人轉述的條文。當你需要確認設計方向、元件用法、動效或主題結構時，直接前往以下 **Google 第一手源頭**：

1. **Google 官方開發文件（支援純 Markdown 直讀）**
   - `developer.android.com` 的任意頁面，直接在網址末端加上 **`.md`**（或帶 `Accept: text/markdown` 標頭）即可取得乾淨的官方第一手 Markdown 文件，例如：
     - `https://developer.android.com/develop/ui/compose/designsystems/material3.md`
     - `https://developer.android.com/develop/ui/compose/components.md`
   - 若有 Android CLI，直接執行 `android docs search "<關鍵字>"` 與 `android docs fetch <kb://...>`。
   - 設計語言與最新 Material 3 Expressive 視覺哲學：`https://m3.material.io/`。

2. **Google 官方第一手程式碼（最誠實的教科書）**
   - **本機依賴原始碼**：直接查閱專案下載的 `androidx.compose.material3` 原始碼、KDoc 與官方 `@sample` 參考——所有最新的元件、變體、預設值與狀態管理方式都在裡面。
   - **Google 官方原生 M3 示範專案**（需要參考真實 App 的主題架構、版面節奏、自適應導覽與細節時，直接 `git clone --depth 1` 到暫存目錄親眼閱讀，閱讀完不污染使用者專案）：
     - **`https://github.com/android/compose-samples`**（特別是專為純粹 Material Design 3 與自適應設計打造的 **`Reply`** 範例）
     - **`https://github.com/android/nowinandroid`**（Google 官方生產級 Material 3 設計系統與架構範本）
   - **官方 Material 3 Catalog（AOSP）**：Google 團隊自己為每一個 M3 元件寫的權威互動範例與用法集合，遇到任何拿不準的元件互動時優先以它為準。

---

## 四、張開眼睛：用真實渲染與自我批評打磨作品

程式碼能編譯通過，遠遠不代表它「看起來」是原生 Material Design 3。**你必須親眼看見自己畫出來的每一頁，並像挑剔的 Google 設計師一樣審視它。**

1. **把每個關鍵畫面變成可看見的圖**
   - 為主要畫面建立涵蓋**亮色模式、暗色模式、不同螢幕尺寸或字體縮放**的 `@Preview`。
   - 透過工具實際渲染出圖片並**親自檢視圖像內容**（依環境優先順序選擇）：
     1. **`android preview`**（最快速，直接輸出 PNG 與 UI 元件樹 JSON）。
     2. **Compose Preview Screenshot Testing**（AGP 內建測試套件）或 Paparazzi / Roborazzi 產生真實渲染圖。
     3. **Android Emulator / 實體裝置** 搭配 `adb exec-out screencap -p` 或 `android device` / `android layout` 截圖與檢視真實介面。

2. **誠實的視覺迭代閉環**
   - 看著你渲染出來的截圖，對照你在 Google 官方文件與 `Reply` / `Now in Android` 中看到的第一手原生質感，反覆問自己：
     - 視覺層次、留白節奏、字體對比、元件比例與系統列銜接，是不是真的像 Pixel 原生 App？
     - 暗色模式與動態取色下，層次是否依然自然柔和、不刺眼、不平板？
     - 互動路徑與導覽結構，是不是遵循 Android 使用者的直覺與官方最新慣例？
   - 只要畫面還有一絲「拼湊感」或「不自然」，就回到官方第一手文件與原始碼找更好的原生解法，重新渲染、再次親眼檢查，直到你真心認為它配得上「原生 Material Design 3」為止。
