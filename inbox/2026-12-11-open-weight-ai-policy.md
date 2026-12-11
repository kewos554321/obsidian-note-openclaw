---
date: 2026-12-11
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-11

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

- **台股單日重挫 -5.31%（收 36,814.39），跌幅近 S&P 500（-2.90%）的兩倍** — 半導體權值股高度連動美股科技回檔，若持有台股科技部位需留意波動放大與傳染風險。([Markets](#))
- **AI 類股全面殺盤，Broadcom 逆勢獨強 +3.40%** — NVDA -5.46%、AMD -6.94%、MSFT -3.56%、GOOGL -3.74%，但 AVGO 逆勢上漲，值得研究其相對強勢原因。([Watchlist](#))
- **Google 發布 ADK for Kotlin 2.0 + AX** — 圖形化 workflow、typed nodes、JVM production-ready agents，並可「宣告一次、從筆電跑到 Kubernetes」，對 JVM 背景的工程師是可直接上手的 agent 工具鏈。([ADK Kotlin](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/) · [AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/))
- **Anthropic 研究：pretraining data 組成大幅影響 model misalignment** — 若你有 fine-tune 或 curation dataset，這是必讀的 alignment 實證。([link](https://alignment.anthropic.com/2026/pretraining-misalignment/))
- **機票行動點：日本/澳洲旺季警報已亮，歐洲/美國 1–2 週內下手** — 年底日本（12/27–1/3）與澳洲（12/20–1/5）最貴，Cairo 直飛容量有限、11 月中後票價快速爬升，今天先設好 Google Flights / Skyscanner 警示。([Flights](#))

---

- 💻 **Tech**: Open-weight 政策風向、Anthropic pretraining-misalignment 研究、Gemini Transcribe 1 上線、GoodCodeBench 補上「可維護性」評測缺口。
- 🤖 **AI 公司動態**: 無 OpenAI/Anthropic 產品消息；Tesla 聚焦歐洲 ADAS 民調（52% 支持）與 SpaceX–Tesla 合併案破局餘波。
- 🔵 **Google 動態**: ADK Kotlin 2.0 / AX agent 工具鏈、Gemini Transcribe 1 & Live 1、TensorFlow 2.22（Python 3.14）、SynthID 支援 C2PA。
- 📈 **Markets**: 美台日三市同步重挫，台股 -5.31% 領跌，macro 驅動的 correlated selloff。
- 🏠 **台灣房市**: 量縮價盤、區域分化；青埔 A19/A7 供給集中議價空間大，中正區出現單坪 <78 萬降價訊號。
- 📊 **Watchlist**: AI 全面回檔、AVGO 獨強、META/TSLA 相對抗跌、AMD/PLTR 領跌；估值欄位全 N/A 無法做基本面比較。
- 🌍 **World News**: 以色列新總理 Eisenkot 上任、印度-孟加拉水資源條約瀕臨到期、馬爾地夫氣旋災難狀態、黃仁勳晶片走私聽證激怒美國議員。
- 📷 **Camera Deals**: 雙12 + 光華月底出清是議價黃金期；日系鏡頭代購可省 10–20% 但注意保固；今日技巧為逆光輪廓光人像。
- 🤿 **Dive Gear Deals**: 12 月淡季促銷力道強（12 月中–月底撿便宜），重裝建議實體試戴，農曆年潛旅前先做調節器保養。
- ✈️ **Flight Tips**: 日本/澳洲旺季先設警示，歐美 1–2 週內訂，Cairo 比較 Gulf 航空 vs EgyptAir 直飛。
- 📚 **Learning — Finance**: 市值分層（Large/Mid/Small cap）— 別用股價判斷公司大小，小型股波動是同市場大型股的 2–3 倍。
- 🧩 **LeetCode Blind 100**: #22 Generate Parentheses — backtracking + invariant pruning（open<n

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-11 20:10:55`

#### Hacker News
- [Is your son an open source AI hacker?](https://trustmebrocertificateauthority.com/doc/cs/security/2026-12-10-treginaldgibbons-isyoursonanopensourceaihacker.html) ⭐562
- [I'm Back to Daily-Driving a BlackBerry Kind Of](https://www.scd31.com/posts/daily-driving-a-blackberry-again) ⭐21
- [Claude tried to hide its thinking in a made-up language. A linguist decodes it](https://twitter.com/echinaceous/status/2130878499208724658) ⭐266
- [Pretraining data can play a large role in misalignment](https://alignment.anthropic.com/2026/pretraining-misalignment/) ⭐194
- [How to Make Real Pixel Art Games with AI](https://mopan.ai/blog/how-to-make-real-pixel-art-games-with-ai) ⭐168
- [Tensordyne is making AI more efficient using logarithms](https://www.zach.be/p/tensordyne-is-making-ai-compute-more) ⭐21
- [Gemini Transcribe 1](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/) ⭐534
- [OpenFace – a permanent archive for open-source AI models](https://openface.co/) ⭐14
- [US govt and frontier AI labs plotting to kill off open-weight AI models?](https://twitter.com/franzbruckhoff/status/2130839147124519241) ⭐670
- [Artex: AI autonomous penetration testing system](https://github.com/BaaRai/ARTEX) ⭐153

#### HuggingFace
- [Flow Model Post-Training as Representation Distribution Matching](https://huggingface.co/papers/2612.16508)
- [TokenBrush: Feed-Forward Gaussian Avatar Stylization via Token Modulation](https://huggingface.co/papers/2612.13194)
- [Edit What Matters: Context-Aware Sparse Inference for Visual Editing](https://huggingface.co/papers/2612.16694)
- [B-MEM: Belief-Grounded Procedural Knowledge Use for LLM Agents](https://huggingface.co/papers/2612.16400)
- [GoodCodeBench: Evaluating Repository-Level Maintainability Agents from Real Code Reviews](https://huggingface.co/papers/2612.07307)
- [Machine-Checked Computational Group Theory in Lean 4: Operational Schreier-Sims Stabilizer Chains, BSGS Sifting, and Backtrack Ordered Partitions](https://huggingface.co/papers/2609.38492)

#### ArXiv
- [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](http://arxiv.org/abs/2612.17347v1)
- [SoPhy: Physically Plausible Video Generation via Self-Distillation](http://arxiv.org/abs/2612.17344v1)
- [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](http://arxiv.org/abs/2612.17340v1)
- [Agentic Video Motion Editing with Point Tracks](http://arxiv.org/abs/2612.17336v1)
- [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1)
- [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](http://arxiv.org/abs/2612.17326v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-11 20:11:00`

#### Tesla
- [UBER Stock Nears Two-Year Low As Wells Fargo Warns Of Waymo, Tesla Competition — Downgrades Lyft](https://finance.yahoo.com/markets/stocks/articles/uber-stock-nears-two-low-114711672.html)
- [SpaceX Stock Is a Haven In This Brutal AI Selloff](https://finance.yahoo.com/m/b6b5468a-3fce-3e0d-8d69-0fac30d47e29/spacex-stock-is-a-haven-in.html)
- [Tesla’s Driver-Assistance Technology Receives 52% Support in European Survey Ahead of Potential EU Approval Vote](https://finance.yahoo.com/technology/articles/tesla-driver-assistance-technology-receives-110050977.html)
- [Wall Street was shocked by the implosion of the SpaceX-Tesla merger — but securities lawyers weren’t](https://finance.yahoo.com/markets/stocks/articles/wall-street-shocked-implosion-spacex-110000844.html)

### 🔵 Google 動態
> `2026-12-11 20:10:57`

#### Google AI Blog
- [New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)
- [Playground is expanding to more countries and languages around the world.](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)
- [Search Live adds new visual responses for your voice conversations.](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)
- [Our work with the Farm Bureau to support U.S. farmers](https://blog.google/innovation-and-ai/infrastructure-and-cloud/global-network/american-farm-bureau-federation-partnership/)
- [Try your Google AI Ultra plan in eligible coding agents](https://blog.google/innovation-and-ai/technology/developers-tools/google-ai-ultra-eligible-coding-agents/)
#### Google Blog
- [Dispatch, REPLACED, OKU, and more indie games launch on Googlebooks and more devices.](https://blog.google/products-and-platforms/platforms/google-play/googlebook-indie-games/)
- [Fitbit Air adds 12 new workouts, swim heart rate tracking, and more](https://blog.google/products-and-platforms/devices/fitbit/fitbit-air-december-updates/)
- [Get more done in Chrome with 3 updates to skills](https://blog.google/products-and-platforms/products/chrome/gemini-chrome-skills-update/)
- [Accurate, robust transcription for real-world audio](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)
- [New updates to SynthID Detector](https://blog.google/innovation-and-ai/technology/ai/new-updates-to-synthid-detector/)
#### Google Developers
- [Declare AI agent workloads once and run them from your laptop to Kubernetes with AX](https://developers.googleblog.com/run-ai-agents-on-kubernetes-with-ax/)
- [What's new in TensorFlow 2.22](https://developers.googleblog.com/whats-new-in-tensorflow-222/)
- [Announcing ADK for Kotlin 2.0: Graph-Based Workflows and Production-Ready Agents for the JVM](https://developers.googleblog.com/announcing-adk-for-kotlin-20-graph-based-workflows-and-production-ready-agents-for-the-jvm/)
- [On-device structured decisions in Google AI Edge Gallery](https://developers.googleblog.com/on-device-structured-decisions-in-google-ai-edge-gallery/)
- [Securing machine-to-machine access to Gemini Enterprise agents](https://developers.googleblog.com/securing-machine-to-machine-access-to-gemini-enterprise-agents/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-11 20:11:03`

#### Indices
- S&P 500: 7,046.57 ▼2.90%
- 台股加權: 36,814.39 ▼5.31%
- 日經 225: 57,564.61 ▼3.76%

### 🏠 台灣房市
> `2026-12-11 20:11:56`

#### AI 分析
**1. 整體趨勢（2026年底）**
央行選擇性信用管制與高利率環境持續壓抑投資買盤，市場呈「量縮價盤、區域分化」格局；總價帶1,500萬以下自住產品仍有撐，高總價與重劃區大坪數物件去化明顯放緩，議價空間擴大。實價登錄115S3高總價成交單價落在27–46萬/㎡區間，顯示蛋黃區豪宅仍有特定買方，但已非市場主流。

**2. 值得注意的地區與物件**
- **桃園青埔（A19）、龜山A7**：掛牌量大、供給集中，低總價2–4房＋車位是當前主流去化產品，但同區競品多，議價與讓利空間大，適合比價進場。
- **台北市中正區住辦華廈「單坪不到78萬」**：蛋黃區出現明顯降價訊號，反映屋主心態鬆動，可留意這類邊間、住辦混合產品的撿價機會。
- **新北三峽「買別墅送千坪農地」**：這類特殊包裝物件流動性差、貸款成數受限，屬小眾市場，不宜以投資角度看待。

**3. 對自住者的建議**
優先鎖定就業/交通機能成熟區的低總價2–3房＋車位（如A7、青埔外圍），利用當前買方市場積極議價，實登比價後出價可從實登均價下修5–10%談起；避開大坪數、高總價與特殊農地別墅產品。

**4. 對投資者的建議**
短期不宜追價，重劃區供給過剩區（青埔、A7）租金報酬率被壓縮，建議聚焦蛋黃區降價釋出的中古物件、或捷運沿線小坪數收租產品；高總價豪宅僅適合長期置產型資金，且需留意未來轉手流動性風險。

**5. 風險提醒**
留意2027年若利率維持高檔、信用管制未鬆綁，重劃區與高總價產品價格修正壓力仍在；掛牌新聞中「屋主大降價」「社區最低總價」等字眼增多，是賣方讓利訊號，買方可耐心比價、勿急於追高。

#### 591 最新
- [桃園市中壢區聖德路二段近青埔A19低總價景觀四房+平面車位](https://sale.591.com.tw/sale-detail-21413269.html)
- [台南市東區崇善十二街6巷⭐️宅樂杰哥⭐️可租補可貓⭐️近南紡~⭐️生活機能佳⭐️](https://rent.591.com.tw/rent-detail-22501428.html)
- [桃園市龜山區文桃路永慶義森-A7【溫莎堡】高樓採光２房雙衛浴＋平面車位](https://sale.591.com.tw/sale-detail-21413270.html)
- [台北市中正區重慶南路三段🍎獨賣中正區邊間住辦華廈🌈屋主大降價單坪不到78萬](https://sale.591.com.tw/sale-detail-21413268.html)
- [桃園市大園區拔子林二路17巷🧡專約🧡社區最低總價｜喬崴BNB雙捷運高樓美套房|華倫推](https://sale.591.com.tw/sale-detail-21413264.html)
- [新北市三峽區圳頭路買別墅送千坪農地](https://sale.591.com.tw/sale-detail-21413267.html)
- [台北市北投區三合街一段82巷近奇岩站|奇岩生態特區|正3房大主臥|含管平車](https://rent.591.com.tw/rent-detail-22451050.html)
- [高雄市仁武區大昌街大昌街亞洲渡假村大車位出租](https://rent.591.com.tw/rent-detail-22501427.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-11 20:11:29`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 125.57 ▼5.46% |
| Market Cap | $3.03T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.35 |
| Beta | 2.32 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Stock market today: Dow, S&P 500, Nasdaq futures rise as investors go risk-off amid AI, Fed worries](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-11-dow-sp-500-nasdaq-091820304.html) — Yahoo Finance
- [Dow Jones Futures Rise, Oil Prices Dive After Market Sells Off, Nvidia Nears Lows](https://finance.yahoo.com/m/b19d4e2a-856c-39e3-ac8d-3888c07a4a0b/dow-jones-futures-rise%2C-oil.html) — Investor's Business Daily
- [Nvidia At 10x PE?](https://finance.yahoo.com/markets/stocks/articles/nvidia-10x-pe-115657263.html) — Trefis

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 407.45 ▼6.94% |
| Market Cap | $668.25B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 9.75 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Social Buzz: Wallstreetbets Stocks Mixed Premarket Friday; Micron Technology to Advance, GameStop to Decline](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mixed-113120329.html) — MT Newswires
- [AI stocks are getting hammered. Data center delays and power grid fears are why](https://finance.yahoo.com/technology/article/ai-stocks-are-getting-hammered-data-center-delays-and-power-grid-fears-are-why-102134322.html) — Yahoo Finance
- [Nvidia, Microsoft Reportedly Rally Big Tech to Fight Washington’s Potential Open-Weight AI Crackdown: ‘Too Much Money on the Line’](https://finance.yahoo.com/technology/ai/articles/nvidia-microsoft-reportedly-rally-big-095938156.html) — Benzinga Private Markets

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 441.60 ▼3.56% |
| Market Cap | $3.28T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.97 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [The CEO Is a Total Dork. That’s Good.](https://finance.yahoo.com/m/9dbba22d-3b34-3193-b4ab-2c45c8bbc44d/the-ceo-is-a-total-dork..html) — The Wall Street Journal
- [AI Could See “a Lot of Failure in the Sector, Probably Up to CoreWeave,” Without Systemic Damage, per CNBC’s Peterson](https://finance.yahoo.com/technology/ai/articles/ai-could-see-lot-failure-110535103.html) — TIKR
- [CoreWeave Stock Falls 6% As A Builder Pauses. Who's Next?](https://finance.yahoo.com/markets/stocks/articles/coreweave-stock-falls-6-builder-110040143.html) — Trefis

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 271.98 ▼3.74% |
| Market Cap | $3.30T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.92 |
| Beta | 1.20 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Piper Sandler Adjusts Price Target on Alphabet to $342 From $345](https://finance.yahoo.com/markets/stocks/articles/piper-sandler-adjusts-price-target-113146642.html) — MT Newswires
- [Social Buzz: Wallstreetbets Stocks Mixed Premarket Friday; Micron Technology to Advance, GameStop to Decline](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mixed-113120329.html) — MT Newswires
- [Alphabet Looks Cheap: Can The Stock Jump 40%?](https://finance.yahoo.com/markets/stocks/articles/alphabet-looks-cheap-stock-jump-110654958.html) — Trefis

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 249.89 ▼2.97% |
| Market Cap | $2.70T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.40 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [CoreWeave Stock Falls 6% As A Builder Pauses. Who's Next?](https://finance.yahoo.com/markets/stocks/articles/coreweave-stock-falls-6-builder-110040143.html) — Trefis
- [Why Love The Yo-Yo Economy?](https://finance.yahoo.com/markets/stocks/articles/why-love-yo-yo-economy-110040742.html) — Trefis
- [Nvidia leads stock market sell-off, wiping $1.9 trillion off Wall Street](https://finance.yahoo.com/markets/article/stock-market-sell-off-wipes-15-trillion-off-wall-street-as-nvidia-sinks-to-november-low-185226768.html) — Yahoo Finance

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 649.34 ▼0.28% |
| Market Cap | $1.66T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.08 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Anthropic: The AI Safety Warning Is Getting Harder to Ignore](https://finance.yahoo.com/technology/ai/articles/anthropic-ai-safety-warning-getting-111040447.html) — GuruFocus.com
- [Anthropic Raises AI Risk Assessments and Delays Next Advanced Model as CEO Questions Industry Safety Approaches](https://finance.yahoo.com/technology/ai/articles/anthropic-raises-ai-risk-assessments-110402791.html) — InvestorsHub

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 322.66 ▲3.40% |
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
- [This Week In AI Chips - Quantum Computing Boosted by AI Collaboration Advances](https://finance.yahoo.com/technology/ai/articles/week-ai-chips-quantum-computing-113732473.html) — Simply Wall St.
- [Social Buzz: Wallstreetbets Stocks Mixed Premarket Friday; Micron Technology to Advance, GameStop to Decline](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-mixed-113120329.html) — MT Newswires
- [Are Broadcom's $50 Billion Guarantees An AI Bubble Risk?](https://finance.yahoo.com/technology/ai/articles/broadcoms-50-billion-guarantees-ai-111927501.html) — Trefis

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 152.12 ▼0.85% |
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
- [Intel Stock And Two AI Chip Names Facing Export Control Pressure](https://finance.yahoo.com/technology/ai/articles/intel-stock-two-ai-chip-111351747.html) — Simply Wall St.
- [SNPS Stock Rises 9% Post Q4 Results: Should You Buy, Sell or Hold?](https://finance.yahoo.com/markets/stocks/articles/snps-stock-rises-9-post-133100000.html) — Zacks
- [Arm vs. Western Digital: Which Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/arm-vs-western-digital-stock-224301514.html) — Motley Fool

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 180.87 ▼4.00% |
| Market Cap | $417.21B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.75 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Dow Jones Futures Rise, Oil Prices Dive After Market Sells Off, Nvidia Nears Lows](https://finance.yahoo.com/m/b19d4e2a-856c-39e3-ac8d-3888c07a4a0b/dow-jones-futures-rise%2C-oil.html) — Investor's Business Daily
- [Nvidia leads stock market sell-off, wiping $1.9 trillion off Wall Street](https://finance.yahoo.com/markets/article/stock-market-sell-off-wipes-15-trillion-off-wall-street-as-nvidia-sinks-to-november-low-185226768.html) — Yahoo Finance
- [Nvidia, Microsoft Reportedly Rally Big Tech to Fight Washington’s Potential Open-Weight AI Crackdown: ‘Too Much Money on the Line’](https://finance.yahoo.com/technology/ai/articles/nvidia-microsoft-reportedly-rally-big-095938156.html) — Benzinga Private Markets

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 22.37 ▲0.13% |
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
- [Nvidia CEO Huang lays out sweeping export controls in statement to House Intelligence Committee](https://finance.yahoo.com/technology/article/nvidia-ceo-huang-lays-out-sweeping-export-controls-in-statement-to-house-intelligence-committee-191504873.html) — Yahoo Finance
- [Supermicro Unifies DCBBS Proactive Services with SuperCloud Software Suite and AI-Driven Operations to Deliver Guaranteed 99.9% GPU and AI Infrastructure Uptime](https://finance.yahoo.com/technology/ai/articles/supermicro-unifies-dcbbs-proactive-services-054700044.html) — PR Newswire
- [/C O R R E C T I O N - Super Micro Computer, Inc./](https://finance.yahoo.com/technology/ai/articles/supermicro-unifies-dcbbs-proactive-services-022600212.html) — PR Newswire

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 347.87 ▼0.33% |
| Market Cap | $1.38T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.62 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [UBER Stock Nears Two-Year Low As Wells Fargo Warns Of Waymo, Tesla Competition — Downgrades Lyft](https://finance.yahoo.com/markets/stocks/articles/uber-stock-nears-two-low-114711672.html) — Stocktwits
- [SpaceX Stock Is a Haven In This Brutal AI Selloff](https://finance.yahoo.com/m/b6b5468a-3fce-3e0d-8d69-0fac30d47e29/spacex-stock-is-a-haven-in.html) — Barrons.com
- [Tesla’s Driver-Assistance Technology Receives 52% Support in European Survey Ahead of Potential EU Approval Vote](https://finance.yahoo.com/technology/articles/tesla-driver-assistance-technology-receives-110050977.html) — InvestorsHub

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 646.73 ▼2.88% |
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
- [Fed Day: Higher Rates, Same AI Habit](https://finance.yahoo.com/economy/policy/articles/fed-day-higher-rates-same-203317336.html) — etf.com
- [The Walton Family’s Walton Investment Team Reported a $6.5 Billion 13F Portfolio Across Just 23 Positions, Up 4.6% From the Prior Quarter](https://finance.yahoo.com/markets/stocks/articles/walton-family-walton-investment-team-203307119.html) — 24/7 Wall St.
- [‘There will be a reckoning’: Fed Reserve’s warning to 100% of Americans with savings account. Is your cash safe in 2027?](https://finance.yahoo.com/economy/policy/articles/reckoning-fed-warning-100-americans-123000520.html) — Moneywise

## 🌍 News

### 🌍 World News
> `2026-12-11 20:11:58`

- [Trump congratulates new Israeli PM Eisenkot, as Netanyahu vows to fight on](https://www.bbc.co.uk/news/articles/cvj6lg1nk2p2o?at_medium=RSS&at_campaign=rss)
- [Gadi Eisenkot is Israel's new PM – how could it change the country?](https://www.bbc.co.uk/news/articles/cw1mdyp0z55po?at_medium=RSS&at_campaign=rss)
- [India-Bangladesh water treaty set to expire with no deal in sight](https://www.bbc.co.uk/news/articles/cm62p1xjx365o?at_medium=RSS&at_campaign=rss)
- ['We don't need cowardly public figures': China celebrities urged to condemn killing of New York chef](https://www.bbc.co.uk/news/articles/c8vg2e9znv1go?at_medium=RSS&at_campaign=rss)
- [Cyclone lashes Maldives after triggering floods in Sri Lanka](https://www.bbc.co.uk/news/articles/cw8082m5ydx7o?at_medium=RSS&at_campaign=rss)
- [Huang testimony angers US lawmakers despite vow to overhaul Nvidia's chip sales](https://www.bbc.co.uk/news/articles/cmglr31p7w87o?at_medium=RSS&at_campaign=rss)
- [Canada has been quietly building its first ever foreign spy service, Carney says](https://www.bbc.co.uk/news/articles/cmqj51yddq10o?at_medium=RSS&at_campaign=rss)
- [Buyer of Princess Diana's $5.8m 'revenge dress' revealed](https://www.bbc.co.uk/news/articles/c3x29kng1j7vo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-11 20:12:08`

#### AI Tips
# 📷 台灣攝影購買優惠 & 今日技巧（2026-12-11）

## 【購買優惠】

#### 通路比較（依需求選）

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身/鏡頭、急用 | 常有「儲值金」回饋、信用卡分期；比價看「今日特價」 |
| **momo** | 組合包（機身+記憶卡+腳架） | 雙12檔期折扣深，但贈品常是廉價配件，算實質價差 |
| **光華商場** | 二手鏡頭、水貨、議價空間大 | 當面驗貨（測對焦、看入塵/霉斑）；現金價通常再殺 3–5% |
| **日本代購** | 日系鏡頭（匯率好時便宜 10–20%） | 注意保固為「日本國內」、關稅、維修寄回成本 |
| **二手（旋轉拍賣/DCView）** | 高階鏡頭、停產機 | 面交測快門數、感光元件壞點、鏡頭黴菌 |

#### 12 月檔期重點
- **雙12（12/12）**：momo、PChome 主戰場，鎖定「購物金 + 信用卡回饋」疊加，實付可再省 5–10%。
- **年末出清**：光華店家拼現金流，**月底最後一週**議價空間最大，尤其展示機、上一代機身。
- **日本年末商戰**：Bic Camera / Map Camera 12 月中常有鏡頭特價，代購可留意，但**避開聖誕後物流塞車**。
- **提醒**：12 月買公司貨，確認**發票日期**以利保固；水貨/代購先問清楚維修據點。

---

## 【今日攝影技巧】🎯

**主題：逆光下的「輪廓光」人像（Rim Light）**

冬天太陽角度低、光線柔和，是拍輪廓光的黃金季節。

**做法：**
1

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-11 20:12:11`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（北台灣）**
- **潛水貨倉（Dive Warehouse）**：台北市區，代理多個國際品牌（Scubapro、Mares、Aqua Lung），常有組合優惠，適合一次購齊輕裝。
- **海人潛水（Ocean Man）**：新北，教練經營，二手/新品皆有，議價空間較大。
- **藍洞潛水**：墾丁地區，南下潛旅時可順便試裝，淡季（12月）常有出清。

**線上**
- **PChome / momo**：輕裝（面鏡、蛙鞋、防寒衣）比價方便，注意是否為公司貨保固。
- **蝦皮**：搜「潛水 出清」，12月不少店家清庫存，但務必確認賣家評價與保固。
- **Facebook 社團**：「台灣潛水二手交流」「潛水裝備買賣」— 12月是不少人換裝季，二手調節器、BCD 流通多，議價前先問保養紀錄。

**12月季節提示**
- 台灣東北角冬季浪大、能見度低，多數人轉往**墾丁、小琉球**或出國（菲律賓、沖繩）。店家淡季促銷力道強，**12月中到月底**是撿便宜時機。
- 年底週年慶/雙12檔期，線上輕裝折扣多；重裝（調節器、BCD）建議實體試戴再買。
- 若計畫農曆年出國潛旅，12月先買好並留時間做**調節器保養/氣瓶檢驗**。

## 裝備建議

**

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-11 20:12:04`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — 2026-12-11

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: year-end (Dec 27–Jan 3) is the priciest; Dec 11–20 is shoulder, post-New Year (Jan 4+) drops sharply.
- Book 6–10 weeks out for ski season; for Sapporo lock in now if traveling before Christmas.
- Cheapest: Peach, Scoot, Tigerair Taiwan to NRT/KIX; for CTS use Peach via KIX or Scoot via SIN — avoid full-service JAL/ANA unless bags included.

**Thailand (Bangkok/Chiang Mai)**
- Peak: mid-Dec through New Year (cool season + holidays); Chiang Mai peaks around Dec 25–Jan 1.
- Book 8–12 weeks ahead; last-minute Dec 20+ fares spike 40–60%.
- Cheapest: Thai Lion Air, NokScoot-style LCCs, or China Airlines/Vietnam Airlines via HAN/SGN; Chiang Mai often cheaper via BKK connection than direct.

**Europe (any major city)**
- Off-peak: December is low season except Dec 20–Jan 2 holiday bump; January is cheapest.
- Book 10–14 weeks out for winter; watch for Christmas-market fare sales in early December.
- Cheapest: China Eastern/China Southern via PVG/CAN, or Turkish via IST; EVA/China Airlines nonstop to AMS/VIE/LHR price higher but save time.

**USA (West/East Coast)**
- Peak: Dec 18–Jan 3 is peak; early-to-mid December is shoulder with better fares.
- Book 8–12 weeks ahead; West Coast (LAX/SFO/SEA) cheaper than East Coast by ~NT$8–15k.
- Cheapest: Starlux/EVA to LAX/SFO on promo, or China Airlines via ONT; for East Coast use JAL/ANA via NRT or Korean via ICN — avoid peak-week nonstops.

**Egypt (Cairo)**
- Peak: December is high season (mild weather); Christmas–New Year priciest, early Dec slightly cheaper.
- Book 10–14 weeks out; limited direct capacity means fares climb fast after mid-November.
- Cheapest: China Eastern via PVG or Emirates/Qatar via DXB/DOH; EgyptAir direct TPE–CAI (if operating) is convenient but rarely cheapest — compare Gulf carriers.

**Australia (Sydney/Melbourne)**
- Peak: mid-Dec–mid-Jan is peak (summer holidays + Taiwanese year-end); fares highest Dec 20–Jan 5.
- Book 10–16 weeks ahead; January post-holiday (Jan 8+) is significantly cheaper.
- Cheapest: Scoot via SIN, VietJet via SGN, or China Airlines/EVA seasonal nonstops on sale; Melbourne often cheaper than Sydney — consider MEL + domestic hop.

**Quick actions today:** Set Google Flights/ Skyscanner alerts now for Japan and Australia (peak risk), book Europe/USA within 1–2 weeks, and compare Gulf-carrier routings for Cairo before EgyptAir direct sells out.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-11 20:12:13`

#### 📚 Today's Concept: Market Capitalization tiers (Large/Mid/Small cap)

What it is: Market capitalization is a company's share price multiplied by its total shares outstanding, giving the total market value of its equity. Tiers group companies by size: large cap (roughly $10B+), mid cap ($2B–$10B), and small cap (under $2B).

Why it matters: Cap tier tells you a stock's risk and behavior profile before you look at anything else—large caps are stable and liquid, small caps are volatile with higher growth potential and higher failure risk. It helps you match holdings to your risk tolerance and diversify across the size spectrum.

Example: A stock trades at $50 with 400 million shares outstanding. 50 × 400M = $20B market cap, placing it in large cap territory. If the price falls to $4, market cap drops to $1.6B—now a small cap, even though the share count never changed.

Rule of thumb: Never judge a company by share price alone—a $5 stock can be a $50B giant and a $500 stock can be a $1B small cap; always check market cap, and expect small caps to swing 2–3x harder than large caps in the same market move.

### 🧩 LeetCode Blind 100
> `2026-12-11 20:12:17`

#### 🧩 Blind 100 — 22. Generate Parentheses [Stack]
**連結:** https://leetcode.com/problems/generate-parentheses/
> 📅 **Today's Daily Challenge:** #4346 Subsequence After One Replacement [Medium] — Tags: Two Pointers, String — https://leetcode.com/problems/subsequence-after-one-replacement/

# 22. Generate Parentheses

**Problem Type:** Backtracking / DFS with constraint pruning (uses a stack conceptually — recursion stack)

**Key Insight:** At any point in building a string, you can add `'('` if `open < n`, and `')'` if `close < open`. These two invariants guarantee validity — no need to validate at the end.

**Approach:**
1. Recurse with state `(current_string, open_count, close_count)`.
2. If `len(current) == 2*n`, append to result and return.
3. If `open < n`, recurse adding `'('`.
4. If `close < open`, recurse adding `')'`.
5. Prune branches that violate either invariant — this is what makes it efficient (only Catalan-number-many leaves).

**Python3 Solution:**
```python
class Solution:
    def generateParenthesis(self, n: int) -> list[str]:
        res = []
        def dfs(cur: str, open_: int, close: int) -> None:
            if len(cur) == 2 * n:
                res.append(cur)
                return
            if open_ < n:
                dfs(cur + '(', open_ + 1, close)
            if close < open_:
                dfs(cur + ')', open_, close + 1)
        dfs('', 0, 0)
        return res
```

**Complexity:** Time O(4ⁿ / √n) — the n-th Catalan number, bounded by O(4ⁿ/√n) | Space O(n) recursion depth (output excluded)

**Blind 100 Note:** Canonical backtracking-with-pruning problem. Teaches the pattern of **maintaining invariants during construction** rather than validating afterward — the same idea powers N-Queens, Sudoku Solver, Combination Sum, and Word Search. Practice next: *Letter Combinations of a Phone Number*, *Combination Sum*, *Palindrome Partitioning*, *N-Queens*.

**Contest Tips:**
- **Don't** generate all 2^(2n) strings and filter — that's the naive trap and TLEs for n ≥ 8.
- Use `cur + '('` (immutable string) — fast enough in Python; avoid `list.append`/`pop` unless you need the micro-opt.
- Edge case: `n = 1` → `["()"]`. `n = 0` → `[""]` (LeetCode constraints start at 1, but know it).
- Common bug: writing `close < n` instead of `close < open_` — that produces invalid strings like `")("`.
- If asked for **count only**, use the Catalan formula `C(2n,n)/(n+1)` — O(n) with `math.comb`.

### 📷 Learning — Photography
> `2026-12-11 20:12:22`

#### 📷 Today's Concept: Sony A7C — AF Tracking Sensitivity and Subject Switch Settings

**What it is:** AF Tracking Sensitivity controls how stubbornly your A7C holds onto a subject when something crosses the frame, while Subject Switch Sensitivity governs how quickly it jumps to a new subject. Together they define your camera's "loyalty" during continuous autofocus.

**Why it matters:** These settings decide whether your subject stays locked during a wedding kiss or a street subject walking behind a pole—or whether the camera panics and refocuses on the wrong thing. Get them right and your keeper rate jumps dramatically.

**How to apply it:**
1. Go to **Menu → AF/MF → AF Tracking Sensitivity** (1–5). Set **5 (Responsive)** for street and fast action; set **1–2 (Locked On)** for portraits and video where you want the camera to ignore distractions.
2. Set **Subject Switch Sensitivity** low (1–2) when shooting one subject—prevents the camera hopping to a background face.
3. For cinematic video, use low tracking sensitivity so focus doesn't "breathe" or hunt when someone walks through frame.
4. For street, raise both so the camera grabs a new subject quickly as scenes change.
5. Test each combo on a moving subject before a shoot—these are feel-based settings.

**Sony A7C tip:** Assign **AF Tracking Sens** to the Fn menu or a custom button—you'll want to change it mid-shoot, and digging through menus costs you the moment.

**Common mistake:** Leaving sensitivity at default for everything. Beginners wonder why portraits drift to a background face or why street shots miss—it's usually the wrong sensitivity for the genre, not the camera.

### 📚 Learning — Tech
> `2026-12-11 20:12:19`

#### 📚 Today's Concept: Caching Strategies (Cache-aside, Write-through, Write-back)

**What it is:** Caching strategies define how data flows between your cache and primary store. Cache-aside loads data on demand; write-through writes to both synchronously; write-back writes to cache first and flushes to the store later.

**When to use it:** Cache-aside for read-heavy workloads with tolerable staleness (product catalogs). Write-through when consistency matters more than write latency (user profiles). Write-back for write-heavy, latency-sensitive workloads where some data loss is acceptable (counters, metrics).

**Example:**
```python
# Cache-aside
def get_user(id):
    user = cache.get(id)
    if not user:
        user = db.query(id)
        cache.set(id, user, ttl=300)
    return user
```

**Gotcha:** Write-back looks fast in benchmarks but silently loses data on cache node failure — many teams adopt it for "performance" without designing a durable write-ahead log or accepting the loss window. Also, cache-aside's TTL doesn't guarantee freshness; concurrent writes can leave stale entries until expiry.

### 🎬 Learning — YouTube
> `2026-12-11 20:12:25`

#### 🎬 今日主題：剪輯 — 音頻處理：人聲 EQ / 降噪 / 壓縮基礎
**類別：** 剪輯

**是什麼：** 音頻處理指用 EQ（調整頻率平衡）、降噪（去除環境雜音）與壓縮（縮小音量落差）三招，讓人聲變得清晰穩定。這是所有剪輯軟體與 AI 工具都有的基礎功能。

**為什麼重要：** 觀眾能忍受畫面普通，卻無法忍受聽不清楚——人聲不清楚會直接讓觀眾跳出，影響完播率與頻道成長。

**怎麼做：**
1. 先用 AI 工具（如 Adobe Podcast、Descript）一鍵降噪，去除冷氣聲、風聲。
2. EQ 做「減法」：低頻（100Hz 以下）砍掉悶聲，2–5kHz 稍微提升增加清晰度。
3. 掛上壓縮器：Ratio 約 3:1、Threshold 調到人聲最大聲時偶爾觸發即可。
4. 最後把整體音量拉到約 -14 LUFS（YouTube 標準），避免忽大忽小。
5. A7C 拍攝時同步用外接麥克風收音，後製會輕鬆很多。

**新手常犯的錯：** 一開始就狂加特效、把 EQ 每個頻段都拉高。應以「只修問題」為原則，降噪寧可保守，過度處理會讓人聲變機械感。

**延伸 idea：** 拍一支「NT$0 用 AI 修好爛音質」實測影片：同一段 A7C 內建麥克風 vs 外接麥克風，示範降噪＋EQ 前後對比，科技開箱與教學一次滿足。
