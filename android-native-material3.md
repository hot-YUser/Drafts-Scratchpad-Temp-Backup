---
name: android-native-material3
description: |
  以零妥協、全自動工程護欄打造 100% 原生 Google Material Design 3（含 Material 3 Expressive）Android Jetpack Compose App。
  當使用者要求開發、重構、設計或檢查任何 Android App、Jetpack Compose UI、Material Design 3 / MD3 / M3E 介面時自動啟用。
  此 Skill 強制 Agent 先建立編譯期與測試期防弊護欄（Detekt + Compose Rules + Konsist 架構契約測試）、使用 Google 官方色彩演算法與原生元件預設值，並在所有紅綠燈檢查通過前禁止宣稱完成。
license: MIT
compatibility: 適用於 Android Jetpack Compose (Kotlin / Gradle) 專案與支援執行終端機指令（./gradlew）的 Coding Agent。
metadata:
  version: "1.0.0"
  target_stack: "Jetpack Compose + Material 3 1.5.0 (Expressive) + MaterialKolor + Detekt + Konsist"
---

# Android 原生 Material Design 3 全自動工程執行規範

你的核心目標是產出 **100% 第一手原生 Google Material Design 3（MD3 / M3 Expressive）** 的 Android App，而非「用底層原語模仿出來的假 MD3」。

**最高指導原則**：
1. **第一手真理來源在官方程式碼中**：原生 MD3 的完整 Design Tokens（間距、圓角、色彩狀態層、高度色階、動效物理）已內建於 `androidx.compose.material3` 元件預設值中。**不覆寫樣式參數，就是最純粹的原生 MD3。**
2. **用編譯與測試約束自己，不靠主觀自評**：開始寫任何畫面之前，必須先在專案中自動建立會讓 Build Fail 的靜態分析與架構測試。
3. **禁止球員兼裁判**：防弊規則一旦建立，**嚴禁**為了讓 Build 通過而放寬、刪除、註解、新增 `excludes` 或 `@Ignore` 任何規則。

---

## 執行流程（必須嚴格依序完成 Phase 0 → Phase 4）

### Phase 0：環境盤點與依賴鎖定（禁止混用 Material 2）

在寫任何程式碼前，先讀取專案的 `gradle/libs.versions.toml`、`build.gradle.kts`、`app/build.gradle.kts`：

1. **對齊相容的最新官方 Compose Material 3**：
   - 若專案環境為 Kotlin 2.2+ 且可設 `compileSdk 37.1`（AGP 9+），鎖定最新穩定版 `androidx.compose:compose-bom:2026.12.00`（或 `2026.11.01` 以上），取得 **Material 3 `1.5.0` 穩定版**（完整內建 Material 3 Expressive 穩定 API）。
   - 若專案使用較舊 AGP/SDK 且升級會破壞既有設定，則鎖定該環境相容的最新穩定版 Compose BOM 與 `androidx.compose.material3`，並於內部記錄實際版本以對應 API。
2. **必備官方依賴**：
   - `androidx.compose.material3:material3`
   - `androidx.compose.material3:material3-adaptive-navigation-suite`（自適應導覽必備）
   - `androidx.compose.material:material-icons-extended`（或專案既有向量圖示，僅限圖示不可引入 M2 元件）
   - `com.materialkolor:material-kolor-material3:6.1.0`（內嵌 Google 官方 `material-color-utilities` HCT 演算法，全自動生成官方色階）
3. **物理拔除 Material 2**：
   - Compose Material 2（`androidx.compose.material:material`）已正式棄用。必須從所有 `build.gradle.kts` 與 Version Catalog 中徹底移除，禁止留存。
4. **第一手 API 查證**：
   - 撰寫不確定的 M3 元件（特別是 M3 1.5.0 的 stateful `SliderState`、`TextFieldState`、`TopAppBar` scroll behavior、Expressive 元件）前，優先從本機 Gradle Cache 的官方 sources/API 查證簽名，禁止憑舊記憶猜測已棄用重載。

---

### Phase 1：全自動建立「硬性防弊護欄」（寫 UI 前必須先完成）

在撰寫任何業務畫面之前，自動在專案建立以下兩層確定性檢查（若專案已存在則合併強化，**不得削弱既有規則**）：

#### 1.1 Detekt + Compose Rules 靜態分析
- 加入 Detekt Gradle Plugin 與 `detektPlugins("io.nlopez.compose.rules:detekt:0.6.10")`（或與專案 Detekt 版本相容之最新版）。
- 建立／更新根目錄 `detekt.yml`，強制啟用以下規則（違規即失敗）：

```yaml
Compose:
  Material2:
    active: true

style:
  ForbiddenImport:
    active: true
    excludes: ['**/ui/theme/**']
    imports:
      - value: 'androidx.compose.material.*'
        reason: '禁止使用已棄用的 Material 2，必須改用 androidx.compose.material3。'
      - value: 'androidx.compose.foundation.shape.RoundedCornerShape'
        reason: '禁止手刻圓角，必須使用 MaterialTheme.shapes 或 M3 元件預設形狀。'
      - value: 'androidx.compose.ui.draw.shadow'
        reason: '原生 M3 使用 Surface(tonalElevation) 與 surfaceContainer 色階分層，禁止手加陰影。'
      - value: 'androidx.compose.foundation.text.BasicText*'
        reason: '禁止降級使用底層 BasicText / BasicTextField，必須使用 M3 的 Text / OutlinedTextField / TextField。'
```

*(註：若專案使用 `androidx.compose.material.icons.*`，請在 `ForbiddenImport` 中精確列舉封鎖 M2 元件或僅排除 `icons`，避免誤殺官方圖示。)*

#### 1.2 Konsist 設計系統契約單元測試
- 在測試依賴中加入 `testImplementation("com.lemonappdev:konsist:0.18.1")`。
- 建立 `app/src/test/.../Material3DesignSystemContractTest.kt`（確保 `ui.theme` 以外的所有正式 UI 程式碼都受約束）：

```kotlin
import com.lemonappdev.konsist.api.Konsist
import com.lemonappdev.konsist.api.verify.assertFalse
import org.junit.Test

class Material3DesignSystemContractTest {

    private fun nonThemeUiFiles() = Konsist.scopeFromProduction()
        .files
        .filter { it.text.contains("@Composable") }
        .filterNot { it.packagee?.fullyQualifiedName?.contains(".ui.theme") == true }

    @Test
    fun `UI layers must not hardcode raw colors`() {
        nonThemeUiFiles().assertFalse { file ->
            file.text.contains(
                Regex("""Color\(\s*0x|Color\.(White|Black|Gray|LightGray|DarkGray|Red|Blue|Green|Yellow|Cyan|Magenta)""")
            )
        }
    }

    @Test
    fun `UI layers must use MaterialTheme typography tokens instead of hardcoded fontSize or TextStyle`() {
        nonThemeUiFiles().assertFalse { file ->
            file.text.contains(Regex("""fontSize\s*=|TextStyle\("""))
        }
    }

    @Test
    fun `UI layers must not override default shapes on Material 3 components`() {
        nonThemeUiFiles().assertFalse { file ->
            file.text.contains(
                Regex("""\b(Button|FilledTonalButton|ElevatedButton|OutlinedButton|TextButton|Card|ElevatedCard|OutlinedCard|FilterChip|AssistChip|InputChip|SuggestionChip|NavigationBar)\s*\([^)]*\bshape\s*=""")
            )
        }
    }
}
```

- 完成 Phase 1 後，立刻執行 `./gradlew detekt testDebugUnitTest` 確認護欄本身能正常編譯並執行。

---

### Phase 2：演算法自動生成第一手官方 Theme（零手編色碼）

**絕對禁止 AI 憑空發明一組 30~40 個 HEX 色碼填進 `lightColorScheme` / `darkColorScheme`。**

1. **全螢幕邊到邊（Edge-to-Edge）**：
   - 在 `MainActivity.onCreate()` 的 `setContent` 之前呼叫 `enableEdgeToEdge()`。
   - 不手繪假狀態列背景；內容區域一律透過 `Scaffold` 的 `innerPadding` 與 `WindowInsets` 處理系統列避讓。
2. **演算法驅動的官方 `Theme.kt`**（放於 `ui/theme/`）：
   - Android 12+（`Build.VERSION.SDK_INT >= Build.VERSION_CODES.S`）且啟用動態取色時：優先使用系統原生 `dynamicLightColorScheme(context)` / `dynamicDarkColorScheme(context)`。
   - Android 12 以下或使用者指定品牌主色時：使用 `MaterialKolor` 的 `rememberDynamicColorScheme(...)`（基於 Google 官方 `material-color-utilities`，`specVersion = ColorSpec.SpecVersion.SPEC_2025`），僅傳入 **1 顆語意品牌種子色（`seedColor`）**，由官方 HCT 演算法數學計算全部 40+ 個亮／暗色角色與 `surfaceContainer*` 色階。
   - 主題包裝：
     - M3 `1.5.0+`：使用 **`MaterialExpressiveTheme`**（自動套用 `MotionScheme.expressive()` 物理彈簧動效與 Expressive 形狀／字體系統）。
     - M3 `1.4.x`：使用標準 `MaterialTheme`。
   - **保留官方 `Typography` 與 `Shapes` 比例尺**：除非使用者指定品牌字體家族（僅替換 `fontFamily`），禁止破壞 M3 的字級、行高、字距比例。

---

### Phase 3：原生 MD3 畫面建構鐵律（Zero-Invention Protocol）

撰寫所有 `@Composable` 畫面時，必須嚴格遵守以下結構映射——**凡是有官方標準元件的場景，嚴禁自己用 `Box` / `Row` / `Column` 拼裝**：

#### 3.1 零覆寫原則（Zero-Override）
- 呼叫 M3 元件時，**優先不傳任何 `colors`、`shape`、`elevation`、`contentPadding` 覆寫參數**，讓元件直接吃官方 Token。
- 需要區分視覺層級時，**切換官方變體**，而不是魔改同一個元件：
  - 按鈕 5 階：`Button`（主行動）→ `FilledTonalButton`（次要重點）→ `ElevatedButton` → `OutlinedButton` → `TextButton`（低強調）
  - 卡片 3 階：`Card`（Filled）→ `ElevatedCard` → `OutlinedCard`
  - 若為 M3 1.5.0：善用官方 Expressive 元件如 `ToggleButton`、`ButtonGroup`、`SplitButton`、`FloatingToolbar`、`WavyProgressIndicator`、`LoadingIndicator`。

#### 3.2 標準元件強制映射表（禁止 Div-Soup）
| UI 場景 | 必須使用的官方原生元件 | 禁止寫法 |
|---|---|---|
| 頁面頂部欄 | `TopAppBar` / `MediumTopAppBar` / `LargeTopAppBar` + `TopAppBarDefaults.exitUntilCollapsedScrollBehavior()` + `Scaffold(Modifier.nestedScroll(...))` | 用 `Row` 手刻 Header、忘記掛 `nestedScroll` |
| 主導覽架構 | `NavigationSuiteScaffold`（自動依螢幕寬度切換 `NavigationBar` / `NavigationRail` / `NavigationDrawer`） | 自己用 `Row` 畫底部 Tab 列或寫死裝置判斷 |
| 清單項目 | M3 官方 **`ListItem`**（`headlineContent` / `supportingContent` / `leadingContent` / `trailingContent`） | 用 `Row` + `Column` + 手動 `padding(16.dp)` 拼列表 |
| 文字輸入框 | `OutlinedTextField` / `TextField`（M3 1.5.0 優先使用 `TextFieldState` + `rememberTextFieldState()` 重載） | `BasicTextField` + 手刻外框 |
| 搜尋介面 | `SearchBar` / `DockedSearchBar` | `Row` + `Box` 畫假搜尋圓角框 |
| 篩選與切換 | `FilterChip` / `SingleChoiceSegmentedButtonRow` / `MultiChoiceSegmentedButtonRow` / `Switch` / `Checkbox` | 自訂可點選 `Box` 膠囊標籤 |
| 底部彈窗與對話框 | `ModalBottomSheet` / `AlertDialog` / `DatePickerDialog` / `TimePicker` | 自訂半透明 `Box` 遮罩 |
| 下拉更新與提示 | `PullToRefreshBox` / `SnackbarHost`（透過 `Scaffold`） | 自製浮動 Toast 條 |

#### 3.3 現代 MD3 色彩與層次系統（無邊框美學）
- **禁止全頁白底配黑框線或厚重陰影**。
- 必須使用 MD3 五階 Surface Container 建立自然的無邊框層級：
  - 頁面底層：`MaterialTheme.colorScheme.surface` 或 `surfaceContainerLowest`
  - 群組區塊 / 卡片：`surfaceContainerLow` → `surfaceContainer` → `surfaceContainerHigh` → `surfaceContainerHighest`
  - 文字與次要資訊：`onSurface`（主文字）、`onSurfaceVariant`（副標／說明／圖示）、`outlineVariant`（極淡 `HorizontalDivider`）
  - 語意強調：`primary` / `onPrimary`、`primaryContainer` / `onPrimaryContainer`、`secondaryContainer`、`tertiaryContainer`、`errorContainer`

#### 3.4 排版、間距與無障礙底線
- 文字樣式 100% 綁定 `MaterialTheme.typography.*`（`display*`、`headline*`、`title*`、`body*`、`label*`）。
- 遵循 4dp / 8dp 基準網格（頁面水平邊距通常為 `16.dp`，群組間距 `16.dp`–`24.dp`，元件間距 `8.dp`–`12.dp`）。
- 所有可點擊互動元件維持 Android 原生最小觸控目標 **`48.dp`**，圖示提供語意 `contentDescription`（純裝飾圖示傳 `null`）。
- 必須為每個核心畫面提供亮色 + 暗色 `@Preview(uiMode = ...)` 預覽函式。

---

### Phase 4：全自動強制驗收閘門（未全數綠燈禁止結束任務）

在向使用者報告完成之前，**必須親自執行以下所有指令並確認全部退出碼為 `0`**：

1. **完整編譯檢查**：
   ```bash
   ./gradlew assembleDebug
   ```
2. **靜態防弊規則檢查**：
   ```bash
   ./gradlew detekt
   ```
3. **Konsist 原生 MD3 契約與單元測試檢查**：
   ```bash
   ./gradlew testDebugUnitTest
   ```
4. **防作弊完整性自我審計**：
   - 檢查 `git diff -- detekt.yml **/Material3DesignSystemContractTest.kt`：確認過程中**沒有**為了過關而刪除、放寬、註解或繞過任何 Phase 1 建立的規則。
   - 若有任何一項失敗：**禁止向使用者交差或要求使用者手動修復**，必須自行回到程式碼改用正規 M3 API，重新執行上述步驟直到全部綠燈。
5. **結案回報清單**：
   - 簡短回報使用的 Compose BOM / Material 3 版本、是否啟用 `MaterialExpressiveTheme` + 動態取色、`assembleDebug` / `detekt` / `testDebugUnitTest` 的執行結果，以及實作的畫面與官方 M3 元件清單。