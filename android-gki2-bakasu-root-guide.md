# Android GKI 2.0（BakaSU + SUSFS）通用 Root 與全認證復刻指南

本指南適用於已解鎖 Bootloader 的 **Android GKI 2.0** 裝置（`arm64-v8a`，核心為 `android12-5.10` 至 `android17-6.18`），採用 **GKI 內建核心模式（不使用 LKM、不修改 `init_boot`）**，從雲端編譯核心、刷入 BakaSU 與 SUSFS 到配置全套模組。

> **終極目標（全部必須通過，缺一不可）**
> 1. **Play 安全防護認證**：Play 商店顯示「裝置已獲得認證」
> 2. **Play Integrity 判定**：三綠全過（`MEETS_BASIC_INTEGRITY`、`MEETS_DEVICE_INTEGRITY`、`MEETS_STRONG_INTEGRITY`）
> 3. **Google Pay 安全性規範**：感應支付設定診斷顯示「你的手機符合安全性規範／手機符合安全性規定」，且無未通過認證提示
> 4. **Google 訊息 RCS 即時通訊（實測傳訊）**：Google 訊息 → 設定 → RCS 即時通訊顯示「狀態：已連線」（無「連線中斷」或狀態碼 `4001`），**且必須實測向 Google 訊息內的 Gemini（或其他 RCS 對象）成功發送 RCS 訊息並收到回覆**（不可僅憑設定頁顯示「已連線」判過，因 ACS 配置成功但 `TachyonPhoneRegistration` 遭拒時設定頁仍會顯示已連線）
> 5. **維持既有 LSPosed 模組啟用原狀**：設備上原本已啟用的 LSPosed / Xposed 模組與作用域必須**維持啟用原狀**（不可為了過關而停用既有模組），在全部模組正常運作的前提下通過前四項認證才算達成
>
> 若任一項未通過或有既有 LSPosed 模組被意外停用，皆視為未完成，必須依第九節的「未達成終極目標之深度查驗流程」逐層排查直到全數通過。

---

## 零、Agent 零上下文接手入口（Router 與執行契約）

任何全新 Session 的 Agent 讀到本檔時，依下表直接路由，不須向使用者重問已定案的工具與硬體前提：

### 1. 任務分支路由表

| 使用者指令或情境 | 直接接手路徑 |
| --- | --- |
| **「EvoX／AOSP 17 ROM 有新更新」／提供新版 ROM ZIP** | 走 **保留資料升級**：先查 [`hot-YUser/OP13_AOSP_KernelSU_SUSFS` Releases](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/releases) 是否已有對應 `6.6.z` 通刷包（有則直接下載免重編，無則觸發 `build_universal.yml`）→ 照 **第十二節 4. (5)** 核對 ARB、Dirty Flash 系統與補刷核心 → 依第九節實機驗收全部 5 項終極目標 |
| **原廠系統新機 Root 或 OTA 後補 Root** | 依第二節偵測機型與核心：Pixel／通用 GKI 走 **第三節情境 A**（`coolzyd9107`）；一加原廠 OOS 走 **第三節情境 B**（`huangdihd`）→ 接第四至九節驗收全部 5 項終極目標 |
| **突然掉認證／Keybox 或 PIF 到期** | 直接跳 **第十節第 4 點（6 步自救 SOP）** → 依第九節實機驗收全部 5 項終極目標 |
| **切換證明模擬工具或單獨更新模組** | 跳 **第八節三方案對照** 與 **第十節第 2–3 點** → 依第九節實機驗收全部 5 項終極目標 |

### 2. 固定實機檔案與已定案技術棧（單一事實來源）

- **實機環境（僅 Android，Windows 端以 `adb`／`fastboot` 操作）**：
  - **OnePlus 13（`dodge`）**：陸版 `PJZ110` 硬體（`ro.boot.prjname=23821`、`ro.boot.rf_version=Q_V1_P14`）轉國際版 `CPH2653`。陸版硬體行動訊號仰賴 `fix-signal-oneplus13`（僅靠 `post-fs-data.sh` 掛載修補後的 `oplusstanvbk.img`，切勿執行其 OOS 15 防卡米 Action）；底包須嚴格確認無 Anti-Rollback 降級（`16.0.3.50x+` 起禁降級）；使用 Evolution X 時關閉 ROM 內建 `TrickyStore / PIF` 並保留 `PlayIntegrityFork`。
  - **Pixel 8a（`akita`）**：原廠系統，使用 `TEESimulator v4` + `Tricky-Addon` 即可（免裝 `PlayIntegrityFork`）；替換核心時對齊原廠 `boot.img` 壓縮格式（第五節）。
- **已定案技術棧**：
  - 核心模式：**Built-in 內建 `BakaSU + SUSFS`**（僅替換 `boot`，不動原廠 `init_boot`；SUSFS 無法在 LKM 模式運作）。
  - 模組主線：`Hybrid-Mount` ＋ `susfs4ksu-module`（執行 Action 前必先拆斷 `ksu_susfs` 與 `ksud` 硬連結）＋ `ZygiskNext` ＋ **`TEESimulator v4` + `Tricky-Addon v5.0-beta.4+`** ＋ **`HMA-OSS`（隱藏應用列表與開發人員選項）** ＋ 原版 `LSPosed`（使用者提供時優先，否則以 `Vector` 備用）＋ `GPhotosUnlimited`（選用）。
  - 個人基礎設施：AOSP 17 通用核心建置倉 [`hot-YUser/OP13_AOSP_KernelSU_SUSFS`](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS)；維護者自架跨專案通用上游監聽服務（純出站 HTTPS 輪詢並以 `repository_dispatch` 觸發建置，主機連線資訊、路徑與憑證僅存私人環境，不記載於公開文件）；本指南備份倉 [`hot-YUser/Drafts-Scratchpad-Temp-Backup`](https://github.com/hot-YUser/Drafts-Scratchpad-Temp-Backup)。

### 3. 硬閘門（遇到下列 3 種狀況必須先停下向使用者確認）

1. **Anti-Rollback 閘門**：新版 ROM 的底包／韌體版本低於手機現有版本時，立刻中止刷入並回報風險。
2. **CRC 驗證失敗閘門**：`OP13_AOSP_KernelSU_SUSFS` 的 `verify_crc.py` 輸出 `CRC FAIL` 或偵測到 `CONFIG_MODULE_SIG_FORCE=y` 時，先跑 `-f build_clean_baseline=true` 切分原因並回報差異清單，經使用者同意再啟動階段二，嚴禁盲刷。
3. **錢包／訊息資料清除閘門**：解除 Google Pay 或 Google 訊息 RCS 失敗快取鎖死時一律優先採無損精準清除（見第九節第 6 節第 6–7 點）；若必須執行 `pm clear com.google.android.apps.walletnfcrel` 或 `pm clear com.google.android.apps.messaging`，務必先向使用者確認無未備份綁定卡與訊息資料。

### 4. 完成判準與收尾義務

- **未在實機親驗通過文首全部 5 項終極目標（Play 安全防護已認證、Play Integrity 三綠 `STRONG`、Google Pay 符合安全性規範、Google 訊息 RCS 實測向 Gemini 發送訊息成功並收到回覆、全部既有 LSPosed 模組維持啟用原狀，且 OnePlus 13 行動訊號正常）前，不得宣告完成**；任一項未過即依第九節第 6 點與第十節第 4 點反覆排查至全過。
- 驗收通過後，清除手機 `/data/local/tmp/` 與 Windows 暫存目錄；若本次遇到新踩坑或流程調整，主動更新本指南並同步 Commit／Push 至 `hot-YUser/Drafts-Scratchpad-Temp-Backup`。

---

## 一、元件清單與版本原則

所有專案在最新 Commit 領先 Release 時，一律優先抓取最新 Commit 的 GitHub Actions 構建產物。

| 類別 | 專案 | 用途 | 構建來源原則 |
| --- | --- | --- | --- |
| 通用 GKI 核心 | [coolzyd9107/GKI_BakaSU_SUSFS](https://github.com/coolzyd9107/GKI_BakaSU_SUSFS) | 雲端編譯集成 BakaSU 與 SUSFS 的 GKI 2.0 核心 | Fork 至個人帳號後以 Actions 單獨編譯對應版本 |
| 一加專用核心（原廠 OOS） | [huangdihd/OnePlus_BakaSU_SUSFS](https://github.com/huangdihd/OnePlus_BakaSU_SUSFS) | 一加原廠 OxygenOS / ColorOS 專用 BakaSU + SUSFS 核心（不可用通用 GKI，也不可用於第三方 AOSP） | 直接自最新 Release 下載對應機型、OOS 與核心版本的 `AK3_OP*` 包 |
| 一加 AOSP 17 通用核心 | [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS) | OnePlus 13 LineageOS 24 / AOSP 17 生態通用 Built-in BakaSU + SUSFS v2.4.0 核心（ThinLTO＋三 ROM 即時 KMI 門禁＋上游異動自動發 Release） | 直接自最新 Release（`<KVER>-<YYYYMMDD>`）下載對應 `6.6.z` 的單一 `AK3-*.zip`（詳見第三節情境 C 與第十二節） |
| Root 管理器 | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | 管理 Root 權限與 `ksud` CLI | 優先取 `main` 分支最新 `Build Manager` CI 產物 |
| 掛載元模組 | [Hybrid-Mount/meta-hybrid_mount](https://github.com/Hybrid-Mount/meta-hybrid_mount) | KernelSU 掛載元模組（OverlayFS） | 優先取最新 Commit 對應 Release / CI 產物 |
| 隱藏核心層 | [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) | SUSFS 使用者態控制模組與 `ksu_susfs` | 優先取預設分支最新 `Build and Release` CI 產物 |
| Zygisk 實作 | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) | 獨立 Zygisk 環境 | 取最新 Release |
| 硬體證明模擬（三選一） | [qwq233/OhMyKeymint](https://github.com/qwq233/OhMyKeymint) / [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator) / [beakthoven/TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS) | 攔截或接管 `keystore2` 並以 Keybox 簽發證明鏈；三者互斥且皆可通過全部四項認證目標（差異見第八節） | `OhMyKeymint` 取 `master` 最新 CI（Android 13+）；`TEESimulator` 取 `dev` 最新 Release / CI；`TrickyStoreOSS` 取最新 Release |
| 證明模擬 WebUI（選用） | [KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) | 繁體中文圖形管理介面，**同時支援 `OhMyKeymint`、`TEESimulator v4` 與 `TrickyStoreOSS`**（勾選 App、切換模式、設定修補日期、匯入 Keybox） | 優先取 `main` 最新 CI 產物（`v5.0-beta.4+`） |
| Keybox 來源 | [keybox.kowx712.cc](https://keybox.kowx712.cc/) | 提供 `keybox.xml` | 下載列表第一個檔案 |
| Xposed 框架（首選） | 原版 LSPosed（無公開載點） | 現代 Xposed 框架（Zygisk 模組），開啟全部模組亦不影響四項認證 | 由使用者提供 ZIP（例：`LSPosed-v2.2.2-7954-release.zip`），有提供時優先採用 |
| Xposed 框架（備用） | [JingMatrix/Vector](https://github.com/JingMatrix/Vector) | 公開開源 Xposed 框架（與原版 LSPosed 二選一，不可同時啟用） | 使用者未提供原版 LSPosed ZIP 時使用，取 `master` 最新 Release / CI |
| 完整性修正 | [osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) | 抓取並套用最新指紋與系統屬性 | 優先取 `main` 分支最新 `Android CI` 產物 |
| 應用列表隱藏 | [frknkrc44/HMA-OSS](https://github.com/frknkrc44/HMA-OSS) | Zygisk 層隱藏 Root／LSPosed／Shizuku／檢測類 App 與開發人員選項（**切勿隱藏 `gr.nikolasspyr.integritycheck`，避免 `APP_UID_MISMATCH (-7)`**） | 取最新 Release（Zygisk 模組 ZIP＋管理器 APK） |
| 相簿無限備份（選用） | [Rev4N1/GPhotosUnlimited](https://github.com/Rev4N1/GPhotosUnlimited) | 透過 Zygisk 偽裝 Google Photos（不改 `/system`、不影響認證） | 優先取 `main` 分支最新 `Android CI` 產物 |
| 第三方 Recovery（選用） | [OrangeFox Official](https://orangefox.download/) / [Pixel Tensor AIO](https://github.com/leegarchat/twrp_device_google_pixels) | 自訂觸控 Recovery（不影響四項認證） | 獨立 `recovery` 分區用官方版；Pixel `vendor_boot` 用 AIO 版 |

---

## 二、前置條件與設備偵測

### 1. 本機環境（Windows PowerShell）

安裝並確認以下工具已在 `PATH` 中：

- Android Platform Tools（`adb`、`fastboot`）
- GitHub CLI（`gh`，需先執行 `gh auth login`，權限含 `repo`、`workflow`）
- Python 3（打包 CI 散檔模組與選用腳本）

準備剩餘空間至少 2 GB 的磁碟目錄，以下範例以 `D:\android_root` 作為工作目錄。

> **本機操作避坑提醒**
> - **多裝置防誤刷**：同時接上多台 Android 裝置時，所有 `adb` 與 `fastboot` 指令一律加上 `-s <SERIAL>` 指定目標序號。
> - **磁碟暫存重定向**：若同步執行 `fastboot update`（移除 `-w` 保留資料更新系統），`fastboot` 會在 `%TEMP%` 解壓超過 6 GB 的分區映像；系統碟空間不足時，執行前先設定 `$env:TEMP = 'D:\tmp'; $env:TMP = 'D:\tmp'`，並事先比對新舊 `bootloader` 與 `radio` 版本防降級。
> - **PowerShell 多行指令避坑**：Windows PowerShell 傳遞含管線（`|`）、雙引號或換行的命令給 `adb shell "su -c '...'"` 時容易遭截斷；複雜步驟一律以 LF（`\n`）寫成本機 `.sh` 檔推送至 `/data/local/tmp/` 再執行。

### 2. 讀取設備核心版本、KMI 與分區槽位

接上 USB 並啟用 USB 偵錯後執行：

```powershell
adb devices -l
adb shell "uname -r; getprop ro.product.cpu.abi; getprop ro.boot.slot_suffix; getprop ro.build.display.id"
```

判讀方式（以 `6.1.176-android14-11-g...` 為例）：

- **核心版本號（`KERNEL_VER`）**：取最前段數字，例如 `6.1.176`、`6.6.92`、`5.15.149`。
- **Android KMI（`ANDROID_VER`）**：看版本字串中的 `androidXX` 標記（`android12` / `android13` / `android14` / `android15` / `android16` / `android17`）。
  - `6.1` 以上版本在編譯腳本填 `auto` 即可自動對應。
  - `5.10` 與 `5.15` 橫跨多個 Android KMI，必須明確填寫對應的 `android12`、`android13` 或 `android14`。
- **目前槽位（`SLOT`）**：A/B 設備會回傳 `_a` 或 `_b`（後續刷入 `boot_a` 或 `boot_b`）；非 A/B 設備為空值（直接刷入 `boot`）。

---

## 三、取得 GKI 2.0 核心（BakaSU + SUSFS）

### 情境 A：一般 GKI 2.0 裝置（使用 `coolzyd9107/GKI_BakaSU_SUSFS` 雲端編譯）

1. 將 `coolzyd9107/GKI_BakaSU_SUSFS` Fork 到個人 GitHub 帳號（`<YOUR_USER>/GKI_BakaSU_SUSFS`）；若已有舊 Fork，先同步至最新上游：

```powershell
gh repo sync <YOUR_USER>/GKI_BakaSU_SUSFS -b main
```

2. 觸發單版本雲端編譯（依步驟二測得的數值替換 `<KERNEL_VER>` 與 `<ANDROID_VER>`；`6.1` 以上 `<ANDROID_VER>` 填 `auto`，`build_time` 填 `N` 代表使用當下 UTC 時間）：

```powershell
gh workflow run main.yml `
  --repo <YOUR_USER>/GKI_BakaSU_SUSFS `
  --ref main `
  -f build_kernel_version=true `
  -f kernel_version_filter=<KERNEL_VER> `
  -f kernel_android_version=<ANDROID_VER> `
  -f kernelsu_branch=main `
  -f build_time=N `
  -f release_type=Actions
```

3. 監看編譯進度並下載產物（編譯約需 15 至 20 分鐘）：

```powershell
$runId = (gh api "repos/<YOUR_USER>/GKI_BakaSU_SUSFS/actions/runs?per_page=1" | ConvertFrom-Json).workflow_runs[0].id
gh run watch $runId --repo <YOUR_USER>/GKI_BakaSU_SUSFS --interval 20 --exit-status

New-Item -ItemType Directory -Force -Path D:\android_root\kernel | Out-Null
gh run download $runId --repo <YOUR_USER>/GKI_BakaSU_SUSFS --dir D:\android_root\kernel\artifact
```

下載目錄 `D:\android_root\kernel\artifact\BakaSU_kernel-*\` 內含編譯完成的核心 `Image` 與 `tools\magiskboot`。

### 情境 B：一加（OnePlus）原廠 OxygenOS / ColorOS 裝置（使用 `huangdihd/OnePlus_BakaSU_SUSFS` 專用核心）

一加機型不可混用通用 GKI 核心，改從 [huangdihd/OnePlus_BakaSU_SUSFS](https://github.com/huangdihd/OnePlus_BakaSU_SUSFS) 最新 Release 直接下載對應機型、OxygenOS / ColorOS 大版本與核心版本號的 `AK3_OP*` 包（例：`AK3_OP13_OOS16_android15-6.6.118_BakaSU_35259_SuSFS_v2.4.0.zip`）：

```powershell
$opTag = (gh api repos/huangdihd/OnePlus_BakaSU_SUSFS/releases/latest | ConvertFrom-Json).tag_name
New-Item -ItemType Directory -Force -Path D:\android_root\kernel | Out-Null
gh release download $opTag --repo huangdihd/OnePlus_BakaSU_SUSFS --pattern "AK3_<MODEL>_OOS<VER>_*<KERNEL_VER>*.zip" --dir D:\android_root\kernel --clobber
```

### 情境 C：一加（OnePlus）第三方 AOSP 17 ROM（使用 `hot-YUser/OP13_AOSP_KernelSU_SUSFS` 通刷 Release）

第三方 AOSP 17 ROM（LineageOS 24.0、Evolution X 12.5、crDroid v13 等）與原廠 OxygenOS（`6.6.118`）及通用 GKI 皆不相容，但彼此基於同一套 `LineageOS/android_kernel_oneplus_sm8750`（`lineage-24.0`）樹且在 `CONFIG_MODVERSIONS=y` 下會忽略 `vermagic` 版本前綴。直接自 [hot-YUser/OP13_AOSP_KernelSU_SUSFS Releases](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/releases) 下載對應手機 `6.6.z` 小版號的通刷核心包（已自動通過三套主流 ROM 全量 KMI / CRC 驗證）即可，無須重跑 Actions。完整的原理演進、三 ROM 實驗實證、上游監聽容器部署與維護劇本見第十二節。

---

## 四、下載管理器、全部模組與 Keybox

### 1. 下載 Keybox

以瀏覽器開啟 [https://keybox.kowx712.cc/](https://keybox.kowx712.cc/)，下載列表中的**第一個檔案**，存至 `C:\Users\YUser\Downloads\keybox.xml`。

### 2. 下載 BakaSU 管理器與 6 個模組

以下腳本自動比對並抓取最新 Commit 的 CI 構建或最新 Release：

```powershell
$root = 'D:\android_root'
New-Item -ItemType Directory -Force -Path "$root\bakasu", "$root\modules" | Out-Null

# 1. BakaSU Manager 與原版 ksud（main 最新成功的 Build Manager CI；保留原版 ksud 供日後急救備用）
$bakaRun = (gh api "repos/Baka-SU/BakaSU/actions/runs?branch=main&status=success&per_page=15" | ConvertFrom-Json).workflow_runs |
  Where-Object { $_.name -eq 'Build Manager' } | Select-Object -First 1
gh run download $bakaRun.id --repo Baka-SU/BakaSU --name Manager-release --dir "$root\bakasu\manager"
gh run download $bakaRun.id --repo Baka-SU/BakaSU --name ksud-aarch64-linux-android --dir "$root\bakasu\ksud"

# 2. Hybrid-Mount（最新 Release；若 main 有更新 Commit 可改抓 Build Hybrid Mount CI）
$hmTag = (gh api repos/Hybrid-Mount/meta-hybrid_mount/releases/latest | ConvertFrom-Json).tag_name
gh release download $hmTag --repo Hybrid-Mount/meta-hybrid_mount --pattern "*.zip" --dir "$root\modules" --clobber

# 3. susfs4ksu-module（預設分支最新 Build and Release CI）
$susfsRun = (gh api "repos/sidex15/susfs4ksu-module/actions/runs?status=success&per_page=5" | ConvertFrom-Json).workflow_runs |
  Where-Object { $_.name -match 'Build' } | Select-Object -First 1
gh run download $susfsRun.id --repo sidex15/susfs4ksu-module --dir "$root\modules\susfs_ci"

# 4. ZygiskNext（最新 Release）
$znTag = (gh api repos/Dr-TSNG/ZygiskNext/releases/latest | ConvertFrom-Json).tag_name
gh release download $znTag --repo Dr-TSNG/ZygiskNext --pattern "*.zip" --dir "$root\modules" --clobber

# 5. 硬體證明模擬（OhMyKeymint、TEESimulator、TrickyStoreOSS 三選一，不可同時啟用）
# 方案 A：TEESimulator（Rust KeyMint TA 模擬＋多 Profile 隔離）
$teeTag = (gh api "repos/JingMatrix/TEESimulator/releases?per_page=1" | ConvertFrom-Json)[0].tag_name
gh release download $teeTag --repo JingMatrix/TEESimulator --pattern "*-Release.zip" --dir "$root\modules" --clobber
# 方案 B：TrickyStoreOSS（最省心，PIF 自動同步修補日期；改用此方案時移除 TEESimulator ZIP）
# $tsTag = (gh api "repos/beakthoven/TrickyStoreOSS/releases/latest" | ConvertFrom-Json).tag_name
# gh release download $tsTag --repo beakthoven/TrickyStoreOSS --pattern "*-Release.zip" --dir "$root\modules" --clobber
# 方案 C：OhMyKeymint（純原生 Rust 完整 AOSP Keystore2 + KeyMint V5，限 Android 13+；改用此方案時改抓最新 CI）
# $omkRun = (gh api "repos/qwq233/OhMyKeymint/actions/runs?branch=master&status=success&per_page=5" | ConvertFrom-Json).workflow_runs | Where-Object { $_.name -eq 'Build OhMyKeymint' } | Select-Object -First 1
# gh run download $omkRun.id --repo qwq233/OhMyKeymint --pattern "OhMyKeymint-release-arm64-v8a-*" --dir "$root\modules\omk_ci"

# 5b. Tricky-Addon WebUI（選用，v5.0-beta.4+ 同時支援三套方案的繁體中文簡易介面）
$taRun = (gh api "repos/KOWX712/Tricky-Addon-Update-Target-List/actions/runs?branch=main&status=success&per_page=5" | ConvertFrom-Json).workflow_runs | Select-Object -First 1
gh run download $taRun.id --repo KOWX712/Tricky-Addon-Update-Target-List --dir "$root\modules\ta_ci"

# 6. Xposed 框架：若使用者已提供原版 LSPosed ZIP（例：LSPosed-v2.2.2-7954-release.zip），優先複製至 $root\modules\；否則改抓公開備用的 Vector
if (Test-Path "C:\Users\YUser\Downloads\LSPosed-*.zip") {
  Copy-Item "C:\Users\YUser\Downloads\LSPosed-*.zip" "$root\modules\" -Force
} else {
  $vecTag = (gh api "repos/JingMatrix/Vector/releases?per_page=1" | ConvertFrom-Json)[0].tag_name
  gh release download $vecTag --repo JingMatrix/Vector --pattern "*-Release.zip" --dir "$root\modules" --clobber
}

# 7. PlayIntegrityFork（main 最新 Android CI）
$pifRun = (gh api "repos/osm0sis/PlayIntegrityFork/actions/runs?branch=main&status=success&per_page=5" | ConvertFrom-Json).workflow_runs |
  Where-Object { $_.name -eq 'Android CI' } | Select-Object -First 1
gh run download $pifRun.id --repo osm0sis/PlayIntegrityFork --dir "$root\modules\pif_ci"

# 8. GPhotosUnlimited（選用，main 最新 Android CI）
$gpRun = (gh api "repos/Rev4N1/GPhotosUnlimited/actions/runs?branch=main&status=success&per_page=5" | ConvertFrom-Json).workflow_runs |
  Where-Object { $_.name -eq 'Android CI' } | Select-Object -First 1
gh run download $gpRun.id --repo Rev4N1/GPhotosUnlimited --dir "$root\modules\gphotos_ci"
```

### 3. 將 CI 散檔打包為標準模組 ZIP

`gh run download` 會解開 Actions 外層壓縮，需將散檔以 POSIX 斜線（`/`）與正確權限重新打包（勿用 PowerShell 內建 `Compress-Archive`）：

```powershell
python -c "
import os, glob, zipfile

def pack_dir(src_dir, out_zip):
    with zipfile.ZipFile(out_zip, 'w', zipfile.ZIP_DEFLATED) as zf:
        for root, _, files in os.walk(src_dir):
            for f in files:
                full = os.path.join(root, f)
                rel = os.path.relpath(full, src_dir).replace(os.sep, '/')
                info = zipfile.ZipInfo(rel)
                info.compress_type = zipfile.ZIP_DEFLATED
                if rel.endswith('.sh') or 'update-binary' in rel or '/bin/' in rel or '/tools/' in rel:
                    info.external_attr = 0o755 << 16
                else:
                    info.external_attr = 0o644 << 16
                with open(full, 'rb') as fp:
                    zf.writestr(info, fp.read())
    print('Packed:', out_zip)

pack_dir(glob.glob(r'D:\android_root\modules\pif_ci\*')[0], r'D:\android_root\modules\PlayIntegrityFork-CI.zip')
pack_dir(glob.glob(r'D:\android_root\modules\susfs_ci\*')[0], r'D:\android_root\modules\susfs4ksu-CI.zip')
if glob.glob(r'D:\android_root\modules\gphotos_ci\*'):
    pack_dir(glob.glob(r'D:\android_root\modules\gphotos_ci\*')[0], r'D:\android_root\modules\GPhotosUnlimited-CI.zip')
if glob.glob(r'D:\android_root\modules\ta_ci\*'):
    pack_dir(glob.glob(r'D:\android_root\modules\ta_ci\*')[0], r'D:\android_root\modules\TrickyAddon-CI.zip')
"
```

---

## 五、刷入 GKI 2.0 核心

以設備當前系統的**原廠 `boot.img`** 搭配 `magiskboot` 替換核心，可原樣保留該機型的 Boot Header 版本、cmdline、VBMETA 與核心壓縮格式，且 `init_boot` 維持原廠不動。

> **機型壓縮格式注意**：僅 **Google Pixel 系列機型**對 `boot.img` 的 `lz4_legacy` 壓縮格式有嚴格要求，必須以原廠 `boot.img` 經 `magiskboot unpack / repack` 保留原始壓縮屬性（且 Tensor 機型不支援以 `fastboot boot` 臨時啟動 GKI v4 映像，需直接 `fastboot flash`）。**其他多數 Android 機型基本上不會有此壓縮格式問題**，除下列 `magiskboot` 通用重打包法外，若裝置具備第三方 Recovery（如 TWRP）或已可用 AnyKernel3 工具，直接刷入編譯出的 AnyKernel3 刷機包亦可。

### 1. 取得原廠 `boot.img` 並備份

依機型任選其一取得當前系統版本的原廠 `boot.img`，存為 `D:\android_root\kernel\stock_boot.img`：

- **通用方式**：從官方線刷包（Fastboot ROM）直接取出 `boot.img`，或從官方卡刷包（Full OTA ZIP）用 `payload-dumper-go` 提取 `boot.img`。
- **Pixel 裝置加速法（免下載整包）**：Google 官方工廠包內的 `image-*.zip` 以無壓縮儲存，可透過 HTTP Range 單獨擷取 `boot.img`（替換 `url` 為當前版本的官方工廠包連結）：

```powershell
python -c "
import urllib.request, struct, zlib

url = '<OFFICIAL_PIXEL_FACTORY_ZIP_URL>'
def get_range(s, e):
    return urllib.request.urlopen(urllib.request.Request(url, headers={'Range': f'bytes={s}-{e}'})).read()

size = int(urllib.request.urlopen(urllib.request.Request(url, method='HEAD')).headers['Content-Length'])
tail = get_range(size - 65536, size - 1)
eocd = tail.rfind(b'PK\x05\x06')
cd_size, cd_off = struct.unpack_from('<II', tail, eocd + 12)
cd = get_range(cd_off, cd_off + cd_size - 1)

pos = 0
inner_lho = inner_size = None
while pos < len(cd):
    comp_sz = struct.unpack_from('<I', cd, pos + 20)[0]
    fn_l, ex_l, cm_l = struct.unpack_from('<HHH', cd, pos + 28)
    lho = struct.unpack_from('<I', cd, pos + 42)[0]
    name = cd[pos + 46:pos + 46 + fn_l].decode()
    if name.endswith('.zip') and 'image-' in name:
        inner_lho, inner_size = lho, comp_sz
        break
    pos += 46 + fn_l + ex_l + cm_l

lfh = get_range(inner_lho, inner_lho + 64)
fn_l, ex_l = struct.unpack_from('<HH', lfh, 26)
inner_start = inner_lho + 30 + fn_l + ex_l
itail = get_range(inner_start + inner_size - 65536, inner_start + inner_size - 1)
ieocd = itail.rfind(b'PK\x05\x06')
icd_size, icd_off = struct.unpack_from('<II', itail, ieocd + 12)
icd = get_range(inner_start + icd_off, inner_start + icd_off + icd_size - 1)

pos = 0
while pos < len(icd):
    method = struct.unpack_from('<H', icd, pos + 10)[0]
    comp_sz = struct.unpack_from('<I', icd, pos + 20)[0]
    fn_l, ex_l, cm_l = struct.unpack_from('<HHH', icd, pos + 28)
    lho = struct.unpack_from('<I', icd, pos + 42)[0]
    name = icd[pos + 46:pos + 46 + fn_l].decode()
    if name == 'boot.img':
        blfh = get_range(inner_start + lho, inner_start + lho + 64)
        bfn, bex = struct.unpack_from('<HH', blfh, 26)
        raw = get_range(inner_start + lho + 30 + bfn + bex, inner_start + lho + 30 + bfn + bex + comp_sz - 1)
        boot = zlib.decompress(raw, -15) if method == 8 else raw
        assert boot[:8] == b'ANDROID!'
        open(r'D:\android_root\kernel\stock_boot.img', 'wb').write(boot)
        print('Saved stock_boot.img:', len(boot), 'bytes')
        break
    pos += 46 + fn_l + ex_l + cm_l
"
```

> 務必保留 `D:\android_root\kernel\stock_boot.img` 作為還原備份；開機異常時進 Bootloader 刷回即可恢復。

### 2. 使用 `magiskboot` 替換核心並重打包

```powershell
$ak3 = (Get-ChildItem D:\android_root\kernel\artifact -Directory | Where-Object { $_.Name -notmatch 'Rejects' } | Select-Object -First 1).FullName

adb push "$ak3\tools\magiskboot" /data/local/tmp/magiskboot
adb push "$ak3\Image" /data/local/tmp/Image
adb push D:\android_root\kernel\stock_boot.img /data/local/tmp/stock_boot.img

adb shell "chmod 755 /data/local/tmp/magiskboot && rm -rf /data/local/tmp/repack && mkdir -p /data/local/tmp/repack && cd /data/local/tmp/repack && /data/local/tmp/magiskboot unpack /data/local/tmp/stock_boot.img && cp -f /data/local/tmp/Image kernel && /data/local/tmp/magiskboot repack /data/local/tmp/stock_boot.img /data/local/tmp/new-boot.img"

adb pull /data/local/tmp/new-boot.img D:\android_root\kernel\new-boot.img
```

### 3. 刷入 `boot` 分區並重開機

- **方法 A（未 Root 或首次刷入：Fastboot 刷入重打包的 `new-boot.img`）**：

```powershell
$slot = (adb shell getprop ro.boot.slot_suffix).Trim()
$part = "boot$slot"

adb reboot bootloader
fastboot flash $part D:\android_root\kernel\new-boot.img
fastboot reboot
```

- **方法 B（設備已有 BakaSU Root：直接原地刷入 AnyKernel3 ZIP）**：先備份目前 `boot_<slot>`（`dd if=/dev/block/by-name/boot_a of=/data/local/tmp/boot_bak.img` 拉回本機），再呼叫 `ksud anykernel3` 直接替換核心，免進 Bootloader：

```powershell
adb push D:\android_root\kernel\<AK3_KERNEL>.zip /data/local/tmp/ak3.zip
adb shell "su -c '/data/adb/ksud anykernel3 --slot a /data/local/tmp/ak3.zip && rm -f /data/local/tmp/ak3.zip'"
adb reboot
```

開機完成後確認核心版本已更新為剛編譯／刷入的版本：

```powershell
adb wait-for-device
adb shell "uname -a"
```

### 4. 刷入第三方 Recovery（選用，OrangeFox R12）

依設備 Recovery 分區結構選擇對應方式，刷入前務必先備份目標分區：

- **具獨立 `recovery_a` / `recovery_b` 分區（如一加 13 `dodge`）**：
  1. 透過 OrangeFox 官方 API（`https://api.orangefox.download/v3/releases/?codename=<codename>`）取得最新穩定版 ZIP 與 MD5，從 ZIP 內提取 `recovery.img` 並核對 MD5。
  2. 先用 `dd` 備份 `recovery_a` 與 `recovery_b` 至電腦，再將 `recovery.img` 寫入雙槽並讀回驗證 MD5 一致：
     ```powershell
     adb push D:\android_root\recovery\recovery.img /data/local/tmp/ofox.img
     adb shell "su -c 'dd if=/data/local/tmp/ofox.img of=/dev/block/by-name/recovery_a bs=4M conv=fsync && dd if=/data/local/tmp/ofox.img of=/dev/block/by-name/recovery_b bs=4M conv=fsync && md5sum /dev/block/by-name/recovery_a /dev/block/by-name/recovery_b && rm -f /data/local/tmp/ofox.img'"
     ```
- **Recovery 位於 `vendor_boot` 分區（如 Pixel 6–11 Tensor 系列）**：
  1. 先用 `dd` 備份 `vendor_boot_a` 與 `vendor_boot_b` 至電腦。
  2. 自 [leegarchat/twrp_device_google_pixels](https://github.com/leegarchat/twrp_device_google_pixels) 下載最新 `*-aio-minimal.zip`，直接透過 `ksud module install` 原位修補並寫入雙槽 `vendor_boot`（安裝腳本會自動讀回驗證並於重啟後自我移除，不殘留模組）。
- 刷完後先執行 `adb reboot recovery` 確認 OrangeFox 可正常啟動，再 `adb reboot` 回到系統。

---

## 六、安裝 BakaSU 管理器並授權 Shell Root

1. 安裝 `arm64-v8a` 版 BakaSU 管理器並推送全部模組與 `keybox.xml`：

```powershell
$apk = (Get-ChildItem D:\android_root\bakasu\manager -Filter "*arm64-v8a-release.apk" | Select-Object -First 1).FullName
adb install -r $apk

adb shell "mkdir -p /data/local/tmp/modules"
Get-ChildItem D:\android_root\modules\*.zip | ForEach-Object {
  adb push $_.FullName "/data/local/tmp/modules/$($_.Name)"
}
adb push C:\Users\YUser\Downloads\keybox.xml /data/local/tmp/keybox.xml
```

2. 在手機上開啟 **BakaSU**（`com.resukisu.resukisu`）完成首次初始化（寫入 `/data/adb/ksud`）。
3. 進入 BakaSU「超級使用者」頁面 → 開啟顯示系統應用程式 → 找到 **Shell（`com.android.shell`）** 並授權 Root。
4. 確認 ADB Shell 已取得 Root：

```powershell
adb shell "su -c 'id; /data/adb/ksud -V'"
```

---

## 七、分階段安裝全部 6 個模組與部署 Keybox

### 1. 第一階段：安裝元模組 `Hybrid-Mount` 並重開機

KernelSU / BakaSU 要求元模組完成安裝並重開機生效後，才能繼續刷入其他模組。安裝時若未按音量鍵，10 秒後自動選擇預設的 `OverlayFS` 模式：

```powershell
$hmZip = (Get-ChildItem D:\android_root\modules -Filter "Hybrid-Mount-*.zip" | Select-Object -First 1).Name
adb shell "su -c '/data/adb/ksud module install /data/local/tmp/modules/$hmZip'"
adb reboot
```

### 2. 第二階段：清理衝突舊模組、安裝其餘模組並寫入 Keybox

若為既有 Root 環境升級，務必**保留設備專用模組**（如一加的 `fix-signal-oneplus13`、`enable-wifi-7`），同時**卸載會與新架構衝突的舊模組**（例如 `playintegrityfix`）；硬體證明模組在 `oh_my_keymint`、`teesim` 與 `tricky_store` 之間只啟用其一（`Tricky-Addon` 即 `TA_utl` 可同時作為三者的繁體中文 WebUI）；Xposed 框架則依選用項目只保留其一（採用原版 LSPosed 時卸載 `zygisk_vector`；採用備用 Vector 時卸載 `zygisk_lsposed`）。

> **原版 LSPosed 與 Vector 互換保留已啟用模組（實戰轉換腳本）**：兩者共用 `/data/adb/lspd/config/modules_config.db`，但資料表結構不同（Vector 為 `user_version=5`，原版 LSPosed v2.2.2 為 `user_version=101`，拆分出 `modules_state` 表）。從 Vector 換回原版 LSPosed 時，若不轉換資料庫，LSPosed 會重建空表並停用全部既有模組。完整保留做法：
> 1. 切換前先拉回舊資料庫（含 `-wal` / `-shm`）：`adb shell "su -c 'mkdir -p /data/local/tmp/mcfg && cp /data/adb/lspd/config/modules_config.db* /data/local/tmp/mcfg/ && chmod 644 /data/local/tmp/mcfg/*'"` → `adb pull /data/local/tmp/mcfg/. D:\android_root\mcfg_old\`。
> 2. 刷入原版 LSPosed 並重開機產生 `user_version=101` 空表後，停止 `lspd`（`lspctl stop`）再拉出新表至 `D:\android_root\mcfg_new\`，執行以下 Python 腳本轉換並推回 `/data/adb/lspd/config/modules_config.db`（刪除 `-wal`/`-shm`、`chmod 600`、`chown 0:0`、`sync` 後重開機）：
> ```python
> import sqlite3
> old = sqlite3.connect(r'D:\android_root\mcfg_old\modules_config.db')
> new = sqlite3.connect(r'D:\android_root\mcfg_new\modules_config.db')
> old_mods = old.execute('SELECT mid, module_pkg_name, apk_path, enabled FROM modules').fetchall()
> mid_to_pkg = {m[0]: m[1] for m in old_mods}
> for mid, pkg, apk, enabled in old_mods:
>     if pkg == 'lspd': continue
>     new.execute('INSERT OR REPLACE INTO modules (module_pkg_name, apk_path) VALUES (?, ?)', (pkg, apk))
>     new.execute('INSERT OR REPLACE INTO modules_state (module_pkg_name, user_id, enabled, scope_request_blocked) VALUES (?, 0, ?, 0)', (pkg, enabled))
> for mid, app_pkg, uid in old.execute('SELECT mid, app_pkg_name, user_id FROM scope').fetchall():
>     pkg = mid_to_pkg.get(mid)
>     if pkg and pkg != 'lspd':
>         new.execute('INSERT OR IGNORE INTO scope (module_pkg_name, app_pkg_name, user_id) VALUES (?, ?, ?)', (pkg, app_pkg, uid))
> for pkg, uid, grp, key, data in old.execute('SELECT module_pkg_name, user_id, `group`, `key`, data FROM configs').fetchall():
>     if pkg != 'lspd':
>         new.execute('INSERT OR REPLACE INTO module_configs (module_pkg_name, user_id, group_name, key_name, data) VALUES (?, ?, ?, ?, ?)', (pkg, uid, grp, key, data))
> new.commit()
> new.execute('PRAGMA wal_checkpoint(TRUNCATE)')
> new.execute('PRAGMA journal_mode=DELETE')
> new.close(); old.close()
> ```

```powershell
@'
#!/system/bin/sh
set -e

# 卸載衝突舊模組（全新環境會自動略過）
/data/adb/ksud module uninstall tricky_store 2>/dev/null || true
/data/adb/ksud module uninstall playintegrityfix 2>/dev/null || true
rm -rf /data/adb/modules/TA_utl

# 依實際放置的 Xposed 套件卸載互斥項（原版 LSPosed 優先）
if ls /data/local/tmp/modules/LSPosed*.zip >/dev/null 2>&1; then
  /data/adb/ksud module uninstall zygisk_vector 2>/dev/null || true
  XPOSED_PAT="LSPosed*.zip"
else
  /data/adb/ksud module uninstall zygisk_lsposed 2>/dev/null || true
  XPOSED_PAT="Vector*.zip"
fi

for pattern in \
  "susfs4ksu*.zip" \
  "Zygisk-Next*.zip" \
  "TEESimulator*.zip" \
  "$XPOSED_PAT" \
  "PlayIntegrityFork*.zip" \
  "GPhotosUnlimited*.zip"
do
  m=$(ls /data/local/tmp/modules/$pattern 2>/dev/null | head -n 1)
  [ -z "$m" ] && continue
  echo "=== INSTALL: $m ==="
  /data/adb/ksud module install "$m"
done

mkdir -p /data/adb/teesim
cp -f /data/local/tmp/keybox.xml /data/adb/teesim/keybox.xml
chmod 600 /data/adb/teesim/keybox.xml
rm -f /data/adb/teesim/harvested.json
'@ -replace "`r`n", "`n" | Set-Content -NoNewline -Encoding ascii D:\android_root\install_modules.sh

adb push D:\android_root\install_modules.sh /data/local/tmp/install_modules.sh
adb shell "su -c 'sh /data/local/tmp/install_modules.sh'"
adb reboot
```

---

## 八、觸發模組 Action 與清理暫存檔

第二次重開機讓全部 6 個模組生效後，執行兩個需要觸發的 Action：

- **`susfs4ksu/action.sh`**：從雲端更新最新通用版 `ksu_susfs`。腳本內先檢查並拆斷 `/data/adb/ksu/bin/ksu_susfs` 與 `/data/adb/ksud` 可能共用的硬連結，確保更新時各自獨立、不覆寫 `/data/adb/ksud`。
- **`playintegrityfork/action.sh`**：執行 `autopif4.sh -m` 抓取最新有效指紋寫入 `custom.pif.prop` 並重啟 GMS / Play Store。

> `zygisksu/action.sh` 僅用於打包 Bugreport 日誌，`zygisk_vector/action.sh` 僅開啟 Vector 管理器介面，皆不需執行。

```powershell
@'
#!/system/bin/sh
set -e

# 確保 ksu_susfs 與 ksud 不共用硬連結
if [ -f /data/adb/ksu/bin/ksu_susfs ] && [ -f /data/adb/ksud ]; then
  ino_susfs=$(stat -c %i /data/adb/ksu/bin/ksu_susfs)
  ino_ksud=$(stat -c %i /data/adb/ksud)
  if [ "$ino_susfs" = "$ino_ksud" ]; then
    cp /data/adb/ksu/bin/ksu_susfs /data/adb/ksu/bin/ksu_susfs.tmp
    mv -f /data/adb/ksu/bin/ksu_susfs.tmp /data/adb/ksu/bin/ksu_susfs
    chmod 755 /data/adb/ksu/bin/ksu_susfs
  fi
fi

echo "=== ACTION: susfs4ksu ==="
sh /data/adb/modules/susfs4ksu/action.sh

echo "=== ACTION: playintegrityfork ==="
sh /data/adb/modules/playintegrityfork/action.sh

# 清理手機暫存檔
rm -rf /data/local/tmp/modules /data/local/tmp/repack /data/local/tmp/Image* \
  /data/local/tmp/stock_boot.img /data/local/tmp/new-boot.img \
  /data/local/tmp/magiskboot /data/local/tmp/keybox.xml \
  /data/local/tmp/install_modules.sh /data/local/tmp/post_actions.sh
'@ -replace "`r`n", "`n" | Set-Content -NoNewline -Encoding ascii D:\android_root\post_actions.sh

adb push D:\android_root\post_actions.sh /data/local/tmp/post_actions.sh
adb shell "su -c 'sh /data/local/tmp/post_actions.sh'"
```

### 硬體證明模擬三方案對比與設定（`OhMyKeymint` vs `TEESimulator v4` vs `TrickyStoreOSS`）

三套方案在 Android 16（含解鎖後硬體 TEE 回傳 `-49` 的一加機型）與 Android 18 Beta 1（KeyMint 500 的 Pixel 機型）皆可完整通過四項終極認證目標，可依需求選擇：

| 比較項目 | `OhMyKeymint`（`1.3.0+`） | `TEESimulator v4` | `TrickyStoreOSS`（`v3.1+`） |
| --- | --- | --- | --- |
| **實作層級** | **純原生 Rust（無 JVM / `classes.dex`）**：完整實作 AOSP `keystore2`（獨立 SQLite / super_key / GC）＋ `kmr_ta`（KeyMint V3–V5），以 memfd 注入透明分流 | `classes.dex` 攔截層＋內建 Rust AOSP KeyMint TA（`kmr_ta`），保留系統 `keystore2` | Kotlin / Java 層攔截 `keystore2`，以 BouncyCastle 生成或修補憑證鏈 |
| **系統門檻與強項** | 限 Android 13+（`SDK >= 33`）；AOSP 行為一致度最高，支援 KeyMint V5 `moduleHash` 與獨立 StrongBox Keybox | 支援 Android 12+；支援多組 Profile 隔離（不同 App 配不同 Keybox／裝置身分），Patch 模式不中斷既有系統金鑰 | 支援 Android 10+；最輕量、Broken TEE 零補欄位，與 `PlayIntegrityFork` 自動同步修補日期 |
| **Broken TEE 機型設定** | 自動從系統屬性填入真實 `[device]` 與 `vb_key/vb_hash`，不依賴原機 TEE | 需於 `config.json` 手動補齊 `brand / device / product / manufacturer / model` 避免 ID Attestation 不一致 | 在 `target.txt` 加上 `!` 後綴（或自動偵測）即走 Generate 模式，免填裝置欄位 |
| **安全修補日期對齊** | **需留意**：預設 `auto` 會套用手機原廠日期，若與 PIF 指紋日期不同必須手動在 `config.toml`（或 `Tricky-Addon` WebUI）改齊，否則會掉成只剩 Basic | 需於 `config.json` 或 `Tricky-Addon` WebUI 對齊 `patchLevel` 與 PIF 指紋日期 | 執行 `playintegrityfork/action.sh` 會自動同步 `/data/adb/tricky_store/security_patch.txt` |
| **既有 App 金鑰影響** | 首次納入 `scoop` 的 App 無法存取先前存於系統 `keystore2` 的舊金鑰，勿任意勾選系統核心或已綁定加密金鑰的 App | Patch 模式保留既有系統金鑰運作 | 非認證金鑰自動透傳給系統 `keystore2` |
| **繁體中文簡易介面** | 安裝 `Tricky-Addon v5.0-beta.4+` 後自動掛載至 `Oh My Keymint` 模組卡片 | 原廠 WebUI 偏開發者向；安裝 `Tricky-Addon v5.0-beta.4+` 後由獨立 `Tricky Addon` 卡片操作 `config.json` | 安裝 `Tricky-Addon v5.0-beta.4+` 後自動掛載至 `Tricky Store OSS` 模組卡片 |

> **多方案並存快速切換與 `PlayIntegrityFork` 自動同步注意**：三者資料目錄完全隔離（`/data/misc/keystore/omk/`、`/data/adb/teesim/`、`/data/adb/tricky_store/`）。留意 `TrickyStoreOSS` 安裝腳本會對 `teesim` 與 `oh_my_keymint` 建立 `remove` 標記，若想保留多套隨時停用切換，安裝後刪除 `remove` 改用 `disable` 即可。此外，`PlayIntegrityFork` 的 `autopif4.sh` 僅檢查目錄是否存在（`if [ -d /data/adb/teesim -o -d /data/adb/omk ]`）；若最終決定長用 `TrickyStoreOSS` 並希望 Action 自動更新 `/data/adb/tricky_store/security_patch.txt`，須移除或改名 `/data/adb/teesim` 與 `/data/adb/omk` 資料夾，否則腳本會只印手動提示而略過自動更新。

> **原廠系統能否免裝 `PlayIntegrityFork`？（雙機實測結論）**：
> - **原生未轉區的原廠系統（如 Pixel 8a Android 18 Beta 1）**：可不啟用 `PlayIntegrityFork`，單靠 `TEESimulator v4` 或 `OhMyKeymint`（修補日期設 `auto` 跟隨系統）即可四項認證全過，省去每月更新 PIF 指紋與手動對齊修補日期的步驟（僅需每 10 至 14 天換 Keybox）。
> - **跨區刷機／第三方 ROM（如陸版硬體轉刷國際版 OxygenOS 16 的一加 13）**：實測停用 `PlayIntegrityFork` 後，無論搭配 `OhMyKeymint` 或 `TEESimulator v4` 皆會立刻掉成僅剩 `MEETS_BASIC_INTEGRITY`，**必須保留 `PlayIntegrityFork`** 偽裝合法指紋。

1. **檢查 `PlayIntegrityFork` 產生的指紋有效性**：執行 `playintegrityfork/action.sh` 後檢查 `custom.pif.prop` 的 `Estimated Expiry` 與版本號。若上游 `autopif4.sh` 剛好抽到已過期的 Canary（例 `ZP11.*`）或 Google 尚未放行的預覽版（例部分 Android 18 Beta `DP21.*`）導致掉回 Basic，可改從 [Vagelis1608/get_the_canary_miner](https://github.com/Vagelis1608/get_the_canary_miner) 取得當期有效的 Android 17 Beta 指紋（如 `betas/cinnamonbun/cubs.pif.prop`，保留 `spoofBuild=1`、`spoofProps=1`、`spoofProvider=0`、`spoofSignature=0`），對齊硬體證明模組的修補日期後執行 `sh /data/adb/modules/playintegrityfork/killpi.sh`。
2. **若採用 `OhMyKeymint`**：
   - 將 `keybox.xml` 放至 `/data/misc/keystore/omk/keybox.xml`，務必設定擁有者為 `keystore`（`chown 1017:1017`）與權限 `0600`。
   - 於 `/data/misc/keystore/omk/injector.toml`（或 `Tricky-Addon` WebUI）在 `scoop` 加入 `com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel`、`com.google.android.apps.messaging` 及必要 App（保留 `block_android_package = true`）。
   - 於 `/data/misc/keystore/omk/config.toml` 的 `[trust]` 區塊將 `security_patch`、`os_patchlevel`、`vendor_patchlevel`、`boot_patchlevel` 對齊為 `custom.pif.prop` 的 `SECURITY_PATCH`（`YYYY-MM-DD`），再執行 `touch /data/adb/omk/restart.keymint` 熱重啟 `keymint` 與 `sh /data/adb/modules/playintegrityfork/killpi.sh`。
3. **若採用 `TrickyStoreOSS`**：將 `keybox.xml` 放至 `/data/adb/tricky_store/keybox.xml`（`chmod 600`）；透過 `Tricky-Addon` WebUI 勾選 Google 服務（`com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel`、`com.google.android.apps.messaging`）與需隱藏的 App（解鎖後硬體 TEE 損壞的機型在包名後加 `!` 強制走憑證生成模式），並於 `/data/adb/tricky_store/security_patch.txt` 寫入 `all=<SECURITY_PATCH>`（或直接由 `playintegrityfork/action.sh` 自動寫入）。
4. **若採用 `TEESimulator`（對齊 `patchLevel` 與真實裝置識別欄位）**：部分解鎖後硬體 KeyMint 回傳 `-49`（`SECURE_HW_COMMUNICATION_FAILED`）的機型（如一加／高通裝置），`harvested.json` 會標記 `harvestFailed: true` 且裝置欄位留空，導致軟體 TA 簽發 ID Attestation 時出現 `attestation ID mismatch for manufacturer`。直接以設備真實屬性寫入 `/data/adb/teesim/config.json` 並對齊 `SECURITY_PATCH`（`TEESimulator` 監聽檔案變化並即時熱載入）：

```powershell
@'
#!/system/bin/sh
set -e
pif_patch=$(grep "^SECURITY_PATCH=" /data/adb/modules/playintegrityfork/custom.pif.prop | cut -d= -f2 | tr -d '\r\n')
cat <<EOF > /data/adb/teesim/config.json
{
  "version": 1,
  "profiles": {
    "default": {
      "keybox": "keybox.xml",
      "mode": "generation",
      "patchLevel": {
        "system": "$pif_patch",
        "vendor": "$pif_patch",
        "boot": "$pif_patch"
      },
      "osVersion": "",
      "brand": "$(getprop ro.product.brand)",
      "device": "$(getprop ro.product.device)",
      "product": "$(getprop ro.product.name)",
      "manufacturer": "$(getprop ro.product.manufacturer)",
      "model": "$(getprop ro.product.model)",
      "serial": "",
      "imei": "",
      "meid": "",
      "imei2": "",
      "apps": [
        "com.google.android.gms",
        "com.google.android.gsf",
        "com.android.vending",
        "com.google.android.apps.walletnfcrel",
        "com.google.android.apps.messaging",
        "io.github.vvb2060.keyattestation"
      ]
    }
  }
}
EOF
rm -f /data/local/tmp/write_teesim_cfg.sh
'@ -replace "`r`n", "`n" | Set-Content -NoNewline -Encoding ascii D:\android_root\write_teesim_cfg.sh

adb push D:\android_root\write_teesim_cfg.sh /data/local/tmp/write_teesim_cfg.sh
adb shell "su -c 'sh /data/local/tmp/write_teesim_cfg.sh'"
```

---

## 九、完整驗證流程與全認證指標

### 1. 核心、SUSFS、Zygisk、模組與 TEESimulator 檢查指令

```powershell
@'
#!/system/bin/sh
echo "=== KERNEL ===" && uname -r
echo "=== KSU_MODE ===" && /data/adb/ksu/bin/ksu_susfs show variant && /data/adb/ksu/bin/ksu_susfs show version
echo "=== LKM_CHECK ===" && (lsmod | grep -iE ksu || echo NO_KSU_LKM_LOADED)
echo "=== ZYGISK ===" && /data/adb/modules/zygisksu/bin/zygiskd status | grep -E "inject_state|root_status|modules64|modules_with_issue"
echo "=== LSPOSED ===" && /data/adb/modules/zygisk_lsposed/lspctl status 2>&1 || true
echo "=== MODULES ===" && /data/adb/ksud module list | grep -E "id|name|version|enabled|description"
echo "=== TEESIM_ATTEST ===" && grep -E "PatchAttest: emitted|Simulate: emitted" /data/adb/teesim/log/teesim.log | tail -n 3
rm -f /data/local/tmp/verify_all.sh
'@ -replace "`r`n", "`n" | Set-Content -NoNewline -Encoding ascii D:\android_root\verify_all.sh

adb push D:\android_root\verify_all.sh /data/local/tmp/verify_all.sh
adb shell "su -c 'sh /data/local/tmp/verify_all.sh'"
```

### 2. Play 安全防護認證與 Play Integrity（Play 商店實測）

1. 開啟 **Google Play 商店** → 右上角頭像 → **設定** → **關於**，檢視 **Play 安全防護認證**。
2. 連續點擊 **Play 商店版本** 7 次開啟開發人員選項 → 進入 **設定** → **一般** → **開發人員選項** → 點擊 **檢查完整性**。

### 3. Google Pay 安全性規範檢查

- **已安裝獨立版 Google 錢包（`com.google.android.apps.walletnfcrel`）**：開啟 **Google 錢包** → 右上角頭像 → **付款設定（設定感應支付功能）**，確認「已完成」清單出現 **手機符合安全性規定**，且主畫面無未通過認證警告。
- **未安裝獨立版 Google 錢包時**：可直接以 ADB 開啟 GMS 內建的感應支付診斷頁檢查（注意：此頁面本身僅讀取快取狀態，不主動觸發重驗）：

```powershell
adb shell "su -c 'am start -n com.google.android.gms/.tapandpay.diagnostics.TapDiagnosticsActivity'"
```

預期在「已完成」清單中看到：**你的手機符合安全性規範**，且無未通過認證警告。

### 4. Google 訊息 RCS 即時通訊檢查（以實測發訊為準）

1. 開啟 **Google 訊息（`com.google.android.apps.messaging`）** → 右上角頭像 → **「訊息」設定 → RCS 即時通訊**，或直接以 ADB 開啟設定頁：

```powershell
adb shell "su -c 'am start -n com.google.android.apps.messaging/.ui.appsettings.RcsSettingsActivity'"
```

2. 確認狀態顯示 **RCS 即時通訊狀態：已連線**（不可停留在「連線中斷」或狀態碼 `4001`）。
3. **實測收發驗證（最終判準）**：進入 Google 訊息內的 **Gemini** 對話（或其他已啟用 RCS 的對象），實際發送一則 RCS 訊息並確認**成功送出且收到回覆**，同時確認 `logcat` 無 `TachyonPhoneRegistration` 的 `PERMISSION_DENIED`。設定頁顯示「已連線」僅代表 Jibe ACS 配置通過（`ConfiguredState`），不代表 Tachyon／Tachygram 傳訊通道已打通。

### 5. 全項目通過指標總表（★ 為終極目標）

| 驗證項目 | 預期通過指標 |
| --- | --- |
| **★ Play 安全防護認證（終極目標）** | Play 商店「設定 → 關於」顯示 **裝置已獲得認證** |
| **★ Play Integrity 判定（終極目標）** | Play 商店「檢查完整性」回傳 `[MEETS_BASIC_INTEGRITY, MEETS_DEVICE_INTEGRITY, MEETS_STRONG_INTEGRITY]`（三綠 Strong） |
| **★ Google Pay 安全性規範（終極目標）** | `TapDiagnosticsActivity`（或 Google 錢包「感應付款設定」）的「已完成」清單顯示 **你的手機符合安全性規範／手機符合安全性規定**，且無未通過認證警告 |
| **★ Google 訊息 RCS 即時通訊（終極目標）** | Google 訊息「RCS 即時通訊」顯示 **已連線**（`mVersion >= 1`），**且實測向 Gemini 發送 RCS 訊息成功並收到回覆**，`logcat` 無 `TachyonPhoneRegistration` `PERMISSION_DENIED` |
| **★ 既有 LSPosed 模組維持啟用（終極目標前提）** | 原先已啟用的全部 LSPosed / Xposed 模組與作用域皆維持啟用狀態（不可為通過認證而停用），且 `/data/adb/lspd/log/modules_*.log` 確認模組正常載入與運作 |
| **核心模式（GKI 2.0 / 非 LKM）** | `ksu_susfs show variant` 回傳 `GKI`；`lsmod` 無任何 `ksu` 模組（`NO_KSU_LKM_LOADED`）；`init_boot` 維持原廠 |
| **SUSFS** | `ksu_susfs show version` 回報核心版本（例：`v2.4.0`）；`susfs4ksu` 模組狀態顯示 `status: ✅ SuS ඞ` |
| **元模組與 Zygisk** | `hybrid_mount` 顯示運行中；`zygiskd status` 顯示 `inject_state:1`、`modules64` 包含 `zygisk_lsposed`（或備用 `zygisk_vector`）與啟用的 Zygisk 模組、`modules_with_issue:0` |
| **硬體證明模擬 + Keybox** | `OhMyKeymint`：`/data/misc/keystore/omk/keybox.xml` 為 `1017:1017` `600`，`keymint.log` 出現 `using attestation key` 且 `HalInfo` 修補日期與 PIF 一致；`TEESimulator`：`/data/adb/teesim/keybox.xml` 權限 `600`，`teesim.log` 出現 `PatchAttest: emitted` 或 `Simulate: emitted` 且無 `attestation ID mismatch`；`TrickyStoreOSS`：`/data/adb/tricky_store/keybox.xml` 權限 `600`，`logcat` 出現 `TrickyStoreOSS: Generating EC keypair` 或 `Patched generateKey chain` |

### 6. 未達成終極目標之深度查驗流程

若四項認證或既有 LSPosed 模組有任一項未通過（例如僅過 Basic / Device 未過 Strong、Play 商店顯示未獲得認證、Google Pay 跳出安全性警告，或 Google 訊息 RCS 顯示「連線中斷」／狀態碼 `4001`），依序執行以下排查，直到全數通過：

1. **檢查 TEESimulator 注入與 Keybox 有效性**：
   ```powershell
   adb shell 'su -c "ls -la /data/adb/teesim/keybox.xml; cat /data/adb/teesim/injected.json; grep -iE \"PatchAttest|keybox|revok|error|fail|warn\" /data/adb/teesim/log/teesim.log | tail -n 30"'
   ```
   - 若出現 Keybox 被撤銷（revoked）或過期：回到 [https://keybox.kowx712.cc/](https://keybox.kowx712.cc/) 重新下載最新第一個檔案覆蓋 `/data/adb/teesim/keybox.xml`（`chmod 600`），`TEESimulator` 會自動熱載入。
   - **RKP 憑證欄位檢核**：新版 RKP Keybox 的中繼憑證 cert `[1]`（OID `1.3.6.1.4.1.11129.2.1.30`）CBOR 擴充包含核發數（Key 1）、品牌（Key 3）、核准狀態與裝置類型（Key 5：`APPROVED` / `NOT_APPROVED` 與 `PHONE` / `TABLET`）、修補日（Key 7）及解鎖標記（Key 8 = `"orange"`）。實測 Play Integrity 三綠 Strong 目前仍放行帶 `8: "orange"` 的 RKP 憑證；但排查較嚴格後端（如 RCS Tachyon）時，優先挑選未在 CRL 名單、未過期且標記為 `APPROVED` + `PHONE` 的 Keybox，再排查下方 PIF 指紋、HMA-OSS 與核心字串偽裝。
   - 若 `injected.json` 異常或日誌無 `PatchAttest`：重啟 `keystore2` 讓守護進程重新注入（`adb shell "su -c 'kill \$(pidof keystore2)'"`），或確認 `config.json` 的 `apps` 涵蓋 `com.google.android.gms`、`com.google.android.gsf`、`com.android.vending`、`com.google.android.apps.walletnfcrel` 與 `com.google.android.apps.messaging`（Google 訊息會直接請求 StrongBox ID Attestation，未加入在一加機型上會報 `rc=-66 CANNOT_ATTEST_IDS`；一加等 TEE 損壞機型確認 `"mode": "generation"`）。

2. **核對安全修補程式日期（Patch Level）一致**：
   ```powershell
   adb shell 'su -c "grep SECURITY_PATCH /data/adb/modules/playintegrityfork/custom.pif.prop; cat /data/adb/teesim/config.json; grep PatchLevel /data/adb/teesim/harvested.json"'
   ```
   - `custom.pif.prop` 的 `SECURITY_PATCH` 與 `TEESimulator` 宣告的 `osPatchLevel` / `vendorPatchLevel` / `bootPatchLevel` 必須對齊；若不一致，於 `/data/adb/teesim/config.json` 明確指定相同的 `YYYY-MM-05`。

3. **檢查 PlayIntegrityFork 指紋過期、Canary 停更與 Zygisk 掛載**：
   ```powershell
   adb shell 'su -c "/data/adb/modules/zygisksu/bin/zygiskd status; cat /data/adb/modules/playintegrityfork/custom.pif.prop"'
   ```
   - 確認 `modules64` 有載入 `playintegrityfork` 且 `modules_with_issue:0`。
   - 若 `Estimated Expiry` 已過期或尚未產生 `custom.pif.prop`，先執行 `sh /data/adb/modules/playintegrityfork/action.sh`。
   - **當 `autopif4.sh` 抓到過期 Canary 或無效預覽版時**：若重跑 Action 後依然只能抽到已遭 Google 淘汰的 Canary 版本（例 `ZP11.261016.008`）或被拒的 Android 18 Beta（例 `DP21.*`），改從 [Vagelis1608/get_the_canary_miner](https://github.com/Vagelis1608/get_the_canary_miner) 挑選仍在效期內的穩定 Beta 指紋（例 `betas/cinnamonbun/cubs.pif.prop`，Android 17 QPR3 Beta `DP11.*`），保留既有 `spoofBuild=1`、`spoofProps=1`、`spoofProvider=0`、`spoofSignature=0` 寫入 `custom.pif.prop`，同步對齊 `TEESimulator` 的 `patchLevel`，再執行 `sh /data/adb/modules/playintegrityfork/killpi.sh` 重驗。

4. **檢查 SUSFS 核心字串偽裝（`uname` + `/proc/version`）、開機參數與 `HMA-OSS` 隱藏強化**：
   ```powershell
   adb shell 'su -c "uname -a; grep -E \"verifiedbootstate|device_state\" /proc/bootconfig; grep -E \"^(spoof_uname|spoof_cmdline|vbmeta_size|avc_log_spoofing|force_hide_lsposed|kernel_version|kernel_build)=\" /data/adb/susfs4ksu/config.sh; /data/adb/ksu/bin/ksu_susfs config list_all"'
   ```
   - DroidGuard 會封鎖含有第三方關鍵字的核心 `uname` 與 `/proc/version` 字串（如 `OP-WILD`、`OP-BAKASU-*`），也會檢查 `/proc/bootconfig` 是否暴露 `verifiedbootstate = "orange"` 或 `device_state = "unlocked"`。
   - 至 [luigimak/oem-kernel-build-version](https://github.com/luigimak/oem-kernel-build-version)（一加查 `data/oneplus.json`）查詢對應目前韌體版本的原廠 `kernel_version` 與 `kernel_build` 字串，寫入 `/data/adb/susfs4ksu/config.sh` 並設定：
     - `spoof_uname=2`（必須設 `2` 於 `post-fs-data` 階段、Zygote 啟動前套用；設 `1` 過晚）
     - `spoof_cmdline=1`（偽裝 `/proc/bootconfig`）
     - `vbmeta_size=<getprop ro.boot.vbmeta.size>`（例 `18304`）、`avc_log_spoofing=1`、`force_hide_lsposed=1`
   - **同步寫入 BakaSU 持久化 SUSFS 設定**：部分核心開機時會以 `ksu_susfs config` 覆寫 `config.sh`；額外執行 `ksu_susfs config avc_log_spoofing add` 與 `ksu_susfs config hide_sus_mnts_for_non_su_procs add` 鎖定持久生效。
   - **隱藏 `/proc/version` 自訂核心字串**：`spoof_uname=2` 只攔截 `uname()` 系統呼叫，不會改寫 `/proc/version`。建立 `/data/adb/service.d/00_kver.sh` 於開機寫出原廠 GKI 字串至 `/dev/.kver`（權限 `0444`、SELinux 標籤設 `u:object_r:system_file:s0`，切勿設 `proc_version` 否則 tmpfs 拒絕），並在 `/data/adb/susfs4ksu/sus_open_redirect.txt` 加入 `/proc/version /dev/.kver 0 3`。驗證時以 `dmesg | grep susfs_open_redirect` 確認一般 App 觸發重定向（`su` 與 `adb shell` 不在 `uid_scheme=3` 範圍內，直接用 shell 讀 `/proc/version` 看到原字串屬正常現象）。
   - **部署 `HMA-OSS` 隱藏應用列表與開發人員選項**：安裝 `frknkrc44/HMA-OSS`（Zygisk 模組＋管理器），對 `com.google.android.gms`、`com.google.android.gsf`、`com.android.vending`、`com.google.android.apps.messaging`、`com.google.android.apps.walletnfcrel` 套用黑名單隱藏 Root／LSPosed／Shizuku／檢測類 App 與開發人員選項（`adb_enabled=0`、`development_settings_enabled=0`）。**關鍵避坑**：不可將 `gr.nikolasspyr.integritycheck` 加入 `vending`／`gms` 的隱藏清單，否則 Play Integrity 驗證會直接報 `APP_UID_MISMATCH (-7)`。
   - 改完後**重開機**，確認 `uname -a` 呈現原廠字串、`dmesg` 出現 `/proc/version` 重定向紀錄，且 `HMA-OSS` 顯示 `[✅ System service loaded]`。

5. **檢查 SUSFS 與 `ksud` 完整性（含硬連結誤覆寫免重刷急救法）**：
   ```powershell
   adb shell "su -c 'ls -lai /data/adb/ksud /data/adb/ksu/bin/ksu_susfs; /data/adb/ksud -V; /data/adb/ksu/bin/ksu_susfs show variant; /data/adb/ksu/bin/ksu_susfs show enabled_features'"
   ```
   - 確認 `/data/adb/ksud` 與 `/data/adb/ksu/bin/ksu_susfs` 為不同 inode、核心回報 `GKI` 且 SUSFS 掛載隱藏功能已啟用。
   - **免重刷急救法**：若因未先拆斷硬連結而執行 `susfs4ksu/action.sh`，導致 `/data/adb/ksud` 被 `ksu_susfs` 覆寫、`su` 全部只印出 `usage: ksu_susfs` 時，無需重刷核心；只要 `Shell`（UID 2000）已在 BakaSU 白名單內，將第四節備份的本機原版 `ksud` 推送至 `/data/local/tmp/su`，即可透過核心 supercall 直接取回 Root 還原：
     ```powershell
     adb push D:\android_root\bakasu\ksud\aarch64-linux-android\release\ksud /data/local/tmp/su
     adb shell "chmod 755 /data/local/tmp/su && /data/local/tmp/su -c 'rm -f /data/adb/ksud && cp /data/local/tmp/su /data/adb/ksud && chmod 755 /data/adb/ksud && chown 0:0 /data/adb/ksud && chcon u:object_r:adb_data_file:s0 /data/adb/ksud 2>/dev/null; rm -f /data/local/tmp/su'"
     ```

6. **無損清除 Play 商店與 Google Pay 舊認證快取（保留已綁定卡片）**：
   - **Play 安全防護認證停留「裝置未通過認證」**：先在 Play 商店 → 設定 → 關於 直接點擊 **「修正裝置問題」**，多數情況數秒內即可即時刷新為 **「這部裝置已通過 Play 安全防護認證」→「裝置已獲得認證」**，無須清除資料；若仍未更新再清除 Play 商店（`com.android.vending`）快取並執行 `sh /data/adb/modules/playintegrityfork/killpi.sh`。
   - **Google Pay 仍顯示「手機並不符合安全性規範」（但 Play Integrity 已三綠 Strong）**：原因為 GMS 兩處本機快取保留了先前失敗紀錄（背景 `TapAndPayGcmTaskService` 預設每 12 至 24 小時才重跑）：
     - `/data/data/com.google.android.gms/shared_prefs/com.google.android.gms.tapandpay.service.TapAndPayServiceStorage.xml` 的 `last_attestation_result=false` 與 `last_attestation_result_time`。
     - `/data/data/com.google.android.gms/databases/android_pay` 中 `Wallets.fails_attestation=1`。
   - **無損保留卡片的精準清快取法（首選，絕不刪卡）**：切勿執行 `pm clear com.google.android.apps.walletnfcrel` 或刪除 `android_pay`（`PaymentCards` 與 `PaymentBundles` 存放已綁定卡片資料）。先備份上述兩檔，短暫停止 `com.google.android.apps.walletnfcrel` 與 `com.google.android.gms` 後：
     1. 僅移除 `TapAndPayServiceStorage.xml` 中的 `last_attestation_result` 與 `last_attestation_result_time` 兩行（維持原始權限 `0660`、擁有者 `u0_a142:u0_a142` 與 SELinux 標籤 `u:object_r:privapp_data_file:s0:c512,c768`）。
     2. 僅在 `android_pay` 執行 `UPDATE Wallets SET fails_attestation = 0;`（不異動其他資料表，推回時維持相同擁有者、權限與 SELinux 標籤，並以 `PRAGMA integrity_check` 確認 `ok`）。
     3. 等 GMS 自動拉起後，開啟 **Google 錢包** → 右上角頭像 → **付款設定** 觸發即時認證，確認清單顯示 **已新增卡片** 與 **手機符合安全性規定**。
   - **備用重置法（僅在無綁定卡片或無損法無效時使用）**：確認無未備份卡片後，再清除 `com.google.android.apps.walletnfcrel` 資料、移除 `last_attestation_result*` 與 `android_pay*` 並完整重開機。

7. **Google 訊息 RCS 深度排錯（區分「本地 `4001` 快取鎖死」與「設定頁已連線但 `TachyonPhoneRegistration PERMISSION_DENIED`」）**：
   - **情境 7A：本地 30 天停用快取鎖死（`DISABLED_BY_CONFIG_VERSION_ZERO_POSITIVE_VALIDITY`）**
     - 若 Play Integrity 已三綠 Strong 且 `com.google.android.apps.messaging` 已加入硬體證明目標清單，但 RCS 仍停留在 **「連線中斷（狀態碼 4001）」** 且反覆開關無效，`logcat --uid=<messaging_uid>` 顯示 `Configuration is still valid` 時，原因為先前掉認證期間 Jibe ACS 下發了 `mVersion=0`、效期 30 天（`mValiditySecs=2592000`）的停用快取，狀態機直接跳過伺服器連線。
     - **無損清除停用快取（不執行 `pm clear`，保留 `bugle_db`）**：先 `am force-stop com.google.android.apps.messaging` 並備份下列兩檔，以 XML／Python 移除對應 SIM 的 `provisioning_engine_rcs_configuration*` 節點（或將 JSON 內 `mValiditySecs` 改為 `0`；切勿直接用 `sed` 取代 `&quot;`），推回時維持原擁有者（`u0_a138`）、權限 `0660` 與 SELinux 標籤 `u:object_r:privapp_data_file:s0:c512,c768`：
       - `/data/data/com.google.android.apps.messaging/shared_prefs/provisioning_engine_state_cache_<ICCID>.pref.xml`
       - `/data/data/com.google.android.apps.messaging/shared_prefs/bugle.xml`
     - 重開 `RcsSettingsActivity` 約 10 至 20 秒內取回 `mVersion=1`，再依第九節第 4 點向 Gemini 實測發訊。
   - **情境 7B：設定頁顯示「已連線」，但向 Gemini／聯絡人傳訊失敗（`TachyonPhoneRegistration: PERMISSION_DENIED`）**
     - 特徵：Jibe ACS 流程（`VerifyMsisdnState` → `RequestAttestationState` HTTP 200 → `RequestWithMsisdnTokenState` HTTP 200 → `ConfiguredState`）與匿名 Tachyon（`AnonymousRegistrationProvider`）皆成功，但最後一步呼叫 `DroidGuard` 並向 `instantmessaging-pa-jms-ap.googleapis.com:443` 發送門號 `RegisterRequest` 時回傳 `PERMISSION_DENIED: The caller does not have permission`。長期失敗常伴隨 `bugle_db` 內的 `scytale_*_prekeys` 累積數十萬筆異常列。
     - **三階段排錯順序**：
       1. **完整備份與環境補強**：先備份 `/data/user/0/com.google.android.apps.messaging`（與 `user_de`）及已安裝的新版 Google 訊息 APK；依上方第 4 點裝妥 `HMA-OSS` 與 `SUSFS` 強化（含 `/proc/version` 重定向），並選用 `APPROVED` + `PHONE` 的有效 Keybox。
       2. **精準重置快取（嚴禁觸動 `android_pay`）**：停止 Google 訊息並終止 `com.google.android.gms.unstable`，清除 GMS 的 `dg.db*`、`app_dg_cache/*` 與 `constellation*`（先備份，切勿動 `android_pay` 以免刪卡），經使用者同意備份後視需要清除 Google 訊息資料並補齊電話／聯絡人權限重測。
       3. **Google 官方解除註冊與冷卻期鐵律**：若仍回 `PERMISSION_DENIED`，先在 Google 訊息設定頁手動關閉 RCS（確認 `DisableRcsWorker` 送出），再開啟 [https://messages.google.com/disable-chat](https://messages.google.com/disable-chat) 完成門號簡訊解除註冊。網頁提交約 10 分鐘後（或短時間多次重連後），Jibe ACS 會改回傳 `mVersion=0`（狀態碼 `4001`）。**一旦伺服器主動回傳 `4001`，立刻關閉 RCS 開關並停止任何重試**，靜置 **24 至 48 小時**待伺服器冷卻釋放後再一次性重開並實測向 Gemini 發訊；若冷卻結束後 ACS 恢復正常但門號 Tachyon 仍回 `PERMISSION_DENIED`，再以暫時停用 `zygisksu` 重開機做二分法，區分 Zygisk／LSPosed 痕跡與 RKP Keybox `8: "orange"` 的歸因。

---

## 十、日常維護週期、三工具操作與掉認證自救 SOP

日常維護無須頻繁重刷核心或追逐每次模組更新；只要認證全綠，定期關注**兩項有固定壽命的項目**即可：

### 1. 各項目更新週期與檢視方式

| 維護項目 | 實際週期 | 如何判斷該更新？ |
| --- | --- | --- |
| **`keybox.xml`** | **約 10 至 14 天**（或遭 Google 提前撤銷） | 開啟 `Key Attestation` App 檢視憑證鏈中 `O=TEE` 的「不晚於」到期日；到期前主動更換可避免 Google Pay 寫入失敗快取 |
| **`PlayIntegrityFork` Action** | **約 4 至 6 週** | 檢視 `/data/adb/modules/playintegrityfork/custom.pif.prop` 最底行（或上次執行 Action 輸出）的 `# Estimated Expiry: YYYY-MM-DD` |
| **一般模組更新** | **無固定週期** | 認證正常時不需每次追新；僅在系統升級、掉認證或出現新偵測時再至 BakaSU 更新 |
| **`susfs4ksu` Action** | **僅升級核心 SUSFS 版本時** | 平常不需執行；執行前務必確認 `/data/adb/ksu/bin/ksu_susfs` 與 `/data/adb/ksud` 已拆斷硬連結 |
| **核心與系統 OTA** | **僅系統更新時** | OTA 會還原 `boot` 分區，更新系統後重刷對應新版本的核心包即可 |

### 2. 定案主線日常維護攻略（`TEESimulator v4` + `Tricky-Addon v5.0-beta.4+`，免接電腦）

安裝 `Tricky-Addon v5.0-beta.4+` 後，BakaSU 模組頁會同時顯示 **`TEESimulator`**（原廠專業版介面）與 **`Tricky Addon`**（繁體中文簡易版介面）兩張卡片；平常維護直接點 **`Tricky Addon`** 卡片的 WebUI 即可，且全部改動皆支援熱載入、免重開機：

- **情境 A：原生原廠系統（免裝 `PlayIntegrityFork`，如 Pixel 8a）**
  1. **每 10 至 14 天換 Keybox**：瀏覽器至 [keybox.kowx712.cc](https://keybox.kowx712.cc/) 下載第一個 `keybox.xml` → BakaSU 打開 **`Tricky Addon`** WebUI → 右上角選單 → **密鑰 → 本機** 匯入（即時熱載入，免重開機）。
  2. **修補日期**：`patchLevel` 維持自動跟隨系統（`system: ""`, `vendor: YYYY-MM-05`, `boot: YYYY-MM-05`），**永遠不用手動改日期**，也不需跑 PIFork Action。
  3. **新增需隱藏 Root 的 App**：進 **`Tricky Addon`** WebUI → 勾選該 App → 按右下角 **保存**（即時生效）。
- **情境 B：跨區刷機／第三方 ROM（保留 `PlayIntegrityFork`，如陸版轉國際版 OnePlus 13）**
  1. **每 10 至 14 天換 Keybox**：同上，透過 **`Tricky Addon`** WebUI → **密鑰 → 本機** 匯入（即時熱載入，免重開機）。
  2. **每 4 至 6 週更新 PIF 指紋**：BakaSU 點一下 **`Play Integrity Fork`** 的 **Action**（若 `autopif4.sh` 剛好抽到過期 Canary 或無效預覽版，改至 `Vagelis1608/get_the_canary_miner` 取用當期有效 Beta 指紋），記下新的 `SECURITY_PATCH`（例 `2026-11-05`）→ 進 **`Tricky Addon`** WebUI → 右上角選單 → **設定預設策略** → **只改 `System Patch`、`Vendor Patch`、`Boot Patch` 這 3 格**成同一個日期（其餘十幾格欄位一律保持原狀不動）→ 按 **保存**（即時熱載入，免重開機）。
  3. **新增需隱藏 Root 的 App**：進 **`Tricky Addon`** WebUI → 勾選該 App（一加等 TEE 損壞機型長按設為「**生成證書鏈**」）→ 按右下角 **保存**。

### 3. 其他可選工具維護對照

| 操作情境 | `TEESimulator v4` + `Tricky-Addon`（首選主線） | `OhMyKeymint` + `Tricky-Addon` | `TrickyStoreOSS` + `Tricky-Addon` |
| --- | --- | --- | --- |
| **更換 Keybox**（每 10–14 天） | **`Tricky Addon`** WebUI → **密鑰 → 本機**（熱載入，**免重開機**） | **`Oh My Keymint`** WebUI → **密鑰 → 本機** → **重開機**（或 `touch /data/adb/omk/restart.keymint`） | **`Tricky Store OSS`** WebUI → **密鑰 → 本機**（**免重開機**） |
| **更新 PIFork Action**（僅保留 PIFork 機型，每 4–6 週） | 點 Action 記下新日期 → **`Tricky Addon`** WebUI → **設定預設策略** 只改 `System / Vendor / Boot Patch` 3 格（熱載入） | 點 Action 記下新日期 → **`Oh My Keymint`** WebUI → **設定預設策略** 只改 `Security Patch` 1 格（未即時刷新再重啟 `keymint`） | 點 Action **自動同步 `security_patch.txt`**（前提：已移除 `/data/adb/teesim` 與 `/data/adb/omk`） |
| **新增目標 App** | **`Tricky Addon`** WebUI 勾選（一加設「**生成證書鏈**」、Pixel 設「**修改證書鏈**」）→ 保存 | **`Oh My Keymint`** WebUI 勾選 → 保存並重開該 App（勿勾系統核心；該 App 既有系統 Keystore 金鑰會重置） | **`Tricky Store OSS`** WebUI 勾選（一加設「**生成證書鏈**」）→ 保存 |

### 4. 突然掉認證的 6 步自救 SOP

若錯過到期日導致認證失效，無須重刷核心或重裝模組，依序執行即可恢復：

1. **更新 Keybox（首要原因）**：短期 RKP Keybox 經常是「憑證直接過期」而非進入 CRL 撤銷名單。至 [https://keybox.kowx712.cc/](https://keybox.kowx712.cc/) 下載最新第一個檔案並透過 WebUI 匯入（`OhMyKeymint` 匯入後重啟 `keymint` 或重開機）。
2. **檢查並更新 `PlayIntegrityFork` 指紋**：在 BakaSU 模組頁點一下 `Play Integrity Fork` 的 **Action**；若上游 `autopif4.sh` 抓到已過期 Canary（例 `ZP11.*`）或無效預覽版導致仍只剩 Basic，改至 [Vagelis1608/get_the_canary_miner](https://github.com/Vagelis1608/get_the_canary_miner) 取用有效 Beta 指紋（如 `betas/cinnamonbun/cubs.pif.prop`）寫入 `custom.pif.prop` 並執行 `killpi.sh`。
3. **核對目標清單、修補日期與核心字串偽裝**：在 `Tricky-Addon` WebUI 確認僅精準勾選必要項目（`com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel`、`com.google.android.apps.messaging` 與需隱藏的金融／偵測 App，勿整機全選），確認安全修補日期已與 PIF 一致；並確認 `/data/adb/susfs4ksu/config.sh` 已啟用 `spoof_uname=2`（填原廠 `kernel_version`/`kernel_build`）與 `spoof_cmdline=1`。
4. **先驗 Play Integrity 三綠 Strong 與 Play 安全防護認證**：進 Play 商店 → 設定 → 一般 → 開發人員選項 → **檢查完整性** 確認回到三綠；再到「關於」點 **「修正裝置問題」**（不需清資料即可直接刷新為 **裝置已獲得認證**）。
5. **無損解除 Google Pay 失敗快取鎖死**：若 Play Integrity 已三綠 Strong 但 Google 錢包仍顯示不符合安全性規範，代表 GMS 快取仍停留在先前的失敗紀錄。依第九節第 6 節第 6 點採無損方式僅移除 `TapAndPayServiceStorage.xml` 的 `last_attestation_result*` 兩行並將 `android_pay` 的 `Wallets.fails_attestation` 改為 `0`（不刪卡片），再開啟 Google 錢包 → 頭像 → **付款設定** 即會恢復 **手機符合安全性規定**。
6. **Google 訊息 RCS 檢核與解鎖（須實測向 Gemini 發訊）**：確認 `com.google.android.apps.messaging` 已納入硬體證明清單後，若顯示「連線中斷（狀態碼 4001）」先依第九節第 6 節第 7 點情境 7A 清除過期停用快取；若顯示已連線但向 Gemini 發訊失敗（`TachyonPhoneRegistration PERMISSION_DENIED`），依情境 7B 補強 `HMA-OSS`／`SUSFS` 並走官方解除註冊與 24–48 小時冷卻流程。

---

## 十一、收尾（選用）

全部指標確認通過後，若不再需要電腦端 ADB 使用 Root，可在 BakaSU 管理器「超級使用者」頁面關閉 **Shell（`com.android.shell`）** 授權。

---

## 十二、第三方 AOSP ROM 核心自建專章（OnePlus 13 Evolution X 12.5 完整決策、實戰與維護分析）

本節記錄 OnePlus 13（代號 `dodge`，陸版 `PJZ110` 硬體 `ro.boot.prjname=23821` 刷轉國際版 `CPH2653`）從原廠 OxygenOS 16 跨系統規劃刷入 **Evolution X 12.5（Android 17，SDK 37）** 時，解決「現成核心全面不相容」難題的完整脈絡、工程評估、實戰操作與長期維護劇本。

### 1. 前因後果：從換裝 Evolution X 12.5 到雙重不相容現實

#### (1) `20261206` 誤包事件與 `20261208` 熱更新查驗

跨系統前針對官方發布的兩版刷機包做純記憶體只讀拆包與 `Evolution-X/OTA`（`cnb/builds/dodge.json`）雜湊核對，取得以下實證事實：

| 比對項目 | `EvolutionX-17.0-20261206-dodge-12.5-Official.zip` | `EvolutionX-17.0-20261208-dodge-12.5-Official.zip` |
| --- | --- | --- |
| 檔案大小 | `5,358,020,613` bytes | `5,359,334,162` bytes |
| SHA256 | `777ad89cf25c90bc069e50c41932f1d1a05e35a581715642dc442f032a2cb089` | `c881e179f754a7609f4fb366e2eaf74c9ad72745d6388523f94c897dcbba0161` |
| 底層韌體（31 分區） | `V.R4T3.3a5f42a-1481288-1481284`（`CPH2653EEA` 16.0.10.600） | 與 `20261206` 逐位元一致（與現有 OOS 16 同版，**無 Anti-Rollback 降級變磚風險**） |
| `boot` 核心版本 | `6.6.144-AmberKernelV3.3-g538eb9ee74f9`（37,906,944 bytes） | `6.6.144-AmberKernelV3.3-g55e8c6fec6ce`（37,775,872 bytes） |
| 核心 Root / SUSFS | 維護者 `osm1019` 漏移 Root 環境：內建 `v4.2.0-rc3-8770c7e3-dirty@ReSukiSU`（即 BakaSU）＋ `SUSFS v2.3.0` | **完全清淨**（`KernelSU`、`ksu_`、`susfs` 標記皆為 0） |
| `init_boot` ramdisk | 標準 AOSP 37 個 cpio 條目 | 標準 AOSP 37 個 cpio 條目（無殘留 `ksud` 或啟動腳本） |
| 其餘 14 分區差異 | 基準版 | `vendor_dlkm` 增大 1.68 MB、`odm` 增大 217 KB（含實質裝置樹修正，非僅移除 Root） |

#### (2) 名詞釐清：為何必走 Built-in 內建模式（非 LKM）

討論初期曾出現「指定 BakaSU + SUSFS，又要 LKM」的表述衝突，拆解技術邊界後確立前提：

1. 先前 Pixel 8a 與 OnePlus 13（OOS 16）皆採 **Built-in 內建核心模式**（替換 `boot.img`、`init_boot` 維持原廠、`lsmod` 零 `ksu` 模組），並未使用 LKM。
2. **SUSFS 無法以 LKM 模式運作**：SUSFS 直接修補 Linux 核心原始碼（`fs/namei.c`、`fs/namespace.c`、`fs/stat.c`、`security/selinux/hooks.c` 等 28 個檔案），必須直接編入 `boot.img` 核心映像。
3. **`20261208` 亦無法載入通用 GKI LKM**：其核心使用自訂 `AmberKernelV3.3` 版本字串與編譯設定，通用預編譯 `kernelsu.ko` 會直接被 `vermagic` 檢查擋下。

#### (3) 為何所有公開社群核心皆無法直用

解開 `20261208` 核心內嵌的 `IKCFG`（8,779 行 `.config`）、`vendor_boot`、`vendor_dlkm`、`system_dlkm`，並盤點全網主流專案與維護者 `osm1019` 全部 143 個 GitHub 倉庫後，確認三大阻礙：

| 來源類別 | 代表專案 | 無法用於 Evolution X 12.5（`20261208`）的具體原因 |
| --- | --- | --- |
| 通用 GKI 建置器 | `coolzyd9107/GKI_BakaSU_SUSFS` | `20261208` `boot` 將 **35 項一加硬體驅動直接編進核心（`=y`）**（`OPLUS_CHARGER`、`VOOCPHY_SC8517`、`AW_HAPTIC`、`OPLUS_QCOM_UFS_DRIVER` 等），純 GKI 缺乏這些內建驅動。 |
| 一加原廠 OOS 核心建置器 | `huangdihd/OnePlus_BakaSU_SUSFS`、`LingLuo17/OnePlus_KernelSU_SUSFS`、`Bouteillepleine/OnePlus-BakaSu_NMS`、`Numbersf/Action-Build`、`ox1d3x3/Op13_Susfs_kernel`、`cctv18`、`qdykernel`、`nikitos4683` | 全部基於原廠 OnePlusOSS `6.6.118`（OOS / ColorOS 專屬）。Evolution X 12.5 使用 `6.6.144` 與 993 支鎖死於 `vermagic=6.6.144-AmberKernelV3.3-g55e8c6fec6ce SMP preempt mod_unload modversions aarch64` 的 AOSP 驅動模組，混刷會導致觸控、Wi-Fi、指紋失效或無法開機。 |
| ROM 維護者公開倉庫 | `osm1019/kernel_oneplus_sm8750`、`osm1019/kernel_oneplus_sm8750-modules`、`osm1019/kernel_oneplus_sm8750-devicetrees`、`Evolution-X-Devices/kernel_oneplus_sm8750` | 1. 倉庫沒有 `.github/workflows`。<br>2. `Evolution-X-Devices` 下三倉為空倉；`osm1019` 公開最新分支 `16.2` 停留在 `2026-09-17`（`6.6.139` / AmberKernel v3.2 / Android 16.2），未推送 Android 17 的 `AmberKernelV3.3`（`6.6.144`）。<br>3. `osm1019` 9 月版的 `sm8750-modules` 已落後 LineageOS `lineage-24.0` 在 10 至 11 月更新的 Camera、GPU、Synx、WLAN、Display（LHBM）、Audio、NFC（`CPH2653_16.0.1.304`）驅動，硬拿舊版編譯會與 Android 17 `vendor` HAL 脫節。 |
| 混刷 `20261206` 的 `boot` | 將誤包版 `boot` 配 `20261208` 其餘分區 | 兩包 `vermagic` 尾碼不同（`g538eb9ee74f9` vs `g55e8c6fec6ce`），單換 `boot` 會讓 `20261208` 全部 `.ko` 驅動被核心拒絕載入。 |

---

### 2. 決策考量與候選路線評估

排除所有失效方案後，實際可行的路線收斂為四個選項：

| 候選路線 | 核心做法 | 優點 | 缺點與風險 | 評估結果 |
| --- | --- | --- | --- | --- |
| **路線 A：直刷 `20261206` 誤包整包** | 直接使用維護者誤留的 Built-in `BakaSU + SUSFS v2.3.0` | 零編譯、零驅動相容風險 | 1. 缺少 `20261208` 的 `vendor_dlkm` / `odm` 修正。<br>2. SUSFS 停留在舊版 `v2.3.0`。<br>3. 下一次 Evolution X OTA 就會覆蓋回無 Root 核心，問題只是延後。 | 捨棄（治標不治本） |
| **路線 B：基於 LineageOS `lineage-24.0` 自建雲端工作流** | 以公開上游 `LineageOS/android_kernel_oneplus_sm8750`（`6.6.144`）＋ 最新 `BakaSU main` ＋ `SUSFS v2.4.0` 於 GitHub Actions 自編 | 1. 取得最新 **BakaSU + SUSFS v2.4.0**（無需降級回 SukiSU）。<br>2. 日後每次 ROM 更新可重複執行。<br>3. 可依「事前全量 CRC 驗證」決定走 **架構 B2（單換 `boot`）** 或 **架構 B1（連模組全編）**。 | 前期需要建立 CI 工作流與符號驗證腳本。 | **採用** |
| **路線 C：等待社群釋出 AOSP 核心** | 刷乾淨 `20261208`，等候 Telegram / XDA 出現對應核心包 | 免自行維護編譯環境 | 公開社群長期集中於原廠 OOS 16，無明確時程且受制於他人是否跟進 Android 17 更新。 | 捨棄（不可控） |
| **路線 D：改用無 SUSFS LKM 或不 Root** | 僅修補 `init_boot` 或全靠 Evolution X 內建 `TrickyStore + PIF` | 零核心改動 | 1. 失去 SUSFS 核心層隱藏，面對 `userdebug` 偵測與嚴格銀行 App 防護力下降。<br>2. 陸版硬體若無訊號仍須 Root 掛載 `fix-signal-oneplus13`，且 6 個既有 LSPosed 模組需要完整 Zygisk + Root 環境。 | 捨棄（不符合終極目標） |

#### 決定路線 B 內部架構的關鍵技術槓桿

解析 `20261208` 的 `evo_20261208.config` 發現三個決定性事實，讓架構 B2（僅替換 `boot`）從「盲刷賭博」變成「可事前算清的數學驗證」：

1. **未強制模組簽章驗證**：`.config` 雖設 `CONFIG_MODULE_SIG=y`，但明確為 **`# CONFIG_MODULE_SIG_FORCE is not set`** 與 **`# CONFIG_MODULE_SIG_ALL is not set`**，載入原版 `.ko` 時核心不會因編譯金鑰不同而拒載。
2. **模組相容性完全由兩項靜態條件決定**：開啟 `CONFIG_MODVERSIONS=y` 與 `CONFIG_ASM_MODVERSIONS=y` 後，核心載入每支 `.ko` 前只檢查兩道關卡：`vermagic` 字串完全相符，以及 `.ko` 內 `__versions` 區段列出的每一個符號 CRC 與新核心 `vmlinux.symvers` 完全相符。
3. **上游與編譯器高度對齊**：
   - `LineageOS/android_kernel_oneplus_sm8750`（`lineage-24.0`）正好同為 **`6.6.144`**，其三段 defconfig（`gki_defconfig` + `vendor/sun_perf.config` + `vendor/oplus/sun_perf.config`）共 1,257 個顯式選項中，有 **1,253 個與 `evo_20261208.config` 完全一致**。
   - Google AOSP 官方 `main-kernel-2026` 公開提供與 `20261208` 完全相同的編譯器 **`clang-r596125`（`clang 22.0.2` / `LLD 22.0.2`）**，且 Ubuntu 24.04 內建的 `dwarves` 套件正好是相同的 **`pahole 1.25`**（`CONFIG_PAHOLE_VERSION=125`）。
   - `simonpunk/susfs4ksu`（`gki-android15-6.6`, `v2.4.0`）的 `50_add_susfs_in_gki-android15-6.6.patch` 僅修改 `.c` 檔、未更動任何核心公開標頭檔的結構體佈局（善用 GKI `ANDROID_KABI_RESERVE`），先天具備保留 GKI KABI CRC 的設計。

---

### 3. 兩階段計畫設計與最終選擇

基於上述事實，將路線 B 拆為零風險的兩階段推進，先在雲端用數據拍板，完全不觸碰實機：

- **階段一（架構 B2 試探：單編 `boot`＋全量 CRC 驗證）**
  1. 從 `20261208` 擷取真實 `.config` 與全部 993 支 `.ko` 模組的符號 CRC 清單。
  2. 在個人帳號建立獨立倉庫 [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS)，以 `LineageOS` `lineage-24.0`（`6.6.144`）＋ `clang-r596125` ＋ `BakaSU main` ＋ `SUSFS v2.4.0` 編譯單一 `Image` 與 `vmlinux.symvers`，鎖死 `UTS_RELEASE` 為 `6.6.144-AmberKernelV3.3-g55e8c6fec6ce`。
  3. 透過自動化腳本 `scripts/verify_crc.py` 逐一比對所有必需符號 CRC；**唯有 100% 吻合才打包 `AnyKernel3` 刷入包**。
- **階段二（架構 B1 備援逃生閥，僅在階段一檢出任何 CRC 不符時啟動）**
  - 一旦自動化比對發現哪怕 1 個符號缺失或 CRC 偏移，立即於同一倉庫擴充編譯 `LineageOS/android_kernel_oneplus_sm8750-modules`（`lineage-24.0`），並從 `osm1019/kernel_oneplus_sm8750-modules`（`16.2`）移植 4 項關鍵硬體補丁（`adfr_min_fps` LTPO、`oplus_ofp` AOD 亮度 `0x81`、PWM DBV 遲滯防過流、充電器 `cool_down`），整組產出 `boot` + `vendor_boot` + `system_dlkm` + `vendor_dlkm`。

**最終選擇**：階段一實測繳出 **3,597 / 3,597（100.00%）全數吻合、0 不符、0 缺失**，直接定案採用 **架構 B2（單換 `boot` 核心＋保留原版全部 993 支 `.ko` 驅動）**，免啟動階段二。此選擇同時達成三項優勢：拿到最新 `BakaSU + SUSFS v2.4.0`、100% 原封不動保留 `osm1019` 對螢幕／AOD／充電／相機的所有私有驅動調校、以及極低的後續維護成本。

---

### 4. 階段一實戰操作與踩坑實錄

#### (1) 本機只讀萃取 `.config` 與全量 993 支 `.ko` 符號表

1. **還原真實 `.config`**：自 `EvolutionX-17.0-20261208-dodge-12.5-Official.zip` 內 `payload.bin` 記憶體提取 `boot`，解壓內嵌 `IKCFG_ST..IKCFG_ED` 取得完整 8,779 行 `evo_20261208.config`。
2. **解出全部 `.ko`（含 EROFS 踩坑解法）**：
   - `vendor_boot` 為 Boot Header v4 內嵌 LZ4 legacy cpio ramdisk，直接解壓得 **399 支 `.ko`**。
   - `vendor_dlkm`（61.86 MB）與 `system_dlkm`（7.66 MB）為帶 AVB 尾端的壓縮 **EROFS**（magic `0xe0f5e1e2`）。Windows 端 `7z` 開啟會誤將偏移 `4096` 的 `NOTICE.xml.gz` 當作整檔 gzip 導致報錯失敗。
   - **正解**：利用 Windows 內建 WSL2 核心原生支援的 `erofs` 模組（`CONFIG_EROFS_FS=m`、`CONFIG_EROFS_FS_ZIP=y`），以 `wsl.exe -u root -- mount -t erofs -o loop,ro <img_path> <mnt>` 直接唯讀掛載，完整掃描出 `vendor_dlkm` **499 支 `.ko`** 與 `system_dlkm` **95 支 `.ko`**。
3. **分離 `vmlinux` 必需符號與跨模組符號**：
   - 掃描全部 **993 支 `.ko`** 的 ELF `__versions`（匯入符號與 CRC）、`.modinfo`（`vermagic`）與 `__ksymtab_strings`（模組自身匯出符號）。
   - 全量匯入唯一符號共 **5,682 個**（0 衝突），扣除由其他 `.ko` 互相匯出的 **2,085 個**，真正必須由 `vmlinux` 提供的符號共 **3,597 個**，且 **`oplus_*` 符號需由 `vmlinux` 匯出的數量為 0**（26 個 `oplus_*` 符號全屬模組間互匯）。

#### (2) 雲端工作流建置（`hot-YUser/OP13_AOSP_KernelSU_SUSFS`）與兩個關鍵修正

建立倉庫 [hot-YUser/OP13_AOSP_KernelSU_SUSFS](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS)，包含 `configs/evo_20261208.config`、`data/evo_20261208_required_crcs.json`、`scripts/verify_crc.py` 與 `.github/workflows/build_stage1.yml`，過程中排除兩處底層陷阱：

1. **兄弟倉庫相對軟連結相依（Run #1 踩坑與修復）**：
   - 僅拉取 `android_kernel_oneplus_sm8750` 執行 `make olddefconfig` 時失敗：`drivers/base/Kconfig:245: can't open file "drivers/base/kernelFwUpdate/Kconfig"`。
   - 根因：LineageOS `sm8750` 核心透過相對軟連結（`../../../sm8750-modules/oplus/kernel/...`）直接把 OPLUS 內建驅動接進核心樹。
   - 解法：比照 `android_device_oneplus_sm8750-common/lineage.dependencies` 的目錄結構，在同一父層（`$RUNNER_TEMP/kernel/oneplus/`）並列拉取 `sm8750`、`sm8750-modules`、`sm8750-devicetrees` 三倉，並與下載 `clang-r596125` 同步執行節省時間。
2. **鎖死 `UTS_RELEASE` 防止尾端自動附加 `+` 號**：
   - 查閱 Linux 6.6 `scripts/setlocalversion` 確認：即使關閉 `CONFIG_LOCALVERSION_AUTO`，只要環境變數 `LOCALVERSION` 未設定，修改過的核心樹仍會在版本字串尾端補上 `+`（造成 `vermagic` 失配）。
   - 解法：`.config` 設 `CONFIG_LOCALVERSION="-AmberKernelV3.3-g55e8c6fec6ce"` 且 `--disable LOCALVERSION_AUTO`，並在每次 `make` 參數明確帶入 `LOCALVERSION=""`，編譯前先強制斷言 `make -s kernelrelease` 與目標字串完全相同。
3. **BakaSU 與 SUSFS v2.4.0 Kconfig 互斥鎖定**：
   - `Baka-SU/BakaSU`（`main`）在 `kernel/Kconfig` 將 `KSU_TRACEPOINT_HOOK`、`KSU_MANUAL_HOOK` 與 `KSU_SUSFS` 置於同一 `choice` 區塊（預設 `KSU_TRACEPOINT_HOOK`）。設定 `.config` 時必須顯式 `--disable KSU_TRACEPOINT_HOOK --disable KSU_MANUAL_HOOK --enable KSU_SUSFS` 並開啟全部 10 項 `CONFIG_KSU_SUSFS_*`。
   - `BakaSU` 內建 `tools/susfs_compat.mk` 會於編譯期自動檢查並啟用 `SUSFS v2.4.0` 的 `selinux_hide` 手動 hook，無須額外打 `10_enable_susfs_for_ksu.patch`。

#### (3) Run #2 實測驗證數據（[Run #48410527043](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/actions/runs/48410527043)）

- **總耗時**：26 分 51 秒（`ubuntu-24.04`，含 ThinLTO、CFI、DWARF5/BTF）。
- **SUSFS 補丁套用**：`50_add_susfs_in_gki-android15-6.6.patch`（`d04eb3a`）對 28 個檔案 **0 fuzz、0 reject** 一次套用。
- **編譯核心標記**：
  - `Linux version 6.6.144-AmberKernelV3.3-g55e8c6fec6ce (build-user@build-host) (... clang version 22.0.2 ...)`
  - `BakaSU` 版本碼 `35307`（`v4.2.0-rc3-dca70aef`，二進位命中 402 次）
  - `SUSFS v2.4.0`（二進位命中 251 次，`selinux_hide` 啟用）
  - `Image` 大小 `38,234,624` bytes（較原版增加約 458 KB，遠低於 96 MB `boot` 分區上限，ARM64 header `ARMd` 正常）
- **KMI / CRC 驗證結果**：
  - `UTS_RELEASE`：`6.6.144-AmberKernelV3.3-g55e8c6fec6ce`（**MATCH**）
  - 新核心匯出符號總數：`16,726`
  - 目標 ROM 必需 `vmlinux` 符號匹配：**`3,597 / 3,597`（100.00%）**，CRC 不符 **0**，缺失 **0**。
- **產出刷入包**：`AnyKernel3-OP13-EvoX-20261208-BakaSU-SUSFS-CRC_PASS-2.zip`（18.48 MB）與原始 `Image`。
- **`.config` 全量 diff 審計**：8,779 行中除 `LOCALVERSION` 與 BakaSU/SUSFS 開關外，僅移除 3 項非驅動相依的 AmberKernel 專屬項目（`CONFIG_BOEFFLA_WL_BLOCKER`、`CONFIG_MODULE_SCMVERSION`、`CONFIG_ZRAM_AUTO_SIZE`）。

#### (4) 關鍵突破與終極演進：從單一 ROM 綁定升級為「LineageOS 24 AOSP 17 通用通刷倉＋跨專案上游監聽容器」

完成 Run #2 後，進一步查核 Linux 6.6 核心原始碼與三套獨立 Android 17 ROM，推翻了「必須逐一為每個 ROM 客製化 `LOCALVERSION` 與 `.config`」的舊假設：

1. **原始碼鐵證（`kernel/module/version.c: same_magic()`）**：當 `CONFIG_MODVERSIONS=y`（`has_crcs == true`）時，`same_magic()` 直接跳過第一個空白前的整個版本字串（如 `6.6.144-AmberKernelV3.3-g55e8c6fec6ce` vs `6.6.144-4k-g...`），僅比對空白後的旗標尾巴 `SMP preempt mod_unload modversions aarch64` 與每個匯入符號的 CRC；`scmversion` 亦不參與載入檢查。
2. **Google ACK KMI 凍結率實測**：`EvolutionX 20261208` 所需的 3,597 個 `vmlinux` 符號中，有 **3,551 個（98.72%）** 位於 Google `android15-6.6` 凍結圖譜（`android/abi_gki_aarch64.stg`）內，且所有實質硬體驅動（觸控、顯示／AOD／ADFR、相機、GPU、WLAN、音訊、NFC、指紋、快充、UFS）全數在內。
3. **三 ROM 純原生 defconfig 通刷實驗（[Run #48492927969](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/actions/runs/48492927969)）**：完全拿掉任何 ROM 的 `.config` 與 `LOCALVERSION`，僅用純 `LineageOS` 原生三段 defconfig（`gki_defconfig` + `vendor/sun_perf.config` + `vendor/oplus/sun_perf.config`，`UTS_RELEASE=6.6.144-4k`）編譯單一核心，對三套獨立 Android 17 ROM 實測結果全數 100.00% 過關：
   - **Evolution X 12.5**（`20261208`，`ThinLTO`＋`CONFIG_TLS=m`）：**3,597 / 3,597（100.00%，0 不符、0 缺失）**
   - **LineageOS 24.0 官方**（`20261208`，`LTO_NONE`）：**3,552 / 3,552（100.00%，0 不符、0 缺失）**
   - **crDroid v13.1 官方**（`20261129`，`LTO_NONE`）：**3,552 / 3,552（100.00%，0 不符、0 缺失）**
4. **最終架構定案（雙組件解耦、四版聚合／單套省算力雙模式＋傘狀 3 小時防抖）**：
   - **通用建置倉 [`hot-YUser/OP13_AOSP_KernelSU_SUSFS`](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS)**（`.github/workflows/build_universal.yml`，腳本統一收於 `.github/scripts/`）：移除所有單一 ROM 設定檔，預設以 `kernel_ref=default` 與 `modules_branch=default` 自動跟隨 `LineageOS/android_kernel_oneplus_sm8750` 預設分支（目前 `lineage-24.0`，未來切 `lineage-24.1` 或 `lineage-25.0` 自動同步），固定以純 LineageOS 原生三段 defconfig ＋ `ThinLTO` 並行建置 **四套 Root（`BakaSU`、`tiann/KernelSU`、`pershoot/KernelSU-Next`、`SukiSU-Nova`）＋ `WildKernels/GKI_KernelSU_SUSFS` 1:1 對齊的 `SUSFS (gki-android15-6.6)` 與 11 項 Kconfig**（含 `.github/scripts/susfs_helpers.py`）。每路編完後由 `.github/scripts/verify_multi_rom.py` 串流驗證 LineageOS、Evolution X、crDroid 三套最新官方包：先核對核心版本，同版 ROM 須 100% 過關，尚未更新核心的 ROM 僅標記 `⏳ 尚未更新核心` 而不阻斷發版。通過門禁由 `publish_release` 雙模式發布 GitHub Release（資產檔名統一納入上游分支 `AK3-OP13-<BRANCH>-<KVER>-<Variant>_<Code>-SUSFS_<Ver>.zip`）：
     - **四版齊發（`root_flavors=all`）**：4 個 `AK3-*.zip` 合併於單一 Release，Annotated Tag `<KVER>-<YYYYMMDD>-<HHMM>`，標題 `OnePlus13 LineageOS Kernels <KVER> · BakaSU <Code> / KernelSU <Code> / KernelSU-Next <Code> / SukiSU-Nova <Code> & SUSFS <Ver> · <YYYY-MM-DD>`。
     - **單套 Root（`bakasu` / `kernelsu` / `next` / `sukisu-nova`）**：僅編譯與發布有變動的那一套單檔 Release（避免未變動空殼浪費算力與儲存），Annotated Tag `<KVER>-<YYYYMMDD>-<HHMM>-<slug>`，標題 `OnePlus13 LineageOS Kernels <KVER> · <Variant> <Code> & SUSFS <Ver> · <YYYY-MM-DD>`。
     - **Release 排序保護**：每次發版前先以 GitHub Git Database API 建立帶當下 UTC `tagger.date` 的 Annotated Tag，再配時間優先 Tag 格式 `<KVER>-<YYYYMMDD>-<HHMM>[-<slug>]`，避免多個 Lightweight Tag 共指同一個 `main` Commit 時觸發 GitHub `/releases` 跨日或同日字母倒序錯位（例如 `ksun` 壓過較晚發布的 `bakasu`）。
   - **跨專案通用上游監聽服務（v2.3）**：部署於維護者私人外部主機的唯讀輕量容器（純出站 HTTPS 輪詢、不開對外埠、主機位址與存取權杖僅存於私人環境，不記載於公開文件），支援 `branch: "default"` 自動跟隨上游預設分支切換（如 `lineage-24.0 → lineage-24.1`）、GitHub 單分支／全分支 `*`、GitLab、`If-None-Match` ETag 省配額、路徑過濾（`path_filter`）、持久化滑動防抖（`debounce_mode: trailing`）、傘狀範圍吸收（`umbrella_scope`）與全子範圍自動升級（`promote_all_when_all_children_pending`），且不綁定單一專案。針對 `OP13_AOSP_KernelSU_SUSFS` 每 5 分鐘輪詢全部 9 個上游並採 **3 小時滑動靜默防抖**：
     - **四版齊發觸發（`scope=all`）**：共編底座（`LineageOS` 三倉追蹤 `default`、`gitlab:simonpunk/susfs4ksu` 限 `kernel_patches/`、`osm0sis/AnyKernel3`）變動，或 **4 套 Root 同時都進入 3 小時等待期**時，自動取消／吸收單套等待並統一進入四版齊發 3 小時倒數；倒數期間**全部 9 個上游**任一新提交（不論目錄）皆重置 3 小時計時，確認全部上游滿 3 小時無動作後合併發版。
     - **單套 Root 變動（`BakaSU`、`KernelSU`、`KernelSU-Next`、`SukiSU-Nova`，皆限 `kernel/` 與 `uapi/` 起算）**：獨立進入 3 小時倒數（期間該倉任何新提交皆重置計時）；若 3 小時內未遇上述四版齊發條件才單獨觸發該套 `root_flavors` 建置發版。
   - **實戰排錯紀要（兩項 CI 異常根因與長期治本機制）**：
     1. **官方 `tiann/KernelSU@main` 超前 `simonpunk/susfs4ksu` 補丁同步（1–3 天時間差）**：因官方 `KernelSU` 不維護 SUSFS，每逢 `tiann` 重構 `kernel/hook/` 或 `kernel/policy/`（如 `#4067`、`#4099`）時，`10_enable_susfs_for_ksu.patch` 會短暫拒套。於 `build_universal.yml` 改採通用自動相容保護取代一次性特例修補：單套 `kernelsu` 觸發若遇 `HEAD` 補丁衝突則乾淨略過（不紅燈、不重複發舊版，待 `simonpunk` 推送同步後由監聽自動補發）；四版齊發（`all`）則自動往回掃描最近 50 筆提交，回退至最新零衝突提交並重算版本碼，確保四版齊發永遠不斷鏈。
     2. **`SukiSU-Nova` 版本碼在 API 限流時回退為 `13000`**：`SukiSU-Nova@builtin:kernel/Makefile` 預設以未認證 `curl` 查 GitHub API 的 `main` 提交數，在共享 Runner 撞上每小時 60 次限流後回退改跑 `git rev-list --count main`，因原本僅 clone `builtin` 分支缺乏本地 `main` 而落回硬編碼預設值 `13000`。於 `Integrate Root` 補上 `git fetch --tags origin refs/heads/main:refs/heads/main`，徹底鎖定 `30007`（`30000 + main 提交數 - 4001`）不受 API 限流影響。

#### (5) AOSP 17 / EvoX 新版更新標準流程（Zero-Context Runbook）

當使用者提供新版 Evolution X 或其他 LineageOS 系 AOSP 17 ROM ZIP 時，依序執行下列 5 步完成**保留資料升級（Dirty Flash）與全部 5 項終極目標驗收**：

1. **核對實機與新版 ROM 資訊（純只讀）**：
   - 連線 ADB 確認目前系統、核心與槽位：`adb shell "uname -r; getprop ro.build.display.id; getprop ro.boot.slot_suffix; getprop ro.boot.prjname"`。
   - 若要解出新版 ROM 的 `boot.img` 備份與確認核心小版號（`base_kver`）、ARB 底包與 `CONFIG_MODULE_SIG_FORCE`，可跑 `python .github/scripts/extract_rom_target.py <NEW_ROM_ZIP> --dump-imgs D:\rom_update\imgs --tmp-dir D:\rom_update\tmp`（若尚未下載整包，亦可加 `--from-ota` 僅串流約 70 MB 檢核）。
   - 強制核對：`metadata[post-build]` 底包無降級（ARB 硬閘門）、`boot root markers: CLEAN`、`# CONFIG_MODULE_SIG_FORCE is not set`。
2. **優先直接從 Releases 取用對應 `6.6.z` 通刷核心（免重編）**：
   - 檢視 [`hot-YUser/OP13_AOSP_KernelSU_SUSFS` Releases](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/releases) 是否已有對應目標 `6.6.z` 的最新 Release，且 Release Notes 的多 ROM 驗證表顯示同小版 **100% PASS**。
   - 若已有對應版本：直接 `gh release download <TAG> --repo hot-YUser/OP13_AOSP_KernelSU_SUSFS --dir D:\rom_update\kernel` 下載即可，**不需重跑 Actions**。
   - 若尚無對應小版號（或需針對冷門 ROM 驗證）：觸發 `gh workflow run build_universal.yml --repo hot-YUser/OP13_AOSP_KernelSU_SUSFS`（必要時帶 `-f kernel_ref=<40碼SHA>` 或 `-f custom_rom_url=<URL>`），等 `CRC PASS` 與 Release 產出後再下載；若遇 `CRC FAIL` 則先以 `-f build_clean_baseline=true -f publish_release=false` 二分排查並停在硬閘門回報。
3. **保留資料 Dirty Flash 更新系統＋補刷通刷核心**：
   - 保留目標 ROM 原廠 `boot.img` 為 `stock_boot.img` 急救備份。
   - 重啟進 Recovery（`adb reboot recovery`）→ **Apply update → Apply from ADB** → `adb sideload <NEW_ROM_ZIP>`（保留全部 App、資料、模組與 `fix-signal-oneplus13`）。
   - Sideload 完成後不要先讓無 Root 系統進桌面破認證快取；直接補刷核心（二選一）：
     - **方式 A（Fastboot，推薦）**：從 `AK3-OP13-*.zip` 根目錄解出裸 `Image`，用 `magiskboot` 以 `stock_boot.img` 替換核心重打包為 `boot_bakasu_susfs.img`，核對 `fastboot getvar current-slot` 後執行 `fastboot flash boot boot_bakasu_susfs.img` 並 `fastboot reboot`。
     - **方式 B（Recovery）**：直接 `adb sideload AK3-OP13-*.zip` 後重啟系統。
4. **開機後實機驗收與清場（全部通過才算結案）**：
   - 透過 ADB 驗證：`uname -r`（`6.6.z-4k`）、`su -c "id"` 為 `uid=0`、`ksu_susfs show version` 為最新 `v2.4.x`、行動網路訊號正常、`Evolver → 偽裝` 仍為關閉狀態。
   - 依第九節實機核對全部 **5 項終極目標**（Play 安全防護已認證、Play Integrity 三綠 `STRONG`、Google Pay 符合安全性規範、Google 訊息 RCS 已連線、全部既有 LSPosed 模組維持啟用原狀）；若任一項未過，依第十節第 4 點與第九節第 6 點排查修復至全過。
   - 全數通過後刪除本機暫存與手機 `/data/local/tmp/`；若本次累積新經驗，同步更新本指南並推送至 `hot-YUser/Drafts-Scratchpad-Temp-Backup`。

---

### 5. 日後維護的可能性完整分析（定案架構版）

完成 `OP13_AOSP_KernelSU_SUSFS` 通用雙模式建置倉與跨專案上游監聽服務（v2.2）後，未來整個裝置生命週期可能遇到的變化與對應劇本如下：

#### 實測自動化發版節奏（近 90 天真實上游重播估算）

以全部 9 個上游近 90 天真實 `first-parent` 與 `PushEvent` 套用 v2.2 規則（路徑過濾＋3 小時靜默防抖＋底座吸收＋四套同時升級）估算：

- **四版齊發（4 合 1 聚合 Release）**：近期常態約 **每 3 天 1 次**（~10 次／月），含 `SUSFS` 大版衝刺期約 **每 2 天 1 次**（~15–16 次／月）；約 7 至 9 成由 `simonpunk/susfs4ksu` 驅動，`LineageOS` 三倉與 `AnyKernel3` 合計每月僅約 2–5 次。
- **單版 KSU（四套合計）**：平均約 **每 0.7–0.9 天 1 次**（~34–40 次／月）。單獨拆開看：`KernelSU-Next`（`pershoot/dev-susfs`）約 2 天 1 次、`KernelSU`（`tiann/main`）約 3–4 天 1 次、`BakaSU` 約 4–5 天 1 次、`SukiSU-Nova` 約 5–10 天 1 次。
- **路徑過濾效益**：`kernel/`、`uapi/` 與 `kernel_patches/` 規則在 90 天內直接擋掉約 187 筆無關核心的提交（`BakaSU` 與 `KernelSU` 各濾除約 64%）。

#### 情境 1：Evolution X／LineageOS／crDroid 每月常規 OTA 更新（同為 Linux `6.6.z`）【最高機率】

- **變化本質**：OTA 會連同 `boot` 覆蓋為新版乾淨核心，核心小版號可能推進（如 `6.6.144` → `6.6.148`）。
- **標準作業流程**：
  1. 先看 [Releases](https://github.com/hot-YUser/OP13_AOSP_KernelSU_SUSFS/releases)：因外部監聽已隨 `LineageOS` 上游自動建置並通過三 ROM 門禁，多數情況**不需手動跑 Actions**，直接下載對應 `6.6.z` 的 `AK3-*.zip` 即可。
  2. 若 `LineageOS` 公開 `HEAD` 比該次 ROM 打包日超前（例如 LineageOS 已跳 `6.6.148` 而 ROM 仍停在 `6.6.144`）：直接取用 Releases 裡對應 `6.6.144` 的舊版包，或對 `build_universal.yml` 傳入 `-f kernel_ref=<對應6.6.144的40碼SHA>` 單獨補編即可精準對齊，不須改動倉庫任何檔案。
  3. 依 12.4(5) 流程 Dirty Flash 新 ROM 後補刷 `boot`（Fastboot 或 Recovery），全部資料與模組無損延續。

#### 情境 2：僅 Root 或 SUSFS 上游更新（ROM 維持不變）【免刷系統快速升級】

- **變化本質**：`BakaSU` / `KernelSU` / `KernelSU-Next` / `SukiSU-Nova` 或 `susfs4ksu` 有核心層修正或新版本（如 `SUSFS v2.5.0`）。
- **應對方式**：外部監聽服務會在 3 小時靜默防抖後自動觸發並發版（單套 Root 更新僅發單檔、底座／SUSFS 更新則四版齊發），通過三 ROM 100% CRC 門禁後直接下載最新 `AK3-*.zip` 單刷 `boot`（若 SUSFS 升大版再同步更新手機端 `susfs4ksu-module`），不動系統與資料。
- **補丁衝突預案**：當 `LineageOS` 合併較新 Linux 6.6 LTS 修補而 `susfs4ksu` 尚未同步上下文，或上游 Root 重構原始碼（如 `tiann/KernelSU #4067`）導致 `patch` 產生 `.rej` 時，`Integrate SUSFS` 採 fail-fast 中止並上傳 `rejects/*.rej` Artifact；比對 `.rej` 在 `scripts/susfs_helpers.py` 補上自退場（上游同步即 no-op）的輕量適配即可。

#### 情境 3：某次 ROM 更新後，三 ROM 門禁出現不符（`CRC FAIL`）【必備診斷與升級預案】

- **第一步：100% 定位元兇（基準二分開關）**
  - 手動觸發 `build_universal.yml` 並帶 `-f build_clean_baseline=true -f publish_release=false -f lto_mode=none`（不整合 Root 與 SUSFS，純編 LineageOS 基準核心）：
    - **純基準 `PASS`、開 SUSFS 才 `FAIL`**：代表新版 SUSFS 補丁更動了核心結構體欄位、破壞 GKI KABI。暫時釘回前一個穩定 `susfs4ksu` Commit，或修正補丁改用 `ANDROID_KABI_RESERVE` 保留位。
    - **純基準即 `FAIL`**：先看 `crc_verification_report.txt` 確認不符符號與目標 ROM 是否更換 Clang 主版號（比對 `CONFIG_CC_VERSION_TEXT` 更新 `clang_url`）、開啟 `CONFIG_MODULE_SIG_FORCE=y` 或私有魔改公開結構體；若無法靠對齊編譯器與 `kernel_ref` 解決，即進入第二步。
- **第二步：啟動階段二（架構 B1 全量配套編譯）**
  - 使用已並列拉取的 `LineageOS/android_kernel_oneplus_sm8750-modules`（`lineage-24.0`）連同外部驅動一併編譯並視需要移植顯示／充電補丁，整組替換 `boot`、`vendor_boot`、`system_dlkm` 與 `vendor_dlkm`（同時確認 `vbmeta` 驗證停用旗標 `--flags 3`）。

#### 情境 4：跨 Android 大版本升級（Android 17 → Android 18 / `lineage-25.0`）

- **架構判斷**：Snapdragon 8 Elite（`sm8750`）屬 `android15-6.6` GKI 平台，整個晶片支援週期通常維持在 `6.6.x` 核心大版，主要變動為 LineageOS 分支名稱（`lineage-25.0`）與 AOSP Clang 主版號（如 `main-kernel-2027` 內的下一代 `clang-r*`）。
- **維護動作**：分支名稱由 `default` 自動跟隨（無須手動改 `kernel_ref` 或監聽器）；僅需在編譯器升大版時從新 ROM `IKCFG` 讀出新版 `CONFIG_CC_VERSION_TEXT`，更新 `build_universal.yml` 的 `clang_url` 即可平滑過渡。

#### 情境 5：ROM 編譯政策收緊（開啟 `CONFIG_MODULE_SIG_FORCE=y`）

- 一旦某 ROM 強制驗算模組簽章金鑰，單換 `boot.img` 必定無法載入原廠 `.ko`；架構 B2 對該 ROM 正式失效，須改採架構 B1 讓核心與全部 `.ko` 共用同一次編譯產生的簽章金鑰。

#### 情境 6：日後想進一步降低工時的退路選項

1. **調長監聽防抖窗口**：若覺得幾乎每天 1 則單套 KSU Release 過密，僅需將外部監聽設定的 `debounce_seconds` 調為 6 或 12 小時即可減半發版頻率。
2. **退回無 Root 靠 ROM 內建偽裝**：刷乾淨官方 ROM 並將 Keybox 匯入內建 `TrickyStore`（前提：陸版硬體在該版 ROM 不靠 Root 模組也能正常通電話，且願意放棄 LSPosed 模組）。
3. **刷回原廠 OxygenOS**：切回第三節情境 B（`huangdihd/OnePlus_BakaSU_SUSFS` 現成 Release）。

#### 日後維護決策速查表

| 觸發事件 | 是否需手動重編核心？ | 預估耗時 | 關鍵檢核點 |
| --- | --- | --- | --- |
| Keybox 到期（每 10–14 天） | **否** | 1 分鐘 | `Tricky Addon` WebUI 匯入新 Keybox（熱載入免重開） |
| PIF 指紋到期（每 4–6 週） | **否** | 2 分鐘 | 執行 `PlayIntegrityFork` Action 並同步 `Tricky Addon` 預設策略 3 格日期 |
| 任一上游更新（9 倉傘狀監聽） | **否（外部監聽自動觸發發 Release）** | 零人工（3 小時靜默防抖後雲端自動 ~21 分鐘） | 底座變動或 4 套 Root 同時等待時合併為四版齊發聚合 Release（全部 9 倉皆重置計時並吸收取消單套倒數）；其餘單套 Root 僅在 `kernel/` 或 `uapi/` 變動時單獨發單檔 Release |
| Evolution X／LineageOS／crDroid 每月安全更新（`6.6.z`） | **否（直接抓對應 `6.6.z` Release）** | 5 分鐘下載與刷機 | 核對 Release Notes 確認同小版 100% PASS，Dirty Flash 後補刷對應 `6.6.z` 通刷核心 |
| Android 跨大版更新（如 `lineage-24.1`／`25.0`） | **多數免動（分支自動跟隨；僅換 Clang 時改 URL）** | 5 分鐘 | `default` 自動追蹤新預設分支；僅需核對新 ROM `CONFIG_CC_VERSION_TEXT` 是否升級 Clang 主版號 |
| 某 ROM 開啟 `MODULE_SIG_FORCE=y` 或魔改結構體致 `CRC FAIL` | **是（階段二）** | 首次建置 ~1 小時 | 先以 `build_clean_baseline=true` 二分查因，確認非 SUSFS 問題後轉連同 `sm8750-modules` 整組配套編譯 |
