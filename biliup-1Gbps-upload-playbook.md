# biliup 上傳速度、線路與多線程調校筆記

> 範圍：上傳吞吐。`--line` 怎麼選、`--limit` 怎麼調、連線數怎麼看、速率怎麼量。
> 原則：以下數值都是量測結果，不是固定常數。換網路、換時段、換帳號都重新量。

## 1. 三個核心事實

1. `--line` 決定上傳走的 CDN 端點。biliup 自動選線時看的是探測延遲 `cost`，不是吞吐。延遲最低的線路可能最慢。
2. `--limit` 決定同一個檔案同時上傳幾個分片。預設 3 條連線；`0` 會當成 1。
3. 總吞吐大約等於「單連線吞吐 × 有效連線數」，直到下列任一項先飽和：ISP 上行、Wi-Fi、CDN、帳號限流。

biliup 用的是非同步任務，不是 CPU 執行緒。這裡的「多線程」指的是同時上傳的分片數量，不是處理器核心數。

## 2. 可調參數

```bash
biliup -u "$COOKIE" upload "$FILE" \
  --line "$LINE" \
  --limit "$LIMIT" \
  [其他投稿參數]
```

| 參數 | 作用 | 預設 | 調法 |
|---|---|---|---|
| `--line` | 指定 CDN 線路 | 自動探測 | 先量基準，再一次換一條比較 |
| `--limit` | 單檔同時上傳分片數 | 3 | 3 → 8 → 16 → 32，逐步加 |
| `-p, --proxy` | 走代理 | 無 | 只有在代理不繞路時才可能變快；先量 |

可選線路名稱：

```text
bldsa  cnbldsa  andsa  atdsa  bda2  cnbd  anbd  atbd
tx     cntx     antx   attx   txa   alia  estx  akbd
```

不要背哪條最快。線路表現會隨地區、ISP、時段、CDN 負載變動。

## 3. 量測方法

### 3.1 三個數字

| 數字 | 來源 | 用途 |
|---|---|---|
| 程式累計讀取 `ReadTransferCount` | `Win32_Process` | 算已傳量與進度 |
| 網卡累計發送 `SentBytes` | `Get-NetAdapterStatistics` | 算真實上行吞吐 |
| 已建立連線數 | `Get-NetTCPConnection` | 確認 `--limit` 是否真的開滿 |

程式讀取會有緩衝，可能高於網卡發送。判斷速度一律以網卡發送為準。

### 3.2 10 秒取樣腳本

把 `$Adapter` 換成使用中的介面名稱，例如 `Wi-Fi` 或 `Ethernet`。

```powershell
param(
  [int]$Seconds = 10,
  [string]$Adapter = 'Wi-Fi'
)

$a  = Get-CimInstance Win32_Process -Filter "Name='biliup.exe'"
$n1 = (Get-NetAdapterStatistics | Where-Object Name -eq $Adapter).SentBytes

Start-Sleep -Seconds $Seconds

$b  = Get-CimInstance Win32_Process -Filter "Name='biliup.exe'"
$n2 = (Get-NetAdapterStatistics | Where-Object Name -eq $Adapter).SentBytes
$nicMiB = ($n2 - $n1) / $Seconds / 1MB

foreach ($p in $b) {
  $old = ($a | Where-Object ProcessId -eq $p.ProcessId).ReadTransferCount
  $readMiB = ($p.ReadTransferCount - $old) / $Seconds / 1MB
  "{0}: read {1:N2} MiB/s, total {2:N2} GiB" -f `
    $p.ProcessId, $readMiB, ($p.ReadTransferCount / 1GB)
}

"NIC: {0:N2} MiB/s ({1:N0} Mbps)" -f $nicMiB, ($nicMiB * 8.388608)
```

### 3.3 連線數

```powershell
$procId = (Get-Process biliup).Id
(Get-NetTCPConnection -OwningProcess $procId -ErrorAction SilentlyContinue |
  Where-Object State -eq 'Established').Count
```

多個 biliup 行程時，逐一查：

```powershell
Get-Process biliup | ForEach-Object {
  $id = $_.Id
  $n = (Get-NetTCPConnection -OwningProcess $id -ErrorAction SilentlyContinue |
    Where-Object State -eq 'Established').Count
  "PID $id connections=$n"
}
```

### 3.4 單連線吞吐

```text
per_connection_Mbps = NIC_Mbps / established_connections
```

這個數字比總吞吐更能看出瓶頸：

- 每條都在 40 到 60 Mbps：很像 CDN 的單連線限速，先加 `--limit`。
- 每條差異很大：某些連線被丟包或線路不穩，換線。
- 每條都很低，且連線數開不滿：伺服器或線路在卡，不是併發不足。

### 3.5 本地鏈路先排除

```powershell
Get-NetAdapter | Where-Object Status -eq 'Up' |
  Select-Object Name, LinkSpeed, InterfaceDescription

netsh wlan show interfaces
```

看 `LinkSpeed`、`Receive rate`、`Transmit rate`、`Signal`。無線顯示 2400 Mbps 不代表實際能跑 2400 Mbps，仍以網卡 `SentBytes` 為準。有線可以測時，先用有線排除 Wi-Fi 因素。

## 4. 判讀與決策

| 現象 | 判斷 | 動作 |
|---|---|---|
| 網卡吞吐接近方案上限 | 已飽和 | 停止加參數 |
| 網卡低，連線數等於 `--limit`，單連線約 50 Mbps | 單連線限速 | `--limit` 加倍再量 |
| 網卡低，連線數等於 `--limit`，單連線差異大 | 線路不穩 | 換 `--line` |
| 網卡低，連線數小於 `--limit` | 分片補充不及或伺服器卡 | 先看 HTTP 錯誤，再換線 |
| 出現 601 或「上傳過快」 | 帳號限流 | 降 `--limit`，退避後再試 |
| 加了 `--limit` 反而變慢 | 連線競爭或限流 | 退回上一階 |

調參順序：

1. 固定 `--line`，用預設 `--limit 3` 跑 60 到 120 秒，記網卡吞吐與連線數。
2. `--limit` 依序試 8、16、32。每次只改這一個變數，跑 60 到 120 秒。
3. 找到吞吐平台期就停。平台期可能是 ISP、CDN 或帳號上限。
4. 固定最佳的 `--limit`，再逐條換 `--line`。每次只改線路。
5. 把「線路、limit、網卡吞吐、單連線吞吐、錯誤」記成一列，之後直接查表。

更快的做法：先用一個可丟棄的小檔跑 60 到 90 秒，量完就停。不要在正式大檔上做線路掃描。停止上傳會丟掉該檔進度，biliup 的斷點只記已完成的檔案，不記單檔內的分片。

## 5. 本次環境實測

| 項目 | 數值 |
|---|---|
| 網路 | Wi-Fi 6E，PHY 2401.5 Mbps，訊號 96% |
| `txa` / `--limit 3` | 約 19 MB/s（152 Mbps），3 條連線，每條約 50 Mbps |
| `alia` / `--limit 16` | 約 90 到 110 MB/s（766 到 846 Mbps），16 條連線 |
| `bda2` / `--limit 16` | `pre_upload` 卡住 2 分鐘，沒有進入傳輸 |
| 自動選線 | 選了 `txa`（cost 1214）而不是 `alia`（cost 3794） |
| 網卡發送 | 與 biliup 讀取大致相符，代表本地鏈路不是瓶頸 |

結論：這次的瓶頸是 `txa` 的單連線吞吐，加上 `--limit 3` 只開三條連線。換到 `alia` 並把 `--limit` 拉到 16，吞吐才接近 1 Gbps 上行。

這些數字只代表當下的 CDN 與網路狀況。`alia` 不是永遠最快，`txa` 也不是永遠最慢。

## 6. 多個上傳同時跑

- 兩個 biliup 行程會共用同一條 ISP 上行，總吞吐不會相加。
- 不同 `--line` 可能走不同 CDN，但出口還是同一條網路。
- 如果一個行程已經接近上行上限，再開第二個只會互搶，兩邊都變慢。
- 順序傳通常等於並行傳的總時間，還少一個限流與鎖競爭的風險。
- 只有在單一行程連線數受限、且網卡还有明顯餘量時，第二個行程才可能把餘量吃滿。先用 10 秒取樣驗證，再決定。

## 7. 常見誤區

| 誤區 | 事實 |
|---|---|
| 自動選線會挑最快 | 它挑的是延遲最低，不是吞吐最高 |
| `--limit` 越大越快 | 超過線路或 CDN 上限會出現 601 或更慢 |
| 網卡顯示 2.4 Gbps 就能跑 2.4 Gbps | 那是 PHY 速率，實際看 `SentBytes` |
| 程式讀取速率就是上傳速率 | 讀取有緩衝，會高於實際發送 |
| 重啟換線不會損失 | 單檔沒有分片級斷點，重啟等於從 0 開始 |
| 兩個上傳一起跑會變兩倍快 | 共用同一條上行，總量不變 |

## 8. 快速檢查清單

1. `biliup -V` 確認版本。
2. `Get-NetAdapter` 與 `netsh wlan show interfaces` 確認本地鏈路。
3. 跑 60 到 120 秒基準，記網卡吞吐與連線數。
4. 算單連線吞吐。
5. 先調 `--limit`，再換 `--line`。
6. 出現 601 就退避，出現平台期就停。
7. 把結果寫成一列：線路、limit、NIC Mbps、單連線 Mbps、錯誤。
