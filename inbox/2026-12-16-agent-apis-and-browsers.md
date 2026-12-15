---
date: 2026-12-16
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-16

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

- **AI agent 工具鏈大爆發**：Perplexity 在 Agent API 內推出 browser tool（[link](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api)），Google 同步把 Gemini Live 升級為 proactive agent 並釋出 ADK for Kotlin 2.0（graph-based workflow、human-in-the-loop）——如果你在做 tool-using agent，今天這兩條最值得花時間看。
- **台股重挫 2.50% 至 36,102**，跌幅約為 S&P 500（-1.44%）的 1.7 倍、Nikkei（-0.83%）的 3 倍，明顯是本地科技/半導體權值股殺盤；但 watchlist 的 AI 股（ARM +3.52%、PLTR +2.53%、TSLA +2.12%）卻是 risk-on，**指數與個股背離**，留意是否為台股特有賣壓。
- **Tesla 獲歐盟核准 Assisted Driving**，股價 +2.5%（[Yahoo](https://finance.yahoo.com/technology/articles/eu-countries-approve-tesla-assisted-104022482.html)）——歐洲 FSD 落地的重要監管里程碑。
- **年末清倉才是真低點**：相機（光華/實體店 12/25–12/31 議價空間最大）與潛水裝備（12 月淡季＋墾丁/小琉球店家現金價出清）都進入最佳入手窗口；機身買公司貨、鏡頭可考慮日購。
- **LeetCode 424 滑動視窗**：核心 trick 是 `window_size - max_freq <= k`，且 `max_freq` 縮窗時**不要遞減**——今天覆盤這題正好配 #3/#76/#567 一起練。

---

- 💻 **Tech**: Perplexity browser tool + Gemini Agent 上 HN 604 分；GPT-6.3 "Astra" 與 OpenAI 宣稱證明 Beal's Conjecture（含 Lean 獨立驗證）成焦點；hypergraph memory、agentic world model 論文湧現。
- 🤖 **AI 公司動態**: Tesla 歐盟自駕核准（+2.5%）、Chanos 看空 EPS 論點；OpenAI/Anthropic 今日無更新。
- 🔵 **Google**: Gemini Live 代理化升級、ADK for Kotlin 2.0、TensorFlow 2.22（Python 3.14）、AX on Kubernetes、ARD/AI Catalog 代理網路標準。
- 📈 **Markets**: 三大指數齊跌，台股 -2.50% 跌幅最深，risk-off 氛圍。
- 🏠 **台灣房市**: 量縮價穩、高價撐盤；台中北屯/高雄高醫小坪數租補產品投報 3–4% 較穩，高總價大坪數去化慢。
- 📊 **Watchlist**: ARM/PLTR/TSLA/META 領漲，NVDA -1.26% 為主要拖累，VOO -1.42% 落後 AI 個股；估值欄位全 N/A。
- 🌍 **World News**: Trump 於 G20 回應烏俄批評、川習今年第四次會面、烏俄最大規模換俘、印度煤礦爆炸 50+ 礦工受困、南非最高法院推翻強暴法漏洞。
- 📷 **Camera Deals**: 12/25–12/31 年末清倉議價空間最大；機身買公司貨、鏡頭日購價差 10–20%；1 月初新機發表前舊款再降。
- 🤿 **Dive Gear Deals**: 12 月淡季墾丁/小琉球現金價折扣大；FB 社團換季出清高峰，二手 BCD/調節器必查保養紀錄與序號。
- ✈️ **Flight Tips**: 日本跨年已太晚（改 1/5 後省 30–40%）；泰國 4–8 週前訂；歐洲 1/10–2 月降 25–35%；埃及/澳洲 12 月旺季無撿便宜空間。
- 📚 **Learning — Finance**: 讀財報重點看 operating cash flow vs net income，利潤成長但現金流萎縮＝盈餘品質可疑。

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-16 00:54:33`

#### Hacker News
- [Perplexity: The Browser in the Agent API](https://www.perplexity.ai/hub/blog/introducing-the-browser-in-the-agent-api) ⭐45
- [GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/) ⭐820
- [Wisdom, believed to be the oldest wild bird, spotted on Hawaiian island](https://apnews.com/article/albatross-oldest-bird-hawaiian-islands-646731ead82f0d3abb03ade0481284b4) ⭐106
- [HarnessKG: Evolving Hypergraph Memory for LLM Context Engineering](https://arxiv.org/abs/2612.19018) ⭐8
- [The Xserve Raid Battery Module Has an iBook G3 Battery Inside](https://www.jeffgeerling.com/blog/2026/xserve-raid-battery-module-ibook-battery/) ⭐71
- [Gemini Agent](https://gemini.google/overview/agent/) ⭐604
- [Wait till AI turns its attention to papers in the humanities and social sciences](https://twitter.com/paulg/status/2132515722815316160) ⭐296
- [Beal's Conjecture has been solved by OpenAI [pdf]](https://raw.githubusercontent.com/openai/math/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf) ⭐4
- [Go Contributions in the LLM Era](https://go.dev/blog/llm-era) ⭐7
- [Verification of the Alpöge–Anonymous–Claude Lean Proofs](https://math.mit.edu/~drew/alpoge-anon-claude/index.html) ⭐141

#### HuggingFace
- [Optio-Audio-Jev: An Open, Truly Unified Interface for Audio Decisions](https://huggingface.co/papers/2612.04027)
- [HiDream Video: Advancing Physical and Causal Intelligence from Native Generation to Agentic, Programmable, and Interactive Worlds](https://huggingface.co/papers/2612.22396)
- [OT-Steering: Inference-time Scaling and Steering of Diffusion Models Via Optimal Transport](https://huggingface.co/papers/2612.16641)
- [HighSchoolBench: Is Your Multimodal LLM Smarter Than a High Schooler?](https://huggingface.co/papers/2612.20086)
- [Continual Facial Deepfake Detection Using Relative Representations](https://huggingface.co/papers/2612.18270)
- [SciSchema.org: A Multidisciplinary Collection of Schemas for Structured Scientific Process Descriptions](https://huggingface.co/papers/2607.27955)

#### ArXiv
- [SuperSafe: Safe Humanoid Whole-Body Control via Constrained Reinforcement Learning](http://arxiv.org/abs/2612.22962v1)
- [Jacobian-Based versus Unscented Nonlinear Recursive Input-Rejection Estimation: Joint Identification of Stiffness, Damping, and Bouc-Wen Hysteresis](http://arxiv.org/abs/2612.22960v1)
- [AtomHarness: Atomic-Level Harnessing for Efficient Agentic Robots](http://arxiv.org/abs/2612.22959v1)
- [Provenance Tracing for World Models: Was This Agent Trained in My World Model?](http://arxiv.org/abs/2612.22953v1)
- [Silent Completion: What Language Models Do with Unstated Physical Premises](http://arxiv.org/abs/2612.22952v1)
- [Just-in-Time Worlds: An Agentic World Model That Grows Where You Go](http://arxiv.org/abs/2612.22951v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-16 00:54:39`

#### Tesla
- [Tesla wins key EU nod for assisted driving tech, a boost in EV battle](https://finance.yahoo.com/technology/articles/eu-countries-approve-tesla-assisted-104022482.html)
- [Buying Tesla “Would’ve Cut Their Earnings per Share Next Year by 60%,” per Jim Chanos. SpaceX Holders Got Lucky](https://finance.yahoo.com/markets/stocks/articles/buying-tesla-ve-cut-earnings-164133692.html)
- [Tesla Shares Gain 2.5% as EU Backs Assisted Driving Rollout](https://finance.yahoo.com/markets/stocks/articles/tesla-shares-gain-2-5-162438340.html)
- [Tesla stock jumps after EU votes to approve Assisted Driving](https://finance.yahoo.com/technology/article/tesla-stock-jumps-after-eu-votes-to-approve-assisted-driving-125902501.html)

### 🔵 Google 動態
> `2026-12-16 00:54:36`

#### Google AI Blog
- [How scientists really use AI, according to new data](https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/)
- [3 things we learned from 60 million AI interactions](https://blog.google/innovation-and-ai/technology/ai/ai-economy-atlas-december-2026/)
- [New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)
- [Playground is expanding to more countries and languages around the world.](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)
- [Search Live adds new visual responses for your voice conversations.](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)
#### Google Blog
- [How scientists really use AI, according to new data](https://blog.google/innovation-and-ai/technology/ai/ai-science-research-december-2026/)
- [3 things we learned from 60 million AI interactions](https://blog.google/innovation-and-ai/technology/ai/ai-economy-atlas-december-2026/)
- [We’re supporting Georgia’s working forests and building with local timber.](https://blog.google/company-news/outreach-and-initiatives/google-org/georgia-forestry-foundation-mass-timber/)
- [Meet the new Gemini agent, built to stay steps ahead](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent/)
- [The biggest upgrade to Gemini Live yet](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/)
#### Google Developers
- [Tuning evaluation metrics to your agent's domain](https://developers.googleblog.com/tuning-evaluation-metrics-to-your-agents-domain/)
- [Discovery with trust: How we are connecting the agentic web with ARD and AI Catalog](https://developers.googleblog.com/connecting-the-agentic-web-with-ard-and-ai-catalog/)
- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/)
- [Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/)
- [What's new in TensorFlow 2.22](https://developers.googleblog.com/whats-new-in-tensorflow-222/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-16 00:54:41`

#### Indices
- S&P 500: 6,964.68 ▼1.44%
- 台股加權: 36,102.06 ▼2.50%
- 日經 225: 58,198.21 ▼0.83%

### 🏠 台灣房市
> `2026-12-16 00:55:36`

#### AI 分析
**1. 整體趨勢（2026年12月）**
- 房市呈「量縮價穩、高價撐盤」格局：實價登錄高總價案仍集中在雙北精華區與台中重劃區，單價站上每坪45萬以上（換算約每坪150萬）者多為小坪數高單價產品，顯示資金仍偏好核心地段。
- 供給端以租賃市場最活躍（591掛牌以套房、2房為主），買賣端則以「低總價、小坪數、帶車位」為成交主力，高總價大坪數去化放緩。

**2. 值得注意的地區/物件**
- **台中北屯（水湳經貿園區周邊）**：電梯套房、衛浴開窗產品掛牌密集，租補可申請，租賃需求強、投報率相對穩。
- **新莊副都心**：高樓三房車物件釋出，屬重劃區成熟段，適合換屋族卡位。
- **高雄三民（高醫商圈）**：2+1房雙衛開窗，醫療商圈剛需支撐，總價帶親民。
- **台北中正（建國中學、金門街）**：挑高、可租補小宅，學區+捷運雙題材，單價高但抗跌。
- 實價高總價案單價落在每坪27–46萬/㎡（約每坪90–150萬），集中雙北、台中核心，非全面性上漲。

**3. 給自住/投資者建議**
- **自住**：優先選「衛浴開窗、採光、近捷運/學區」的成屋，避開供給量大的重劃區預售案，議價空間約5–10%。
- **投資**：聚焦台中北屯、高雄高醫等「租補可申請+剛需商圈」小坪數產品，租金投報率約3–4%；雙北高單價小宅僅適合長期持有，短線炒作風險高。
- **風險提醒**：高總價大坪數去化慢、貸款成數受限，勿追高；留意央行選擇性信用管制與囤房稅2.0對多屋族的持有成本。

#### 591 最新
- [台中市北屯區后庄七街✨北屯電梯✨衛浴開窗✨採光佳✨水湳✨可租補](https://rent.591.com.tw/rent-detail-22523945.html)
- [台中市西屯區福上巷逢甲健身套房🔆變頻冷暖🔆子母車](https://rent.591.com.tw/rent-detail-22523944.html)
- [台北市中正區三元街建國中學，可租補，採光佳，近捷運，優質住宅](https://rent.591.com.tw/rent-detail-22477569.html)
- [台南市佳里區佳東路安靜宜居/寵物可議/可開夥/享受都市配套](https://rent.591.com.tw/rent-detail-22523943.html)
- [新北市新莊區中央路副都心高樓三房車](https://sale.591.com.tw/sale-detail-21435298.html)
- [台北市中正區金門街溫馨裝潢，可租補，挑高可站，鬧中取靜，優質住宅](https://rent.591.com.tw/rent-detail-22487648.html)
- [高雄市三民區十全一路⭐精選⭐【仰德·悅】高醫商圈質感2+1房｜雙衛浴開窗](https://sale.591.com.tw/sale-detail-21435297.html)
- [花蓮縣花蓮市德安六街市區2房華廈｜七腳川溪畔樺園川景](https://sale.591.com.tw/sale-detail-21435296.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-16 00:55:10`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 122.06 ▼1.26% |
| Market Cap | $2.94T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.03 |
| Beta | 2.32 |
| 52-Week | 119.76 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Top Midday Stories: Nvidia Halts Shipments of Lower-End Chips to China; Oracle Q2 Earnings, Guidance Top Estimates](https://finance.yahoo.com/markets/stocks/articles/top-midday-stories-nvidia-halts-164444039.html) — MT Newswires
- [The S&P 500 Fell 1.1% Monday. Here’s What That Cost a Retiree With $500,000 in an Index Fund](https://finance.yahoo.com/markets/stocks/articles/p-500-fell-1-1-164334192.html) — 24/7 Wall St.
- [Nvidia Just Introduced Buy Now, Pay Later to the AI Boom. That’s Not a Good Sign for Wall Street.](https://finance.yahoo.com/technology/ai/articles/nvidia-just-introduced-buy-now-164109138.html) — 24/7 Wall St.

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 416.00 ▲1.84% |
| Market Cap | $682.27B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 9.95 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Trump Makes His Case for Selling AI Chips to China](https://finance.yahoo.com/technology/ai/articles/trump-makes-case-selling-ai-161201884.html) — 24/7 Wall St.
- [Clinical Breakthrough in Wet AMD Drives Kodiak Sciences’ (KOD) Q3 Outperformance](https://finance.yahoo.com/healthcare/articles/clinical-breakthrough-wet-amd-drives-160627277.html) — Insider Monkey
- [Anthropic Soars 7% on Lockup Day as Oracle Lifts AI: JPMorgan Sees “A Notable but Temporary Overhang”](https://finance.yahoo.com/markets/stocks/articles/anthropic-soars-7-lockup-day-152559793.html) — TIKR

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 426.06 ▼0.50% |
| Market Cap | $3.16T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.72 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Microsoft Corp.’s (MSFT) Azure Growth Driven by Unmet Computing Demand](https://finance.yahoo.com/technology/articles/microsoft-corp-msft-azure-growth-162306375.html) — Insider Monkey
- [Coinbase Launches U.S. Stock Perps, Taking On Traditional Exchange Operators](https://finance.yahoo.com/markets/options/articles/coinbase-launches-u-stock-perps-161300233.html) — CryptoProwl
- [Nonprofit BBB National Programs Board of Directors Elects Two New Board Members and Re-Elects Four Board Members](https://finance.yahoo.com/small-business/articles/nonprofit-bbb-national-programs-board-160900250.html) — PR Newswire

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 266.36 ▼0.09% |
| Market Cap | $3.24T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.82 |
| Beta | 1.20 |
| 52-Week | 262.07 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [There Are 2 Negatives for This AI Stock in Oracle’s Earnings](https://finance.yahoo.com/m/52f84b01-34b9-3872-b16d-8d1b365dd063/there-are-2-negatives-for.html) — Barrons.com
- [BGV Expands Its Investment Scope to Back the Breakout AI Companies Shaping the Enterprise 5.0 Era](https://finance.yahoo.com/technology/ai/articles/bgv-expands-investment-scope-back-160000598.html) — GlobeNewswire

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 254.80 ▲0.60% |
| Market Cap | $2.76T |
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
- [Top Midday Stories: Nvidia Halts Shipments of Lower-End Chips to China; Oracle Q2 Earnings, Guidance Top Estimates](https://finance.yahoo.com/markets/stocks/articles/top-midday-stories-nvidia-halts-164444039.html) — MT Newswires
- [Netflix “Makes Triple the Amount in Profit” Disney Makes From Streaming, per Josh Brown. Can Disney Close the Gap?](https://finance.yahoo.com/markets/stocks/articles/netflix-makes-triple-amount-profit-164231937.html) — TIKR
- [Nvidia Just Introduced Buy Now, Pay Later to the AI Boom. That’s Not a Good Sign for Wall Street.](https://finance.yahoo.com/technology/ai/articles/nvidia-just-introduced-buy-now-164109138.html) — 24/7 Wall St.

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 672.75 ▲2.07% |
| Market Cap | $1.72T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.30 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Nvidia Just Introduced Buy Now, Pay Later to the AI Boom. That’s Not a Good Sign for Wall Street.](https://finance.yahoo.com/technology/ai/articles/nvidia-just-introduced-buy-now-164109138.html) — 24/7 Wall St.
- [There Are 2 Negatives for This AI Stock in Oracle’s Earnings](https://finance.yahoo.com/m/52f84b01-34b9-3872-b16d-8d1b365dd063/there-are-2-negatives-for.html) — Barrons.com
- [S&P 500 wobbles as bank, healthcare losses offset AI gains; Oracle up](https://finance.yahoo.com/markets/stocks/articles/us-stock-futures-oracle-results-124422196.html) — Reuters

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 356.76 ▲1.70% |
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
- [S&P 500 wobbles as bank, healthcare losses offset AI gains; Oracle up](https://finance.yahoo.com/markets/stocks/articles/us-stock-futures-oracle-results-124422196.html) — Reuters
- [Broadcom Is “Taking Some Incremental Share” at Amazon and Google, per an Analyst. Amazon’s Nvidia Order Says Otherwise](https://finance.yahoo.com/technology/ai/articles/broadcom-taking-incremental-share-amazon-150805641.html) — TIKR
- [Chip stocks attempt comeback as Oracle earnings beat lifts AI trade](https://finance.yahoo.com/markets/article/nvidia-edges-higher-as-chip-stocks-attempt-comeback-141649141.html) — Yahoo Finance

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 162.47 ▲3.52% |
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
- [Stock Market Today: Dow Slumps On Hot Inflation Data; Cloudflare Soars On AI Deal (Live Coverage)](https://finance.yahoo.com/m/01175a71-c07d-3d2c-a49f-db8f8b48aa0d/stock-market-today%3A-dow.html) — Investor's Business Daily
- [Happy Holidays! Fuel prices are diving — for now](https://finance.yahoo.com/energy/articles/happy-holidays-fuel-prices-diving-163300513.html) — TheStreet
- [“SoftBank Is Their Own Lehman,” per the RiskReversal Pod. Arm Holders Own the Fallout](https://finance.yahoo.com/markets/stocks/articles/softbank-own-lehman-per-riskreversal-041844318.html) — TIKR

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 180.33 ▲2.53% |
| Market Cap | $415.97B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.65 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Tech’s P/E Has Been “Cut in Half From 32 to 16,” per Schwab’s Liz Ann Sonders. Time to Buy Nvidia?](https://finance.yahoo.com/markets/stocks/articles/tech-p-e-cut-half-143103253.html) — TIKR
- [Open Secure AI Alliance Reaches 300+ Members to Advance Open AI Security](https://finance.yahoo.com/technology/ai/articles/open-secure-ai-alliance-reaches-140000465.html) — PR Newswire
- [Zeta Global, Palantir Expand Partnership to Include Tealium's Data Infrastructure](https://finance.yahoo.com/technology/ai/articles/zeta-global-palantir-expand-partnership-135916196.html) — MT Newswires

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 21.39 ▼0.88% |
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
- [What Is The Biggest Threat To Your Super Micro Stock?](https://finance.yahoo.com/markets/stocks/articles/biggest-threat-super-micro-stock-131649536.html) — Trefis
- [Super Micro Computer, Inc. (SMCI) is Attracting Investor Attention: Here is What You Should Know](https://finance.yahoo.com/markets/stocks/articles/super-micro-computer-inc-smci-130007610.html) — Zacks
- [A Firm Tied to an Alibaba Executive Rented Restricted Nvidia Chips. What That Means for Investors.](https://finance.yahoo.com/markets/stocks/articles/firm-tied-alibaba-executive-rented-113233731.html) — 24/7 Wall St.

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 370.26 ▲2.12% |
| Market Cap | $1.46T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.44 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Tesla wins key EU nod for assisted driving tech, a boost in EV battle](https://finance.yahoo.com/technology/articles/eu-countries-approve-tesla-assisted-104022482.html) — Reuters
- [Buying Tesla “Would’ve Cut Their Earnings per Share Next Year by 60%,” per Jim Chanos. SpaceX Holders Got Lucky](https://finance.yahoo.com/markets/stocks/articles/buying-tesla-ve-cut-earnings-164133692.html) — TIKR
- [Tesla Shares Gain 2.5% as EU Backs Assisted Driving Rollout](https://finance.yahoo.com/markets/stocks/articles/tesla-shares-gain-2-5-162438340.html) — GuruFocus.com

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 639.19 ▼1.42% |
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
- [The $3 Million Retiree and Nvidia’s 48% Plunge: The Exact Nightmare the Wall Street Journal Was Warning About](https://finance.yahoo.com/markets/stocks/articles/3-million-retiree-nvidia-48-160706791.html) — 24/7 Wall St.
- [2 Million Kids Just Got SpaceX Stock in Their Trump Accounts](https://finance.yahoo.com/markets/stocks/articles/2-million-kids-just-got-143352907.html) — 24/7 Wall St.
- [Is The S&P 500's Slip Below Its 52-Week Average A Warning?](https://finance.yahoo.com/markets/stocks/articles/p-500s-slip-below-52-122553857.html) — Trefis

## 🌍 News

### 🌍 World News
> `2026-12-16 00:55:38`

- [Trump says 'it takes two to tango' to end war in Ukraine after Putin addresses G20](https://www.bbc.co.uk/news/articles/c5y4jzjxy7wko?at_medium=RSS&at_campaign=rss)
- [What's at stake as Trump and Xi meet for the fourth time this year?](https://www.bbc.co.uk/news/articles/c6y80zv435k3o?at_medium=RSS&at_campaign=rss)
- [Russia and Ukraine begin largest prisoner exchange of the war](https://www.bbc.co.uk/news/articles/cm4gn138dl9wo?at_medium=RSS&at_campaign=rss)
- [Hope and anguish as Indian miners remain trapped since Sunday](https://www.bbc.co.uk/news/articles/cm2klej1zw49o?at_medium=RSS&at_campaign=rss)
- [Tesla's self-driving system approved for whole of EU](https://www.bbc.co.uk/news/articles/cmd61d5d6dvxo?at_medium=RSS&at_campaign=rss)
- [South Africa's top court strikes down rape law in landmark ruling on consent](https://www.bbc.co.uk/news/articles/ck792p1rv0xyo?at_medium=RSS&at_campaign=rss)
- [Oklahoma town reels after police force quits following violent traffic stop](https://www.bbc.co.uk/news/articles/cm5y15nqgyx4o?at_medium=RSS&at_campaign=rss)
- [Venezuela pardons more than 1,000 people detained over political protests](https://www.bbc.co.uk/news/articles/cq5y1nxd2jkxo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-16 00:55:47`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2026-12-16）

## 【購買優惠】12月入手時機分析

**各通路比較（以公司貨為前提）**

| 通路 | 適合買什麼 | 12月重點 |
|---|---|---|
| **PChome 24h** | 機身、鏡頭、記憶卡 | 雙12檔期尾聲＋年末清倉，刷卡回饋常有 3–8%，注意「24h到貨」但退貨期僅7天 |
| **momo** | 配件、腳架、燈具 | 雙12後仍有「年終感恩」檔，momo幣折抵＋信用卡分期0利率最划算 |
| **光華商場（台北）** | 二手鏡、水貨、議價空間大 | 年底店家衝業績，現金價可談；**務必當場測焦、檢查快門數** |
| **日本代購（Bic Camera / Map Camera）** | 日系鏡頭、富士/索尼機身 | 日圓匯率＋免稅＋折價券，價差常 10–20%；但**無台灣保固**，維修要寄回 |
| **二手（DCView、蝦皮、FB社團）** | 高階機身、老鏡 | 12月是「換機潮」釋出期，選擇多；面交驗機、查快門數、確認盒單 |

**12月實戰建議**
1. **雙12（12/12）已過，但年末清倉才是真低點**——12/25–12/31 店家為清庫存，議價空間最大，尤其光華與實體店。
2. **公司貨 vs 水貨**：機身建議公司貨（保固＋維修），鏡頭可考慮日購（結構簡單、價差大）。
3. **信用卡＋平台回饋疊加**：momo/PChome 常與特定卡別合作，下單前查「當月回饋登錄」。
4. **別在聖誕前最後一週買熱門機**——缺貨溢價；反而**1月初**新機發表前，舊款會再降。

---

##

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-16 00:55:50`

#### AI Tips
# 台灣潛水裝備購買 & 12月實用建議

## 【購買優惠】

**實體店（可試穿、議價空間較大）**
- **台北**：潛水貨倉（Diving Warehouse，信義區）、海人潛水、藍鯨潛水——面鏡、蛙鞋、防寒衣可現場試尺寸，週末常有出清品
- **台中**：潛水主義、海洋潛水——中部往墾丁/小琉球的中繼站，常配合潛店做套裝價
- **高雄/屏東**：墾丁大街周邊多家潛店（如台灣潛水、水世界）——12月淡季，店家願意給「現金價」折扣，防寒衣、BCD 出清多
- **線上**：PChome 24h、momo 的潛水專區（適合買配件、電腦錶）；蝦皮慎選賣家，注意是否為公司貨與保固

**Facebook 社團（二手 & 團購主力）**
- 「潛水裝備買賣交換」「台灣潛水交流團」「潛水二手裝備」——12月是**換季出清高峰**，很多人賣夏季薄防寒衣、舊蛙鞋；買二手 BCD/調節器務必要求「最近一次保養紀錄」與序號照片

**12月季節性提示**
- 12月是台灣潛水**淡季**（東北季風），墾丁、小琉球、綠島潛店客流少 → **議價與套裝折扣空間最大**，也是店家清庫存的時候
- 年底「雙12」電商檔期：電腦錶、防水殼、潛水燈常有 8–9 折，適合買不急用的配件
- 注意：冬季買

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-16 00:55:43`

#### AI Flight Tips — December
# December Flight Deals Guide (from TPE/TSA) — as of Dec 16, 2026

**Japan — Tokyo / Osaka / Sapporo**
Peak season: late Dec (Dec 27–Jan 3) is the priciest; early-mid Dec is shoulder. Book 6–10 weeks ahead normally, but for late-Dec travel you're already late — grab remaining seats now or shift to Jan 5+ for 30–40% savings. Cheapest: Peach, Scoot, Tigerair Taiwan to Tokyo/Osaka (~NT$6–9k round trip off-peak); for Sapporo, fly into Tokyo and take a domestic LCC (Jetstar Japan/Peach) — often cheaper than direct. Watch Peach's "Early Bird" and Scoot flash sales (Tue/Wed drops).

**Thailand — Bangkok / Chiang Mai**
Peak: mid-Dec through New Year (high season, cool weather). Book 4–8 weeks ahead; Chiang Mai fills faster than Bangkok in Dec. Cheapest: VietJet or AirAsia via a Southeast Asia hub, or Thai Lion Air direct promos (~NT$5–7k round trip). Watch AirAsia's "Big Sale" (usually quarterly) and VietJet's 0-baht fare promos — sign up for email alerts.

**Europe — any major city**
December is low/shoulder season except Christmas markets (Dec 1–23) and New Year — fares spike Dec 20–Jan 2. Book 8–12 weeks ahead for winter; if you can fly Jan 10–Feb, fares drop 25–35%. Cheapest: China Airlines/EVA direct to Amsterdam/Frankfurt/Vienna, or Turkish Airlines via Istanbul (often NT$22–28k round trip). Watch EVA's "Winter Escape" and China Airlines early-bird promos; also check Finnair via Helsinki for Northern Europe.

**USA — West Coast / East Coast**
Peak: Dec 18–Jan 3 (holiday rush) — highest fares of the year. Book 8–12 weeks ahead; last-minute Dec fares are brutal. West Coast (LAX/SFO/SEA): EVA/China Airlines direct ~NT$28–38k round trip; East Coast (JFK/EWR): China Airlines direct to JFK or EVA via Seattle, ~NT$35–45k. Cheapest hack: fly to LAX/SFO then a domestic LCC (Southwest/JetBlue) to the East Coast — often NT$5–8k cheaper than a through-fare. Watch EVA/China Airlines "New Year" sales in early Jan for spring travel.

**Egypt — Cairo**
December is peak tourist season (mild weather) — fares and hotels are high. Book 8–12 weeks ahead; little last-minute discounting. No direct TPE–CAI flights: cheapest is Turkish Airlines via Istanbul (~NT$30–38k round trip) or Emirates/Qatar via Gulf hubs (~NT$32–42k). Watch Turkish Airlines' "Winter Sale" and Qatar Airways' frequent promos — both run December sales for spring travel.

**Australia — Sydney / Melbourne**
December is peak (summer holidays, Dec 20–Jan 10 busiest). Book 8–12 weeks ahead; Christmas-week fares are

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-16 00:55:52`

#### 📚 Today's Concept: How to read an earnings report

What it is: An earnings report is a company's quarterly financial disclosure showing revenue, expenses, profit, and cash flow for the past three months, plus guidance for the future. It's the primary source of truth for how a business is actually performing, released after each quarter ends.

Why it matters: Stock prices react violently to earnings because the report reveals whether the company's growth story is holding up. Reading it yourself lets you judge whether a price move is justified rather than following headlines.

Example: A company reports revenue of $2.4B, up 12% year-over-year, but net income fell from $310M to $280M because operating expenses jumped 25%. Free cash flow dropped to $150M from $400M. The headline "revenue beat" looks good, but margins are compressing and cash generation is deteriorating — a warning sign.

Rule of thumb: Always check cash flow from operations against net income; if profit is growing but operating cash flow is shrinking or negative, earnings quality is suspect.

### 🧩 LeetCode Blind 100
> `2026-12-16 00:55:55`

#### 🧩 Blind 100 — 424. Longest Repeating Character Replacement [Sliding Window]
**連結:** https://leetcode.com/problems/longest-repeating-character-replacement/
> 📅 **Today's Daily Challenge:** #2103 Find All Groups of Farmland [Medium] — Tags: Array, Depth-First Search, Breadth-First Search, Matrix — https://leetcode.com/problems/find-all-groups-of-farmland/

# 424. Longest Repeating Character Replacement

**Problem Type:** Sliding Window (variable-size, "at most K replacements")

**Key Insight:** A window is valid iff `window_size - max_frequency_in_window <= k`. The `max_frequency` only needs to be tracked as a running maximum — it never needs to decrease when shrinking, because a stale (too-high) max only makes the window look *more* valid, never less, and we only care about the maximum valid window length seen so far.

**Approach:**
1. Maintain `count[26]` for chars in window `[left, right]`, plus `max_freq`.
2. Expand `right`; update `count` and `max_freq`.
3. While `(right - left + 1) - max_freq > k`, shrink from `left`.
4. Track `ans = max(ans, right - left + 1)`.

**Python3 Solution:**
```python
class Solution:
    def characterReplacement(self, s: str, k: int) -> int:
        count = [0] * 26
        left = max_freq = ans = 0
        for right, ch in enumerate(s):
            idx = ord(ch) - 65
            count[idx] += 1
            max_freq = max(max_freq, count[idx])
            while (right - left + 1) - max_freq > k:
                count[ord(s[left]) - 65] -= 1
                left += 1
            ans = max(ans, right - left + 1)
        return ans
```

**Complexity:** Time O(n) | Space O(1) (26-letter alphabet)

**Blind 100 Note:** Canonical variable-window problem — teaches the "window validity = size − max_freq ≤ k" trick and the "don't shrink max_freq" optimization. Practice alongside: **Longest Substring Without Repeating Characters (3)**, **Minimum Window Substring (76)**, **Permutation in String (567)**, **Max Consecutive Ones III (1004)**, **Fruit Into Baskets (904)**.

**Contest Tips:**
- **Edge cases:** `k >= len(s)` → answer is `len(s)`; all same char; `k = 0` (reduces to longest run).
- **Common mistake:** Decrementing `max_freq` when shrinking — unnecessary and can cause TLE/bugs. The stale max is safe because it only *underestimates* the shrink condition, never over-shrinks past a valid window.
- **Python trick:** `ord(ch) - 65` for uppercase A–Z; use `collections.Counter` only if alphabet is unbounded.
- **Alternative framing:** Instead of `while`, you can use `if` (window never shrinks below best) — same O(n), slightly faster, but `while` is clearer for interviews.
- **Don't confuse** with "at most K distinct" (340/159) — different validity condition.

### 📷 Learning — Photography
> `2026-12-16 00:56:00`

#### 📷 Today's Concept: Color — Complementary Colors in Photography

**What it is:** Complementary colors are opposite pairs on the color wheel (red/cyan, orange/blue, yellow/purple) that create maximum contrast when placed together. When both appear in a frame, each makes the other look more vivid and saturated.

**Why it matters:** It creates instant visual tension and pop — your subject separates from the background without needing shallow depth of field. It's one of the fastest ways to make an image feel deliberate and cinematic.

**How to apply it:**
1. Scout for natural pairs: orange skin tones against blue sky/water, a red jacket against green foliage, warm sunset light against cool shadows.
2. Position your subject so the complementary color fills the background — move yourself, not just them.
3. Expose for the brighter color and let the other sit slightly darker; contrast reads stronger.
4. In post, use HSL to nudge hues toward true opposites (e.g., push teal in shadows, warm the skin) rather than blanket saturation.
5. For video, lock white balance manually so the color relationship stays consistent across shots.

**Sony A7C tip:** Assign a Picture Profile (PP6 or PP7 for video, or Creative Look "VV" for stills) and enable **Focus Magnifier** or **Zebra** to check color separation on the LCD — the A7C's small EVF makes complementary contrast easy to miss. A 35mm f/1.8 or 40mm f/2.5 keeps context while isolating your subject.

**Common mistake:** Saturating everything equally in post — this flattens the contrast. Instead, boost only the two complementary hues and desaturate competing colors so the pair dominates.

### 📚 Learning — Tech
> `2026-12-16 00:55:57`

#### 📚 Today's Concept: Database Connection Pooling

**What it is:** A connection pool is a cache of reusable database connections maintained by the application or a driver, so requests borrow a connection instead of opening a new one each time. Opening a TCP connection plus authentication is expensive (tens of milliseconds), so pooling amortizes that cost across many queries.

**When to use it:** Always, for any server-side app talking to a database over a network — e.g., a Node/Java API handling hundreds of concurrent requests where each request runs 2–3 queries. Without pooling, you'll exhaust DB `max_connections` or drown in handshake latency.

**Example:**
```js
// pg (Node) — pool created once at startup
const pool = new Pool({ max: 20, idleTimeoutMillis: 30000 });

app.get('/users/:id', async (req, res) => {
  const { rows } = await pool.query('SELECT * FROM users WHERE id=$1', [req.params.id]);
  res.json(rows[0]);
});
```

**Gotcha:** Sizing the pool wrong. A common mistake is setting `max` too high ("more connections = faster") — it causes DB contention and context-switching overhead. Rule of thumb: `pool_size ≈ (CPU cores × 2) + effective_spindles`, and remember each app instance multiplies that against the DB's connection limit. Also: always release/return connections (use `try/finally` or `with`), or you'll leak the pool and hang requests.

### 🎬 Learning — YouTube
> `2026-12-16 00:56:02`

#### 🎬 今日主題：剪輯 — End Screen 和 Cards 的策略性放置
**類別：** 剪輯

**是什麼：** End Screen 是影片最後 20 秒的互動區塊，可放訂閱、下一支影片、播放清單；Cards 是片中隨時彈出的導流小卡。兩者都是把觀眾「留在頻道內」的免費工具。

**為什麼重要：** 新手流量少，與其追新觀眾，不如讓看完的人多點一支；End Screen 能把單次觀看變成連看 2-3 支，直接拉高觀看時數與訂閱轉換。

**怎麼做：**
1. 先規劃「下一支看什麼」：拍片時就想好系列順序（如 A7C 開箱 → 設定教學 → 實拍 Vlog）。
2. End Screen 留最後 15-20 秒，放 1 個「推薦影片」+ 1 個訂閱按鈕，不要塞滿。
3. 推薦影片選「同主題、長度相近」的，別推完全不相關的。
4. Cards 放在觀眾最想了解更多的那刻（例如提到某鏡頭時彈出該鏡頭評測）。
5. 用 YouTube 數據看 End Screen 點擊率，低於 3% 就換推薦影片。

**新手常犯的錯：** 把 End Screen 放在還有講話的畫面上，導致遮住字幕或臉。避免：最後 20 秒改成定格畫面或 B-roll，再放元素。

**延伸 idea：** 拍「A7C 新手 3 個必改設定」，片尾 End Screen 直接導向「A7C 實拍 Vlog 第一集」，做成系列連看。
