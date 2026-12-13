---
date: 2026-12-13
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-13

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

- **全球同步拋售，台股重挫 5.31%** — S&P 500 -2.64%、日經 -3.76%，但台股跌幅幾乎是兩倍，科技/半導體權值股賣壓集中。若持有台股部位，這是今天最需要關注的事。[無單一連結]
- **Broadcom (AVGO) 暴漲 +10.88% 至 $350.80** — 在全面下跌日中逆勢大漲的 mega-cap，強烈暗示財報/AI 指引催化劑；同時 SMCI -9.59%，AI 硬體內部明顯輪動，不是齊跌。[無單一連結]
- **OpenAI 發布 GPT-6.3 "Astra"（HN 1726 分）但 WSJ 揭露營收大幅放緩** — 模型發布與財務壓力並存，值得追蹤其對 API 定價與生態的影響。[Model](https://openai.com/index/introducing-gpt-6-3-astra/) · [Financials](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98)
- **Seagate 明年 HDD 產能全數售罄，毛利率 20%→60%** — 14 季短缺，若有儲存採購需求（NAS、備份、自架伺服器）建議提前規劃。[Link](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage)
- **Tesla 歐盟 FSD 表決下週登場** — 德國交通部長預期數日內有結果，若通過是 Tesla 歐洲重大突破；但分析師情緒轉空（今年已跌逾 22%）。[Link](https://finance.yahoo.com/technology/ai/articles/elon-musk-tesla-nears-major-033004600.html)

---

- 💻 **Tech**: GPT-6.3 "Astra" 發布但 OpenAI 營收放緩；Seagate HDD 售罄；EffiMem / Mini-Frontier-Lab 論文值得一讀。
- 🤖 **AI 公司動態**: 全是 Tesla（FSD 歐盟表決 + 分析師降評）；OpenAI/Anthropic 今日無動態。
- 🔵 **Google**: TensorFlow 2.22（Python 3.14 支援）、ADK for Kotlin 2.0、AX 讓 agent 從筆電跑到 K8s。
- 📈 **Markets**: 三大指數同步重挫，台股 -5.31% 跌幅最深，全面 risk-off。
- 🏠 **台灣房市**: 信用管制下量縮盤整，蛋黃撐盤、蛋白讓利；自住鎖定捷運沿線議價 5–10%。
- 📊 **Watchlist**: AVGO +10.88%、META +5.85% 逆勢領漲；SMCI -9.59% 為最大風險訊號；估值欄位全 N/A。
- 🌍 **World News**: 塞爾維亞爆炸數千人撤離、全美 84 城悼念蔡姓主廚、比利時總理請辭、加薩空襲中接生嬰兒、印度逃脫老虎捕回。
- 📷 **Camera Deals**: 12 月雙12尾聲＋聖誕檔疊加，光華年底議價最軟，日本歲末代購價差 15–20%。
- 🤿 **Dive Gear Deals**: 冬季墾丁/小琉球淡季促銷，二手調節器務必送保養再下水。
- ✈️ **Flight Tips**: 日本避開 12/24–1/1、泰國避 12/20–1/3；歐洲 12 月淡季省 20–30%；埃及/澳洲需提前 10–14 週。
- 📚 **Finance**: P/B 比值——適合銀行/資產密集型，asset-light 軟體公司無意義；P/B<1 是「該調查」而非「該買」。
- 🧩 **LeetCode**: Blind 100 #17 電話號碼字母

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-13 18:08:01`

#### Hacker News
- [Seagate has sold out all of next years HDD supply, raising prices to test demand](https://www.tomshardware.com/pc-components/hdds/seagate-has-sold-out-all-of-next-years-hdd-supply-keeps-raising-prices-to-test-demand-and-still-hasnt-hit-a-price-ceiling-margins-surge-from-20-percent-to-60-percent-amid-14-quarter-shortage) ⭐202
- [A Brain Tumor Patient's Journey](https://www.denizcemonduygu.com/2026/12/a-brain-tumor-patients-journey/) ⭐91
- [Show HN: Fixing IKEA's locked air monitor by writing to its sensor's I²C bus](https://github.com/tuct/alpstuga-esphome) ⭐104
- [Algebraic Independence of Odd Zeta Values [pdf]](https://github.com/openai/math/blob/main/preprints/Algebraic-independence-of-odd-zeta-values-December-11-2026/paper.pdf) ⭐62
- [HumanWare BrailleNote Apex and FreeBSD via Bluetooth](https://alfonsosiciliano.gitlab.io/posts/2026-12-03-freebsd-apex-bluetooth.html) ⭐5
- [Search smuggling: AI rigs its research to prove its point](https://www.danshapiro.com/blog/2026/12/search-smuggling/) ⭐731
- [GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) ⭐1726
- [OpenAI reportedly sees major revenue slowdown](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98) ⭐171
- [HimitsuShell: Compile bash scripts to self contained obfuscated executables](https://github.com/HimitsuShell/HimitsuShell) ⭐6
- [Railway Websites: host static sites for free](https://blog.railway.com/p/railway-websites) ⭐66

#### HuggingFace
- [OmniDiMM: Bridging 1D, 2D, and 3D with Any-to-Any Multimodal Modeling](https://huggingface.co/papers/2612.09231)
- [EffiMem: Efficient Multimodal Agent Memory through Joint Fidelity and Cache Optimization](https://huggingface.co/papers/2612.08451)
- [Preserving Task Principles in Recursive Self-Play](https://huggingface.co/papers/2612.14114)
- [Video and World Models Should Understand the Arrow of Time, but Can Secretly Cheat with Compression Artifacts Instead](https://huggingface.co/papers/2612.17284)
- [Causal Self Forcing: Causal Teachers Beat Bidirectional Teachers in Interactive Video Model Distillation](https://huggingface.co/papers/2611.38678)
- [How to Train a Frontier LLM-based ASR Model](https://huggingface.co/papers/2612.15931)

#### ArXiv
- [MI-MMSearch: Multi-Image Vision Centric Benchmark for Multimodal Agentic Search](http://arxiv.org/abs/2612.17347v1)
- [SoPhy: Physically Plausible Video Generation via Self-Distillation](http://arxiv.org/abs/2612.17344v1)
- [Learning Electron Densities for Quantum-Informed Modeling of Biological Systems](http://arxiv.org/abs/2612.17340v1)
- [Agentic Video Motion Editing with Point Tracks](http://arxiv.org/abs/2612.17336v1)
- [Mini-Frontier-Lab: Can Agents Automate AI Research and Train Language Models from Scratch?](http://arxiv.org/abs/2612.17333v1)
- [Cognitive Zeitgeist: Interactive Framework to map how Tools impact Humans](http://arxiv.org/abs/2612.17326v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-13 18:08:06`

#### Tesla
- [5 big analyst AI moves: Micron and Tesla downgraded, 2027 top picks unveiled](https://finance.yahoo.com/technology/ai/articles/5-big-analyst-ai-moves-093002603.html)
- [Dan Ives Says Tesla Investors Now Have to Judge the Stock on Its Own. Here's How to Do It.](https://finance.yahoo.com/markets/stocks/articles/dan-ives-says-tesla-investors-090102694.html)
- [TSLA Stock Has Tumbled Over 22% This Year — Gary Black Sees It Falling Further: Here's Why](https://finance.yahoo.com/markets/stocks/articles/tsla-stock-tumbled-over-22-055144374.html)
- [Elon Musk’s Tesla Nears Major Europe Breakthrough as EU Prepares Crucial FSD Vote Next Week: German Transport Minister Reportedly Expects Decision in Coming Days](https://finance.yahoo.com/technology/ai/articles/elon-musk-tesla-nears-major-033004600.html)

### 🔵 Google 動態
> `2026-12-13 18:08:03`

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
> `2026-12-13 18:08:08`

#### Indices
- S&P 500: 7,066.17 ▼2.64%
- 台股加權: 36,814.39 ▼5.31%
- 日經 225: 57,564.61 ▼3.76%

### 🏠 台灣房市
> `2026-12-13 18:09:06`

#### AI 分析
## 台灣房市速報（2026-12-13）

**1. 整體趨勢**
央行選擇性信用管制持續，投資買盤退場，市場以自住剛需為主，成交量低檔盤整、價格呈「蛋黃區撐盤、蛋白區讓利」的兩極化格局。高總價物件靠換屋族與長期置產支撐，短期投機幾乎絕跡。

**2. 值得注意的訊號**
- **實價登錄高總價仍活躍**：115S3 出現多筆總價破億、單價 27–46 萬/㎡（約 90–150 萬/坪）的電梯大樓成交，顯示精華區大坪數、換屋型產品仍有承接力，但單價落差大（27 萬 vs 46 萬/㎡），議價空間明顯。
- **捷運宅仍是掛牌主力**：內湖港墘/東湖、新店大坪林、央北等捷運沿線物件密集釋出，賣方多以「捷運+學區+小家庭」為訴求，反映自住客為主流買盤。
- **蛋白區新案讓利**：淡水濱海路全新落成案、五股店面出租等，顯示外圍區以「新成屋+低總價+出租」吸引首購與收租族，去化壓力較大。

**3. 對自住者建議**
優先鎖定捷運沿線、生活機能成熟的中小坪數產品（如內湖、新店央北），善用當前買方市場議價，實價登錄比價後可爭取 5–10% 空間；避開供給量大的重劃區新案，留意管理費與公設比。

**4. 對投資者建議**
短線炒作已無空間，若布局收租，聚焦捷運共構、內科/南軟就業圈的兩房產品（租金需求穩定）；高總價物件流動性差，進場前須確認區域單價合理性，避免追高。

**5. 風險提醒**
信用管制與升息尾端效應未完全消退，蛋白區讓利恐擴大；高總價成交單價離散度高，個案議價與貸款成數是關鍵，勿以單一高價案例推估全區行情。

#### 591 最新
- [宜蘭縣羅東鎮光榮路稀有*宜蘭羅東光榮路-電梯方正2房『房產顧問永慶小鍾』](https://sale.591.com.tw/sale-detail-21421024.html)
- [新北市五股區四維路店面出租（附地下室）](https://sale.591.com.tw/sale-detail-21421023.html)
- [新北市新莊區富國路109巷《出租幸福窩》實況照~找屋不費時~即簽即住~](https://rent.591.com.tw/rent-detail-22508959.html)
- [台北市內湖區康寧路三段189巷【秀秀推薦】🌺東湖捷運✨峯典百富二房平面車位🌺](https://sale.591.com.tw/sale-detail-21421022.html)
- [台北市內湖區內湖路一段港墘站共構|正兩房|採光極佳|內科小家庭首選](https://rent.591.com.tw/rent-detail-22449893.html)
- [新北市新店區安忠路57巷✨獨家✨台北寧靜二期綠意三房☺央北團隊小維☺](https://sale.591.com.tw/sale-detail-21421019.html)
- [新北市淡水區濱海路二段202巷A+全新落成❤️合康植芯精美空間2房1.5衛平車](https://sale.591.com.tw/sale-detail-21421016.html)
- [新北市新店區寶元路一段85巷獨家~大坪林捷運靜巷前後陽台保留大四房~找央北豪談便宜](https://sale.591.com.tw/sale-detail-21421020.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-13 18:08:38`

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
- [AI Capex Is “Running Into a Lot of Its Own Frications,” per a CNBC Guest. Nvidia Sells Into It](https://finance.yahoo.com/markets/stocks/articles/ai-capex-running-lot-own-083604890.html) — TIKR
- [NVDA, AMD, AVGO Stocks In Focus As US Closes 3 China AI Chip Loopholes — IO Fund Flags Key Risks](https://finance.yahoo.com/technology/ai/articles/nvda-amd-avgo-stocks-focus-083050434.html) — Stocktwits
- [“For Every Nvidia, You Have a Broadcom,” per Stephanie Link. Broadcom Holders Get the Steadier Half of AI](https://finance.yahoo.com/markets/stocks/articles/every-nvidia-broadcom-per-stephanie-075202509.html) — TIKR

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
- [NVDA, AMD, AVGO Stocks In Focus As US Closes 3 China AI Chip Loopholes — IO Fund Flags Key Risks](https://finance.yahoo.com/technology/ai/articles/nvda-amd-avgo-stocks-focus-083050434.html) — Stocktwits
- [“Almost 80% or More of the Cuts” Came From GPU Volumes, per Bloomberg Intelligence. Nvidia Absorbs Most of the Downgrade](https://finance.yahoo.com/markets/stocks/articles/almost-80-more-cuts-came-194418582.html) — TIKR
- [Musk Touts “Grok Build” as AMD Cuts a Month of Work to a Week. That’s Good News for SpaceX](https://finance.yahoo.com/technology/ai/articles/musk-touts-grok-build-amd-192053466.html) — TIKR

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
- [An NSA Warning Just Rattled Crypto. 2 Cybersecurity Stocks Poised to Profit From the Fear Heading Into 2027](https://finance.yahoo.com/markets/crypto/articles/nsa-warning-just-rattled-crypto-052002927.html) — Motley Fool
- [5 urgent governance challenges AI must answer](https://finance.yahoo.com/technology/ai/articles/5-urgent-governance-challenges-ai-030446701.html) — Investing.com
- [OpenAI and Anthropic “Are IBM and Oracle,” per an AI Startup Founder. So Who Becomes the Microsoft of AI?](https://finance.yahoo.com/technology/ai/articles/openai-anthropic-ibm-oracle-per-002034389.html) — TIKR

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
- [An NSA Warning Just Rattled Crypto. 2 Cybersecurity Stocks Poised to Profit From the Fear Heading Into 2027](https://finance.yahoo.com/markets/crypto/articles/nsa-warning-just-rattled-crypto-052002927.html) — Motley Fool
- [5 urgent governance challenges AI must answer](https://finance.yahoo.com/technology/ai/articles/5-urgent-governance-challenges-ai-030446701.html) — Investing.com
- [OpenAI and Anthropic “Are IBM and Oracle,” per an AI Startup Founder. So Who Becomes the Microsoft of AI?](https://finance.yahoo.com/technology/ai/articles/openai-anthropic-ibm-oracle-per-002034389.html) — TIKR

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
- [AI Capex Is “Running Into a Lot of Its Own Frications,” per a CNBC Guest. Nvidia Sells Into It](https://finance.yahoo.com/markets/stocks/articles/ai-capex-running-lot-own-083604890.html) — TIKR
- [An NSA Warning Just Rattled Crypto. 2 Cybersecurity Stocks Poised to Profit From the Fear Heading Into 2027](https://finance.yahoo.com/markets/crypto/articles/nsa-warning-just-rattled-crypto-052002927.html) — Motley Fool
- [5 urgent governance challenges AI must answer](https://finance.yahoo.com/technology/ai/articles/5-urgent-governance-challenges-ai-030446701.html) — Investing.com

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
- [AI Capex Is “Running Into a Lot of Its Own Frications,” per a CNBC Guest. Nvidia Sells Into It](https://finance.yahoo.com/markets/stocks/articles/ai-capex-running-lot-own-083604890.html) — TIKR
- [Anthropic raises a red flag weeks before training its next model](https://finance.yahoo.com/technology/ai/articles/anthropic-raises-red-flag-weeks-003700970.html) — TheStreet
- [Dow Jones Futures: Market Damaged With Oracle, Micron Due; Anthropic, Meta Lead 7 Strong Stocks](https://finance.yahoo.com/m/c098a5d0-5f18-3ad3-9746-2afd63666f0d/dow-jones-futures%3A-market.html) — Investor's Business Daily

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
- [Nvidia “Has Its Problems Right Now. Broadcom Does Not,” per Stephanie Link. Is It Time to Switch?](https://finance.yahoo.com/markets/stocks/articles/nvidia-problems-now-broadcom-does-095036272.html) — TIKR
- [NVDA, AMD, AVGO Stocks In Focus As US Closes 3 China AI Chip Loopholes — IO Fund Flags Key Risks](https://finance.yahoo.com/technology/ai/articles/nvda-amd-avgo-stocks-focus-083050434.html) — Stocktwits
- [“For Every Nvidia, You Have a Broadcom,” per Stephanie Link. Broadcom Holders Get the Steadier Half of AI](https://finance.yahoo.com/markets/stocks/articles/every-nvidia-broadcom-per-stephanie-075202509.html) — TIKR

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
- [“SoftBank Is Their Own Lehman,” per the RiskReversal Pod. Arm Holders Own the Fallout](https://finance.yahoo.com/markets/stocks/articles/softbank-own-lehman-per-riskreversal-041844318.html) — TIKR
- [Intel Stock And Two AI Chip Names Facing Export Control Pressure](https://finance.yahoo.com/technology/ai/articles/intel-stock-two-ai-chip-111351747.html) — Simply Wall St.
- [SNPS Stock Rises 9% Post Q4 Results: Should You Buy, Sell or Hold?](https://finance.yahoo.com/markets/stocks/articles/snps-stock-rises-9-post-133100000.html) — Zacks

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
- [Palantir Has “the Best Financials” of Any Company in the Market, Says CEO Alex Karp. Is He Right?](https://finance.yahoo.com/markets/stocks/articles/palantir-best-financials-company-market-163547166.html) — TIKR
- [“It’s Crazy Important That Nvidia Works,” Says Palantir’s Alex Karp. Nvidia’s Open Models Are a Big Reason Why](https://finance.yahoo.com/technology/ai/articles/crazy-important-nvidia-works-says-122045471.html) — TIKR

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
- [Can Super Micro Computer (SMCI) Turn 99.9% Uptime Into An AI Services Edge?](https://finance.yahoo.com/technology/ai/articles/super-micro-computer-smci-turn-011457469.html) — Simply Wall St.
- [The Average Social Security Check Will Be $2,170 a Month in 2027. Here’s How Much It Takes in PFFD’s Preferred Stocks to Match It](https://finance.yahoo.com/markets/options/articles/average-social-security-check-2-233324398.html) — 24/7 Wall St.
- [Nvidia Made Chips Available to “a Carve Out That Was Selling to China,” Says Mike Pence. It Warns of Fines](https://finance.yahoo.com/technology/articles/nvidia-made-chips-available-carve-174217074.html) — TIKR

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
- [5 big analyst AI moves: Micron and Tesla downgraded, 2027 top picks unveiled](https://finance.yahoo.com/technology/ai/articles/5-big-analyst-ai-moves-093002603.html) — Investing.com
- [Dan Ives Says Tesla Investors Now Have to Judge the Stock on Its Own. Here's How to Do It.](https://finance.yahoo.com/markets/stocks/articles/dan-ives-says-tesla-investors-090102694.html) — Motley Fool
- [TSLA Stock Has Tumbled Over 22% This Year — Gary Black Sees It Falling Further: Here's Why](https://finance.yahoo.com/markets/stocks/articles/tsla-stock-tumbled-over-22-055144374.html) — Stocktwits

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
- [Critics Called It ‘Bogle’s Folly.’ In 1976 Jack Bogle’s First Index Fund Raised $11.3 Million of a $150 Million Goal. It Now Holds $1.73 Trillion, and Warren Buffett Wrote That if a Statue Is Ever Erected, Bogle Should Be the Choice](https://finance.yahoo.com/markets/stocks/articles/critics-called-bogle-folly-1976-100619093.html) — 24/7 Wall St.
- [Nvidia Got Cut in Half. The S 500 Barely Flinched](https://finance.yahoo.com/news/nvidia-got-cut-half-500-231501550.html) — etf.com
- [Can You Retire a Millionaire With Only S&P 500 Index Funds? Here's the Math.](https://finance.yahoo.com/markets/stocks/articles/retire-millionaire-only-p-500-174001956.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2026-12-13 18:09:08`

- [Volunteers give mattresses and food to those displaced by Serbian blast](https://www.bbc.co.uk/news/videos/cw0k6myvv1ldo?at_medium=RSS&at_campaign=rss)
- [Serbia explosion survivors describe waking to screams and blasts rocking homes](https://www.bbc.co.uk/news/articles/crjeqjz25z27o?at_medium=RSS&at_campaign=rss)
- [Family of slain chef Liang Jie Cai calls for unity as rallies honour him across US](https://www.bbc.co.uk/news/articles/c9n70n1j32m6o?at_medium=RSS&at_campaign=rss)
- [500 applications and no luck: A top student's battle to find a job in China](https://www.bbc.co.uk/news/articles/crwy4kgk9q32o?at_medium=RSS&at_campaign=rss)
- ['My world fell apart' - Cuban migrant deported by US to Central African Republic](https://www.bbc.co.uk/news/videos/cq4gn63p2d35o?at_medium=RSS&at_campaign=rss)
- [Escaped tiger recaptured alive in India after a week on loose](https://www.bbc.co.uk/news/articles/c6eq4ee2e997o?at_medium=RSS&at_campaign=rss)
- [Belgium's prime minister resigns after failed budget negotiations](https://www.bbc.co.uk/news/articles/c9772g3v4ng6o?at_medium=RSS&at_campaign=rss)
- [Gaza doctors save baby delivered from mother killed in Israeli air strike](https://www.bbc.co.uk/news/articles/c6y4jkvm2lkvo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-13 18:09:17`

#### AI Tips
# 📷 2026年12月13日 攝影顧問日報

## 【購買優惠】台灣買相機裝備最佳管道

**各通路優劣分析（2026年12月現況）**

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身、鏡頭、記憶卡 | 常有「刷卡回饋+折價券」疊加；12月檔期看「雙12延長賽」與聖誕檔 |
| **momo** | 配件、腳架、燈具、入門機 | 12月「聖誕狂購」+ 銀行滿額贈；比價時注意是否為平輸 |
| **光華商場** | 機身+鏡頭議價、二手鏡頭 | 可現場試機、殺價空間大；月底/年底店家衝業績最好談 |
| **日本代購** | 日系鏡頭、富士/索尼機身 | 日圓匯率是關鍵；注意保固與關稅，12月日本年末促銷多 |
| **二手（旋轉拍賣/DCView/臉書社團）** | 鏡頭、備機 | 年底換機潮釋出多，議價空間大；務必面交驗快門數 |

**12月季節性省錢技巧**
1. **雙12尾聲 + 聖誕檔疊加**：12/13 正是雙12促銷尾段，PChome/momo 常有「延長加碼」，比價後再下手。
2. **年底衝業績**：光華實體店 12/25–12/31 為達年度目標，議價最軟，可要求「送保護貼/記憶卡」。
3. **日本年末商戰**：日本 12 月「歲末感謝祭」，代購鏡頭價差可達 15–20%，但預留 2–3 週運送。
4. **二手撿漏**：聖誕後到農曆年前是換機潮，快門數低的二手鏡頭最划算。
5. **別在 12/24–12/26 買**：物流爆量、客服難找，

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-13 18:09:20`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（北台灣）**
- **潛水易購網（新北中和）**：品項最齊、可試穿，12月常有年終出清，適合買調節器/BCD。
- **海人潛水（台北）**：服務好、維修能力強，適合新手整套諮詢。
- **藍鯨潛水（墾丁）**：南台灣據點，冬季淡季議價空間大。

**線上**
- **PChome / momo**：買配件（蛙鞋扣、防水袋、手電筒）比價快，12月雙12檔期留意。
- **蝦皮**：找「台灣公司貨」賣家，避免水貨無保固。
- **Facebook社團**：「台灣潛水二手交流」「潛水裝備買賣」— 12月不少人換裝備，二手調節器/電腦錶可撿便宜，但**調節器二手務必送保養再下水**。

**12月季節提示**
- 台灣東北角冬季浪大、能見度差，**墾丁/小琉球**仍是主力潛點；店家淡季促銷多，是買裝備好時機。
- 年底「雙12」+ 店家年終出清，**議價空間比夏天大**，整套購買可談折扣或送保養。
- 注意：冬季買二手裝備流動快，看到合適的別拖。

## 裝備建議（實用保養）

**調節器冬季保養重點**：每次潛完用**清水浸泡沖洗（勿按排氣鈕，避免水進一級頭）**，晾乾後存放於陰涼處；**每年至少送廠保

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-13 18:09:14`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Quick Playbook

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: late Dec (Christmas–New Year) is Japan's most expensive week; early Dec (1–15) is shoulder/off-peak.
- Book 6–10 weeks out for early Dec; 12+ weeks for NYE. LCCs (Peach, Tigerair Taiwan, Scoot via SIN) beat full-service by 30–50%.
- Watch Peach/Tigerair Taiwan "12.12" and year-end sales; TSA–HND (Songshan–Haneda) is a convenient premium option but pricier.

**Thailand (Bangkok/Chiang Mai)**
- Peak: mid-Dec–early Jan (cool season + holidays); Chiang Mai also peaks for year-end.
- Book 4–8 weeks out; Thai Lion Air, Thai Vietjet, and Scoot (via SIN) are cheapest; direct TPE–BKK on LCCs often NT$4,000–6,000 round-trip.
- Watch AirAsia/Thai Vietjet flash sales and "Fly Thru" promos; avoid Dec 20–Jan 3 for best fares.

**Europe (any major city)**
- Off-peak: December is low season (except Christmas markets); fares drop 20–30% vs summer.
- Book 8–14 weeks out; cheapest routings are via Middle East (Emirates/Qatar/Etihad) or Chinese carriers (China Eastern, Air China) — often NT$22,000–28,000 round-trip.
- Watch Emirates/Qatar "early bird" and China Airlines EVA seasonal promos; book Christmas-market trips for early Dec, not Dec 24–31.

**USA (West/East Coast)**
- Peak: Dec 15–Jan 5 (holiday travel); early Dec is cheaper.
- Book 10–16 weeks out; cheapest via Chinese/Taiwanese carriers with connections (China Airlines/EVA direct to LAX/SFO/ONT; United/Delta via Tokyo).
- Watch EVA/China Airlines "Black Friday/Cyber Monday" and year-end sales; West Coast (LAX/ONT/SFO) runs NT$25,000–32,000, East Coast NT$30,000–38,000.

**Egypt (Cairo)**
- Peak: Dec–Jan is high season (mild weather, Nile cruises); book early.
- Book 10–14 weeks out; no direct flights — cheapest via Istanbul (Turkish), Doha (Qatar), or Dubai (Emirates); often NT$28,000–35,000 round-trip.
- Watch Turkish/Qatar seasonal promos and EgyptAir codeshares; avoid Dec 20–Jan 5 for best value.

**Australia (Sydney/Melbourne)**
- Peak: mid-Dec–late Jan (summer holidays + Christmas); early Dec is shoulder.
- Book 8–12 weeks out; cheapest on China Airlines/EVA direct (TPE–SYD/MEL) or via SIN (Scoot/Singapore Airlines); NT$20,000–28,000 round-trip.
- Watch China Airlines/EVA "summer early bird" and Scoot via-SIN sales; book

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-13 18:09:23`

#### 📚 Today's Concept: Price-to-Book (P/B) Ratio

What it is: The Price-to-Book ratio compares a company's stock price to its book value per share, where book value is total assets minus total liabilities (essentially the accounting net worth). It tells you how much investors pay for each dollar of net assets on the balance sheet.

Why it matters: It's a quick valuation check, especially for banks, insurers, and asset-heavy manufacturers where book value reflects real economic value. A P/B below 1 can flag a bargain or signal that the market expects assets to be written down.

Example: Suppose a bank has $500M in assets and $450M in liabilities, so book value is $50M. With 10M shares outstanding, book value per share is $5. If the stock trades at $7.50, P/B = 7.50 / 5 = 1.5. Investors are paying $1.50 for every $1 of net assets.

Rule of thumb: P/B is meaningless for asset-light software companies (where value is in code and talent, not the balance sheet) — use it for financials and industrials, and treat a P/B below 1 as a question to investigate, not an automatic buy.

### 🧩 LeetCode Blind 100
> `2026-12-13 18:09:25`

#### 🧩 Blind 100 — 17. Letter Combinations of a Phone Number [Backtracking]
**連結:** https://leetcode.com/problems/letter-combinations-of-a-phone-number/
> 📅 **Today's Daily Challenge:** #1954 Replace All Digits with Characters [Easy] — Tags: String — https://leetcode.com/problems/replace-all-digits-with-characters/

# 17. Letter Combinations of a Phone Number

**Problem Type:** Backtracking / DFS on decision tree (cartesian product)

**Key Insight:** Each digit maps to 2–4 letters; the answer is the cartesian product of those letter sets. Build combinations one digit at a time via DFS, appending/popping a shared path buffer.

**Approach:**
1. Handle empty input → return `[]`.
2. Build a digit→letters map (list indexed by int is fastest).
3. DFS(index, path): if `index == len(digits)`, append `"".join(path)` to results.
4. Otherwise loop over letters for `digits[index]`, push, recurse, pop.

**Python3 Solution:**
```python
class Solution:
    def letterCombinations(self, digits: str) -> list[str]:
        if not digits:
            return []
        phone = ["", "", "abc", "def", "ghi", "jkl", "mno", "pqrs", "tuv", "wxyz"]
        res, path = [], []
        n = len(digits)

        def dfs(i: int) -> None:
            if i == n:
                res.append("".join(path))
                return
            for ch in phone[ord(digits[i]) - 48]:
                path.append(ch)
                dfs(i + 1)
                path.pop()

        dfs(0)
        return res
```

**Complexity:** Time O(4^n · n) — up to 4^n leaves, each join costs O(n) | Space O(n) recursion + output (O(4^n · n) for results)

**Blind 100 Note:** Canonical backtracking template — "choose / explore / unchoose" over a fixed decision tree. Represents the **combination-generation** pattern (distinct from permutation/combination-sum variants). Practice next: **22. Generate Parentheses**, **39. Combination Sum**, **46. Permutations**, **78. Subsets**, **131. Palindrome Partitioning**.

**Contest Tips:**
- **Empty input** is the #1 trap — `digits = ""` must return `[]`, not `[""]`.
- Use `ord(digits[i]) - 48` instead of `int(...)` in the hot loop — measurably faster.
- `"".join(path)` only at the leaf; never build strings mid-recursion.
- Iterative alternative (BFS-style product) is fine but DFS is more idiomatic and interview-friendly.
- Don't forget `path.pop()` — forgetting it silently corrupts all subsequent branches.
- Digits `7` and `9` have 4 letters — don't hardcode 3.

### 📷 Learning — Photography
> `2026-12-13 18:09:30`

#### 📷 Today's Concept: Video — Tracking Shot vs Static Shot Storytelling

**What it is:** A static shot locks the camera in place while action unfolds within the frame; a tracking shot moves the camera with or alongside the subject. Both are deliberate storytelling choices about how the viewer experiences time and space.

**Why it matters:** Static shots create observation, tension, and stability—the viewer studies the frame. Tracking shots create immersion, energy, and connection—the viewer moves *with* the subject. Choosing wrong flattens your story.

**How to apply it:**
1. Ask what the scene needs: distance/observation (static) or urgency/empathy (tracking).
2. For static: lock off on a tripod or brace against a wall, compose with foreground/midground/background layers so the frame stays visually rich.
3. For tracking: pick one motion—push in, pull out, or lateral follow—and commit fully; don't mix directions mid-shot.
4. Match movement speed to subject energy; slow walks get slow tracks.
5. Cut between the two for contrast—a static wide followed by a tracking close-up amplifies both.

**Sony A7C tip:** For tracking, enable **Active SteadyShot** (Menu → Image Stabilization → SteadyShot → Active) when handheld—it crops slightly but smooths walking motion dramatically. Pair with a wide-to-standard lens (24–35mm) for stable gimbal-free walks.

**Common mistake:** Beginners track everything for "energy," producing restless footage with no visual anchor. Avoid it by defaulting to static and moving the camera only when the story demands it.

### 📚 Learning — Tech
> `2026-12-13 18:09:27`

#### 📚 Today's Concept: API Versioning Strategies

**What it is:** API versioning strategies are the approaches used to evolve an API without breaking existing clients, typically via URI paths, query parameters, headers, or content negotiation. Each strategy trades off between URL clarity, caching behavior, and client complexity.

**When to use it:** Use versioning whenever a change is backward-incompatible—removing fields, changing types, or altering semantics. For example, a payments API adding mandatory 3D-Secure fields should ship as `/v2/charges` while keeping `/v1/charges` alive for existing merchants.

**Example:**
```
GET /v1/users/42          # URI versioning
GET /users/42?version=2   # Query param
GET /users/42  Accept: application/vnd.api+json;version=2  # Header
```

**Gotcha:** Versioning the URL doesn't solve compatibility—teams often fork entire APIs per version instead of making additive, backward-compatible changes first. Most "breaking" changes can be avoided with tolerant readers, optional fields, and deprecation windows; reserve new versions for genuinely incompatible shifts, and sunset old ones on a published timeline.

### 🎬 Learning — YouTube
> `2026-12-13 18:09:33`

#### 🎬 今日主題：Filmora — 色彩校正：LUT 套用與 Color Wheels 使用
**類別：** Filmora

**是什麼：** Filmora 的色彩校正功能包含 LUT 套用（一鍵套用預設調色風格）與 Color Wheels（手動調整陰影、中間調、高光的色相與亮度）。兩者搭配能讓 Sony A7C 拍出的灰平淡畫面變成有電影感的成品。

**為什麼重要：** A7C 的 S-Log 或標準設定直出偏灰，沒調色會讓觀眾覺得「業餘」；善用 LUT 能快速建立頻道視覺風格，Color Wheels 則讓你在不同場景維持一致色調。

**怎麼做：**
1. 先套用 Filmora 內建 LUT（如 Cinematic 或 Warm），觀察整體氛圍是否適合你的主題。
2. 打開 Color Wheels，先微調「高光」往暖色、「陰影」往冷色，製造層次。
3. 用「中間調」校正膚色，避免人物過黃或過紅。
4. 對比前後畫面，確認亮度不過曝、暗部有細節。
5. 把調好的參數存成自訂預設，下支影片直接套用。

**新手常犯的錯：** LUT 套太濃導致膚色詭異或畫面過飽和。建議套用後把強度降到 50–70%，再手動微調。

**延伸 idea：** 拍一支「同場景三種 LUT 對比」短片——用 A7C 拍同一段街景或開箱畫面，套三種不同 LUT 並排比較，直接展示調色對氛圍的影響，適合攝影或旅遊主題。
