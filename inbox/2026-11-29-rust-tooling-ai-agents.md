---
date: 2026-11-29
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-11-29

**今日涵蓋 Sections：**
- 💻 Tech & AI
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

- **AI agent 安全與治理成為今日主線**：Google 推出 Semantic Governance Policies（驗證每次 tool call 是否符合使用者意圖，防 indirect prompt injection）＋ Agent Anomaly Detection 支援多雲；同時 Hugging Face 上惡意 GGUF 模型已累積約 2,400 名受害者 — 若你有在整合 agent 或下載模型，這兩件事直接相關。[Semantic Governance](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/) ｜ [Malicious GGUF](https://malspark.com/blog/malicious-gguf-models-hugging-face/)
- **Gemini API Tool Retrieval + Vertex AI Agent Retrieval**：讓 agent 存取數百個工具卻用更少 token；Vertex 端可用 `SearchDocuments` 一次 API call 從 Cloud Storage 匯入文件/影片並取得附引用答案，省掉自建 chunking/embedding pipeline。[Tool Retrieval](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/) ｜ [Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/)
- **AI 硬體全面領漲，watchlist 全綠**：ARM +6.20%、PLTR +5.24%、TSLA +5.22%（正好收在 $400 整數關卡）、SMCI +5.04%、AMD +4.56%；VOO 僅 +1.37% 顯示漲勢集中在 AI/半導體而非大盤。台股加權 +0.40% 至 39,308，落後美股與日經（+2.11%）。
- **台北市長選舉：執政黨守住首都** — 對北京立場強硬的候選人勝出，DPP 並在部分被視為反對黨票倉的地區獲勝，是今日最直接影響台灣的國際新聞。[BBC](https://www.bbc.co.uk/news/articles/c58j4mw1ndwyo?at_medium=RSS&at_campaign=rss)
- **11 月底＝採購黃金交叉點**：相機「雙12預熱＋年終出清」舊機型降價明顯、公司貨可搭登錄送保固延長；潛水則相反 — 東北季風起，只適合買輕裝＋防寒衣，重裝等明年春。機票方面 11 月是歐洲全年最便宜的月份（避開聖誕市集前一週）。

---

- 💻 **Tech**：Rust trait solver 優化深掘、Claude Code 任務框架研究、tokenisation 不在 APX 的理論證明，加上 24KB 組語 OS 跑 Qwen3 快 54% 的奇技。
- 🔵 **Google**：五項 agent 相關更新（tool retrieval、managed ingestion、語意治理、多雲異常偵測）＋ DeepMind「Humanity's First Exam」544 prompt 可靠性 benchmark 與 Kaggle hackathon。
- 📈 **Markets**：美股 S&P +1.34% 領漲、日經 +2.11% 最強、台股 +0.40% 溫和跟漲 — 對台灣出口科技股是偏正面的隔夜訊號。
- 🏠 **台灣房市**：量縮價穩、區域分化；蛋黃區單價站穩（每坪 90–150 萬）但流通慢，台中多點讓利，自住鎖定南港/新莊/西屯，投資避高總價。
- 📊 **Watchlist**：12 檔全收紅、AI 硬體領先 mega-cap 軟體；但 P/E、ROE、FCF 全為 N/A，今天只能看價動、無法做基本面比較。
- 🌍 **World**：以色列團結政府提案、Duterte 謀殺案開審、緬甸軍政府空襲婚禮與學校、MSF 加薩診所遇襲；另 Google 因環評爭議停工比利時 AI 資料中心。
- 📷 **Camera**：通路比較（PChome/momo/光華建國路/日本代購/二手）＋月底最後一週平日下午議價空間最大；技巧為「減法

---

## 💻 Tech

### 💻 Tech & AI
> `2026-11-29 11:52:36`

#### Hacker News
- [Optimizing Rustc's next trait solver](https://donsz.nl/blog/optimizing-rustcs-next-trait-solver) ⭐16
- [Gmail "Send as" ends January 2027](https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing) ⭐322
- [Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html) ⭐936
- [Conductive Dyes Could Turn Hair into EEG Electrodes](https://spectrum.ieee.org/hair-dye-eeg-electroencephalography) ⭐28
- [GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400 Victims](https://malspark.com/blog/malicious-gguf-models-hugging-face/) ⭐283
- [Show HN: Venndetta, daily Venn diagram puzzles about real-world data](https://trost.co/venndetta/) ⭐39
- [Show HN: Pippin – Message your agents from any device](https://pippin.chat) ⭐29
- [Why stop at Emacs? Native apps you or an AI reprogram in Clojure while they run](https://github.com/RiccardoSottini/AffrescoUI) ⭐115
- [Nightmare mode: simulating disk failures](https://antithesis.com/blog/2026/nightmare-mode/) ⭐34
- [AI enthusiast deletes Linux for a 24KB OS that boots in 74 ms](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-enthusiast-deletes-linux-to-run-qwen3-on-a-24kb-pure-x86-64-assembly-os-28-000-times-smaller-than-model-system-boots-in-74-milliseconds-runs-llms-up-to-54-percent-faster) ⭐6

#### HuggingFace
- [LayoutRecall: Preserving Appearance in Multi-Round 3D Layout-Controlled Image Editing](https://huggingface.co/papers/2611.33885)
- [Damped Atomic Wave Integration Neurons (DAWIN): A Universal Primitive for Continuous-Time Spatiotemporal Learning](https://huggingface.co/papers/2611.30025)
- [BiSAT: Bidirectionally Aligned Semantic-Acoustic Tokenization for Speech Language Models](https://huggingface.co/papers/2611.30723)
- [Markdown Is Not a Firewall: four coding agents, one rules file, four boundaries](https://huggingface.co/papers/2611.27112)
- [Revisiting LLMs as Context Engineers](https://huggingface.co/papers/2611.30494)
- [InitFree-SfM: When Initialization-Free Bundle Adjustment meets Learned Structure-from-Motion](https://huggingface.co/papers/2611.31516)

#### ArXiv
- [Spectrum Adaptation of AI-Native Autoencoder Communications with Transfer Learning](http://arxiv.org/abs/2611.34942v1)
- [Tokenisation is not in APX](http://arxiv.org/abs/2611.34938v1)
- [Can image generation help visual reasoning? An empirical study](http://arxiv.org/abs/2611.34935v1)
- [Attack Policy Selection can Mislead Monitor Evaluators](http://arxiv.org/abs/2611.34934v1)
- [A gene informed benchmark for BioScoring of pathology foundation models](http://arxiv.org/abs/2611.34930v1)
- [Diverse Alternative Reasoning Traces for Hard Math Problems](http://arxiv.org/abs/2611.34928v1)

### 🔵 Google 動態
> `2026-11-29 11:52:39`

#### Google AI Blog
- [How Gemini is changing the game for Golden State's organization and fans.](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/)
- [A more tailored Google Search that’s uniquely yours](https://blog.google/products-and-platforms/products/search/google-search-personal-intelligence-apps/)
- [Introducing Tool Retrieval in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/)
- [Walter Isaacson on curiosity and creativity in the AI age.](https://blog.google/innovation-and-ai/technology/ai/dialogues-walter-isaacson/)
- [The Gemini app is now available on lower-memory Android devices.](https://blog.google/innovation-and-ai/products/gemini-app/gemini-lower-memory-devices/)
#### Google Blog
- [15 years of investing in Colombia’s talent and future](https://blog.google/company-news/outreach-and-initiatives/google-org/15-years-investing-colombia-talent-future/)
- [We’re launching Humanity’s First Exam and a Kaggle hackathon to test LLM reliability.](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/humanitys-first-exam/)
- [How Gemini is changing the game for Golden State's organization and fans.](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/)
- [See what 5 builders are making with Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-neon-builders/)
- [Independent filmmakers in India bring big-screen stories to life with Google Flow.](https://blog.google/innovation-and-ai/models-and-research/google-labs/women-in-film-india-google-flow/)
#### Google Developers
- [From Files to Cited Answers in One API Call: Managed Ingestion and SearchDocuments in Agent Retrieval](https://developers.googleblog.com/from-files-to-cited-answers-in-one-api-call-managed-ingestion-and-searchdocuments-in-agent-retrieval/)
- [Did the user ask for this? Securing AI agents against intent hijacking with Semantic governance policies](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/)
- [Check what your AI agents do before they do it, with Semantic governance policies](https://developers.googleblog.com/check-what-your-ai-agents-do-before-they-do-it-with-semantic-governance-policies/)
- [How to securely connect internal Cloud Run MCP servers to Gemini Enterprise](https://developers.googleblog.com/how-to-securely-connect-internal-cloud-run-mcp-servers-to-gemini-enterprise/)
- [Agent Anomaly Detection: Safeguarding agents across other clouds](https://developers.googleblog.com/agent-anomaly-detection-safeguarding-agents-across-other-clouds/)

## 📈 Finance

### 📈 Markets Overview
> `2026-11-29 11:52:42`

#### Indices
- S&P 500: 7,297.49 ▲1.34%
- 台股加權: 39,308.08 ▲0.40%
- 日經 225: 58,711.11 ▲2.11%

### 🏠 台灣房市
> `2026-11-29 11:53:38`

#### AI 分析
## 台灣房市速報（2026-11-29）

**1. 整體趨勢**
房市呈「量縮價穩、區域分化」格局：高總價住宅仍有成交但去化放緩，蛋黃區單價站穩高檔（實價登錄可見每坪百萬級成交），蛋白區與重劃區則以讓利、降價換成交。租賃市場活躍，小宅、套房需求強勁。

**2. 值得注意的地區與物件**
- **高總價蛋黃區**：實價登錄多筆住宅大樓單價達 27–46 萬/㎡（約每坪 90–150 萬），顯示台北核心、精華地段仍具撐盤力，但總價高、流通慢。
- **台中多點開花**：西屯（逢甲/世貿）、北區、大里皆有掛牌，產品從套房到別墅齊全，西屯「降價!」字眼反映賣方讓利意願升高。
- **新北外圍**：淡水河海景三房、新莊中港綠堤生活圈，屬自住型產品，靠景觀與機能吸客。
- **租賃熱區**：中山區、南港（三鐵共構）、逢甲商圈套房與兩房，投報與去化穩定。

**3. 對自住者建議**
優先鎖定生活機能成熟、交通明確的區域（南港三鐵、新莊綠堤、台中西屯），善用賣方讓利與降價物件議價；避開供給量大、機能未到位的重劃區。

**4. 對投資者建議**
高總價產品流動性差、持有成本高，宜保守；可關注租賃需求強的小宅/套房（中山、南港、逢甲）賺穩定租金，並緊盯實價登錄單價變化判斷進場時機，勿追高。

**5. 風險提醒**
高總價成交單價落差大（27–46 萬/㎡），顯示個案條件差異明顯，議價前務必比對同社區實價；政策與利率變動仍是最大變數。

#### 591 最新
- [台北市中山區德惠街中山國小、電梯2房、近公園、採光通風A](https://rent.591.com.tw/rent-detail-22423341.html)
- [台中市大里區國中路★行樂團隊★大里國小-富暘花悅2期全新臨路雙車別墅](https://sale.591.com.tw/sale-detail-21337677.html)
- [新北市淡水區沙崙路【大河文明】河海景緻三房](https://sale.591.com.tw/sale-detail-21337576.html)
- [台中市北區美德街秒殺🌈電梯套房🌈陽台獨洗🌈機車位](https://rent.591.com.tw/rent-detail-22423340.html)
- [台北市南港區興南街60巷南港三鐵，公寓兩房一廳，生活機能佳，採光通風](https://rent.591.com.tw/rent-detail-22423338.html)
- [台中市西屯區文華路139巷新光/逢甲☘採光超大空間☘採光衛浴☘大陽台☘便宜出租](https://rent.591.com.tw/rent-detail-22423339.html)
- [新北市新莊區中華路二段258巷豪廣★新莊中港綠堤休憩佳★便利生活圈★鄰近學校與綠地★](https://sale.591.com.tw/sale-detail-21337675.html)
- [台中市西屯區福安十街獨家專售!降價!西屯世貿東海【IPARK】典雅兩房，稀有釋出](https://sale.591.com.tw/sale-detail-21337673.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-11-29 11:53:10`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 150.49 ▲0.80% |
| Market Cap | $3.63T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.60 |
| Beta | 2.25 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [4 Dividend Stocks to Buy After Their 2026 Raises, Including 1 That Yields Nearly 17%](https://finance.yahoo.com/markets/stocks/articles/4-dividend-stocks-buy-2026-032702047.html) — Motley Fool
- [The S&P 500 Index Recently Fell to Its Lowest Level Since the 2022 Bear Market. Here's What History Says About Whether You Should Buy Stocks Right Now.](https://finance.yahoo.com/markets/stocks/articles/p-500-index-recently-fell-022602175.html) — Motley Fool
- [Huge Market Rebound Shows Why It Pays to Stay Invested](https://finance.yahoo.com/markets/stocks/articles/huge-market-rebound-shows-why-012202290.html) — Motley Fool

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 424.54 ▲4.56% |
| Market Cap | $696.28B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 10.16 |
| Beta | 2.49 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Bloom Energy Rose Nearly 7% as AI Stocks Rebounded. Here’s the Oracle Number That Matters](https://finance.yahoo.com/markets/stocks/articles/bloom-energy-rose-nearly-7-152019322.html) — TIKR
- [Why Is Advanced Micro Devices (AMD) Powering A New U.S. AI Factory?](https://finance.yahoo.com/technology/ai/articles/why-advanced-micro-devices-amd-151109684.html) — Simply Wall St.
- [Intel Is Up 56% in a Year but 59% Off Its June High: Sell, or Load Up?](https://finance.yahoo.com/markets/stocks/articles/intel-56-59-off-june-143448665.html) — TIKR

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 492.85 ▲0.60% |
| Market Cap | $3.66T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.78 |
| Beta | 1.04 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Bill Ackman's Microsoft sale hides a surprising $310 bet](https://finance.yahoo.com/markets/options/articles/bill-ackmans-microsoft-sale-hides-030300513.html) — TheStreet
- [Is Microsoft Office's Moat In Trouble?](https://finance.yahoo.com/technology/ai/articles/microsoft-offices-moat-trouble-152002821.html) — Motley Fool
- [Morningstar vs. Toast: Which Financial Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/morningstar-vs-toast-financial-stock-143202304.html) — Motley Fool

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 274.96 ▲0.68% |
| Market Cap | $3.35T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.97 |
| Beta | 1.23 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Gemini Neon Predicts XRP’s Price for the End of 2027](https://finance.yahoo.com/markets/crypto/articles/gemini-neon-predicts-xrp-price-230742371.html) — 24/7 Wall St.
- [Spelling Out Intrinsic Value Using the Alphabet](https://finance.yahoo.com/markets/stocks/articles/spelling-intrinsic-value-using-alphabet-172002666.html) — Motley Fool
- [Alphabet Stock Is Near a 52-Week Low. Here's Why I'd Buy the Dip.](https://finance.yahoo.com/markets/stocks/articles/alphabet-stock-near-52-week-165502433.html) — Motley Fool

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 254.12 ▲3.96% |
| Market Cap | $2.75T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.47 |
| Beta | 1.50 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Jeff Bezos Just Gave Away Nearly $200 Million of Amazon Stock. He Once Told Employees ‘Amazon Will Go Bankrupt.’ Here’s What It Costs a 68-Year-Old With 1,000 Shares to Sell Half](https://finance.yahoo.com/markets/stocks/articles/jeff-bezos-just-gave-away-024700410.html) — 24/7 Wall St.
- [Black Friday shoppers send retailers a troubling 82% warning](https://finance.yahoo.com/economy/articles/black-friday-shoppers-send-retailers-181700395.html) — TheStreet
- [Does Retailer Deals Change The Bull Case For Meta (META)?](https://finance.yahoo.com/markets/stocks/articles/does-retailer-deals-change-bull-170936205.html) — Simply Wall St.

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 628.96 ▲3.13% |
| Market Cap | $1.61T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.89 |
| Beta | 1.28 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Does Retailer Deals Change The Bull Case For Meta (META)?](https://finance.yahoo.com/markets/stocks/articles/does-retailer-deals-change-bull-170936205.html) — Simply Wall St.
- [Meta Soars 12% in a Week as Talks With Amazon Could Reopen Its Store to Muse. Time to Buy?](https://finance.yahoo.com/markets/stocks/articles/meta-soars-12-week-talks-170605216.html) — TIKR
- [Smartglasses Are Coming to Work. Is Your Office Ready?](https://finance.yahoo.com/m/4678ba35-d926-3c9a-883f-4f60721920d7/smartglasses-are-coming-to.html) — The Wall Street Journal

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 312.34 ▲3.74% |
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
- [Jensen Huang Is Back as Nvidia CEO. His $500 Billion AI Financing Plan Still Hasn’t Deployed a Single Dollar. What It Means for NVDA Stock.](https://finance.yahoo.com/technology/ai/articles/jensen-huang-back-nvidia-ceo-195540890.html) — Barchart
- [2 Stocks to Buy in the AI Chip Stock Sell-Off and Hold for 5 Years](https://finance.yahoo.com/markets/stocks/articles/2-stocks-buy-ai-chip-182002233.html) — Motley Fool
- [Broadcom vs. Intel: Which Technology Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/broadcom-vs-intel-technology-stock-173202991.html) — Motley Fool

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 171.57 ▲6.20% |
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
- [Jim Cramer Likes Arm Holdings With One Supply Caveat](https://finance.yahoo.com/markets/stocks/articles/jim-cramer-likes-arm-holdings-184936769.html) — Insider Monkey
- [Arm Holdings Stocks Climb 3.12% as CEO Haas Commits Through 2033](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-stocks-climb-3-180219496.html) — GuruFocus.com
- [PLTR vs. ARM: Which AI-Tech Stock is Better Positioned Now?](https://finance.yahoo.com/technology/ai/articles/pltr-vs-arm-ai-tech-165200990.html) — Zacks

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 172.17 ▲5.24% |
| Market Cap | $397.15B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 36.89 |
| Beta | 1.62 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [The Big Long? Michael Burry Closes Nasdaq-100 Short, Says His Portfolio Is Now Almost Entirely Long](https://finance.yahoo.com/markets/stocks/articles/big-long-michael-burry-closes-155502144.html) — 24/7 Wall St.
- [Prediction: Palantir and Nvidia Will Be Worth This Much by Year-end 2027 (Hint: Only 1 Is a Buy)](https://finance.yahoo.com/markets/stocks/articles/prediction-palantir-nvidia-worth-much-144402641.html) — Motley Fool
- [Michael Burry still sees 2 stocks worth betting against](https://finance.yahoo.com/markets/options/articles/michael-burry-still-sees-2-040700049.html) — TheStreet

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 23.76 ▲5.04% |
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
- [Nvidia faces a troubling new threat in four countries](https://finance.yahoo.com/technology/ai/articles/nvidia-faces-troubling-threat-four-010300902.html) — TheStreet
- [Dell Stock Shrugged Off the Nvidia Shipment Pause Reports and Jumped 6.7%](https://finance.yahoo.com/markets/stocks/articles/dell-stock-shrugged-off-nvidia-143200803.html) — 24/7 Wall St.
- [Dan Ives Calls Nvidia’s China and Asia Exposure a “Containable 15% to 20%” of Revenue. Huang Faces Congress Next Week](https://finance.yahoo.com/markets/stocks/articles/dan-ives-calls-nvidia-china-114608796.html) — TIKR

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 400.00 ▲5.22% |
| Market Cap | $1.58T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.51 |
| Beta | 1.74 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Billionaire Izzy Englander’s Millennium Cut Its SpaceX Shares 89% to 1.9 Million](https://finance.yahoo.com/markets/stocks/articles/billionaire-izzy-englander-millennium-cut-200729535.html) — 24/7 Wall St.
- [Tesla Stock Price Prediction: Is a 30% Rally Possible in 2027?](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-price-prediction-30-173326545.html) — 24/7 Wall St.
- [Elon Musk’s SpaceX Could Fall Below $100 on Tesla Merger, Former Goldman Sachs CIO Warn](https://finance.yahoo.com/markets/stocks/articles/elon-musk-spacex-could-fall-160148826.html) — 24/7 Wall St.

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 669.79 ▲1.37% |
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
- [Warren Buffett Told His Trustee to Put 90% of His Wife’s Inheritance in One S&P 500 Fund and Named Vanguard. On $500,000, VOO Costs $150 a Year and SPY Costs $472.50](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-told-trustee-put-172321815.html) — 24/7 Wall St.
- [The Dow Jones Just Had Its Best Week Since October 2022](https://finance.yahoo.com/markets/stocks/articles/dow-jones-just-had-best-120232231.html) — 24/7 Wall St.
- [A $500,000 Stake in VOO Lost $41,700 in the S&P 500’s Worst Week Since April 2025. Since 1950, Buying After a 10% Drop Has Returned 15% on Average a Year Later](https://finance.yahoo.com/markets/stocks/articles/500-000-stake-voo-lost-092846560.html) — 24/7 Wall St.

## 🌍 News

### 🌍 World News
> `2026-11-29 11:53:40`

- [Netanyahu proposes Israeli unity government where rival Eisenkot becomes PM first](https://www.bbc.co.uk/news/articles/cmd7122nrnygo?at_medium=RSS&at_campaign=rss)
- ['They just kept killing': Ex-president's murder trial to re-open memories of violent drug war](https://www.bbc.co.uk/news/articles/cqlym41jnezgo?at_medium=RSS&at_campaign=rss)
- [Taiwan's opposition fends off Beijing critic to hold Taipei mayoralty](https://www.bbc.co.uk/news/articles/c58j4mw1ndwyo?at_medium=RSS&at_campaign=rss)
- [Google halts 'illegal construction' of Belgian AI data centre](https://www.bbc.co.uk/news/articles/c9m2jz4vnmreo?at_medium=RSS&at_campaign=rss)
- [Argentina's bid to stop Falklands oil drilling rejected](https://www.bbc.co.uk/news/articles/c84gnq3qq9rno?at_medium=RSS&at_campaign=rss)
- [Dozens killed in Myanmar military strikes on wedding venue and school](https://www.bbc.co.uk/news/articles/cm752q30q5leo?at_medium=RSS&at_campaign=rss)
- [Macy's Thanksgiving Day Parade returns for 100th year after historic postponement](https://www.bbc.co.uk/news/articles/cm62pnnv5q4po?at_medium=RSS&at_campaign=rss)
- [Two staff killed in Israeli strike on Gaza medical clinic, MSF says](https://www.bbc.co.uk/news/articles/cm5y10yydln3o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-11-29 11:53:50`

#### AI Tips
# 📷 2026-11-29 攝影顧問日報

## 【購買優惠】台灣買相機裝備攻略

**通路比較（依需求選）**
- **PChome 24h**：到貨最快、常有「品牌日」與信用卡回饋疊加，適合急用、公司貨保固。
- **momo**：購物節（雙11延長、雙12預熱）折價券＋mo幣回饋常有驚喜，比價後下單。
- **光華商場（台北）／建國路（高雄）**：可現場試機、議價、搭套餐（機身＋鏡頭＋記憶卡＋保護貼），現金價通常最殺，記得先查公司貨序號與保固卡。
- **日本代購**：日圓匯率有利時，機身/鏡頭價差可達 10–20%，但注意**保固多在台灣不適用**、電壓與韌體語言，貴重品建議找有信譽代購並確認關稅。
- **二手（旋轉拍賣、DCView、Facebook 社團）**：鏡頭比機身保值，二手鏡頭 CP 值高；面交必測**對焦、光圈葉片、霉斑、入塵**，機身查快門數。

**11 月檔期提示**
- 雙11剛過，**11 月底至 12 月初是「雙12預熱＋年終出清」**，舊機型（如上一代全片幅）降價明顯，是撿機身好時機。
- 黑色星期五（11/27 前後）部分電商有進口配件折扣。
- **年底前買公司貨**可搭原廠「登錄送保固延長／送電池」活動，別忘了登錄。
- 議價技巧：光華/建國路月底衝業績，**月底最後一週、平日下午**議價空間較大。

---

## 【今日攝影技巧】用「減法構圖」讓照片立刻升級

**技巧**：拍攝前問自己「這張照片的主角是誰？畫面裡有沒有多餘的東西？」——**移除干擾元素比添加元素更能提升質感**。

**具體

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-11-29 11:53:54`

#### AI Tips
# 台灣潛水裝備購買指南（2026年11月）

## 購買優惠

**實體店（依地區）**
- **台北**：潛水貨倉（品項齊、可試穿）、Deep Blue 深藍潛水（技潛與休閒兼具）、海人潛水
- **台中**：藍洞潛水、海洋星球
- **高雄**：潛水人、大洋潛水
- **墾丁**：沿海店家多可租借兼販售，適合先租後買

**線上／社團**
- **蝦皮、PChome**：適合買配件（蛙鞋帶、O-ring、防霧劑），主裝備建議實體試穿
- **Facebook 社團**：「台灣潛水二手裝備交流」、「潛水裝備買賣」— 11月常有潛季末出清，面交驗貨、確認保固卡與序號
- **品牌官網**：Garmin（Descent 系列）、Suunto 週年慶常有組合價

**11月優惠時機**
- 11月是**台灣東北角潛季尾聲**，店家開始清庫存，防寒衣、輕裝折扣較多
- **雙11（11/11）**：蝦皮、momo 配件類折扣最明顯，主裝備留意是否為水貨
- **黑色星期五（11月底）**：國際品牌官網（如 Cressi、Mares）直寄常有 20–30% off，注意關稅與保固地區
- 提醒：**東北季風**11月起東北角海況轉差，墾丁、小琉球、綠島仍可潛；此時買「輕裝＋防寒衣」最划算，重裝（BCD、調節器）建議等隔年春季

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-11-29 11:53:45`

#### AI Flight Tips — November
# November Flight Deals from Taiwan (TPE/TSA) — Quick Playbook

**Japan (Tokyo/Osaka/Sapporo)**
- November = peak for autumn foliage (late Nov especially); Sapporo shoulder-to-peak as ski season nears. Book 6–10 weeks out; LCC fares spike fast for late-Nov weekends.
- Cheapest: Peach, Scoot, Tigerair Taiwan to NRT/KIX; for Sapporo compare Scoot via Singapore vs. Peach direct CTS — direct usually wins on time, not always price.
- Watch: Tigerair Taiwan and Peach "early bird" promos (often Tue/Wed drops); avoid booking Fri–Sun departures.

**Thailand (Bangkok/Chiang Mai)**
- November = start of cool/dry peak season (especially Chiang Mai, Loy Krathong window). Book 8–12 weeks ahead; Chiang Mai fills faster than Bangkok.
- Cheapest: Thai Lion Air, Nok Air, and Vietjet via SGN/HAN; direct TPE–BKK on Thai Vietjet or China Airlines sale fares are often competitive.
- Watch: Vietjet "0đ" flash sales and Thai Lion seasonal promos; Chiang Mai direct seats are limited — book earlier than Bangkok.

**Europe (any major city)**
- November = deep off-peak (post-summer, pre-Christmas markets) — cheapest month of the year for Europe. Book 10–16 weeks out; Christmas-market dates (late Nov) creep toward peak.
- Cheapest: China Eastern/China Southern via PVG/CAN, or Turkish via IST; compare against Emirates/Qatar flash fares — one-stop Middle East carriers often undercut.
- Watch: Turkish Airlines and Emirates seasonal sales (usually Sep–Oct for winter travel); avoid the week before Christmas markets open if price-sensitive.

**USA (West/East Coast)**
- November = off-peak except Thanksgiving week (huge spike). Book 12–16 weeks out; if targeting Thanksgiving, book 4–6 months ahead.
- Cheapest: China Airlines/EVA direct to LAX/SFO/SEA are pricey — compare Delta/United via NRT/ICN, or Korean Air via ICN for East Coast.
- Watch: Black Friday/Cyber Monday fare sales (late Nov) for spring travel; avoid Nov 20–30 US-bound departures entirely.

**Egypt (Cairo)**
- November = peak shoulder (cool, ideal weather) — prices rising. Book 10–14 weeks out; limited one-stop options mean early booking matters.
- Cheapest: China Eastern via PVG or Emirates/Qatar via hub — no direct TPE–CAI; compare Turkish via IST as a strong value one-stop.
- Watch: Qatar Airways and Turkish seasonal promos; Cairo fares are volatile — set alerts and book when a one-stop drops under typical baseline.

**Australia (Sydney/Melbourne)**
- November = shoulder-to-peak (pre-summer, school-holiday buildup late Nov). Book 8–12 weeks out; Melbourne Cup week (early Nov) spikes Melbourne fares.
- Cheapest: Scoot via SIN, Vietjet via SGN/HAN, or China Airlines/EVA sale fares direct; LCC one-stops usually cheapest but add 6–10 hrs.
- Watch: Scoot and Vietjet flash sales

## 📚 Learning

### 📚 Learning — Finance
> `2026-11-29 11:53:55`

#### 📚 Today's Concept: Dollar-Cost Averaging (DCA)

What it is: Dollar-cost averaging is investing a fixed dollar amount into the same stock or fund at regular intervals, regardless of price. Because your fixed budget buys more shares when prices are low and fewer when high, your average cost per share smooths out over time.

Why it matters: It removes the emotional guesswork of timing the market, which is nearly impossible even for professionals. For a busy engineer, it turns investing into a simple automated habit rather than a daily decision.

Example: You invest $500 monthly into a stock. Month 1 at $50 buys 10 shares; Month 2 at $25 buys 20 shares; Month 3 at $50 buys 10 shares. You spent $1,500 for 40 shares, an average cost of $37.50, even though the average price was $41.67.

Rule of thumb: Automate a fixed amount on a fixed schedule and never skip a buy because the price "feels high" — but remember DCA reduces timing risk, not the risk of picking a bad stock.

### 🧩 LeetCode Blind 100
> `2026-11-29 11:53:59`

#### 🧩 Blind 100 — 300. Longest Increasing Subsequence [1D DP]
**連結:** https://leetcode.com/problems/longest-increasing-subsequence/
> 📅 **Today's Daily Challenge:** #2198 Process Restricted Friend Requests [Hard] — Tags: Union-Find, Graph Theory — https://leetcode.com/problems/process-restricted-friend-requests/

# 300. Longest Increasing Subsequence

**Problem Type:** 1D DP / Patience Sorting (Binary Search)

**Key Insight:** `dp[i]` = length of LIS ending at index `i`. For each `i`, scan all `j < i` where `nums[j] < nums[i]` and take `dp[i] = max(dp[i], dp[j] + 1)`. The O(n log n) trick: maintain `tails[k]` = smallest possible tail of an increasing subsequence of length `k+1`; use `bisect_left` to place each number.

**Approach (O(n log n) — preferred in contest):**
1. Initialize empty list `tails`.
2. For each `x` in `nums`: `pos = bisect_left(tails, x)`.
3. If `pos == len(tails)`, append `x` (extends longest subsequence).
4. Else, overwrite `tails[pos] = x` (greedily keeps tails minimal).
5. Answer = `len(tails)`.

**Python3 Solution:**
```python
from bisect import bisect_left

class Solution:
    def lengthOfLIS(self, nums: list[int]) -> int:
        tails = []
        for x in nums:
            i = bisect_left(tails, x)
            if i == len(tails):
                tails.append(x)
            else:
                tails[i] = x
        return len(tails)
```

**Complexity:** Time O(n log n) | Space O(n)
*(O(n²) DP is the "textbook" answer; O(n log n) is what passes tight constraints and impresses.)*

**Blind 100 Note:** Canonical 1D DP problem — teaches the "state = best ending at i" pattern and introduces patience sorting / binary search optimization. Practice: **Longest Increasing Path in a Matrix (329)**, **Russian Doll Envelopes (354)**, **Number of Longest Increasing Subsequences (673)**, **Maximum Length of Pair Chain (646)**.

**Contest Tips:**
- Use `bisect_left` (not `bisect_right`) — strictly increasing requires left insertion.
- `tails` is **not** the actual LIS, only its length — don't try to reconstruct from it.
- Edge cases: empty array (return 0), all-equal elements (return 1), strictly decreasing (return 1).
- For "non-decreasing" variant, swap to `bisect_right`.
- If asked to reconstruct the LIS, fall back to O(n²) DP with parent pointers.
- Common mistake: forgetting `nums[j] < nums[i]` (strict) vs `<=` (non-strict) in the O(n²) version.

### 📷 Learning — Photography
> `2026-11-29 11:54:04`

#### 📷 Today's Concept: Landscape — Foreground Interest and Depth

**What it is:** Foreground interest means placing a distinct object, texture, or element in the near part of your frame to anchor the viewer before their eye travels to the distant landscape. It creates a visual pathway from close to far, giving a two-dimensional image a sense of three-dimensional depth.

**Why it matters:** Without a foreground, wide landscapes feel flat and distant—like a postcard rather than a place. A strong foreground pulls the viewer *into* the scene and makes the image feel immersive and layered.

**How to apply it:**
1. Scout low: crouch or get close to rocks, flowers, grass, water, or a path—foreground interest usually lives near the ground.
2. Position the foreground element in a corner or along the bottom third, not dead center, so it leads rather than blocks.
3. Use a wide-to-standard lens (16–35mm) and get physically close to the foreground object to exaggerate its size.
4. Stop down to f/8–f/11 so both foreground and background stay acceptably sharp.
5. Compose so the foreground "points" toward your main subject—a leading line, texture, or shape that guides the eye.

**Sony A7C tip:** Use **Focus Magnifier** and **Peaking** (Menu → Focus Assist) to confirm your near foreground is critically sharp—the A7C's compact body makes low-angle shooting easy, so get down there.

**Common mistake:** Placing a foreground element that's visually busy or unrelated to the scene—it competes instead of guides. Choose foregrounds that echo the landscape's colors, lines, or mood.

### 📚 Learning — Tech
> `2026-11-29 11:54:01`

#### 📚 Today's Concept: Event-Driven Architecture

**What it is:** Event-Driven Architecture (EDA) is a design pattern where components communicate by producing and consuming events—immutable records of something that happened—rather than calling each other directly. Producers don't know who consumes their events, decoupling services through an event broker (Kafka, RabbitMQ, SNS/SQS).

**When to use it:** Use EDA when you need loose coupling, async processing, or fan-out to multiple consumers—e.g., an e-commerce order service publishing `OrderPlaced`, which triggers inventory reservation, email confirmation, and analytics independently without the order service knowing about any of them.

**Example:**
```python
# Producer
bus.publish("OrderPlaced", {"order_id": 42, "total": 99.0})

# Consumer (independent service)
@bus.subscribe("OrderPlaced")
def send_receipt(event):
    email.send(event["order_id"])
```

**Gotcha:** EDA doesn't give you free reliability—events can be delivered twice, out of order, or lost. Teams often assume "fire and forget" is safe, then discover duplicate charges or missing notifications. You must design consumers to be idempotent and handle ordering explicitly; the broker won't do it for you.

### 🎬 Learning — YouTube
> `2026-11-29 11:54:07`

#### 🎬 今日主題：生活 — Day in the Life 影片的腳本與節奏設計
**類別：** 生活

**是什麼：** Day in the Life 是用一天的生活流程串起影片主軸，靠「時間感」和「日常細節」讓觀眾產生陪伴感。節奏設計指的是你決定哪些片段快剪、哪些留白，控制觀眾的注意力曲線。

**為什麼重要：** 生活類影片沒有爆點，節奏就是留客關鍵；抓對節奏，平凡日常也能讓人看完，抓錯則前 30 秒就掉光觀眾。

**怎麼做：**
1. 先寫「一句話主軸」（如：攝影師沒案子的平日），所有片段都圍繞它取捨。
2. 用時間字幕卡分段（07:00 起床、10:00 修圖），給觀眾導航感。
3. 開場 15 秒放當天最有趣的一個畫面當鉤子，再倒敘回早上。
4. 瑣事用快剪或縮時（可用 AI 工具自動偵測靜止片段加速），情緒段落留長鏡頭。
5. 結尾留一句反思或預告明天，提高訂閱動機。

**新手常犯的錯：** 把整天流水帳全放進去。解法：每個片段自問「這對主軸有貢獻嗎」，沒有的就砍，寧可 6 分鐘精煉也不要 15 分鐘冗長。

**延伸 idea：** 「帶 A7C 出門一整天，只拍 10 張照片」——用攝影限制當主軸，記錄從選景、拍攝到晚上挑片的完整流程，兼具攝影與生活感。
