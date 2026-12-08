---
date: 2026-12-08
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-08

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

- **AI 晶片股全面重挫，軟體/平台股逆勢抗跌**：ARM 暴跌 14.35%、AVGO 跌 9.84%、NVDA 跌 5.72%，但 META (+3.98%)、MSFT (+1.90%)、GOOGL (+0.90%) 逆勢上漲 — 明顯的「硬體→應用層」資金輪動。S&P 500 跌 2.48%，台股明天開盤可能承壓。([Watchlist 摘要](#))
- **TeamViewer 重大漏洞鏈 — 有用就快更新**：Critical vulnerability chain in TeamViewer clients，請立即 patch。([TeamViewer bulletin](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/))
- **OpenRouter 的 "GPT-4"/"GPT-3.5" 端點疑似路由到 GPT-4.1 mini/4o**：如果你在 production 依賴這些 model ID，先驗證實際路由再上線。([Post](https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d))
- **Gemini API 支援「對話中途更新 system instructions 與 tools」**：可保留 context 動態調整 agent 行為，對 agent 設計很實用。([Link](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/))
- **機票行動點**：日本/泰國/澳洲正值旺季，**現在就要訂**；歐洲/美國/埃及可等 2–6 週撿離峰價，但美國要在 12/15 前訂避開假期高峰。12.12 促銷可留意 LCC 閃購與相機/潛水配件年終出清。

---

- 💻 **Tech**: TeamViewer 漏洞需 patch；OpenRouter model ID 需驗證；LLM 幻覺「架構性」論文值得 retrieval 設計者一讀；LoopMax 加速 looped Transformer 解碼。
- 🤖 **AI 公司動態**: 今日無 OpenAI/Anthropic 更新；四則皆 Tesla（Semi 年產目標 5 萬台、Ark 加碼）。
- 🔵 **Google**: Gemini API 對話中途更新指令、Antigravity 進 Eclipse、agent token 濫用偵測、長週期模擬評估框架、Ironwood TPU 上 MoE 訓練 benchmark。
- 📈 **Markets**: 美股重挫（S&P -2.48%），台股持平 38,886、日經 +0.65% 逆勢，區域情緒分歧。
- 🏠 **台灣房市**: 高總價蛋黃區撐盤、低總價靠租補剛需，雙軌分化；台中北屯供給大、竹北科技業支撐，外圍農地流動性差。
- 📊 **Watchlist**: AI 晶片股領跌（ARM -14%、AVGO -10%），軟體平台逆勢（META/MSFT/GOOGL 漲）；估值數據全 N/A，今日僅價格訊號。
- 🌍 **World News**: 敘利亞後阿薩德現實主義、五角大廈預算對峙（12/11 期限）、Nvidia 法務長國會作證、北韓 app 募款、羅馬望遠鏡首批影像。
- 📷 **Camera Deals**: 12 月年終促銷月，雙12 配件折扣深、光華現金議價空間大；日本代購留意保固/匯率，二手必驗快門數與霉斑。
- 🤿 **Dive Gear Deals**: 12 月年終促銷議價空間大，適合買電腦錶/調節器；二手調節器/BCD 必查保養紀錄。
- ✈️ **Flight Tips**: 日本/泰國/澳洲旺季現在訂；歐美埃可等離峰；12.12 與 Gulf carrier 冬季促銷可留意。
- 📚 **Learning — Finance**: EPS = 淨利/流通股數，是 P/E 分母；重點看 EPS 成長 vs 股數稀釋（tech 公司 stock-based comp 陷阱）。
- 🧩 **LeetCode**: LC 25 Reverse Nodes in K-Group — 分段原地反轉 +

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-08 16:24:51`

#### Hacker News
- [Neural Deformable Optimizer: a learned iterative solver for cloth simulation](https://zhoujingyu.com/nedo/) ⭐103
- [Zeit AI (YC S24) is hiring a product engineer (London)](https://jobs.ashbyhq.com/zeit-ai/92c655b7-3369-4a8d-8bff-07c53beda593) ⭐1
- [Ask HN: Is AI "Skill" Irrelevant?](https://news.ycombinator.com/item?id=50796504) ⭐319
- [Alpöge claims proofs for ABC, Vojta, and other major number theory conjectures](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐207
- [Critical Vulnerability Chain in TeamViewer Clients](https://www.teamviewer.com/en/resources/trust-center/security-bulletins/tv-2026-1017/) ⭐550
- [OpenRouter has GPT-4 and GPT-3.5 endpoints but they go to GPT-4.1 mini/4o](https://bsky.app/profile/emollick.bsky.social/post/3n3wtotp3ps2d) ⭐134
- ['Winning' AI Arms Races: Then What? (2024)](https://gwern.net/blog/2024/winning-arms-races) ⭐4
- [Show HN: Frostbyte – A lightweight Linear alternative for you and Claude Code](https://getfrostbyte.dev/?via=hn) ⭐34
- [Mutual Consent Email Protocol (MCEP)](https://datatracker.ietf.org/doc/draft-matsuda-mcep/) ⭐8
- [Show HN:GVX - Unprivileged Linux Containers via gVisor (macOS, Windows, Android)](https://github.com/gfire-sigs/gvx) ⭐68

#### HuggingFace
- [AOPSI: Assisted On-Policy Self-Improvement for World Action Models](https://huggingface.co/papers/2612.07980)
- [CHARM: Compressible Hilbert Order Autoregressive Model for Image Generation](https://huggingface.co/papers/2612.03308)
- [WorldRender: A Multi-Modal and Multi-Fidelity Dataset for Proxy-Conditioned World Modeling](https://huggingface.co/papers/2612.11702)
- [JAM: A Joint-Embedding Predictive Action Model for Visual Robot Control](https://huggingface.co/papers/2612.10944)
- [Bielik 11B v3.2: Multilingual Continual Pre-training and Post-training for European Languages](https://huggingface.co/papers/2612.10041)
- [LoopMax: Aggressive Speculative Decoding for Looped Transformers](https://huggingface.co/papers/2612.11533)

#### ArXiv
- [LLMs Hallucinate by Construction: The Neuroscience of Confabulation, Cortical Mitosis and Strange Dreams](http://arxiv.org/abs/2612.11563v1)
- [AI Usage Limits and Token Anxiety: The Effects of Resource Visibility on Model Selection, Prompting, and Trust in AI Recommendations](http://arxiv.org/abs/2612.11559v1)
- [Keeping Safety Monitors When the Model Changes](http://arxiv.org/abs/2612.11554v1)
- [Decentralized Planning-Coordination Refinement via Exploration of Temporary Constraint Violations](http://arxiv.org/abs/2612.11549v1)
- [AI Safety: How Would We Know? Optimization, Evidence, and Assurance](http://arxiv.org/abs/2612.11547v1)
- [Learning from Relative Difficulty: Reducing the Sample-Noise Confound in Diffusion Models](http://arxiv.org/abs/2612.11542v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-08 16:24:57`

#### Tesla
- [Cathie Wood Goes Bargain Hunting: 2 Growth Stocks Ark Bought Last Quarter](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-goes-bargain-hunting-065502400.html)
- [Musk Says Some Called Tesla’s Semi “Impossible.” Its Factory Now Aims for 50,000 a Year. Paccar Should Pay Attention](https://finance.yahoo.com/markets/stocks/articles/musk-says-called-tesla-semi-065129943.html)
- [Asian shares gain with central banks in focus; oil, Aussie dollar fall](https://finance.yahoo.com/markets/articles/asian-shares-extend-slump-ai-014505982.html)
- [Asian Stocks Broadly Gain, Shrugging off Wall Street Losses](https://finance.yahoo.com/m/bb45d1cb-cb06-3fa0-92a6-25a27ab9be5a/asian-stocks-broadly-gain%2C.html)

### 🔵 Google 動態
> `2026-12-08 16:24:54`

#### Google AI Blog
- [Join Google and Kaggle’s new AI Evaluation Intensive](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/)
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [3 Gemini holiday trends — and prompts to try](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
#### Google Blog
- [Join Google and Kaggle’s new AI Evaluation Intensive](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/)
- [Fitbit Edge adds smarter workout controls, automatic bedtime mode, and more.](https://blog.google/products-and-platforms/devices/fitbit/fitbit-edge-december-2026-update/)
- [Pomelli can now turn your photos and video clips into short promo videos.](https://blog.google/innovation-and-ai/models-and-research/google-labs/pomelli-features-update/)
- [Relive your favorite 2026 moments with Google Photos Recap](https://blog.google/products-and-platforms/products/photos/google-photos-recap-2026/)
- [Googlebook’s December update makes organizing, multitasking, and gaming easier.](https://blog.google/products-and-platforms/devices/googlebook/december-2026-update/)
#### Google Developers
- [Longitudinal simulations for evaluating AI health agents](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)
- [Catch token misuse with Agent Anomaly Detection](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)
- [Bringing Google Antigravity to Your Eclipse IDE!](https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/)
- [How PayerMax lifted checkout conversion by 6.3% and Payment Success Rate by 3.8% with the dynamic Google Pay button](https://developers.googleblog.com/how-payermax-lifted-checkout-conversion-by-63-and-payment-success-rate-by-38-with-the-dynamic-google-pay-button/)
- [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-08 16:24:58`

#### Indices
- S&P 500: 7,222.54 ▼2.48%
- 台股加權: 38,886.30 ▲0.00%
- 日經 225: 60,012.33 ▲0.65%

### 🏠 台灣房市
> `2026-12-08 16:25:56`

#### AI 分析
## 台灣房市速評（2026-12-08）

**1. 整體趨勢**
高總價住宅大樓仍有穩定成交動能（115S3 多筆 5,700 萬～2.9 億、單價 27～45 萬/㎡），顯示資金往「精華區大坪數、有電梯管理」集中；同時 591 掛牌以低總價套房、可租補物件與外圍農地/透天為主，市場呈「高總價撐盤、低總價靠租補與剛需」的雙軌格局，量能保守、價格分化。

**2. 值得注意的地區/物件**
- **蛋黃區高總價電梯大樓**：實價登錄單價 36～45 萬/㎡ 的物件仍有人接手，台北市大安、中山店面/住宅租金掛牌活躍，精華區抗跌性最強。
- **台中北屯（昌平商圈、大連北街）**：全新未住、可租補、系統裝潢的電梯產品密集掛牌，供給量大，是「以租代買」與小家庭剛需熱區，但轉手競爭激烈。
- **竹北（中正西商圈）平車三房**：科技業支撐，新成屋質感產品仍有自住買盤。
- **外圍農地/老透天（三芝、香山）**：總價低但流動性差，屬小眾置產，不宜當短線標的。

**3. 給自住者**
優先鎖定「精華區或近捷運、有電梯管理」的中古大樓，議價空間比新成屋大；台中北屯、竹北這類供給多的重劃/商圈區，可多看多比、用力談價，別追高。

**4. 給投資者**
- 收租型：可租補的小坪數電梯產品（台中北屯、桃園龜山套房）現金流穩，但要注意供給過剩與租金競爭。
- 增值型：聚焦實價登錄仍見 36 萬/㎡ 以上成交的蛋黃區大樓，外圍農地、老透天流動性風險高，不宜重壓。
- 店面（中山松江南京、大安東區）租金掛牌熱，但需評估餐飲/零售景氣與空置風險。

**5. 風險提醒**
高總價成交多為個案、不代表全面回溫；低總價區供給量大，價格易鬆動。建議自備款與貸款成數保守估算，避免追價與高槓桿。

#### 591 最新
- [新北市三芝區🌱三芝都內農地｜2578坪地形漂亮｜臨路大面積](https://sale.591.com.tw/sale-detail-21392851.html)
- [台中市北屯區大連北街24巷💎整棟新蓋✅可租補❤️陽台獨洗曬🌞採光佳🏅有電梯](https://rent.591.com.tw/rent-detail-22481506.html)
- [台中市北屯區昌平路二段10巷⭐昌平商圈⭐全新未住⭐可租補⭐系統裝潢⭐](https://rent.591.com.tw/rent-detail-22481505.html)
- [新竹縣竹北市聯興三街236巷竹北中正西商圈全新沒住過質感平車美三房玖瑭植光喜歡我談](https://sale.591.com.tw/sale-detail-21392850.html)
- [桃園市龜山區民生北路一段166巷近南崁民生北路一段電梯大套房(可住2人)](https://rent.591.com.tw/rent-detail-22481504.html)
- [新竹市香山區大湖路71巷✨店長推薦✨山水豪景雙車透天](https://sale.591.com.tw/sale-detail-21392854.html)
- [台北市中山區松江路N70租松江南京站近捷運可餐飲有車位三角黃金店面](https://rent.591.com.tw/rent-detail-22056336.html)
- [台北市大安區大安路一段🔥東區大安路新面貌⭐道路拓寬⭐日式街道風格⭐頂級客群](https://rent.591.com.tw/rent-detail-22481503.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-08 16:25:25`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 130.87 ▼5.72% |
| Market Cap | $3.15T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.83 |
| Beta | 2.32 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Taiwan weighs tighter export controls on advanced chips](https://finance.yahoo.com/technology/ai/articles/taiwan-weighs-tighter-export-controls-073618309.html) — IntelliNews
- [China Controls About 90% of Rare-Earth Magnets. 2 American Stocks Trying to Break That Grip Have Been Cut in Half or Worse.](https://finance.yahoo.com/markets/stocks/articles/china-controls-90-rare-earth-073604474.html) — Motley Fool
- [Asian stocks mostly rise after two-day drop but AI worries linger](https://finance.yahoo.com/markets/world-indices/articles/asian-stocks-mostly-rise-two-025642471.html) — AFP

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 428.69 ▼4.98% |
| Market Cap | $703.09B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.26 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Is AMD Stock Facing a China Problem Like Nvidia? Analysts Say No](https://finance.yahoo.com/markets/stocks/articles/amd-stock-facing-china-problem-050400104.html) — BeInCrypto
- [Cathie Wood’s ARK Invest Buys AMD Shares Worth Over $7M: Advanced Micro Devices Expands Into Physical AI With Robotec Deal](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-ark-invest-buys-043551703.html) — Stocktwits
- [Jensen Huang’s Nvidia Stake Has Lost $81 Billion Since October. He Hasn’t Sold a Share on the Market Since March](https://finance.yahoo.com/markets/stocks/articles/jensen-huang-nvidia-stake-lost-005016748.html) — TIKR

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 458.57 ▲1.90% |
| Market Cap | $3.41T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.24 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [RBI urges safeguards as AI reshapes financial services](https://finance.yahoo.com/news/rbi-urges-safeguards-ai-reshapes-082122967.html) — Retail Banker International
- [Reflexivity Raises $52 Million Series C Led by LSEG](https://finance.yahoo.com/technology/ai/articles/reflexivity-raises-52-million-series-073000167.html) — GlobeNewswire
- [IT sure Joins PSG-backed Be-Cloud and QualityHosting Group, Strengthening Microsoft Cloud and AI Capabilities Across Europe](https://finance.yahoo.com/technology/ai/articles/sure-joins-psg-backed-cloud-070000698.html) — Business Wire

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 287.75 ▲0.90% |
| Market Cap | $3.50T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.21 |
| Beta | 1.20 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Broadcom Q4 Preview: Analysts Expect Nearly Double Sales And Profit — But Will The Stock Shake Off AI Industry Weakness?](https://finance.yahoo.com/markets/stocks/articles/broadcom-q4-preview-analysts-expect-081223688.html) — Stocktwits
- [Why Did Bitcoin Fall Harder Than Ethereum on Quantum Fears? Tom Lee Explains](https://finance.yahoo.com/markets/crypto/articles/why-did-bitcoin-fall-harder-050112494.html) — BeInCrypto
- [Silicon Labs launches Find Ecosystem solutions with certification for Apple Find My and planned support for Google's Find Hub](https://finance.yahoo.com/technology/articles/silicon-labs-launches-ecosystem-solutions-050100794.html) — PR Newswire

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 255.26 ▲0.29% |
| Market Cap | $2.76T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.49 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [CelcomDigi brings AWS Quick to its 20 million customers, with applications for both consumers and businesses](https://finance.yahoo.com/technology/ai/articles/celcomdigi-brings-aws-quick-20-070000801.html) — PR Newswire
- [Reddit Wants AI Agents On Its Platform — Here’s How CEO Huffman Plans To Keep Them In Check](https://finance.yahoo.com/technology/ai/articles/reddit-wants-ai-agents-platform-065752270.html) — Stocktwits
- [Why CoreWeave, not Microsoft, takes Bloomberg's deepest cut](https://finance.yahoo.com/markets/stocks/articles/why-coreweave-not-microsoft-takes-030300493.html) — TheStreet

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 650.60 ▲3.98% |
| Market Cap | $1.66T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.10 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [RayNeo Completes Series C Funding, Surpasses One Million Smart Glasses Shipped Worldwide](https://finance.yahoo.com/technology/ai/articles/rayneo-completes-series-c-funding-080000955.html) — PR Newswire
- [Reddit Wants AI Agents On Its Platform — Here’s How CEO Huffman Plans To Keep Them In Check](https://finance.yahoo.com/technology/ai/articles/reddit-wants-ai-agents-platform-065752270.html) — Stocktwits
- [‘Big Short’ Investor Steve Eisman Won’t Sell ‘Very Expensive’ Apple Stock — Weighs Musk’s ‘Telepocalypse’ And Meta’s Soaring Costs](https://finance.yahoo.com/markets/stocks/articles/big-short-investor-steve-eisman-033438858.html) — Stocktwits

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 310.22 ▼9.84% |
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
- [Broadcom Q4 Preview: Analysts Expect Nearly Double Sales And Profit — But Will The Stock Shake Off AI Industry Weakness?](https://finance.yahoo.com/markets/stocks/articles/broadcom-q4-preview-analysts-expect-081223688.html) — Stocktwits
- [Review & Preview: Tech Turbulence](https://finance.yahoo.com/m/bce99cd8-1712-3f6c-b5b3-c81ff860c060/review-%26-preview%3A-tech.html) — Barrons.com
- [Stock Market Today, Dec. 7: Nvidia Falls After Delayed 10-Q Filing Discloses Material Internal-Control Weaknesses](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-7-225328092.html) — Motley Fool

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 153.85 ▼14.35% |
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
- [What Arm Holdings Short Seller Report Means For Shareholders](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-short-seller-report-211024261.html) — Simply Wall St.
- [Why Arm Stock Was Falling Today](https://finance.yahoo.com/markets/stocks/articles/why-arm-stock-falling-today-194415366.html) — Motley Fool
- [ARM Stock Declines 53% in 6 Months: Is This a Buying Opportunity?](https://finance.yahoo.com/markets/stocks/articles/arm-stock-declines-53-6-163000234.html) — Zacks

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 177.56 ▼0.20% |
| Market Cap | $409.58B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.04 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Palantir Technologies (PLTR) Eyes $1 Billion Ukraine Defense Funding Lead Role](https://finance.yahoo.com/markets/stocks/articles/palantir-technologies-pltr-eyes-1-060908815.html) — Simply Wall St.
- [Ukraine’s MDP seeks $1bn funding round with Palantir as potential lead investor](https://finance.yahoo.com/technology/articles/ukraine-mdp-seeks-1bn-funding-223622182.html) — IntelliNews
- [CrowdStrike vs. Palantir: Which Stock Is the Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/crowdstrike-vs-palantir-stock-better-213002387.html) — Motley Fool

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 23.08 ▼10.99% |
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
- [NVDA Dips 14% In December: Nvidia Lawyer Reveals Chipmaker Did Not Inform OEMs After Blacklisting Megaspeed, Blocked Some Super Micro Deals](https://finance.yahoo.com/markets/stocks/articles/nvda-dips-14-december-nvidia-024328775.html) — Stocktwits
- [Nvidia Blocked Some Super Micro Sales Over End-User Concerns](https://finance.yahoo.com/technology/articles/nvidia-blocked-super-micro-sales-005704989.html) — MT Newswires
- [Citi Just Cut Its Nvidia Target to $190 From $240. It Still Sees 45% Upside](https://finance.yahoo.com/markets/stocks/articles/citi-just-cut-nvidia-target-224531665.html) — TIKR

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 368.12 ▼10.36% |
| Market Cap | $1.46T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.36 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Cathie Wood Goes Bargain Hunting: 2 Growth Stocks Ark Bought Last Quarter](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-goes-bargain-hunting-065502400.html) — Motley Fool
- [Musk Says Some Called Tesla’s Semi “Impossible.” Its Factory Now Aims for 50,000 a Year. Paccar Should Pay Attention](https://finance.yahoo.com/markets/stocks/articles/musk-says-called-tesla-semi-065129943.html) — TIKR
- [Asian shares gain with central banks in focus; oil, Aussie dollar fall](https://finance.yahoo.com/markets/articles/asian-shares-extend-slump-ai-014505982.html) — Reuters

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 662.89 ▼2.44% |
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
- [Bear Market? What Bear Market? Investors Pile Into ETFs](https://finance.yahoo.com/markets/stocks/articles/bear-market-bear-market-investors-005907882.html) — etf.com
- [ETF Inflows Near $2 Trillion as Investors Diversify](https://finance.yahoo.com/markets/stocks/articles/etf-inflows-near-2-trillion-233921721.html) — etf.com
- [ETF League Tables: Vanguard Takes In $3.9B](https://finance.yahoo.com/markets/stocks/articles/etf-league-tables-vanguard-takes-233907248.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-08 16:26:00`

- [Two years after Assad, optimism gives way to realism in Syria](https://www.bbc.co.uk/news/articles/c6kgremdd4rdo?at_medium=RSS&at_campaign=rss)
- [Pentagon prepares to pull troops from Europe and halt Ukraine aid if US government shuts down](https://www.bbc.co.uk/news/articles/cmn503dlkgezo?at_medium=RSS&at_campaign=rss)
- ['Not good' - Nvidia's top lawyer details finding out about Jensen Huang's affair with alleged spy](https://www.bbc.co.uk/news/articles/cqpv9xw7dg8zo?at_medium=RSS&at_campaign=rss)
- [North Koreans told to use app to donate for warships](https://www.bbc.co.uk/news/articles/c9gkl0ekemjko?at_medium=RSS&at_campaign=rss)
- [Ethiopian athlete Frehiwot Gesese found dead at 20](https://www.bbc.co.uk/news/articles/c9ly4rkzg0d8o?at_medium=RSS&at_campaign=rss)
- [Belgian murderer swaps clothes with daughter to escape prison](https://www.bbc.co.uk/news/articles/cw23j99l87y8o?at_medium=RSS&at_campaign=rss)
- [Indigenous deaths in custody jump to record level in Australia](https://www.bbc.co.uk/news/articles/c8n503dw9lxlo?at_medium=RSS&at_campaign=rss)
- [Nasa publishes first images of the Universe from new space telescope](https://www.bbc.co.uk/news/articles/cq782zn2p104o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-08 16:26:11`

#### AI Tips
# 📷 今日攝影顧問報告 — 2026/12/08（週二）

---

## 【購買優惠】台灣購機指南

#### 各通路優劣分析

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身、鏡頭、記憶卡 | 到貨快、可刷卡分期；比價後常非最便宜，但退換貨乾脆 |
| **momo** | 促銷組合（機身+配件包） | 常有「momo幣回饋」疊加，實際折扣要看回饋率；注意是否為公司貨 |
| **光華商場** | 機身、二手鏡、議價空間大 | 現金價可談；**務必確認保固卡與發票**，水貨要問清楚維修管道 |
| **日本代購** | 日系品牌機身/鏡頭（價差可達 15–25%） | 注意：日本國內保固台灣不適用、電壓/韌體語言、匯率波動；高單價才划算 |
| **二手（DCView、旋轉拍賣、攝影社團）** | 鏡頭、備機 | 面交必測：快門數、感光元件壞點、鏡頭霉斑/入塵、對焦馬達異音 |

#### 🎯 12 月季節性攻略（具體行動）

1. **雙12（12/12）**：momo、PChome 會有年終最後一波大型促銷，**記憶卡、腳架、防潮箱**這類配件折扣最深，適合補齊周邊。
2. **年底出清**：光華店家為拼年度業績，12 月下旬現金議價空間最大，**帶現金去談機身**最有感。
3. **日本代購時機**：日圓年底常偏弱，加上日本年末商戰（12 月中下旬），代購鏡頭可留意；但**聖誕前物流塞車**，別壓線下單。
4. **避坑提醒**：年末「超低價公司貨」要查是否為**展示機/整新機**，要求標示

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-08 16:26:16`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店**
- **台北**：潛水貨倉（品項齊、可試穿）、BlueTrend 藍色趨勢（自由潛水強項）、海人潛水
- **台中**：潛水易購網實體門市、大西洋潛水
- **高雄**：亞潮潛水（南台灣老牌，維修服務好）
- **墾丁**：台灣潛水（TDC）、CTdiver——旺季前庫存最齊，可現場比價

**線上**
- **潛水易購網（diveeasy）**：台灣最大線上通路，12月常有年終出清
- **PChome / momo**：適合買配件（蛙鞋扣、防水袋、O-ring），比價快
- **蝦皮**：找「公司貨」賣家，注意保固是否由台灣代理商出

**Facebook 社團**
- 「潛水裝備二手買賣區」「台灣潛水交流團」——12月很多人換新裝出清舊裝備，面交驗貨最保險
- 提醒：二手調節器、BCD 務必確認有無近期保養紀錄，電腦錶問清楚電池更換歷史

**12月季節提示**
- 12月是**年終促銷月**：店家衝年度業績，議價空間比旺季（4–9月）大，適合買單價高的電腦錶、調節器
- 但**春節前（1–2月）**才是墾丁/小琉球旺季前的補貨潮，若想等更殺的價格可觀望，但熱門尺碼容易缺
- 冬季台灣東北角浪大，多數人轉往**小

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-08 16:26:06`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Actionable Tips

**Japan (Tokyo/Osaka/Sapporo)** — Peak season (year-end holidays, ski rush to Sapporo). Book **6–10 weeks out** for early Dec; year-end flights need **3–4 months** lead. Cheapest: **Peach, Scoot, Tigerair Taiwan** LCCs to Narita/Kansai; for Sapporo watch **Vanilla/AirAsia X** via Osaka. Watch LCC "12.12" flash sales and early-bird ski packages now.

**Thailand (Bangkok/Chiang Mai)** — Peak (cool season + holidays), especially Chiang Mai. Book **4–8 weeks ahead**; Chiang Mai over Christmas sells out fast. Cheapest: **Thai Lion Air, NokScoot, VietJet** (via Vietnam) or **China Airlines/Starlux** promos to BKK. Watch **12.12** and Thai New Year shoulder deals; avoid Dec 20–Jan 3 pricing.

**Europe (any major city)** — Off-peak (low season, cheap fares, cold weather). Book **8–12 weeks ahead** for best fares; Christmas-market weeks (mid-Dec) spike briefly. Cheapest: **China Eastern, Air China** via Shanghai, or **Turkish Airlines** via Istanbul; **Emirates/Qatar** often undercut nonstops. Watch Gulf-carrier "winter sale" and 12.12 promos.

**USA (West/East Coast)** — Off-peak except Dec 18–Jan 2 holiday peak. Book **8–14 weeks ahead**; avoid the Dec 20–24 / Dec 26–31 crush. Cheapest: **China Airlines/EVA** nonstops to LAX/SFO/SEA; **Korean Air/Asiana** via Seoul often cheaper to East Coast. Watch EVA/China Airlines winter promos and 12.12 sales.

**Egypt (Cairo)** — Peak-ish (cool high season for tourism, but fewer holiday crowds than Europe). Book **8–12 weeks ahead**. Cheapest: **China Eastern via Shanghai** or **Emirates/Qatar via Gulf**; through-fares beat TPE-CAI connections. Watch Gulf-carrier winter sales; book before mid-Dec to dodge Christmas pricing.

**Australia (Sydney/Melbourne)** — Peak (southern summer + holidays), highest fares of the year. Book **10–16 weeks ahead** — December is the worst month to book late. Cheapest: **China Airlines/EVA** nonstops to SYD/MEL; **Scoot via Singapore** or **VietJet via Vietnam** for budget. Watch 12.12 and Boxing Day sales for Jan–Feb travel instead.

**Quick rule:** Lock Japan/Thailand/Australia **now** (peak, rising), Europe/USA/Egypt can wait **2–6 weeks** for off-peak fares — but book USA before Dec 15 to beat holiday surge.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-08 16:26:18`

#### 📚 Today's Concept: Earnings Per Share (EPS)

What it is: EPS is a company's net profit divided by its number of outstanding shares, telling you how much profit each share represents. It's the "per-unit" version of earnings, like normalizing a system's total throughput by the number of worker nodes.

Why it matters: EPS is the denominator in the P/E ratio, the most common valuation check, and rising EPS over time is the core driver of stock price appreciation. Comparing EPS growth across quarters tells you if profitability is actually scaling.

Example: A company earns $50 million net income with 25 million shares outstanding. EPS = $50M / 25M = $2.00 per share. If the stock trades at $40, the P/E is $40 / $2.00 = 20. Next year net income grows to $60M but shares dilute to 30M, so EPS = $2.00 again — profit grew 20% but shareholders gained nothing per share.

Rule of thumb: Always check share count alongside EPS growth — if EPS is flat or falling while net income rises, dilution (stock-based compensation, secondary offerings) is eating your returns, a classic warning sign in tech companies.

### 🧩 LeetCode Blind 100
> `2026-12-08 16:26:22`

#### 🧩 Blind 100 — 25. Reverse Nodes in K-Group [Linked List]
**連結:** https://leetcode.com/problems/reverse-nodes-in-k-group/
> 📅 **Today's Daily Challenge:** #2342 Minimum Average Difference [Medium] — Tags: Array, Prefix Sum — https://leetcode.com/problems/minimum-average-difference/

# 25. Reverse Nodes in K-Group

**Problem Type:** Linked List + In-place Reversal (pointer manipulation)

**Key Insight:** Reverse each block of exactly `k` nodes using the standard 3-pointer reversal, but first *check* that `k` nodes remain — if not, leave the tail untouched. A dummy node before `head` handles the "reverse from the very start" case cleanly.

**Approach:**
1. Create `dummy = ListNode(0, head)`, set `groupPrev = dummy`.
2. Loop: from `groupPrev`, walk `k` steps to find `kth` node. If fewer than `k` nodes remain, break (leave tail as-is).
3. Save `groupNext = kth.next`. Reverse the segment `[groupPrev.next, kth]` using prev/curr pointers.
4. Reconnect: `groupPrev.next = kth` (new head), and the old head (now tail) points to `groupNext`.
5. Advance `groupPrev` to the old head (new tail of this group). Repeat.

**Python3 Solution:**
```python
class Solution:
    def reverseKGroup(self, head: Optional[ListNode], k: int) -> Optional[ListNode]:
        dummy = ListNode(0, head)
        groupPrev = dummy

        while True:
            # find kth node from groupPrev
            kth = groupPrev
            for _ in range(k):
                kth = kth.next
                if not kth:
                    return dummy.next

            groupNext = kth.next

            # reverse [groupPrev.next ... kth]
            prev, curr = groupNext, groupPrev.next
            while curr is not groupNext:
                nxt = curr.next
                curr.next = prev
                prev = curr
                curr = nxt

            # reconnect
            old_head = groupPrev.next
            groupPrev.next = kth
            groupPrev = old_head
```

**Complexity:** Time O(n) — each node visited at most twice | Space O(1) — pure pointer rewiring

**Blind 100 Note:** This is the "harder sibling" of Reverse Linked List (LC 206) and Swap Nodes in Pairs (LC 24). It teaches **segment-based in-place reversal with sentinel nodes** — a pattern that reappears in Reverse Linked List II (LC 92), Rotate List (LC 61), and Swap Nodes in Pairs. Master the "find kth → reverse → reconnect" loop and you own the whole family.

**Contest Tips:**
- **Edge cases:** `k == 1` (return head immediately — no work), list length not divisible by `k` (tail stays in original order — the `if not kth: return` handles it), empty list.
- **Python trick:** `ListNode(0, head)` uses the two-arg constructor — cleaner than setting `.next` manually.
- **Common mistake:** Forgetting to reset `curr` to `groupPrev.next` (not `kth`) before reversing, or mis-wiring `groupPrev = old_head` at the end (must advance to the *old* head, which is now the tail).
- **Debug tip:** Draw the 4 pointers (`groupPrev`, `kth`, `groupNext`, `old_head`) on paper for `k=3` — off-by-one bugs live here.
- **Follow-up they may ask:** "Can you do it in O(1) space without recursion?" — yes, that's exactly this solution.

### 📷 Learning — Photography
> `2026-12-08 16:26:28`

#### 📷 Today's Concept: Post — RAW vs JPEG: Pros and Cons in Practice

**What it is:** RAW files store unprocessed sensor data, while JPEGs are compressed, camera-processed images with baked-in color, contrast, and sharpening. Think of RAW as a negative you develop later and JPEG as a Polaroid that's finished the moment you shoot.

**Why it matters:** RAW gives you 2-3 stops of highlight/shadow recovery and full white balance control in post—critical for landscapes with bright skies or mixed street lighting. JPEG saves card space and delivers shareable files instantly, but limits your editing ceiling.

**How to apply it:**
1. Shoot RAW for portraits and landscapes—skin tones and dynamic range benefit most from post flexibility.
2. Use RAW+JPEG when you need instant delivery (events, social) but want editing headroom.
3. For street, try JPEG with a baked-in Creative Look (e.g., FL or IN) for a filmic, no-edit workflow.
4. Expose RAW slightly brighter (ETTR) since highlights recover well; protect highlights harder in JPEG.
5. Batch-edit RAW in Lightroom/Capture One; keep JPEGs for quick culling and sharing.

**Sony A7C tip:** Set Image Quality to RAW+JPEG via MENU → Shooting → Image Quality, and assign a Creative Look (FL for cinematic street) so your JPEGs are usable straight out of camera.

**Common mistake:** Shooting JPEG "to save time," then discovering blown skies or wrong white balance you can't fix. If a shot matters, shoot RAW—storage is cheap, missed edits aren't.

### 📚 Learning — Tech
> `2026-12-08 16:26:24`

#### 📚 Today's Concept: Event-Driven Architecture

**What it is:** Event-Driven Architecture (EDA) is a design pattern where components communicate by producing and consuming events—immutable records of something that happened—rather than calling each other directly. Producers emit events without knowing who listens; consumers react independently, decoupling the two sides.

**When to use it:** Use it when you need loose coupling, async scalability, or multiple independent reactions to the same trigger—e.g., an e-commerce order placement that must trigger inventory, email, and analytics without blocking checkout.

**Example:**
```python
# Producer
bus.publish("order.placed", {"order_id": 42, "total": 99.0})

# Consumers (independent, unaware of each other)
@bus.on("order.placed")
def reserve_inventory(e): inventory.reserve(e["order_id"])

@bus.on("order.placed")
def send_receipt(e): email.send(e["order_id"])
```

**Gotcha:** People assume events are reliable and ordered by default. Most brokers (Kafka, SQS, RabbitMQ) offer at-least-once delivery with possible duplicates and reordering—so consumers must be idempotent and you must design for eventual consistency, not immediate reads-after-writes.

### 🎬 Learning — YouTube
> `2026-12-08 16:26:32`

#### 🎬 今日主題：Script — 轉場口播技巧：如何讓觀眾一直看下去
**類別：** 腳本

**是什麼：** 轉場口播是在畫面切換前後，用一句話把觀眾的注意力「交接」到下個段落。它像鉤子，讓觀眾不會在轉場時滑走。

**為什麼重要：** 新手常以為畫面漂亮就夠，但觀眾流失多半發生在段落轉換處。一句好的轉場口播能讓觀看時長明顯提升。

**怎麼做：**
1. 每個段落結尾留「懸念句」：例如「但接下來發生的事，讓我後悔沒早點買這個鏡頭」。
2. 用「問題→解答」結構：先拋問題，轉場後再回答。
3. 口播時機對齊剪輯點：講完最後一個字才切畫面，避免聲音被切斷。
4. 轉場句控制在 10 字內，講太快觀眾聽不清。
5. 錄口播時看鏡頭、語氣上揚，剪輯時可加字幕強化。

**新手常犯的錯：** 把轉場口播錄在畫面切換後才講，導致觀眾已經分心。解法：先寫好轉場句，拍攝時對著鏡頭講完再切 B-roll。

**延伸 idea：** 拍一支「用 A7C 拍旅遊 Vlog 的三個轉場技巧」，每個技巧示範前後對比，結尾用轉場口播帶到下一支影片預告。
