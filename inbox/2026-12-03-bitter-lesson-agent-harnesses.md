---
date: 2026-12-03
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-03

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

- **Agent 框架的「苦澀教訓」正在發酵**：兩篇論文直指手刻的 prompt/tool scaffolding 正被通用方法超越。若你在維護 agent framework，客製化編排可能是負債而非護城河。[Freehand arXiv](http://arxiv.org/abs/2612.02442v1) · [The Bitter Lesson Ate Your AI Factory](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/)
- **Google 連發 agent 基礎設施**：Gemini API Tool Retrieval（數百工具省 token）、Vertex AI Agent Retrieval（一個 API call 從文件到引用答案）、以及防 intent hijacking 的 semantic governance policies — 直接對應上面「少寫 scaffolding」的趨勢。[Tool Retrieval](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) · [Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) · [Intent Hijacking](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)
- **AI 硬體資金輪動明顯**：AVGO +5.68%、SMCI +8.43%、ARM +2.76% 領漲，NVDA −2.43%、GOOGL −2.20% 走弱 — 資金從 hyperscaler 轉向 semis/ASIC，對台股供應鏈（TSMC、伺服器 ODM）有讀穿意義。
- **台股與美股背離**：S&P +1.05% 但加權指數 −0.69%，是今天最該盯的訊號 — 留意本地獲利了結或族群壓力。
- **12 月採購窗口開啟**：相機（雙12 PChome/momo 主戰場、光華年底議價）、潛水（淡季議價 + 農曆年前漲價前最後窗口）、機票（歐美/埃及/澳洲建議 2–4 週內鎖票）— 三條線同時進入「現在買比過年前划算」的區間。

---

- 💻 **Tech**: Agent scaffolding 被通用方法取代的訊號明確；coding-agent 設定檔衝突（Context Clash）與多步計畫 guardrail 是兩個可立即套用的實務點。
- 🤖 **AI 公司動態**: Tesla 為主（Cybercab 傳聞落腳 Miami、晶片廠延遲波及 Intel），OpenAI/Anthropic 今日無更新。
- 🔵 **Google**: 四項 agent 相關發表（Tool Retrieval、Agent Retrieval、Intent Hijacking 防護）+ Gemini 4 Live/Translate + Ironwood TPU 8k 晶片 MoE 訓練。
- 📈 **Markets**: 美股 risk-on、台股逆勢回落、日經小漲 — 美台背離為關鍵觀察點。
- 🏠 **台灣房市**: 蛋黃區高總價大樓價格有撐但去化慢，雙北捷運小宅租賃活躍；自住可議價、投資宜「現金流為王」。
- 📊 **Watchlist**: AVGO/SMCI 領漲、NVDA 回檔；估值欄位全 N/A，僅能視為價格/情緒訊號。
- 🌍 **World News**: 烏戰外溢風險（Rubio 北約警告、基輔德國使館受損）、北韓金正恩訪中、南非殯葬詐欺案、美國北極新戰略。
- 📷 **Camera Deals**: 雙12 為主戰場，光華 12 月中下旬議價空間大，日本代購價差 1–2 成但保固要算進去。
- 🤿 **Dive Gear Deals**: 12 月淡季議價好時機，墾丁/小琉球仍可潛、東北角常封潛；防寒衣可撿夏季出清（北部建議 5mm）。
- ✈️ **Flight Tips**: 各航線 12 月皆為旺季，歐美/埃及/澳洲建議 2–4 週內鎖票，日本避開 12/20 後可壓在 NT$8,000 內。
- 📚

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-03 02:22:23`

#### Hacker News
- [Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) ⭐36
- [AI 'Prepping' for the Medium Term](https://anil.recoil.org/notes/ai-prepping) ⭐100
- [B.C. home suspected of hosting North Korean 'laptop farm' raided by RCMP](https://www.cbc.ca/news/canada/north-korea-remote-workers-home-raid-9.7432396) ⭐81
- [GameMaker adopts Godot's AI policy, hoping to establish consistency](https://gamemaker.io/en/blog/gamemaker-ai-contributions) ⭐158
- [Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) ⭐36
- [Code-driven AI illustrations are more useful than images from image models](https://simonwillison.net/2026/Nov/28/code-driven-ai-illustrations/) ⭐424
- [Autostep (YC P26) Is Hiring – AI/Software Engineering Contractor](https://jobs.dover.com/autostep/6464a6d6-7483-4496-83c3-4e373e7b9244) ⭐1
- [Overwhelmed cyber firms turn away hack victims as AI-powered attacks surge](https://www.msn.com/en-us/news/other/ar-AA2ixkub) ⭐40
- [Fortnite is now available on Linux through Proton](https://twitter.com/FortniteStatus/status/2128130519758234032) ⭐14
- [The Bitter Lesson Ate Your AI Factory](https://zmievsa.org/posts/the-bitter-lesson-ate-your-ai-factory/) ⭐295

#### HuggingFace
- [cosmicjellyfish: Fisher-matrix and Monte Carlo forecasts for cosmological surveys in Python and JAX](https://huggingface.co/papers/2611.38546)
- [Context Clash: Prevalence and Limits of Lightweight Detectors for Cross-Tool Coding-Agent Instruction Conflicts](https://huggingface.co/papers/2612.00485)
- [DriveRender: Geometry-Grounded Autoregressive Generative Rendering for Driving Scenes](https://huggingface.co/papers/2611.40556)
- [Policy-Constrained Causal Repair for Tool-Using Agents](https://huggingface.co/papers/2612.00565)
- [Mighty Models, Terrible Teammates](https://huggingface.co/papers/2612.01514)
- [RadContour: Can Frozen Multimodal LLMs Segment 3D Medical Images?](https://huggingface.co/papers/2611.36109)

#### ArXiv
- [Knowing Where Is Not Enough: Evaluating Multimodal Evidence Acquisition in Search Agents](http://arxiv.org/abs/2612.02456v1)
- [Sequence-Level Score Centering Stabilizes Off-Policy LLM Reinforcement Learning](http://arxiv.org/abs/2612.02448v1)
- [WASD: Writing Agents Steer Dreams](http://arxiv.org/abs/2612.02446v1)
- [SpatialPaw: Delegating Spatial Reasoning for Fast, Lightweight Training-Free Agents](http://arxiv.org/abs/2612.02447v1)
- [Freehand: The Bitter Lesson Comes to Agent Harnesses](http://arxiv.org/abs/2612.02442v1)
- [Evaluating Open-Ended Decision-Making with LLM-as-Environment](http://arxiv.org/abs/2612.02437v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-03 02:22:29`

#### Tesla
- [Tesla To Release Cybercab In Miami; Stock Inches Up](https://finance.yahoo.com/m/665f45de-4996-36cc-b628-79b65241baf7/tesla-to-release-cybercab-in.html)
- [Intel Stock Gets Snagged in Report of Delay at Elon Musk’s Chip-Making Operation](https://finance.yahoo.com/m/7f6e8fe1-f46f-39d1-b8e9-0712a2e3ef8b/intel-stock-gets-snagged-in.html)
- [Prediction: This Is What Tesla Stock Will Do the Day a SpaceX Merger Is Announced](https://finance.yahoo.com/markets/stocks/articles/prediction-tesla-stock-day-spacex-172502389.html)
- [Can Prediction Markets Become Interactive Brokers' Next Growth Engine?](https://finance.yahoo.com/markets/options/articles/prediction-markets-become-interactive-brokers-164000063.html)

### 🔵 Google 動態
> `2026-12-03 02:22:27`

#### Google AI Blog
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
- [We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)
- [How Gemini is changing the game for Golden State's organization and fans.](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/)
- [A more tailored Google Search that’s uniquely yours](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/)
- [Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)
#### Google Blog
- [Introducing Gemini 4 Live and Gemini 4 Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/)
- [We’re announcing new energy, infrastructure, and community investments in Columbia County, Georgia.](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/columbia-county-georgia/)
- [6 tips to stay safe online and spot modern advertising scams](https://blog.google/products/ads-commerce/how-to-spot-scam-ads/)
- [4 new updates in the Android 17 December release](https://blog.google/products-and-platforms/platforms/android/android-17-december-2026-release/)
- [December Android Drop: Share moments with tap to share, video maker, and more](https://blog.google/products-and-platforms/platforms/android/android-drop-december-2026/)
#### Google Developers
- [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)
- [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)
- [From Files to Cited Answers in One API Call: Managed Ingestion and SearchDocuments in Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/)
- [Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)
- [How to securely connect internal Cloud Run MCP servers to Gemini Enterprise](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-03 02:22:31`

#### Indices
- S&P 500: 7,421.79 ▲1.05%
- 台股加權: 41,252.01 ▼0.69%
- 日經 225: 60,632.73 ▲0.46%

### 🏠 台灣房市
> `2026-12-03 02:22:59`

#### AI 分析
## 台灣房市速報（2026-12-03）

**1. 整體趨勢**
高總價住宅交易仍以蛋黃區大樓為主，實價登錄單價落在27–46萬/㎡（約89–151萬/坪），顯示精華地段價格支撐力強但成交量收斂；租賃市場則以雙北捷運沿線小宅、可租補物件最活躍，反映高房價下「以租代買」需求持續。

**2. 值得注意的地區/物件**
- **台北市蛋黃區高總價大樓**：信義、大安、中山等區實價單價突破40萬/㎡（約132萬/坪）的物件仍見成交，但總價近3億者去化較慢，買方議價空間浮現。
- **捷運站周邊租賃小宅**：永春、中山國小、台北車站、西門等站點的可租補、寵物友善、代收垃圾物件供給密集，租賃競爭激烈。
- **花蓮吉安收租型透天**：8套房產品訴求投報率，但需留意花蓮地震帶風險與空置率。

**3. 對自住者建議**
優先鎖定捷運沿線中古大樓，利用當前買方市場議價；避開總價過高、單價偏離區域行情的「孤盤」，並確認貸款成數與利率負擔。

**4. 對投資者建議**
高總價住宅短期資本利得空間有限，租金投報率偏低（雙北約1.5–2%）；若布局收租型產品，應聚焦雙北捷運小宅或具都更題材的老屋，並嚴控空置與管理成本。

**5. 風險提醒**
實價登錄高總價樣本數少，易受單一個案拉抬；租賃市場供給增加恐壓縮租金漲幅，投資前應以「現金流為王」為原則，避免過度槓桿。

#### 591 最新
- [台北市信義區忠孝東路五段703巷捷運永春站/可租補/貓咪友善/天然瓦斯/變頻冷氣/台水台電](https://rent.591.com.tw/rent-detail-22447910.html)
- [台北市南港區園區街南港軟體站*中信園區泳池社區全新裝潢採光宅](https://rent.591.com.tw/rent-detail-22447909.html)
- [花蓮縣吉安鄉南山二街近黃昏市場8套房收租透天｜花蓮買房找大為](https://sale.591.com.tw/sale-detail-21360248.html)
- [台北市中山區德惠街中山國小✨可租補✨台水電✨洗脫烘✨乾濕分離✨包裹垃圾代收](https://rent.591.com.tw/rent-detail-22447907.html)
- [台北市大安區復興南路一段忠孝復興*Sogo商圈捷運電梯兩房*報稅入籍*誠可議](https://rent.591.com.tw/rent-detail-22447906.html)
- [台北市大同區長安西路78巷台北車站8分｜近京站｜長安西路｜垃圾代收｜可寵可租補](https://rent.591.com.tw/rent-detail-22447904.html)
- [台北市萬華區貴陽街二段稀有釋出MRT西門*優質社區高樓採光宅*三房改兩房*拎包入住](https://rent.591.com.tw/rent-detail-22447903.html)
- [台北市大安區敦化南路二段科技大樓&六張犁*敦南林蔭全新裝潢3房*入籍*誠可議](https://rent.591.com.tw/rent-detail-22447902.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-03 02:22:44`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 152.62 ▼2.43% |
| Market Cap | $3.68T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.80 |
| Beta | 2.25 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Stock market today: Dow, S&P 500 rise as investors mourn Warren Buffett, AI rally stalls](https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-waver-as-investors-mourn-warren-buffett-ai-rally-stalls-171856624.html) — Yahoo Finance
- [Nvidia CEO live updates: Jensen Huang arrives at GTC amid new subpoena news](https://finance.yahoo.com/markets/stocks/live/nvidia-ceo-jensen-huang-testifies-as-companys-gtc-event-kicks-off-in-dc-143529681.html) — Yahoo Finance
- [Market Chatter: Trump, Nvidia's Jensen Huang Considering Joint Appearance Friday](https://finance.yahoo.com/markets/stocks/articles/market-chatter-trump-nvidia-apos-181132822.html) — MT Newswires

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 465.00 ▲0.28% |
| Market Cap | $762.64B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.12 |
| Beta | 2.49 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [What Just Happened To AMD Stock?](https://finance.yahoo.com/markets/stocks/articles/just-happened-amd-stock-175138583.html) — Trefis
- [Advanced Micro Devices (AMD) Expands AI Push With Helios Rack And New EPYC Servers](https://finance.yahoo.com/technology/ai/articles/advanced-micro-devices-amd-expands-171339512.html) — Simply Wall St.

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 474.40 ▼0.22% |
| Market Cap | $3.52T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.49 |
| Beta | 1.04 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [If You Ran Strategy, What Would You Do?](https://finance.yahoo.com/markets/stocks/articles/ran-strategy-175551379.html) — Trefis
- [Peraton Names Rick Wagner as Chief Growth Officer](https://finance.yahoo.com/technology/articles/peraton-names-rick-wagner-chief-171300608.html) — Business Wire
- [Microsoft Stock At Risk Of Giving Up Gains Amid Potential 'AI Winter'. Is Microsoft A Sell Now?](https://finance.yahoo.com/m/98e8763e-d8ac-31ea-b286-559233039086/microsoft-stock-at-risk-of.html) — Investor's Business Daily

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 293.39 ▼2.20% |
| Market Cap | $3.57T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.31 |
| Beta | 1.23 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Ex-Google chief scientist Jeff Dean's AI startup Discovery Loop raises $1.2 billion in seed round](https://finance.yahoo.com/technology/ai/articles/ex-google-chief-scientist-jeff-180826292.html) — Reuters
- [Bank of America resets Broadcom price target ahead of earnings](https://finance.yahoo.com/markets/stocks/articles/bank-america-resets-broadcom-price-181242688.html) — TheStreet
- [Berkshire Hathaway Doubled in the Past Five Years. Could BRK Stock Repeat That Feat in the Next Five Years?](https://finance.yahoo.com/markets/stocks/articles/berkshire-hathaway-doubled-past-five-180230848.html) — 24/7 Wall St.

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 262.11 ▼0.14% |
| Market Cap | $2.83T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.61 |
| Beta | 1.50 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Twitch CEO Dan Clancy Plans to Step Down](https://finance.yahoo.com/technology/articles/twitch-ceo-dan-clancy-plans-180907592.html) — MT Newswires
- [Amazon slashes jobs just a day after booking the Eagles for glitzy AI conference](https://finance.yahoo.com/technology/ai/articles/amazon-slashes-jobs-just-day-174552587.html) — NY Post
- [DoorDash Sees Support From Third-Party Data, Enterprise Opportunity, Oppenheimer Says](https://finance.yahoo.com/markets/stocks/articles/doordash-sees-support-third-party-174315663.html) — MT Newswires

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 645.51 ▼0.38% |
| Market Cap | $1.65T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.05 |
| Beta | 1.28 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Scotiabank Makes Surprising U-Turn on Meta Stock](https://finance.yahoo.com/markets/stocks/articles/scotiabank-makes-surprising-u-turn-164145977.html) — GuruFocus.com
- [Thermo Fisher Scientific (TMO) Rebounds as Organic Revenue Growth Improves](https://finance.yahoo.com/healthcare/articles/thermo-fisher-scientific-tmo-rebounds-161237647.html) — Insider Monkey
- [Here’s What Protects IQVIA Holdings (IQV) Against AI Replication](https://finance.yahoo.com/healthcare/articles/protects-iqvia-holdings-iqv-against-160948035.html) — Insider Monkey

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 342.73 ▲5.68% |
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
- [Bank of America resets Broadcom price target ahead of earnings](https://finance.yahoo.com/markets/stocks/articles/bank-america-resets-broadcom-price-181242688.html) — TheStreet
- [Chip Stocks Just Had Their Best Start to December Since 1997](https://finance.yahoo.com/markets/stocks/articles/chip-stocks-just-had-best-170315124.html) — 24/7 Wall St.

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 176.05 ▲2.76% |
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
- [Arm’s Server Market Share Could Top 60%. Here’s What That Means for Investors](https://finance.yahoo.com/markets/stocks/articles/arm-server-market-share-could-150427242.html) — 24/7 Wall St.
- [Should Investors Buy ARM as AI Growth Collides With a Rich Valuation?](https://finance.yahoo.com/markets/stocks/articles/investors-buy-arm-ai-growth-144800263.html) — Zacks
- [Nvidia leads chip stocks lower after a $2 trillion rebound as Washington scrutiny builds: AlphaCheck](https://finance.yahoo.com/markets/article/nvidia-leads-chip-stocks-lower-after-a-2-trillion-rebound-as-washington-scrutiny-builds-alphacheck-144328031.html) — Yahoo Finance

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 182.77 ▲1.23% |
| Market Cap | $421.59B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 39.16 |
| Beta | 1.62 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Why Did Palantir Stock Jump?](https://finance.yahoo.com/markets/stocks/articles/why-did-palantir-stock-jump-165249786.html) — Trefis
- [Why Is Palantir Technologies (PLTR) Up 2.9% Since Last Earnings Report?](https://finance.yahoo.com/markets/stocks/articles/why-palantir-technologies-pltr-2-153016244.html) — Zacks
- [Is Palantir Stock Priced Right Against Its Peers?](https://finance.yahoo.com/markets/stocks/articles/palantir-stock-priced-against-peers-144827384.html) — Trefis

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 25.79 ▲8.43% |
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
- [Supermicro Just Reported $19.9 Billion in Quarterly Sales. Its Growth Story Is Far From Over](https://finance.yahoo.com/markets/stocks/articles/supermicro-just-reported-19-9-170302527.html) — 24/7 Wall St.
- [Vertiv Drops 14% in a Month: Should You Buy the Stock on the Dip?](https://finance.yahoo.com/markets/stocks/articles/vertiv-drops-14-month-buy-152500726.html) — Zacks
- [How Much Risk Is Left In Super Micro Stock?](https://finance.yahoo.com/markets/stocks/articles/much-risk-left-super-micro-151632389.html) — Trefis

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 425.00 ▲0.13% |
| Market Cap | $1.68T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 15.42 |
| Beta | 1.74 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Tesla To Release Cybercab In Miami; Stock Inches Up](https://finance.yahoo.com/m/665f45de-4996-36cc-b628-79b65241baf7/tesla-to-release-cybercab-in.html) — Investor's Business Daily
- [Intel Stock Gets Snagged in Report of Delay at Elon Musk’s Chip-Making Operation](https://finance.yahoo.com/m/7f6e8fe1-f46f-39d1-b8e9-0712a2e3ef8b/intel-stock-gets-snagged-in.html) — Barrons.com
- [Prediction: This Is What Tesla Stock Will Do the Day a SpaceX Merger Is Announced](https://finance.yahoo.com/markets/stocks/articles/prediction-tesla-stock-day-spacex-172502389.html) — Motley Fool

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 680.89 ▲1.20% |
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
- [Why Selling SPY For VOO Rarely Pays Off](https://finance.yahoo.com/markets/stocks/articles/why-selling-spy-voo-rarely-172211045.html) — Trefis
- [Recession Concerns Are Growing. Here's Why I'm Not Changing My Investing Strategy.](https://finance.yahoo.com/markets/stocks/articles/recession-concerns-growing-heres-why-125002712.html) — Motley Fool
- [Here's How Many Shares of VOO You'd Need to Match the Average Social Security Check](https://finance.yahoo.com/markets/stocks/articles/heres-many-shares-voo-youd-112302806.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2026-12-03 02:23:01`

- [Rubio warns Ukraine war risks spreading into other countries](https://www.bbc.co.uk/news/articles/cqe85n2mmkg3o?at_medium=RSS&at_campaign=rss)
- [German embassy in Kyiv damaged as eight killed in Russian drone attacks, Ukraine says](https://www.bbc.co.uk/news/articles/cx7v2m90p87qo?at_medium=RSS&at_campaign=rss)
- [South Africa police investigate funeral parlour fraud after 122 bodies found in Cape Town](https://www.bbc.co.uk/news/articles/ck7v2mqd93mgo?at_medium=RSS&at_campaign=rss)
- [US considering new Arctic strategy that would push allies to ramp up security spending](https://www.bbc.co.uk/news/articles/c6y80j3yexgyo?at_medium=RSS&at_campaign=rss)
- [North Korea and China pledged closer ties in Kim's first state visit](https://www.bbc.co.uk/news/articles/c6j9myvpx1xvo?at_medium=RSS&at_campaign=rss)
- [Chile judge frees French athletes held after posing at off-bounds geoglyph](https://www.bbc.co.uk/news/articles/cqkg7dpwe4dgo?at_medium=RSS&at_campaign=rss)
- [Trump condemns decision to strip John Wayne's name from California airport](https://www.bbc.co.uk/news/articles/cqj3k8gj8xlgo?at_medium=RSS&at_campaign=rss)
- [Two children and police officer killed by man in New Jersey](https://www.bbc.co.uk/news/articles/c8qlqkpr4n0wo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-03 02:23:12`

#### AI Tips
# 📷 台灣攝影購買攻略 + 今日技巧（2026-12-03）

## 【購買優惠】

#### 各通路特性與最佳時機

| 通路 | 適合買什麼 | 優惠重點 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡、腳架 | 雙12（12/12）全站折扣、信用卡回饋疊加、P幣回饋；到貨快可先比價 |
| **momo** | 公司貨、配件、入門機種 | 雙12檔期常有「滿萬折千」、mo幣回饋；注意是否為公司貨保固 |
| **光華商場** | 機身+鏡頭議價、二手鏡、水貨 | 現金價可談、可當場試機；年底店家衝業績，12月中下旬議價空間大 |
| **日本代購** | 日系品牌機身/鏡頭（價差大） | 日圓匯率+免稅；注意保固為日本當地、維修寄回成本 |
| **二手（旋轉拍賣/DCView/臉書社團）** | 鏡頭、備機 | 年底換機潮釋出多；面交試拍、查快門數與序號 |

#### 12月實戰建議
1. **雙12（12/12）是主戰場**：PChome、momo 當天常有整點特賣，先把想買的型號加入追蹤、比對「公司貨 vs 水貨」價差。
2. **年底出清**：光華店家 12 月中～月底衝年度業績，機身+鏡頭組合可談現金折扣，記得先查網路最低價再進場。
3. **日本代購**：12 月日本年末促銷＋匯率，機身價差可達 1～2 成；但**保固與維修**要算進去，貴重機身建議買公司貨。
4. **二手撿漏**：聖誕～跨年後換機潮，二手鏡頭供給增加，議價空間大；務必面交、測對焦與入

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-03 02:23:16`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店**
- **台北**：潛水貨倉（品項齊、可試穿）、BlueTrend 藍色趨勢（自由潛水強項）
- **台中**：海人潛水（中部最大，維修服務好）
- **高雄**：大洋潛水（墾丁出發前補貨方便）
- 建議先電話確認庫存，12月為淡季，部分店家縮短營業時間

**線上**
- **PChome / momo**：適合買配件（蛙鞋扣、防水袋），主裝備不建議
- **蝦皮**：找有實體店的賣家（看評價+店面地址），避免來路不明的水貨
- **Facebook社團**：「台灣潛水二手交流」、「潛水裝備買賣」— 12月不少人出清換新年裝備，議價空間大，但面交驗貨（檢查橡膠老化、氣瓶閥螺紋）

**12月季節提示**
- 東北季風影響：**墾丁、小琉球**仍可潛（水溫約24-26°C），**東北角**風浪大常封潛
- 12月是**淡季議價好時機**，店家衝年終；聖誕/跨年檔期電商有折扣碼
- 農曆年前（1-2月）裝備常漲價或缺貨，**現在買比過年前划算**
- 注意：冬季買防寒衣可撿夏季款式出清，但確認厚度適合（台灣冬季北部建議5mm）

## 裝備建議

**防寒衣保養（冬季重點）**：每次潛後用**清水浸泡沖洗內外**（尤其拉鍊齒縫），陰乾時**反面

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-03 02:23:07`

#### AI Flight Tips — December
**Japan (Tokyo/Osaka/Sapporo)** — December is peak (year-end holidays, ski season for Sapporo). Book 8–12 weeks ahead; for Christmas/New Year departures, 12–16 weeks. Cheapest: Peach, Tigerair Taiwan, or Scoot via Singapore for Tokyo/Osaka; Scoot/Jeju for Sapporo. Watch Peach's "Happy Peach" flash sales and Tigerair Taiwan's Tuesday promos — fares under NT$8,000 round-trip are common if you fly early December (before Dec 20).

**Thailand (Bangkok/Chiang Mai)** — December is peak (cool season, high season). Book 6–10 weeks ahead; Chiang Mai during Dec 25–Jan 1 fills fast. Cheapest: Thai Lion Air, Nok Air, or VietJet via Ho Chi Minh; China Airlines/Starlux often match on direct BKK. Watch VietJet's "0đ" promos and AirAsia Free Seats sales (usually twice yearly) — set alerts now for late-December drops.

**Europe (any major city)** — December is off-peak except Christmas markets (early Dec) and year-end. Book 10–14 weeks ahead for best fares; last-minute December is expensive due to holiday demand. Cheapest: China Eastern, China Southern, or Air China via Shanghai/Guangzhou; Turkish Airlines via Istanbul often undercuts. Watch China Eastern's "Wild Wednesday" and Turkish Airlines' December flash sales — sub-NT$25,000 round-trip to major hubs is achievable.

**USA (West/East Coast)** — December is peak (holiday travel); early December is cheaper than Dec 20–Jan 2. Book 10–16 weeks ahead; East Coast needs the longer window. Cheapest: China Airlines/Starlux direct to LAX/SFO/SEA; for East Coast, China Eastern via Shanghai or Korean Air via Seoul. Watch Starlux's launch fares and China Airlines' "Early Bird" — LAX round-trip under NT$30,000 is the target.

**Egypt (Cairo)** — December is peak (cool season, Nile cruises, Christmas). Book 10–14 weeks ahead. Cheapest: China Eastern via Shanghai, or Emirates/Qatar via Gulf (often cheapest ex-TPE). Watch Qatar Airways' December promos and EgyptAir sales — NT$35,000–40,000 round-trip is a good target; book now as Cairo inventory tightens.

**Australia (Sydney/Melbourne)** — December is peak (summer, school holidays, Christmas). Book 12–16 weeks ahead; Dec 20–Jan 5 is the most expensive window. Cheapest: China Airlines/China Southern via Guangzhou, or Scoot via Singapore; Qantas often price-matches on direct SYD. Watch China Southern's "International Sale" and Scoot's monthly promos — sub-NT$28,000 round-trip to SYD/MEL is achievable if you avoid the Dec 22–Jan 3 crunch.

**Cross-cutting tip:** Set Google Flights price alerts now for all routes; December inventory is already tightening. For Europe/USA/Egypt/Australia, book within the next 2–4 weeks to lock fares before the holiday surge.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-03 02:23:18`

#### 📚 Today's Concept: Short Interest and Days to Cover

What it is: Short interest is the total number of shares investors have sold short but not yet covered, usually expressed as a percentage of float. Days to cover (short ratio) divides that short interest by the stock's average daily trading volume, estimating how many days shorts would need to buy back every share.

Why it matters: High short interest signals that many investors are betting against the stock, and a high days-to-cover raises the risk of a short squeeze — a rapid price spike as shorts rush to close positions.

Example: A stock has 10 million shares short and trades 2 million shares per day on average. Days to cover = 10M / 2M = 5 days. If short interest is 20% of a 50 million share float, a positive earnings surprise could force buyers to compete for only 2 million daily shares, amplifying the rally.

Rule of thumb: Treat days to cover above 5 combined with short interest above 15% of float as a squeeze warning — not a buy signal, but a sign that volatility can spike violently in either direction.

### 🧩 LeetCode Blind 100
> `2026-12-03 02:23:24`

#### 🧩 Blind 100 — 21. Merge Two Sorted Lists [Linked List]
**連結:** https://leetcode.com/problems/merge-two-sorted-lists/
> 📅 **Today's Daily Challenge:** #1308 Smallest String With Swaps [Medium] — Tags: Array, Hash Table, String, Depth-First Search, Breadth-First Search, Union-Find, Sorting — https://leetcode.com/problems/smallest-string-with-swaps/

## **Problem Type:** Linked List / Two Pointers (Merge Pattern)

**Key Insight:** Use a dummy head node to avoid special-casing the first node, then walk both lists with two pointers, always attaching the smaller node to the tail.

**Approach:**
1. Create `dummy = ListNode()` and `tail = dummy`.
2. While both `list1` and `list2` are non-null:
   - Attach the smaller node to `tail.next`, advance that list's pointer.
   - Advance `tail`.
3. Attach whichever list remains (already sorted) to `tail.next`.
4. Return `dummy.next`.

**Python3 Solution:**
```python
# Definition for singly-linked list.
# class ListNode:
#     def __init__(self, val=0, next=None):
#         self.val = val
#         self.next = next

class Solution:
    def mergeTwoLists(self, list1: Optional[ListNode], list2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = tail = ListNode()
        while list1 and list2:
            if list1.val <= list2.val:
                tail.next = list1
                list1 = list1.next
            else:
                tail.next = list2
                list2 = list2.next
            tail = tail.next
        tail.next = list1 or list2
        return dummy.next
```

**Complexity:** Time O(m + n) | Space O(1) — only pointer rewiring, no new nodes.

**Blind 100 Note:** Foundational linked-list problem. Teaches the **dummy-head trick** (used in ~half of all LL problems) and **two-pointer merging** (the merge step of merge sort). Directly extends to: *Merge k Sorted Lists* (23), *Sort List* (148), *Merge Sorted Array* (88), *Add Two Numbers* (2), *Partition List* (86).

**Contest Tips:**
- **Edge cases:** one or both lists empty → `list1 or list2` handles it in one line.
- **`<=` vs `<`:** use `<=` for stability (doesn't matter here, but good habit for merge-sort variants).
- **Don't allocate new nodes** — rewire pointers for O(1) space; interviewers notice.
- **Common mistake:** forgetting `tail = tail.next` inside the loop → infinite loop / wrong output.
- **Python trick:** `tail.next = list1 or list2` elegantly appends the leftover tail (works because `None` is falsy).
- **Recursive version** is cleaner but O(n) stack space — iterative is preferred in contests.

### 📷 Learning — Photography
> `2026-12-03 02:23:29`

#### 📷 Today's Concept: Landscape — Golden Hour and Blue Hour Timing

**What it is:** Golden hour is the ~60 minutes after sunrise and before sunset when low-angle sunlight casts warm, soft light and long shadows. Blue hour is the ~20–40 minutes after sunset (or before sunrise) when the sky glows deep blue and light is even and cool.

**Why it matters:** These windows give landscapes directional, colored light that creates depth and mood — the difference between a flat midday snapshot and an image with atmosphere. Blue hour also lets you balance ambient sky with city or artificial lights for cinematic results.

**How to apply it:**
1. Scout your location in daylight and note where the sun rises/sets relative to your composition.
2. Arrive 30–45 minutes before golden hour to set up and meter; light changes fast.
3. For golden hour, shoot into or across the light for rim-lighting and long shadows; expose to protect highlights.
4. Stay through sunset into blue hour — don't pack up early; the best color often comes 10–20 minutes after the sun disappears.
5. For blue hour, use a tripod and longer exposures (1–10s) to smooth water/skies and blend ambient with artificial light.

**Sony A7C tip:** Enable a custom button for "Sunset/Sunrise" white balance or shoot RAW and bracket exposures ±2EV — the A7C's compact body pairs well with the lightweight Sony 20mm f/1.8 G for wide landscapes.

**Common mistake:** Leaving right after the sun dips below the horizon. Beginners miss blue hour's rich color and balanced light — plan to stay at least 30 minutes past sunset.

### 📚 Learning — Tech
> `2026-12-03 02:23:26`

#### 📚 Today's Concept: LLM RAG Architecture

**What it is:** Retrieval-Augmented Generation (RAG) combines an LLM with an external retrieval system: relevant documents are fetched (typically via vector similarity search) and injected into the prompt as context before generation. This grounds the model's output in your data without retraining.

**When to use it:** Use RAG when answers must reflect private, frequently-changing, or verifiable knowledge (docs, tickets, policies) that isn't in the model's weights. E.g., a customer support bot answering from your latest product manuals and resolved tickets.

**Example:**
```python
query = "How do I reset my API key?"
chunks = vector_db.search(embed(query), top_k=5)   # retrieve
prompt = f"Answer using only this context:\n{chunks}\n\nQ: {query}"
answer = llm.complete(prompt)                       # generate
```

**Gotcha:** RAG doesn't fix bad retrieval. If chunking is poor, embeddings are mismatched, or the answer spans multiple chunks, the LLM gets irrelevant context and confidently hallucinates anyway. Retrieval quality—not the model—is usually the bottleneck; measure it (recall@k) before blaming the LLM.

### 🎬 Learning — YouTube
> `2026-12-03 02:23:33`

#### 🎬 今日主題：生活 — 如何拍「一個人生活」Vlog：獨居 / 自炊 / 日常
**類別：** 生活

**是什麼：**  
「一個人生活」Vlog 是以獨居者視角記錄自炊、打掃、工作、休息等日常片段，強調真實感與節奏感，而非戲劇化內容。核心是讓觀眾感覺「陪著你過了一天」。

**為什麼重要：**  
這類題材門檻低、可持續拍，能快速建立觀眾對你生活風格的認同，也是練習敘事與剪輯節奏的最佳起點。

**怎麼做：**  
1. 固定 3 個「儀式感鏡頭」：起床拉窗簾、煮咖啡/早餐、夜晚收桌，建立頻道辨識度。  
2. 用 A7C 拍 4K 但以 1080p 剪輯，手持 + 簡易三腳架交替，保留自然感。  
3. 每個動作拍「廣角環境 + 特寫手部」兩顆鏡頭，剪輯時交錯使用。  
4. 用 AI 工具（如 Descript、CapCut 自動字幕）先粗剪，你再手動刪除冗段。  
5. 加入 1 句旁白或字幕總結當天心情，讓影片有情緒錨點。

**新手常犯的錯：**  
把整天素材全塞進去，導致節奏拖沓。避免方式：只留「有變化」的片段，每個動作不超過 5 秒，總長控制在 6–8 分鐘。

**延伸 idea：**  
「一人食 × 科技開箱」：用新買的料理小家電（如氣炸鍋）做一餐，邊拍開箱邊記錄獨居晚餐，結合生活與科技主題。
