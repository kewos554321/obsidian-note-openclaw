---
date: 2026-12-07
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-07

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

- **AI 硬體股全面重挫，台股加權指數暴跌 4.02%** — NVDA -7.81%、AMD -8.01%、AVGO -6.81%、ARM -7.15%，S&P 500 僅跌 1.41%，資金明顯從 AI 硬體輪出。台股跌幅遠超區域同儕，若你有持股或考慮加碼，今天是重新檢視基本面的時機。[Watchlist 數據]
- **Gemini API 支援對話中途更新 system instructions** — 對正在開發 agent 的你直接可用，能動態調整行為而保留上下文。同時 Google Antigravity 進駐 Eclipse Marketplace，企業 IDE 工作流多了新選擇。[Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) · [Antigravity](https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/)
- **LG Energy Solution（Tesla 電池供應商）遭網攻全面停產** — 潛在衝擊 Tesla 電池供應鏈，值得留意後續對 EV 交車與相關台廠供應鏈的漣漪效應。[Link](https://finance.yahoo.com/technology/articles/south-korean-battery-maker-lg-041400586.html)
- **12 月機票與裝備檔期開跑** — 雙12（12/12）是 PChome/momo 相機與潛水裝備折扣主戰場；機票方面 LCC（Tigerair、Peach、Scoot、VietJet）年末閃購是訂 1–3 月旅行的最佳時機。日本雪季/年末機票需提前 3–4 個月，歐洲避開 12/20–1/3 可省 30–50%。[Flight Tips]
- **LeetCode Blind 100 #73 Set Matrix Zeroes** — 經典 in-place sentinel 技巧，用首行首列當標記陣列做到 O(1) 空間；今日 Daily Challenge 是 #2191（Greedy/DP）。[Problem](https://leetcode.com/problems/set-matrix-zeroes/)

---

- 💻 **Tech**: LLM UI/UX 反模式清單、agent memory「苦澀教訓」、Gemini 對話中更新指令、Mirage 22MB 邊緣 VLM、成本感知 LLM routing。
- 🤖 **AI 公司動態**: 全為 Tesla 相關（LG 停產、23 小時交易、Cathie Wood 看多 BTC、飛行車 CEO 言論）；今日無 OpenAI/Anthropic 消息。
- 🔵 **Google 動態**: Gemini API 對話中指令、Antigravity 進 Eclipse、agent token 濫用偵測、MedGemma 2 開源、Ironwood TPU 上 MoE 訓練 8K 晶片實測。
- 📈 **Markets**: 台股 -4.02% 領跌區域，S&P -1.41%，日經僅 -0.29%，避險情緒濃、台灣明顯落後。
- 🏠 **台灣房市**: 信用管制下量縮盤整，蛋黃撐盤、蛋白議價空間擴大，自住可談總價+車位，投資避高總價重劃區。
- 📊 **Watchlist**: AI 半導體全面重挫（NVDA/AMD/AVGO/ARM 最慘），大型平台股相對抗跌，估值數據全 N/A 僅能看價。
- 🌍 **World News**: Eisenkot 稱可組以色列政府、美軍 F-16 友軍誤擊、MH370 搜索重啟、23 小時華爾街交易在亞洲啟動、Le Pen 赴義大利右翼活動。
- 📷 **Camera Deals**: 12 月通路比較（PChome/momo/光華/代購/二手）+ 雙12 檔期；今日技巧為逆光輪廓光人像。
- 🤿 **Dive Gear Deals**: 北台灣實體店與線上通路指南，12 月東北角淡季議價空間大 10–15%，防寒衣注意冬季厚度。
- ✈️ **Flight Tips**: 各航線訂票提前期與最便宜航空，雙12 LCC 閃購是 1–3 月旅行關鍵。
- 📚 **Learning — Finance**: P/E 比率概念、

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-07 12:24:18`

#### Hacker News
- [Sovereign Agents: The Pathway to Irreversible Loss of Control](https://www.cnas.org/publications/reports/sovereign-agents) ⭐36
- [I spent $715 trying to claim the Pangram bounty using the LessWrong corpus](https://www.lesswrong.com/posts/JgPRrqnRHqENDmTCy/i-spent-usd715-trying-to-claim-the-pangram-bounty-using-the) ⭐38
- [NSA weighing restrictions on AI-powered cryptography work](https://www.reuters.com/world/us-nsa-weighing-restrictions-ai-powered-cryptography-work-2026-12-06/) ⭐217
- [LLM UI smells and how to avoid them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb) ⭐836
- [Claude now burns your own tokens preparing bug reports for Anthropic](https://twitter.com/game00dev/status/2129709935953076495) ⭐232
- [The bitter lesson for agent memory](https://hatchery.build/blog/the-bitter-lesson-for-agent-memory) ⭐585
- [Learnings from running an LLM honeypot network](https://vectoral.com/blog/llm-honeypot-network) ⭐87
- [Mainline Linux 7.1 on the $29 Cubie A7Z – Dual 4-Lane ISP and Open NPU](http://allthingsembedded.blogspot.com/2026/12/cubie-a7z-v2-boot-up-on-mainline-linux.html) ⭐31
- [Mirage: VLM and OCR and Detection and Segment and Decide in 22 MB](https://cactuscompute.com/blog/mirage) ⭐70
- [Mid-conversation system instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/) ⭐92

#### HuggingFace
- [ProgramGen: Scalable Environment Construction for Long-Horizon Coding Agents](https://huggingface.co/papers/2612.03336)
- [Toward Social World Models: Emergent Stories and Playable Cinematic Worlds](https://huggingface.co/papers/2611.35062)
- [PokéWorld: Training Video World Models for an Hours-Long Role-Playing Game](https://huggingface.co/papers/2612.07628)
- [Robots Should Not Start Over](https://huggingface.co/papers/2612.05284)
- [NatureSwarm: Nature-Inspired Coordination for Large-Scale LLM Multi-Agent Systems](https://huggingface.co/papers/2612.06455)
- [CodeV: Taming Video Generation via Agentic Coding](https://huggingface.co/papers/2612.07890)

#### ArXiv
- [UrbanAtlas: An Agentic Vision-Language Model for Spatio-Temporal Reasoning in Dynamic Urban Sensing](http://arxiv.org/abs/2612.07530v1)
- [Can Humanized Multi-Agent Systems Simulate Online Political Discussion? Evidence from a Collective Turing Test](http://arxiv.org/abs/2612.07527v1)
- [Vision2Radio: Generalizable Radio Propagation Prediction from Multi-View Images](http://arxiv.org/abs/2612.07512v1)
- [InterLat: Editable and Composable Reasoning Workspaces with Dependency-Driven Local Re-execution](http://arxiv.org/abs/2612.07510v1)
- [CORE-MAS: Counterfactual, Task-Aware Recoverable Memory for Collaborative LLM Agents](http://arxiv.org/abs/2612.07503v1)
- [Three Types of Cost-Aware LLM Routing](http://arxiv.org/abs/2612.07500v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-07 12:24:23`

#### Tesla
- [South Korean battery maker LG Energy Solution shuts down global production following a cyberattack](https://finance.yahoo.com/technology/articles/south-korean-battery-maker-lg-041400586.html)
- [Nasdaq, NYSE Shift To 23-Hour Trading In Wall Street’s Biggest Overhaul Since 1985: SpaceX, Tesla Shares Rise, Nvidia Stock Slips](https://finance.yahoo.com/markets/stocks/articles/nasdaq-nyse-shift-23-hour-025352212.html)
- [Cathie Wood Believes Bitcoin Could Resume Its Rally, But This Tesla Critic Warns Againts Buying The Dip](https://finance.yahoo.com/markets/crypto/articles/cathie-wood-believes-bitcoin-could-023600031.html)
- [‘90% safety company’: Flying car CEO touts $1B in pre-orders and weighs in on Tesla’s Roadster](https://finance.yahoo.com/technology/articles/90-safety-company-flying-car-235253875.html)

### 🔵 Google 動態
> `2026-12-07 12:24:21`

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
> `2026-12-07 12:24:25`

#### Indices
- S&P 500: 7,297.07 ▼1.41%
- 台股加權: 39,317.80 ▼4.02%
- 日經 225: 59,771.58 ▼0.29%

### 🏠 台灣房市
> `2026-12-07 12:25:21`

#### AI 分析
## 台灣房市速覽（2026-12-07）

**1. 整體趨勢**
央行選擇性信用管制持續，投資買盤退場，市場以自住剛需為主軸，成交量低檔盤整、價格呈「蛋黃區撐盤、蛋白區議價空間擴大」的兩極化格局。高總價產品靠少數換屋與現金買盤支撐，但去化天數明顯拉長。

**2. 值得注意的訊號**
- **實價登錄高總價帶**：115Q3 出現單價 45 萬/㎡（約 149 萬/坪）與 30 萬/㎡（約 99 萬/坪）並存的極大落差，反映蛋黃核心與外圍高總價案「同總價、不同單價」的分歧，買方對單價敏感度升高。
- **掛牌結構**：591 釋出物件以「捷運宅、學區、退休養生、店面」為訴求，新店、北投、桃園後站等蛋白/次蛋黃區供給增加，賣方以「裝潢、車位、可租補」強化吸引力，讓價意願上升。
- **租賃市場**：中山、大同出現「共生雅房、可租補、含車位辦公室」等產品，顯示高房價下租屋需求與分租、商辦混合使用型態增溫。

**3. 對自住者建議**
- 現在是「買方市場」，蛋白區與次蛋黃區議價空間大，可鎖定捷運沿線、學區、生活機能成熟的中古大樓，優先談「總價＋車位」而非追高單價。
- 避開供給量大、去化慢的重劃區高總價新案，留意管理費與未來轉手性。

**4. 對投資者建議**
- 短線炒作空間已壓縮，不宜追高；可關注「租金報酬穩定」的捷運小宅、分租型產品，但須留意租補政策與空置風險。
- 高總價物件流動性差，若無長期持有規劃，建議保守；店面則需評估商圈人流與電商衝擊。

**5. 風險提醒**
信用管制與利率環境未鬆綁前，價格修正壓力集中於蛋白區與高總價產品，進場前務必以實價登錄比對同社區近期成交，避免「開價即成交價」的錯覺。

#### 591 最新
- [新北市新店區成功路🏡【新店成功路｜臨路休閒美地｜退休養生首選](http://sale.591.com.tw/sale-detail-21383850.html)
- [台北市北投區翠嶺路新北投珠海特區電梯四房+車位](http://sale.591.com.tw/sale-detail-21383855.html)
- [台北市大同區酒泉街🔥精美共生雅房.圓山捷運站8分鐘.可租補.誠可議🔥](http://rent.591.com.tw/rent-detail-22294842.html)
- [台北市中山區民生東路三段N73租行天宮站含車位現有隔間採光裝潢佳有OA](http://rent.591.com.tw/rent-detail-22071739.html)
- [桃園市桃園區樹仁三街【芸莉の好屋】把日子過程喜歡的樣子♥桃園後站宜誠質感家庭宅](http://sale.591.com.tw/sale-detail-21383851.html)
- [新竹縣竹北市新興路一方靚｜角間大面寬・超大車庫可停四車電梯豪墅](http://sale.591.com.tw/sale-detail-21383849.html)
- [基隆市信義區東信路55巷⛦東信路面寬金店面⛦有巢自強⛦](http://sale.591.com.tw/sale-detail-21383848.html)
- [台中市西屯區青海路二段逢甲商圈🍎宜居首選🍀輕奢美宅3+1💎雙平面車位](http://rent.591.com.tw/rent-detail-22472269.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-07 12:24:53`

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
| Beta | 2.32 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Dow Jones Futures Fall As 23-Hour Stock Trading Begins; Nvidia In Focus](https://finance.yahoo.com/m/2a4af5f2-5e3e-3b8f-a403-909c0670157a/dow-jones-futures-fall-as.html) — Investor's Business Daily
- [Investors hope Broadcom earnings can right markets](https://finance.yahoo.com/markets/stocks/articles/investors-hope-broadcom-earnings-markets-040700930.html) — TheStreet
- [Asia stocks subdued as AI concerns, Fed rate outlook weigh](https://finance.yahoo.com/markets/stocks/articles/asia-stocks-subdued-ai-concerns-035505525.html) — Investing.com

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
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [$1,000 in AMD 10 Years Ago Is Worth $52,889 Today. $1,000 in the S&P 500? Just $3,329](https://finance.yahoo.com/markets/stocks/articles/1-000-amd-10-years-005016960.html) — TIKR
- [Musk Says Anthropic’s Founders Left OpenAI Because They “Didn’t Trust Sam Altman for Good Reason.” Microsoft Backs OpenAI](https://finance.yahoo.com/technology/ai/articles/musk-says-anthropic-founders-left-210518473.html) — TIKR
- [Gavin Baker Warns Huawei “May Catch Nvidia” in AI Hardware. That’s a Bigger Threat Than Lost China Sales](https://finance.yahoo.com/technology/ai/articles/gavin-baker-warns-huawei-may-165202005.html) — TIKR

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
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [The Best 3 ETFs to Buy for 2027 That Don't Lean on AI Stocks](https://finance.yahoo.com/markets/stocks/articles/best-3-etfs-buy-2027-013302751.html) — Motley Fool
- [‘I Learned Some Bad Lessons From Him,’ Bill Ackman Says of Warren Buffett. Keeping Tech Stocks Out of a $500,000 Portfolio Has Cost About $556,000 Since 2015](https://finance.yahoo.com/markets/stocks/articles/learned-bad-lessons-him-bill-011700792.html) — 24/7 Wall St.
- [Microsoft And 2 Top Undervalued Stocks To Watch](https://finance.yahoo.com/markets/stocks/articles/microsoft-2-top-undervalued-stocks-231517141.html) — Simply Wall St.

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
| Beta | 1.20 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Investors hope Broadcom earnings can right markets](https://finance.yahoo.com/markets/stocks/articles/investors-hope-broadcom-earnings-markets-040700930.html) — TheStreet
- [‘I Learned Some Bad Lessons From Him,’ Bill Ackman Says of Warren Buffett. Keeping Tech Stocks Out of a $500,000 Portfolio Has Cost About $556,000 Since 2015](https://finance.yahoo.com/markets/stocks/articles/learned-bad-lessons-him-bill-011700792.html) — 24/7 Wall St.
- [Waymo’s Robotaxi Rollout Is Losing Momentum](https://finance.yahoo.com/m/e7fcb263-52c0-384f-a79f-71d40dc0f880/waymo%E2%80%99s-robotaxi-rollout-is.html) — The Wall Street Journal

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
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [‘I Learned Some Bad Lessons From Him,’ Bill Ackman Says of Warren Buffett. Keeping Tech Stocks Out of a $500,000 Portfolio Has Cost About $556,000 Since 2015](https://finance.yahoo.com/markets/stocks/articles/learned-bad-lessons-him-bill-011700792.html) — 24/7 Wall St.
- [Bitcoin rises to $46.5k after encryption fears spark crypto crash](https://finance.yahoo.com/markets/crypto/articles/bitcoin-rises-46-5k-encryption-005635596.html) — Investing.com
- [Amazon Could Scrap NYC Warehouse Plans Over Mamdani's Bill. Bill Ackman: 'This Would Be Bad'](https://finance.yahoo.com/economy/policy/articles/amazon-could-scrap-nyc-warehouse-003006714.html) — Benzinga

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
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [‘I Learned Some Bad Lessons From Him,’ Bill Ackman Says of Warren Buffett. Keeping Tech Stocks Out of a $500,000 Portfolio Has Cost About $556,000 Since 2015](https://finance.yahoo.com/markets/stocks/articles/learned-bad-lessons-him-bill-011700792.html) — 24/7 Wall St.
- [Meta (META) Charged By EU Over Digital Services Act Scam Ads](https://finance.yahoo.com/technology/ai/articles/meta-meta-charged-eu-over-200604787.html) — Simply Wall St.
- [Billionaire Louis Bacon’s Moore Capital Opened a $206 Million Meta Stake and Raised Its Microsoft Shares 710.9%](https://finance.yahoo.com/markets/stocks/articles/billionaire-louis-bacon-moore-capital-173359292.html) — 24/7 Wall St.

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
- [Investors hope Broadcom earnings can right markets](https://finance.yahoo.com/markets/stocks/articles/investors-hope-broadcom-earnings-markets-040700930.html) — TheStreet
- [The Best 3 ETFs to Buy for 2027 That Don't Lean on AI Stocks](https://finance.yahoo.com/markets/stocks/articles/best-3-etfs-buy-2027-013302751.html) — Motley Fool
- [Why Are Broadcom (AVGO) Shares Falling On AI Demand And Regulatory Worries?](https://finance.yahoo.com/technology/ai/articles/why-broadcom-avgo-shares-falling-231315731.html) — Simply Wall St.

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
- [Arm Holdings’ New AI Chip Brings a Margin Test for Jim Cramer’s Pick](https://finance.yahoo.com/technology/ai/articles/arm-holdings-ai-chip-brings-155625974.html) — Insider Monkey
- [Short Seller Says Arm Grew 9% Without SoftBank, Not the 23% It Reported. Here’s the Test](https://finance.yahoo.com/markets/stocks/articles/short-seller-says-arm-grew-141813511.html) — TIKR
- [Arm Holdings Gets Hit by a Short Seller. Here's What I'm Doing With My Arm Stock](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-gets-hit-short-134501272.html) — Motley Fool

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
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [AEVEX Heads These 3 Top Growth Stocks To Watch](https://finance.yahoo.com/markets/stocks/articles/aevex-heads-3-top-growth-100634843.html) — Simply Wall St.
- [Here's What Would Get Me off the Sidelines on Palantir Stock](https://finance.yahoo.com/markets/stocks/articles/heres-off-sidelines-palantir-stock-010102776.html) — Motley Fool
- [Priced for Perfection: 5 High-Flying Stocks That Can’t Risk an Earnings Miss](https://finance.yahoo.com/markets/stocks/articles/priced-perfection-5-high-flying-173736321.html) — Insider Monkey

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
- [Super Micro Just Posted a $19.9 Billion Quarter. Why Is the Stock Down 48% in Six Months?](https://finance.yahoo.com/markets/stocks/articles/super-micro-just-posted-19-191736208.html) — TIKR
- [Nvidia Says It’s Shipping “Over 1,000 Vera Rubin Racks” a Month. At Bernstein’s Price, That’s $90 Billion a Year](https://finance.yahoo.com/markets/stocks/articles/nvidia-says-shipping-over-1-163734202.html) — TIKR
- [Trump’s Commerce Chief Lutnick Says “I Have Nothing to Hide.” His December 17 Hearing Puts Nvidia’s Asia Sales on Trial](https://finance.yahoo.com/markets/stocks/articles/trump-commerce-chief-lutnick-says-143531444.html) — TIKR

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
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [South Korean battery maker LG Energy Solution shuts down global production following a cyberattack](https://finance.yahoo.com/technology/articles/south-korean-battery-maker-lg-041400586.html) — Associated Press
- [Nasdaq, NYSE Shift To 23-Hour Trading In Wall Street’s Biggest Overhaul Since 1985: SpaceX, Tesla Shares Rise, Nvidia Stock Slips](https://finance.yahoo.com/markets/stocks/articles/nasdaq-nyse-shift-23-hour-025352212.html) — Benzinga
- [Cathie Wood Believes Bitcoin Could Resume Its Rally, But This Tesla Critic Warns Againts Buying The Dip](https://finance.yahoo.com/markets/crypto/articles/cathie-wood-believes-bitcoin-could-023600031.html) — Stocktwits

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
- [The Best 3 ETFs to Buy for 2027 That Don't Lean on AI Stocks](https://finance.yahoo.com/markets/stocks/articles/best-3-etfs-buy-2027-013302751.html) — Motley Fool
- [What If You "Only" Earn the Stock Market's Average Return? You Could Still Get Rich. Here's the Math.](https://finance.yahoo.com/markets/stocks/articles/only-earn-stock-markets-average-133102557.html) — Motley Fool
- [If I Only Had $50 a Week to Invest, Here's the 1 ETF I'd Buy Without Hesitation](https://finance.yahoo.com/markets/stocks/articles/only-had-50-week-invest-104502690.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2026-12-07 12:25:24`

- [Eisenkot says he's ready to form Israeli government](https://www.bbc.co.uk/news/articles/c6z9d0gqe2pno?at_medium=RSS&at_campaign=rss)
- [Fighter jet downed near Hormuz was 'friendly fire' incident, US military says](https://www.bbc.co.uk/news/articles/cje39dnq1lplo?at_medium=RSS&at_campaign=rss)
- [One year on from Bondi Beach shooting, Australia remembers](https://www.bbc.co.uk/news/videos/c893rw3wkpwxo?at_medium=RSS&at_campaign=rss)
- [New 23-hour-a-day Wall Street trading kicks off in Asia](https://www.bbc.co.uk/news/articles/cm7025epy6n3o?at_medium=RSS&at_campaign=rss)
- [New Yorkers march to honour immigrant chef killed in subway attack](https://www.bbc.co.uk/news/articles/cr782l5pwg94o?at_medium=RSS&at_campaign=rss)
- [Iran says women can ride motorcycles - but only if they wear a hijab](https://www.bbc.co.uk/news/articles/cm9d74128nzpo?at_medium=RSS&at_campaign=rss)
- [Search for missing MH370 plane resumes, families say, as they 'remain hopeful'](https://www.bbc.co.uk/news/articles/cmz9d05ypvzqo?at_medium=RSS&at_campaign=rss)
- [French presidential hopeful Le Pen joins Italy's Meloni for right-wing festival](https://www.bbc.co.uk/news/articles/c83vge4n64qyo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-07 12:25:33`

#### AI Tips
# 📷 台灣攝影採購 & 今日技巧（2026-12-07）

## 【購買優惠】12 月採購指南

**通路比較（依需求選）**
| 通路 | 適合 | 注意 |
|---|---|---|
| **PChome 24h** | 急用、公司貨、可刷卡分期 | 12 月常有「雙12」檔期，留意折價券疊加 |
| **momo** | 家電/相機組合、mo幣回饋 | 雙12 是重點檔，比價後再下單 |
| **光華商場** | 議價、試機、配件一次買齊 | 現金價通常最殺，記得當場驗機、要保固卡 |
| **日本代購** | 日系機種、匯差便宜 | 注意**保固不通用**、關稅、維修麻煩；機身建議買公司貨 |
| **二手（旋轉拍賣/DCView/蝦皮）** | 預算有限、玩老鏡 | 必查快門數、感光元件壞點、附原廠盒保卡 |

**12 月檔期重點**
- **雙12（12/12）**：PChome、momo 主戰場，先加購物車、領券再結帳。
- **年末出清**：舊機型（如上一代機身）降幅最大，是撿便宜時機。
- **聖誕/跨年禮物季**：配件（記憶卡、腳架、背包）折扣多，可趁機補齊。
- **議價技巧**：光華買「機身+鏡頭+配件」整套，現金付款最好談；先查網路價當底線。

> ⚠️ 提醒：高單價機身優先買**台灣公司貨**（保固、維修、韌體支援），鏡頭/配件可考慮代購省錢。

---

## 【今日攝影技巧】逆光下的「輪廓光」人像

**技巧：** 把太陽（或光源）放在模特兒**斜後方 45°**，讓光線勾出頭髮與肩膀邊緣的亮邊（rim light），臉部用**反光板或白

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-07 12:25:36`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（北台灣）**
- **潛水易購網（新北中和）**：全台最大連鎖，品牌齊全（Scubapro、Mares、Cressi），可試穿後再買，會員有折扣。
- **海人潛水（台北）**：教練經營，二手寄賣區值得挖寶。
- **藍鯨潛水（墾丁）**：南台灣據點，旺季前常有出清。

**線上**
- **PChome / momo**：Cressi、TUSA 入門款常有促銷，比價方便。
- **蝦皮商城**：找有實體店的賣家（如「潛水易購」官方店），避免來路不明水貨。
- **Facebook 社團**：「台灣潛水裝備買賣交流」「二手潛水裝備」— 12月很多人換新裝出清舊裝備，議價空間大，但面交驗貨（檢查調節器序號、氣瓶水壓測試日期）。

**12月季節性提示**
- 12月是**台灣東北角淡季**（水溫約20–22°C、東北季風強），店家促銷清庫存，議價空間比夏季大 10–15%。
- **墾丁/小琉球**仍是旺季尾聲，當地店較硬。
- 年底**雙12**（12/12）電商檔期：乾式防寒衣、電腦錶折扣最多。
- 注意：12月買**防寒衣**要試「冬季厚度」（5mm 或乾式），別買夏季 3mm 庫存貨。
- 若計畫**農曆年後去菲律賓/帛琉

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-07 12:25:28`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Quick Playbook

**Japan (Tokyo/Osaka/Sapporo)** — Peak season (year-end holidays, ski rush to Sapporo). Book **6–10 weeks out** for early Dec; year-end flights need **3–4 months**. Cheapest: Peach, Scoot, Tigerair Taiwan on LCC; for Sapporo, fly into Tokyo/Osaka and take a domestic LCC or JR pass. Watch Tigerair Taiwan and Peach "12.12" flash sales in mid-December for Jan–Feb travel.

**Thailand (Bangkok/Chiang Mai)** — Peak (cool season + holidays). Book **4–8 weeks ahead**; Chiang Mai over Christmas/New Year fills fast. Cheapest: Thai Lion Air, Nok Air, or VietJet via Vietnam; China Airlines/Starlux often match on TPE–BKK. Watch Thai AirAsia and VietJet promos; Chiang Mai is cheaper via Bangkok domestic connection than direct.

**Europe (any major city)** — Off-peak (low season, cheapest airfares of the year outside Christmas week). Book **8–12 weeks ahead**; avoid Dec 20–Jan 3 for 30–50% savings. Cheapest: China Eastern/China Southern via Shanghai/Guangzhou, or Turkish Airlines via Istanbul; EVA/China Airlines nonstop to Vienna/Amsterdam price well in early December. Watch Turkish Airlines and Emirates early-bird sales for spring.

**USA (West/East Coast)** — Off-peak except Christmas week. Book **8–14 weeks ahead**; early December is the sweet spot. Cheapest: China Airlines/EVA to LAX/SFO/SEA (West) or JFK (East); Starlux often undercuts on TPE–LAX/SFO. Watch EVA and China Airlines "early bird" promos; positioning via Seoul/ Tokyo on Korean Air/ANA can save on East Coast.

**Egypt (Cairo)** — Peak (high season, mild weather). Book **8–12 weeks ahead**; Christmas/NY is priciest. Cheapest: China Eastern via Shanghai, or Emirates/Qatar via Gulf (often cheapest TPE–CAI). Watch Qatar Airways and Emirates promos; avoid Dec 20–Jan 5 for major savings.

**Australia (Sydney/Melbourne)** — Peak (summer + holidays). Book **10–16 weeks ahead**; Dec is the most expensive month. Cheapest: China Airlines/EVA nonstop to SYD/MEL, or Scoot via Singapore; VietJet via Ho Chi Minh can undercut. Watch China Airlines and EVA summer sales; flying Dec 1–15 or after Jan 10 saves 20–40%.

**Pro tips:** Set Google Flights alerts now; LCC "12.12" and year-end sales (Tigerair, Peach, Scoot, VietJet) are the biggest December promo events — book Jan–Mar travel during them. For Europe/USA, Tuesday/Wednesday departures are cheapest.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-07 12:25:38`

#### 📚 Today's Concept: Price-to-Earnings (P/E) Ratio

What it is: The P/E ratio divides a company's stock price by its earnings per share (EPS), telling you how many dollars investors pay for each dollar of annual profit. It's essentially the market's price tag on a company's earnings stream.

Why it matters: It lets you compare valuations across companies and against a company's own history, so you can judge whether a stock looks expensive or cheap relative to the profits it actually generates.

Example: Suppose a stock trades at $150 and the company earned $5 per share last year. P/E = 150 / 5 = 30. That means investors pay $30 for every $1 of annual earnings. If a competitor trades at a P/E of 15 with similar growth, the first stock is priced at twice the earnings multiple—either the market expects much faster growth, or it's overpriced.

Rule of thumb: A high P/E isn't automatically bad and a low one isn't automatically a bargain—always check it against the company's growth rate and industry peers. A P/E far above peers with no matching growth is a warning sign you're paying for hype.

### 🧩 LeetCode Blind 100
> `2026-12-07 12:25:42`

#### 🧩 Blind 100 — 73. Set Matrix Zeroes [Math & Geometry]
**連結:** https://leetcode.com/problems/set-matrix-zeroes/
> 📅 **Today's Daily Challenge:** #2191 Minimum Number of Food Buckets to Feed the Hamsters [Medium] — Tags: String, Dynamic Programming, Greedy — https://leetcode.com/problems/minimum-number-of-food-buckets-to-feed-the-hamsters/

## **Problem Type:** Matrix Manipulation / In-Place Marking

**Key Insight:** Use the first row and first column as marker arrays to record which rows/columns should be zeroed, avoiding extra O(m+n) space. Track whether the first row/column themselves need zeroing with separate booleans.

**Approach:**
1. Check if first row and first column contain any zero → store in `first_row_zero`, `first_col_zero`
2. Iterate through the rest of the matrix (i≥1, j≥1): if `matrix[i][j] == 0`, mark `matrix[i][0] = 0` and `matrix[0][j] = 0`
3. Iterate again (i≥1, j≥1): if `matrix[i][0] == 0` or `matrix[0][j] == 0`, set `matrix[i][j] = 0`
4. If `first_row_zero`, zero out row 0; if `first_col_zero`, zero out column 0

**Python3 Solution:**
```python
class Solution:
    def setZeroes(self, matrix: List[List[int]]) -> None:
        m, n = len(matrix), len(matrix[0])
        first_row_zero = any(matrix[0][j] == 0 for j in range(n))
        first_col_zero = any(matrix[i][0] == 0 for i in range(m))
        
        # Mark using first row/col
        for i in range(1, m):
            for j in range(1, n):
                if matrix[i][j] == 0:
                    matrix[i][0] = 0
                    matrix[0][j] = 0
        
        # Apply marks
        for i in range(1, m):
            for j in range(1, n):
                if matrix[i][0] == 0 or matrix[0][j] == 0:
                    matrix[i][j] = 0
        
        # Handle first row/col
        if first_row_zero:
            for j in range(n):
                matrix[0][j] = 0
        if first_col_zero:
            for i in range(m):
                matrix[i][0] = 0
```

**Complexity:** Time O(m·n) | Space O(1)

**Blind 100 Note:** Classic "in-place with sentinel" pattern — teaches you to reuse existing data structures as scratch space. Similar problems: **Game of Life (289)**, **Rotate Image (48)**, **Spiral Matrix (54)**. All test matrix traversal discipline and index management.

**Contest Tips:**
- **Edge case:** Single row or single column — the `range(1, m)` / `range(1, n)` loops naturally skip, but the boolean flags still handle it correctly
- **Common mistake:** Zeroing the first row/col *before* using them as markers — always defer to the end
- **Python trick:** `any(...)` generator is cleaner than manual loops for the flag checks
- **Don't** try to use a set of tuples for zero positions — that's O(m·n) space and slower
- **Verify** you're not accidentally re-reading a marker cell you just zeroed (the two-pass structure prevents this)

### 📷 Learning — Photography
> `2026-12-07 12:25:47`

#### 📷 Today's Concept: Landscape — Shooting Waterfalls and Silky Water

**What it is:** Silky water is a long-exposure technique where a shutter speed of roughly 0.5–5 seconds blurs moving water into a smooth, milky ribbon. The camera stays locked on a tripod while the water paints itself across the frame.

**Why it matters:** It transforms chaotic, distracting whitewater into a calm, ethereal texture that contrasts beautifully with hard rocks and foliage—instantly making a snapshot look intentional and cinematic.

**How to apply it:**
1. **Stabilize:** Mount the A7C on a tripod (or brace it on a rock). Long exposures demand zero camera movement.
2. **Set shutter speed:** Switch to S (Shutter Priority) or Manual and start at 1 second. Faster falls need less time; slow rivers need 2–5 seconds.
3. **Lock ISO low:** Set ISO 100 for clean files and to help lengthen exposure.
4. **Control light:** At ISO 100 and f/11–f/16, daylight may still overexpose a 1-second shot. Add a 6-stop ND filter to reach silky speeds in bright conditions.
5. **Focus and shoot:** Autofocus on a rock at the water's edge, switch to manual focus to lock it, then use a 2-second timer or remote to fire without shake.

**Sony A7C tip:** Enable **SteadyShot OFF** when tripod-mounted (menu: Shooting > Image Stabilization), and use the **2-sec self-timer** to eliminate shutter-press vibration. A 24mm or 35mm lens frames waterfalls with context.

**Common mistake:** Over-blurring—shooting 30 seconds turns water into featureless fog. Start at 1 second and check the LCD; you want visible streaks, not mist.

### 📚 Learning — Tech
> `2026-12-07 12:25:44`

#### 📚 Today's Concept: Circuit Breaker Pattern

**What it is:** A resilience pattern that wraps calls to a failing dependency and "trips open" after repeated failures, failing fast instead of hammering a broken service. It periodically allows test requests through to detect recovery before closing again.

**When to use it:** When calling remote services (APIs, databases, third-party providers) where failures can cascade and exhaust threads/connections. E.g., your checkout service calling a payment gateway that's timing out—without a breaker, every request waits 30s and your thread pool dies.

**Example:**
```python
breaker = CircuitBreaker(fail_threshold=5, reset_timeout=30)

if breaker.allow():
    try:
        result = payment_api.charge(order)
        breaker.record_success()
    except TimeoutError:
        breaker.record_failure()
        raise
else:
    raise ServiceUnavailable("Payment gateway down")
```

**Gotcha:** A breaker only protects *your* service—it doesn't fix the downstream dependency. Also, don't set the failure threshold too low; transient blips will trip it constantly, causing false outages. And remember: open breakers need a fallback (cached data, queue, degraded response), or you've just replaced a slow failure with a fast one.

### 🎬 Learning — YouTube
> `2026-12-07 12:25:49`

#### 🎬 今日主題：Filmora — AI 文字轉影片（Text to Video）功能試玩
**類別：** Filmora

**是什麼：** Filmora 的 AI 文字轉影片功能，讓你輸入一段文字描述（例如「東京街頭夜拍 Vlog」），AI 自動生成分鏡腳本、配樂、轉場甚至素材建議，快速產出初版影片。等於把「從零開始剪」變成「先有草稿再修改」。

**為什麼重要：** 對不熟剪輯的你，能跳過最痛苦的空白時間軸階段，先看到成品輪廓，再專注調整節奏與畫面，大幅降低起步門檻。

**怎麼做：**
1. 先寫 3-5 句腳本，描述影片主題、氛圍、想出現的畫面（越具體越好）。
2. 在 Filmora 選「文字轉影片」，貼上腳本，選風格與比例（YouTube 用 16:9）。
3. 生成後先看整體節奏，替換不適合的 AI 素材為你 A7C 拍的片段。
4. 手動微調轉場長度與配樂音量，讓它符合你的 Vlog 調性。
5. 匯出前檢查字幕與版權音樂標示。

**新手常犯的錯：** 直接照單全收 AI 生成的成品就上傳，導致影片像模板、缺乏個人風格。避免方式：把 AI 當「草稿機」，至少替換 50% 素材為自己拍的畫面。

**延伸 idea：** 拍一支「AI 幫我剪片 vs 我親手剪」的對比 Vlog：用 A7C 記錄你實測 Filmora 文字轉影片的過程，比較成品差異，正好結合科技開箱與生活日常，也讓觀眾看見你的學習曲線。
