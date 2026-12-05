# Android GKI 2.0（BakaSU + SUSFS）通用 Root 與全認證復刻指南

本指南適用於已解鎖 Bootloader 的 **Android GKI 2.0** 裝置（`arm64-v8a`，核心為 `android12-5.10` 至 `android17-6.18`），採用 **GKI 內建核心模式（不使用 LKM、不修改 `init_boot`）**，從雲端編譯核心、刷入 BakaSU 與 SUSFS 到配置全套模組。

> **終極目標（全部必須通過，缺一不可）**
> 1. **Play 安全防護認證**：Play 商店顯示「裝置已獲得認證」
> 2. **Play Integrity 判定**：三綠全過（`MEETS_BASIC_INTEGRITY`、`MEETS_DEVICE_INTEGRITY`、`MEETS_STRONG_INTEGRITY`）
> 3. **Google Pay 安全性規範**：感應支付設定診斷顯示「你的手機符合安全性規範」，且無未通過認證提示
> 4. **維持既有 LSPosed 模組啟用原狀**：設備上原本已啟用的 LSPosed / Xposed 模組與作用域必須**維持啟用原狀**（不可為了過關而停用既有模組），在全部模組正常運作的前提下通過前三項認證才算達成
>
> 若任一項未通過或有既有 LSPosed 模組被意外停用，皆視為未完成，必須依第九節的「未達成終極目標之深度查驗流程」逐層排查直到全數通過。

---

## 一、元件清單與版本原則

所有專案在最新 Commit 領先 Release 時，一律優先抓取最新 Commit 的 GitHub Actions 構建產物。

| 類別 | 專案 | 用途 | 構建來源原則 |
| --- | --- | --- | --- |
| 通用 GKI 核心 | [coolzyd9107/GKI_BakaSU_SUSFS](https://github.com/coolzyd9107/GKI_BakaSU_SUSFS) | 雲端編譯集成 BakaSU 與 SUSFS 的 GKI 2.0 核心 | Fork 至個人帳號後以 Actions 單獨編譯對應版本 |
| 一加專用核心 | [huangdihd/OnePlus_BakaSU_SUSFS](https://github.com/huangdihd/OnePlus_BakaSU_SUSFS) | 一加機型專用 BakaSU + SUSFS 核心（不可用通用 GKI） | 直接自最新 Release 下載對應機型、OOS 與核心版本的 `AK3_OP*` 包 |
| Root 管理器 | [Baka-SU/BakaSU](https://github.com/Baka-SU/BakaSU) | 管理 Root 權限與 `ksud` CLI | 優先取 `main` 分支最新 `Build Manager` CI 產物 |
| 掛載元模組 | [Hybrid-Mount/meta-hybrid_mount](https://github.com/Hybrid-Mount/meta-hybrid_mount) | KernelSU 掛載元模組（OverlayFS） | 優先取最新 Commit 對應 Release / CI 產物 |
| 隱藏核心層 | [sidex15/susfs4ksu-module](https://github.com/sidex15/susfs4ksu-module) | SUSFS 使用者態控制模組與 `ksu_susfs` | 優先取預設分支最新 `Build and Release` CI 產物 |
| Zygisk 實作 | [Dr-TSNG/ZygiskNext](https://github.com/Dr-TSNG/ZygiskNext) | 獨立 Zygisk 環境 | 取最新 Release |
| 硬體證明模擬（三選一） | [qwq233/OhMyKeymint](https://github.com/qwq233/OhMyKeymint) / [JingMatrix/TEESimulator](https://github.com/JingMatrix/TEESimulator) / [beakthoven/TrickyStoreOSS](https://github.com/beakthoven/TrickyStoreOSS) | 攔截或接管 `keystore2` 並以 Keybox 簽發證明鏈；三者互斥且皆可通過全部三項終極目標（差異見第八節） | `OhMyKeymint` 取 `master` 最新 CI（Android 13+）；`TEESimulator` 取 `dev` 最新 Release / CI；`TrickyStoreOSS` 取最新 Release |
| 證明模擬 WebUI（選用） | [KOWX712/Tricky-Addon-Update-Target-List](https://github.com/KOWX712/Tricky-Addon-Update-Target-List) | 繁體中文圖形管理介面，**同時支援 `OhMyKeymint`、`TEESimulator v4` 與 `TrickyStoreOSS`**（勾選 App、切換模式、設定修補日期、匯入 Keybox） | 優先取 `main` 最新 CI 產物（`v5.0-beta.4+`） |
| Keybox 來源 | [keybox.kowx712.cc](https://keybox.kowx712.cc/) | 提供 `keybox.xml` | 下載列表第一個檔案 |
| Xposed 框架（首選） | 原版 LSPosed（無公開載點） | 現代 Xposed 框架（Zygisk 模組），開啟全部模組亦不影響三項認證 | 由使用者提供 ZIP（例：`LSPosed-v2.2.2-7954-release.zip`），有提供時優先採用 |
| Xposed 框架（備用） | [JingMatrix/Vector](https://github.com/JingMatrix/Vector) | 公開開源 Xposed 框架（與原版 LSPosed 二選一，不可同時啟用） | 使用者未提供原版 LSPosed ZIP 時使用，取 `master` 最新 Release / CI |
| 完整性修正 | [osm0sis/PlayIntegrityFork](https://github.com/osm0sis/PlayIntegrityFork) | 抓取並套用最新指紋與系統屬性 | 優先取 `main` 分支最新 `Android CI` 產物 |
| 相簿無限備份（選用） | [Rev4N1/GPhotosUnlimited](https://github.com/Rev4N1/GPhotosUnlimited) | 透過 Zygisk 偽裝 Google Photos（不改 `/system`、不影響認證） | 優先取 `main` 分支最新 `Android CI` 產物 |
| 第三方 Recovery（選用） | [OrangeFox Official](https://orangefox.download/) / [Pixel Tensor AIO](https://github.com/leegarchat/twrp_device_google_pixels) | 自訂觸控 Recovery（不影響三項認證） | 獨立 `recovery` 分區用官方版；Pixel `vendor_boot` 用 AIO 版 |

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

### 情境 B：一加（OnePlus）裝置（使用 `huangdihd/OnePlus_BakaSU_SUSFS` 專用核心）

一加機型不可混用通用 GKI 核心，改從 [huangdihd/OnePlus_BakaSU_SUSFS](https://github.com/huangdihd/OnePlus_BakaSU_SUSFS) 最新 Release 直接下載對應機型、OxygenOS / ColorOS 大版本與核心版本號的 `AK3_OP*` 包（例：`AK3_OP13_OOS16_android15-6.6.118_BakaSU_35259_SuSFS_v2.4.0.zip`）：

```powershell
$opTag = (gh api repos/huangdihd/OnePlus_BakaSU_SUSFS/releases/latest | ConvertFrom-Json).tag_name
New-Item -ItemType Directory -Force -Path D:\android_root\kernel | Out-Null
gh release download $opTag --repo huangdihd/OnePlus_BakaSU_SUSFS --pattern "AK3_<MODEL>_OOS<VER>_*<KERNEL_VER>*.zip" --dir D:\android_root\kernel --clobber
```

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

三套方案在 Android 16（含解鎖後硬體 TEE 回傳 `-49` 的一加機型）與 Android 18 Beta 1（KeyMint 500 的 Pixel 機型）皆可完整通過三項終極認證目標，可依需求選擇：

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
> - **原生未轉區的原廠系統（如 Pixel 8a Android 18 Beta 1）**：可不啟用 `PlayIntegrityFork`，單靠 `TEESimulator v4` 或 `OhMyKeymint`（修補日期設 `auto` 跟隨系統）即可三項認證全過，省去每月更新 PIF 指紋與手動對齊修補日期的步驟（僅需每 10 至 14 天換 Keybox）。
> - **跨區刷機／第三方 ROM（如陸版硬體轉刷國際版 OxygenOS 16 的一加 13）**：實測停用 `PlayIntegrityFork` 後，無論搭配 `OhMyKeymint` 或 `TEESimulator v4` 皆會立刻掉成僅剩 `MEETS_BASIC_INTEGRITY`，**必須保留 `PlayIntegrityFork`** 偽裝合法指紋。

1. **檢查 `PlayIntegrityFork` 產生的 `DEVICE_INITIAL_SDK_INT`**：執行 `playintegrityfork/action.sh` 後檢查 `custom.pif.prop`。若隨機選中 `DEVICE_INITIAL_SDK_INT >= 36` 的機型（例如 Pixel 10 系列），可能因要求 RKP Keybox 影響相容性；建議改用 `DEVICE_INITIAL_SDK_INT <= 35` 的有效 Pixel Beta / Canary 指紋（如 Pixel 8 / 9 系列），再執行 `sh /data/adb/modules/playintegrityfork/killpi.sh`。
2. **若採用 `OhMyKeymint`**：
   - 將 `keybox.xml` 放至 `/data/misc/keystore/omk/keybox.xml`，務必設定擁有者為 `keystore`（`chown 1017:1017`）與權限 `0600`。
   - 於 `/data/misc/keystore/omk/injector.toml`（或 `Tricky-Addon` WebUI）在 `scoop` 加入 `com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel` 及必要 App（保留 `block_android_package = true`）。
   - 於 `/data/misc/keystore/omk/config.toml` 的 `[trust]` 區塊將 `security_patch`、`os_patchlevel`、`vendor_patchlevel`、`boot_patchlevel` 對齊為 `custom.pif.prop` 的 `SECURITY_PATCH`（`YYYY-MM-DD`），再執行 `touch /data/adb/omk/restart.keymint` 熱重啟 `keymint` 與 `sh /data/adb/modules/playintegrityfork/killpi.sh`。
3. **若採用 `TrickyStoreOSS`**：將 `keybox.xml` 放至 `/data/adb/tricky_store/keybox.xml`（`chmod 600`）；透過 `Tricky-Addon` WebUI 勾選 Google 服務（`com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel`）與需隱藏的 App（解鎖後硬體 TEE 損壞的機型在包名後加 `!` 強制走憑證生成模式），並於 `/data/adb/tricky_store/security_patch.txt` 寫入 `all=<SECURITY_PATCH>`（或直接由 `playintegrityfork/action.sh` 自動寫入）。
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
      "mode": "patch",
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
        "com.android.vending",
        "com.google.android.apps.walletnfcrel",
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

### 4. 全項目通過指標總表（★ 為終極目標）

| 驗證項目 | 預期通過指標 |
| --- | --- |
| **★ Play 安全防護認證（終極目標）** | Play 商店「設定 → 關於」顯示 **裝置已獲得認證** |
| **★ Play Integrity 判定（終極目標）** | Play 商店「檢查完整性」回傳 `[MEETS_BASIC_INTEGRITY, MEETS_DEVICE_INTEGRITY, MEETS_STRONG_INTEGRITY]`（三綠 Strong） |
| **★ Google Pay 安全性規範（終極目標）** | `TapDiagnosticsActivity`（或 Google 錢包「感應付款設定」）的「已完成」清單顯示 **你的手機符合安全性規範**，且無未通過認證警告 |
| **★ 既有 LSPosed 模組維持啟用（終極目標前提）** | 原先已啟用的全部 LSPosed / Xposed 模組與作用域皆維持啟用狀態（不可為通過認證而停用），且 `/data/adb/lspd/log/modules_*.log` 確認模組正常載入與運作 |
| **核心模式（GKI 2.0 / 非 LKM）** | `ksu_susfs show variant` 回傳 `GKI`；`lsmod` 無任何 `ksu` 模組（`NO_KSU_LKM_LOADED`）；`init_boot` 維持原廠 |
| **SUSFS** | `ksu_susfs show version` 回報核心版本（例：`v2.4.0`）；`susfs4ksu` 模組狀態顯示 `status: ✅ SuS ඞ` |
| **元模組與 Zygisk** | `hybrid_mount` 顯示運行中；`zygiskd status` 顯示 `inject_state:1`、`modules64` 包含 `zygisk_lsposed`（或備用 `zygisk_vector`）與啟用的 Zygisk 模組、`modules_with_issue:0` |
| **硬體證明模擬 + Keybox** | `OhMyKeymint`：`/data/misc/keystore/omk/keybox.xml` 為 `1017:1017` `600`，`keymint.log` 出現 `using attestation key` 且 `HalInfo` 修補日期與 PIF 一致；`TEESimulator`：`/data/adb/teesim/keybox.xml` 權限 `600`，`teesim.log` 出現 `PatchAttest: emitted` 或 `Simulate: emitted` 且無 `attestation ID mismatch`；`TrickyStoreOSS`：`/data/adb/tricky_store/keybox.xml` 權限 `600`，`logcat` 出現 `TrickyStoreOSS: Generating EC keypair` 或 `Patched generateKey chain` |

### 5. 未達成終極目標之深度查驗流程

若三項終極目標有任一項未通過（例如僅過 Basic / Device 未過 Strong、Play 商店顯示未獲得認證，或 Google Pay 跳出安全性警告），依序執行以下排查，直到全數通過：

1. **檢查 TEESimulator 注入與 Keybox 有效性**：
   ```powershell
   adb shell 'su -c "ls -la /data/adb/teesim/keybox.xml; cat /data/adb/teesim/injected.json; grep -iE \"PatchAttest|keybox|revok|error|fail|warn\" /data/adb/teesim/log/teesim.log | tail -n 30"'
   ```
   - 若出現 Keybox 被撤銷（revoked）或過期：回到 [https://keybox.kowx712.cc/](https://keybox.kowx712.cc/) 重新下載最新第一個檔案覆蓋 `/data/adb/teesim/keybox.xml`（`chmod 600`），`TEESimulator` 會自動熱載入。
   - 若 `injected.json` 異常或日誌無 `PatchAttest`：重啟 `keystore2` 讓守護進程重新注入（`adb shell "su -c 'kill \$(pidof keystore2)'"`），或確認 `config.json` 的 `apps` 涵蓋 `com.google.android.gms` 與 `com.android.vending`。

2. **核對安全修補程式日期（Patch Level）一致**：
   ```powershell
   adb shell 'su -c "grep SECURITY_PATCH /data/adb/modules/playintegrityfork/custom.pif.prop; cat /data/adb/teesim/config.json; grep PatchLevel /data/adb/teesim/harvested.json"'
   ```
   - `custom.pif.prop` 的 `SECURITY_PATCH` 與 `TEESimulator` 宣告的 `osPatchLevel` / `vendorPatchLevel` / `bootPatchLevel` 必須對齊；若不一致，於 `/data/adb/teesim/config.json` 明確指定相同的 `YYYY-MM-05`。

3. **檢查 PlayIntegrityFork 指紋過期與 Zygisk 掛載**：
   ```powershell
   adb shell 'su -c "/data/adb/modules/zygisksu/bin/zygiskd status; cat /data/adb/modules/playintegrityfork/custom.pif.prop"'
   ```
   - 確認 `modules64` 有載入 `playintegrityfork` 且 `modules_with_issue:0`。
   - 若 `Estimated Expiry` 已過期或尚未產生 `custom.pif.prop`，重新執行 `sh /data/adb/modules/playintegrityfork/action.sh`。

4. **檢查 SUSFS 與 `ksud` 完整性（含硬連結誤覆寫免重刷急救法）**：
   ```powershell
   adb shell "su -c 'ls -lai /data/adb/ksud /data/adb/ksu/bin/ksu_susfs; /data/adb/ksud -V; /data/adb/ksu/bin/ksu_susfs show variant; /data/adb/ksu/bin/ksu_susfs show enabled_features'"
   ```
   - 確認 `/data/adb/ksud` 與 `/data/adb/ksu/bin/ksu_susfs` 為不同 inode、核心回報 `GKI` 且 SUSFS 掛載隱藏功能已啟用。
   - **免重刷急救法**：若因未先拆斷硬連結而執行 `susfs4ksu/action.sh`，導致 `/data/adb/ksud` 被 `ksu_susfs` 覆寫、`su` 全部只印出 `usage: ksu_susfs` 時，無需重刷核心；只要 `Shell`（UID 2000）已在 BakaSU 白名單內，將第四節備份的本機原版 `ksud` 推送至 `/data/local/tmp/su`，即可透過核心 supercall 直接取回 Root 還原：
     ```powershell
     adb push D:\android_root\bakasu\ksud\aarch64-linux-android\release\ksud /data/local/tmp/su
     adb shell "chmod 755 /data/local/tmp/su && /data/local/tmp/su -c 'rm -f /data/adb/ksud && cp /data/local/tmp/su /data/adb/ksud && chmod 755 /data/adb/ksud && chown 0:0 /data/adb/ksud && chcon u:object_r:adb_data_file:s0 /data/adb/ksud 2>/dev/null; rm -f /data/local/tmp/su'"
     ```

5. **清除 Play 商店與 Google Pay 舊認證快取後重開機重測**：
   - 若 Play Integrity 已三綠 Strong，但 Google Pay 仍顯示「手機並不符合安全性規範」，通常為 GMS 兩處快取仍保留先前失敗結果：
     - `/data/data/com.google.android.gms/shared_prefs/com.google.android.gms.tapandpay.service.TapAndPayServiceStorage.xml` 中的 `last_attestation_result=false` 與 `last_attestation_result_time`。
     - `/data/data/com.google.android.gms/databases/android_pay` 中 `Wallets.fails_attestation=1`。
   - 處置方式：確認錢包無尚未備份的綁定卡後，清除 Google 錢包資料（`pm clear com.google.android.apps.walletnfcrel`）、移除 `TapAndPayServiceStorage.xml` 中的 `last_attestation_result` 兩行與舊 `android_pay*` 檔案，並**完整重開機**（避免 GMS 主進程持續持有舊檔案描述符）；開機後直接開啟 Google 錢包 → 頭像 → **付款設定** 觸發 Google 伺服器真實重驗。
   - 若僅 Play 安全防護認證停留舊狀態，清除 Play 商店（`com.android.vending`）快取並執行 `sh /data/adb/modules/playintegrityfork/killpi.sh` 後重測。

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
  2. **每 4 至 6 週更新 PIF 指紋**：BakaSU 點一下 **`Play Integrity Fork`** 的 **Action**（確認輸出未抽到 `DEVICE_INITIAL_SDK_INT >= 36` 的 Pixel 10 系列，抽到就再按一次），記下新的 `SECURITY_PATCH`（例 `2026-12-05`）→ 進 **`Tricky Addon`** WebUI → 右上角選單 → **設定預設策略** → **只改 `System Patch`、`Vendor Patch`、`Boot Patch` 這 3 格**成同一個日期（其餘十幾格欄位一律保持原狀不動）→ 按 **保存**（即時熱載入，免重開機）。
  3. **新增需隱藏 Root 的 App**：進 **`Tricky Addon`** WebUI → 勾選該 App（一加等 TEE 損壞機型長按設為「**生成證書鏈**」）→ 按右下角 **保存**。

### 3. 其他可選工具維護對照

| 操作情境 | `TEESimulator v4` + `Tricky-Addon`（首選主線） | `OhMyKeymint` + `Tricky-Addon` | `TrickyStoreOSS` + `Tricky-Addon` |
| --- | --- | --- | --- |
| **更換 Keybox**（每 10–14 天） | **`Tricky Addon`** WebUI → **密鑰 → 本機**（熱載入，**免重開機**） | **`Oh My Keymint`** WebUI → **密鑰 → 本機** → **重開機**（或 `touch /data/adb/omk/restart.keymint`） | **`Tricky Store OSS`** WebUI → **密鑰 → 本機**（**免重開機**） |
| **更新 PIFork Action**（僅保留 PIFork 機型，每 4–6 週） | 點 Action 記下新日期 → **`Tricky Addon`** WebUI → **設定預設策略** 只改 `System / Vendor / Boot Patch` 3 格（熱載入） | 點 Action 記下新日期 → **`Oh My Keymint`** WebUI → **設定預設策略** 只改 `Security Patch` 1 格（未即時刷新再重啟 `keymint`） | 點 Action **自動同步 `security_patch.txt`**（前提：已移除 `/data/adb/teesim` 與 `/data/adb/omk`） |
| **新增目標 App** | **`Tricky Addon`** WebUI 勾選（一加設「**生成證書鏈**」、Pixel 設「**修改證書鏈**」）→ 保存 | **`Oh My Keymint`** WebUI 勾選 → 保存並重開該 App（勿勾系統核心；該 App 既有系統 Keystore 金鑰會重置） | **`Tricky Store OSS`** WebUI 勾選（一加設「**生成證書鏈**」）→ 保存 |

### 4. 突然掉認證的 5 步自救 SOP

若錯過到期日導致認證失效，無須重刷核心或重裝模組，依序執行即可恢復：

1. **更新 Keybox（首要原因）**：短期 RKP Keybox 經常是「憑證直接過期」而非進入 CRL 撤銷名單。至 [https://keybox.kowx712.cc/](https://keybox.kowx712.cc/) 下載最新第一個檔案並透過 WebUI 匯入（`OhMyKeymint` 匯入後重啟 `keymint` 或重開機）。
2. **重跑 `PlayIntegrityFork` Action**：在 BakaSU 模組頁點一下 `Play Integrity Fork` 的 **Action**。若輸出顯示抽到 `DEVICE_INITIAL_SDK_INT >= 36`（如 Pixel 10 系列）且未過 Strong，再按一次 Action 改抽 Pixel 8 / 9 系列（`<= 35`）。
3. **核對目標清單與修補日期**：在 `Tricky-Addon` WebUI 確認僅精準勾選必要項目（`com.google.android.gsf`、`com.google.android.gms`、`com.android.vending`、`com.google.android.apps.walletnfcrel` 與需隱藏的金融／偵測 App，勿整機全選數百個系統與 overlay 套件），並確認安全修補日期已與 PIF 一致。
4. **先驗 Play Integrity 三綠 Strong**：進 Play 商店 → 設定 → 一般 → 開發人員選項 → **檢查完整性** 確認回到三綠；若「關於」仍停留在舊的未認證字樣，清除 Play 商店快取／資料後重開。
5. **解除 Google Pay 失敗快取鎖死**：若 Play Integrity 已三綠 Strong 但 Google 錢包仍顯示不符合安全性規範，代表 GMS 快取仍停留在先前的失敗紀錄。依第九節第 5 點清掉 Google 錢包資料、`TapAndPayServiceStorage.xml` 的 attestation 欄位與 `android_pay*` 資料庫並**完整重開機**，開機後進 Google 錢包 → 頭像 → **付款設定** 即會觸發即時重驗恢復正常。

---

## 十一、收尾（選用）

全部指標確認通過後，若不再需要電腦端 ADB 使用 Root，可在 BakaSU 管理器「超級使用者」頁面關閉 **Shell（`com.android.shell`）** 授權。
