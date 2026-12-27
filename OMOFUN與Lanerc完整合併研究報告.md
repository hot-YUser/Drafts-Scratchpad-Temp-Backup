# OMOFUN 與 Lanerc 完整合併研究報告：omoo.app 與 v.lanerc.app 的關係、技術架構與選型分析

> 調查期間：2026-12-22 ～ 2026-12-28。裝置：Pixel 8a（Android 17，KernelSU root）。樣本 APK：`omofun_v1.1.79.apk`、`YWQtYXBwOmFkX2RzcF9hcHA6NTYxOTIzMzQzOTpNRVJDSEFOVDpbQkAyZjc1Mjg0ZDoyMjUzNTM1MjMyOTQzOQ==.apk`（Lanerc v1.0.8）。
> 方法原則：伺服器端全量枚舉（非 UI 探測、非抽樣、非推估）。Lanerc 金鑰已於 2026-12-27～28 破解（§6.4、§7），其全量統計見 §6.5（2026-12-28 快照）。
> 合併說明：本文由三份原始報告合併而成，去重但保留互補細節——《OMOFUN分裂雙邊調查報告：omoo.app與v.lanerc.app關係》（雙邊 Telegram 調查全文，見 §1）、《OMOFUN與Lanerc完整研究報告：omoo.app與v.lanerc.app選型分析》（技術與統計主體，見 §2–§9）、《OMOFUN與Lanerc穩定使用完整研究報告》（穩定使用視角與補充細節，散見各章）。兩處原始數值不一致已複核處理：年份分佈以原始全量資料複核（§4.1）；週更新分組採總和相符版本並註記（§4.3）。

---

## 0. 結論先行

**關係：同祖而異營。** `www.omoo.app`（OMOFUN）與 `v.lanerc.app`（Lanerc）同源自已結束的原 Omofun（O 站），現為不同團隊營運、互稱同行（Lanerc 方甚至稱對方盜版）的競爭產品，帳號與數據不互通。原站長被抓、內部賣數據等細節屬 omoo 方單方指控；Lanerc 官方群內從不自稱「原站長」，只強調「我們不是 omo」（詳見 §1）。

**選型：若以彈幕互動率為第一優先，選 Lanerc（v.lanerc.app）；若以老番庫存完整度為第一優先，選 OMOFUN（www.omoo.app）。**

- OMOFUN 已取得完整伺服器統計：目錄 6,705 部、評論與 EP1/最新集彈幕逐部確數（數據本身顯示其互動中位數極低：EP1 彈幕中位數 1、42.2% 作品 EP1 零彈幕、最新集彈幕中位數 0、每部評論中位數僅 3）。也就是說 OMOFUN 的問題不是個別冷門作，而是長尾整體沒有社群在發彈幕。
- Lanerc 已取得完整伺服器統計（2026-12-28）：目錄 3,667 部（日漫 class_20 3,070 部、class_22 553 部、特攝 14、美漫 30），EP1 彈幕中位數 103、僅 6.8% 作品 EP1 零彈幕、每部評論中位數 16——互動量級與 OMOFUN 不在同一數量級（原「規模推估」已由全量確數取代，見 §6.5）。
- 彈幕來源：OMOFUN 經鑑定為**原生自有**（時間/ID 證據見 §5.2）；Lanerc 彈幕分 old/new 雙層（EP1 old 合計 1,327,901 條、new 合計 593,440 條），雙層結構已確證，但因彈幕物件無時間欄位，種子來源平台無法確證（§5.3）。

---

## 1. 兩站關係：雙邊調查

### 1.1 研究方法與資料範圍

| 方法 | 說明 |
|---|---|
| Telegram 私有索引（tg skill） | 先後同步並 backfill 至底（closed=1）兩邊官方群，完整讀取公開群聊歷史 |
| 網站實測 | DNS 解析、`curl -I`、頁面內容與下載來源對照 |
| APK 與伺服器實測 | 兩份 APK 身分驗證、DNS/版本/下載來源、API 逆向（§2–§7） |
| 公開網路資料 | 兩站下載頁、第三方彙整/下載站、Lanerc 官網 FAQ 頁 |

已完整讀取的 Telegram 群組：

| 群組 | Username | 訊息數 | 時間範圍 | 備註 |
|---|---|---|---|---|
| O站家族📣（omoo 方） | `@acg2day` | 168,026 | 2024-12-29～2026-12-22 | backfill closed=1 |
| Lanerc 主群 | `@omofun1212` | 816,323 | 2025-04-19～2026-12-22 | backfill closed=1；前段 500,000 則前為機器人刷屏 |
| Lanerc Group | `@lanerc233` | 3,706 | 2026-11-21～12-22 | 新群，已到底 |
| Lanerc 官方頻道 | `@lanerc_official` | 8（DB） | 2025-12-27～2026-09-30 | 頻道公告亦會以連結頻道身份出現在主群討論區 |

> 引用格式：日期、群組、發言者角色、短引。群聊為個人資料，僅引與本問題直接相關的短句。

### 1.2 兩個網站本身

| 項目 | `www.omoo.app` | `v.lanerc.app` |
|---|---|---|
| 品牌 / 版本 | OMOFUN，Android **v1.1.79**（2026-12-19）、iOS v1.1.77、Windows v2.0.5、TV v1.1.0 | Lanerc，**v1.0.8**（Android/iOS） |
| 網頁版 | `omoo.tv`；`www.omoo.app` 301 至 `www.omoo.me` | 以手機 APP 為主，PC/網頁端為後續規劃 |
| 下載來源 | 藍奏雲 `omofuns.lanzouv.com` | `etoote.com` APK、騰訊雲 IPA |
| DNS / 主機 | CNAME `dada.nonokp.com`（172.247.167.x，nginx） | CNAME `hkg-pre.edge-cluster-hk-pre.com`（23.147.164.x，Photon-Edge） |
| 版本線 | 1.1.x 快速迭代、Windows/TV 多端 | 1.0.x；因舊包名被舉報，更新不覆蓋舊 APP（桌面另生新圖示） |

`v.lanerc.app` 不是獨立產品：`v.`、`tv.`、`lanerc.app` 本體回傳**同一下載發布頁**（內容與 ETag 相同），且貼吧官方文稱「任意前綴 `.lanerc.app`，例如 `v.lanerc.app`」。頁內自述「保存網址 tv.lanerc.app」。

### 1.3 時間線（可互證部分）

1. **原 Omofun 為多成員團隊**，後因站長出事而結束/散伙。兩邊群內說法在此一致（omoo 方 Kimi 2025-01-01；Lanerc 群友多次「牢o早似了」「原站長進去了」）。
2. **舊 APP 內先後推送繼承者**：omoo 方管理員 2025-11-05 稱「先推的共和國，後面推的 lanerc」；用戶亦記得「lanerc 的連結還是 omo app 裡給的」（Lanerc 群，2025-08-31）。
3. **三家並立**：動漫共和國、Lanerc、現 omoo（OMOFUN）各自宣稱繼承。Lanerc 群友 2025-05-22 稱「去年年尾突然出現的三家都說是 omo 繼承，三分天下」。
4. **2024 年底～2025 年初**：現 omoo 群（@acg2day）以新面貌活動（2024-12-29 內測），Lanerc v1.0.3 於 2025-04 上線，`@omofun1212` 討論群記錄始於 2025-04-19。
5. **2025-07**：Lanerc 官方 FAQ 明文承諾未來以舊帳號補回 OmoFun 贊助身份。
6. **2025-10 起**：Lanerc 群內改口舊贊助「不補了」。
7. **2026 年**：兩邊仍並行更新（omoo v1.1.79 於 2026-12-19；Lanerc 頁面 2026-08 更新、v1.0.8 持續分發），互稱同行。

### 1.4 omoo 方說法（O站家族📣）

**核心敘事：數據組 vs 技術組。** 2025-01-01，早期成員 Kimi 對「lanerc 又是什麼鬼？」的完整說明（短引）：

- 「原 omofun 技術賣了用戶數據給動漫共和國套現，拿到錢以後自己就把共和國踢走了，自己組建了 lanerc」
- 「真正的 omofun 是多成員組織，站長被抓了就散了。這個技術剛好手裡有一些數據，但是他沒錢沒影片資源，所以套現，以後再找人一起弄了 lanerc」
- 被問「那這個新 omofun 又是什麼」：「是原來的數據組成員組建」「**我們是原來的數據組，不是技術組**」
- 總結：「說白就是都帶一點關係，但是都不是原來真正的 omofun」

2024-12-30 內測期間，Kimi 對「內測是 Lanerc 那個嗎？」答：「怎麼可能」「我們是我們，他們是他們」。

**管理方對分裂的補述（互相印證）：**

- 2025-04-12（管理員）：「大哥被抓了」「小弟們分開了」「他本來就不是一個人啊，就是幾個人一起做的」「**都覺得自己是正主**」；其後稱「lanerc 有這個域名的權限」。
- 同場用戶大魚：「共和國先是被踢出他自己群，然後域名跳那個 l 了」（與 Kimi「把共和國踢走」吻合，由不同發言者提出）。
- 2025-11-05（管理員）：「先推的共和國，後面推的 lanerc」。

**對 Lanerc 的定性：同行、模仿者：**

- 2025-11-24（懂哥）：問「o站和 lanerc 啥關係」→「**沒關係**」。
- 2026-06-20（懂哥）：被問「Lanerc 也是你們的軟體嗎？或者另一個開發團隊？」→「**不是我們的**」「看廣告的彈窗模式是**模仿我們的，來徵求過意見**，後面福利、排期表、排行榜搬到首頁這些應該也是」。
- 2026-09-06（管理員）：問三者關係 →「不深究就是**同行**」。
- 2026-10-08（管理員）：對動漫共和國更明言「別被帶偏了，就不是一個東西」。

**omoo 方承認的連續性缺口：**

- 2025-08-22（懂哥）：「去隔壁 lanerc 看看，他說恢復贊助身份，**我們這裡沒有以前的數據**」。
- 2025-08-27（懂哥）：被問「那還是之前的 O站嗎」→「不是」「之前的 O站是沒了嗎」→「**沒了**」，並叫用戶去 Lanerc 群找平替。
- 2025-08-31（懂哥）：「不清楚，但 **lanerc 有原來的數據**」。
- 2025-12-01（懂哥）：Lanerc 啟用 `omofun.com` 官網時稱「**老 o 的域名在他手裡啊**」。
- 2025-05-20（管理員）：「去 lanerc，他們說自己是正版，是原來站長開的，他能給你繼承以前的會員」。

### 1.5 Lanerc 方說法（@omofun1212 主群＋官方頻道＋官網 FAQ）

**管理方定性：我們不是 omo：**

- 2025-05-22（管理員）：「**我們不是 omofun**」。
- 2025-08-24（管理員）：「這不是 omo，我們是 Lan」。
- 2025-08-31（gugugu _fu，管理/活躍答疑者）：「**這裡不是 omofun 官群**」。
- 2025-11-20 群內用戶 A_Kyo：「其實我們就是換了 app 框架的 omo 吧」（係一般群友自述，非管理方聲明，證據力較弱）。

管理方從未在群內自稱「原站長」。「原站長」一詞在 81 萬則訊息中僅出現 2 次，均為用戶玩笑（「把原站長從監獄里撈出來質問他」2025-07-28；「原站長被抓了」2025-08-27）。亦有群友直言「粉毛又不是牢o站長」（2025-08-27，指現任 Lanerc 負責人並非原站長）。

**舊贊助/帳號承接：承諾 → 收窄 → 拒絕：**

承諾期（2025-04～07）：

- 2025-04-20（gugugu）：「贊助還沒開始恢復，先記著 O站的帳號密碼，這是以後的恢復憑證」。
- 2025-04-21（gugugu）：「後面會開通通道，用以前的帳號密碼補贊助身份」。
- 2025-07-01 起，官方機器人 nmBot 反覆貼 FAQ：「以前 OmoFun 的贊助請等我們開通通道，到時請配合使用您以前的帳號密碼，把贊助身份補回到您的帳號上」（共 126 則；同文亦見於官網 FAQ 頁，2025-07-27 版）。
- 2025-07-04（川岛雪蕙／機器人）：「等後續伺服器維護完成統一恢復贊助者身份」「要以前的帳號密碼」。

收窄期（2025-05 同期已同步給出的限定）：

- 2025-05-14（gugugu）：「號沒了，如果以前有永久贊助的話，可以等恢復贊助身份，不過**帳號上不恢復的**」。
- 2025-05-24（gugugu）：「並不能恢復帳號，只能恢復贊助身份」。
- 2025-05-27（gugugu）：「好像沒法直接繼承應用數據」。
- 2025-08-01（umina）：「本來弄了數據恢復功能，我又不是 omo」；機器人：「永久贊助的恢復時間暫無具體時間」。

拒絕期（2025-10 起）：

- 2025-10-17（gugugu）：用戶問「以前有的會員找哪個人補」→「**不補了**」。
- 2025-10-22（gugugu）：「omofun 贊助能恢復嗎」→「**no**」。
- 2025-07-28（gugugu 轉述）：「反正站長說 O站的錢沒到他手上」——群內對拒絕的解釋指向款項未到現任手上。

**對競爭者的定性：**

- 2025-05-18（官方頻道連結訊息，站長口吻）：「那個**盜版 omofun 還在 ddos 呢**」「現在這台國內被打死了」（伺服器被攻擊語境）。
- 2025-08-27（群友）：「現在市面上的 o 站基本是假的」「現在的 o 好像不是從原 o 分離出來的吧」。
- 第三方「復活版」標籤在群內被用戶質疑：2025-07-20 多名用戶稱「我看 b 站上說這是 o 站的復活版」，2025-11-23 有人稱「當初是給騙說是 OMO 復活版」——顯示「復活版」主要是站外宣傳/SEO 用語，非群內共識。

**Lanerc Group（@lanerc233，2026-11 新群）：**

- 用戶（2026-11-22）：「記得 omofun 倒了後，分出去了 lanerc 和動漫共和國」。
- 用戶（2026-11-29）：「粉色 omofun 逼著贊助我反而不想用，lanerc 沒廣告我反而願意主動贊助」。
- 該群無「不是 omofun」等管理聲明，屬用戶閒聊層級。

### 1.6 對照表

| 面向 | omoo 方 | Lanerc 方 | 評註 |
|---|---|---|---|
| 原 O站是否還在 | 「之前的沒了」「這不是之前的 O站」 | 「牢o早似了」「omofun 死在了 2024」 | **一致**：原站已結束 |
| 分裂經過 | 技術組拿數據→共和國→踢走→Lanerc；數據組→現 omoo | 不敘述經過；用戶記憶「倒了後分出 Lanerc 和共和國」 | 框架一致（分裂），細節 omoo 單方 |
| 舊數據/域名 | 承認在 Lanerc 手裡 | 能以舊帳密核對贊助身份（故持有相關記錄） | **互證**，指向 Lanerc 持舊伺服器/域名碎片 |
| 舊帳號 | 沒有舊數據，需重新註冊 | 官方明言帳號不可恢復、應用數據不可繼承 | **一致**：無帳號繼承 |
| 舊贊助身份 | 叫用戶去 Lanerc 恢復 | 2025-04～07 承諾補回 → 2025-10 拒絕 | 承諾未兌現，後期以「錢沒到手上」解釋 |
| 品牌連續 | 沿用 OMOFUN 名與 @acg2day 社群 | 啟用舊域名 `omofun.com`（2025-12，懂哥稱「在他手裡」） | 兩邊各持一半遺產 |
| 對彼此 | 同行、模仿我們、來徵求過意見 | 不是 omo、盜版 omofun 在 ddos | 互不承認，均自居正版 |

### 1.7 人員交疊與其他線索

- 兩群活躍成員高度重疊（同名同帳號出現在兩群者不少，如長期答疑的「懂哥」在兩群皆有大量發言）。
- 懂哥在 omoo 群代表官方口徑（「不是我們的」「模仿我們的」），在 Lanerc 群則以群友身份發言（如「omofun 的贊助不能……」）——發言立場隨群而異，引用時須標明出處群組，不宜視為同一官方授權表述。
- 共同遺產特徵：入站問答/答題（原 O站特色）、排期表、排行榜、多線路、彈幕等，在兩邊產品中皆存在，符合「同源換框架」之說；第三方彙整頁亦稱三家「都是衍生版本，沒有直接關係」。

### 1.8 未能驗證與限制（關係部分）

1. **「站長被抓」「賣用戶數據套現」等細節**：僅見於 omoo 方成員（Kimi）與管理員的群內說法，Lanerc 方未正面回應，也無外部獨立來源可核對，屬一方指控，報告僅標示為「omoo 方說法」。
2. **「原站長開的 Lanerc」**：見於 Lanerc 官網/第三方下載站宣傳與 omoo 方轉述，但 Lanerc 群內管理方從未如此自述，反而強調切割；群友更稱現任負責人「不是牢o站長」。此名號應視為行銷用語，證據力弱。
3. **域名**：`omofun.com` 目前內容與 Lanerc 發布頁同模板（同 APK），與「老o域名在他手裡」的群內說法相符，但註冊人資訊未公開查證。
4. **幕後人員是否完全無重疊**：公開 DNS、頁面與群聊不足以證明或排除；只能確定目前官方表態與技術營運上是分開的。

### 1.9 實務結論（關係部分）

- 下載與帳號：`omoo.app`（現 OMOFUN）與 `v.lanerc.app`（Lanerc）是**兩個不同團隊、不同帳號體系、不同安裝包**；不要假設收藏、觀看記錄、贊助身份可互通。
- 舊 O站贊助：Lanerc 曾承諾以舊帳密補回贊助身份（2025 上半年），但官方群 2025-10 起明確拒絕；omoo 方亦無舊數據可補。舊用戶實際上需在任一邊重新註冊。
- 「誰是正版」：兩邊宣傳皆不可單信。依雙方自己的話，最準確的描述是 Kimi 的總結——**都帶一點關係，但都不是原來真正的 omofun**。
- 下載安全：兩邊官方群皆警告勿經搜索引擎找下載（易被劫持/假站），請直接在瀏覽器地址欄輸入發布頁域名。

---

## 2. 兩站與兩份 APK 基本資料

| 項目 | OMOFUN | Lanerc |
|---|---|---|
| 發布頁 | `www.omoo.app`（301 至 `www.omoo.me`；下載來自藍奏雲 `omofuns.lanzouv.com`） | `v.lanerc.app`（與 `tv.lanerc.app`、`lanerc.app` 本體同頁同內容、ETag 相同，任意前綴皆可；HOST filter `hkg-pre.edge-cluster-hk-pre.com`） |
| DNS/主機 | CNAME `dada.nonokp.com`（172.247.167.x） | CNAME `hkg-pre.edge-cluster-hk-pre.com`（23.147.164.x，Photon-Edge） |
| APK 套件名 | `com.omofuns.com`（MainActivity `com.future.anime`） | `com.clggjv.xcjfmd.ffo`（隨機包名，每版不同） |
| 版本 | 1.1.79（versionCode 36），另有 iOS v1.1.77、Windows v2.0.5、TV v1.1.0 | 1.0.8（versionCode 32，Android/iOS） |
| APK 大小 / SHA-256 | 135,301,444 bytes / `64E524A409EC7CFE981999ABE4FF7BFD6F7ECBEC98E8DC5E0C0F996A9765A7B5` | 105,357,759 bytes / `4368DE63AE2003138DBE63B673422A3B3A5414AB652FFB1FEB3424964F88BCFD`（檔名為 Base64 的廣告追蹤字串） |
| 技術棧 | 原生殼 + Flutter（`libapp.so` Dart AOT，內部代號 `dm233`，播放含 Anime4K shaders、assistant 迴路 m3u8 bridge、Tencent LiteAV 播放、Pangle/優量匯廣告） | 純 Flutter（單一 `classes.dex`）+ media_kit/mpv；Isar 本地庫（僅觀看歷史/下載）；JGuard（`.jiagu` / `libjgccxf_64.so`）加固：dex 與原生庫加密、隨機包名 |
| 簽名 | 無 META-INF v1 簽名檔（v2/v3） | `LANERCX3` 簽名 |

---

## 3. OMOFUN：架構與伺服器存取方法（已打通）

### 3.1 流量拓撲

Flutter (Dart gRPC) → 本機原生代理（loopback 明文 HTTP/2，埠隨程序變化，如 39813→38889→38301）→ 上游 TLS gRPC（`trans.gavhscnmj.cc:9091`，222.186.43.178 / 180.97.220.145，無 SNI、自簽憑證釘鎖，憑證資產在 APK 的 `assets/flutter_assets/assets/cert/server.crt`）。

關鍵突破點是 loopback 明文：用 root 在裝置上 `tcpdump -i lo` 即可讀到完整 gRPC 呼叫（`:path`、protobuf 內容皆明文），且可由電腦經 `adb forward` 直接對本機代理發起 RPC（代理會代轉上游 TLS），等同取得 OMOFUN 伺服器 API 的完整存取權，完整枚舉不必經 UI。

### 3.2 代理驗證與呼叫模式

兩種呼叫模式缺一不可，模式錯誤時代理會靜默丟棄（logcat `dm233-native-grpc` 顯示 `generation=0 failure=protocol`）：

- **Proxy 模式**（如 `ListVods`、bootstrap）：`x-dm233-proxy-request-id` 為 UUID，另帶 `x-dm233-proxy-idempotency/priority/attempt/replayable` 標頭。
- **Legacy 模式**（如 `GetVodDetail`、`ListBullets`、`ListComments`、`SearchVods`、`GetWeekUpdate`）：request-id 須符合 `legacy-<10 碼>-<1 碼>` 格式（實測形狀為 `legacy-hpb` + 7 字元 + `-` + 1 字元；長度不對會被代理以 protocol reject 丟棄）、`grpc-timeout: 18000m`、不帶 proxy-* 標頭，並帶 `x-ci/x-ci-score/x-ci-level` 與 `authorization: Bearer <guest JWT>`（完整性標頭與 JWT 實測不帶亦可通行，帶上較穩；遊客 JWT 為 GuestLogin 的 `guest_access` token，uid=0、un=guest、exp=1813512601）。

必要標頭（由 loopback 封包實測）：

- `x-dm233-local-token`（64-hex；每次程序啟動輪換，逾時或不符會被默默丟棄，需由當前程序的 loopback 流量重新提取，HPACK 解碼，流程已驗證多次輪換）
- `x-fingerprint`（64-hex 裝置指紋，跨啟動穩定）、`x-device-id`（如 `DP21.261120.006`）、`x-app-version: 1.1.79+36`
- `x-a1 = '01010100000000' + hex(unix_time)`（前綴 + Unix 時間戳 hex）、`x-a2 = unix_time`

### 3.3 關鍵 RPC 與欄位（逆向後確立）

ContentService / DanmakuService / CommentService / VodCoinService 等（完整清單見附錄 A）：

| RPC | 請求格式（已驗證） | 回應要點 |
|---|---|---|
| `ListVods` | f1=1, f3=年份字串（篩選）, f5=排序字串（`时间`/`人气`/`评分`）, f7=頁大小（伺服器上限 50）, f8=游標 | f2×N 摘要、f3=下一頁游標（Base64 JSON `{s:"vod_time",d:bool,v:"時間戳",id,h:"HMAC"}`）、f4=1 |
| `SearchVods` | f1=關鍵詞（legacy 模式） | f2×N 匹配摘要（一次回全） |
| `GetVodDetail` | f1=vod_id | 摘要 + f16 播放來源×N（最多 6 源：精品/暴風/量子/如意/非凡/優質；每源 f1 名稱、f2 集數包裝：f1 集ID、f2 集標籤、f3「第N集;URL」，URL 路徑含日期可作更新時間證據）、**f17=評論總數**（與 UI「評論 N」一致，缺欄位代表 0）、f18 備註、f21 |
| `ListBullets` | f1=vod_id, f2=集標籤字串（`'1'` 等序號）, f3=起ms, f4=迄ms, f5=limit（實測 limit=0 仍回全區間） | f1×N 彈幕：f1=全域ID, f2/f3=位置相關整數, f4=文字, f5=樣式(color/type), f6=建立時間（sec,nano）。大範圍一次取回已驗證與分段計數一致（`[0,6h]` 一次回全集，按 ID 去重；驗證例：《彈珠汽水瓶》EP1 兩法皆 5 條、《四月是你的謊言》EP1 兩法皆 1,420 條） |
| `ListComments` | f1=`"vod"`, f2=vod_id, f5=20, f6=page, f7=3, f8=1；翻頁用 **f4=上一頁回應 f2 游標**（上一頁最後評論 ID） | f1×N 評論執行緒（可含 f2 回覆）、f2=下一頁游標。評論總數以 GetVodDetail f17 為準（已與 UI 及分頁加總含回覆交叉核對） |
| `GetVodCoinSummary` | f1=vod_id | f2=投幣總額, f3=投幣人數, f5=更新時間（平台內虛擬經濟指標，僅抽查，未納入全量，因 Lanerc 無對等量尺） |
| `GetWeekUpdate` | 空請求（legacy 模式） | f1×7 分組（週一至週日標籤 + 各含 f2×N 當週更新摘要），為當週更新排程的伺服器權威清單 |
| `BatchGetVodSummaries` | f1 重複 vod_id | f1×N 摘要（存在但摘要不含評論數，對互動統計無用） |
| `ParseResourceV2` | f6=vod_id, f7=來源名, f8=集序, f1=資源 token | f5=播放 URL + referer/UA 標頭（精品源為字節跳動 TOS） |

摘要欄位（ListVods/Search）：f1=id, f2=名稱, f3=封面（`images2.omodata.top/upload/vod/<上架日期批>`，老片多為 2023-07-23 批次匯入路徑，2026 年新作則為 2026-09-17 批次）、f4=備註（集數/完結）、f5=類型/標籤、f6=年份、f7=地區、f8=語言、f9=簡介、f11=評分（32-bit float，部分有）。

### 3.4 全量掃描流程（已執行兩次，結果一致）

1. `ListVods` 游標分頁（sort=时间，page=50，f8 游標；2026-12-26 全量掃描共 136 頁 × 50 至無新增）掃完整目錄 6,705 部。
2. 逐部 `GetVodDetail`：評論總數 f17、集數集合（跨來源聯集解析集號）、最新集 URL 日期（路徑 `/YYYYMMDD/`）。
3. 逐部 `ListBullets` 大範圍取回 EP1 與最新集，按彈幕 ID 去重計數；電影/無集號作品補掃 `label='1'`（已驗證伺服器以序號正規化，`HD中字` 等標籤回 0、`'1'` 才有數）。評論缺值視為 0 已核對，詳情錯誤 0。
4. 6 執行緒並行（各自獨立連線經代理），結果逐筆 append JSONL 斷點續存；兩次執行（12/23 首跑 7 分鐘、12/26 重跑 352 秒）數字互證（6,704→6,705 部，新增 1 部）。

---

## 4. OMOFUN 全量統計結果（2026-12-26 重跑版，全覆蓋 6,705 部）

### 4.1 目錄結構（老番量）

| 年代 | 部數 |
|---|---|
| 2000 年以前 | 907 |
| 2000 年代 | 1,336 |
| 2010 年代 | 2,573 |
| 2020 年以後（含 2027 年預告 56 部） | 1,888 |
| 年份缺失（None） | 1 |
| 備註含「完結」 | 5,432（81.0%） |

註：907 部「2000 年前」中含 1 部年份欄位異常為字串 `"0"`（id 3414《美妙旋律第九季》），有效年份最早為 1963 年；另有 1 部年份為 None（id 7881）。上表依 2026-12-26 原始 catalog 複核，合計 6,705。

地區以日本為絕對主流：`area='日本'` 精確計 **6,579 部**，其餘為韓國 72、美國 10、「日本 / 美國」7 等少量。年份分佈自 1963 年零星老片起逐年增長，2012–2019 年每年約 240–316 部、2020–2026 年每年約 214–287 部（逐年表見資料檔）。

### 4.2 互動統計（全目錄，非抽樣）

| 指標 | n | 總和 | 平均 | 中位數 | P90 | 最大 | 零值比例 |
|---|---|---|---|---|---|---|---|
| 每部評論總數（f17） | 6,705 | 173,997 | 26.0 | **3** | 54 | 3,418 | 21.4% |
| EP1 彈幕數 | 6,705 | 331,327 | 49.4 | **1** | 106 | 3,892 | **42.2%** |
| 最新集彈幕數 | 6,705 | 205,974 | 30.7 | **0** | 49 | 3,892 | **53.1%** |

依年代的中位數：2020 年代（評論 13 / EP1 彈幕 12）遠高於 2010 年代（4 / 2）、2000 年代（2 / 0）、2000 年前（1 / 0)——互動高度集中在新作與近年熱門作，老片目錄的彈幕/評論多屬「有上架、無人氣」。熱門作本身仍有可觀互動：評論最高為《火影忍者》（3,418，含疾風傳等合併條目另計）、《薰香花朵凛然绽放》（2,664）；EP1 彈幕最高為《薰香花朵凛然绽放》（3,437，舊批次）與《不時用俄語小聲說真心話的鄰桌艾莉同學》（3,216）。但長尾整體接近無人發彈幕。

### 4.3 更新速度

- `GetWeekUpdate` 權威清單：2026-12-26 快照共 **63 部**（週一至週日分組 1/8/6/4/11/14/17），2026-12-23 快照為 72 部，週排程會變動。
- 以詳情內最新集 URL 日期計算：最近 7 天（≥2026-12-16）有新集上架的作品 72 部、2026 年內有更新 242 部，與週更新清單量級吻合。
- 發行節奏：版本迭代快速（1.1.79 於 2026-12-19 發布），當季新作集數進度與 Lanerc 同步（11–12 集，見 §6）。

> 註：原始兩份報告對週一分組記載不一致（一份作 3、一份作 1），前者分組加總為 65 與總數 63 不符；本文採總和相符的 1/8/6/4/11/14/17 版本，待日後複查時以伺服器權威回應為準。

### 4.4 代表作逐部確數（API 直查，含投幣）

| 作品 (vod_id) | 年份 | 集數 | 評論 | EP1 彈幕 | 最新集彈幕 | 投幣(額/人) |
|---|---|---|---|---|---|---|
| 彈珠汽水瓶裡的千歲同學 Part2 (18462) | 2026 | 11 | 38 | **5** | 0 | 13 / 5 |
| JOJO 的奇妙冒險 飆馬野郎 (17622) | 2026 | 12 | 622 | 436 | 102 | 7,554 / 386 |
| 黑色五葉草第二季 (18432) | 2026 | 12 | 404 | 245 | 15 | 12,252 / 210 |
| 一拳超人第三季 (16878) | 2025 | 13 | 345 | 144 | 74 | 278,464 / 113 |
| 無職轉生 第一季 (4136)* | 2021 | 11 | 366 | 1,006 | 840 | 124,893 / 940 |
| 四月是你的謊言 (4917) | 2014 | 23 | 665 | 1,420 | 197 | 181,343 / 1,288 |
| 鬼滅之刃 (5600) | 2019 | 26 | 263 | 974 | 646 | 1,310 / 106 |
| 鋼之煉金術師 FA (4508) | 2009 | 64 | 137 | 41 | 51 | 2,919 / 53 |
| 海賊王 (2775) | 1999 | 1,180 | 1,875 | 628 | 47（第 1180 集） | 21,037 / 726 |
| 火影忍者疾風傳 (12391) | 2007 | 500 | 57 | 165（EP 標題首集） | 17 | 152 / 15 |

*無職轉生取樣時命中第一季而非第三季（搜尋排序所致），數據如實列示。進擊的巨人系列條目分散（最終季前篇/完結篇/國語版多個 vod），不在上表。

---

## 5. 彈幕來源鑑定

### 5.1 判別法

彈幕物件含建立時間戳與全域流水號 ID：原生累積應呈「ID 隨時間單調遞增、時間落在平台存活期內」；外部同步常見破綻為「保留原始時間（早於平台）」或「匯入日大量同刻生成且 ID 與時間脫鉤」。

### 5.2 OMOFUN：原生自有（結論確立）

對 7 部作品 EP1 逐條檢驗建立時間（f6）與全域 ID（f1）（2026-12-26，API 直查，計 4,200+ 條，其中鬼滅一作含兩法計數差異 974/975 條，均以 ID 去重）：

| 作品 | EP1 條數 | ID 範圍 | ID-時間單調 | 建立時間分佈 |
|---|---|---|---|---|
| 四月是你的謊言 | 1,420 | 1,643–3,925,091 | 1419/1419 | 2024:29, 2025:1,105, 2026:286 |
| 海賊王 | 628 | 3,674–3,933,591 | 627/627 | 2024:42, 2025:522, 2026:64 |
| 彈珠汽水瓶 Part2 | 5 | 3,785,918–3,868,677 | 4/4 | 2026 全年（新作） |
| 鬼滅之刃 | 975 | 9,329–3,951,453 | 974/974 | 2024:12, 2025:850, 2026:113 |
| 鋼之煉金術師 FA | 41 | 85,643–3,930,780 | 40/40 | 2025:27, 2026:14 |
| 一拳超人第三季 | 144 | 2,766,651–3,817,352 | 143/143 | 2025:123, 2026:21 |
| JOJO 飆馬野郎 | 617 | 2,989,699–3,941,235 | 616/616 | 2026 全部（播出期累積） |

要點：

- 每部 ID-時間完美單調（mono = n−1/n−1），跨作品亦按時間交錯（如《海賊王》ID 72,442 建立於 2024-12-29、《四月》ID 138,956 建立於 2025-01-24），符合單一原生流水號在營運期內連續累積。
- 建立時間全落在 **2024–2026**，最早對應後端啟用日；舊作（2014 年的《四月》）彈幕多為 2025 年使用者重溫時所發，不是保留原始播出期時間戳，也沒有單一匯入日的叢集尖峰——2025 年的大宗是該年使用者重溫老番的自然累積。
- 文本是當期社群語境（如 JOJO 新作開播前「jo等了」的預熱彈幕、重溫者的「二刷」、「慕名而来」）；重複文字率（四月 EP1 有 299 條重複文字）與「前方高能」等通用彈幕詞屬使用者自發，非來源標記；提及 Bilibili 者僅個位數（海賊王 1 條、鬼滅 4 條），是留言內容本身。

結論：OMOFUN 彈幕存於自家伺服器、由自家使用者發送，**無同步/匯入他平台彈幕的證據**。

### 5.3 Lanerc：解密後可計數；old/new 雙層結構，種子來源未確證

金鑰與自訂 Base64 字母表破解後（§6.4），barrage 明文為 `{"old_barrages":[...],"new_barrages":[...]}`，每條含 id/bcolor/position/second/content 五欄位、**無建立時間欄位**，故 §5.1 的時間/ID 單調性檢驗不適用，無法以此法確證種子來源。以下先列解密前量測的原始回應規模（歷史證據，PC 直打、免 sign）：

| vid | EP1 barrage 解碼長度 (bytes) | vid | EP1 barrage 解碼長度 (bytes) |
|---|---|---|---|
| 1 | **2,200,048** | 16 | 33,264 |
| 2 | 2,480 | 17 | 512 |
| 3 | 21,424 | 18 | 36,272 |
| 4 | 74,160 | 19 | 60,064 |
| 5 | 8,112 | 20 | 137,456 |
| 6 | 83,488 | 21 | 114,304 |
| 7 | 53,616 | 22 | 5,584 |
| 8 | 3,136 | 23 | 2,160 |
| 9 | 58,256 | 24 | 48（空） |
| 10 | 406,752 | 25 | 1,424 |
| 11 | 12,288 | 26 | 65,520 |
| 12 | 200,176 | 27 | 43,440 |
| 13 | 60,736 | 28 | 35,648 |
| 14 | 111,328 | 29 | 80,960 |
| 15 | 825,440 | 30 | 79,104 |
| 100 / 500 / 1000 | 139,632 / 100,672 / 28,224 | 6000 / 6875 / 8000+ | 48（空）/ 49,696 / 48（空） |

解密後全量計數（§6.5）：EP1 彈幕 old 合計 1,327,901 條、new 合計 593,440 條，old 佔 69%。早期 vid 的 old_barrages 規模龐大（如 vid=1 EP1 old 19,001 條、id 自 180 起），new_barrages 則為上線後累積（vid=1 new 3,384 條；新作 vid=7030 EP1 old 為 0、new 自 id 3,674,447 起）。此分佈與「上線前帶入存量種子 + 上線後原生增長」的雙層結構相符，但因無時間戳，**種子來源平台無法確證**，亦無證據顯示同步管道在上線後持續運行（new 層持續增長）。vid≥7031 回空清單屬不存在的 vod（目錄 ID 上限 7,030 已由全量枚舉確立），非「有目錄無彈幕」。

---

## 6. Lanerc 技術架構與 API（已確立部分）

### 6.1 基礎設施與域名解析

- API 主機 `https://api777.jngaoke.cn/`（CNAME 經 maoyun/gccdn，全球任播多 IP），經 DoH 解析取得：app 內建 DoH 清單（`doh.pub`、`dns.alidns.com`、`doh.360.cn`、`1.12.12.12`、`223.5.5.5`、`dns.google`）查詢 TXT 記錄（無 A 記錄）作備援配置：

  - `domains.lanerc.app` TXT：`gZivTY8pnizBa16kuGNq2wYfX1EAQY/51vPOYXFVLlE=`（解碼 32 bytes）
  - `notice.lanerc.app` TXT：`RouDfJ2NIvxn68tBnqUYchNhY3h/TYdMBzEliSniMQcjJfCO1KvwyH9HUt0D7fW9DC2s7f9gwRToYMqfQmCmrn/0QpyyYW7tfBNuUXSdMUY=`（解碼 80 bytes）
  - `dohx.lanerc.moe` TXT：`zXloKSo5hCDML4XgHgxnivNB299EM1n37qINaDNlUZY=`（解碼 32 bytes）

  三者皆為密文型字串；2026-12-28 以破解金鑰（§6.4）嘗試標準與自訂字母表解碼後 AES-ECB 解密，皆不通——推測使用另一把金鑰或簽名/雜湊用途，尚未解開。此備援通道不影響主機直連（`api777.jngaoke.cn` 可直接存取）。
- APK 內建的舊配置來源（騰訊 COS `apis.json`、`uminainfo.cc`）現均失效（前者回 0.0.0.1 黑洞、後者無 DNS），App 會 failover。

### 6.2 端點與參數（由 SSL_read/write hook 捕獲明文請求）

請求標頭：`User-Agent: Dart/3.9 (dart:io)`、`Content-Type: application/json`。完整端點清單見附錄 B；關鍵端點：

| 端點 | 方法與參數 | 說明 |
|---|---|---|
| `/app/home` | GET（僅 sign） | 首頁，JSON（AES） |
| `/app/config` | GET（僅 sign） | 配置，JSON（AES，密文 4,272 bytes） |
| `/app/v2/vod/{vid}` | GET 路徑 id，如 6875 | 作品詳情，JSON（AES） |
| `/app/health` | GET，帶 `sign=` 慣例 | 唯一明文端點：`{"status":true}` |
| `/app/vod/filter` | GET `page&class_id&vod_class&year&sort_by` | 分類篩選；實測 `class_id=20` 為日漫，`vod_class=熱血`（URL 編碼），`year=2025`，`sort_by=vod_score` 為評分排序（空值為時間排序），JSON（AES） |
| `/app/vod/search` | GET `keyword&page`（page 參數被忽略） | 搜尋（空結果回應極小），JSON（AES） |
| `/app/chat/barragev2` | GET `vid&vod=集號` | 彈幕全集（非分段），JSON（AES），確定性 |
| `/app/chat/comment` | GET `vid&page` | 評論分頁，JSON（AES）（單傳 vid 或 vid+vod 會 400） |
| `/app/v2/play` | POST（protobuf 請求/回應） | 播放解析，回 `application/x-protobuf` 明文（194 bytes 級），不經 AES 包裝 |
| `/app/week`、`/app/rank` | GET | 週榜/熱度榜，JSON（AES） |

### 6.3 簽名（sign）

格式：`sign={unix秒}-{6位小寫隨機}-{32位 hex MD5}`。實測**伺服器不驗 sign**：PC 無 sign 與複製 App 捕獲的 sign 回覆完全相同。MD5 的 secret 與組裝方式未被反查出（已測字串候選 × 多種模板）；因伺服器不驗，不構成存取障礙。

### 6.4 加密（已破解：AES-256-ECB + 自訂 Base64 字母表）

- 外層 JSON：`{"code":201,"data":"<自訂Base64>","msg":"Success"}`。
- **金鑰**：AES-256（32 bytes），金鑰本體即 ASCII 字串 `8f81c2519e3b661834219e7142000093`（32 個字元直接作為 32 bytes 金鑰，不是 hex 解碼）。來源：Dart PP 字串池中的該字串，於播放模組 `ekk` 的 Encrypter 建構點（載入 `AESMode.ecb` 前最後載入的字串）被定位（破解路徑見 §7）。
- **內層**：AES-ECB + PKCS7 padding。定性依據：同參數重打密文逐位元相同；barrage 大量區塊重複（ECB 指紋）；解密後明文為 JSON（`barragev2` 為 `{"old_barrages":[...],"new_barrages":[...]}`）。
- **自訂 Base64 字母表（關鍵陷阱）**：伺服器編碼使用非標準字母表，以標準字母表解碼會在特定 6-bit 值上產生稀疏位元錯誤（詳見 §7）。伺服器字母表（值→字元）：0–51 為 `A–Z`、`a–z` 同標準；52→`0`、53→`5`、54→`2`、55→`3`、56→`4`、57→`9`、58→`6`、59→`7`、60→`8`、61→`1`、62→`/`、63→`-`（數字段 52–61 的字元順序為 `0523496781`，尾端兩值為 `/`、`-`；字元 `+` 從不出現）。以此表解碼後，config/barrage 明文均可完整 JSON 解析（2026-12-27 驗證）。

### 6.5 Lanerc 全量統計（2026-12-28，伺服器端枚舉，3,667 部全覆蓋）

方法：filter 分頁枚舉目錄（class_20 未篩選查詢伺服器上限 1,000 筆，改以年份切片 1950–2027 逐年分頁枚舉補齊，合計 class_20 3,070 部；class_22 553、class_24 14、class_25 30 部未達上限直接分頁），逐部 `/app/v2/vod/{id}` 取年份、評論總數（`comment_total`，與 comment 端點 `total` 交叉一致，如 vid=1 均為 189）、集數與完結標記，逐部 `barragev2` 取 EP1 與最新集 old+new 計數，`/app/week` 取週更新。掃描期間 detail/barrage 各 3,667 部全數成功（0 錯誤）。

| 指標 | OMOFUN（6,705 部） | Lanerc 全部（3,667 部） | Lanerc 日漫 class_20（3,070 部） |
|---|---|---|---|
| 2000 年前 | 907 | 132 | 58 |
| 2000 年代 | 1,336 | 341 | 279 |
| 2010 年代 | 2,573 | 1,466 | 1,232 |
| 2020 年以後 | 1,888 | 1,726 | 1,501 |
| 完結比例 | 81.0%（5,432） | 96.5%（3,540） | 96.0%（2,948） |
| 評論總和／中位數／零比例 | 173,997／3／21.4% | 255,400／16／2.7% | 236,556／19／1.7% |
| EP1 彈幕總和／中位數／零比例 | 331,327／1／42.2% | 1,921,341／103／6.8% | 1,387,623／115／5.4% |
| 最新集彈幕中位數／零比例 | 0／53.1% | 44／14.0% | 46.5／13.4% |
| 週更新（權威清單） | 63 部 | 73 部（週日 18、週六 14、週五 10、週二 11、週三 8、週四 7、週一 5） | — |

補充：Lanerc EP1 彈幕 old 合計 1,327,901、new 合計 593,440（old 佔 69%）；目錄 ID 上限 7,030（class_22 首筆 id=7030），ID 空洞為已下架/未收錄編號；年份缺失 2 部。class_22（553 部，以劇場版/特別篇為主，如 vid=1《進擊的巨人 最終季 完結篇 前篇》）的 EP1 彈幕密度高於日漫主類別，故「全部」口徑的中位數（103）低於日漫口徑（115）係分類組成差異，非數據矛盾。

---

## 7. Lanerc 金鑰提取：已破解（2026-12-27～28），含前序排除紀錄

金鑰已取得（見 §6.4）。本節前段為破解前的已排除範圍，後段為實際突破路徑。

1. **字串候選**：libapp.so + APK 加密 dex 全部字串（207,773）、Blutter pool 字串（10,202）、解密後 dex dump 字串（212,442）——raw（16/24/32）、MD5/SHA256 衍生、hex 解碼、Base64 解碼、XOR 重複金鑰，均對 config/barrage 密文作 ECB 首三區塊驗證；並以 ECB/CBC(IV=0/IV=key/IV=prefix)/CTR/GCM/ChaCha 全模式測試，無一命中。
2. **二進位窗口掃描**（自寫 C/OpenSSL AES-NI/OpenMP 多執行緒掃描器，含合成密文自測通過驗證掃描器正確性）：對 libapp.so、classes.dex、`libjgdtc.so`、`libflutter.so`、`libjgccxf*.so`、JGuard 原生映像（3.4MB）、解密後 6 個 dex（41MB）、heap2（1.33GB，dd 傾倒）、heap3（~1.87GB，Frida 逐區段傾倒版），以 16–32 byte 窗口掃描 ECB/CBC（contB 雙區塊判定，與 IV 無關）/CTR/GCM/ChaCha/SM4（含 AES-192）模式，全部假陽性或零命中。
3. **Dart 物件掃描**：依 Dart 物件標頭（cid 116 `_Uint8List`、cid 136 `_Uint32List`、cid 132 `_Int32List`，lenOffset=20/dataOffset=24）抽出全部長度為 16/24/32（或 round-key 長度 44/52/60 反推）的候選，逐一測 ECB——無命中。heap3 中 `_Uint8List` 物件僅 726 個、長度合規者 2 個相異值；`_Uint32List`/`_Int32List` schedule 候選 2 個——皆非金鑰。
4. **Blutter 靜態分析**：capstone4 版僅 142/1404 檔有指令本體（骨架 3,992 函式位址）；capstone5 版重編在傾倒階段 segfault。離線 Capstone PP 參照掃描找到同時引用 `code`/`data` 字串的 6 個候選函式及僅引用 `code` 的 8 個。
5. **Ghidra 與 SSL hook 定位**：libflutter 分析成功（43,929 函式），並以錨點法確立 `ssl_reset_error_state @0x812b68 → SSL_write @0x813d64 / SSL_read @0x813558`（RVA；共同呼叫者 ProcessAllBuffers @0x944ef4 驗證；Ghidra VA 需減 0x100000）；libapp 0 函式（Dart 快照需強制建函式，`createFunction` 對骨架位址全數回 null，線性反組譯之 PP 參照搜尋僅找到單集處理路徑上的 6+8 個候選函式）。SSL_read/write hook 已驗證並成功捕獲明文請求（§6.2 端點參數來源）。
6. **Frida 動態與原生 setkey hook**：attach 可用（SELinux permissive 下），spawn/spawn-gating 在本機 Android 17 因 `setArgV0` 問題不可用。解密後 `libjgccxf_64.so` 映像（3.4MB）含完整 AES S-box、SM4 S-box、ChaCha 常數與 RCON 表（位址見附錄 C）；對應 setkey 進入點（AES 內部函式 RVA `0x2400e4`：key 在 x2、長度在 w1；SM4 setkey `0x20eb8c`；ChaCha init `0x185a84`）已以 Frida hook 驗證位址（與檔案位元組比對一致），但在正常網路流程中**從不觸發**——該原生庫是 JGuard 自我解密（dex/函式庫載入保護）使用，並非 API 解密路徑。候選解密路徑函式 hook（提前測的 tvk async、qgk、ahk、單集處理 `0x633ecc` 等 15 個，含冷啟動早期 attach）：僅單集處理函式（`0x633ecc`，回傳含單集加密字串的物件）穩定觸發、tvk async closure（`0x960628`）偶發觸發，其 Context 槽位未能解出 Encrypter/Key 物件，其餘不觸發；Stalker 指令熱點落在 VM stub（鎖/IC 查找）與 UI 渲染，無 AES 熱迴圈證據。結論：解密器不在該候選集內（可能直接在 tvk/qgk 呼叫鏈中內聯，或經原生 FFI/JNI 未識別路徑）。

**突破路徑（2026-12-27～28）**：① REA `inspect_dart_aot` 確認 Dart 3.9.2 快照結構（legacy-split、3 個 ABI），且關鍵觀察：kin 字串池中無主機名/URL/「AES」/「ECB」識別字（主機由 DoH/runtime 取得）、僅有 `barrage_sheet` 等 UI 名；② 以 Capstone 對 libapp.so 全量掃描 PP 參照（Blutter 僅 457/4,015 函式有本體，其餘以 Capstone 自行反組譯並加註 PP 偏移），定位同時引用 `AES/`、`PKCS7`、`AESMode.ecb` 物件（`VA@526381`）與 `code`/`data`/`encrypted` 的函式群（xtk/ekk/gik/Lgk 四處 ECB 建構點）；③ 其中 `ekk` 的 `eGf` 在建構 Encrypter（載入 `VA.ecb`）前，依序以單字元字串連接建構另一字串、並載入字串 `8f81c2519e3b661834219e7142000093`——以其 ASCII bytes（32 bytes）作 AES-256-ECB 金鑰測試，barrage 第 3 區塊解出 `[{"id":3213822` 命中；④ 但整體 ECB 明文僅約三成區塊可讀、其餘為垃圾區塊，且 config 明文亦呈片段可讀——以「同明文區塊雙胞胎」（密文僅差 1–8 bits 的區塊對，12,000+ 組）做 XOR 掩碼求解，證明 ct = Enc(pt) ⊕ 稀疏掩碼，且掩碼位元落在 6-bit 分組邊界上；⑤ 逐字比對雙胞胎區塊的 Base64 字元，發現伺服器使用自訂字母表（數字段與尾端值的字元替換，§6.4），以雙胞胎組學習完整 64 字元解碼表（0 衝突、64 條全覆蓋）；⑥ 以自訂表解碼 + AES-256-ECB 解密後，config 與 barrage 明文皆完整 JSON 解析，金鑰與字母表雙驗證完成，其後全量掃描（§6.5）一次到位。

前序失敗的根因（事後確認）：金鑰候選嘗試（§7 第 1 項）實際上測過該字串的 raw bytes，但因不知道自訂字母表、密文在解碼階段即已錯誤，首區塊驗證全滅，故金鑰雖在候選集中仍被排除——這是本次破解最主要的延誤來源。動態側另行驗證：Frida 動態 hook 多個候選解密進入點（xtk Rch/`0x60c110`、vmk processBlock 候選、gik helper 等）全程未觸發（Dart 內聯克隆 + 動態分派使靜態定位的進入點不直接被呼叫），最終以靜態證據（PP 參照 + 雙胞胎代數）定論，未依賴動態 hook。

---

## 8. 選型裁決（依三項準則）

| 準則 | OMOFUN（確數） | Lanerc（可取得範圍） | 裁決 |
|---|---|---|---|
| 老番數量 | **6,705 部**（2000 年前 907、2010 年代 2,573；81% 完結） | 3,667 部（2000 年前僅 132、日漫僅 58；2010 年代 1,466） | OMOFUN 勝（確數） |
| 新番更新速度 | 週更新權威清單 63 部/週（快照波動 63–72）；版本節奏快（1.1.79 於 2026-12-19） | 週更新權威清單 73 部（> OMOFUN 63）；class_20 年份切片計 2026 年新增 267 部 | Lanerc 微勝 |
| 互動率（彈幕/評論，彈幕尤重） | 評論中位數 3、EP1 彈幕中位數 1、42.2% EP1 零彈幕、最新集彈幕中位數 0、53.1% 最新集零彈幕——長尾幾乎無互動 | EP1 彈幕中位數 103（日漫 115）、評論中位數 16（日漫 19）、EP1 零彈幕僅 6.8%——確數碾壓，非推估 | **Lanerc 壓倒勝**（依權重決定性） |

穩定性補充：OMOFUN 為封測/快速迭代路線（官網公告明言觀看/下載部分功能與廣告綁定，免費體驗受限），迭代快但穩定性與權益變動風險較高；Lanerc 發布頁多鏡像（v./tv./lanerc.app 同頁）容錯較佳，版本迭代較慢（1.0.8）。兩站皆為非官方平台，功能（下載/彈幕發送）多綁定登入與廣告權益。

**最終選擇：以彈幕互動為第一優先，選 Lanerc（v.lanerc.app）**——理由是彈幕權重最高，而 OMOFUN 的全量數據顯示其彈幕生態是「少數熱作有量、中位數趨近於零」的結構，且老番目錄的互動已實質停滯（2000 年前 EP1 彈幕中位數 0）。若改以老番完整度為首要，答案翻轉為 OMOFUN（6,705 部對 3,667 部，2000 年前 907 對 132）。金鑰取得後的全量確數（§6.5）已證實上述權重不變：Lanerc 老番目錄確實明顯小於 OMOFUN（尤其 2000 年前），但彈幕/評論互動的量級差距（EP1 中位數 103 對 1）遠大於目錄差距所能彌補——原結論由「規模推估」升級為確數背書，方向不變。

---

## 9. 限制與未決事項

1. **兩站統計皆為快照**：Lanerc 為 2026-12-28 全量掃描（3,667 部）、OMOFUN 為 2026-12-26 快照（6,705 部），目錄與互動數隨時間變動，跨站比較以各自快照為準。
2. **Lanerc 種子來源未確證**：彈幕物件無時間欄位（id/bcolor/position/second/content），無法做 §5.1 的時間/ID 單調性檢驗；old/new 雙層計數已確證（§5.3、§6.5），但 old 層的來源平台與匯入方式無證據定論。
3. **兩站關係細節之單方性**：原站長被抓、賣數據、域名註冊人等（見 §1.8），屬一方說法或未公開查證，不列為已證事實。
4. **OMOFUN 數據為快照**：2026-12-22～26 快照，目錄與互動數會隨時間變動（12-23 與 12-26 兩次全掃：6,704→6,705 部、週更新 72→63 部）。
5. **OMOFUN 彈幕計數定義**：EP1 與「最新集」兩點計數（全集加總未枚舉；不作集數倍數推估）。
6. **研究範圍**：僅就公開介面與自有裝置上的 APK 作分析，未繞過付費牆取得內容。
7. **資料保存**：調查期間裝置暫存檔案曾被系統清理遺失，OMOFUN 原始資料已於 WSL 備份（`/root/work/omo_results/`，見附錄 D），重跑結果互證一致；本文 §4.1 年份分佈即由該 catalog 逐筆複核。

---

## 附錄 A：OMOFUN gRPC 介面完整清單（由 libapp.so 字串提取）

- `app.bootstrap.v1.AppBootstrapService`：GetBootstrapConfig, ListAnnouncements, GetPlaybackAdConfig, CheckAppVersion, AllocateClientKey
- `content.v1.ContentService`：ListVods, SearchVods, GetVodDetail, BatchGetVodSummaries, ListCategories, ListCategoryHighlights, ListHotVods, ListRankingVods, ListRecommendedVods, ListTopics, GetTopicVods, GetWeekUpdate, GetVodPlayUrl, EnterVod, LeaveVod, GetVodViewerCount, ParseResource, ParseResourceV2, ParseTvResource, StartPlaybackAd
- `danmaku.v1.DanmakuService`：ListBullets, SendBullet, ListBlockedWords, AddBlockedWord, DeleteBlockedWord
- `comment.v1.CommentService`：ListComments, ListReplies, GetCommentContext, CreateComment, CreateReply, DeleteComment, UpdateReaction
- `vodcoin.v1.VodCoinService`：GetVodCoinSummary, ListCoinSquare, ListVodCoinContributors, CoinVod
- 其餘：`user.v1.UserService`（登入/註冊/訪客系列）、`signin.v1.SignInService`、`welfare.v1.WelfareService`、`favorite.v1.FavoriteService`、`community.v1.CommunityService`、`watchparty.v1.WatchPartyService`、`watchhistory.v1.WatchHistoryService`、`emote.v1.EmoteService`、`avatarstore.v1.AvatarStoreService`、`notification.v1.NotificationService`、`shop/recharge/privilege/quiz/feedback/report/moderation/adbonus/tracking/pulse` 等
- 介面速查：代理 `127.0.0.1:<動態埠>`（明文 HTTP/2）→ 上游 `trans.gavhscnmj.cc:9091`（TLS 釘鎖）；proxy 模式（UUID request-id + `x-dm233-proxy-*`）用於 ListVods/bootstrap；legacy 模式（`legacy-hpbXXXXXXX-X`）用於詳情/彈幕/評論/搜尋。`ListVods` req f1=1, f3=year, f5=sort, f7=page_size(≤50), f8=cursor；`GetVodDetail` req f1=vid, resp f17=評論數；`ListBullets` req f1=vid, f2=集標籤, f3/f4=起訖 ms, f5=limit；`ListComments` req f1='vod', f2=vid, f5=20, f6=page, f7=3, f8=1, f4=游標；`SearchVods` req f1=關鍵字；`GetWeekUpdate` 空請求。

## 附錄 B：Lanerc REST 端點清單（由 libapp.so 字串 + SSL 捕獲）

- 資訊：`/app/config`、`/app/home`、`/app/week`、`/app/rank`、`/app/health?sign=`（明文 `{"status":true}`）
- 內容：`/app/vod/filter`（page/class_id/vod_class/year/sort_by）、`/app/vod/search`（keyword）、`/app/v2/vod/{id}`
- 播放：`/app/v2/play`（POST protobuf）、`/app/v2/guest/play`、`/app/v2/guest/captcha`、`/app/v2/guest/credential`、`/app/proxyx4x`
- 互動：`/app/chat/barragev2?vid=&vod=`、`/app/chat/comment?vid=&page=`、`/app/chat/sendbarrage`、`/app/chat/sendcomment`、`/app/report/barrage`、`/app/report/comment`
- 用戶：`/app/user/{login,register,info,like,uplike,coins,mail,getcode,forgotpwd,forgotcode,question,setgroup,addpoint,welfare}`（`/app/v2/user/register`、`/app/v2/user/register/code`）
- 介面速查：主機 `api777.jngaoke.cn`（DoH + TXT 備援）；簽名 `sign={ts}-{rand6}-{md5}` 伺服器不驗、PC 無 sign 可直取；回應 `{"code":201,"data":"<自訂Base64>"}`，內層 AES-256-ECB（金鑰與字母表見 §6.4；區塊重複指紋：barrage 3,106 區塊中 182 個重複值）。

## 附錄 C：Lanerc 原生映像與 Hook 位址速查

- 原生映像（libjgccxf 解密後，3.4MB）：AES S-box @0x2C7E18 一帶、SM4 S-box @0x2C0EB0 一帶、ChaCha 常數 @0x2B4EE0 一帶、RCON 表；setkey 進入點皆未在 API 流程中觸發（JGuard 自我解密用途）：AES 內部函式 RVA `0x2400e4`（key 在 x2、長度在 w1）、AES wrapper `0x2400cc`、SM4 setkey `0x20eb8c`、ChaCha init `0x185a84`。
- libflutter SSL hook（RVA，Ghidra VA 需減 0x100000）：`ssl_reset_error_state @0x812b68` → `SSL_write @0x813d64` / `SSL_read @0x813558`，共同呼叫者 ProcessAllBuffers `FUN_00944ef4`（@0x944ef4）已驗證。
- Dart 層關鍵函式位址（libapp.so 偏移）：單集處理 `0x633ecc`、tvk async closure `0x960628`、qgk `0x632b80`。

## 附錄 D：資料與檔案位置

- OMOFUN 全量掃描腳本與結果（WSL）：`/root/work/omo_results/omo_catalog.jsonl`（6,705 部逐筆複核用）、`omo_vod_stats.jsonl`、`omo_movies_bullets.jsonl`
- 樣本 APK：`C:\Users\YUser\Downloads\omofun_v1.1.79.apk`、`C:\Users\YUser\Downloads\YWQtYXBwOmFkX2RzcF9hcHA6NTYxOTIzMzQzOTpNRVJDSEFOVDpbQkAyZjc1Mjg0ZDoyMjUzNTM1MjMyOTQzOQ==.apk`
- Lanerc 側保存（WSL 工作區 `/root/work/lan/`、`/root/work/lan_out/`、`/root/work/ghidra_proj/`）：SSL 明文擷取（請求參數）、barrage/config 密文樣本（各端點 decoded 長度）、解密映像傾倒（libjgccxf 3.4MB、dex ×6、heap2 1.33GB、heap3 1.87GB）、Ghidra 專案（LanercLibapp 0 函式、LanercFlutter 43,929 函式）、Blutter 傾倒（asm/、pp.txt、objs.txt）；全量掃描結果（WSL）：`/root/work/lan_scan/`（catalog_full.json、details.jsonl、barrage.jsonl、week.json、agg_out.json）
- 兩站關係調查（Telegram 雙邊）：GitHub `hot-YUser/Drafts-Scratchpad-Temp-Backup` commit `b17a103`；主要來源另見 §1.1 群組表與官網/Faq：`https://www.omoo.app`、`https://v.lanerc.app`（＝`https://tv.lanerc.app`＝`https://lanerc.app`）、`https://www.lanercapp.net`、`https://lanerc.com.cn/newsinfo/1070169.html`（Lanerc FAQ）
- 合併前三份原件內容已併入本文（對照見頁首合併說明）
- 本報告：GitHub `hot-YUser/Drafts-Scratchpad-Temp-Backup` 的 `OMOFUN與Lanerc完整合併研究報告.md`；本機同步副本存於 `C:\Users\YUser\Downloads\OMOFUN與Lanerc完整合併研究報告.md`
