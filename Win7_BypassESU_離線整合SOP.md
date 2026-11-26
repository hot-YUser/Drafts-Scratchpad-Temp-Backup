# Windows 7 x64 BypassESU v13f 離線整合 SOP

> 目的：把 BypassESU v13f 的三個功能，以**原版 `Wim-Integration.cmd`、不改任何一行**的方式，整合進 Windows 7 SP1 x64 安裝映像，重建可 BIOS/UEFI 雙啟的 ISO。
>
> 本 SOP 對應 `Win_7_Ultimate_x64_zh-TW_SiMPLiXED_2026_11_25.iso`（單一 install.wim index、boot.wim 兩個 index）。若來源索引不同，選單與索引數要跟著調整。

## 0. 成品定義

| 項目 | 內容 |
|---|---|
| 安裝映像 | `sources\install.wim`，index 1，Windows 7 Ultimate |
| 開機映像 | `sources\boot.wim`，index 1 為 WinPE、index 2 為 Setup |
| 整合功能 | ESU Suppressor、.NET 4 ESU Bypass、WU ESU Patcher（Server 2008 R2 類別） |
| 輸出 | UDF 1.02、BIOS + UEFI 雙啟 ISO |
| 額外步驟 | `wimlib-imagex optimize` 回收未引用資料，再打包 ISO |

本流程假設來源映像尚未整合過 BypassESU。若 `install.wim` 已含 `6.3.9603.30600` 元件，`[1] Integrate All` 不會出現，選單與後續步驟都要先還原或改用其他流程。

## 1. 名詞與原則

| 名詞 | 說明 |
|---|---|
| 直接 WIM 整合 | `Wim-Integration.cmd` 放在只有一個 `.wim` 的資料夾，腳本自動抓該 WIM，呼叫 `bin\wimfile.cmd` 直接改 WIM |
| 掛載目錄整合 | 先用 DISM 掛載 `install.wim`，再讓 `Wim-Integration.cmd` 對掛載目錄操作，用來補 WU ESU Patcher |
| TI 主控台 | 腳本透過 `bin\superUser64.exe` 以 SYSTEM（S-1-5-18）重新啟動自己，該主控台是 System integrity |
| 注入器 | 以 SYSTEM 權限 `AttachConsole` + `WriteConsoleInput`，把原版選單按鍵寫進 TI 主控台 |

鐵律：

1. `Wim-Integration.cmd`、`bin\wimfile.cmd`、`bin\superUser64.exe` 必須保持 7z 原包內容，不修改、不重新命名、不替換。
2. 不使用 pipe、`echo`、`choice` 重導向。`choice` 會拒絕重新導向的 stdin；TI 主控台也無法用一般視窗自動化送鍵，因為 UIPI 會丟棄來自較低 integrity 程序的輸入。
3. `install.wim` 的 `[1] Integrate All` 已經會處理內嵌 `winre.wim`。最小流程不要再單獨抽出 winre，否則 WIM 會多一份未引用資料，之後雖然可用 optimize 回收，但流程就不是最小。
4. `wimlib-imagex optimize` 只能對未掛載的 WIM 執行。

## 2. 前置條件

| 需求 | 說明 |
|---|---|
| 主機 | Windows 10/11 x64，管理員權限，能建立 SYSTEM 程序 |
| 7-Zip | 本 SOP 使用 NanaZip 7.0，指令同 `7z` |
| DISM | Windows ADK 或系統內建 DISM，能掛載 Windows 7 WIM |
| oscdimg | Windows ADK Deployment Tools，本 SOP 使用 2.56 |
| Python | 3.x，只用來檢查 El Torito 開機目錄，可選 |
| 磁碟 | 至少 25 GB 可用：來源 ISO 5.1 GB、解開的 ISO 5.1 GB、掛載映像約 18 GB、輸出 ISO 約 5 GB |
| 來源 | Windows 7 SP1 x64 ISO、`BypassESU-v13f.7z`（密碼 `1234`） |

本 SOP 實跑使用的輸入：

| 檔案 | SHA-256 |
|---|---|
| `Win_7_Ultimate_x64_zh-TW_SiMPLiXED_2026_11_25.iso` | `30aeb8d4eda13ec8c1b971617e70d930d668f698b1d9c9cf822e304884483cd5` |
| `BypassESU-v13f.7z` | `7cbdda178501b19be2e8c8f67f3f633b17fa7cce2c36299f68aea00684558a78` |

原版工具雜湊（解開後確認）：

| 檔案 | SHA-256 |
|---|---|
| `Wim-Integration.cmd` | `3f4f6c1b51050c835dd73be4df411e1a03effb8eaace34635597aefba8399dcf` |
| `bin\wimfile.cmd` | `16ddaab29e934f2b6100e0248fa481863adb44591e9102c12e3c9d92b2226386` |
| `bin\superUser64.exe` | `e7272643420f4c9efb0cab9c1f56a61709ee56e9a3ed1a6e5ef9a960ae988236` |

## 3. 流程總覽

| 順序 | 目標 | 操作 | 原版選單 |
|---|---|---|---|
| 1 | `install.wim` | 直接 WIM 整合 | `[1] Integrate All` |
| 2 | `boot.wim` | 直接 WIM 整合 | `[2] Integrate ESU Suppressor` |
| 3 | 掛載 `install.wim` | 掛載目錄整合 | `[3] Configure WU ESU Patcher` → `[1] Windows Server 2008 R2 category {2026-01-13}` |
| 4 | `install.wim`、`boot.wim` | `wimlib-imagex optimize` | 無 |
| 5 | ISO 根目錄 | `oscdimg` 重建 | 無 |

`install.wim` 的 `[1]` 會依序處理主映像、內嵌 `winre.wim`、.NET 4 Bypass。`boot.wim` 因為 index 1 含 `sources\recovery\RecEnv.exe`，腳本判定為 WinPE，只提供 ESU Suppressor。WU ESU Patcher 只對掛載的完整系統映像有意義，boot.wim 與 winre.wim 不做。

## 4. 工作目錄

固定使用簡單路徑，避免空白與長路徑：

```text
C:\Work\
├─ esu_iso\                 ← 解開的來源 ISO
├─ orig\                    ← 解開的 BypassESU v13f
├─ stage_install\           ← install.wim 直接整合
├─ stage_boot\              ← boot.wim 直接整合
├─ stage_mount\             ← 掛載目錄整合，不含 WIM
├─ mount\                   ← install.wim 掛載點
├─ coninject.ps1            ← SYSTEM 主控台注入器
├─ read_console.cmd
├─ send_keys.cmd
└─ out.iso
```

建立目錄：

```bat
mkdir C:\Work
```

## 5. 提取與完整性檢查

```bat
7z x -y "D:\source\Win_7_Ultimate_x64_zh-TW_SiMPLiXED_2026_11_25.iso" -o"C:\Work\esu_iso"
7z x -y -p1234 "D:\source\BypassESU-v13f.7z" -o"C:\Work\orig"
```

注意 `-o` 後面直接接 Windows 路徑。部分 7-Zip 版本會把 `/c/...` 解讀成目前磁碟的 `\c\...`，導致檔案落到 `C:\c\`。提取後確認：

```bat
dir C:\Work\esu_iso\sources\install.wim
dir C:\Work\esu_iso\sources\boot.wim
dir C:\Work\orig\Wim-Integration.cmd
```

比對原版腳本雜湊：

```powershell
Get-FileHash C:\Work\orig\Wim-Integration.cmd -Algorithm SHA256
Get-FileHash C:\Work\orig\bin\wimfile.cmd -Algorithm SHA256
```

必須等於第 2 節的兩個值。其後所有 stage 都從 `C:\Work\orig` 複製，不再修改。

## 6. 注入器與包裝指令

把附錄 A 的內容存成 `C:\Work\coninject.ps1`，再建立兩個包裝：

`C:\Work\read_console.cmd`

```bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Work\coninject.ps1 -TargetPid %1 -Read -OutFile C:\Work\read1.txt
```

`C:\Work\send_keys.cmd`

```bat
@echo off
powershell -NoProfile -ExecutionPolicy Bypass -File C:\Work\coninject.ps1 -TargetPid %1 -Keys "%~2" %3
```

用法：

```bat
rem 讀取目前可見主控台畫面
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\read_console.cmd <PID>"

rem 送單一選單鍵，choice 不需要 Enter
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\send_keys.cmd <PID> 1"

rem 送字串並補 Enter，給 set /p 用
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\send_keys.cmd <PID> C:\Work\mount -Enter"
```

`superUser64.exe` 讓 PowerShell 以 SYSTEM 執行，才能 `AttachConsole` 到 TI 主控台。直接從管理員 cmd 執行會得到錯誤 5（存取被拒），因為目標主控台是 System integrity。

## 7. install.wim 直接整合

### 7.1 建立 stage

```bat
mkdir C:\Work\stage_install
xcopy /E /I /Y C:\Work\orig\* C:\Work\stage_install\
move C:\Work\esu_iso\sources\install.wim C:\Work\stage_install\install.wim
```

`stage_install` 內只能有一個 `.wim`，腳本才會自動選取，不會出現路徑輸入提示。

### 7.2 啟動原版腳本

```powershell
Start-Process cmd -ArgumentList '/c','C:\Work\stage_install\Wim-Integration.cmd' -Verb RunAs
```

腳本提權後會呼叫 `bin\superUser64.exe` 以 SYSTEM 重新執行自己，出現標題為 `BypassESU v13` 的新主控台。原管理員視窗可能先行結束，這是正常行為。

### 7.3 找 TI 主控台 PID

```powershell
Get-CimInstance Win32_Process -Filter "Name='cmd.exe'" |
  Where-Object {
    $_.CommandLine -like '*stage_install*' -and
    $_.CommandLine -like '*-su*'
  } |
  Select-Object ProcessId, CommandLine
```

命令列應類似：

```text
cmd.exe /c ""C:\Work\stage_install\Wim-Integration.cmd" -su"
```

### 7.4 確認選單並送鍵

```bat
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\read_console.cmd <PID>"
type C:\Work\read1.txt
```

畫面應含：

```text
[1] Integrate All
[2] Integrate ESU Suppressor
[7] Integrate .NET 4 ESU Bypass
[9] Exit
Choose a menu option:
```

確認後送 `1`：

```bat
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\send_keys.cmd <PID> 1"
```

### 7.5 完成判斷

再讀一次主控台，應看到：

```text
- Integrating ESU Suppressor . . .
install.wim
index 1/1

- Processing "winre.wim" . . .
extract
integrate
re-add

- Integrating .NET 4 ESU Bypass . . .
install.wim
index 1/1

Done.
Press any key to exit.
```

送任意鍵結束：

```bat
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\send_keys.cmd <PID> x"
```

把 install.wim 移回 ISO 來源樹：

```bat
move C:\Work\stage_install\install.wim C:\Work\esu_iso\sources\install.wim
```

## 8. boot.wim 直接整合

```bat
mkdir C:\Work\stage_boot
xcopy /E /I /Y C:\Work\orig\* C:\Work\stage_boot\
move C:\Work\esu_iso\sources\boot.wim C:\Work\stage_boot\boot.wim

powershell -NoProfile -Command "Start-Process cmd -ArgumentList '/c','C:\Work\stage_boot\Wim-Integration.cmd' -Verb RunAs"
```

以第 7.3 節相同方式找 PID，條件改成 `stage_boot`。選單應只有：

```text
[2] Integrate ESU Suppressor
[9] Exit
```

送 `2`，預期：

```text
- Integrating ESU Suppressor . . .
boot.wim
index 1/2
index 2/2
Done.
Press any key to exit.
```

送 `x`，再把 boot.wim 移回：

```bat
move C:\Work\stage_boot\boot.wim C:\Work\esu_iso\sources\boot.wim
```

## 9. 掛載 install.wim 並補 WU ESU Patcher

### 9.1 掛載

```bat
mkdir C:\Work\mount
dism /Mount-Image /ImageFile:C:\Work\esu_iso\sources\install.wim /Index:1 /MountDir:C:\Work\mount
```

`dism` 回報 `The operation completed successfully.` 後再繼續。`C:\Work\mount\Windows\regedit.exe` 必須存在，這是腳本判斷有效離線映像的依據。

### 9.2 啟動掛載目錄模式

`stage_mount` 內**不要放任何 WIM**，讓腳本出現路徑輸入：

```bat
mkdir C:\Work\stage_mount
xcopy /E /I /Y C:\Work\orig\* C:\Work\stage_mount\

powershell -NoProfile -Command "Start-Process cmd -ArgumentList '/c','C:\Work\stage_mount\Wim-Integration.cmd' -Verb RunAs"
```

找 PID 時條件改用 `stage_mount`。主控台應顯示：

```text
Enter the target path:
- WIM file (not mounted)
- Mounted directory, offline image drive letter
```

送路徑並補 Enter：

```bat
C:\Work\orig\bin\superUser64.exe /c cmd.exe /c "C:\Work\send_keys.cmd <PID> C:\Work\mount -Enter"
```

### 9.3 選單

主選單：

```text
[3] Configure WU ESU Patcher
[6] Remove .NET 4 ESU Bypass
[9] Exit
```

送 `3`。類別選單：

```text
[1] Windows Server 2008 R2 category {2026-01-13}
[2] Windows Embedded 7 category {2024-10-08}
[3] Windows 7 category {2023-01-10}
```

送 `1`。預期：

```text
- Integrating WU ESU Patcher . . .

add "C:\Work\mount\Windows\WuEsu"
add "C:\Work\mount\Windows\System32\sle.dll"
add "C:\Work\mount\Windows\System32\kerneles.dll"
add schedule task "Patch WU ESU"
Done.
Press any key to exit.
```

送 `x` 結束。

### 9.4 檔案與登錄檢查

```powershell
Get-FileHash C:\Work\mount\Windows\System32\sle.dll -Algorithm SHA256
Get-FileHash C:\Work\orig\bin\sleS64.dll -Algorithm SHA256
Get-FileHash C:\Work\mount\Windows\System32\kerneles.dll -Algorithm SHA256
Get-FileHash C:\Work\orig\bin\kernelesS64.dll -Algorithm SHA256
Get-Content C:\Work\mount\Windows\WuEsu\EXT.tag
```

`sle.dll` 必須等於 `sleS64.dll`，`kerneles.dll` 必須等於 `kernelesS64.dll`，`EXT.tag` 內容為 `tag`。這三項是 Server 2008 R2 類別的證據；若拿到 `sleC64.dll` 或沒有 `EXT.tag`，就是選錯類別。

`Patch WU ESU` 任務檔的 SHA-256 必須等於 `C:\Work\orig\bin\PatchWU.xml`。

登錄檢查（管理員即可讀，若被拒則改用 SYSTEM）：

```bat
reg load HKLM\wSOFTWARE C:\Work\mount\Windows\System32\config\SOFTWARE
reg query "HKLM\wSOFTWARE\Classes\CLSID\{6ACB028E-48C0-4A44-964C-E14567C578BA}\InprocServer32" /ve
reg query "HKLM\wSOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tree\Patch WU ESU"
reg query "HKLM\wSOFTWARE\Microsoft\Windows NT\CurrentVersion\Schedule\TaskCache\Tasks\{7132FCA0-A3F0-431E-9945-C2B58D3DFCAF}" /v Path
reg query "HKLM\wSOFTWARE\Microsoft\Windows NT\CurrentVersion" /v EditionID
reg unload HKLM\wSOFTWARE
```

預期：CLSID 預設值為 `%SystemRoot%\System32\sppwmi.dll`；TaskCache 的 Tree 與 Tasks 存在；`EditionID` 仍為 `Ultimate`，首次開機才會由排程改成 `ServerEnterprise`。

### 9.5 卸載提交

確認沒有程序正在使用 `C:\Work\mount`，且 `HKLM\wSOFTWARE` 已卸載：

```bat
dism /Unmount-Image /MountDir:C:\Work\mount /Commit
```

這一步會跑數分鐘，完成前不要中斷。

## 10. 回收未引用資料

WIM 直接整合與掛載提交會留下舊檔資料。對兩個 WIM 各跑一次 optimize，且必須在未掛載狀態：

```bat
C:\Work\orig\bin\wimlib-imagex.exe optimize C:\Work\esu_iso\sources\install.wim
C:\Work\orig\bin\wimlib-imagex.exe optimize C:\Work\esu_iso\sources\boot.wim
```

本 SOP 實跑結果：

| WIM | 優化前 | 優化後 | 回收 |
|---|---:|---:|---:|
| install.wim | 4,937,459,063 | 4,618,988,909 | 318,470,154 bytes |
| boot.wim | 277,449,156 | 272,173,020 | 5,276,136 bytes |

optimize 只移除未引用資料，不會改變映像內容或索引。完成後再跑一次 `wimlib-imagex info`，確認 `Image Count` 與 index 名稱不變。

## 11. 重建 ISO

```bat
"C:\Program Files (x86)\Windows Kits\10\Assessment and Deployment Kit\Deployment Tools\amd64\Oscdimg\oscdimg.exe" ^
  -m -o -h -u2 -udfver102 -lWin_7_Ultimate_x64 ^
  -bootdata:2#p0,e,bC:\Work\esu_iso\boot\etfsboot.com#pEF,e,bC:\Work\esu_iso\efi\microsoft\boot\efisys.bin ^
  C:\Work\esu_iso C:\Work\out.iso
```

參數說明：

| 參數 | 理由 |
|---|---|
| `-u2 -udfver102` | 來源是 UDF 1.02 的 UDF-only 映像，`-u2` 才會產生相同結構；不要用 `-u1`，那會多一層 ISO 9660 8.3 名稱 |
| `-bootdata:2` | 第一項 BIOS `etfsboot.com` platform 0，第二項 UEFI `efisys.bin` platform 0xEF |
| `-m -o -h` | 忽略媒體大小限制、合併重複檔、含隱藏檔 |
| `-lWin_7_Ultimate_x64` | 與來源 volume label 一致 |

`oscdimg` 回報 `Done.` 且離開碼為 0 才算成功。輸出 ISO 大小應接近原始 ISO，本 SOP 實跑為 5,096,419,328 bytes。

## 12. 驗證

### 12.1 WIM 完整性

```bat
C:\Work\orig\bin\wimlib-imagex.exe verify C:\Work\esu_iso\sources\install.wim
C:\Work\orig\bin\wimlib-imagex.exe verify C:\Work\esu_iso\sources\boot.wim
```

兩者都要出現 `was successfully verified.`。

### 12.2 開機目錄

```bat
python C:\Work\check_elto.py C:\Work\out.iso
```

本來源的預期結構：

```text
boot_catalog_lba=22
validation: id=01 platform=00 checksum_zero=True end=55aa
entry0: boot=88 media=00 load=0x0000 sys=00 sectors=8 rba=736
  head=fa33c08ed0bc007cfb8cc88ed852b40f
header: type=91 platform=ef entries=1
entry1: boot=88 media=00 load=0x0000 sys=00 sectors=1 rba=738
  head=eb3c904d53444f53352e300002010100
```

重點是 BIOS entry 的 `sectors=8`、EFI header `type=91 platform=ef`，以及兩個 entry 的開機碼簽章與來源相同。RBA 可能因檔案配置略有變動，但 entry 數量與 platform 必須一致。

### 12.3 掛載 ISO 比對 WIM

```powershell
$iso = Mount-DiskImage -ImagePath C:\Work\out.iso -PassThru
$vol = $iso | Get-Volume
$drive = $vol.DriveLetter
Get-FileHash "${drive}:\sources\install.wim" -Algorithm SHA256
Get-FileHash C:\Work\esu_iso\sources\install.wim -Algorithm SHA256
Get-FileHash "${drive}:\sources\boot.wim" -Algorithm SHA256
Get-FileHash C:\Work\esu_iso\sources\boot.wim -Algorithm SHA256
```

兩個 SHA-256 必須成對相同。再確認：

```powershell
dism /Get-WimInfo /WimFile:"${drive}:\sources\install.wim"
Test-Path "${drive}:\boot\etfsboot.com"
Test-Path "${drive}:\efi\microsoft\boot\efisys.bin"
```

`DISM` 要能讀到 index 1 `Windows 7 Ultimate`。

### 12.4 最終內容檢查

從 ISO 內 install.wim 抽出 `SOFTWARE`、`COMPONENTS`、`winRE.wim`：

```powershell
& C:\Work\orig\bin\wimlib-imagex.exe extract "${drive}:\sources\install.wim" 1 `
  "\Windows\System32\config\SOFTWARE" `
  "\Windows\System32\config\COMPONENTS" `
  "\Windows\System32\Recovery\winRE.wim" `
  --dest-dir=C:\Work\final_verify --no-acls
```

`winRE.wim` 內應有：

```text
\Windows\winsxs\Manifests\amd64_microsoft-windows-s..edsecurityupdatesai_31bf3856ad364e35_6.3.9603.30600_none_6022b34506a8b67a.manifest
```

```powershell
& C:\Work\orig\bin\wimlib-imagex.exe dir C:\Work\final_verify\winRE.wim 1 | Select-String "6.3.9603.30600"
```

`boot.wim` 兩個索引都要有同一個 manifest：

```powershell
& C:\Work\orig\bin\wimlib-imagex.exe dir "${drive}:\sources\boot.wim" 1 | Select-String "6.3.9603.30600"
& C:\Work\orig\bin\wimlib-imagex.exe dir "${drive}:\sources\boot.wim" 2 | Select-String "6.3.9603.30600"
```

以第 9.4 節相同方式載入 `C:\Work\final_verify\SOFTWARE` 與 `COMPONENTS`，再查下表：

| 鍵 | 預期 |
|---|---|
| `HKLM\wSOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options\msiexec.exe` | `GlobalFlag=0x100`、`VerifierDlls=msiesu.dll` |
| `...\SideBySide\Winners\amd64_...edsecurityupdatesai..._none_0e8b36cfce2fb332` | 預設 `6.3`，子鍵 `6.3` 有 `6.3.9603.30600=01` |
| `...\Classes\CLSID\{6ACB028E-...}\InprocServer32` | `%SystemRoot%\System32\sppwmi.dll` |
| `...\Schedule\TaskCache\Tree\Patch WU ESU` | `Id={7132FCA0-...}`、`Index=1` |
| `...\Schedule\TaskCache\Tasks\{7132FCA0-...}` | `Path=\Patch WU ESU` |
| `...\Schedule\TaskCache\Boot\{7132FCA0-...}` | 空鍵存在 |
| `HKLM\wSOFTWARE\Microsoft\POSReady` | 不存在 |
| `HKLM\wSOFTWARE\Microsoft\Windows NT\CurrentVersion\EditionID` | `Ultimate` |

`COMPONENTS` 內的假元件：

```text
HKLM\wCOMPONENTS\DerivedData\Components\amd64_microsoft-windows-s..edsecurityupdatesai_31bf3856ad364e35_6.3.9603.30600_none_6022b34506a8b67a
  S256H = 423FEE4BEB5BCA64D89C7BCF0A69F494288B9A2D947C76A99C369A378B79D411
```

最後卸載 ISO：

```powershell
Dismount-DiskImage -ImagePath C:\Work\out.iso
```

## 13. 清理

確認沒有 `Wim-Integration.cmd`、`wimlib`、`dism` 殘留程序，且 `HKLM\wSOFTWARE`、`HKLM\wCOMPONENTS` 未載入，再刪除工作目錄：

```bat
rmdir /S /Q C:\Work
```

只保留最終 ISO 與原始 ISO。

## 14. 完成檢查表

| 檢查 | 通過條件 |
|---|---|
| 原版腳本 | 兩個 SHA-256 與第 2 節一致 |
| install.wim | `[1] Integrate All` 完成，含 winre 與 .NET 4 |
| boot.wim | `[2]` 完成，index 1/2 與 2/2 都有 manifest |
| WU ESU Patcher | `sle.dll`=`sleS64.dll`、`kerneles.dll`=`kernelesS64.dll`、`EXT.tag` 存在 |
| TaskCache | Tree、Tasks、Boot 三處都存在 |
| optimize | 兩個 WIM 都成功，Image Count 不變 |
| ISO | `-u2 -udfver102`、BIOS+UEFI 兩個 El Torito entry |
| 內容 | ISO 內外 WIM SHA-256 成對相同 |
| winre | 內含 `6.3.9603.30600` manifest |

## 附錄 A：SYSTEM 主控台注入器

存成 `C:\Work\coninject.ps1`。此腳本只負責讀畫面與送按鍵，不修改 BypassESU 任何檔案。

```powershell
param(
  [Parameter(Mandatory=$true)][int]$TargetPid,
  [string]$Keys = "",
  [switch]$Read,
  [switch]$Enter,
  [string]$OutFile = "C:\Work\read1.txt"
)

$code = @"
using System;
using System.Runtime.InteropServices;

public class ConIO {
    [DllImport("kernel32.dll", SetLastError=true)] public static extern bool FreeConsole();
    [DllImport("kernel32.dll", SetLastError=true)] public static extern bool AttachConsole(uint dwProcessId);
    [DllImport("kernel32.dll", SetLastError=true, CharSet=CharSet.Unicode)]
    public static extern IntPtr CreateFileW(string lpFileName, uint dwDesiredAccess, uint dwShareMode,
        IntPtr lpSecurityAttributes, uint dwCreationDisposition, uint dwFlagsAndAttributes, IntPtr hTemplateFile);
    [DllImport("kernel32.dll", SetLastError=true, CharSet=CharSet.Unicode)]
    public static extern bool WriteConsoleInputW(IntPtr hConsoleInput, INPUT_RECORD[] lpBuffer,
        uint nLength, out uint lpNumberOfEventsWritten);
    [DllImport("kernel32.dll", SetLastError=true, CharSet=CharSet.Unicode)]
    public static extern bool ReadConsoleOutputCharacterW(IntPtr hConsoleOutput, [Out] char[] lpCharacter,
        uint nLength, COORD dwReadCoord, out uint lpNumberOfCharsRead);
    [DllImport("kernel32.dll", SetLastError=true)]
    public static extern bool GetConsoleScreenBufferInfo(IntPtr hConsoleOutput, out CONSOLE_SCREEN_BUFFER_INFO lpConsoleScreenBufferInfo);
    [DllImport("user32.dll", CharSet=CharSet.Unicode)] public static extern short VkKeyScanW(char ch);
    [DllImport("user32.dll")] public static extern uint MapVirtualKeyW(uint uCode, uint uMapType);

    [StructLayout(LayoutKind.Sequential)] public struct COORD { public short X; public short Y; }
    [StructLayout(LayoutKind.Sequential)] public struct SMALL_RECT { public short Left; public short Top; public short Right; public short Bottom; }
    [StructLayout(LayoutKind.Sequential)] public struct CONSOLE_SCREEN_BUFFER_INFO {
        public COORD dwSize; public COORD dwCursorPosition; public ushort wAttributes;
        public SMALL_RECT srWindow; public COORD dwMaximumWindowSize;
    }
    [StructLayout(LayoutKind.Sequential, CharSet=CharSet.Unicode)]
    public struct KEY_EVENT_RECORD {
        public int bKeyDown;
        public ushort wRepeatCount;
        public ushort wVirtualKeyCode;
        public ushort wVirtualScanCode;
        public char UnicodeChar;
        public uint dwControlKeyState;
    }
    [StructLayout(LayoutKind.Explicit, CharSet=CharSet.Unicode)]
    public struct INPUT_RECORD {
        [FieldOffset(0)] public ushort EventType;
        [FieldOffset(4)] public KEY_EVENT_RECORD KeyEvent;
    }

    public const uint GENERIC_READ = 0x80000000;
    public const uint GENERIC_WRITE = 0x40000000;
    public const uint FILE_SHARE_READ = 1;
    public const uint FILE_SHARE_WRITE = 2;
    public const uint OPEN_EXISTING = 3;
    public const ushort KEY_EVENT = 1;

    public static void SendKeys(int pid, string keys, out string err) {
        err = "";
        FreeConsole();
        if (!AttachConsole((uint)pid)) { err = "AttachConsole failed: " + Marshal.GetLastWin32Error(); return; }
        IntPtr hIn = CreateFileW("CONIN$", GENERIC_READ | GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE,
            IntPtr.Zero, OPEN_EXISTING, 0, IntPtr.Zero);
        if (hIn == (IntPtr)(-1)) { err = "CONIN$ open failed: " + Marshal.GetLastWin32Error(); FreeConsole(); return; }
        var list = new System.Collections.Generic.List<INPUT_RECORD>();
        foreach (char c in keys) {
            ushort vk = 0; ushort sc = 0;
            if (c == '\r' || c == '\n') { vk = 0x0D; sc = 0x1C; }
            else {
                short v = VkKeyScanW(c);
                vk = (ushort)(v & 0xFF);
                sc = (ushort)MapVirtualKeyW(vk, 0);
            }
            var kd = new KEY_EVENT_RECORD { bKeyDown = 1, wRepeatCount = 1, wVirtualKeyCode = vk, wVirtualScanCode = sc, UnicodeChar = c, dwControlKeyState = 0 };
            var ku = new KEY_EVENT_RECORD { bKeyDown = 0, wRepeatCount = 1, wVirtualKeyCode = vk, wVirtualScanCode = sc, UnicodeChar = c, dwControlKeyState = 0 };
            list.Add(new INPUT_RECORD { EventType = KEY_EVENT, KeyEvent = kd });
            list.Add(new INPUT_RECORD { EventType = KEY_EVENT, KeyEvent = ku });
        }
        uint written;
        bool ok = WriteConsoleInputW(hIn, list.ToArray(), (uint)list.Count, out written);
        if (!ok) err = "WriteConsoleInput failed: " + Marshal.GetLastWin32Error();
        FreeConsole();
    }

    public static string ReadScreen(int pid, out string err) {
        err = "";
        FreeConsole();
        if (!AttachConsole((uint)pid)) { err = "AttachConsole failed: " + Marshal.GetLastWin32Error(); return ""; }
        IntPtr hOut = CreateFileW("CONOUT$", GENERIC_READ | GENERIC_WRITE, FILE_SHARE_READ | FILE_SHARE_WRITE,
            IntPtr.Zero, OPEN_EXISTING, 0, IntPtr.Zero);
        if (hOut == (IntPtr)(-1)) { err = "CONOUT$ open failed: " + Marshal.GetLastWin32Error(); FreeConsole(); return ""; }
        CONSOLE_SCREEN_BUFFER_INFO info;
        if (!GetConsoleScreenBufferInfo(hOut, out info)) { err = "GetConsoleScreenBufferInfo failed: " + Marshal.GetLastWin32Error(); FreeConsole(); return ""; }
        int width = info.dwSize.X;
        int top = info.srWindow.Top;
        int bottom = info.srWindow.Bottom;
        var sb = new System.Text.StringBuilder();
        for (int y = top; y <= bottom; y++) {
            var buf = new char[width];
            uint read;
            if (ReadConsoleOutputCharacterW(hOut, buf, (uint)width, new COORD { X = 0, Y = (short)y }, out read)) {
                sb.Append(new string(buf, 0, (int)read).TrimEnd());
                sb.Append("\n");
            }
        }
        FreeConsole();
        return sb.ToString();
    }
}
"@

Add-Type -TypeDefinition $code -Language CSharp

if ($Enter) { $Keys = $Keys + [char]13 }
if ($Keys -ne "") {
    $err = ""
    [ConIO]::SendKeys($TargetPid, $Keys, [ref]$err)
    if ($err -ne "") { Write-Error $err; exit 1 }
}
if ($Read) {
    $err = ""
    $text = [ConIO]::ReadScreen($TargetPid, [ref]$err)
    if ($err -ne "") { Write-Error $err; exit 1 }
    [System.IO.File]::WriteAllText($OutFile, $text, (New-Object System.Text.UTF8Encoding($false)))
}
```

此版本只讀取目前可見視窗（`srWindow.Top` 到 `srWindow.Bottom`），避免把主控台捲動緩衝區的舊輸出誤判成目前畫面。

## 附錄 B：El Torito 檢查腳本

存成 `C:\Work\check_elto.py`：

```python
import struct, sys

path = sys.argv[1]
f = open(path, "rb")
f.seek(16 * 2048)
found = False
for _ in range(32):
    d = f.read(2048)
    if len(d) < 2048:
        break
    if d[1:6] != b"CD001":
        continue
    if d[0] == 0 and b"EL TORITO" in d[7:39]:
        lba = struct.unpack("<I", d[0x47:0x4B])[0]
        print("boot_catalog_lba=%d" % lba)
        f.seek(lba * 2048)
        cat = f.read(2048)
        words = struct.unpack("<16H", cat[0:32])
        print("validation: id=%02x platform=%02x checksum_zero=%s end=%s" % (
            cat[0], cat[1], (sum(words) & 0xFFFF) == 0, cat[30:32].hex()))
        off = 32
        n = 0
        while off + 32 <= len(cat) and n < 8:
            e = cat[off:off+32]
            if e[0] in (0x90, 0x91):
                print("header: type=%02x platform=%02x entries=%d" % (
                    e[0], e[1], struct.unpack("<H", e[2:4])[0]))
                off += 32
                continue
            if e == b"\x00" * 32:
                break
            media = e[1]
            load = struct.unpack("<H", e[2:4])[0]
            syst = e[4]
            count = struct.unpack("<H", e[6:8])[0]
            rba = struct.unpack("<I", e[8:12])[0]
            print("entry%d: boot=%02x media=%02x load=0x%04x sys=%02x sectors=%d rba=%d" % (
                n, e[0], media, load, syst, count, rba))
            f.seek(rba * 2048)
            head = f.read(16)
            print("  head=%s ascii=%r" % (head.hex(), head[:8]))
            n += 1
            off += 32
        found = True
        break
f.close()
if not found:
    raise SystemExit("no El Torito boot record found")
```

## 附錄 C：已知限制與判讀

1. **KB4575903 與 KB5016892**：BypassESU readme 將這兩支列為 Server 2008 R2 類別的 ESU 授權前置套件。SiMPLiXED 映像的 CBS 套件清單沒有它們，但映像本體已含 2026-01 的最終 ESU 更新。若之後要讓 Windows Update 以該類別重新掃描，需另外整合這兩支 MSU。原版 BypassESU 流程不會自動加。
2. **EditionID 變更**：離線映像維持 `Ultimate`。首次開機時，`Patch WU ESU` 排程會把 `EditionID` 改成 `ServerEnterprise`，並把 `wuauserv` 的 `ServiceDll` 指向 `wuaueng3.dll`。這是類別 [1] 的設計，不是損壞。
3. **首次開機排程**：`Patch WU ESU` 是 BootTrigger、以 SYSTEM 執行。若 WU 服務在排程前已啟動，PatchWU.cmd 會先停止 BITS、TrustedInstaller、wuauserv，再替換檔案。
4. **boot.wim**：兩個 index 都是 WinPE 基礎映像，套用 ESU Suppressor 不會讓 WinPE 取得 Windows Update 功能，目的只是讓 Setup 與 WinPE 環境與安裝映像的 ESU 狀態一致。WU ESU Patcher 不進 boot.wim。
5. **optimize 是額外步驟**：嚴格的 vendor 流程只做到 WIM 整合與 ISO 打包。optimize 不改變映像內容，只回收未引用資料；若要求逐字照 readme，可省略第 10 節，但 ISO 會多出數百 MB。
6. **不要 `-u1`**：來源 ISO 是 UDF 1.02 的 UDF-only 映像。`oscdimg -u1` 會產生 UDF 與 ISO 9660 bridge，結構與來源不同；`-u2 -udfver102` 才對應。
7. **單一 WIM 資料夾**：`Wim-Integration.cmd` 只在資料夾恰好一個 `.wim` 時自動選取。若把 install.wim 與 boot.wim 放同一夾，會改成手動輸入路徑，容易選錯。
8. **主控台殘留**：讀取注入器輸出時，若看到舊的 `Done.` 或舊選單，先確認 PID 的命令列仍是目前 stage；本 SOP 的注入器只讀可見視窗，已避免大部分捲動緩衝區誤判。
