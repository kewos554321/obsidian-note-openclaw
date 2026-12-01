---
date: 2026-12-01
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-01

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

- **Agent 工程全面開花，今天必讀三篇：** Google Gemini API 新增 Tool Retrieval（數百工具省 token）、Vertex AI Agent Retrieval 一鍵從檔案到引用答案、以及「意圖劫持」防禦的語意治理政策 — 如果你在做 agentic 系統，這三篇直接影響架構設計。[Tool Retrieval](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) · [Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/) · [意圖劫持防禦](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)
- **DoorDash 把 LLM 搜尋成本砍 98% 且不掉準確率** — 生產環境 LLM 優化的實戰案例，值得存起來當 reference。[Link](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/)
- **AI 交易全面點火：AVGO +7.79%、GOOGL +7.35%、ARM +6.07%** — 你的 watchlist 前三名全是 AI 基建/客製晶片，S&P 500 同步大漲 2.25%，risk-on 明確。留意 PLTR −2.20%、MSFT −1.15% 為唯二下跌。（註：watchlist 估值數據全為 N/A，僅能看價格動能）
- **12 月機票與採購時機雙提醒：** 日本線 12/1–15 是年底旺季前的甜蜜點、歐洲聖誕市集週（12/10–24）票價會飆；相機/潛水裝備則鎖定 **雙12（12/12）** 線上檔期 + 光華/墾丁淡季議價，但熱門機種別等太久（12 月有漲價缺貨風險）。
- **LeetCode 417 反向思考陷阱：** 別從每個格子 DFS（O((RC)²) 會 TLE），改從海洋邊界「往高處淹」再取交集 — 跟 130、1020、542 同一套路。今日另有每日挑戰 #1307 Ugly Number III（二元搜尋+容斥）。

---

- 💻 **Tech:** Agent harness 指南、DoorDash 省 98% 成本案例、Muon vs SGD 理論解釋、Cloudflare 開源 Clairic 模型。
- 🤖 **AI 公司動態:** 全是 Tesla（Optimus 撐 AI 敘事、法國 11 月註冊暴增 478.9%），今日無 OpenAI/Anthropic 產品消息。
- 🔵 **Google:** Gemini Tool Retrieval、Vertex Agent Retrieval、語意治理防注入、Agent 異常偵測跨雲、MoE 訓練上 8K Ironwood TPU。
- 📈 **Markets:** 美股領漲（S&P +2.25%），台股 +1.02% 跟漲但保守，日經 +0.47% 動能最弱。
- 🏠 **台灣房市:** 高總價蛋黃區「高價慢銷」、租賃市場熱絡的雙軌格局；自住鎖捷運中小坪數、投資看台中學區/產業廊帶。
- 📊 **Watchlist:** AVGO/GOOGL/ARM 領漲，PLTR/MSFT 唯二收黑，估值欄全 N/A 只能看價格。
- 🌍 **World News:** 西岸教堂遭縱火、金正恩訪習、法國 IS 宣傳者判 16 年、LA 嚴防致災風暴、Hasan 死刑暫緩。
- 📷 **Camera Deals:** 雙12 鎖公司貨機身、光華月底議價空間最大、日本代購注意國際保固不適用台灣。
- 🤿 **Dive Gear Deals:** 東北角季風轉墾丁/小琉球/綠島，淡季店家議價空間大，大裝備等年終出清。
- ✈️ **Flight Tips:** 各航線訂票窗口一次看（日本 6–10 週、歐美

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-01 19:59:29`

#### Hacker News
- [Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/) ⭐691
- [Cloudflare Clairic System One Extraction Models Are Now Open-Weight](https://blog.cloudflare.com/open-clairic/) ⭐189
- [CrowdGPT – A Collaboratively Trained AI](https://www.crowdgpt.net/) ⭐490
- [Show HN: A GUI for polishing the text your coding agent writes](https://draftmux.raine.dev/) ⭐6
- [The Exponential Rise of Agent Instruction Files](https://homes.cs.washington.edu/~reshabh/posts/exponential-rise-of-agent-instruction-files.html) ⭐14
- ['Big fat lady' hawk who ate too many chickens to fly soars free once again](https://www.cbc.ca/radio/asithappens/hefty-hawk-released-9.7439479) ⭐10
- [People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future/) ⭐267
- [The Camera Caps Kenyans Are Paid to Wear While Going About Daily Lives](https://www.tuko.co.ke/people/family/647605-nairobi-mysterious-camera-caps-kenyans-paid-wear-daily-lives/) ⭐57
- [A Visual Guide to Agent Harnesses](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-agent-harnesses) ⭐328
- [DoorDash reduced LLM search costs by 98% without losing accuracy](https://careersatdoordash.com/blog/how-doordash-reduced-llm-search-costs-by-98-without-losing-accuracy/) ⭐228

#### HuggingFace
- [Harness^2: Building Robotic Harnesses with a VLM Harness for Fine-Grained Manipulation](https://huggingface.co/papers/2611.41846)
- [Long-horizon Compositional Manipulation via Meta-Network Dynamic Adaptation](https://huggingface.co/papers/2611.37211)
- [TeleMedBench: Evaluating Clinical Agents in Interactive Online Consultations](https://huggingface.co/papers/2611.38796)
- [Measure Then Revise: Budgeted Compute Routers From a Harness Self-Improvement Loop](https://huggingface.co/papers/2611.39968)
- [HumanDec: Are System One Decision Models Better Predictors of Human Visual Choices?](https://huggingface.co/papers/2611.41675)
- [Clipstral: Image, Video, and Multilingual Text Embedder](https://huggingface.co/papers/2611.40240)

#### ArXiv
- [SelfGuard: Self-Supervised Deviation Modeling for Multi-Modal Jailbreak Detection](http://arxiv.org/abs/2611.41910v1)
- [RoboPSer: Reliable and Diverse Robotic Pen Spinning via Guided Model-to-Policy Refinement](http://arxiv.org/abs/2611.41908v1)
- [When and Why Muon Wins: A Complexity-Theoretic Separation from SGD](http://arxiv.org/abs/2611.41906v1)
- [EnvOpt: Closed-Loop Environment Optimization for Agent Post-Training](http://arxiv.org/abs/2611.41901v1)
- [Hodge Spectral Concentration in Simplicial Complex Neural Networks](http://arxiv.org/abs/2611.41894v1)
- [FlowSplat: Global Gaussian Allocation for Sparse-View Reconstruction Using Normalizing Flows](http://arxiv.org/abs/2611.41893v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-01 19:59:37`

#### Tesla
- [This Week In Energy Transition - Innovative Shifts Driving the Future of Clean Energy](https://finance.yahoo.com/energy/articles/week-energy-transition-innovative-shifts-113700742.html)
- [Social Buzz: Wallstreetbets Stocks Mostly Advancing Premarket Tuesday; Bloom Energy, Nvidia to Open Higher](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mostly-113131385.html)
- [Can Tesla's Robots Save The AI Trade In 2027?](https://finance.yahoo.com/technology/ai/articles/teslas-robots-save-ai-trade-111941297.html)
- [Tesla’s November Registrations Rise 478.9% in France as Denmark and Sweden Record Gains but Norway Declines](https://finance.yahoo.com/markets/stocks/articles/tesla-november-registrations-rise-478-110447595.html)

### 🔵 Google 動態
> `2026-12-01 19:59:33`

#### Google AI Blog
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
- [We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)
- [How Gemini is changing the game for Golden State's organization and fans.](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/)
- [A more tailored Google Search that’s uniquely yours](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/)
- [Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)
#### Google Blog
- [What this year’s Black Friday trends say about how people shop](https://blog.google/products-and-platforms/products/shopping/black-friday-trends-2026/)
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
- [We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)
- [15 years of investing in Colombia’s talent and future](https://blog.google/company-news/outreach-and-initiatives/google-org/15-years-investing-colombia-talent-future/)
- [We’re launching Humanity’s First Exam and a Kaggle hackathon to test LLM reliability.](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)
#### Google Developers
- [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)
- [From Files to Cited Answers in One API Call: Managed Ingestion and SearchDocuments in Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/)
- [Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)
- [Agent Anomaly Detection: Safeguarding agents across other clouds](https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/)
- [How to handle user, connector, and agent auth in Gemini Enterprise with a custom UI](https://developers.googleblog.com/how-to-handle-user-connector-and-agent-auth-in-gemini-enterprise-with-a-custom-ui/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-01 19:59:39`

#### Indices
- S&P 500: 7,344.73 ▲2.25%
- 台股加權: 41,540.04 ▲1.02%
- 日經 225: 60,355.85 ▲0.47%

### 🏠 台灣房市
> `2026-12-01 20:00:31`

#### AI 分析
## 台灣房市觀察（2026-12-01）

**1. 整體趨勢**
高總價住宅大樓仍有穩定成交動能，實價登錄115S3揭露多筆總價5,700萬至2.9億元交易，單價落在27.5萬～45.7萬/㎡（約每坪90萬～151萬），顯示蛋黃區高資產族群買盤未退。租賃市場掛牌活躍，捷運沿線、學區、可租補物件供給明顯增加，反映自住與租屋需求並存、市場呈「高價慢銷、租賃熱絡」的雙軌格局。

**2. 值得注意的地區與物件**
- **高單價指標**：144.7㎡成交單價45.7萬/㎡、399.6㎡達44.9萬/㎡，屬精華地段大坪數產品，總價門檻高但單價支撐強。
- **租賃熱區**：台北信義麟光、永和頂溪、中山北路商圈，及台中興大、北屯、沙鹿等捷運/學區/產業廊帶，掛牌密集、可租補與寵物友善物件增多。
- **新竹竹北**：勝利十一路邊間高樓雙車位物件，反映竹科自住換屋需求仍具支撐。

**3. 對自住者建議**
優先鎖定捷運站步行可及、有管理員與天然氣的中小坪數產品（如麟光2+2房、頂溪三房），議價空間優於高總價大坪數；善用租金補貼與可寵物件篩選，降低持有成本。

**4. 對投資者建議**
高總價大樓單價已高、去化較慢，宜聚焦總價帶2,000～4,000萬、單價合理的中坪數產品；租賃型投資可布局台中學區（興大、北屯）與沙鹿產業廊帶，留意投報率與空置風險，避免追高精華區大坪數。

**5. 風險提醒**
實價登錄高總價樣本集中精華區，不宜過度解讀為全面回溫；租賃掛牌量增可能壓縮租金成長，投資前應核算淨投報率與持有稅費。

#### 591 最新
- [台北市信義區和平東路三段391巷😍麟光站😍天然氣2+2房✨有管理員](https://rent.591.com.tw/rent-detail-22439517.html)
- [新竹縣竹北市勝利十一路竹北巨人愛家邊間高樓雙車](https://sale.591.com.tw/sale-detail-21353374.html)
- [新北市永和區信義路【樸和團隊】頂溪捷運🍎昇陽國詠高樓電梯三房🍎車位可另租](https://rent.591.com.tw/rent-detail-22323495.html)
- [台中市南區國光路學府/興大☘精品IKEA時尚☘採光大空間☘木地板獨曬☘便宜租](https://rent.591.com.tw/rent-detail-22439515.html)
- [台中市北屯區北平路四段電梯美房❤全新完工❤可寵可狗❤子母車❤](https://rent.591.com.tw/rent-detail-22439514.html)
- [高雄市湖內區民權路30巷大湖全新套房出租](https://rent.591.com.tw/rent-detail-22439513.html)
- [台中市沙鹿區永寧路一段⭕沙鹿【勝麗交響曲】⭕可租補⭕次頂樓邊間雙陽台⭕美2房平車](https://rent.591.com.tw/rent-detail-22439512.html)
- [台北市中山區中山北路三段中山北路捷運商圈辦公.裝潢優.有茶水間.近停車場](https://rent.591.com.tw/rent-detail-22439393.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-01 20:00:02`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 152.55 ▲1.37% |
| Market Cap | $3.68T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.79 |
| Beta | 2.25 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Nvidia debuts Nemotron 4 family of open AI models at first GTC since CEO saga](https://finance.yahoo.com/technology/article/nvidia-debuts-nemotron-4-family-of-open-ai-models-at-first-gtc-since-ceo-saga-115427724.html) — Yahoo Finance
- [Nvidia Launches Open Portfolio of Products That Extracts Location Data From 5G Signals](https://finance.yahoo.com/technology/ai/articles/nvidia-launches-open-portfolio-products-115042884.html) — MT Newswires
- [Nvidia debuts space-based AI server for orbital data centers at GTC DC event](https://finance.yahoo.com/technology/article/nvidia-debuts-space-based-ai-server-for-orbital-data-centers-at-gtc-dc-event-100000888.html) — Yahoo Finance

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 427.78 ▲0.76% |
| Market Cap | $701.60B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.23 |
| Beta | 2.49 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Does Broadcom's Debt Load Pose a Risk to the Stock's Outlook for FY27? (Revised)](https://finance.yahoo.com/markets/stocks/articles/does-broadcoms-debt-load-pose-085300569.html) — Zacks
- [Nokia Selected by Neysa Networks for Data Center Networking Infrastructure](https://finance.yahoo.com/technology/ai/articles/nokia-selected-neysa-networks-data-083203514.html) — MT Newswires
- [How AI Design Gains Will Impact AMD Stock Investors](https://finance.yahoo.com/markets/stocks/articles/ai-design-gains-impact-amd-060750186.html) — Simply Wall St.

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 487.20 ▼1.15% |
| Market Cap | $3.62T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.69 |
| Beta | 1.04 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Nvidia debuts Nemotron 4 family of open AI models at first GTC since CEO saga](https://finance.yahoo.com/technology/article/nvidia-debuts-nemotron-4-family-of-open-ai-models-at-first-gtc-since-ceo-saga-115427724.html) — Yahoo Finance
- [Anthropic CEO Drops Bold Proposal That Could Reshape AI](https://finance.yahoo.com/technology/ai/articles/anthropic-ceo-drops-bold-proposal-112048735.html) — GuruFocus.com
- [Own Nvidia by Dec. 2 to Qualify for Its Dec. 23 Dividend. Here's How Many Shares You'd Need for $1,000 in Yearly Dividends.](https://finance.yahoo.com/markets/stocks/articles/own-nvidia-dec-2-qualify-103502200.html) — Motley Fool

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 295.16 ▲7.35% |
| Market Cap | $3.59T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.34 |
| Beta | 1.23 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Social Buzz: Wallstreetbets Stocks Mostly Advancing Premarket Tuesday; Bloom Energy, Nvidia to Open Higher](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mostly-113131385.html) — MT Newswires
- [Jefferies Doubles Down on Google Stock After Major AI Win](https://finance.yahoo.com/technology/ai/articles/jefferies-doubles-down-google-stock-113016609.html) — GuruFocus.com
- [Who Signed Google's $561 Billion Of Cloud Contracts?](https://finance.yahoo.com/technology/ai/articles/signed-googles-561-billion-cloud-112145667.html) — Trefis

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 258.74 ▲1.82% |
| Market Cap | $2.80T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.55 |
| Beta | 1.50 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Who Signed Google's $561 Billion Of Cloud Contracts?](https://finance.yahoo.com/technology/ai/articles/signed-googles-561-billion-cloud-112145667.html) — Trefis
- [Amazon drones take off in Mt. Juliet, Hermitage and Lebanon](https://finance.yahoo.com/technology/articles/amazon-drones-off-mt-juliet-110652901.html) — The Tennessean
- [Wall Street is wrestling with the ghosts of two Decembers past: Chart of the Day](https://finance.yahoo.com/markets/article/wall-street-is-wrestling-with-the-ghosts-of-two-decembers-past-chart-of-the-day-110000720.html) — Yahoo Finance

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 633.47 ▲0.72% |
| Market Cap | $1.62T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.94 |
| Beta | 1.28 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Nvidia Stock At $153: Can Congress Sink It?](https://finance.yahoo.com/markets/stocks/articles/nvidia-stock-153-congress-sink-110253332.html) — Trefis
- [Scotiabank Upgrades Meta Platforms to Sector Outperform From Sector Perform, Price Target is $750](https://finance.yahoo.com/markets/stocks/articles/scotiabank-upgrades-meta-platforms-sector-110106000.html) — MT Newswires
- [Own Nvidia by Dec. 2 to Qualify for Its Dec. 23 Dividend. Here's How Many Shares You'd Need for $1,000 in Yearly Dividends.](https://finance.yahoo.com/markets/stocks/articles/own-nvidia-dec-2-qualify-103502200.html) — Motley Fool

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 324.30 ▲7.79% |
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
- [Own Marvell Or Broadcom? Watch Cash, Not AI Sales](https://finance.yahoo.com/markets/stocks/articles/own-marvell-broadcom-watch-cash-112603816.html) — Trefis
- [Should You Buy Broadcom Stock Before the End of 2026?](https://finance.yahoo.com/markets/stocks/articles/buy-broadcom-stock-end-2026-102002566.html) — Motley Fool
- [Analysis-US investors seek protection from market falls as tech risks multiply​](https://finance.yahoo.com/markets/options/articles/analysis-us-investors-seek-protection-100342777.html) — Reuters

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 171.32 ▲6.07% |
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
- [Dear Arm Stock Fans, Nvidia’s CEO Drama May Have Just Handed You a Huge Win](https://finance.yahoo.com/technology/ai/articles/dear-arm-stock-fans-nvidia-193825406.html) — Barchart
- [Arm vs. Sandisk: Which Tech Stock Is the Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/arm-vs-sandisk-tech-stock-193202338.html) — Motley Fool
- [Applied Materials Is Up 32% This Year. Can AMAT Stock Get Back to $400?](https://finance.yahoo.com/markets/stocks/articles/applied-materials-32-amat-stock-165449992.html) — 24/7 Wall St.

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 168.39 ▼2.20% |
| Market Cap | $388.43B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 36.08 |
| Beta | 1.62 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Surf Air Mobility Signs OperatorOS Contract with QuikCharter](https://finance.yahoo.com/technology/articles/surf-air-mobility-signs-operatoros-113000887.html) — Business Wire
- [Nvidia Expands US AI Infrastructure Across Energy, Robotics and Healthcare](https://finance.yahoo.com/technology/ai/articles/nvidia-expands-us-ai-infrastructure-111724710.html) — MT Newswires
- [Bernstein Initiates Palantir Technologies at Outperform With $274 Price Target](https://finance.yahoo.com/markets/stocks/articles/bernstein-initiates-palantir-technologies-outperform-110935236.html) — MT Newswires

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 23.78 ▲2.02% |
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
- [Super Micro Computer Expands Data Center Building Block Solutions Portfolio](https://finance.yahoo.com/technology/articles/super-micro-computer-expands-data-114340854.html) — MT Newswires
- [Supermicro Begins High-Volume Production and Delivery of Expanded AI Data Centre Infrastructure Portfolio](https://finance.yahoo.com/technology/ai/articles/supermicro-begins-high-volume-production-111140187.html) — InvestorsHub
- [Supermicro's DCBBS Architecture Unifies Data Center Infrastructure and Operations with AI-Driven Software and Service Solutions](https://finance.yahoo.com/technology/ai/articles/supermicros-dcbbs-architecture-unifies-data-052000506.html) — PR Newswire

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 413.73 ▲3.43% |
| Market Cap | $1.64T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 15.01 |
| Beta | 1.74 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [This Week In Energy Transition - Innovative Shifts Driving the Future of Clean Energy](https://finance.yahoo.com/energy/articles/week-energy-transition-innovative-shifts-113700742.html) — Simply Wall St.
- [Social Buzz: Wallstreetbets Stocks Mostly Advancing Premarket Tuesday; Bloom Energy, Nvidia to Open Higher](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mostly-113131385.html) — MT Newswires
- [Can Tesla's Robots Save The AI Trade In 2027?](https://finance.yahoo.com/technology/ai/articles/teslas-robots-save-ai-trade-111941297.html) — Trefis

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 672.84 ▲2.12% |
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
- [Take Your IRA Withdrawal Without Selling VOO](https://finance.yahoo.com/markets/options/articles/ira-withdrawal-without-selling-voo-111528854.html) — Trefis
- [ETFs Pull In $24.8B as Investors Buy the Dip](https://finance.yahoo.com/markets/stocks/articles/etfs-pull-24-8b-investors-232553912.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-01 20:00:34`

- [Israeli extremists set fire to churches in West Bank, drawing outrage](https://www.bbc.co.uk/news/articles/cmn907005893o?at_medium=RSS&at_campaign=rss)
- [North Korea's Kim Jong Un meets Xi Jinping on state visit to Beijing](https://www.bbc.co.uk/news/articles/c6zjrp3lk84zo?at_medium=RSS&at_campaign=rss)
- [French mother sentenced to 16 years for role as IS propagandist](https://www.bbc.co.uk/news/articles/cj04wgw4z6zno?at_medium=RSS&at_campaign=rss)
- [Los Angeles braces for 'life-threatening' storms and flash floods](https://www.bbc.co.uk/news/articles/cvze760e47ddo?at_medium=RSS&at_campaign=rss)
- [Nvidia's Huang faces national security questions from Congress over alleged China spy](https://www.bbc.co.uk/news/articles/cv5y1l4k1gwdo?at_medium=RSS&at_campaign=rss)
- [US judge pauses planned firing squad execution of Fort Hood attacker](https://www.bbc.co.uk/news/articles/cw30gv1myq3vo?at_medium=RSS&at_campaign=rss)
- [Anthropic says it has found potential flaws in encryption technology](https://www.bbc.co.uk/news/articles/c6y80vl349zko?at_medium=RSS&at_campaign=rss)
- [Pakistan asks Netflix to block Indian content in tit-for-tat move](https://www.bbc.co.uk/news/articles/c9n70e4g3r7yo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-01 20:00:47`

#### AI Tips
# 📷 台灣攝影採購 & 今日技巧（2026-12-01）

## 【購買優惠】12月採購攻略

**通路比較（相機/鏡頭）**
| 通路 | 適合買什麼 | 注意 |
|---|---|---|
| **PChome 24h** | 公司貨機身、記憶卡、腳架 | 到貨快；比價看「刷卡回饋+折價券」疊加 |
| **momo** | 促銷檔期常殺機身/kit組 | 雙12（12/12）是重點檔，先加購物車等折價券 |
| **光華商場** | 鏡頭、二手、議價空間大 | 現金價可談；當場驗貨、確認保固卡與發票 |
| **日本代購** | 日系鏡頭、二手良品 | 注意匯率、關稅、**國際保固通常不適用台灣**；機身維修麻煩 |
| **二手（旋轉拍賣/DCView/攝影社團）** | 鏡頭、副廠配件 | 面交測快門數、對焦、入塵；要求原廠盒保 |

**12月季節性時機**
- **雙12（12/12）**：momo/PChome 機身與 kit 組折扣最兇，鎖定「公司貨」。
- **年底出清**：光華店家拼業績，月底最後一週議價空間最大。
- **週年慶尾聲**：百貨相機櫃（如法雅客）滿額贈+刷卡回饋，適合買公司貨機身。
- **日本年末特賣**：代購可撿日系鏡頭，但**12月物流塞車**，別壓聖誕前到貨。
- ⚠️ 提醒：12月是**漲價/缺貨風險期**（匯率+年後調價），熱門機種別等太久。

---

## 【今日攝影技巧】「減法構圖」＋ 負空間練習

**技巧**：拍之前先問「這張照片**最少**需要什麼？」——把畫面裡不服務主題的元素移出框（換角度、走近、蹲低），用**

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-01 20:00:52`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（北台灣）**
- **潛水貨倉（Dive Warehouse）**：台北市區，代理多個國際品牌，常有年終出清。12月可問「年度庫存特賣」，蛙鞋、防寒衣折扣較深。
- **海人潛水／藍鯨潛水**：北海岸一帶，適合順便安排東北角潛旅時現場試裝。
- **台中／高雄**：可找當地教練店（如墾丁大街周邊店家），12月墾丁淡季，店家議價空間大，防寒衣、BCD 常有組合價。

**線上**
- **PChome／momo**：12月有雙12（12/12）檔期，適合買小配件（面鏡、呼吸管、手套、防水袋）。
- **蝦皮**：比價快，但注意水貨保固；建議選有實體店的賣家。
- **Facebook 社團**：「台灣潛水交流買賣」「潛水裝備二手交流」— 12月不少人換季出清二手裝備，適合預算有限者，但務必面交驗貨（檢查橡膠老化、氣瓶閥、電腦錶電池）。

**12月季節提示**
- 台灣東北角冬季東北季風強、能見度差，多數人轉往**墾丁、小琉球、綠島**（水溫約 24–26°C）。此時店家推「冬季潛旅＋裝備」套裝，可談折扣。
- 雙12、聖誕／跨年檔期是線上小配件入手時機；大型裝備（調節器、BCD）建議等店家年終出清或農曆年前換季

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-01 20:00:41`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Actionable Tips

**Japan (Tokyo/Osaka/Sapporo)**
December is peak (year-end holidays + ski season for Sapporo), but early December (Dec 1–15) is a sweet spot before the Dec 20+ surge. Book 6–10 weeks out; LCCs (Tigerair Taiwan, Peach, Scoot) on TPE–NRT/KIX run NT$5,000–8,000 one-way if you book by mid-December for early-January departures. Watch Peach's "Winter Sale" and Scoot's Tuesday flash fares.

**Thailand (Bangkok/Chiang Mai)**
Peak season (cool, dry weather) — Chiang Mai especially books up for Dec–Jan. Book 8–12 weeks ahead; Thai Lion Air, VietJet (via SGN), and AirAsia X offer TPE–BKK around NT$6,000–9,000 round-trip. Watch AirAsia's "Free Seats" promos and VietJet's 0đ base-fare sales (book 3–4 months out for best value).

**Europe (any major city)**
Off-peak (winter) = cheapest fares of the year, but Christmas market weeks (Dec 10–24) spike. Book 10–14 weeks out; China Airlines/EVA direct to AMS/VIE/LHR or one-stop via Istanbul (Turkish) / Doha (Qatar) often NT$22,000–28,000 round-trip. Watch EVA's "Early Bird" and Turkish Airlines' December sales for sub-NT$25k fares.

**USA (West/East Coast)**
Off-peak except Dec 18–Jan 3 holiday peak. Book 8–12 weeks ahead; EVA/China Airlines direct TPE–LAX/SFO/SEA or TPE–JFK/ONT run NT$28,000–35,000 round-trip off-peak. Watch EVA's "Hello Kitty" route sales and China Airlines' winter promo; book by early December for pre-holiday departures.

**Egypt (Cairo)**
Peak (best weather, Nile cruises) — Dec is high season. Book 12–16 weeks out; no direct flights, so route via Istanbul (Turkish), Doha (Qatar), or Dubai (Emirates) — expect NT$35,000–45,000 round-trip. Watch Qatar Airways' "Stopover" packages and Turkish Airlines' December promo fares.

**Australia (Sydney/Melbourne)**
Peak (summer + Christmas) — Dec 20–Jan 5 is the most expensive window. Book 10–14 weeks ahead; China Airlines/EVA direct TPE–SYD/MEL or via HKG/SIN (Cathay, Singapore) run NT$28,000–38,000 round-trip. Watch China Airlines' "Early Bird" and Qantas' December sale; avoid booking after mid-December for holiday travel.

**Universal tip:** Set Google Flights/ Skyscanner alerts now (Dec 1) — December fares from TPE move fast, and LCC flash sales (Peach, Scoot, AirAsia, VietJet) typically drop on Tuesdays/W

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-01 20:00:54`

#### 📚 Today's Concept: Dividend Yield and Payout Ratio

What it is: Dividend yield is the annual dividend per share divided by the stock price, showing the cash return you get for each dollar invested. Payout ratio is the annual dividend per share divided by earnings per share, showing what fraction of profits the company pays out versus keeps.

Why it matters: Yield tells you income today, but payout ratio tells you whether that income is sustainable — a high yield with a payout ratio above 100% means the company is paying out more than it earns, a classic dividend-cut warning.

Example: A stock trades at $50 and pays $2 per share annually. Yield = $2 / $50 = 4%. If EPS is $4, payout ratio = $2 / $4 = 50%, meaning half of earnings is distributed and half retained. If EPS instead were $1.60, the payout ratio would be 125% — unsustainable.

Rule of thumb: Treat payout ratios above 80% (or above 100%) as a red flag, and remember a very high yield often signals a falling stock price rather than generosity.

### 🧩 LeetCode Blind 100
> `2026-12-01 20:01:00`

#### 🧩 Blind 100 — 417. Pacific Atlantic Water Flow [Graphs]
**連結:** https://leetcode.com/problems/pacific-atlantic-water-flow/
> 📅 **Today's Daily Challenge:** #1307 Ugly Number III [Medium] — Tags: Math, Binary Search, Combinatorics, Number Theory, Least Common Multiple, Euclidean Algorithm, Greatest Common Divisor, Inclusion-Exclusion Principle — https://leetcode.com/problems/ugly-number-iii/

# 417. Pacific Atlantic Water Flow

**Problem Type:** Graph traversal (multi-source BFS/DFS) — reverse thinking

**Key Insight:** Instead of asking "can water from cell (r,c) reach both oceans?", reverse the flow: start from each ocean's border and walk **uphill** (to neighbors with height ≥ current). Cells reachable from both ocean borders are the answer.

**Approach:**
1. Build two `visited` sets/matrices: `pacific` and `atlantic`.
2. Multi-source DFS/BFS from all Pacific-border cells (top row + left col) marking cells that can flow to Pacific.
3. Same from Atlantic-border cells (bottom row + right col).
4. Answer = intersection of the two reachable sets.

**Python3 Solution:**
```python
class Solution:
    def pacificAtlantic(self, heights: list[list[int]]) -> list[list[int]]:
        if not heights or not heights[0]:
            return []
        R, C = len(heights), len(heights[0])
        pac, atl = set(), set()

        def dfs(r, c, visited):
            visited.add((r, c))
            for dr, dc in ((1,0),(-1,0),(0,1),(0,-1)):
                nr, nc = r + dr, c + dc
                if (0 <= nr < R and 0 <= nc < C
                        and (nr, nc) not in visited
                        and heights[nr][nc] >= heights[r][c]):
                    dfs(nr, nc, visited)

        for c in range(C):
            dfs(0, c, pac)          # top row → Pacific
            dfs(R - 1, c, atl)      # bottom row → Atlantic
        for r in range(R):
            dfs(r, 0, pac)          # left col → Pacific
            dfs(r, C - 1, atl)      # right col → Atlantic

        return [list(cell) for cell in pac & atl]
```

**Complexity:** Time O(R·C) | Space O(R·C) — each cell visited at most twice (once per ocean).

**Blind 100 Note:** Classic "reverse the graph direction" trick — instead of simulating flow *out* of every cell (O((RC)²)), flood *in* from the boundaries. Same pattern as **Surrounded Regions (130)**, **Number of Enclaves (1020)**, and **01 Matrix (542)** (multi-source BFS). Teaches you to flip the problem when the naive direction is expensive.

**Contest Tips:**
- **Don't** DFS from every cell — that's the trap; it's O((RC)²) and TLEs.
- Use `set` of tuples for visited (fast membership, easy intersection with `&`). For very large grids, a `bytearray`/2D bool matrix is faster.
- Condition is `heights[nr][nc] >= heights[r][c]` — **uphill or flat**, not strictly greater (equal heights flow both ways).
- Handle empty input (`not heights or not heights[0]`).
- Recursion depth: worst case R·C ≈ 200×200 = 40k, exceeds default 1000 — either bump `sys.setrecursionlimit(10**6)` or use iterative BFS/stack. BFS is safer in contests.
- Return `list[list[int]]`, not tuples — LeetCode compares by value but be explicit.

### 📷 Learning — Photography
> `2026-12-01 20:01:08`

#### 📷 Today's Concept: Video — Dolly Zoom (Vertigo Effect) Technique

**What it is:** A dolly zoom is a camera move where you physically push in (or pull out) while simultaneously zooming the lens the opposite direction, keeping your subject the same size in frame. The background, however, expands or compresses dramatically — the "vertigo" effect Hitchcock made famous.

**Why it matters:** It creates a visceral sense of disorientation or sudden realization — the world seems to warp around a stable subject. It's a powerful storytelling beat for tension, revelation, or unease, not just a gimmick.

**How to apply it:**
1. Lock your subject's position and frame them at a medium shot.
2. Pick a lens with a real zoom range (24-70mm or 28-70mm works well).
3. Start wide (e.g., 28mm) and close to your subject; note their head-to-toe size in frame.
4. As you physically step backward, zoom in to keep their size constant — or reverse it (start tight/far, zoom out while stepping in).
5. Move smoothly and slowly; use a gimbal or dolly for the push, and practice matching zoom speed to your walk.

**Sony A7C tip:** Use a power-zoom-capable lens or a smooth manual zoom ring; enable **SteadyShot** and consider **Active** stabilization for handheld pushes. Shoot 4K for cropping flexibility.

**Common mistake:** Zooming and moving at mismatched speeds, so the subject visibly grows or shrinks. Fix it by rehearsing the move and watching your subject's framing, not the background — the warp should happen *around* them.

### 📚 Learning — Tech
> `2026-12-01 20:01:04`

#### 📚 Today's Concept: Blue-Green vs Canary Deployments

**What it is:** Blue-green runs two identical environments, switching all traffic from the old (blue) to the new (green) at once, with instant rollback by flipping back. Canary routes a small percentage of traffic to the new version, gradually increasing it while monitoring for errors.

**When to use it:** Use blue-green when you need atomic cutover and fast rollback for stateful or tightly coupled systems; use canary when you want to limit blast radius and validate behavior with real traffic. E.g., a payments API might use canary to catch regressions on 1% of users before full rollout.

**Example:**
```yaml
# Canary: 5% -> 25% -> 100%
traffic:
  - version: v1, weight: 95
  - version: v2, weight: 5   # promote if error rate < 0.1%
```
Blue-green equivalent: point the load balancer from `blue.internal` to `green.internal` in one step.

**Gotcha:** Blue-green doubles infrastructure cost and doesn't validate the new version under real traffic before cutover; canary requires solid observability and can silently fail if your metrics don't capture the regression (e.g., business KPIs, not just 5xx).

### 🎬 Learning — YouTube
> `2026-12-01 20:01:14`

#### 🎬 今日主題：開箱 — 科技開箱影片的 5 段腳本公式
**類別：** 開箱

**是什麼：** 把科技開箱影片拆成「鉤子→外觀→功能實測→優缺點→結論」五段固定結構，照順序拍完再剪。讓你不靠靈感也能穩定產出。

**為什麼重要：** 結構固定能降低剪輯混亂、加快後製，觀眾也更容易看完，直接影響完播率與推薦。

**怎麼做：**
1. 鉤子（0-15秒）：先給最震撼的畫面或一句結論，例如「這台值不值得買？」
2. 外觀：用 A7C 拍 2-3 個特寫與手持環繞，配旁白講材質、重量。
3. 功能實測：挑 2 個最有感的功能實際操作給觀眾看。
4. 優缺點：各列 2 點，誠實講缺點建立信任。
5. 結論：一句話給購買建議，引導留言。

**新手常犯的錯：** 開頭先自我介紹、鋪陳太久，觀眾前 10 秒就滑走。解法：把最精彩畫面或結論剪到最前面。

**延伸 idea：** 拍「A7C 一機搞定旅遊 Vlog？實測 3 個場景」——用五段公式開箱自己的相機，順便示範拍攝流程。
