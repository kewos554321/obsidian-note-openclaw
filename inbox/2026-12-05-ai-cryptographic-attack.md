---
date: 2026-12-05
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-05

**今日涵蓋 Sections：**
- 💻 Tech & AI
- 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
- 🔵 Google 動態
- 📈 Markets Overview
- 🏠 台灣房市
- 📊 Watchlist
- 🌍 World News
- 📷 Camera Deals
- 🤿 Dive Gear Deals
- ✈️ Flight Tips
- 📚 Learning — Finance
- 🧩 LeetCode Blind 100
- 📷 Learning — Photography
- 📚 Learning — Tech
- 🎬 Learning — YouTube

---

## 🔥 今日重點 Top Highlights

- **AI 全面殺盤，半導體最慘**：AMD ▼8.01%、NVDA ▼7.81%、ARM ▼7.15%、AVGO ▼6.81%，台股加權 ▼2.57%、日經 ▼2.70%，全球 risk-off。若手上 AI 硬體部位重，今天該檢視的是「是否過度集中」而非追低。
- **GCP 帳單血淚教訓**：Vertex AI 告警延遲 10 小時，20 分鐘燒出 $76K 帳單 → 立刻去 GCP/AWS 檢查 budget alert 的觸發延遲與 quota 上限，這種事發生一次就夠痛（[link](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/)）。
- **Gemini API 支援對話中途更新 system instruction / tools**：對做 agent 產品的人來說是實用新能力，可動態換工具而不丟 context（[link](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)）。
- **12 月採購窗口明確**：相機走「雙12 線上比價 + 12 月下旬光華現金議價」；潛水裝備趁墾丁/小琉球淡季套裝折扣（議價空間比夏天多 10–20%）；機票日本/泰國選 12 月上旬出發可省 30–40%。
- **面試複習**：Minimum Window Substring 的 `formed == required` 技巧是 sliding window 模板核心，順手把 438/567/3 一起刷完。

---

- 💻 **Tech**: AI 重現 NSA 早知的 ECC 攻擊、OpenAI 數學 preprint（4D Poincaré）、LLM 全用 assembly 寫出 C64 3D 遊戲；agent 研究與 reward hacking 論文值得追。
- 🤖 **AI 公司動態**: 只有 Tesla/SpaceX（Cybercab 策略、ASML 機台延遲拖慢 AI 晶片 ramp、Terafab 延遲找夥伴），無 OpenAI/Anthropic 消息。
- 🔵 **Google**: Gemini API 中途更新指令、Antigravity 進 Eclipse、agent token 濫用偵測、MedGemma 2 開源、Ironwood TPU 上 8K 晶片 MoE 訓練實測。
- 📈 **Markets**: 三大指數齊跌，台股 ▼2.57%、日經 ▼2.70% 領跌，亞洲賣壓最重。
- 📊 **Watchlist**: 全員收黑，AMD/NVDA 重挫，Meta/AMZN/GOOGL 相對抗跌；估值數據全 N/A，今天只有價格訊號。
- 🏠 **台灣房市**: 量縮價穩、區域分化，自住鎖定「學區＋捷運/高鐵＋平面車位」，投資轉向租金現金流型產品。
- 🌍 **World News**: 俄核武中心爆炸 5 死、川普力挺黃仁勳稱晶片是「最強武器」、Bolton 因機密資料入獄 6 個月、Nvidia 拖累美股。
- 📷 **Camera Deals**: 通路優劣表＋12 月檔期攻略（雙12、年末光華現金議價、日本代購注意跨區保固）。
- 🤿 **Dive Gear Deals**: 實體店試穿優先、二手調節器/電腦錶必驗保卡，12 月淡季墾丁小琉球套裝折扣最大。
- ✈️ **Flight Tips**: 日本避開 12 月下旬、泰國 12 月上旬為 shoulder、歐洲 12/24 後降價、埃及經 IST/DOH/DXB 最便宜、澳洲 12 月中後最貴。
- 📚 **Learning — Finance**: ROE = 淨利/平均股東權益，>15% 為篩選門檻，但要確認不是靠高槓桿撐出來的。
- 🧩 **LeetCode**: Blind 76 Minimum Window Substring — 可變滑窗＋頻率匹配模板，複雜度 O(|s|+|t|)。
- 📷 **Learning — Photography**: 三軸穩定器 pan/tilt/follow 模式選擇決定

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-05 12:35:56`

#### Hacker News
- [My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/) ⭐332
- [OpenAI: Smooth four-dimensional Poincaré conjecture disproved [pdf]](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf) ⭐120
- [Did AI rediscover a cryptographic attack NSA had known since 2015?](https://an.dywa.ng/ecc.html) ⭐818
- [OpenAI's matrix multiplication paper solved a harder problem in computer science](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/) ⭐119
- [Claude still falls for old jailbreak exploits](https://spectrum.ieee.org/anthropic-ipo-security) ⭐330
- [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐518
- [Make Me a Million-Bench: a benchmark where AIs build companies in the real world](https://andonlabs.com/evals/mmm-bench) ⭐10
- [UBS: 3,302 billionaires now hold almost $20T wealth](https://www.ubs.com/global/en/media/display-page-ndp/en-20261203-bar26.html) ⭐4
- [C64 3D first person game written in assembly by an LLM](https://github.com/needlestack/lest-c64) ⭐111
- [Google sent me to collections: GCP's 20-min AI alert fired 10h late ($76K bill)](https://www.reddit.com/r/googlecloud/comments/1yazk1p/google_sent_me_to_collections_20min_vertex_ai/) ⭐583

#### HuggingFace
- [Copanion: Towards a Trustworthy Autonomous Research Agent](https://huggingface.co/papers/2612.04936)
- [Seeing Through the Glare: A Multi-Source Benchmark and Ocular-Adaptive Pixel MeanFlow for Eyeglass Reflection Removal](https://huggingface.co/papers/2610.10703)
- [ARC3D: Agentic Reconstruction of Complete and Decomposable 3D Environments](https://huggingface.co/papers/2612.02599)
- [IPE: Inverse Physics Engine for Video](https://huggingface.co/papers/2612.06280)
- [Diffusion-Based View Synthesis Revisited](https://huggingface.co/papers/2612.06207)
- [TMin: Efficiently Post-Training Terminal Agents Enables Studying Reward Hacking with Academic Compute](https://huggingface.co/papers/2612.04874)

#### ArXiv
- [Agentic Geometric Perception](http://arxiv.org/abs/2612.06322v1)
- [Linear? Representation? Hypothesis?](http://arxiv.org/abs/2612.06321v1)
- [Learning to Learn Experiential Knowledge](http://arxiv.org/abs/2612.06319v1)
- [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](http://arxiv.org/abs/2612.06318v1)
- [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)
- [Sphere Encoders for One-Step Text-to-Image Generation](http://arxiv.org/abs/2612.06311v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-05 12:36:02`

#### Tesla
- [Musk Says Taxi Life Is Hard. That's Exactly Why Cybercab Might Work.](https://finance.yahoo.com/technology/articles/musk-says-taxi-life-hard-011134461.html)
- [ASML Holding (ENXTAM:ASML) Machine Delay Slows A Major Customer’s AI Chip Ramp](https://finance.yahoo.com/technology/ai/articles/asml-holding-enxtam-asml-machine-001935739.html)
- [Space Exploration Technologies (SPCX) Rethinks Chip Plans As Terafab Delays Force Partner Search](https://finance.yahoo.com/technology/ai/articles/space-exploration-technologies-spcx-rethinks-001739134.html)
- [A SpaceX Deal Could Reward Tesla Shareholders. Here's What to Check.](https://finance.yahoo.com/markets/stocks/articles/spacex-deal-could-reward-tesla-001528573.html)

### 🔵 Google 動態
> `2026-12-05 12:35:59`

#### Google AI Blog
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [3 Gemini holiday trends — and prompts to try](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
- [We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)
#### Google Blog
- [Googlebook’s December update makes organizing, multitasking, and gaming easier.](https://blog.google/products-and-platforms/devices/googlebook/december-2026-update/)
- [Try Pillowfort, an experimental game creation tool built with game creators](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/)
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
#### Google Developers
- [Catch token misuse with Agent Anomaly Detection](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)
- [Bringing Google Antigravity to Your Eclipse IDE!](https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/)
- [How PayerMax lifted checkout conversion by 6.3% and Payment Success Rate by 3.8% with the dynamic Google Pay button](https://developers.googleblog.com/how-payermax-lifted-checkout-conversion-by-63-and-payment-success-rate-by-38-with-the-dynamic-google-pay-button/)
- [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)
- [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-05 12:36:04`

#### Indices
- S&P 500: 7,297.07 ▼1.41%
- 台股加權: 40,963.46 ▼2.57%
- 日經 225: 59,944.73 ▼2.70%

### 🏠 台灣房市
> `2026-12-05 12:36:56`

#### AI 分析
## 台灣房市速報（2026-12-05）

**1. 整體趨勢**
央行選擇性信用管制持續發酵，投資買盤退場、自住剛需當道，整體量縮價穩、區域分化加劇。高總價產品靠地段與稀缺性撐盤，但去化期拉長；租賃市場因買方觀望而需求外溢，店面與整棟出租詢問度升溫。

**2. 值得注意的地區／物件**
- **竹北高鐵特區**：掛牌密集（水林園、鼎藏光明），工程師剛需＋學區支撐，2+1～4房平面車位產品仍是抗跌主力。
- **台北內湖麗湖學區**：3房車位物件釋出，蛋黃區學區宅保值性強，但總價門檻高、議價空間有限。
- **中南部商圈店面／整棟出租**：台中中國醫、高雄新堀江、中壢內壢國小旁透店，租金投報導向，適合現金流型買方。
- **實價登錄高總價帶**：單價27.5～45.7萬/㎡、總價5,700萬～2.97億，大坪數高樓層仍見成交，顯示頂端市場未凍結但集中特定地段。

**3. 給自住者**
優先鎖定學區＋捷運／高鐵＋平面車位的「三有」物件，竹北、內湖這類剛需區議價可談但別追高；善用賣方讓利期，多看多比、鎖定屋主急售案。

**4. 給投資者**
住宅短線炒作空間已壓縮，建議轉向**租金現金流型**（商圈店面、整棟出租、學區套房），並精算投報率與空置風險；高總價產品流動性差，不宜重壓。

**5. 風險提醒**
信用管制與囤房稅2.0效應下，多屋族持有成本上升，槓桿勿過度；留意2027年利率與政策變動，預留現金流緩衝。

#### 591 最新
- [台北市內湖區金湖路《寬悅團隊》Lan｜錢進房屋繼續旺☝麗湖學區湖山雅緻3房車位](https://sale.591.com.tw/sale-detail-21374589.html)
- [台中市北區美德街北區中國醫轉角店面出租轉讓都可談適合美業一樓租金28800](https://rent.591.com.tw/rent-detail-22462503.html)
- [新竹縣竹北市六家五路一段竹北高鐵特區｜富宇水林園｜朝南採光｜2+1房平面車位](https://sale.591.com.tw/sale-detail-21374904.html)
- [新竹縣竹北市勝利一路🛒縣三豐澤好房物件-鼎藏光明-勝利明星學區-4房-獨立平車](https://sale.591.com.tw/sale-detail-21374905.html)
- [台南市中西區五妃街💥乘加兆小琪💥溫馨兩房|生活機能佳|南大商圈](https://rent.591.com.tw/rent-detail-22462525.html)
- [台中市南區學府路中興/忠孝復興☀電梯可貓可租補☀獨洗獨曬☀漂亮大空間☀流理台](https://rent.591.com.tw/rent-detail-22462524.html)
- [高雄市新興區五福二路近中央公園捷運站大立百貨.新堀江金店住整棟只1樓租4萬夾娃可](https://rent.591.com.tw/rent-detail-22462523.html)
- [桃園市中壢區成功路79巷桃園市中壢區成功路內壢國小旁透店整棟出租](https://rent.591.com.tw/rent-detail-22462501.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-05 12:36:31`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 138.81 ▼7.81% |
| Market Cap | $3.35T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.55 |
| Beta | 2.25 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [3 AI Infrastructure Stocks Investors Are Watching Beyond Nvidia Stock](https://finance.yahoo.com/technology/ai/articles/3-ai-infrastructure-stocks-investors-031435599.html) — Simply Wall St.
- [Dow Jones Futures: S&P 500 Breaks Support, Nvidia Delays 10-Q; Four Stocks In Buy Areas](https://finance.yahoo.com/m/2a4af5f2-5e3e-3b8f-a403-909c0670157a/dow-jones-futures%3A-s%26p-500.html) — Investor's Business Daily
- [Eight New Things We Learned From the Jensen Huang Testimony Transcript](https://finance.yahoo.com/m/79527406-43e4-38e6-9e51-093f2e761ba3/eight-new-things-we-learned.html) — The Wall Street Journal

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 451.14 ▼8.01% |
| Market Cap | $739.91B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.79 |
| Beta | 2.54 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs](https://finance.yahoo.com/markets/stocks/articles/nvidia-stock-nvda-dives-over-225209736.html) — TipRanks
- [OpenAI Is Reportedly 20% Behind Its Revenue Target. Here's the Stock With the Most to Lose.](https://finance.yahoo.com/markets/stocks/articles/openai-reportedly-20-behind-revenue-221746894.html) — Motley Fool

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 450.00 ▼3.66% |
| Market Cap | $3.34T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.10 |
| Beta | 1.04 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [CoreWeave borrows like a blue chip as its bonds trade like junk](https://finance.yahoo.com/markets/stocks/articles/coreweave-borrows-blue-chip-bonds-023700275.html) — TheStreet
- [Taking a Tech Giant’s Buyout at 58, He Plans to Wait Until 70 for His Biggest Social Security Check. His Wife, 4 Years Older, Can’t Collect Her Spousal Check Until He Files: The Wait Costs Her $151,200](https://finance.yahoo.com/markets/stocks/articles/taking-tech-giant-buyout-58-003213354.html) — 24/7 Wall St.
- [Nebius Group Maps Out Financing for $45 Billion AI Buildout and 1-Gigawatt Expansion](https://finance.yahoo.com/technology/ai/articles/nebius-group-maps-financing-45-001209318.html) — MarketBeat

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 285.39 ▼2.17% |
| Market Cap | $3.47T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.16 |
| Beta | 1.23 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Google reveals major deadline amid quantum risks](https://finance.yahoo.com/markets/crypto/articles/google-reveals-major-deadline-amid-010000505.html) — TheStreet
- [Standard Chartered revises Bitcoin price targets on AI threats](https://finance.yahoo.com/markets/crypto/articles/standard-chartered-revises-bitcoin-price-000651914.html) — TheStreet
- [Warren Buffett: How He Did It](https://finance.yahoo.com/m/77cb51a3-c2dc-3788-b534-0006350f94b0/warren-buffett%3A-how-he-did-it.html) — Barrons.com

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 254.52 ▼1.65% |
| Market Cap | $2.75T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.48 |
| Beta | 1.50 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Cathie Wood-Led ARK Invest Sells PLTR, AMZN, SHOP, NET Stocks — But Loads Up On This Biotech Company Working On CRISPR Tech](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-led-ark-invest-035912848.html) — Stocktwits
- [Why Amazon fits this portfolio manager's defensive strategy](https://finance.yahoo.com/markets/stocks/articles/why-amazon-fits-portfolio-managers-012519628.html) — TheStreet
- [Micron vs. Taiwan Semiconductor: The Capex Supercycle Is Big Enough for Both. Here’s the Better Buy.](https://finance.yahoo.com/markets/stocks/articles/micron-vs-taiwan-semiconductor-capex-012002073.html) — Motley Fool

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 625.70 ▼0.29% |
| Market Cap | $1.60T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.86 |
| Beta | 1.28 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [CoreWeave borrows like a blue chip as its bonds trade like junk](https://finance.yahoo.com/markets/stocks/articles/coreweave-borrows-blue-chip-bonds-023700275.html) — TheStreet
- [Nebius Group Maps Out Financing for $45 Billion AI Buildout and 1-Gigawatt Expansion](https://finance.yahoo.com/technology/ai/articles/nebius-group-maps-financing-45-001209318.html) — MarketBeat
- [We Found a Use for AI: SEC Filings](https://finance.yahoo.com/m/765dedca-3249-3335-81c4-66dc2101f9b6/we-found-a-use-for-ai%3A-sec.html) — Barrons.com

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 317.18 ▼6.81% |
| Market Cap | N/A |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | N/A / N/A / N/A |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | N/A |
| Beta | N/A |
| 52-Week | N/A – N/A |
| Div. Yield | — |

**Recent News:**
- [Is Broadcom Stock a Buy After OpenAI Reportedly Fell Short of Its Sales Target?](https://finance.yahoo.com/markets/stocks/articles/broadcom-stock-buy-openai-reportedly-040102581.html) — Motley Fool
- [Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs](https://finance.yahoo.com/markets/stocks/articles/nvidia-stock-nvda-dives-over-225209736.html) — TipRanks
- [Here's Why Broadcom Inc. (AVGO) Fell More Than Broader Market](https://finance.yahoo.com/markets/stocks/articles/heres-why-broadcom-inc-avgo-214503218.html) — Zacks

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 161.39 ▼7.15% |
| Market Cap | N/A |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | N/A / N/A / N/A |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | N/A |
| Beta | N/A |
| 52-Week | N/A – N/A |
| Div. Yield | — |

**Recent News:**
- [Nvidia Stock (NVDA) Dives over 7% Despite Praise from Goldman Sachs](https://finance.yahoo.com/markets/stocks/articles/nvidia-stock-nvda-dives-over-225209736.html) — TipRanks
- [Why Arm Holdings Stock Was Falling Today](https://finance.yahoo.com/markets/stocks/articles/why-arm-holdings-stock-falling-213107369.html) — Motley Fool
- [Arm Holdings Stocks Tumble 9.85% as OpenAI Report Hits AI Chip Designers](https://finance.yahoo.com/technology/ai/articles/arm-holdings-stocks-tumble-9-183452347.html) — GuruFocus.com

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 177.92 ▼2.12% |
| Market Cap | $410.41B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.12 |
| Beta | 1.62 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Cathie Wood-Led ARK Invest Sells PLTR, AMZN, SHOP, NET Stocks — But Loads Up On This Biotech Company Working On CRISPR Tech](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-led-ark-invest-035912848.html) — Stocktwits
- [Cathie Wood’s ARK Buys $37 Million in Crypto Stocks, Bitcoin ETF as Market Crashes](https://finance.yahoo.com/markets/crypto/articles/cathie-wood-ark-buys-37-200606597.html) — decrypt
- [Insider Alert: Palantir CTO Dumps $20 Million in Stock](https://finance.yahoo.com/markets/stocks/articles/insider-alert-palantir-cto-dumps-190059980.html) — GuruFocus.com

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 24.53 ▼4.10% |
| Market Cap | N/A |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | N/A / N/A / N/A |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | N/A |
| Beta | N/A |
| 52-Week | N/A – N/A |
| Div. Yield | — |

**Recent News:**
- [Nvidia delays SEC quarterly report as it probes Huang's affairs](https://finance.yahoo.com/technology/ai/articles/nvidia-delays-sec-quarterly-report-013431954.html) — CBS News
- [Nvidia Delays Quarterly Report Due to Material Weaknesses in Internal Controls](https://finance.yahoo.com/m/14345010-3502-377d-a4bf-cf0a2a6a7792/nvidia-delays-quarterly.html) — The Wall Street Journal
- [Nvidia is probing its ex-sales chief for his relationship with a Super Micro exec, and delays 10-Q filing due to weaknesses in internal controls](https://finance.yahoo.com/markets/stocks/articles/nvidia-probing-ex-sales-chief-004515866.html) — Fortune

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 410.65 ▼3.32% |
| Market Cap | $1.62T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.90 |
| Beta | 1.74 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Musk Says Taxi Life Is Hard. That's Exactly Why Cybercab Might Work.](https://finance.yahoo.com/technology/articles/musk-says-taxi-life-hard-011134461.html) — Motley Fool
- [ASML Holding (ENXTAM:ASML) Machine Delay Slows A Major Customer’s AI Chip Ramp](https://finance.yahoo.com/technology/ai/articles/asml-holding-enxtam-asml-machine-001935739.html) — Simply Wall St.
- [Space Exploration Technologies (SPCX) Rethinks Chip Plans As Terafab Delays Force Partner Search](https://finance.yahoo.com/technology/ai/articles/space-exploration-technologies-spcx-rethinks-001739134.html) — Simply Wall St.

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 669.37 ▼1.44% |
| Market Cap | N/A |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | N/A / N/A / N/A |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | N/A |
| Beta | N/A |
| 52-Week | N/A – N/A |
| Div. Yield | — |

**Recent News:**
- [ETF Zoo: Investors Buy the Dip, Bet on Bailouts](https://finance.yahoo.com/markets/stocks/articles/etf-zoo-investors-buy-dip-211844895.html) — etf.com
- [Vanguard Economists See Modest Returns (Only 5% to 8%) for U.S. Stocks in 3 to 5 Years](https://finance.yahoo.com/markets/stocks/articles/vanguard-economists-see-modest-returns-210502408.html) — Motley Fool
- [If You'd Invested $1,000 in VOO 10 Years Ago, You'd Be Holding a Different Fund Today. Here's What Changed.](https://finance.yahoo.com/markets/stocks/articles/youd-invested-1-000-voo-202302755.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2026-12-05 12:36:58`

- [Five killed in explosion at Russian nuclear centre, officials say](https://www.bbc.co.uk/news/articles/c8zx9325q13eo?at_medium=RSS&at_campaign=rss)
- [Trump defends Jensen Huang day after Nvidia CEO's grilling in Congress](https://www.bbc.co.uk/news/articles/cm4gn0k3yl1do?at_medium=RSS&at_campaign=rss)
- [Ex-Trump adviser John Bolton jailed for mishandling classified material](https://www.bbc.co.uk/news/articles/cwvg2ryy4np3o?at_medium=RSS&at_campaign=rss)
- [She spent millions on her ex-husband and his family - then they brutally killed her](https://www.bbc.co.uk/news/articles/cw987pe0mj3go?at_medium=RSS&at_campaign=rss)
- [Russia's claims of Burnham-Macron call 'a new low', say UK and France](https://www.bbc.co.uk/news/articles/ck987p066nllo?at_medium=RSS&at_campaign=rss)
- [Nvidia shares tumble and US markets slide on ongoing AI concerns](https://www.bbc.co.uk/news/articles/cqgm340l8x41o?at_medium=RSS&at_campaign=rss)
- [Botswana Star diamond set for world tour before it is cut up and auctioned](https://www.bbc.co.uk/news/articles/c6j4rlg0ln0jo?at_medium=RSS&at_campaign=rss)
- [Cuba condemns plane dropping leaflets for 'violation' of its airspace](https://www.bbc.co.uk/news/articles/cm894q94xy08o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-05 12:37:07`

#### AI Tips
# 📷 2026年12月5日 攝影顧問日報

## 【購買優惠】台灣相機器材採購指南

#### 各通路優劣分析

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身、記憶卡、腳架 | 到貨快、可刷卡分期；比價後常非最便宜，但退換貨方便 |
| **momo** | 促銷檔期機身/鏡頭組合 | 雙12、年末出清常有「滿萬折千」；注意是否為公司貨 |
| **光華商場** | 鏡頭、二手、配件議價 | 現金價可殺；找有店面的老店（如相機街名店），當場驗貨、測焦 |
| **日本代購** | 日系鏡頭、二手良品 | 日圓匯率甜時划算；**注意保固跨區問題**、水貨維修成本 |
| **二手（DCView、旋轉拍賣、FB社團）** | 鏡頭、副廠配件 | 面交必測：快門數、入塵、對焦、防手震；要求原盒保卡 |

#### 12月檔期實戰建議
- **雙12（12/12）**：momo、PChome 通常有全站折扣，鎖定「購物車先放好、當天比價」。
- **年末出清（12月下旬）**：光華實體店為清庫存，**現金議價空間最大**，適合買上一代機身。
- **日本代購**：12月日本年末特賣＋匯率，若買高單價鏡頭可省 10–15%，但**先確認台灣是否有維修據點**。
- **二手撿漏**：年底換機潮，二手市場供給增加，**12月中下旬議價空間大**。
- ⚠️ 提醒：聖誕/跨年促銷多為「綁贈品」而非真降價，**先查歷史價格**再下手。

---

## 【今日攝影技巧】用「減法構圖」拍出乾淨畫面

**技巧

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-05 12:37:11`

#### AI Tips
# 台灣潛水裝備採購 & 12月實用指南（2026-12-05）

## 一、購買優惠：哪裡買最划算

**實體店（可試穿、售後有保障）**
- **台北**：潛水易購網（南港）、海人潛水、BlueTrend 藍色趨勢 — 防寒衣、調節器試穿試呼吸首選
- **台中/高雄**：潛水貨倉、Ocean Planet 海洋星球、墾丁在地店家（淡季議價空間大）
- **連鎖/品牌代理**：Scubapro、Mares、Cressi 台灣代理經銷商，保固與維修最穩

**線上**
- **PChome / momo**：適合買配件（蛙鞋扣、防水袋、手電筒），比價快
- **蝦皮**：配件便宜但注意水貨/仿品，調節器、電腦錶建議走代理
- **Facebook 社團**：「台灣潛水二手交流」「潛水裝備買賣」— 12月很多人出清換新，二手 BCD、蛙鞋可撿便宜，但**調節器、電腦錶務必要求原廠保卡＋送驗**

**12月季節攻略（重點）**
- **墾丁/小琉球淡季**：東北季風讓北部、東北角停潛，但墾丁、小琉球仍可潛；店家淡季常推「裝備+導潛套裝折扣」，議價空間比夏天大 10–20%
- **年末出清**：12月中下旬店家清年度庫存，防寒衣、舊款電腦錶折扣最多
- **週年慶/雙12**：momo、PChome 雙12 配件類（

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-05 12:37:03`

#### AI Flight Tips — December
# December Flight Deals from Taiwan — Actionable Tips

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: late Dec (Christmas–New Year) is Japan's most expensive window; early Dec (1–15) is off-peak and 30–40% cheaper.
- Book 6–8 weeks out for early Dec; 10–12 weeks for holiday week. Watch Peach, Scoot, and Tigerair Taiwan for TPE–NRT/KIX sales (frequent NT$3,000–5,000 one-ways).
- Sapporo: book 8–10 weeks ahead; ski season peaks late Dec. Check STARLUX and China Airlines winter promo fares.

**Thailand (Bangkok/Chiang Mai)**
- Peak: mid-Dec to early Jan (cool season + holidays); early Dec is shoulder with better fares.
- Book 4–6 weeks ahead — short-haul Asia pricing stabilizes late. Thai Lion Air, VietJet (via SGN), and AirAsia X are cheapest; direct on EVA/China Airlines for ~NT$8,000–11,000 round-trip.
- Chiang Mai: watch AirAsia and Thai Vietjet flash sales; avoid Dec 28–Jan 2 (double pricing).

**Europe (any major city)**
- Off-peak: December is low season (except Christmas markets Dec 1–20 push up Central Europe). Fares drop after Dec 24.
- Book 8–12 weeks ahead. Cheapest routing: China Airlines/EVA direct to AMS/FRA/LHR, or China Eastern via PVG for NT$22,000–28,000 round-trip.
- Watch Christmas-market city deals (Prague, Vienna, Munich) — book by mid-Oct for best fares; last-minute Dec 20+ departures can spike.

**USA (West/East Coast)**
- Peak: Dec 15–Jan 5 (holiday travel) is the most expensive; early Dec and post-Jan 6 are cheaper.
- Book 10–14 weeks ahead for holiday travel; 6–8 weeks for early Dec. Cheapest: China Airlines/EVA direct to LAX/SFO/SEA (~NT$28,000–35,000), or Korean Air/Asiana via ICN for less.
- East Coast: book 12+ weeks; watch Delta/United via Tokyo or Seoul for NT$32,000–40,000.

**Egypt (Cairo)**
- Peak: December is high season (mild weather, Nile cruises) — book early; fares peak Dec 20–Jan 5.
- Book 10–12 weeks ahead. No direct flights; cheapest via Istanbul (Turkish Airlines), Doha (Qatar), or Dubai (Emirates) — NT$30,000–38,000 round-trip.
- Watch Turkish Airlines and Qatar Airways December promos; avoid routing through Europe in holiday peak (higher taxes).

**Australia (Sydney/Melbourne)**
- Peak: mid-Dec to late Jan (summer holidays + Christmas) — highest fares of the year; early Dec is slightly cheaper.
- Book 10–14 weeks ahead for Dec–Jan travel. Cheapest: China Airlines/EVA direct to SYD/MEL (~NT$28,000–35,000), or Scoot/AirAsia via

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-05 12:37:12`

#### 📚 Today's Concept: Return on Equity (ROE)

What it is: Return on Equity (ROE) measures how much profit a company generates for every dollar of shareholder equity, calculated as net income divided by average shareholders' equity. It's essentially the "return on investment" from the perspective of the company's owners.

Why it matters: ROE lets you compare how efficiently different companies convert investor capital into profits, which is useful for spotting well-run businesses. A consistently high ROE often signals a durable competitive advantage.

Example: Suppose Company A earns $2 million in net income and holds $10 million in average shareholders' equity. ROE = $2M / $10M = 20%. That means for every $1 of equity invested, the company produced $0.20 in profit. If a competitor earns the same $2M but holds $20M in equity, its ROE is only 10% — half as efficient with investor money.

Rule of thumb: Look for ROE consistently above 15%, but check the cause — high ROE driven by heavy debt (low equity) can be fragile, so pair it with debt levels before celebrating.

### 🧩 LeetCode Blind 100
> `2026-12-05 12:37:16`

#### 🧩 Blind 100 — 76. Minimum Window Substring [Sliding Window]
**連結:** https://leetcode.com/problems/minimum-window-substring/
> 📅 **Today's Daily Challenge:** #3860 Resulting String After Adjacent Removals [Medium] — Tags: String, Stack, Simulation — https://leetcode.com/problems/resulting-string-after-adjacent-removals/

## 76. Minimum Window Substring

**Problem Type:** Sliding Window (variable-size, with frequency matching)

**Key Insight:** Expand `right` until the window contains all of `t`, then shrink `left` as much as possible while still valid — record the smallest valid window seen. Use a `need` counter (number of distinct chars still required) to check validity in O(1) instead of comparing dicts.

**Approach:**
1. Build `need = Counter(t)` and `required = len(need)` (distinct chars needed).
2. Two pointers `l = 0`, `formed = 0`. Expand `r` across `s`:
   - Decrement `need[c]`; if it hits 0, `formed += 1`.
3. While `formed == required` (window valid):
   - Update best window if `r - l + 1` is smaller.
   - Increment `need[s[l]]`; if it becomes > 0, `formed -= 1`. Move `l += 1`.
4. Return best substring or `""`.

**Python3 Solution:**
```python
from collections import Counter

class Solution:
    def minWindow(self, s: str, t: str) -> str:
        if not t or not s:
            return ""
        need = Counter(t)
        required = len(need)
        l = formed = 0
        best = (float('inf'), 0, 0)  # (length, left, right)

        for r, c in enumerate(s):
            if c in need:
                need[c] -= 1
                if need[c] == 0:
                    formed += 1

            while formed == required:
                if r - l + 1 < best[0]:
                    best = (r - l + 1, l, r)
                lc = s[l]
                if lc in need:
                    need[lc] += 1
                    if need[lc] > 0:
                        formed -= 1
                l += 1

        return "" if best[0] == float('inf') else s[best[1]:best[2] + 1]
```

**Complexity:** Time O(|s| + |t|) | Space O(|s| + |t|) — each char enters/leaves window once.

**Blind 100 Note:** Canonical "variable sliding window with frequency constraint" problem. Teaches the `formed == required` trick (avoids O(k) dict comparison per step) and the expand-then-shrink template. Practice next: **438. Find All Anagrams**, **567. Permutation in String**, **3. Longest Substring Without Repeating Characters**, **340. Longest Substring with At Most K Distinct**.

**Contest Tips:**
- **Edge cases:** `t` longer than `s` → `""`; `t` has duplicates (Counter handles it); single-char `t`.
- **Trick:** Only touch `need` when `c in need` — avoids polluting the counter with irrelevant chars.
- **Common mistake:** Using `need[c] > 0` check on the shrink side *before* incrementing — must increment first, then check `> 0` to know if a required char left the window.
- **Speed:** `Counter(t)` + `enumerate(s)` is faster than manual index loops; avoid `min()`/dict comparisons inside the loop.
- **Don't** rebuild `Counter(s[l:r+1])` each iteration — that's the O(n²) trap interviewers watch for.

### 📷 Learning — Photography
> `2026-12-05 12:37:21`

#### 📷 Today's Concept: Video — Gimbal Operation: Pan, Tilt, Follow Modes

**What it is:** A gimbal's pan, tilt, and follow modes control which axes the motor stabilizes versus which follow your hand movement. Pan/tilt lock the camera's direction (only smoothing), while follow mode lets the camera rotate to track where you point.

**Why it matters:** Mode choice dictates the emotional feel of a shot—locked axes give clean, deliberate reveals; follow mode gives organic, human-like tracking. Wrong mode makes footage feel either robotic or nauseatingly loose.

**How to apply it:**
1. **Pan/tilt lock (all-follow off):** Push the gimbal forward for a straight dolly-in; the camera stays aimed dead ahead. Great for corridors and push-throughs.
2. **Pan-follow (tilt locked):** Walk alongside a subject; the camera pans to keep them framed but won't bob vertically. Ideal for street portraits and walking shots.
3. **Full follow:** Let the gimbal trail your wrist for whip-pans and orbit moves around a subject.
4. **Lead with your body, not your wrist:** Drive movement from your legs and torso; keep arms bent and elbows soft to absorb footsteps.
5. **Add a slight delay:** Set follow speed (in the gimbal app) to medium so moves ease in rather than snap.

**Sony A7C tip:** Enable **Active SteadyShot** (Menu → Shooting → Image Stabilization) only when handheld—turn it **off** on the gimbal to avoid stabilization fighting the motors. Pair with the compact **Sony 20mm f/1.8 G** for balanced, wide cinematic walkthroughs.

**Common mistake:** Death-gripping the handle and steering with the wrist, causing jerky corrections. Relax your grip and let the gimbal do the work—your hand guides, it doesn't force.

### 📚 Learning — Tech
> `2026-12-05 12:37:18`

#### 📚 Today's Concept: Database Indexing Strategies

**What it is:** A database index is a separate data structure (typically a B-tree) that lets the engine locate rows without scanning the whole table. Indexing strategy is choosing *which* columns to index, *what type* of index to use, and *how* to order composite keys to match real query patterns.

**When to use it:** Index columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses on large tables with selective filters. Example: an `orders` table with millions of rows queried by `customer_id` and `created_at` — a composite index on `(customer_id, created_at)` serves both filtering and sorting.

**Example:**
```sql
-- Composite index: leftmost column must match query
CREATE INDEX idx_orders_customer_created
  ON orders (customer_id, created_at DESC);

-- Fast: uses index
SELECT * FROM orders
WHERE customer_id = 42 ORDER BY created_at DESC LIMIT 10;
```

**Gotcha:** Composite index column order matters — `(customer_id, created_at)` won't help a query filtering only on `created_at` (the leftmost-prefix rule). Also, indexes slow down writes and consume storage; don't index every column "just in case."

### 🎬 Learning — YouTube
> `2026-12-05 12:37:24`

#### 🎬 今日主題：攝影Vlog — 攝影後製直播 / 螢幕錄製教學影片的技巧
**類別：** 攝影Vlog

**是什麼：** 攝影後製直播／螢幕錄製教學，是把你在 Lightroom、Photoshop 或剪輯軟體上的操作過程錄下來，搭配旁白講解，讓觀眾跟著學會修圖或剪片技巧。它結合了「教學」與「實作畫面」，是攝影 Vlog 頻道很受歡迎的內容形式。

**為什麼重要：** 教學影片能建立你的專業信任感，觀眾學到東西後更容易訂閱、回流，也比純 Vlog 更容易被搜尋到，是初期衝流量與黏著度的有效題材。

**怎麼做：**
1. 用 OBS（免費）錄螢幕，設定 1080p、30fps，麥克風單獨錄音以利後製降噪。
2. 先用 A7C 拍一段「成品照」或「拍攝現場」畫面當開場，再切進螢幕操作。
3. 事前寫好 3–5 個步驟腳本，邊操作邊講「為什麼這樣調」，不要只念參數。
4. 用 AI 工具（如 Descript、CapCut 自動字幕）快速上字幕、剪掉停頓。
5. 結尾放前後對比圖，並預告下一支教學主題。

**新手常犯的錯：** 全程只錄螢幕、沒有講解邏輯，觀眾看不懂你在幹嘛。避免方法：每個操作前先說「我現在要解決什麼問題」，讓畫面有脈絡。

**延伸 idea：** 「用 A7C 拍一張旅遊照，現場拍 + 回家 Lightroom 後製全流程」——從拍攝到修圖一次講完，同時吃到攝影與旅遊題材。
