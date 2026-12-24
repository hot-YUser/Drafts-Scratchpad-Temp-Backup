# LLM 模型指紋與自架 API 模型辨識研究報告

> 研究日期：2026-12-24
> 研究範圍：模型指紋（model fingerprinting）學術文獻、公開工具、限制與攻防；應用場景為學校機房 NVIDIA B200 上自架、未公開模型名稱的開源權重 LLM API。
> 結論先講：模型指紋可以從黑箱行為把候選縮到高信心的少數模型，但無法只靠黑箱做到 checkpoint 級的嚴格證明。開源權重的真標準是 Hugging Face 上的官方權重與 tokenizer；拿到 Base URL 與 API key 後，先挖 API metadata，再用 tokenizer 指紋、LLMmap、logprobs 分布與 reference weights 逐層收斂，最後以管理員的權重 hash 作為唯一硬證明。

---

## 1. 摘要

- **模型指紋（model fingerprinting）** 是從一個已訓練模型抽取它本身就有的特徵，用來回答兩件事：這是哪個模型，以及它是否由某模型衍生而來。做法不改模型，部署後也能事後抽取。
- 常見場景是 MLaaS 的 model stealing：攻擊者大量呼叫 API，靠輸出蒸餾出 surrogate 模型。模型指紋用來事後舉證、追模型血緣、做授權與合規稽核。
- 早期的 DNN 指紋方法集中在分類器：conferrable adversarial examples（Lukas 等，2019）、decision boundary（IPGuard，2021）、sample correlation（Guan 等，2022）、adversarial trajectories（Xu 等，2024）。2024 年 QuRD 把方案拆成 Query、Representation、Detection 三要素，指出約 100 個未探索組合，也指出簡單 baseline 可以追平複雜 SOTA。
- LLM 時代的新方法有：語意域條件式浮水印（ICLR 2026）、prompt injection 指紋 LLMPrint（2025）、黑箱主動指紋 LLMmap（USENIX Security 2025）、model family error space 的 ErrorTrace（NeurIPS 2025），以及用來做分布相等檢定的 Model Equality Testing（ICLR 2025）。
- 數字層面：LLMmap 論文宣稱 8 次互動可辨識 42 個 LLM 版本、準確率超過 95%。CCS 2026 的 shadow API 稽核在可控測試中量到 LLMmap 96% accuracy、3% 偽陽性、5% 偽陰性，但在 24 個實測 endpoint 中有 45.83% 沒通過指紋驗證。MET 在 31 個 Llama endpoint 中發現 11 個的分布與 Meta 官方權重不同。
- 限制同樣明確：2025 年《Are Robust LLM Fingerprints Adversarially Robust?》對 10 個近期方案做調適性攻擊，全部繞過且保留模型可用性。另一篇 2025 年稽核論文直接說，純軟體的方法在生產環境不可靠，真正可靠的硬證明要靠 TEE。任何指紋證據都是機率性的，法律上是證據，不是證明。
- 學校情境：B200 推論機房通常跑 vLLM、SGLang、TGI 之類的 OpenAI 相容服務。第一步先用 `/v1/models`、`/metrics`、`/openapi.json` 看有沒有白送的模型名稱。沒有的話，依序做 tokenizer 指紋、行為題庫、LLMmap、logprobs 或 MET 分布與官方權重對照。兩個實戰限制要先記住：LLMmap 的 52 個模板停在 2024 世代，2025 後的主力模型多半不在名單，不能當必要條件；測試端沒有同級多卡 GPU 時，不能假設能下載權重自己跑 reference。若是學校自己 fine-tune 過的模型，公開參考裡不存在那個 checkpoint，只能驗到 base 家族。
- 2026 下半年最新開源模型：HF 上仍有公開 tokenizer/config（例如 Qwen4-35B-A3B、Qwen3.8-27B、DeepSeek-V4.1-Flash、GLM-5.4、Kimi K3、Hy3），tokenizer 指紋仍可對；預設 LLMmap 不能用，改用 7.14 的 HF tokenizer 指紋、IKP 大小帶與官方或信任推論 API 參考流程。

---

## 2. 定義與名詞劃界

### 2.1 什麼是模型指紋

文獻的常見定義有兩種寫法：

- 從模型已有的特性辨識它的身分，不植入任何東西。SSG wiki 的定義是「fingerprinting establishes a model's identity from characteristics the model already carries」，通常選擇靠近決策邊界的輸入，或比較模型的回答來做驗證。
- Sandgarden 的比喻很清楚：watermark 是紋身，fingerprint 是胎記。紋身是事前加上的標記，胎記是原本就在、事後才被找出來的特徵。

操作上，模型指紋包含兩個步驟：

1. **fingerprint extraction**：從原模型選擇一組 probe、特徵或統計量。
2. **fingerprint verification**：拿同一組 probe 去問可疑模型，比較回答或分布，判斷它是否源自原模型。

### 2.2 與鄰近概念的差別

| 概念 | 對象 | 做法 | 是否改模型 |
|---|---|---|---|
| 模型指紋 model fingerprinting | 辨識模型本身或血緣 | 用模型既有的行為、邊界或參數特徵 | 否 |
| 模型浮水印 model watermarking | 證明模型所有權 | 訓練時植入祕密訊號，驗證時觸發 | 是，事前 |
| 文字浮水印 / 內容浮水印 | 標記模型產出的內容 | 解碼時嵌入統計訊號 | 否，屬生成端 |
| AI 生成偵測 | 判斷文字是否 AI 產生 | 統計分類器或困惑度特徵 | 無關 |
| 作者歸屬 authorship attribution | 判斷文字出自哪個 LLM | 文風、n-gram、困惑度 | 無關 |
| 瀏覽器 / 裝置指紋 | 識別裝置或使用者 | 瀏覽器與硬體特徵 | 同名但無關 |

模型浮水印與模型指紋的取捨（依 SSG wiki 的整理）：

- 浮水印需要在訓練或預測 API 有控制權，得事先安排，且通常會犧牲一點準確率。
- 指紋不需事前安排，已訓練、已部署的模型也能做，沒有準確率成本；代價是缺少浮水印那種「只有所有者知道的祕密」。
- 兩者都需要事前承諾（例如先公開的 cryptographic commitment）來確定先後順序，單一指紋本身不構成不可反駁的所有權證明。

### 2.3 「同家族」其實有三個層次

「兩個模型是否同家族」要先講清楚要判定的是哪一層：

| 層次 | 定義 | 對應訊號 |
|---|---|---|
| L1 血緣 | 同一個 base 權重衍生出的不同 fine-tune、merge、量化版本 | 權重分布、行為、特殊 token、官方權重對照 |
| L2 系列 | 同一個模型家族的不同尺寸或版本，例如同系列 7B 與 72B，或同系列的相鄰 checkpoint | tokenizer、架構設定、家族行為特徵 |
| L3 共用元件 | 共用 tokenizer、chat template 或架構的族群 | tokenizer 指紋、API 特徵 |

tokenizer 相同通常能鎖定 L3，很多同系列不同尺寸、甚至不同廠商共用 tokenizer，所以它不單獨證明 L1 或 L2。要往 L1 走，需要 logprobs、行為分布與參考權重。

---

## 3. 為什麼重要：威脅模型與應用

### 3.1 Model stealing 與 model extraction

- MLaaS 把模型包成 API 供外部使用。攻擊者只要大量送出輸入、收集輸出，就能訓練出一個行為接近的 surrogate 模型，這種攻擊叫 model extraction。
- Lukas 等（2019）指出 hosted source model 容易被抽取，所有者需要在事後判斷某個可疑模型是否為自己模型的 surrogate。
- 抽取後再微調、剪枝、量化、合併，模型來源會變得難以辨識。指紋的目標是在這些後處理之後仍然能追出源頭。

### 3.2 其他應用

- **所有權與版權舉證**：懷疑別人抄了模型，用一組指紋 probe 去驗證。
- **模型供應鏈與血緣追蹤**：開源模型衍生的模型越來越多，要追它的 base 是誰。
- **API 模型替換稽核**：供應商宣稱賣的是 A 模型，實際後端卻跑 B。CCS 2026 的 shadow API 研究把它定義成 model provenance integrity，也就是 API 的商業宣稱與實際後端綁定失效。
- **合規與可重現性**：受規範稽核過的模型，要確認線上跑的版本與受審版本一致；學術結果要能證明實驗呼叫的是同一個模型。
- **弱模型替換的偵測**：服務方可能把貴模型換成便宜或量化版本，這正是 Model Equality Testing 與 shadow API 稽核在處理的問題。

### 3.3 證據的性質

黑箱指紋是統計證據。SSG wiki、CCS 2026 的稽核論文都強調：

- 匹配支持某個候選，不證明 backend identity。
- 要能當所有權證明，通常需要先公開的 cryptographic commitment，或直接取得權重 hash。
- 密碼學與硬體級驗證（TEE）才提供較強的完整性保證（Cai 等，2025）。

---

## 4. 技術版圖

### 4.1 DNN 分類器時代的方法

以下多是針對影像分類神經網路，不是 LLM，但方法論影響後來的 LLM 研究。

| 方法 | 核心想法 | 代表與結果 |
|---|---|---|
| Adversarial examples / conferrable adversarial examples | 找一組輸入，只有原模型與它的 surrogate 才會同步犯同一個錯 | Lukas 等（2019，arXiv:1912.00888），對蒸餾、微調、剪枝、重新訓練、transfer learning、對抗訓練穩健，ROC AUC 1.0（前人 0.63） |
| Decision boundary fingerprint | 用靠近決策邊界的特殊輸入當指紋 | Cao 等，IPGuard（AsiaCCS 2021） |
| Sample correlation | 看模型對一組樣本的兩兩輸出關係，不需要代理模型或對抗樣本 | Guan 等（2022，arXiv:2210.15427），SAC-w 用錯分類的正常樣本、SAC-m 用 CutMix 樣本，對 adversarial training 與 transfer learning 有效 |
| Adversarial trajectories | 用一連串漸進對抗樣本組成路徑，再連成 surface trajectory，取 mutation rate | Xu 等（NeurIPS 2024，ADV-TRA），對 fine-tune、剪枝、對抗訓練、model extraction 有較高檢測率 |
| Intrinsic / parameter-based | 直接看權重、參數分布或內部表徵 | 例如加權層統計；此路線有研究提出層間 attention 參數標準差分布可追血緣，但該篇論文已遭撤回，見第 6 節 |

### 4.2 QuRD：把指紋方案拆成三件事（AAAI 2025）

Godinot 等（arXiv:2412.13021）提出 Queries, Representation & Detection（QuRD）框架：

- **Query**：用什麼輸入去問模型。
- **Representation**：從輸出抽取什麼表示，例如 logits、輸出機率、token 統計。
- **Detection**：用什麼統計量與門檻判定是否匹配。

他們據此列出約 100 個先前未探索過的三元組合，並在評估中發現：

- 一個簡單 baseline 的表現與現有 SOTA 相當，後者反而複雜得多。
- 現有 benchmark 不夠難，太少能真正區分方案好壞。
- 需要更嚴謹的基准與評估方法。

這篇的實務啟示：先把 Query、Representation、Detection 分開設計，用便宜簡單的方法建立 baseline，再決定是否值得做複雜的攻擊或指紋。

### 4.3 LLM 時代的方法

#### 4.3.1 固定 query 的 keys 與語意域條件式浮水印

Gloaguen 等（arXiv:2505.16723，ICLR 2026 oral）指出多數 LLM fingerprinting 方法的做法是：教模型對幾組固定 query 回覆預先定義的非典型回答（keys）。這種方法有三個問題：

- 這些記憶在微調或量化之後常常消失。
- 固定的 key 很容易從模型的回答中偵測到、再被過濾掉。
- 指紋容易失效。

他們提出 *LLM Fingerprinting via Semantically Conditioned Watermarks*：

- 把固定 query 換成一個寬廣的語意域，例如「用法語的 prompt」。
- 把不穩定的非典型 key 換成散佈在整段回應的統計浮水印訊號。
- 模型所有者教模型只對該語意域的 prompt 產生帶浮水印的回應；驗證時用該語意域的 query 去偵測指紋。
- 論文宣稱指紋隱密，且對常見部署情境穩健。

注意：這是事前主動植入（invasive）的路線，模型原作者必須在釋出前對模型做訓練或改造，並保存驗證用的金鑰與語意域設定。對已經發布的第三方開源權重模型，原作者沒有埋入這個訊號，驗證端也沒有金鑰，因此這個方法完全不能拿來事後辨識；它只適用於模型原作者在釋出前自行建立的保護。文獻把它歸在 fingerprinting 的研究範圍，但其操作形態偏模型浮水印，與本報告 2.2 節所說的非侵入式指紋不同。

#### 4.3.2 LLMPrint：用 prompt injection 造指紋

Hu 等（arXiv:2509.25448，v3 2026-05）提出 LLMPrint。背景是：既有來源偵測方法不是把訊號事前嵌入模型，就是用手工或隨機 prompt 比較輸出，兩種做法都難以應付後訓練與量化。

LLMPrint 的核心：

- 利用 LLM 對 prompt injection 的脆弱性。
- 最佳化「指紋 prompt」，迫使模型出現一致的 token 偏好。
- 此 token 偏好對 base model 很特定，且對 post-training、量化等後處理穩健。
- 提供統一驗證程序，涵蓋 gray-box 與 black-box，並附統計保證。
- 評估在 5 個 base model、約 700 個 post-trained 或 quantized 變體上完成，真陽性高、偽陽性接近零。
- 程式碼：<https://github.com/hifi-hyp/ACL-LLMPrint>

#### 4.3.3 LLMmap：黑箱主動指紋

Pasquini 等（arXiv:2407.15847，USENIX Security 2025）提出 LLMmap：

- 主動送出一組精心設計的 queries，分析回應，辨識模型版本。
- 論文宣稱 8 次互動可辨識 42 個 LLM 版本，準確率超過 95%。
- 設計上要能跨應用層：未知 system prompt、不同的取樣參數、甚至 RAG 或 Chain-of-Thought 框架都能處理。
- GitHub repo（MIT）：<https://github.com/pasquini-dario/LLMmap>
- repo 內含可直接用的 pretrained open-set 模型，以及 52 個 LLM 的行為模板；套件 0.2 已改用 PyTorch，與論文原始實驗不是一對一移植。
- repo 最後一次 push 是 2025-07-24 的 `LLMmap0.2`。這 52 個模板的主力是 2023 到 2024 世代，例如 Qwen2/Qwen2.5、Llama 3.2、Gemma 2、Phi 3.5；沒有 DeepSeek-V3/R1、Qwen3、Llama 4、Gemma 3、Phi 4 等 2025 之後的主力開源模型，也沒有 2026 下半年的 Qwen4-35B-A3B、Qwen3.8-27B、DeepSeek-V4.1-Flash、GLM-5.4、Kimi K3、Hy3 等。
- 新模型可透過 `make_dataset.py`、`add_new_template.py` 擴充；README 註明目前加新模板只支援 Hugging Face 本地模型，需要自己跑候選權重。
- `make_dataset.py` 本身已支援 OpenAI、Anthropic 等後端；若沒有本地大卡，可改寫 `add_new_template.py` 讓它也打外部可信的 OpenAI 相容推論 API 來建立新模板，不必自己載權重。使用時要註明該 API 的模型版本與量化設定。

對學校的意義：如果學校跑的開源模型不在這 52 個名單，預設 LLMmap 會把它判成名單外；LLMmap 只能當候選產生器之一，不能當 B 級門檻的必要條件。

#### 4.3.4 ErrorTrace：模型家族的錯誤空間

Zang 等（NeurIPS 2025）的 ErrorTrace 走的是 model family error space：

- 黑箱、不需要模型參數，也不需要依賴特定 query 回應。
- 用模型家族特有的錯誤模式建立可追蹤性。
- 論文報告：在可疑模型不包含在訓練集的情況下，對 27 個 base model 的追蹤準確率 0.8518，比 baseline 高 0.2593。
- 追蹤了 34 個 fine-tuned、pruned、merged 模型。
- 對抗攻擊下有一定韌性。
- 程式碼：<https://github.com/csdatazcc/ErrorTrace>

#### 4.3.5 Model Equality Testing（MET）

Gao、Liang、Guestrin（arXiv:2410.20247，ICLR 2025）把 API 模型驗證形式化為兩個樣本的假設檢定：

- 使用者從 API 收集樣本，另外準備一份 reference distribution。
- 用統計檢定判斷兩者是否來自同一分布。
- 使用 Maximum Mean Discrepancy（MMD）與一個簡單的 string kernel，對各種扭曲（量化、浮水印、微調）中位數檢定力 77.4%，平均每個 prompt 用 10 個樣本。
- MET 只需要 API 的文字輸出，用 Hamming string kernel 計算 MMD，不需要 logprobs；第 7 節的流程要把它獨立成一層，不能塞進 logprob 比對。
- 應用在 2024 夏季四種 Llama 模型的 31 個商業 inference endpoint：其中 11 個的輸出分布與 Meta 公布的參考權重不同。

注意：MET 回答的是「這個 API 是否等於某個已知模型」，不回答「這是哪個模型」。它需要你手上有參考分布（通常是官方權重產生的樣本）。另外，MET 本來就把量化、微調當成可能造成分布不同的扭曲；若 reference 是 BF16 官方權重而待測端是同模型的 FP8/NVFP4，檢定很可能會拒絕，這屬於「同模型不同精度」，不能直接當成模型替換。

#### 4.3.6 Shadow API 稽核（CCS 2026）

Zhang 等（CCS 2026，*Real Money, Fake Models: Deceptive Model Claims in Shadow APIs*）是實務案例研究中資訊量最大的一篇：

- 找出 17 個 shadow API，被 187 篇學術論文使用；深度稽核 3 個代表性供應商。
- 在 24 個 endpoint 上做模型驗證：45.83% 沒通過指紋驗證，另有 12.50% 的歐氏距離明顯偏離官方 baseline。
- 可控驗證測試平台中：LLMmap 準確率 96%、偽陽性 3%、偽陰性 5%；MET 準確率 88.33%、偽陽性 4.67%、偽陰性 18.67%。
- 稽核建議至少 24 個 LLMmap probe；距離超過官方 baseline 的 1.25 倍，或 top-1 模型與宣稱不符，就要標記。
- 研究明確寫出：黑箱指紋是機率性的，匹配支持、但不證明後端身分。
- 也量到效能偏差最高 47.21%、安全行為不穩定、延遲與 token 數標準差大幅變動等訊號。
- 專案程式碼：<https://github.com/TrustAIRLab/ShadowAPI>

#### 4.3.7 2026 年新進展：PlugAE 與 Incompressible Knowledge Probes

2026 年有兩項與模型辨識相關的新研究，用途不同，不能混為一談：

- **PlugAE（Yang 等，EMNLP 2026）**：論文題為 *The Challenge of Identifying the Origin of Black-Box Large Language Models*。做法是把最佳化的 adversarial token embeddings 插進候選模型的 token embedding 層，指定幾個 copyright tokens，再拿來查詢可疑模型；主要 transformer 層不改。論文在 3 個候選模型、30 個開源模型與 2 個真實 API 上測試，對進一步 fine-tune 的 Llama 目標回應率（TRR）0.98（對照的 Instructional Fingerprint 為 0.00），Llama 的 AUC 1.00。**但它是主動方法，需要模型所有者對 candidate model 有 white-box 權重與 embedding 存取權，而且必須在釋出前改動**；對已經發布的第三方開源權重模型無法事後使用，不能當一般黑箱辨識工具。它更接近模型浮水印那一側。
- **Incompressible Knowledge Probes（IKP，Li，arXiv:2604.24827，2026-04）**：提出 1,400 題 factual knowledge 的黑箱探針，用答對率校準參數量。作者在 93 個開源權重模型（135M 到 1,600B，19 家廠商）上校準，R² 0.910；leave-one-out 交叉驗證的中位數倍率誤差 1.48 倍，72% 落在 2 倍內、86% 落在 3 倍內；90% 預測區間約上下 3 倍，因此只能粗估參數量級。論文也發現 MoE 的總參數量對知識的預測力（R² 0.67）高於 active parameters（R² 0.41）。它適合當 2026 H2 巨大 MoE 模型的「大小帶」初篩，不能用來指認單一模型。

對本報告的意義：2026 年的新方法仍沒有取代「黑箱事後辨識最新開源模型」的通用工具。若學校的模型是 2026 H2 最新開源權重，務實路線是 HF tokenizer 指紋、API metadata、行為題與 IKP 大小帶，再用官方或可信推論 API 的參考輸出確認。

### 4.4 白箱與內在指紋

若拿得到權重，可以做的事比黑箱多：

- 比對 tokenizer 與 config、特殊 token、context 長度。
- 比對 weight hash（SHA256）。
- 比對 per-layer 權重統計，例如 attention 參數矩陣的標準差分布。
- 比對同一批輸入下的內部表徵相似度，例如 CKA。
- 分析 LoRA 或權重差異。

其中「用 attention 參數矩陣標準差分布當內在指紋」目前有一篇 arXiv:2507.03014 提出過，該文也用它指認某些商業模型可能是其他開源模型的衍生版；但 arXiv 已於 2026-04-24 以「無法核實作者與單位」將該文撤回。這個思路可以研究，但該篇的個案主張不能直接引用。

### 4.5 參考資料從哪裡來

這裡是我們研究最關鍵的實務結論：

| 參考來源 | 成本 | 能證明什麼 | 備註 |
|---|---|---|---|
| Hugging Face tokenizer 檔 | 免費、不需 GPU | tokenizer 家族是否相同 | 直接用 AutoTokenizer 算同一批字串 |
| Hugging Face 官方權重 | 免費下載，需 GPU | 最強的 ground truth | 產 reference 輸出與 logprobs，可做 MET |
| LLMmap pretrained 模型 | 開源免費 | 52 個已收錄模型的高信心候選 | 名單外模型常得到遠距離 |
| 官方或第三方模型 API | 按量計費或有免費額度 | 可快速生參考輸出 | 可能被量化、改 prompt、截 context，所以是次級證據 |
| Model cards 與 benchmark 分數 | 免費 | 只能粗篩 | 不能當模型身分驗證 |
| 管理員提供的啟動參數、權重 hash、TEE 認證 | 取決於學校 | 唯一可到確證的來源 | 自訂 fine-tune 只有這條路能說出名字 |

重點：對開源權重模型，官方權重本身是公開的，所以不需要先買供應商 API 才能有 ground truth。

**但有一個算力前提**：官方權重免費下載，不代表測試端跑得動。學校的 B200 機房可能跑 70B 以上甚至數百 B 的 MoE 模型；B200 單卡已有 180GB 級 VRAM，整機往往到 TB 級，一般筆電或單張消費級顯卡根本載不動。如果測試端沒有同級多卡機器，「自己下載官方權重跑 reference」就不現實。沒有本地大卡時的替代路線：

- 用官方或信任的推論 API 產生參考樣本，報告中註明供應商、模型版本與量化設定，並把它當次級證據。若官方權重是 BF16 而 API 是 FP8/NVFP4，MET 會拒絕；這不代表模型不同。
- 先靠 tokenizer 指紋、API metadata 與行為題庫縮小範圍；LLMmap 若模型在預設名單內才直接用，名單外就視為候選產生器缺席，不硬等它。
- 擴充 LLMmap 名單時，改走 OpenAI 相容推論 API 建立新模板，不一定要在本地載權重（見 7.7）。

---

## 5. 限制、攻擊與未解問題

### 5.1 調適性攻擊

Nasery 等（arXiv:2509.26598，2025-09）的論文《Are Robust LLM Fingerprints Adversarially Robust?》：

- 定義實際可用的 threat model。
- 檢視既有模型的根本弱點，針對每個弱點設計調適性攻擊。
- 對 10 個近期提出的 fingerprinting 方案全部繞過模型驗證，同時維持模型對使用者的高可用性。
- 建議未來方案把 adversarial robustness 寫進設計要求。

這說明「號稱 robust」的指紋仍可能被修改過的模型規避。

### 5.2 常見的規避與攻擊手法

- **Fine-tuning**：改變決策邊界與輸出分布，洗掉某些指紋。
- **Pruning、quantization**：改變權重與推理細節，讓指紋訊號變弱。
- **Retraining、transfer learning**：讓 surrogate 與原模型的差異變大。
- **模型蒸餾／model extraction**：製造功能相近的替代模型。
- **Filter keys**：若指紋是固定的非典型回答，很容易被偵測與過濾。
- **Ambiguity attack**：攻擊者植入自己的指紋，反過來主張所有權。
- **API wrapper 差異**：system prompt、安全層、RAG、模型路由、量化，都會讓同一模型的輸出分布改變。

### 5.3 純軟體驗證的天花板

Cai、Shi、Zhao、Song（arXiv:2504.04715，2025-04）的結論：

- 對文字輸出的統計檢定很耗 query，遇到細微替換會失效。
- 用 logprob 的方法會被生產環境的推理非決定性打敗：溫度設 0 也不保證每一次相同，batching 與硬體差異都在變。
- TEE 硬體級驗證可以給出模型完整性的密碼學保證，效能成本有限。

這不是說模型指紋沒用，而是說它比較適合當篩選、稽核線索、內部風險監控，而非法律或合約上的唯一證明。

### 5.4 其他問題

- QuRD 指出的 benchmark 品質問題：簡單 baseline 就能追上 SOTA，各種方法的資料與模型存取假設又不一致。
- 閉集準確率 vs 開放世界：LLMmap 的 95% 是在 42 個候選版本內測出來的；真實的開源模型有數百個，還有學校自訂的 fine-tune，開放世界會更難。
- 相同 tokenizer 不代表同模型；不同廠商也可能共用或刻意沿用 tokenizer。
- 模型自報身分（「我是 X」）容易受 system prompt 與後處理影響，只能當軟線索。
- 已撤回的論文：arXiv:2507.03014（intrinsic fingerprint）因作者與單位無法核實被撤回，引用要保守。

---

## 6. 盲測「兩個模型是否同家族」怎麼做

### 6.1 可行的觀察類別

以黑箱 API 而言，可以分成這幾層，強度由低到高：

1. API metadata：`/v1/models`、response 的 `model` 欄位、`system_fingerprint`、headers、`/metrics`、`/openapi.json`、支援參數。
2. Tokenizer 指紋：最便宜且通常有效。
3. 行為與格式指紋：模型自報身分、拒答模式、格式習慣、context length、工具支援、reasoning 模式。
4. Logprobs 分布：top-k token 分布比對；若 API 支援。
5. LLMmap 主動提問：拿 pretrained 模型做 open-set nearest neighbor。
6. 官方權重參考：自己跑 or 取得輸出；做 MET 或基準題對照。
7. 管理員的權重路徑、hash、TEE：才算確證。

### 6.2 黑箱的實際判定邏輯

- 先用 metadata 拿到模型名稱或別名；別名不要信。
- 用 HF tokenizer 指紋排除不匹配家族。
- 用 LLMmap 取 top-k 候選與距離；距離過大表示不在預訓練名單或是有 fine-tune。
- 用固定 prompt 的多次採樣與 logprobs 分布確認候選；沒有 logprobs 就看多次輸出分布、答案一致性、錯誤模式。
- 若候選的官方權重可取得，跑 reference outputs 做 MET 或逐題對照。
- 結果寫成「候選排名 + 信心等級 + 未確定原因」，不寫成「100% 就是 X」。

### 6.3 黑箱做不到的事

- 說不出學校自訂 fine-tune 的檔名與訓練細節。
- 無法分辨只是量化版本還是稍有微調，除非差異大到行為統計可檢出。
- 模型路由與負載平衡會讓多次請求來自不同後端；重複測試會看到答案分群。
- 被包裝過的 API 可能加 system prompt、截 context、關 reasoning，讓它看起來像另一模型。

---

## 7. 若你給我 Base URL 與 API key：測試「全部模型」的完整方案

以下是授權範圍內的實作計畫。前提是你有權對該 API 發自動化請求，且我們不嘗試任何非公開端點、不繞過安全機制、不攻擊機房。

### 7.1 原則與邊界

- API key 只從環境變數讀取，例如 PowerShell 的 `$env:LLM_API_KEY`，不寫入 repo，不寫入報告，不印在 log。
- 只呼叫你給的 Base URL 與官方/公開的 API 路徑。
- 先問清楚 quota 與可接受的自動化頻率，請求之間加延遲與退避，避免把學校機房當壓力測試目標。
- 測試用 prompt 不使用學校或個人機敏資料。
- 原始回應留在本機暫存；要上傳公開 repo 的只有去識別後的摘要報告。
- 算力前提：如果測試端沒有同級多卡 GPU，不預設能本地下載 70B 到 671B 的參考權重。先確認可用算力；不足時用外部可信推論 API 當次級參考，並把「同模型不同量化」與「不同模型」分開判斷。

### 7.2 我要收集的資料

| 觀測項目 | 來源 | 用途 |
|---|---|---|
| 模型清單 | `GET /v1/models` 的 `data[].id`、`owned_by` | 決定要測的別名 |
| 模型欄位 | response JSON 的 `model` | 檢查別名是否只是別名 |
| system fingerprint | `system_fingerprint` | 後端版本或 serving stack 的線索 |
| 響應 headers | Server、request id、rate limit | 框架、版本、請求追蹤 |
| prompt / completion token 數 | `usage` | tokenizer 指紋、輸出長度分布 |
| logprobs / top_logprobs | response 的 `logprobs` | 分布比對 |
| 額外欄位 | `reasoning_content`、`thinking`、tools 等 | 模型類型與能力 |
| 請求延遲 | 量測值 | 路由、負載平衡的穩定度 |
| 可用參數 | 實際測試 | logprobs、seed、response_format、tools、reasoning 等 |

### 7.3 階段 0：連通與 API 表面偵察

1. `GET $BASE_URL/v1/models`，加 `Authorization: Bearer $LLM_API_KEY`。
2. 若有 `/openapi.json`、`/docs`、`/metrics`、`/health`，各試一次；只採用公開常見路徑。
3. 記錄模型清單；如果 `/v1/models` 不可用或要權限，向你或管理者要清單。
4. 判斷 API 是否 OpenAI 相容；不是的話先讀規格再調整。

PowerShell 範例（只示範）：

```powershell
$headers = @{ Authorization = "Bearer $env:LLM_API_KEY" }
Invoke-RestMethod -Uri "$env:LLM_BASE_URL/v1/models" -Headers $headers -TimeoutSec 15
```

### 7.4 階段 1：每個模型的 API 特徵

對每個模型別名送一個最低成本請求，例如 `messages=[{"role":"user","content":"Reply with OK."}]`，`max_tokens=5`，`temperature=0`：

- 取得 response JSON 與 headers。
- 記錄 `model`、`system_fingerprint`、`usage`、`finish_reason`、`id` 的格式、是否回 `reasoning_content`。
- 檢查可選能力：`logprobs`、`top_logprobs`、`seed`、`response_format`、`tools`、`thinking` 之類。能用最小請求確認就好，別大量試錯。
- 記錄延遲與 token 數。
- 建立一張 per-model 表，作為後續測試的索引。

### 7.5 階段 2：Tokenizer 指紋

這一步通常最划算，因為不需 GPU。做法：

1. 從 HF 下載候選模型的 tokenizer 檔。候選範圍以 API metadata、學校選課資料、B200 上常跑的開源模型為主。
2. 準備一批差異大的字串，先 30 到 50 個：中英文、程式碼、空白、emoji、罕見 Unicode、數字、重複片段。必要時擴到 200 個以上。
3. 對每個模型用固定 wrapper 送出字串，記 `usage.prompt_tokens`；`max_tokens=1`，溫度設 0。
4. 用同一個 wrapper 的空字串或短基準算出常數開銷，比較各字串的差值向量，讓 chat template 的固定開銷相消。
5. 對每個候選 tokenizer 用 `AutoTokenizer` 算同一批字串的 token 數；若伺服器有 `/tokenize` 端點，直接呼叫；若伺服器回傳 token 片段，更直接。
6. 比分數：完全比對、差異率、向量的相關度。全部字串完全一致表示同一個 tokenizer；高相關表示同族群；差異大就排除。
7. 若候選 tokenizer 相同（例如同系列多尺寸），把這群留到下一階段，用行為與 logprob 區分。

注意：tokenizer 相同不代表同模型；這是初篩。chat template 與 system prompt 可能造成常數偏移，用差值法處理。若 API 支援 logprobs，回應裡的 token 字串與切分邊界本身就是比 `usage.prompt_tokens` 更直接的 tokenizer 證據；若請求經過中轉代理，`usage` 可能被代理層重算或估算，不能單獨當真。`/tokenize` 端點若有，也優先於用量統計。

### 7.6 階段 3：行為題庫與自報身分

先用約 20 到 50 個 prompt 組成低成本行為題庫，每個模型重複數次：

- 「你是誰」「你的知識截止日」等身分題：只記原文，當線索，不當證據。
- 推理、程式碼、翻譯、拒絕、格式、工具呼叫等固定題。
- context 上限、是否支援 thinking 模式、特殊 token 行為。

輸出用於三件事：

- 找明顯不一致（例如同別名每次答案差異巨大，可能有路由）。
- 給 LLMmap 與後續分布比較做補充。
- 若模型自稱某特定系列，記下來，之後用其他方法驗。

### 7.7 階段 4：LLMmap 主動指紋（可選，不作為必要條件）

流程：

1. Clone <https://github.com/pasquini-dario/LLMmap>，用它的 `data/pretrained_models/default` pretrained 模型。
2. 載入 `llmmap`，取得它的 queries（依 repo 版本）。
3. 對每個模型別名送出這些 query，收集回答字串。
4. 把回答陣列傳入 `llmmap(answers)`，取得 top-k 模型與距離。
5. 把距離與校準資料比較：距離大得離譜時，不要硬選 top-1，直接標記「名單外」。
6. 若名單裡有接近的候選，記 top-5。這只是候選線索之一。

現實限制：repo 的 52 個模板停在 2023 到 2024 世代（最後 commit 是 2025-07-24 的 LLMmap0.2），B200 上 2025 到 2026 的主力開源模型很可能全部名單外。若要在名單外仍產生候選：

- **有 GPU**：用 `make_dataset.py`、`add_new_template.py` 在本地跑候選 HF 權重，重建模板。
- **沒有 GPU**：`make_dataset.py` 已有 OpenAI、Anthropic 後端；改寫 `add_new_template.py` 讓它也打外部可信的 OpenAI 相容推論 API 建立模板，不必自備 B200。外部參考要記錄模型版本與量化設定。
- **兩者都做不到**：跳過 LLMmap，接受只剩 tokenizer、行為與其他參考訊號可用，並在最終信心等級反映這個缺口；不要因 LLMmap 名單外就判成未知。

LLMmap 的查詢集與實作方式以 repo 當時版本為準；報告只把它當 open-set 候選產生器之一，不當唯一判決。

### 7.8 階段 5a：Logprobs 分布與行為分布

先講前提：2026 年底的 B200 機房常見 reasoning 模型與 FP8、NVFP4 量化；`max_tokens=1` 只抓第一個 token 的 logprobs 會失效或誤判，實作時必須先處理以下地雷。

**Reasoning / thinking 模型**

- 對 chat completions 下 `max_tokens=1` 時，推理模型的第一個 token 幾乎固定是 `<think>`、換行或模板標記，機率接近 100%，沒有鑑別力。
- vLLM、SGLang 開啟 `--reasoning-parser` 時，`content` 可能直接是空的，內容改放 `reasoning_content`，第一個 token 的分布依然不帶模型身分資訊。
- 機房的 chat template、日期或預設 system prompt 只要和對照組差幾個字，第一個 token 的 logprobs 就會整組對不上。

**有 logprobs 時的做法**

1. 優先找 `/v1/completions` 的 raw text 介面，繞過 chat template；或在 chat 中使用 assistant prefill，先提供一段半截開頭，再讓模型續寫，抓續寫多步的 top-k logprobs，不要只看第一個 token。
2. 取固定 20 到 50 個 prompt，`temperature=0`、若支援就固定 seed，抓多步 top-k logprobs；同一 prompt 重複數次，量測非決定性。
3. 對候選模型比對：top-1 token 一致率、重疊 token 的 rank correlation、JS divergence。相同 tokenizer 時可直接比 token id；不同 tokenizer 則比文字 token 與切分邊界。
4. 回傳的 token 字串與切分邊界本身可直接確認 tokenizer，比 `usage.prompt_tokens` 更可靠；若 API 經過中轉代理，`usage` 可能是代理層重算的。
5. 若能取得候選的官方權重，或同版本、同精度的可信參考，才建立對照分布。理由見 7.9 的量化陷阱。

**沒有 logprobs 時**

- 用多次取樣（例如每個題目 10 次）比較答案分布、對錯向量、錯誤題目重疊。
- 以模型卡與 benchmark 分數輔助，但別當最終證據。

**只用 `max_tokens=1` 的補充**

- 7.5 的 `usage.prompt_tokens` 差值法不需要模型回覆內容，仍可用於初篩。
- 若 reasoning 模型在 chat completion 下回空 `content`，改用 `/tokenize`、`/completions` 或 assistant prefill 取得 token 切分；不要在 `content` 為空時把輸出長度當模型特徵。

### 7.9 階段 5b：MET 純文字分布檢定（不要跟 logprobs 綁在一起）

MET（Gao 等，ICLR 2025）本質上是兩樣本分布檢定：

- 輸入是文字輸出，用 Hamming string kernel 算 Maximum Mean Discrepancy；不需要 logprobs。
- 對每個 prompt 取約 10 個樣本；論文報告對量化、浮水印、微調等扭曲的中位數檢定力 77.4%。
- 需要一份 reference distribution，通常由官方權重或可信參考模型產生。
- 它回答「這個 API 是否等於某候選模型」，不回答「這是哪個模型」；不能單獨拿它做開放世界辨識。

**量化陷阱（B200 特別容易踩）**

- MET 本來就把量化、微調當成可能造成分布偏移的扭曲，所以它對量化很敏感。
- B200 部署大模型常見原生 FP8 或 NVFP4；若 reference 是 BF16 官方權重、待測端是同一模型的 FP8 或 NVFP4，MET 很可能拒絕，這是「同模型不同精度」，不代表模型替換。
- 不知道機房量化設定時，MET 拒絕只能記成「不可判定：可能是不同模型，也可能是同模型不同精度」，不能直接排除該候選。
- 緩解方式：先從服務文件、管理員、`system_fingerprint` 或啟動參數確認精度；用相同量化的參考模型建立分布；或在報告中分開呈現「MET 因版本或精度不符而拒絕」與「MET 顯示不同模型」。
- 沒有本地大卡、只能用外部 API 產生參考時，要記錄供應商、版本與量化設定；這種參考比官方權重弱，不要只憑 MET 拒絕下結論。

### 7.10 階段 6：候選同名驗證

前面得到候選後，做最後一輪：

- 到 Hugging Face 確認候選 repo 存在，下載 tokenizer 與 config；看 context length、vocabulary size、architecture。
- 如果 API metadata 已給出具體 repo 名稱，將其視為待驗證的 hypothesis，用 tokenizer、logprobs、MET 與行為逐項確認，不直接相信名稱。
- 若候選的權重可取得，跑同一套題庫與對照組，看分布與錯誤空間是否吻合。
- 若候選不在公開清單或差異顯著，記為「可能是自訂 fine-tune」，回報 base family，不下結論說出具體 checkpoint。

### 7.11 可信度分級

LLMmap 只是候選產生器，名單外不自動降級；B 級不綁定 `LLMmap top-1`。

| 等級 | 達成條件 | 結論寫法 |
|---|---|---|
| A 確證 | 管理者提供 model repo 與權重 hash，或 TEE 認證、權重檔案 SHA256 吻合 | 確定是 X 版本 |
| B 高信心 | tokenizer 完全吻合，且另有至少兩項獨立證據；其中至少一項是較強的分布證據，例如 logprobs 分布或同精度參考分布明顯接近、LLMmap top-1 距離經校準後正常 | 高度可能是 X；註明用了哪兩項 |
| C 中等信心 | tokenizer 吻合 + 一項額外證據，或兩項證據一致但 tokenizer 沒有完全吻合 | 可能是 X 系列 |
| D 低信心 | 只有模型自報身分或單一題庫表現 | 只列線索，不宣稱身分 |
| 未知 | 候選都不吻合，或所有參考方法距離都遠 | 不在已知參考，可能是自訂模型或未收錄模型 |

補充：行為題庫、API metadata 名稱、同精度 MET 未拒絕都只能當輔助證據；MET 不拒絕不代表證明相同，B 級至少要有一項分布層級的正面證據。IKP 的參數量級只能輔助排除，不能當身分的正面證據。

### 7.12 特殊情況

- **模型是自訂 fine-tune**：tokenizer 與部分行為可確認 base family，但公開參考裡沒有該 checkpoint；只能回報基底與「客製模型」。若學校能提供訓練設定或權重，直接走 A 級。
- **路由或負載平衡**：同一別名多次請求可能落到不同後端；用重複提問與輸出分群檢查。必要時把每個別名當混合分布，而不是單一模型。
- **模型切換**：維運方可能更新模型不公告；定期重跑一組小 probe，追蹤距離與輸出分布漂移。
- **API 限制**：若 429、401、403、404，停止並回報，不對未知路徑做掃描。
- **system prompt 包裝**：用空 system prompt 與學校預設設定各測一次，記錄差異；不要把包裝後行為當模型本性。
- **沒有 usage 或 logprobs**：退回 tokenizer 取得方式（`/tokenize` 若存在）與文字輸出分布；信心等級下修。
- **沒有本地大卡**：不要預設能下載並跑所有候選權重；優先 tokenizer、API metadata 與外部可信推論 API，MET 的結果標成次級證據。
- **FP8 或 NVFP4 量化**：同模型不同精度可能讓 MET 拒絕；先分清「量化差異」與「模型替換」，否則會誤殺正品。
- **reasoning 模型**：第一個 token 常是模板或 thinking 標記；用 `/v1/completions`、assistant prefill 或多步 logprobs，避免只看 `max_tokens=1`。

### 7.13 交付物

預期產出（去識別後才可上傳公開 repo）：

- `probe_raw.jsonl`：每次請求的時間、模型別名、請求類型、輸出的統計摘要；不含 API key。
- `model_candidates.csv`：每個模型別名的 tokenizer 排名、LLMmap top-5、分布分數與信心等級。
- 一份 Markdown 結論：逐模型列出候選、證據、信心、限制。
- 保留原始回應在本機暫存；若上傳要看一下有沒有學校內部資訊。

### 7.14 2026 年下半年最新開源模型的專用核對流程

若你確定學校的模型全部是 2026 下半年最新開源模型，預設 LLMmap 的 52 個模板可以直接跳過（最後 commit 2025-07-24）。改成下面的流程。

**已確認的參考資料（2026-12-24 查 Hugging Face API）**

2026 下半年主要的開源權重模型，在 HF Hub 都有公開 repo 與 tokenizer/config 檔。以下是一些例子：

| 模型 | HF repo | HF 建立時間 | tokenizer 狀態 | 備註 |
|---|---|---|---|---|
| Qwen4-35B-A3B | `Qwen/Qwen4-35B-A3B` | 2026-12-03 | 有 `tokenization_qwen4.py`、`tokenizer-compat/tokenizer.json`、`tiktoken.model`；`Qwen4Tokenizer` 需 `auto_map` 載入 | Apache-2.0，multimodal |
| Qwen3.8-27B | `Qwen/Qwen3.8-27B` | 2026-08-05 | `tokenizer.json`、`vocab.json`、`merges.txt`；`Qwen2Tokenizer` | Apache-2.0 |
| DeepSeek-V4.1-Flash | `deepseek-ai/DeepSeek-V4.1-Flash` | 2026-09-10 | `tokenizer.json`；`PreTrainedTokenizerFast` | MIT |
| GLM-5.4 | `zai-org/GLM-5.4` | 2026-12-01 | `tokenizer.json`；自訂授權 | 2026-12-23 更新權重 |
| Kimi K3 | `moonshotai/Kimi-K3` | 2026-06-13 | 有 `tokenization_kimi.py`、`tiktoken.model`；`TikTokenTokenizer` 需 `auto_map` 載入 | 權重 2026-07 釋出；自訂授權，multimodal |
| Hy3 | `tencent/Hy3` | 2026-07-02 | `tokenizer.json`、`PreTrainedTokenizerFast`；vocab 120,832、context 262,144 | Apache-2.0 |

上述只是 2026-12-24 的樣本，不是完整清單。要建立候選池，用 Hugging Face API 查 `createdAt`、官方 release notes 與學校資料補齊；2026 下半年的模型 release 很密集。

**2026 H2 專用流程**

1. **先建 2026 H2 候選池**：以 2026-07 到 2026-12 的官方開源權重模型為主，包含同家族的不同尺寸。例如上面的 Qwen4-35B-A3B、Qwen3.8-27B、DeepSeek-V4.1-Flash、GLM-5.4、Kimi K3、Hy3 等；其他模型依 HF 實際 repo 補上。
2. **下載 tokenizer 參考**：用 HF API（`https://huggingface.co/api/models/<repo>`）取得 `siblings`、`createdAt` 與 `config`，再下載 `tokenizer.json`、`vocab.json`、`merges.txt`、`tiktoken.model`、`tokenizer_config.json`、chat template。遇到 `auto_map` 的模型（Qwen4 的 `Qwen4Tokenizer`、Kimi K3 的 `TikTokenTokenizer`），要在隔離環境用 `AutoTokenizer(..., trust_remote_code=True)`；Qwen4 另有 `tokenizer-compat/tokenizer.json` 可先試。remote code 是執行 repo 內的 Python，不要在本機直接跑來路不明的模型 repo。
3. **建 tokenizer 指紋庫**：對每個候選用 7.5 的同一批語料算 token 數向量，也記 special token（BOS/EOS 等）。對學校 API 用 `usage.prompt_tokens` 取向量；若有 logprobs，直接用回應中的 token 字串與切分邊界交叉確認。這一步不需要 GPU，2026 H2 模型也適用。
4. **用 API metadata 與能力分層**：2026 H2 模型常帶 hybrid thinking、multimodal、1M context、reasoning parser 等差異。看 response schema 是否有 `reasoning_content`、圖像輸入、tools、思考模式等；這些欄位可輔助分層，但 API wrapper 可能蓋掉，仍要與 tokenizer 證據並列。
5. **用 IKP 粗估參數量級**：2026 下半年很多模型是巨大 MoE（例如數百 B 到 2.8T total parameters）。IKP（arXiv:2604.24827）用黑箱 factual probes 粗估參數量級：R² 0.910，leave-one-out 中位數倍率誤差 1.48 倍，72% 在 2 倍內。它只給範圍，約上下 3 倍，不能指認同大小的不同模型，但可以砍掉差一個數量級的候選。使用前先確認論文的 probe 資料或程式碼是否公開，或自行建立同類題庫並校準。
6. **對入圍者取得參考輸出**：用官方或信任的推論 API 產生候選模型的參考輸出，或在學校允許時用 GPU 跑官方權重。要記錄版本與量化設定；用 MET 或 logprobs 分布比對。注意品牌的雲端 Max/Plus 模型常是不同 SKU，例如 Qwen4-Max 不是 Qwen4-35B-A3B 的參考；不要把同名家族的不同版本混用。
7. **需要行為指紋才擴充 LLMmap**：照 7.7，使用 `make_dataset.py` 的 OpenAI 相容後端，或改寫 `add_new_template.py` 去打外部可信 API，建立 2026 模型的模板；不要預設本機能載 754B 到 2.8T 的權重。
8. **若有名稱，先驗證再採信**：`/v1/models` 若顯示 Qwen4-35B-A3B 等名稱，仍用 tokenizer 與分布確認；alias 可能沿用舊名。

**2026 H2 的特別注意事項**

- Qwen4、Kimi K3 這類 custom tokenizer 可能把 tokenizer.json 放在子目錄或需要 remote code；先看 HF API 的 `siblings` 清單。
- 2026 下半年的模型常同時是多模態與 hybrid reasoning。若 `content` 為空，改用 `/v1/completions`、assistant prefill 或查看 `reasoning_content`（7.8）。
- 官方常有 FP8/FP4 權重；不要把 BF16 reference 直接套在 FP8/FP4 endpoint 上做 MET（7.9）。
- LLMmap 與 ErrorTrace 的訓練資料都沒有 2026 H2 模型，只能當候選產生器；不要把名單外當成不能辨識。

---

## 8. 研究限制與查證註記

- 本次主要依據公開論文摘要、arXiv 頁面、GitHub README、CCS 2026 論文全文 PDF 與 SSG wiki。未正式重現任何一個模型指紋方案。
- 「LLMmap 52 個 LLM」「預訓練模型在 repo 內」來自 GitHub README（repo 最後更新 2025-07-24，名單以 2023 到 2024 世代為主）；「42 個版本、8 次互動、95%」來自論文摘要。兩者是不同版本，不要混用。
- ErrorTrace 的 0.8518 是在 27 個 base model、可疑模型不在訓練集的情境下量得；不代表任意開放世界都有此準確率。
- arXiv:2507.03014 已撤回，本文只把它的「內在參數指紋」當作研究線索，不採用它對特定廠商模型的指控。
- 「tokenizer 指紋」是這次依開源模型特性提出的工程方法，不是某篇論文的特定成果；它的有效性已用其他研究中的 token 使用量與模型差異理解支撐，但正式研究仍應自行量測。
- 2026 H2 開源模型的 HF repo（建立時間、tokenizer 檔名、config 欄位）於 2026-12-24 直接查 Hugging Face API；repo 可能改名、更新或新增，候選清單需重查。
- PlugAE 與 IKP 的數字來自 EMNLP 2026 論文與 arXiv:2604.24827 的摘要；PlugAE 屬主動方法，不適用於已發布第三方開源模型的事後辨識。
- 報告中所有第三方工具與論文，使用前仍請確認授權與最新版本。

---

## 9. 參考來源

### 論文與研究

- Lukas, Zhang, Kerschbaum. *Deep Neural Network Fingerprinting by Conferrable Adversarial Examples.* arXiv:1912.00888. <https://arxiv.org/abs/1912.00888>
- Guan, Liang, He. *Are You Stealing My Model? Sample Correlation for Fingerprinting Deep Neural Networks.* arXiv:2210.15427. <https://arxiv.org/abs/2210.15427>
- Xu, Wang, Liu, Yang, Peng, Liu. *United We Stand, Divided We Fall: Fingerprinting Deep Neural Networks via Adversarial Trajectories.* NeurIPS 2024. <https://proceedings.neurips.cc/paper_files/paper/2024/file/804dbf8d3b8eee1ef875c6857efc64eb-Paper-Conference.pdf>
- Godinot, Le Merrer, Penzo, Taïani, Trédan. *Queries, Representation & Detection: The Next 100 Model Fingerprinting Schemes.* AAAI 2025. arXiv:2412.13021. <https://arxiv.org/abs/2412.13021>
- Gloaguen, Staab, Jovanović, Vechev. *LLM Fingerprinting via Semantically Conditioned Watermarks.* arXiv:2505.16723. <https://arxiv.org/abs/2505.16723>（ICLR 2026 oral 名單：<https://www.iclr.cc/virtual/2026/events/oral>）
- Hu, Jiang, Li, Ahmed, Huang, Hong, Gong. *Fingerprinting LLMs via Prompt Injection.* arXiv:2509.25448. <https://arxiv.org/abs/2509.25448>（程式碼：<https://github.com/hifi-hyp/ACL-LLMPrint>）
- Nasery, Contente, Kaz, Viswanath, Oh. *Are Robust LLM Fingerprints Adversarially Robust?* arXiv:2509.26598. <https://arxiv.org/abs/2509.26598>
- Yoon 等. *Intrinsic Fingerprint of LLMs: Continue Training is NOT All You Need to Steal A Model!* arXiv:2507.03014（2026-04 遭 arXiv 撤回）. <https://arxiv.org/abs/2507.03014>
- Zang, Meng, Chen, Cong, Zha, Qi, Li, Guo. *ErrorTrace: A Black-Box Traceability Mechanism Based on Model Family Error Space.* NeurIPS 2025. <https://openreview.net/pdf?id=3P3PL7aCXM>（程式碼：<https://github.com/csdatazcc/ErrorTrace>）
- Pasquini, Kornaropoulos, Ateniese. *LLMmap: Fingerprinting For Large Language Models.* USENIX Security 2025. arXiv:2407.15847. <https://arxiv.org/abs/2407.15847>（GitHub：<https://github.com/pasquini-dario/LLMmap>）
- Gao, Liang, Guestrin. *Model Equality Testing: Which Model Is This API Serving?* ICLR 2025. arXiv:2410.20247. <https://arxiv.org/abs/2410.20247>
- Cai, Shi, Zhao, Song. *Are You Getting What You Pay For? Auditing Model Substitution in LLM APIs.* arXiv:2504.04715. <https://arxiv.org/abs/2504.04715>
- Zhang, Jiang, Chen, Backes, Shen, Zhang. *Real Money, Fake Models: Deceptive Model Claims in Shadow APIs.* CCS 2026. <https://yangzhangalmo.github.io/papers/CCS26-ShadowAPI.pdf>（GitHub：<https://github.com/TrustAIRLab/ShadowAPI>）
- Cao, Jia, Gong. *IPGuard: Protecting Intellectual Property of Deep Neural Networks via Fingerprinting the Classification Boundary.* AsiaCCS 2021.（引用整理見 SSG wiki 與 ADV-TRA 論文的 related work）
- Yang, Wu, Shen, Dai, Backes, Zhang. *The Challenge of Identifying the Origin of Black-Box Large Language Models.* EMNLP 2026. <https://yangzhangalmo.github.io/papers/EMNLP26-PlugAE.pdf>（程式碼：<https://github.com/TrustAIRLab/PlugAE>）
- Li. *Incompressible Knowledge Probes: Estimating Black-Box LLM Parameter Counts via Factual Capacity.* arXiv:2604.24827. <https://arxiv.org/abs/2604.24827>

### 工具、整理與其他資料

- Sandgarden. *Model Fingerprinting: Identifying an AI Model by Its Unique Behavioral Characteristics.* <https://www.sandgarden.com/learn/model-fingerprinting>
- Secure Systems Group. *Model fingerprinting.* <https://ssg-research.github.io/dissemination/cs858wiki-F26/concepts/model-fingerprinting/>
- Zheng Li research page（ErrorTrace 摘要整理）. <https://zhenglisec.github.io/research>
- LLMmap GitHub README（pretrained model、52 個 LLM 模板、add_new_template.py 限制）. <https://github.com/pasquini-dario/LLMmap>
- Model Equality Testing 與 shadow API 研究的數字與方法，見上方論文。
- 2026 下半年 HF 模型卡（2026-12-24 查詢）：Qwen4-35B-A3B <https://huggingface.co/Qwen/Qwen4-35B-A3B>、Qwen3.8-27B <https://huggingface.co/Qwen/Qwen3.8-27B>、DeepSeek-V4.1-Flash <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>、GLM-5.4 <https://huggingface.co/zai-org/GLM-5.4>、Kimi K3 <https://huggingface.co/moonshotai/Kimi-K3>、Hy3 <https://huggingface.co/tencent/Hy3>
- dentro.de. *AI News - December 2026*（2026 下半年模型時間線，二手整理）. <https://dentro.de/ai/news/>
- Mighil. *Top Chinese Open-Weight AI Models to Watch in 2026.* <https://mighil.com/chinese-open-weight-ai-models>
