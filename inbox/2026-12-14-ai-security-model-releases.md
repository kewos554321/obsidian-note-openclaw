---
date: 2026-12-14
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-14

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

- **Broadcom 暴漲 +10.88% 至 $350.80**，AI/網通族群領漲（META +5.85%、AMD +3.15%、NVDA +1.56%），但 **SMCI 暴跌 -9.59%** 與 VOO -2.65% 是明顯風險訊號 — 注意美股大盤（S&P -2.64%）與 AI 個股走勢背離。
- **Google 推出 AX**（宣告一次 AI agent 工作負載，從筆電跑到 Kubernetes）與 **ADK for Kotlin 2.0**（JVM agent 的 graph-based workflow）— 對 JVM/後端工程師最直接可用的新工具。[AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/) · [ADK Kotlin 2.0](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/)
- **OpenAI 發表 GPT-6.3 Astra**，同時有 AI agent 用 303 款螢幕私鑰破解 HDMI HDCP 2.x 的報導 — 能力與安全風險同步升溫。[GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) · [HDCP 破解](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)
- **台股加權逆勢 +0.58% 至 37,028**，日經 +1.94%，與美股重挫形成明顯背離 — 若持有出口科技股，留意美股賣壓是否補跌傳導。
- **12 月機票/裝備時機**：日本年末旺季（12/20–1/3）票價飆高，1 月中下旬才是甜蜜點；潛水裝備 12 月淡季議價空間大、二手社團出清旺季（防寒衣/BCD 5–7 折）。

---

- 💻 **Tech**：GPT-6.3 Astra 發表、HDCP 2.x 被 AI agent 破解、Azure/OpenDNS 故障、LLM 產出量驚人與年輕觀眾對 AI 內容疲乏。
- 🤖 **AI 公司動態**：無 OpenAI/Anthropic 更新；Tesla 僅有市場/情緒面消息（Burry 看好 BYD、Musk 談 universal epic income），無產品或研究突破。
- 🔵 **Google**：AX + ADK Kotlin 2.0、TensorFlow 2.22（Python 3.14 / CUDA 13）、Gemini 4 進 coding agents、SynthID 支援 C2PA、on-device 結構化決策。
- 📈 **Markets**：台股 +0.58%、日經 +1.94% 逆勢上漲，美股 S&P -2.64% 主導避險情緒，美亞明顯背離。
- 🏠 **台灣房市**：量縮價穩、區域分化；自住鎖定學區+機能 2–3 房含車（青埔 A19），投資轉向商用/廠房/套房並實地驗證人流。
- 📊 **Watchlist**：AVGO +10.88% 領漲、META +5.85%；SMCI -9.59%、ARM -2.60%、VOO -2.65% 為風險旗標；估值數據全 N/A。
- 🌍 **World News**：甘肅地震 61 死、印度煤礦爆炸 50+ 人受困、塞爾維亞爆炸 14 死、以色列內閣批准 10/7 調查、川普將於佛州會見以新總理。
- 📷 **Camera Deals**：雙12 清倉尾聲、光華年末議價空間最大（現金價殺 5–10%）、日本年末年始セール可鎖定代購。
- 🤿 **Dive Gear**：12 月淡季議價空間大（墾丁/恆春），二手社團出清旺季，貼身裝備務必實體試穿。
- ✈️ **Flight Tips**：日本 12/20–1/3 旺季、泰國清邁最搶手、歐洲 1 月中

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-14 18:55:00`

#### Hacker News
- [AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/) ⭐622
- [AI is writing the equivalent of the public internet every 15 days](https://www.sid.ai/research/llm-output-vs-human-text) ⭐415
- [Young viewers are losing interest in AI-made content](https://kidscreen.com/2026/05/04/report-young-viewers-are-rapidly-losing-interest-in-ai-made-content/) ⭐513
- [Bild AI (YC W25) Is a Founding Product Engineer](https://jobs.ashbyhq.com/bild-ai/f147abf8-7548-46e4-bf0f-5873fdf16036) ⭐1
- [OpenDNS Service Unavailable to Users in Belgium](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519) ⭐33
- [Bloomberg: The Bitcoin Faithful Are Losing Their Religion and Cashing Out](https://finance.yahoo.com/markets/crypto/articles/bitcoin-faithful-losing-religion-cashing-140000026.html) ⭐27
- [Microsoft Azure Outage Disrupts Cloud Storage, Prompts Flight Cancellations](https://www.wsj.com/tech/microsoft-azure-outage-disrupts-cloud-storage-prompts-flight-cancellations-b78b512a) ⭐19
- [SphereLUT – Zero-multiply K(4) lattice LLM runtime (C++20, CUDA/AVX-512, Lean 4)](https://jordanendres.com/spherelut) ⭐4
- [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐1758
- [TldrTLS: TLS in Plain English](https://tldrtls.com/) ⭐39

#### HuggingFace
- [Loxi-Edit: Real-Time Reference-Guided Character Replacement for Live Video Streams](https://huggingface.co/papers/2612.12697)
- [TRACER: Dual Evidence Modeling for Generalizable Image Forgery Detection](https://huggingface.co/papers/2612.18922)
- [LatentCommBench: Benchmarking and Diagnosing Latent Communication in Multi-Agent LLM Systems](https://huggingface.co/papers/2612.03355)
- [Thinking with Spatial Evidence: 3D-Grounded Evidence Learning for Video Spatial Understanding](https://huggingface.co/papers/2612.17323)
- [RSI-Compass: An Extensible Framework for Evaluating Autonomous Research, Self-Improvement, and Recursive Self-Improvement](https://huggingface.co/papers/2612.18769)
- [SwingState: Benchmarking How AI Forecasters Search, Revise and Commit to Decisions](https://huggingface.co/papers/2612.17741)

#### ArXiv
- [SCHetch: Benchmarking VLMs for Verifiable PCB Schematic Reconstruction from Images](http://arxiv.org/abs/2612.19037v1)
- [PLAMI: Efficient Robot Agents for Long-Horizon Manipulation](http://arxiv.org/abs/2612.19034v1)
- [Beyond Compliance: Norm Internalisation in Multi-Agent Systems](http://arxiv.org/abs/2612.19031v1)
- [EigenMark : Robust and Undetectable Image Watermarking](http://arxiv.org/abs/2612.19030v1)
- [Paradifferential Neural Operators: Better Call Bony for Non-Linear PDEs](http://arxiv.org/abs/2612.19029v1)
- [True Friends: Cross-Lingual Alignment for Similar Words in Subword, Character-Based and PIXEL Models](http://arxiv.org/abs/2612.19027v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-14 18:55:05`

#### Tesla
- [Michael Burry Hails Tesla Rival BYD As World’s ‘Most Advantaged’ Carmaker — Sees ‘Tremendous Upside’ In His Top HK Bet](https://finance.yahoo.com/markets/stocks/articles/michael-burry-hails-tesla-rival-073815405.html)
- [Elon Musk Agrees ‘Universal Epic Income’ Means Everyone Lives Better Than John D. Rockefeller as the Cost of a Great Life Drops Close to Zero](https://finance.yahoo.com/technology/ai/articles/elon-musk-agrees-universal-epic-023005691.html)
- [Did Jensen Huang's Bombshell Testimony in Front of Congress Lead SpaceX and Tesla to Call Off Their Merger?](https://finance.yahoo.com/markets/stocks/articles/did-jensen-huangs-bombshell-testimony-022002936.html)
- [TSLA, GME, NVDA, AVGO, LULU: Why Retail Traders Couldn’t Take Their Eyes Off These Stocks Last Week](https://finance.yahoo.com/markets/stocks/articles/tsla-gme-nvda-avgo-lulu-020448073.html)

### 🔵 Google 動態
> `2026-12-14 18:55:02`

#### Google AI Blog
- [New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)
- [Playground is expanding to more countries and languages around the world.](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)
- [Search Live adds new visual responses for your voice conversations.](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)
- [Our work with the Farm Bureau to support U.S. farmers](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/american-farm-bureau-federation-partnership/)
- [Try your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
#### Google Blog
- [14 of the top Nano Banana trends of 2026](https://blog.google/products-and-platforms/products/gemini/nano-banana-trends-2026/)
- [10 years of showing our work in health and AI](https://blog.google/innovation-and-ai/technology/health/10-years-health-ai-research/)
- [Dispatch, REPLACED, OKU, and more indie games launch on Googlebooks and more devices.](https://blog.google/products-and-platforms/platforms/google-play/googlebook-indie-games/)
- [Fitbit Air adds 12 new workouts, swim heart rate tracking, and more](https://blog.google/products-and-platforms/devices/fitbit/fitbit-air-december-updates/)
- [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
#### Google Developers
- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/)
- [What's new in TensorFlow 2.22](https://developers.googleblog.com/whats-new-in-tensorflow-222/)
- [Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/)
- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)
- [Securing machine-to-machine access to Gemini Enterprise agents](https://developers.googleblog.com/securing-machine-to-machine-access-to-gemini-enterprise-agents/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-14 18:55:07`

#### Indices
- S&P 500: 7,066.17 ▼2.64%
- 台股加權: 37,028.17 ▲0.58%
- 日經 225: 58,683.56 ▲1.94%

### 🏠 台灣房市
> `2026-12-14 18:55:43`

#### AI 分析
**1. 整體趨勢**
2026年底台灣房市呈「量縮價穩、區域分化」格局：高總價住宅大樓仍有實價支撐（單價27–46萬/㎡，即約每坪90–150萬元），但買方追價意願保守、成交期拉長；租賃與商用需求相對穩定，店面、廠房、套房產品詢問度高於純住宅投資。

**2. 值得注意的地區與物件**
- **高總價住宅大樓**：實價登錄顯示蛋黃區（台北大安、信義周邊）單價仍站穩每坪130–150萬元，但總價近3億元的大坪數物件去化慢，屬「有價無量」。
- **青埔A19（桃園中壢）**：邊間裝潢2房+車位、學區+儲藏室，屬自住剛需主流產品，抗跌性較佳。
- **台中沙鹿鎮南路店面**：1F+地下室、大空間、熱鬧地段，商用租金投報相對住宅佳，但需留意商圈人流實測。
- **新竹湖口工業區廠房**：產業聚落支撐，廠房出租需求穩定，適合長期收租型資金。
- **台中北區一中商圈8間套房**：年收60萬、電梯套房，屬高管理成本產品，須精算空置率與管理費。

**3. 給自住者**
優先鎖定「學區+捷運/機能+2–3房含車」的剛需產品（如青埔A19、台南永康復華八街3+1房），議價空間約5–10%，可趁量縮期談價，避免追高總價大坪數。

**4. 給投資者**
- 住宅投資報酬率偏低，建議轉向**商用（店面、廠房）與套房收租**，但須實地驗證人流、租金行情與空置風險。
- 高總價住宅大樓單價雖高，但流動性差，不建議短線進出；若持有，以長期保值為主。
- 留意央行信用管制與房貸成數，槓桿不宜過高，現金流為王。

**5. 風險提醒**
2026年利率與政策環境仍偏緊，成交量能不足，掛牌價與成交價落差擴大；投資前務必以實價登錄近3個月同區成交為基準，勿以開價判斷行情。

#### 591 最新
- [台中市北區德化街🎯一中中醫年收60萬電梯8間套房](https://sale.591.com.tw/sale-detail-21428028.html)
- [新竹縣湖口鄉光復北路湖口工業區廠房](https://rent.591.com.tw/rent-detail-22516264.html)
- [台北市大安區通安街✨全新裝潢✨首次出租✨可貓✨採光✨信義安和✨流理臺✨](https://rent.591.com.tw/rent-detail-22516263.html)
- [台中市沙鹿區鎮南路二段租店達人💖人潮多🎉地點佳-格局方正黃金優質店面](https://rent.591.com.tw/rent-detail-22516260.html)
- [台南市永康區復華八街47巷永信國小棕櫚泉二期裝潢3+1房](https://sale.591.com.tw/sale-detail-21428006.html)
- [桃園市中壢區永裕路青埔A19國都苑｜邊間質感美裝潢2房+車｜青園學區稀有儲藏室](https://sale.591.com.tw/sale-detail-21428025.html)
- [新北市三重區中正南路菜寮捷運站約5分鐘中正南路1樓台電計費店面好停車-小吳](https://rent.591.com.tw/rent-detail-22516258.html)
- [台中市沙鹿區鎮南路二段租店達人💖1F+地下室🚩熱鬧地段🚩大空間黃金優質店面](https://rent.591.com.tw/rent-detail-22516257.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-14 18:55:24`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 127.53 ▲1.56% |
| Market Cap | $3.07T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.53 |
| Beta | 2.32 |
| 52-Week | 123.88 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Nvidia Partner H3C Group to Cut Vendor Credit Guarantee to $1 Billion](https://finance.yahoo.com/markets/stocks/articles/nvidia-partner-h3c-group-cut-103354462.html) — MT Newswires
- [Stock market today: Dow, S&P 500, Nasdaq futures waver with AI trade in focus](https://finance.yahoo.com/markets/live/stock-market-today-dow-sp-500-nasdaq-futures-waver-as-ai-trade-jitters-linger-090000368.html) — Yahoo Finance
- [AI trade set for 2 key rebuttals, Lutnick heads for Congress, G20 kicks off: What to watch this week](https://finance.yahoo.com/markets/article/ai-trade-set-for-2-key-rebuttals-lutnick-heads-for-congress-g20-kicks-off-what-to-watch-this-week-101735555.html) — Yahoo Finance

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 420.28 ▲3.15% |
| Market Cap | $689.30B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.05 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Trump on His Support for Jensen Huang: “There Are Always Limits.” That’s a Big Risk for Nvidia Holders](https://finance.yahoo.com/markets/stocks/articles/trump-support-jensen-huang-always-002537746.html) — TIKR
- [Jim Cramer sends a strong signal to Intel stock investors](https://finance.yahoo.com/markets/stocks/articles/jim-cramer-sends-strong-signal-001700925.html) — TheStreet
- [Not Nvidia. Not Broadcom. This AI Chipmaker Just Posted Record Revenue and Raised Its Outlook.](https://finance.yahoo.com/technology/ai/articles/not-nvidia-not-broadcom-ai-223002849.html) — Motley Fool

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 439.91 ▼0.38% |
| Market Cap | $3.27T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.94 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Microsoft Azure Outage Disrupts Cloud Services](https://finance.yahoo.com/technology/articles/microsoft-azure-outage-disrupts-cloud-102427330.html) — MT Newswires
- [Forget Microsoft: Broadcom Has 10 Gigawatts Riding on “the WeWork of AI”](https://finance.yahoo.com/technology/ai/articles/forget-microsoft-broadcom-10-gigawatts-092828903.html) — TIKR
- [Meta, Microsoft Suffer Outages Across Services](https://finance.yahoo.com/m/0a6c87bb-7df2-32b9-8b5a-96f8f8a2a08a/meta%2C-microsoft-suffer.html) — The Wall Street Journal

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 268.85 ▼1.15% |
| Market Cap | $3.27T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.86 |
| Beta | 1.20 |
| 52-Week | 262.07 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Billionaire Philippe Laffont Sells Alphabet Stock and Buys an AI Stock That Could Soar 450% in 2027, According to a Wall Street Analyst](https://finance.yahoo.com/technology/ai/articles/billionaire-philippe-laffont-sells-alphabet-095001331.html) — Motley Fool
- [In 1998, Jeff Bezos Wrote A $250,000 Check To Two Stanford Students. Their Names Were Larry Page And Sergey Brin. By 2004, Bezos’ Google Stock Was Worth $280 Million](https://finance.yahoo.com/markets/stocks/articles/1998-jeff-bezos-wrote-250-092422925.html) — 24/7 Wall St.
- [NYC spent the year wary of AI. Now its $7.5 billion tax windfall leans on AI and Wall Street, and Anthropic’s IPO brought in $60 million in a day](https://finance.yahoo.com/economy/policy/articles/nyc-spent-wary-ai-now-070000454.html) — Fortune

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 252.39 ▲1.00% |
| Market Cap | $2.73T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.44 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [2026 Is Almost Over. Here Are 3 Things Every Amazon Investor Should Know Heading Into 2027.](https://finance.yahoo.com/markets/stocks/articles/2026-almost-over-3-things-100502937.html) — Motley Fool
- [AWS Executive Highlights XRP Ledger as Analyst Draws Amazon Parallel](https://finance.yahoo.com/markets/crypto/articles/aws-executive-highlights-xrp-ledger-094621574.html) — CCN
- [In 1998, Jeff Bezos Wrote A $250,000 Check To Two Stanford Students. Their Names Were Larry Page And Sergey Brin. By 2004, Bezos’ Google Stock Was Worth $280 Million](https://finance.yahoo.com/markets/stocks/articles/1998-jeff-bezos-wrote-250-092422925.html) — 24/7 Wall St.

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 687.34 ▲5.85% |
| Market Cap | $1.76T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.44 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Meta, Microsoft Suffer Outages Across Services](https://finance.yahoo.com/m/0a6c87bb-7df2-32b9-8b5a-96f8f8a2a08a/meta%2C-microsoft-suffer.html) — The Wall Street Journal
- [Microsoft Fixes Azure Services After Outage – Meta Restores Instagram, WhatsApp After Glitch](https://finance.yahoo.com/technology/articles/microsoft-fixes-azure-outage-disrupted-091321997.html) — Stocktwits
- [Market Chatter: Meta Platforms Services Hit by Widespread US Disruptions](https://finance.yahoo.com/technology/articles/market-chatter-meta-platforms-services-090524088.html) — MT Newswires

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 350.80 ▲10.88% |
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
- [AI trade set for 2 key rebuttals, Lutnick heads for Congress, G20 kicks off: What to watch this week](https://finance.yahoo.com/markets/article/ai-trade-set-for-2-key-rebuttals-lutnick-heads-for-congress-g20-kicks-off-what-to-watch-this-week-101735555.html) — Yahoo Finance
- [Will Broadcom Stock Rejoin the $2 Trillion Club in 2027?](https://finance.yahoo.com/markets/stocks/articles/broadcom-stock-rejoin-2-trillion-093502240.html) — Motley Fool
- [Forget Microsoft: Broadcom Has 10 Gigawatts Riding on “the WeWork of AI”](https://finance.yahoo.com/technology/ai/articles/forget-microsoft-broadcom-10-gigawatts-092828903.html) — TIKR

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 156.95 ▼2.60% |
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
- [Happy Holidays! Fuel prices are diving — for now](https://finance.yahoo.com/energy/articles/happy-holidays-fuel-prices-diving-163300513.html) — TheStreet
- [“SoftBank Is Their Own Lehman,” per the RiskReversal Pod. Arm Holders Own the Fallout](https://finance.yahoo.com/markets/stocks/articles/softbank-own-lehman-per-riskreversal-041844318.html) — TIKR
- [Intel Stock And Two AI Chip Names Facing Export Control Pressure](https://finance.yahoo.com/technology/ai/articles/intel-stock-two-ai-chip-111351747.html) — Simply Wall St.

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 179.83 ▼0.57% |
| Market Cap | $414.81B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.53 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Will Palantir Be Paying a Dividend in 5 Years?](https://finance.yahoo.com/markets/stocks/articles/palantir-paying-dividend-5-years-001202488.html) — Motley Fool
- [IBM Stock And 2 AI Software Leaders Built for Stricter AI Safety Rules](https://finance.yahoo.com/technology/ai/articles/ibm-stock-2-ai-software-190545243.html) — Simply Wall St.
- [‘Incredibly Strong Leader’: Palantir CEO Alex Karp Breaks Silence on Jensen Huang Scandal, Says ‘There Is No Replacing Nvidia’](https://finance.yahoo.com/technology/ai/articles/incredibly-strong-leader-palantir-ceo-190010046.html) — Benzinga

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 21.58 ▼9.59% |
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
- [The Market Says AI Capex Is “Being Downgraded for Next Year,” per David Rosenberg. That Hits Growth and Nvidia](https://finance.yahoo.com/technology/ai/articles/market-says-ai-capex-being-225110270.html) — TIKR
- [Opinion: The “Steroids of This AI Build-Out” Will Wear Off, per Jim Chanos. Can Nvidia’s Profits Hold?](https://finance.yahoo.com/markets/stocks/articles/opinion-steroids-ai-build-wear-213627205.html) — TIKR
- [Open Models Are “an Endangered Species in Washington,” Says David Sacks. That’s a Problem for Nvidia](https://finance.yahoo.com/technology/ai/articles/open-models-endangered-species-washington-121813031.html) — TIKR

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 349.17 ▲0.37% |
| Market Cap | $1.38T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.67 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Michael Burry Hails Tesla Rival BYD As World’s ‘Most Advantaged’ Carmaker — Sees ‘Tremendous Upside’ In His Top HK Bet](https://finance.yahoo.com/markets/stocks/articles/michael-burry-hails-tesla-rival-073815405.html) — Stocktwits
- [Elon Musk Agrees ‘Universal Epic Income’ Means Everyone Lives Better Than John D. Rockefeller as the Cost of a Great Life Drops Close to Zero](https://finance.yahoo.com/technology/ai/articles/elon-musk-agrees-universal-epic-023005691.html) — Benzinga
- [Did Jensen Huang's Bombshell Testimony in Front of Congress Lead SpaceX and Tesla to Call Off Their Merger?](https://finance.yahoo.com/markets/stocks/articles/did-jensen-huangs-bombshell-testimony-022002936.html) — Motley Fool

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 648.43 ▼2.65% |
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
- [If I Had Only $300 per Month to Invest in ETFs, This Is the Portfolio I'd Build](https://finance.yahoo.com/markets/stocks/articles/had-only-300-per-month-002002699.html) — Motley Fool
- [Critics Called It ‘Bogle’s Folly.’ In 1976 Jack Bogle’s First Index Fund Raised $11.3 Million of a $150 Million Goal. It Now Holds $1.73 Trillion, and Warren Buffett Wrote That if a Statue Is Ever Erected, Bogle Should Be the Choice](https://finance.yahoo.com/markets/stocks/articles/critics-called-bogle-folly-1976-100619093.html) — 24/7 Wall St.
- [Nvidia Got Cut in Half. The S 500 Barely Flinched](https://finance.yahoo.com/news/nvidia-got-cut-half-500-231501550.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-14 18:55:44`

- [China earthquake kills 61 as rescuers search for survivors in freezing weather](https://www.bbc.co.uk/news/articles/c6p9d30727jro?at_medium=RSS&at_campaign=rss)
- [Israel's new cabinet approves inquiry into 7 October 2023 attack](https://www.bbc.co.uk/news/articles/cm930evq1nv1o?at_medium=RSS&at_campaign=rss)
- [Burnham says he will call out Putin if he joins G20 via video](https://www.bbc.co.uk/news/articles/cmwy0zje01glo?at_medium=RSS&at_campaign=rss)
- [Race to find survivors as dozens feared trapped in India coal mine](https://www.bbc.co.uk/news/articles/c32l5875vrpqo?at_medium=RSS&at_campaign=rss)
- [Nigeria ranks world's second-deadliest conflict nation after Ukraine](https://www.bbc.co.uk/news/articles/crvg2yvdxqx8o?at_medium=RSS&at_campaign=rss)
- [Trump to host new Israeli PM in Florida next week](https://www.bbc.co.uk/news/articles/cqn7046m1k77o?at_medium=RSS&at_campaign=rss)
- [India's biggest airline cancels more than 200 flights after Microsoft outage](https://www.bbc.co.uk/news/articles/cmlyd4k9gk25o?at_medium=RSS&at_campaign=rss)
- [Serbia explosion death toll rises to 14 as thousands still displaced](https://www.bbc.co.uk/news/articles/cm4gn5dd5w29o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-14 18:55:52`

#### AI Tips
# 📸 台灣攝影裝備購買 & 今日技巧（2026-12-14）

## 【購買優惠】台灣買相機裝備攻略

#### 各通路比較（2026年12月現況）

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡、腳架 | 常有「刷卡回饋+折價券」疊加；12月雙12檔期尾聲仍有清倉價，留意「福利品」標示 |
| **momo購物** | 公司貨、配件、入門機組合包 | 12月常有「滿萬折千」；比價時注意是否為**平輸（水貨）** |
| **光華商場（台北）** | 議價空間最大、二手鏡頭、維修 | 現金價可殺5–10%；買公司貨**務必索取保固卡+發票**，當場驗機（快門數、感光元件入塵） |
| **日本代購（Bic Camera/Map Camera）** | 日系鏡頭、富士/索尼機身 | 日圓匯率仍是關鍵；注意**保固僅限日本**、台灣海關免稅額（NT$20,000以下免關稅但超額需申報） |
| **二手（DCView、旋轉拍賣、Mercari）** | 高階鏡頭、停產機 | 面交驗快門數（Shutter Count）、檢查鏡頭霉斑/入塵、確認公司貨序號 |

#### 12月季節性優惠提示
- **雙12（12/12）剛過**：PChome/momo 清倉折扣仍在，但熱門品項庫存少，**先比價再下單**。
- **年末出清**：光華店家為衝年度業績，12月中下旬議價空間最大，**帶現金**談。
- **尾牙/年終檔**：12月底至1月初常有「年終感謝祭」，鏡頭組合包折扣較深。
- **日本年末促銷**：日本店家12月底「年末年始セール」，代購可鎖定此時

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-14 18:55:55`

#### AI Tips
# 台灣潛水裝備購買＆12月裝備建議（2026-12-14）

## 【購買優惠】

**實體店（可試穿、可議價）**
- **台北**：潛水貨倉（Diving Warehouse，信義區）、海人潛水（多家分店）、藍鯨潛水——面鏡、防寒衣務必現場試戴試穿，這類貼身裝備不建議網購。
- **墾丁／恆春**：潛水店密集（如台灣潛水、水世界），12月淡季店家較有空，**議價空間比夏天大**，可談「裝備＋潛旅套裝」折扣。
- **台中／高雄**：找有維修能力的店家（調節器保養、氣瓶檢驗），長期省錢。

**線上／社團**
- **Facebook 社團**：「潛水裝備買賣交換」「台灣潛水二手裝備」——12月是**二手出清旺季**（潛季結束、玩家換裝備），防寒衣、BCD、蛙鞋常有 5–7 折；交易前確認氣瓶／調節器有無近期保養紀錄。
- **蝦皮／露天**：只買非貼身小物（扣具、繩索、防水袋、燈具電池）；面鏡、防寒衣、調節器建議實體店。
- **品牌官網／代理**：年底常有清倉（出清舊款色），Garmin、Suunto 潛水錶可留意年末促銷。

**12月季節提示**
- 台灣東北季風強，**北部、東北角能見度與海況轉差**，墾丁、小琉球、綠島仍是主力潛點；12月買裝備可鎖定「淡季價」。
- 年底百

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-14 18:55:48`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Dec 14, 2026

**Japan (Tokyo/Osaka/Sapporo)**
- Peak season (year-end holidays + ski season for Sapporo); fares spike Dec 20–Jan 3. Off-peak: early December and mid-January.
- Book 6–10 weeks ahead for peak dates; 4–6 weeks for January travel. Last-minute deals are rare in late December.
- Cheapest: Peach, Scoot, and Tigerair Taiwan to Tokyo/Osaka (~NT$6,000–9,000 round trip off-peak); for Sapporo, fly into Tokyo and take a domestic LCC or JR pass instead of direct.
- Watch: Peach and Tigerair Taiwan year-end flash sales (usually early December); EVA/China Airlines early-bird promos for January–March.

**Thailand (Bangkok/Chiang Mai)**
- Peak season (cool season + New Year); Chiang Mai peaks hardest Dec 20–Jan 5. Off-peak: late January onward.
- Book 4–8 weeks ahead; Chiang Mai needs 8+ weeks for late December.
- Cheapest: Thai Vietjet, Scoot via Singapore, or AirAsia via Kuala Lumpur; direct LCCs (Tigerair Taiwan, Thai Lion) run ~NT$7,000–10,000 round trip.
- Watch: AirAsia and Scoot December seat sales; Chiang Mai direct routes sell out first — book those earliest.

**Europe (any major city)**
- Off-peak for fares (winter), but Christmas markets make late December busy for London/Paris/Vienna. Cheapest: mid-January–February.
- Book 8–12 weeks ahead; for Christmas-market dates, 12+ weeks. January departures: 6–8 weeks.
- Cheapest: China Airlines/EVA direct to Amsterdam/Frankfurt/Vienna (~NT$28,000–35,000), or one-stop via Hong Kong (Cathay) or Seoul (Korean Air) for NT$22,000–28,000.
- Watch: EVA and China Airlines winter promo fares (often December–January); Turkish Airlines via Istanbul is frequently the cheapest one-stop to Southern Europe.

**USA (West/East Coast)**
- Peak (Christmas/New Year); off-peak: early December and mid-January. East Coast fares run higher than West Coast year-round.
- Book 8–12 weeks ahead for holiday travel; 6–8 weeks for January.
- Cheapest: EVA/China Airlines direct to LAX/SFO/SEA (~NT$30,000–40,000); for East Coast, connect via LAX/SFO on a domestic carrier or fly Korean Air/Asiana via Seoul (~NT$35,000–45,000).
- Watch: EVA early-bird promos for spring 2027; Delta/United codeshare sales through Taipei agents in December.

**Egypt (Cairo)**
- Peak (Christmas/Nile cruise season); off-peak: summer. December is high season but not the absolute peak.
- Book 8–12 weeks ahead; limited routes mean fewer last-minute options.
- Cheapest: Emirates or Qatar Airways one-stop via Dubai/Doha (~NT$35,000–45,000);

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-14 18:55:57`

#### 📚 Today's Concept: Short Interest and Days to Cover

What it is: Short interest is the total number of shares sold short but not yet covered, usually shown as a percentage of float. Days to cover divides short interest by average daily trading volume, estimating how many days shorts would need to buy back every borrowed share.

Why it matters: It gauges bearish positioning and squeeze potential. High short interest plus low days to cover means shorts can exit quickly; high days to cover means a rally could force a violent buy-in.

Example: A stock has 20 million shares short, a 50 million float (40% short interest), and 2 million shares traded daily. Days to cover = 20M / 2M = 10 days. If good news sparks buying, shorts need ten days of average volume to unwind, amplifying the price move upward.

Rule of thumb: Treat days to cover above 5 as elevated squeeze risk, but remember short interest is a lagging, biweekly figure. High short interest alone is not a buy signal; it often reflects real fundamental problems.

### 🧩 LeetCode Blind 100
> `2026-12-14 18:55:59`

#### 🧩 Blind 100 — 416. Partition Equal Subset Sum [1D DP]
**連結:** https://leetcode.com/problems/partition-equal-subset-sum/
> 📅 **Today's Daily Challenge:** #2193 Count Fertile Pyramids in a Land [Hard] — Tags: Array, Dynamic Programming, Matrix — https://leetcode.com/problems/count-fertile-pyramids-in-a-land/

**Problem Type:** 0/1 Knapsack / Subset Sum (1D DP)

**Key Insight:** If total sum is odd, impossible. Otherwise, we need a subset summing to `total // 2`. This is a 0/1 knapsack where each number can be used once, and we track reachable sums with a boolean DP array.

**Approach:**
1. Compute `total = sum(nums)`. If odd, return `False`.
2. Set `target = total // 2`. DP array `dp` of size `target + 1`, `dp[0] = True`.
3. For each `num` in `nums`: iterate `s` from `target` down to `num`; if `dp[s - num]` is True, set `dp[s] = True`.
4. Return `dp[target]`.

**Python3 Solution:**
```python
class Solution:
    def canPartition(self, nums: List[int]) -> bool:
        total = sum(nums)
        if total % 2:
            return False
        target = total // 2
        dp = [False] * (target + 1)
        dp[0] = True
        for num in nums:
            for s in range(target, num - 1, -1):
                if dp[s - num]:
                    dp[s] = True
            if dp[target]:
                return True
        return dp[target]
```

**Complexity:** Time O(n × target) | Space O(target)

**Blind 100 Note:** Canonical 0/1 knapsack reduction — teaches the "reverse iteration to avoid reusing elements" trick and the subset-sum framing. Practice: 494. Target Sum, 322. Coin Change (unbounded variant), 518. Coin Change II, 1049. Last Stone Weight II.

**Contest Tips:**
- **Early exit:** `if total % 2: return False` — cheap and catches half of bad cases.
- **Reverse loop is critical** — forward iteration turns this into unbounded knapsack (wrong answer).
- **Optimization:** use a Python `set` of reachable sums if `target` is huge but `n` is small; or bitset trick: `bits |= bits << num` then check `(bits >> target) & 1` — often faster in Python.
- **Edge cases:** single element (`[1]` → False), all zeros (`[0,0]` → True), `[1,1]` → True.
- **Common mistake:** forgetting `range(target, num - 1, -1)` (off-by-one drops `num` itself).

### 📷 Learning — Photography
> `2026-12-14 18:56:03`

#### 📷 Today's Concept: Special — Double Exposure: In-Camera vs Post

**What it is:** Double exposure blends two images into one frame—either in-camera by exposing the same shot twice, or in post by layering two files with blend modes. In-camera commits you to the result; post gives you control over opacity, masking, and which image dominates.

**Why it matters:** It creates dreamy, layered storytelling—a face ghosted over city lights, a silhouette filled with landscape texture—adding mood and ambiguity that single exposures can't.

**How to apply it:**
1. Shoot your "base" frame first: a clean, simple subject (portrait against plain sky, or a textured wall) with strong shape but uncluttered detail.
2. Shoot the "texture" frame: lights, foliage, water, architecture—high contrast and simple patterns work best.
3. In-camera: enable multiple exposure, underexpose each frame by ~1 stop so highlights don't blow out when combined.
4. In post: stack the two images in Photoshop or Affinity, set the top layer to Screen, Lighten, or Soft Light, then mask and adjust opacity until both read clearly.
5. Review at 100%—if you can't tell what either image is, simplify.

**Sony A7C tip:** The A7C lacks a dedicated multiple-exposure mode, so shoot both frames cleanly and blend in post—or use the Imaging Edge Mobile app for quick layered composites. A 35mm f/1.8 keeps both frames simple and graphic.

**Common mistake:** Combining two busy, high-detail images—the result turns to mud. Keep one frame simple and shape-driven; let the other supply texture.

### 📚 Learning — Tech
> `2026-12-14 18:56:01`

#### 📚 Today's Concept: Vector Databases and Embeddings

**What it is:** A vector database stores data as high-dimensional embeddings (numeric vectors produced by ML models) and indexes them for fast similarity search. Instead of matching exact values, it finds items whose vectors are closest—typically via cosine similarity or Euclidean distance—using structures like HNSW or IVF.

**When to use it:** Use it for semantic search, RAG pipelines, recommendation systems, or deduplication—anywhere "similar meaning" matters more than keyword matching. Example: a support bot that retrieves the most relevant help articles for a user's paraphrased question.

**Example:**
```python
from openai import OpenAI
client = OpenAI()

def embed(text):
    return client.embeddings.create(
        model="text-embedding-3-small", input=text
    ).data[0].embedding

# Store in a vector DB (e.g., Pinecone, pgvector, Qdrant)
db.upsert([{"id": "doc1", "vector": embed("Reset your password"), "text": "..."}])

# Query by meaning, not keywords
results = db.query(vector=embed("I forgot my login"), top_k=3)
```

**Gotcha:** Embeddings from different models are not comparable—mixing vectors from `text-embedding-3-small` and another model (or even different versions) silently produces garbage results. Also, chunking strategy matters more than the DB choice: oversized chunks dilute relevance.

### 🎬 Learning — YouTube
> `2026-12-14 18:56:06`

#### 🎬 今日主題：攝影Vlog — Gear 開箱類攝影影片的腳本框架
**類別：** 攝影Vlog

**是什麼：** Gear 開箱腳本框架是把「開箱」拆成懸念→展示→實測→結論四段，讓觀眾跟著你的好奇走完一支片。它本質是節奏設計，不是器材清單。

**為什麼重要：** 沒有框架的開箱容易變成「拆箱＋念規格」的流水帳，觀眾 30 秒就跳出；有框架能讓你在不熟剪輯的情況下，靠結構撐住完播率。

**怎麼做：**
1. 開場 15 秒先給「為什麼買它」的痛點或懸念（例：這顆鏡頭讓我少帶兩顆）。
2. 拆箱只留 3 個特寫鏡頭，其餘快轉，別逐層拍。
3. 實測段用「一個場景一個結論」：街拍、逆光、夜拍各 10 秒，講一句好不好用。
4. 結尾給「適合誰買／不適合誰」的明確判斷，引導留言。
5. 用 AI 剪輯工具自動抓重點片段、生成字幕，你只負責排順序。

**新手常犯的錯：** 把規格念完才給畫面。避免方式：先拍畫面再補旁白，讓影像帶節奏。

**延伸 idea：** 「只用一顆 35mm 拍一整天旅遊」——開箱＋實測合一，兼顧攝影與旅遊方向。
