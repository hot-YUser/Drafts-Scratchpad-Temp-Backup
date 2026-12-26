# OMOFUN 與 Lanerc（omoo.app / v.lanerc.app）完整調查報告

> 調查期間：2026-12-22～26（Telegram 紀錄回溯至 2024-12-29）
> 起始問題：`https://www.omoo.app`（現 OMOFUN）與 `https://v.lanerc.app`（Lanerc）是什麼關係？如果只能挑一家長期穩定使用，選哪家？
> 後續問題：兩邊的彈幕是自有平台累積，還是同步自其他平台？如何分辨？

## 結論摘要

1. **關係：同祖而異營。** 兩者都是原 Omofun（O站）結束後分裂出的繼承者，由不同團隊營運、互稱同行（Lanerc 方甚至稱對方盜版在 DDoS），帳號與數據不互通。「原站長被抓、技術組賣數據」等細節屬 omoo 方單方指控；Lanerc 官方群內從不自稱原站長，只強調「我們不是 omo」。
2. **選用：以彈幕互動為最優先 → 選 Lanerc。** OMOFUN 自家伺服器全量數據顯示其互動極稀疏（EP1 彈幕中位數 1、42.2% 作品 EP1 零彈幕、最新集彈幕中位數 0）；Lanerc 同類型作品的 barrage 回應規模大一個數量級。若改以老番完整度為首要，OMOFUN 已驗證 6,705 部（含 2000 年前 907 部），會是另一種選法。
3. **彈幕來源：OMOFUN 確定原生自有**（ID 與建立時間全序單調、時間落在平台存活期內、無匯入叢集）；**Lanerc 無法確證**（回應 AES-ECB 加密、金鑰尚未提取），早期目錄 EP1 barrage 回應高達 2.2MB 與其年輕平台的自然累積速度不相稱，傾向可能有外部種子，但無解密證據不定論。

---

## 1. 關係調查（Telegram 雙邊紀錄）

### 1.1 資料範圍（皆 backfill 至底 closed=1）

| 群組 | Username | 訊息數 | 時間範圍 |
|---|---|---|---|
| O站家族📣（omoo 方） | `@acg2day` | 168,026 | 2024-12-29～2026-12-22 |
| Lanerc 主群 | `@omofun1212` | 816,323 | 2025-04-19～2026-12-22 |
| Lanerc Group | `@lanerc233` | 3,706 | 2026-11-21～12-22 |
| Lanerc 官方頻道 | `@lanerc_official` | 8（DB） | 公告亦以連結頻道身份出現在主群 |

### 1.2 兩站本身

| 項目 | `www.omoo.app` | `v.lanerc.app` |
|---|---|---|
| 品牌/版本 | OMOFUN Android v1.1.79（2026-12-19）、iOS v1.1.77、Windows v2.0.5、TV v1.1.0 | Lanerc v1.0.8 |
| 網頁版 | `omoo.tv`；`www.omoo.app` 301 至 `www.omoo.me` | 下載發布頁鏡像（`v.`/`tv.`/`lanerc.app` 同頁同 ETag） |
| 下載來源 | 藍奏雲 `omofuns.lanzouv.com` | `etoote.com` APK、騰訊雲 IPA |
| DNS | CNAME `dada.nonokp.com`（172.247.167.x） | CNAME `hkg-pre.edge-cluster-hk-pre.com`（23.147.164.x） |

### 1.3 雙方關鍵說法

**OMOFUN 方（@acg2day）**

- 2025-01-01 Kimi 原文要點：原 Omofun 是多成員組織，「站長被抓了就散了」；技術組拿部分數據賣給動漫共和國套現後把共和國踢走、另組 Lanerc；數據組另組現 omoo；「都不是原來真正的 omofun」。
- 管理員 2025-04-12：「大哥被抓了」「小弟們分開了」「都覺得自己是正主」，並稱 Lanerc 有舊域名權限。
- 對 Lanerc 的定性：「沒關係」（2025-11-24）、「同行」（2026-09-06）、「不深究就是同行」；「彈窗模式是模仿我們的，來徵求過意見」（2026-06-20）。
- 自承缺口：「我們這裡沒有以前的數據」（2025-08-22）、「之前的 O 站是沒了」「不是之前的 O 站」（2025-08-27）、「lanerc 有原來的數據」（2025-08-31）、「老 o 的域名在他手裡」（2025-12-01）。

**Lanerc 方（@omofun1212 + 官方頻道 + 官網 FAQ）**

- 管理方定性：「我們不是 omofun」（2025-05-22）、「這不是 omo 我們是 Lan」（2025-08-24）、「這裡不是 omofun 官群」（2025-08-31）、「牢o早似了」（2025-06-27/07-05）。「原站長」一詞在 81 萬則中僅出現 2 次，皆為用戶玩笑。
- 舊贊助承接變遷：2025-04-20/21 承諾「等開通通道、用以前帳號密碼補贊助身份」→ 2025-05-14/24 限定「帳號不能恢復，只能恢復贊助身份」、「沒法直接繼承應用數據」→ 2025-07-01 起 nmBot FAQ 第一次貼出完整承諾文字（共 126 則）→ 2025-10-17/22 改口「不補了 / no」。群內解釋為「站長說 O 站的錢沒到他手上」（2025-07-28）。
- 對競爭者：「那個盜版 omofun 還在 ddos 呢」（2025-05-18，官方頻道連結訊息）。

**收斂與分歧**：雙方一致承認原 O 站已結束、其後分裂為共和國／Lanerc／現 omoo 三家並立（Lanerc 群友 2025-05-22：「去年年尾突然出現的三家都說是 omo 繼承，三分天下」）。數據/域名碎片在 Lanerc 手裡（omoo 方親口承認、Lanerc 能以舊帳密核對贊助身份），品牌/社群連續性在 omoo 手裡（@acg2day 群、omoo.app 發布頁）。

**未能驗證**：「站長被抓」「賣數據套現」僅見 omoo 方說法；「原站長開的 Lanerc」主要見於官網/第三方宣傳，Lanerc 群內管理方未如此自述（群友更稱現任負責人「不是牢o站長」），屬行銷用語，證據力弱。

---

## 2. 兩份 APK 身分

| 項目 | OMOFUN | Lanerc |
|---|---|---|
| 檔名（使用者提供） | `omofun_v1.1.79.apk` | `YWQtYXBwOmFkX2RzcF9hcHA6NTYxOTIzMzQzOTpNRVJDSEFOVDpbQkAyZjc1Mjg0ZDoyMjUzNTM1MjMyOTQzOQ==.apk`（Base64 廣告標籤名） |
| 大小 | 135,301,444 B | 105,357,759 B |
| SHA-256 | `64E524A409EC7CFE981999ABE4FF7BFD6F7ECBEC98E8DC5E0C0F996A9765A7B5` | `4368DE63AE2003138DBE63B673422A3B3A5414AB652FFB1FEB3424964F88BCFD` |
| package / 版本 | `com.omofuns.com` / 1.1.79 (36) | `com.clggjv.xcjfmd.ffo`（隨機包名）/ 1.0.8 (32) |
| 簽名 | v2/v3（無 META-INF 簽名檔） | `META-INF/LANERCX3.*` |
| 框架 | Flutter（`libapp.so` Dart 包名 `dm233`）+ 原生殼（MainActivity `com.future.anime`）、Anime4K shaders、libgrpc-proxy-lib | Flutter（`assets/flutter_assets`、單 dex）、mpv/media_kit、Isar、`assets/libjgccxf*.so`（JGuard）、`libjgdtc.so` |
| 廠商痕跡 | 廣告：Pangle(GroMore)、GDT(騰訊)、Sigmob、Unity Ads；liteav(騰訊雲播放器 license) | 廣告：Pangle、Sigmob、百度（`bdxadsdk.jar`）；開發路徑洩漏 `/Users/himerico/flutter/lanerc_app/` |
| 本地儲存 | `files/dm233/`、GetStorage（shared_prefs）、libCachedImageData.db | Isar（`default.isar` 僅 History/Downloads schema）、`files/.jglogs` |

裝置：Pixel 8a（Android 17，KernelSU root，SELinux 可切換 permissive 供 Frida 注入）。兩 APK 均以 `adb install -r -g` 實裝驗證可啟動。

---

## 3. OMOFUN 技術架構（已打通，可程式化存取）

### 3.1 流量路徑

```
Flutter (Dart gRPC, user-agent: dart-grpc/2.0.0)
  └─ 明文 HTTP/2 (h2c) → 127.0.0.1:<動態埠> 本地 native proxy（同程序）
       └─ TLS（無 SNI、釘選自簽憑證 assets/cert/server.crt+key.cert）
            → trans.gavhscnmj.cc:9091（222.186.43.178 / 180.97.220.145 雙 A）
                 └─ 上游 gRPC 伺服器（ContentService 等，見 3.3）
封面圖：images2.omodata.top (Cloudflare)；播放授權：license.vod2.myqcloud.com
```

- 本地代理埠每次程序啟動隨機（實測 39813→38889→38301），靠 `ss -tlnp` 定位。
- `adb forward tcp:<pc>:tcp:<device>` 後，PC 端以明文 HTTP/2 直呼代理即可繞過上游 TLS，是後續所有統計的存取方式。代理會拒絕格式錯誤的 legacy/new-mode 標頭（logcat `dm233-native-grpc` 顯示 `failure=protocol downstream_status=3`）。
- logcat 同時輸出每個 RPC 的 method 名與上下行位元組（tag `dm233-native-grpc`），是方法盤點的另一來源。

### 3.2 標頭慣例（實測）

- New-mode（ListVods、Bootstrap 等）：`x-dm233-proxy-request-id: <uuid>`、`x-dm233-proxy-idempotency: idempotent`、`x-dm233-proxy-priority: critical|normal`、`attempt/replayable`。
- Legacy-mode（Detail/Comments/Bullets/Search 等）：`x-dm233-proxy-request-id: legacy-hpb`+7 字元+`-`+1 字元（格式錯誤會被代理以 protocol 拒絕）、`grpc-timeout: 18000m`、無 proxy-* 標頭。
- 共用：`x-dm233-local-token`（64-hex，隨安裝/程序輪換；實測三段：`6f594236…` → `51e6fd85…` → `8e304a61…`）、`x-fingerprint`（裝置指紋，跨重裝穩定，實測 `0dab7fa2…546154`）、`x-device-id: DP21.261120.006`（機型 build id）、`x-a1 = "01010100000000"+hex(unix時間)`、`x-a2 = unix時間`（a1 後 4 bytes 即 a2 的十六進位）、`authorization: Bearer <guest JWT>`（JWT: uid 0、un "guest"、typ guest_access、exp 1813512601；遊客驗證題為「8+6=? 點選正確答案」圖形題）、`x-ci/x-ci-score:32/x-ci-level:elevated`（ClientIntegrityService 產生的完整性標頭，實測值不在 PC 複刻範圍內，但代理對多數 legacy 方法不強制驗證）。

### 3.3 RPC 清單（自 `libapp.so` 字串 + logcat 實測歸納）

主要七組：`content.v1.ContentService`（ListVods、GetVodDetail、SearchVods、ListRecommendedVods、ListCategoryHighlights、ListHotVods、ListRankingVods、GetWeekUpdate、ParseResource/ParseResourceV2、GetVodPlayUrl、GetVodViewerCount、BatchGetVodSummaries、EnterVod/LeaveVod）、`danmaku.v1.DanmakuService`（ListBullets、SendBullet、BlockedWords 系列）、`comment.v1.CommentService`（ListComments、ListReplies、CreateComment/Reply、GetCommentContext、UpdateReaction）、`vodcoin.v1.VodCoinService`（ListCoinSquare、GetVodCoinSummary、ListVodCoinContributors、CoinVod——投幣廣場）、`app.bootstrap.v1`（GetBootstrapConfig、ListAnnouncements、CheckAppVersion、GetPlaybackAdConfig）、`user.v1.UserService`（GuestLogin、GenerateGuestCaptcha、Login/Register/RefreshToken 等）、`community/watchparty/favorite/recharge/shop/signin/quiz/welfare/avatarstore/emote/feedback/report/notification/moderation/pulse/tracking` 等。

### 3.4 已知請求/回應格式（protobuf wire 自行解碼，欄位號即原文）

- **ListVods**：req `f1=1`、`f3=年份字串`（篩選，如 `"2022"`）、`f5=排序字串`（如 `"时间"`）、`f7=page_size`（伺服器上限 50）、`f8=cursor`（上一頁回應 f3 的 cursor，Base64 JSON `{"s":"vod_time","d":true,"v":"<時間戳>","id":<id>,"h":"<hmac>"}`）；resp `f2×N` Vod 摘要（f1 id、f2 名、f3 圖、f4 備註/集數、f5 標籤、f6 年份、f7 地區、f8 語言、f9 簡介、f11 評分 f32）、f3 cursor、f4=1。
- **SearchVods**（legacy）：`f1=關鍵詞` 即可（回傳全部相符，實測「弹珠汽水瓶」得 2 季）。
- **GetVodDetail**：req `f1=vid`；resp f1 Vod：f17=**評論總數**、f18 備註、f16×來源（f1 來源名、f2 集數包裹[f1 集內部id、f2 標籤、f3「第N集$url」MacCMS 播放串]）。
- **ListBullets**：req `f1=vid`、`f2=集標籤字串`、`f3=start_ms`、`f4=end_ms`、`f5=limit`（設 0 或 1000000 皆回全段）；resp `f1×N` 彈幕（f1 全域 ID、f2/f3 位置相關整數、f4 文字、f5 樣式{color,scroll}、f6 建立時間{秒,奈秒}）。單次 `[0, 21600000ms]` 可取回整集（已與 60 秒分段加總去重對照一致，如《四月》EP1 兩法皆 1,420）。
- **ListComments**：req `f1="vod"`、`f2=vid`、`f4=before_id 游標`（resp f2，下一頁傳入 f4）、`f5=20`、`f6=1`、`f7=3`、`f8=1`；《彈珠》全量 20+13 條（含回覆共 38，與 f17 一致）。
- **GetVodCoinSummary**：resp f2=投幣總額、f3=投幣人數。
- **GetWeekUpdate**：空請求即回傳 7 組（週一至週日標籤 + Vod 摘要列表），一次取得全週上架表。
- **ParseResourceV2**：回傳實際播放 URL（實測《彈珠》精品源為 `p3-tt.byteimg.com` 的今日頭條 CDN 檔案，帶 referer/UA 標頭需求）。

---

## 4. OMOFUN 全量統計（伺服器端枚舉，方法可重現）

方法：ListVods 以 f8 cursor 逐頁掃完整目錄（page_size=50）；逐部 GetVodDetail 取 f17 評論數與集數；逐部 ListBullets 大範圍取 EP1 與最新集彈幕（去重 ID）；無集號解析的電影類以標籤 `1` 補掃。6 個並行連線，增量落盤可續跑；兩輪重跑結果一致（6,704 → 6,705 部，新增 1 部）。

| 指標 | 結果 |
|---|---|
| 目錄總數 | **6,705**（2000 年前 907、2000 年代 1,336、2010 年代 2,573、2020 年後 1,888、未知年份 1）；地區：日本 6,578 為絕對大宗 |
| 完結標記 | remarks 含「完结」5,432 部（81.0%） |
| 評論總數/部 | 總和 173,997，均值 26.0，**中位數 3**，p90=54，21.4% 為 0（2020 年代中位數 13、2000 年前中位數 1） |
| EP1 彈幕/部 | 總和 331,327，均值 49.4，**中位數 1**，**42.2% 為 0**（2020 年代中位數 12、2010 年代 2、2000 年代與 2000 年前中位數 0） |
| 最新集彈幕/部 | 總和 205,974，**中位數 0**，53.1% 為 0 |
| 週更新 | GetWeekUpdate 一次回傳 63 部（12/26 快照；12/23 為 72 部），以最新集 URL 日期計近 7 天更新 72 部（兩定義相近） |
| 互動集中 | 熱門作評論可達 3,418（《火影忍者》）、EP1 彈幕最高 3,892，但長尾絕大多數接近零 |

分年代（中位數／總和，複算自 `omo_agg2.py` 同一批結果）：

| 年代 | 部數 | 評論中位數 | 評論總和 | EP1 彈幕中位數 | EP1 彈幕總和 |
|---|---|---|---|---|---|
| 2000 年前 | 907 | 1 | 5,016 | 0 | 4,957 |
| 2000 年代 | 1,336 | 2.0 | 16,039 | 0.0 | 20,910 |
| 2010 年代 | 2,573 | 4 | 43,732 | 2 | 109,286 |
| 2020 年後 | 1,888 | 13.0 | 109,209 | 12.0 | 196,174 |

解讀：互動幾乎只存在於 2020 年代作品與少數熱門作；2000 年前與 2000 年代的老番 EP1 彈幕中位數為 0。

---

## 5. Lanerc 技術架構（端點已定位、回應加密未解）

### 5.1 API 端點（由 Flutter TLS 明文層 hook 與實際流量確認）

基底：`https://api777.jngaoke.cn`（另有 `domains.lanerc.app`、`notice.lanerc.app`、`dohx.lanerc.moe` 等發布/DNS 端點）。

| 方法與路徑 | 用途 | 參數／備註 |
|---|---|---|
| `GET /app/home` | 首頁 | PC 直打免 sign 可取回 |
| `GET /app/v2/vod/{id}` | 作品詳情 | id 為 vid |
| `POST /app/v2/play` | 播放授權 | 回應為 protobuf 明文 |
| `GET /app/chat/barragev2?vid={vid}&vod={ep}` | 彈幕 | `vod` 為集號 |
| `GET /app/chat/comment?vid={vid}&page={n}` | 評論分頁 | 每頁條數未知（加密未解） |
| `GET /app/vod/filter?page=&class_id=20&vod_class=&year=&sort_by=` | 目錄篩選/分頁 | `sort_by=vod_score` 為按評分排序 |
| `GET /app/vod/search?keyword=` | 搜尋 | |
| `GET /app/config` | 配置 | 加密回應樣本 4,272 bytes |

- 請求帶有 `sign={timestamp}-{6 字母}-{md5}` 形式簽名（實測多組），但伺服器實際不驗 sign：PC 不帶 sign 直打 home / vod / barrage / comment / filter 皆回 HTTP 200。本調查所有 Lanerc 尺寸量測皆為 PC 直打伺服器取得，非 App UI 截圖。
- 回應外層為 JSON，`data` 欄位為 Base64URL（`-`/`_`）編碼的密文，`code` 實測為 `201`（成功）。
- `POST /app/v2/play` 的 protobuf 回應是明文，證明加密只加在資料內容層（TLS 之上另加一層應用加密），不是整體傳輸加密。

### 5.2 回應加密的性質

以 `barragev2?vid=6875&vod=1` 為樣本：

- 解碼後長 49,696 bytes = 3,106 個 16-byte 區塊，其中僅 2,279 個唯一區塊、182 個重複區塊最多重複 24 次。
- 同參數多次重抓內容完全一致（確定性）。

區塊重複 + 確定性強烈指向 AES-ECB（或等價的確定性區塊模式）。由於金鑰未取得（見 5.3），本報告只稱「高度疑似 AES-ECB」，不宣稱已證明模式與金鑰長度。

### 5.3 金鑰取得嘗試（全部為負面結果，列出以便後續不重走）

已排除、皆無命中：

- **原始窗口金鑰**：16/24/32-byte 窗口掃描，模式含 ECB、CBC 任意 IV 雙區塊驗證、CTR/GCM/ChaCha 前綴 nonce。掃描對象含 `libapp.so`、`classes.dex`、原生庫、heap2、heap3（Frida rw ranges 完整傾倒，1,866,136,832 bytes，含 Dart heap）、解密後 dex（6 個）、`libjgccxf_64.so` 記憶體映像。
- **字串衍生金鑰**：全部字串的 MD5/SHA256 衍生、hex 解碼候選、Base64 解碼候選。解密後 dex 的字串共 212,442 個，試了 431,429 個候選（原始長度合規者 + MD5 + SHA256），無命中。
- **DNS TXT 記錄**：`domains.lanerc.app`/`notice.lanerc.app`/`dohx.lanerc.moe` 的 TXT 值不是直接金鑰。
- **其他演算法/物件**：SM4 對應金鑰掃描、`Uint8List(116)` 物件抽取、`Uint32List(136)`/`Int32List(132)` key-schedule 反推。

原生層定位（`libjgccxf_64.so` 記憶體映像，3.4MB，檔案版 dynsym 為 0）：

- 常數表偏移：AES_SBOX `2915288`、SM4_SBOX `2887312`、ChaCha 常數 `2838240`、AES_RCON `2919640`。
- Capstone 全掃 859,136 條指令後，表參照點：ChaCha `0x185ab8`、SM4 `0x20ec4c` 等九處、AES_RCON `0x240164`/`0x2401e8`。
- 函式入口判定：AES setkey 內部函式在 `0x2400e4`（key 在 `x2`、bits 長度在 `w1`，比較 `0x20`/`0x17` 分派 256/192-bit 路徑）、AES wrapper 在 `0x2400cc`、SM4 setkey 在 `0x20eb8c`、ChaCha init 在 `0x185a84`。
- Frida hook 上述四入口並操作 App 全程（首頁、詳情、播放頁）：**全部沒有觸發**。結論：這些是 JGuard 自身解密用的函式，不是 Lanerc API 回應的解密器；Lanerc 的解密在 Dart 層完成，金鑰不在原生庫以可直接 hook 的 setkey 形式出現。

Flutter/Dart 層定位：

- `libflutter` 的 `SSL_write` 在 RVA `0x713d64`、`SSL_read` 在 `0x713558`（Frida 驗證位元組正確）；`ssl_reset_error_state`（RVA `0x712b68`）的呼叫者中，err 行 946 的 228B 函式為 SSL_write、err 行 925 的 2060B 函式為 SSL_read，二者共同唯一呼叫者 `FUN_00944ef4`（3820B）為 ProcessAllBuffers。SSL hook 能看到端點與參數，但回應體在 TLS 之下已是應用層密文，故不足以取得明文。
- Blutter 參照分析：code+data 參照共 6 個候選函式（`0x951d28`、`0x91bcbc`、`0x8dc908`、`0x82ffc0`、`0x633ecc`、`0x60bcac`），實測只有 `0x633ecc` 在詳情處理時觸發（回傳單集物件，含長加密字串欄位）；另有 8 個僅引用 code 的候選（`0x4c509c`、`0x662e90`、`0x6ce2b4`、`0x834db0`、`0x83e0e4`、`0x851dd8`、`0x8f9fa4`、`0x92a9fc`）。
- Hook `tvk`（`0x960628`，含 repository/Encrypter 的捕獲變數）與 `qgk`（`0x632b80`）：`qgk` 入口的手動 `_ImmutableList` 元素解碼失敗（存取違規／長度 0）；在 `qgk` 入口傾印呼叫端暫存器與 stack，發現 `x20` 有一個跨呼叫不變的 `_Uint8List`（95+ bytes）。對它試測：前段/後段 16/24/32 bytes 的 ECB、word-reversed 變體（偏移步進 4、Nk=4/6/8）、ChaCha（zero nonce 與前綴 nonce），全部不命中，故該物件不是金鑰或 key schedule。
- 工具鏈限制：Frida spawn 與 spawn gating 在此 Android 17 行不通（`unable to locate android.os.Process.setArgV0() slot`）；friTap agent 與 Blutter（capstone5）失敗/逾時；Ghidra 專案中 libapp 為 0 函式、Dump4 建立函式全失敗、Dump6 全區反組譯 0 指令，未能定位 Lanerc 回應解密器。

**狀態定性**：金鑰「尚未取得」，不是「不存在」。可能形態包括：執行期由伺服器配置衍生、拆分儲存、JGuard 保護後在 Dart 層短暫重組、或不以連續位元組形式存在於 heap。

---

## 6. Lanerc 可測量的伺服器事實（未解密尺度）

下列為 PC 直打伺服器、Base64URL 解碼後的回應長度（`vod=1`，EP1），2026-12-26 重測；42 個 vid 皆 HTTP 200、`code=201`。這是伺服器原始回應的確數，但換算成彈幕條數需要明文結構，本調查依「不推估」原則不換算。

| vid | 解碼後長度 (bytes) | vid | 解碼後長度 (bytes) |
|---|---|---|---|
| 1 | 2,200,048 | 20 | 137,456 |
| 2 | 2,480 | 21 | 114,304 |
| 3 | 21,424 | 22 | 5,584 |
| 4 | 74,160 | 23 | 2,160 |
| 5 | 8,112 | 24 | 48 |
| 6 | 83,488 | 25 | 1,424 |
| 7 | 53,616 | 26 | 65,520 |
| 8 | 3,136 | 27 | 43,440 |
| 9 | 58,256 | 28 | 35,648 |
| 10 | 406,752 | 29 | 80,960 |
| 11 | 12,288 | 30 | 79,104 |
| 12 | 200,176 | 100 | 139,632 |
| 13 | 60,736 | 500 | 100,672 |
| 14 | 111,328 | 1000 | 28,224 |
| 15 | 825,440 | 2000 | 816 |
| 16 | 33,264 | 3000 | 39,728 |
| 17 | 512 | 4000 | 48 |
| 18 | 36,272 | 5000 | 19,136 |
| 19 | 60,064 | 6000 | 48 |
| 6875 | 49,696 | 8000 / 10000 / 15000 | 各 48 |

要點：

- 早期 vid（1、15、10、12）的 EP1 barrage 回應高達 200KB～2.2MB；多數 1～30 號 vid 在 20～140KB。
- 48 bytes 是最小回應形狀（vid 24、4000、6000、8000、10000、15000），推測為零或近零彈幕時的固定外殼（內容未解密，此為形狀判斷）。
- 這 42 個 vid 是指定清單量測（連續小號 + 稀疏抽點），**不是隨機抽樣**，不得由它們推估 Lanerc 全目錄的彈幕分布或總數。

---

## 7. 彈幕來源：自有原生，還是同步他平台？

### 7.1 判別方法

彈幕物件同時帶全域流水號（ID）與建立時間（OMOFUN 為 protobuf f1/f6，Lanerc 明文尚未取得）。原生累積的預期特徵：

1. ID 隨建立時間嚴格單調遞增（同一條原生序列）；
2. 建立時間落在平台存活期之內，且跨作品按時間交錯；
3. 沒有「某一個匯入日大量生成」的叢集；
4. 舊番的彈幕時間是使用者造訪平台後的時間，而不是原作播出年份。

外部同步通常會留下破綻：保留原始時間（早於平台存在）、或在匯入當日 ID/時間同時爆量、或攜帶來源平台特有的文字標記。

### 7.2 OMOFUN：確定為原生自有（API 全量取回驗證）

對 7 部代表作 EP1 以 `ListBullets` 大範圍一次取回全部彈幕（非抽樣），逐部檢驗（2026-12-26 重跑，結果與首跑一致）：

| 作品 EP1 | 條數 | ID 範圍 | 時間→ID 單調 | 建立時間分布（年:條數） | 含來源標記文字 |
|---|---|---|---|---|---|
| 《四月是你的谎言》(2014) | 1,420 | 1643～3925091 | 1419/1419 | 2024:29、2025:1105、2026:286 | 0 |
| 《海贼王》(1999) | 628 | 3674～3933591 | 627/627 | 2024:42、2025:522、2026:64 | 1（「bilibili干杯」，使用者留言內容） |
| 《鬼灭之刃》 | 975 | 9329～3951453 | 974/974 | 2024:12、2025:850、2026:113 | 4（皆「前方高能」類留言） |
| 《钢之炼金术师FA》 | 41 | 85643～3930780 | 40/40 | 2025:27、2026:14 | 0 |
| 《一拳超人第三季》 | 144 | 2766651～3817352 | 143/143 | 2025:123、2026:21 | 0 |
| 《JOJO飙马野郎》 | 617 | 2989699～3941235 | 616/616 | 2026:617 | 0 |
| 《弹珠汽水瓶里的千岁同学 Part2》 | 5 | 3785918～3868677 | 4/4 | 2026:5 | 0 |

- 每部都是時間→ID 完全單調（n−1/n−1），且跨作品 ID 按建立時間交錯，是同一條原生流水號。
- 最早樣本 ID 72,442 建立於 2024-12-29，與該群組後端啟用日（`@acg2day` 最早訊息 2024-12-29）吻合；2014 年的《四月》、1999 年的《海贼王》彈幕時間全在 2024 年之後，沒有早於平台的原始時間，也沒有單日灌入叢集（2025 年全年緩慢累積）。
- 內容是原生社群語境：《JOJO飙马野郎》617 條全在 2026 年（播出前數月即有「jo等了」預熱彈幕）、《钢之炼金术师》有「慕名而来」。提及 Bilibili 的各僅 0～4 條，是使用者留言本身，不是來源標記。
- 邊界：此驗證排除的是「平台層級同步/批次匯入」；個別使用者把他處文字複貼進來的情形，在任何平台都無法由伺服器欄位區分，不在本題範圍。

**結論：OMOFUN 的彈幕是自己平台養出來的原生累積，沒有同步自其他平台的證據。**

### 7.3 Lanerc：無法確證，間接證據指向早期目錄可能有外部種子

同一套檢驗需要明文的建立時間與 ID 欄位，Lanerc 回應加密且金鑰未取得（第 5.3 節），目前做不到。僅有的間接事實：

- Lanerc 主群公開紀錄始於 2025-04-19（`@omofun1212` backfill 起點），是一個年輕平台。
- 其早期 vid 的 EP1 barrage 原始回應高達 2.2MB（vid=1）、825KB（vid=15）、406KB（vid=10）。對照 OMOFUN 同量級熱門作 EP1 全集彈幕約 600～1,400 條的規模，若 Lanerc 的單條明文編碼與常見彈幕格式相近，這種體量與「上線未滿兩年由使用者自然累積」的速度不相稱，較像攜帶外部種子彈幕（例如承接原 O 站數據，或同步自其他平台）。
- 但這只是推論：未解密前無法排除替代解釋——例如 vid=1 的 EP1 回應包含大量樣式/特效元數據、單條記錄編碼較肥、或該集本身為長篇/合輯。跨平台直接比 bytes 亦受編碼格式差異影響（OMOFUN 為 protobuf、Lanerc 明文格式未知）。

**結論：Lanerc 的彈幕來源「尚未確證」。現有證據傾向早期目錄不是純原生累積，但需要金鑰解密後以 7.1 的方法驗時間/ID 才能定論，本報告不宣稱它已同步某個特定平台。**

---

## 8. 三標準比較與選用結論

| 標準 | OMOFUN（已驗證確數） | Lanerc（部分可測） | 判定 |
|---|---|---|---|
| 老番數量 | 目錄 6,705 部；2000 年前 907、2000 年代 1,336、2010 年代 2,573 部；完結標記 5,432 部 | 目錄總數未枚舉（filter 端點已知，但回應加密無法計數） | OMOFUN 在證據上勝出 |
| 新番更新速度 | GetWeekUpdate 一次回傳 63 部（2026-12-26 快照；12-23 為 72 部）；最新集 URL 日期 ≥2026-12-16 者 72 部、≥2026-01-01 者 242 部 | 未取得同口徑週更新確數；僅知當季作品集數進度與 OMOFUN 同步（皆至 11/12 集） | OMOFUN 有確數；Lanerc 為「未測得」，不是「較慢」 |
| 互動（彈幕優先） | 全量：EP1 彈幕中位數 1、42.2% 為 0；最新集彈幕中位數 0、53.1% 為 0；評論中位數 3 | EP1 barrage 回應：早期 vid 普遍 20KB～2.2MB（第 6 節）；社群訊息量 816,323 則 vs OMOFUN 群 168,026 則 | 以彈幕為先選 Lanerc |

**最終建議（依使用者權重：彈幕最重要）：選 Lanerc（`v.lanerc.app`）長期使用。**

理由：OMOFUN 的互動稀疏是結構性的（中位數而非少數冷門作的問題），而 Lanerc 的彈幕回應規模與其社群活躍度（81 萬則群訊息）指向明顯更厚的彈幕層。

證據強度聲明（重要）：

- OMOFUN 的三項指標全部是伺服器端全量確數；Lanerc 的老番總數、新番速度、逐部彈幕/評論確數**尚未取得**，上述 Lanerc 優勢建立在「原始回應體量 + 社群規模」這組間接證據上。若改以老番完整度為首要標準，答案翻轉為 OMOFUN。
- 穩定性（可用率/下線紀錄）未做系統性量測，不列入判定；兩邊 Telegram 群組持續營運至 2026-12-22，僅能說目前皆在線營運。

一句話總括：**以彈幕為先選 Lanerc；以老番庫存與可驗證的更新速度為先選 OMOFUN。彈幕來源方面，OMOFUN 是自養原生彈幕（已證），Lanerc 早期目錄疑似帶外部種子但未確證（待解密）。**

---

## 9. 方法、限制與可重現性

- **Telegram 調查**：以 username backfill（`@acg2day`、`@omofun1212` 有效；bare ID 與 `-100...` full ID 會誤報到底）循序回補至底（closed=1）。曾嘗試 `tg thread` 跳讀舊訊息，Lanerc 主群卡住逾 40 分鐘後放棄，改循序 backfill。
- **OMOFUN 全量掃描**：ListVods cursor 分頁（page_size=50，上限即伺服器上限）枚舉目錄 → 逐部 GetVodDetail（f17 評論數、集數）→ 逐部 ListBullets 大範圍取 EP1 與最新集（依 bullet id 去重）；電影類無集號解析者以標籤 `1` 補掃。6 並行連線、增量落盤可續跑；重跑兩輪結果一致（6,704 → 6,705 部，新增 1 部）。全部統計由伺服器欄位計算，不經 UI、不由小樣本推大。
- **暢通條件**：OMOFUN 本機 proxy 埠隨程序啟動變動（實測 39813→38889→38301），須以 `ss -tlnp` 重新定位並 `adb forward`；`x-dm233-local-token` 隨安裝/程序輪換（實測三段前綴 `6f594236…` → `51e6fd85…` → `8e304a61…`），須由 loopback 抓包重新取得標頭後才能呼叫。報告僅記錄前綴，不含完整 token/JWT 等憑證。
- **Lanerc 量測**：PC 直打 `api777.jngaoke.cn` 免 sign 端點；42 個 vid 為指定清單（非隨機抽樣），僅報告各 vid 的確切回應長度，不推估全目錄分布。
- **未解事項**：Lanerc 回應金鑰未取得（第 5.3 節負面結果清單），故 Lanerc 的目錄總數、逐部彈幕/評論數、彈幕建立時間分布皆未取得；不以體量換算條數。
- **裝置清理（調查結束時已驗證）**：SELinux 已恢復 `Enforcing`，frida-server 已停止（`pidof` 為空），WSL 殘留 keyscan 行程已結束。
- **交付範圍**：本報告只交付調查結論與技術紀錄；heap 傾倒、密文樣本、掃描腳本等過程產物留在調查環境（WSL/暫存目錄），不入 repo。

---

## 10. 後續取得 Lanerc 確數的最短路徑

1. 在詳情/彈幕處理後 hook Dart 解密函式的**回傳值**（明文 String/List），而非入口參數；從 `0x633ecc` 回傳的單集物件出發追其後繼處理函式。
2. 取得 repository/Encrypter 物件的欄位（經閉包 Context 槽位），直接讀取金鑰欄位——本次 `tvk` Context 傾印未成功解出欄位語意，需要對照 Blutter 的欄位偏移表逐槽解碼。
3. 以 binary 載入方式用 Ghidra 分析 `libjgccxf_64.so` 記憶體映像（ELF 頭已被 JGuard 抹除），找 AES_SBOX（映像偏移 2915288）的參照區塊函式本體並 hook。
4. 金鑰或明文樣本一旦取得：先以已知密文樣本（`barragev2?vid=6875&vod=1` 的 49,696 bytes、`GET /app/config` 的 4,272 bytes）驗證解密，再以 `filter` 分頁枚舉 Lanerc 全目錄、逐 vid 統計 barrage 條數與 comment 分頁總數，與 OMOFUN 同口徑彙總，最後以第 7.1 節方法檢驗 Lanerc 彈幕的建立時間/ID 序列，確定其來源。

---

## 附錄：關鍵識別資訊

- OMOFUN APK：`com.omofuns.com` 1.1.79 (36)，135,301,444 bytes，SHA-256 `64E524A409EC7CFE981999ABE4FF7BFD6F7ECBEC98E8DC5E0C0F996A9765A7B5`
- Lanerc APK：`com.clggjv.xcjfmd.ffo` 1.0.8 (32)，105,357,759 bytes，SHA-256 `4368DE63AE2003138DBE63B673422A3B3A5414AB652FFB1FEB3424964F88BCFD`
- OMOFUN 上游：`trans.gavhscnmj.cc:9091`；Lanerc API：`api777.jngaoke.cn`
- 調查裝置：Pixel 8a `43131JEKB12322`（Android 17、KernelSU root）
- 關係調查原始報告（雙邊說法、逐條引文）：同 repo `OMOFUN分裂雙邊調查報告：omoo.app與v.lanerc.app關係.md`
