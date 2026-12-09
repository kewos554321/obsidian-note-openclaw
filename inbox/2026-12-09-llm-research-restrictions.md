---
date: 2026-12-09
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-09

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

- **Google Gemini API 支援「對話中途更新」system instructions 與 tools**，同時保留上下文——對正在做 agent 應用的你來說是直接可用的能力升級。[連結](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- **Anthropic 政策禁止用 Claude 研究破解密碼學**，引發 HN 317 分熱議；同時 Knuth 的 "Claude and The Art of Computer Programming" 演講 830 分——AI 與程式設計的邊界正在被公開辯論。[Essay](https://web.eecs.umich.edu/~paulgrub/essay.html) · [Knuth](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end)
- **市場同步回檔但分歧明顯**：三大指數齊跌（S&P -0.55%、TAIEX -0.88%、Nikkei -1.10%），但 watchlist 中 MSFT +3.99%、PLTR +3.86% 逆勢走強，SMCI -8.93%、ARM -4.93% 重挫——AI 硬體與軟體/雲端走勢脫鉤，值得留意輪動。
- **12.12 檔期是本週採購關鍵**：相機（momo/PChome 雙12、光華年底現金議價 3–8%）、機票（Peach/Tigerair、Thai Vietjet 促銷）、潛水輕裝（防寒衣折扣）三線同時開打，但重裝備與機身折扣有限，別為折扣買錯規格。
- **Nvidia 晶片走私案**：與新加坡 Megaspeed 相關的高層被控將數十億美元 Nvidia 晶片轉運中國——牽動 AI 供應鏈與出口管制敘事，值得追蹤後續。[BBC](https://www.bbc.co.uk/news/articles/cm3wg2131z7yo)

---

- 💻 **Tech**: 本地 LLM 開發成熟訊號（OpenRouter 2026 報告）、agent RL 用 hindsight/self-distillation 解決稀疏獎勵、Cloudflare CLI 1.0 GA。
- 🤖 **AI 公司動態**: 今日無 OpenAI/Anthropic 消息；SpaceX 目標 10GW AI 擴張、SpaceX–Tesla 合併正式破局。
- 🔵 **Google**: Gemini API 對話中途更新、Nano Banana 3 全產品線鋪開、MedGemma 2 離線邊緣醫療 AI、Ironwood TPU 的 Splash Attention 優化。
- 📈 **Markets**: 三大市場同步小跌（0.5–1.1%），防禦性回檔而非恐慌拋售。
- 🏠 **台灣房市**: 高總價蛋黃區撐盤、租賃供給增加；自住鎖定捷運+車位，投資聚焦捷運沿線可報稅小坪數。
- 📊 **Watchlist**: MSFT/PLTR 領漲，SMCI/ARM/AMD 走弱；估值欄位全 N/A，無法做基本面比較。
- 🌍 **World News**: 微軟總裁警告 AI 安全「借來的時間」、德國 AfD 首度執政一州、Houthi 襲擊利雅德、伊朗流感+天然氣停擺。
- 📷 **Camera Deals**: 12 月採購指南——雙12 先觀察 3 天再下單、光華現金議價、日本代購只買鏡頭不買機身。
- 🤿 **Dive Gear Deals**: 12 月清庫存以輕裝/防寒衣為主；東北角水溫 20–23°C 需 5mm+頭套手套，二手調節器務必確認保卡與保養紀錄。
- ✈️ **Flight Tips**: 日本避開 12/27–1/3、泰國清邁年底機位快滿、歐洲聖誕市集早 12 月為甜蜜點、埃及無直飛比價三路線。
- 📚 **Learning — Finance**: Revenue vs Net Income——看淨利率，營收成長但利潤停滯要確認是投資期還是成本失控。
- 🧩 **LeetCode**: #435 Non-overlapping Intervals——按「結束時間」

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-09 15:47:32`

#### Hacker News
- [Un cri de Cœur chiffré: restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html) ⭐317
- [On Donald Knuth’s lecture “Claude and The Art of Computer Programming”](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end) ⭐830
- [State of AI, 2026](https://openrouter.ai/state-of-ai/2026) ⭐429
- [Daemonless.io: Over 160 native FreeBSD OCI containers](https://daemonless.io/) ⭐34
- [Local LLM development is here?](https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/) ⭐338
- [Cloudflare CLI (cf) 1.0 is now generally available](https://developers.cloudflare.com/changelog/post/2026-12-08-general-availability/) ⭐159
- [I am curious about the anti-AI motivations](https://twitter.com/ID_AA_Carmack/status/2130364067005251907) ⭐106
- [Our policy now prohibits using Claude to research ways to break cryptography](https://www.anthropic.com/legal/aup) ⭐40
- [ChatGPT exchanged nearly 29,000 messages with shooter before deadly attack](https://www.theguardian.com/technology/2026/dec/08/chatgpt-canada-school-shooting) ⭐10
- [Alpöge claims proofs for ABC, Vojta, and other major number theory conjectures](https://twitter.com/__alpoge__/status/2130080183470411888) ⭐755

#### HuggingFace
- [Off-Policy Hindsight Distillation](https://huggingface.co/papers/2612.08251)
- [ECOS: Exploration-Calibrated On-Policy Self-Distillation](https://huggingface.co/papers/2612.09310)
- [FireAnt: Frugal Inference and Resource-Efficient Agent for On-device Phone Control](https://huggingface.co/papers/2612.06285)
- [UpBeat: Learning to Move Without Looking Ahead for Streaming Co-Speech Motion Generation](https://huggingface.co/papers/2612.12298)
- [JanusWorld: Your World Generator is Also a World Memorizer](https://huggingface.co/papers/2612.13205)
- [DreamLite2: Efficient On-Device Image Generation and Editing with Hybrid Diffusion Transformer](https://huggingface.co/papers/2612.12225)

#### ArXiv
- [AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent](http://arxiv.org/abs/2612.13684v1)
- [Program2Video: Visual Programs as a Unified Vocabulary for Controllable Video Generation](http://arxiv.org/abs/2612.13678v1)
- [OSCP: Ordered State-Change Prediction for Reinforcement Learning of Agents](http://arxiv.org/abs/2612.13675v1)
- [Measuring How AI Agents Persuade and Negotiate: Outcome-Grounded Process Evaluation of Strategic Dialogue](http://arxiv.org/abs/2612.13673v1)
- [Are Correct Causal Answers Decodable Even When Model Behavior Is Weak?](http://arxiv.org/abs/2612.13667v1)
- [Why Does Deep Learning Generalize? Coherent Fitting](http://arxiv.org/abs/2612.13660v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-09 15:47:40`

#### Tesla
- [SpaceX Targets 10-Gigawatt AI Expansion, Cites Valuation Gap in Dropped Tesla Deal](https://finance.yahoo.com/technology/ai/articles/spacex-targets-10-gigawatt-ai-071212462.html)
- [Dow Jones Futures Fall; Trump Makes This Demand With Fed Rate Hike Ahead](https://finance.yahoo.com/m/07fba4a0-6912-3eae-ac22-c1448333b503/dow-jones-futures-fall%3B-trump.html)
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html)
- [The SpaceX and Tesla Merger Is Dead. Here's Why SpaceX Is Better Off by Itself in 2027.](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-merger-dead-heres-034102131.html)

### 🔵 Google 動態
> `2026-12-09 15:47:35`

#### Google AI Blog
- [Create and edit images in Search with Nano Banana 3, our best image model yet.](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/)
- [See what worked in 2026 before you plan 2027, with Ask Advisor in Google Analytics.](https://blog.google/products/marketingplatform/analytics/end-of-year-analytics/)
- [Join Google and Kaggle’s new AI Evaluation Intensive](https://blog.google/innovation-and-ai/technology/developers-tools/kaggle-ai-evaluation-intensive-course-january-2027/)
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
#### Google Blog
- [Bringing Nano Banana 3 to Google Flow](https://blog.google/innovation-and-ai/models-and-research/google-labs/google-flow-nano-banana-3/)
- [Create and edit images in Search with Nano Banana 3, our best image model yet.](https://blog.google/products-and-platforms/products/search/nano-banana-3-search/)
- [Create comics with Gemini Notebook.](https://blog.google/innovation-and-ai/products/gemini-notebook/comic/)
- [Nano Banana 3 comes to Google Pics, bringing layer-based editing and sharper visuals.](https://blog.google/products-and-platforms/products/workspace/nano-banana-google-pics/)
- [Introducing Nano Banana 3 and a fresh new image experience in Gemini](https://blog.google/innovation-and-ai/products/gemini-app/nano-banana-3-gemini-app/)
#### Google Developers
- [Bringing Health AI to the Edge with MedGemma 2](https://developers.googleblog.com/bringing-health-ai-to-the-edge-with-medgemma-2/)
- [Optimizing Splash Attention with JAX and XLA on Ironwood (TPU v7x)](https://developers.googleblog.com/optimizing-splash-attention-with-jax-and-xla-on-ironwood-tpu-v7x/)
- [Securing machine-to-machine access to Gemini Enterprise agents](https://developers.googleblog.com/securing-machine-to-machine-access-to-gemini-enterprise-agents/)
- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)
- [Longitudinal simulations for evaluating AI health agents](https://developers.googleblog.com/evaluating-personal-ai-agents-with-longitudinal-simulation/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-09 15:47:43`

#### Indices
- S&P 500: 7,257.08 ▼0.55%
- 台股加權: 38,633.29 ▼0.88%
- 日經 225: 59,354.99 ▼1.10%

### 🏠 台灣房市
> `2026-12-09 15:48:37`

#### AI 分析
## 台灣房市速報（2026-12-09）

**1. 整體趨勢**
高總價住宅交易仍以蛋黃區大樓為主，實價登錄115S3揭露多筆總價破億、單價站上30–45萬/㎡的成交，顯示資金持續集中核心地段。租賃市場掛牌活躍，捷運宅、可寵、可報稅物件供給明顯增加，反映租屋需求穩定但供給競爭加劇。整體呈現「高總價撐盤、租賃市場分化」格局。

**2. 值得注意的地區與物件**
- **台北蛋黃區**：大安東門、信義永春、北投石牌（士科第一排）租賃掛牌密集，捷運+寵物友善+可報稅為主流賣點。
- **台中捷運沿線**：西屯、南屯、西區（勤美商圈）出現「可住店、可報稅、含平車」的複合型物件，93坪黃金捷運宅與登陽豐之丘3房平車值得關注。
- **高總價成交**：單價45萬/㎡級物件（144.7㎡、399.6㎡）集中在精華區，大坪數、高單價並存，顯示高端自住與資產配置需求。

**3. 對自住者的建議**
優先鎖定捷運5–10分鐘、含車位、管理完善的物件；台中捷運宅總價相對親民，可住店型適合兼具工作室需求者。租屋者可善用「可租補、可報稅」標籤降低實際負擔。

**4. 對投資者的建議**
高總價大樓單價已高，短線追價空間有限，建議聚焦捷運沿線中小坪數、可報稅租賃型產品，留意台中西屯/南屯的租金投報率。寵物友善、代收包裹、24H管理等「租客痛點」配備已成溢價關鍵。

**5. 風險提醒**
高總價成交集中少數區域，須留意利率與信用管制變化；租賃市場供給增加，空置期與租金議價空間可能擴大，投報率估算宜保守。

#### 591 最新
- [新北市蘆洲區復興路90巷三民高中🚇5分可寵🔥包裹代收✅24H管理❤️變頻冷暖](https://rent.591.com.tw/rent-detail-22487461.html)
- [台中市西屯區西屯路二段可住店🔥93坪黃金捷運宅🏡室內雙平車👑行業可談、可報稅](https://rent.591.com.tw/rent-detail-22354323.html)
- [台北市大安區信義路二段MRT東門｜永康商圈｜可站直｜寵物友善｜ENG✅️](https://rent.591.com.tw/rent-detail-22327632.html)
- [台北市信義區忠孝東路五段Y05租永春站氣派門廳含平面車位採光佳](https://rent.591.com.tw/rent-detail-22254066.html)
- [台北市士林區士商路【季繳優惠】科教館地下停車場](https://rent.591.com.tw/rent-detail-22487459.html)
- [台中市南屯區文心南路捷運名宅登陽豐之丘精美裝潢3房平車](https://sale.591.com.tw/sale-detail-21398801.html)
- [台北市北投區承德路七段MRT石牌｜士科第一排｜設備可議｜寵物友善｜ENG✅️](https://rent.591.com.tw/rent-detail-22327753.html)
- [台中市西區中興街可租補🔥寵物友善❤️下樓逛勤美💯靜奢木質系3房👑含網路](https://rent.591.com.tw/rent-detail-22439599.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-09 15:48:09`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 129.86 ▼0.77% |
| Market Cap | $3.13T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.74 |
| Beta | 2.32 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [NVDA Stock Could Follow Apple’s Playbook, Gene Munster Says — Even 85% Sales Growth May Not Ease 2028 Fears](https://finance.yahoo.com/markets/stocks/articles/nvda-stock-could-apple-playbook-072649981.html) — Stocktwits
- [Asian shares dip on tech losses as Nvidia, Fed jitters weigh](https://finance.yahoo.com/markets/world-indices/articles/asian-shares-dip-tech-losses-022918521.html) — Reuters
- [‘Months Of Scrutiny And Headline Risks’: JPMorgan Reportedly Maintains Underweight On NVDA Stock — Analyst Flags Financial Risks Building](https://finance.yahoo.com/markets/stocks/articles/months-scrutiny-headline-risks-jpmorgan-065028951.html) — Stocktwits

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 418.96 ▼2.27% |
| Market Cap | $687.13B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.02 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [5 Most Popular Robotics and Automation Stocks Among Hedge Funds Heading into 2027](https://finance.yahoo.com/technology/ai/articles/5-most-popular-robotics-automation-002213988.html) — Insider Monkey
- [Advanced Micro Devices Names Mark Papermaster as President](https://finance.yahoo.com/technology/articles/advanced-micro-devices-names-mark-220417936.html) — MT Newswires
- [Stocks to Watch Recap: Nvidia, SpaceX, Toll Brothers, Microsoft](https://finance.yahoo.com/m/260fe261-4adf-324a-9722-208d8bad8731/stocks-to-watch-recap%3A.html) — The Wall Street Journal

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 476.88 ▲3.99% |
| Market Cap | $3.54T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.53 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Assofranchising with Audiencerate and Prezzo.it to Implement AI Data Software for Franchise Networks](https://finance.yahoo.com/small-business/articles/assofranchising-audiencerate-prezzo-implement-ai-073600929.html) — Business Wire
- [The Zacks Analyst Blog Highlights Microsoft, McDonald's, Parker-Hannifin and Stratus](https://finance.yahoo.com/markets/stocks/articles/zacks-analyst-blog-highlights-microsoft-055900959.html) — Zacks
- [INTC Stock Slides Overnight: Intel Sees Nvidia Taking AI Server CPU Share — But Bets AI Agents Could Double Its Opportunity](https://finance.yahoo.com/markets/stocks/articles/intc-stock-slides-overnight-intel-042108643.html) — Stocktwits

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 284.55 ▼1.11% |
| Market Cap | $3.46T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.15 |
| Beta | 1.20 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Greg Abel Is Holding On to Warren Buffett's Coca-Cola Stake. New Investors Should Be Patient.](https://finance.yahoo.com/markets/stocks/articles/greg-abel-holding-warren-buffetts-072502744.html) — Motley Fool
- [What Is DoorDash (DASH) Planning With Drone Delivery In 50 U.S. Communities?](https://finance.yahoo.com/markets/stocks/articles/doordash-dash-planning-drone-delivery-054217116.html) — Simply Wall St.
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html) — Yahoo Finance

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 259.43 ▲1.63% |
| Market Cap | $2.81T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.56 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Zacks Value Investor Highlights: Berkshire Hathaway, and Apple](https://finance.yahoo.com/markets/stocks/articles/zacks-value-investor-highlights-berkshire-045400578.html) — Zacks
- [A Four-Legged Delivery Robot Knocks Him Down on His Own Sidewalk, and He Settles for $300,000. Medicare Paid His Hospital Bills, and Takes Its Cut Before He Sees a Dollar](https://finance.yahoo.com/healthcare/articles/four-legged-delivery-robot-knocks-040308673.html) — 24/7 Wall St.
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html) — Yahoo Finance

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 660.62 ▲1.54% |
| Market Cap | $1.69T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.19 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Cathie Wood’s ARK Invest Loads Up On This Nuclear Energy Stock Even As It Offloads NVDA, META, CRWD, NET, PLTR](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-ark-invest-loads-055855703.html) — Stocktwits
- [AppLovin Corp. (APP) Gets Double Boost From Investors, Analyst](https://finance.yahoo.com/markets/stocks/articles/applovin-corp-app-gets-double-051618216.html) — Insider Monkey
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html) — Yahoo Finance

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 312.04 ▼1.62% |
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
- [Stock Market: Will S&P 500 Open Up or Down Today?](https://finance.yahoo.com/markets/stocks/articles/stock-market-p-500-open-055820540.html) — Benzinga Prediction Markets
- [Arista Networks Just Gained 13% in Roughly a Month. What Will It Take to Get Back to Its October High?](https://finance.yahoo.com/markets/stocks/articles/arista-networks-just-gained-13-040638546.html) — TIKR
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html) — Yahoo Finance

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 153.43 ▼4.93% |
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
- [Advanced Micro Devices vs. Arm: Which Stock Is the Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/advanced-micro-devices-vs-arm-203702397.html) — Motley Fool
- [How to Play the Selloff in Arm Stock as OpenAI Sends Tech Names Into a Spiral](https://finance.yahoo.com/markets/stocks/articles/play-selloff-arm-stock-openai-190620979.html) — Barchart
- [Arm Dropped 10% in a Week as Hunterbrook Claims SoftBank Is “Propping Up” Arm. Time to Sell, or Load Up?](https://finance.yahoo.com/markets/stocks/articles/arm-dropped-10-week-hunterbrook-105716009.html) — TIKR

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 184.42 ▲3.86% |
| Market Cap | $425.40B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 39.51 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Cathie Wood’s ARK Invest Loads Up On This Nuclear Energy Stock Even As It Offloads NVDA, META, CRWD, NET, PLTR](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-ark-invest-loads-055855703.html) — Stocktwits
- [Dow Jones Futures Fall; Trump Makes This Demand With Fed Rate Hike Ahead](https://finance.yahoo.com/m/07fba4a0-6912-3eae-ac22-c1448333b503/dow-jones-futures-fall%3B-trump.html) — Investor's Business Daily
- [Update: US Equity Indexes Rise as Tech Shares Jump Ahead of Nvidia's Quarterly Filing Deadline](https://finance.yahoo.com/markets/stocks/articles/us-equity-indexes-rise-tech-220543141.html) — MT Newswires

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 22.34 ▼8.93% |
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
- [Why Super Micro Computer Stock Slumped Today](https://finance.yahoo.com/markets/stocks/articles/why-super-micro-computer-stock-225218242.html) — Motley Fool
- [U.S. Accuses Chinese Executive of Helping Megaspeed Divert Nvidia Chips](https://finance.yahoo.com/m/61aa955f-c9cd-3f72-bed8-896cfb3c82ae/u.s.-accuses-chinese.html) — The Wall Street Journal
- [China Chip-Smuggling Indictments Weigh On Nvidia Stock](https://finance.yahoo.com/m/d4e50bad-a9a1-3017-ba57-0ce446ef5b59/china-chip-smuggling.html) — Investor's Business Daily

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 364.70 ▼0.93% |
| Market Cap | $1.44T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.23 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [SpaceX Targets 10-Gigawatt AI Expansion, Cites Valuation Gap in Dropped Tesla Deal](https://finance.yahoo.com/technology/ai/articles/spacex-targets-10-gigawatt-ai-071212462.html) — MarketBeat
- [Dow Jones Futures Fall; Trump Makes This Demand With Fed Rate Hike Ahead](https://finance.yahoo.com/m/07fba4a0-6912-3eae-ac22-c1448333b503/dow-jones-futures-fall%3B-trump.html) — Investor's Business Daily
- [President Trump's stocks are up in 2026, but crypto and Truth Social cost him $3 billion](https://finance.yahoo.com/markets/article/president-trumps-stocks-are-up-in-2026-but-crypto-and-truth-social-cost-him-3-billion-200051457.html) — Yahoo Finance

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 665.88 ▼0.52% |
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
- [The Stock Market Now Trades Almost Around the Clock. 3 Ways to Prepare Your Portfolio.](https://finance.yahoo.com/markets/stocks/articles/stock-market-now-trades-almost-200501272.html) — Motley Fool
- [Bear Market? What Bear Market? Investors Pile Into ETFs](https://finance.yahoo.com/markets/stocks/articles/bear-market-bear-market-investors-005907882.html) — etf.com
- [ETF Inflows Near $2 Trillion as Investors Diversify](https://finance.yahoo.com/markets/stocks/articles/etf-inflows-near-2-trillion-233921721.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-09 15:48:40`

- [World on borrowed time with AI safety, Microsoft warns](https://www.bbc.co.uk/news/articles/c5vg2zxnz743o?at_medium=RSS&at_campaign=rss)
- [Nurses, rescuers and a librarian: Tracing the dozens killed in a Russian attack in Ukraine](https://www.bbc.co.uk/news/articles/cqj9mrgmmyw8o?at_medium=RSS&at_campaign=rss)
- [Houthi projectile hits Riyadh skyscraper injuring at least 13, Saudi officials say](https://www.bbc.co.uk/news/articles/cr782q4gv2glo?at_medium=RSS&at_campaign=rss)
- [Far right takes power in German state for first time since World War Two](https://www.bbc.co.uk/news/articles/cj5y177legd0o?at_medium=RSS&at_campaign=rss)
- [Iran declares public shutdown over flu outbreak and gas shortages](https://www.bbc.co.uk/news/articles/cm04w2vdw7d0o?at_medium=RSS&at_campaign=rss)
- [Executive linked to Megaspeed charged with diverting Nvidia chips worth billions to China](https://www.bbc.co.uk/news/articles/cm3wg2131z7yo?at_medium=RSS&at_campaign=rss)
- [Batman and Daredevil comic book author Frank Miller dies at 69](https://www.bbc.co.uk/news/articles/crgj3p5z121eo?at_medium=RSS&at_campaign=rss)
- [Estonia questions whether Nato ready to fend off Russian threat by 2030](https://www.bbc.co.uk/news/articles/ckvg2zlnn99po?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-09 15:48:54`

#### AI Tips
# 📷 攝影顧問日報 — 2026/12/09（週三）

---

## 【購買優惠】12 月採購指南

#### 各通路特性與最佳用途

| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡、腳架 | 12 月常有「年終慶」檔期，刷卡回饋疊加（注意登錄名額）；到貨快但價格通常非最低 |
| **momo** | 促銷組合、配件、入門機 | 12 月「雙12」是重點檔期，mo 幣回饋常優於 PChome，但比價要看「實付金額」而非標價 |
| **光華商場** | 機身+鏡頭議價、二手鏡、維修 | 年底店家拼現金流，**現金價可談 3–8%**；買公司貨記得索取保卡與發票，當場驗快門數/序號 |
| **日本代購** | 日系鏡頭、二手良品（Map Camera、Fujiya） | 12 月日圓匯率＋日本年末特賣，價差可達 15–25%；但**保固多在台灣不適用**，機身維修風險高，建議只買鏡頭/配件 |
| **二手（旋轉、DCView、臉書社團）** | 鏡頭、副廠配件 | 12 月換機潮釋出多，議價空間大；面交必測：對焦、光圈葉片、霉絲（手電筒照）、快門數 |

#### 12 月檔期實戰建議
1. **雙12（12/12）**：momo、PChome 同步開打，先加購物車觀察 3 天價格，別當天衝動下單。
2. **年底清庫存**：光華與實體店 12 月下旬最願意讓價，尤其是上一代機身（如想撿降價的舊款全幅）。
3. **日本年末特賣**：12 月中至月底代購運費與匯率較優，但

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-09 15:48:57`

#### AI Tips
# 台灣潛水裝備購買 & 12月實用指南（2026-12-09）

## 購買優惠

**實體店（北/中/南）**
- 台北：**潛水貨倉**（品項齊、可試穿）、**海人潛水**、**BlueTrend 藍色趨勢**（自由潛水/水肺都有）
- 台中：**潛水人**、**海洋潛水**
- 高雄：**大西洋潛水**、**海王子**
- 建議：先電話確認你要的尺寸/型號有現貨，12月週末人多，平日去試穿較從容。

**線上**
- **PChome 24h / momo**：適合買配件（蛙鞋扣、防霧、乾袋），比價快、退換方便
- **蝦皮**：找有實體店的賣家（看評價+是否提供保固），避免來路不明的調節器
- **Facebook 社團**：「台灣潛水二手交流」「潛水裝備買賣」— 二手調節器/BCD 便宜，但**調節器、電腦錶務必確認有原廠保卡與最近保養紀錄**，否則不建議買

**12月季節重點**
- 12月是**廠商清庫存/年末促銷**時機（聖誕+跨年），防寒衣、輕裝常有折扣；但**重型裝備（調節器、BCD）折扣有限**，別為了折扣買錯尺寸
- 台灣東北角 12月水溫約 **20–23°C**，需要 **5mm 防寒衣 + 頭套/手套**；墾丁、小琉球較暖（約 24–26°C），3mm 尚可
- 若計畫**農

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-09 15:48:48`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Quick Reference

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: late Dec (Christmas–New Year) is Japan's busiest; early-mid Dec is shoulder. Book 6–8 weeks out for early Dec, 10–12 weeks for holiday week.
- Cheapest: LCCs (Peach, Tigerair Taiwan, Scoot via SIN) to NRT/KIX; for Sapporo, fly into CTS via Peach/Thai AirAsia X or connect through Tokyo — direct seats spike in ski season.
- Watch: Peach/Tigerair Taiwan "12.12" flash sales and year-end promo fares; avoid Dec 27–Jan 3 departures.

**Thailand (Bangkok/Chiang Mai)**
- Peak: cool/dry high season starts late Nov; mid-Dec onward is peak, Chiang Mai especially for year-end. Book 4–6 weeks ahead; 8+ for Christmas week.
- Cheapest: Thai Lion Air, Thai Vietjet, and Scoot/酷航 via Singapore; direct TPE–BKK on LCCs often beats full-service by 40%.
- Watch: Thai Vietjet and AirAsia "12.12" sales; Chiang Mai flights fill fast for Dec 25–Jan 1 — book now.

**Europe (any major city)**
- Off-peak: December is low season except Christmas markets (early-mid Dec) and holiday travel (Dec 20–Jan 2). Book 8–12 weeks out; holiday dates 12+ weeks.
- Cheapest: China Airlines/EVA direct to AMS/VIE/LHR are convenient but pricey; cheapest is usually China Eastern/China Southern via PVG/CAN or Turkish via IST — 20–30% less.
- Watch: Early-Dec Christmas-market fares are the sweet spot; avoid Dec 19–24 departures. Monitor EVA/China Airlines year-end promos.

**USA (West/East Coast)**
- Peak: Dec 18–Jan 2 is peak (holiday rush); early-mid Dec is cheaper. Book 8–12 weeks ahead; holiday travel 12–16 weeks.
- Cheapest: West Coast — Starlux/China Airlines direct to LAX/SFO/SEA, or cheaper via HKG/ICN on Cathay/Korean; East Coast — connect via LAX/SFO or fly China Eastern via PVG.
- Watch: Starlux and EVA "early-bird" promos; booking before mid-Oct locks holiday seats. Avoid Dec 20–23 outbound.

**Egypt (Cairo)**
- Peak: December is high season (mild weather, Nile cruises) — book 8–10 weeks ahead; Christmas/NYE 12+ weeks.
- Cheapest: No direct TPE–CAI; cheapest is China Eastern via PVG or Turkish via IST, or Emirates/Qatar via Gulf — compare all three, often 25–35% under one-stop European carriers.
- Watch: EgyptAir/Turkish winter promos; avoid Dec 22–Jan 2. Book now for Christmas-week Nile cruise packages.

**Australia (Sydney/Melbourne)**
- Peak: December is peak (summer holidays, school break) — book 10–

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-09 15:49:00`

#### 📚 Today's Concept: Revenue vs. Net Income

What it is: Revenue is the total money a company brings in from selling its products or services, before any costs are subtracted. Net income is what's left after subtracting all expenses, taxes, and interest — the actual profit.

Why it matters: Revenue shows demand and growth, but net income shows whether the business actually makes money. A company can grow revenue fast while losing money, so you need both to judge health.

Example: A SaaS company sells 1,000 subscriptions at $100/month = $1.2M annual revenue. Costs: $400K engineering salaries, $300K sales/marketing, $200K cloud hosting, $100K admin, $50K taxes = $1.05M expenses. Net income = $150K. Revenue grew 40%, but net margin is only 12.5% — thin.

Rule of thumb: Always check net margin (net income ÷ revenue). If revenue is climbing but net income is flat or negative, the company is buying growth — verify it's a deliberate investment phase, not runaway costs.

### 🧩 LeetCode Blind 100
> `2026-12-09 15:49:03`

#### 🧩 Blind 100 — 435. Non-overlapping Intervals [Intervals]
**連結:** https://leetcode.com/problems/non-overlapping-intervals/
> 📅 **Today's Daily Challenge:** #2393 Match Substring After Replacement [Hard] — Tags: Array, Hash Table, String, String Matching — https://leetcode.com/problems/match-substring-after-replacement/

## **Problem Type:** Greedy / Interval Scheduling

**Key Insight:** To maximize the number of non-overlapping intervals (and thus minimize removals), always keep the interval that **ends earliest**. Sorting by end time and greedily picking non-conflicting intervals is optimal.

**Approach:**
1. Sort intervals by their **end** value.
2. Track `last_end` = end of the last kept interval (init to `-inf`).
3. Iterate: if `start >= last_end`, keep it (update `last_end`); otherwise, remove it (increment counter).
4. Return the removal count.

**Python3 Solution:**
```python
class Solution:
    def eraseOverlapIntervals(self, intervals: list[list[int]]) -> int:
        intervals.sort(key=lambda x: x[1])
        removals = 0
        last_end = float('-inf')
        for start, end in intervals:
            if start >= last_end:
                last_end = end
            else:
                removals += 1
        return removals
```

**Complexity:** Time O(n log n) | Space O(1) (ignoring sort)

**Blind 100 Note:** Classic **interval scheduling / greedy** problem — the canonical "activity selection" pattern. Teaches that sorting by *end* (not start) is the key greedy choice. Similar problems: **56. Merge Intervals**, **57. Insert Interval**, **252. Meeting Rooms**, **253. Meeting Rooms II**, **452. Minimum Number of Arrows to Burst Balloons** (near-identical greedy).

**Contest Tips:**
- **Sort by end, not start** — sorting by start fails on cases like `[[1,100],[2,3],[3,4]]`.
- Use `float('-inf')` (or `-10**9`) for `last_end` to handle the first interval cleanly.
- Edge cases: empty list → return 0; single interval → 0; all disjoint → 0; all overlapping → `n-1`.
- `start >= last_end` (not `>`) — touching endpoints are **non-overlapping** per problem definition.
- Don't mutate input unnecessarily; `sort` in place is fine and fastest.
- If asked for the *kept* intervals instead, append to a result list inside the `if` branch.

### 📷 Learning — Photography
> `2026-12-09 15:49:10`

#### 📷 Today's Concept: Exposure — ISO Noise and Sony A7C High-ISO Performance

**What it is:** ISO controls your camera's sensitivity to light, and higher ISO values introduce digital noise—grainy speckles and color blotches. The A7C's full-frame sensor handles high ISO unusually well, letting you push into dim scenes most crop-sensor cameras can't.

**Why it matters:** Clean high-ISO performance means you can shoot handheld at night, freeze motion in cafés, and capture moody street scenes without a tripod—keeping your images sharp and usable rather than blurry or muddy.

**How to apply it:**
1. Set your aperture and shutter speed first for the creative effect you want, then let ISO fill the gap.
2. For portraits/street, keep shutter at 1/125s+ to avoid motion blur, then raise ISO as needed.
3. Trust ISO 1600–6400 on the A7C—it stays clean; push to 12800 only when necessary.
4. Expose slightly brighter (ETTR) in low light; lifting shadows in post amplifies noise more than a higher ISO does.
5. For video, cap ISO around 3200–6400 and use a fast lens instead.

**Sony A7C tip:** Enable **Auto ISO with a minimum shutter speed** (Menu → ISO → ISO AUTO Min. SS), and set a custom max ISO of 12800 so the camera never wanders into unusable territory. Pair with a fast prime like the 35mm f/1.8 for low-light work.

**Common mistake:** Cranking ISO to "fix" underexposure while ignoring shutter speed—beginners often get noisy *and* blurry shots. Nail exposure and shutter first; use ISO last, not first.

### 📚 Learning — Tech
> `2026-12-09 15:49:06`

#### 📚 Today's Concept: gRPC vs REST vs GraphQL

**What it is:** Three API paradigms: REST uses HTTP verbs on resources (JSON), GraphQL exposes a typed schema where clients request exactly the fields they need, and gRPC uses HTTP/2 with Protocol Buffers for fast, typed RPC calls.

**When to use it:** REST for simple public APIs and CRUD; GraphQL when clients need flexible data shapes (mobile apps avoiding over-fetching); gRPC for internal service-to-service calls needing low latency and streaming (e.g., microservices in a payment pipeline).

**Example:**
```graphql
# GraphQL: one request, exact fields
query { user(id: 1) { name email } }
```
```proto
// gRPC: typed contract
rpc GetUser(UserRequest) returns (User);
```

**Gotcha:** GraphQL isn't a free win—naive resolvers cause N+1 query explosions and it complicates HTTP caching. gRPC isn't browser-friendly without a proxy (grpc-web). And "REST" often means JSON-over-HTTP, not true RESTful constraints. Pick based on client needs and network topology, not hype.

### 🎬 Learning — YouTube
> `2026-12-09 15:49:14`

#### 🎬 今日主題：策略 — YouTube SEO：標題 / 描述 / 標籤 / 章節
**類別：** 策略

**是什麼：** YouTube SEO 是透過標題、描述、標籤與章節，讓演算法與觀眾都能快速理解影片內容的優化手法。核心是「說清楚影片解決什麼問題、給誰看」。

**為什麼重要：** 新手頻道沒有訂閱紅利，靠搜尋與推薦曝光是主要流量來源；做好 SEO 能讓同一支影片被更多「主動找答案」的人看到。

**怎麼做：**
1. 標題放「主關鍵字＋具體成果」，例如「A7C 拍 Vlog 設定｜新手 3 步驟搞定」。
2. 描述前兩行寫影片重點與關鍵字，並附時間軸與器材清單。
3. 標籤填 5–8 個長尾詞（如「A7C 旅遊 Vlog 設定」），別堆無關熱詞。
4. 章節用 0:00 開頭、每段 3–6 分鐘，標題含關鍵字。
5. 上片後看 YouTube 搜尋流量與觀看留存，兩週內微調標題。

**新手常犯的錯：** 標題塞滿關鍵字卻看不懂。避免方式：寫完後問「路人看得懂這支片在幹嘛嗎？」

**延伸 idea：** 拍「A7C 一機一鏡旅遊 Vlog：我怎麼設定＋剪輯流程」，章節拆設定、拍攝、AI 剪輯、成品，直接示範 SEO 結構。
