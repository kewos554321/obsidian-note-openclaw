---
date: 2026-12-27
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-27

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

- **Proxmox VE 資安警報（立即行動）**：容器 console 使用者可提權至 host root，有跑 Proxmox 的話今天就去 patch — [StepSecurity](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root)
- **台股大漲 2.06% 至 38,040，跑贏 S&P 500（+1.54%）**：風險偏好明顯回溫；watchlist 中 AVGO +2.43%、SMCI +6.54% 領漲，但 AMD/Arm 逆勢下跌，半導體內部嚴重分歧（且所有估值欄位 N/A，只能看價格）。
- **機票省錢窗口浮現**：日本線 1/5–1/15 出發比跨年便宜 20–30%；歐洲 1 月中–2 月是冬季最低價（中國東方/土耳其航空 NT$22,000–30,000）；Peach/Scoot 年末促銷東京大阪可能殺到 NT$5,000–7,000 — 見下方 Flight Tips。
- **開源模型追趕速度量化**：Epoch AI 顯示筆電級開源前沿模型約落後閉源 11 個月；同時美國有法案擬要求下載特定 AI 模型需身分驗證，開源陣營開始在華府組織遊說 — [Epoch](https://epoch.ai/data-insights/laptop-open-models-eci-gap) / [Semafor](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight)
- **中東局勢升溫**：以色列空襲真主黨最高軍事指揮官、特拉維夫反納坦雅胡示威衝突、貝魯特全面停飛 — 若近期有歐洲/埃及行程，留意轉機與區域航班異動 — [BBC](https://www.bbc.co.uk/news/articles/cw5yy4l24873o)

---

- 💻 **Tech**: 開源模型落後閉源約 11 個月；Proxmox 提權漏洞需 patch；agent 自我改進與 world model vs VLA 是今日研究熱點。
- 🤖 **AI 公司動態**: OpenAI/Anthropic 今日無更新，全部是 Tesla（電動 Semi 量產部署、Mag7 權重、Buffett 評論）。
- 🔵 **Google**: EmbeddingGemma 生醫版、Ironwood TPU 上 GLM-5.3-Flash 分離式服務、A2UI agent 渲染 UI 協議、Gemma 4 RL 微調 BigQuery。
- 📈 **Markets**: 台股 +2.06% 領漲、S&P +1.54%、日經 -0.61% 獨跌，整體偏多但區域分歧。
- 🏠 **台灣房市**: 量縮價穩、買方市場，自住鎖定捷運 10 分鐘內 2,000–3,500 萬成屋、議價 5–10%；竹北桃園重劃區餘屋壓力大。
- 📊 **Watchlist**: AVGO/SMCI 領漲、AMD/Arm 下跌，VOO +1.60% 幾乎打敗所有個股；估值數據全 N/A。
- 🌍 **World News**: 中東（以襲真主黨指揮官、特拉維夫衝突、貝魯特停飛）、烏克蘭俄軍大規模打擊預警、芬蘭指俄領空侵犯、土耳其保護哈瑪斯高層。
- 📷 **Camera Deals**: 12 月年末清庫存，光華現金價低 2–3%、日本代購免稅但保固限日本；現行款等 1 月新機前降價更划算。
- 🤿 **Dive Gear Deals**: 12 月淡季墾丁議價空間最大；調節器/BCD/電腦錶建議實體店買，二手社團出清旺季但務必查保養紀錄。
- ✈️ **Flight Tips**: 日本 1/5–15 省 20–30%、歐洲 1 月中–2 月最低、泰國 12–1 月旺季、埃及 12–1 月旺季。
- 📚 **Learning — Finance**: FCF = 營運現金流 − Capex，比淨利更難

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-27 10:42:43`

#### Hacker News
- [Frontier AI arrives in laptop-sized open models approximately 11 months later](https://epoch.ai/data-insights/laptop-open-models-eci-gap) ⭐809
- [Pebble mosaic found at the school where Aristotle taught Alexander the Great](https://archaeologymag.com/2026/12/pebble-mosaic-found-at-the-school-mieza-greece/) ⭐177
- [Proxmox VE flaw lets container console users run commands as root on the host](https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root) ⭐151
- [Abandonment of safe medical advice by LLMs under patient resistance](https://www.science.org/doi/10.1126/science.ael6556?referrer=https%3A%2F%2Fvix.ing%2F) ⭐191
- [CosyAI: Cooperative Self-Hosting](https://cosyai.org/cooperative-self-hosting/) ⭐122
- [Show HN: WholeChip – Swift Metal 4.1 FP8 training (2.1–2.4× MLX) & M6 probes](https://github.com/RavenscarAI/WholeChip) ⭐18
- [US bill would require identity checks to download certain AI models](https://www.biometricupdate.com/202612/us-bill-would-require-identity-checks-to-download-certain-ai-models) ⭐100
- [zLLM: CPU, GPU and NVMe acceleration primitives for local LLMs (Apache-2.0](https://github.com/MuhammadSadiyev/zllm) ⭐14
- [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) ⭐1998
- [Ask HN: How are you hoping to build a business in the AI era?](https://news.ycombinator.com/item?id=51063812) ⭐163

#### HuggingFace
- [PhysBarrier-WM: Division-Free Polytope Control Barriers, Stateless Antithetic Dithering, and Structure-Preserving Online World Models](https://huggingface.co/papers/2612.41052)
- [Knowledge Distillation as Conditional Generation](https://huggingface.co/papers/2507.14503)
- [Adaptive Gradient Descent Breaks the Silver Rate](https://huggingface.co/papers/2612.38130)
- [RSIBench: Can AI Agents Improve Their Own Harnesses?](https://huggingface.co/papers/2612.41450)
- [Reasoning as Alibi: Introspective Blindness and Observer Collapse in Emergent AI Defeat Devices](https://huggingface.co/papers/2612.34295)
- [Language Models as Observers of Their Own Bias](https://huggingface.co/papers/2612.34280)

#### ArXiv
- [WorldShop: Training-Free Scene Editing for Interactive World Models](http://arxiv.org/abs/2612.41455v1)
- [WAM Beats VLA on Most Tasks in a Controlled Comparison](http://arxiv.org/abs/2612.41454v1)
- [RSIBench: Can AI Agents Improve Their Own Harnesses?](http://arxiv.org/abs/2612.41450v1)
- [Strongly Language-Centric Causal World Models](http://arxiv.org/abs/2612.41447v1)
- [RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](http://arxiv.org/abs/2612.41437v1)
- [Ramulus: A Multi-Agent System for Sustained Research, from First Idea to Closure](http://arxiv.org/abs/2612.41435v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-27 10:42:48`

#### Tesla
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html)
- [Warren Buffett Said Elon Musk Was Dedicated to ‘Solving the Impossible’ but Never Bought Tesla Stock and Wound Up with a Sliver of SpaceX Anyway](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-said-elon-musk-213005706.html)
- [Truckers have been waiting for electric semis. Now Tesla’s are ready to roll.](https://finance.yahoo.com/energy/articles/truckers-waiting-electric-semis-now-124318878.html)

### 🔵 Google 動態
> `2026-12-27 10:42:45`

#### Google AI Blog
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
- [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- [Try the new Google Finance app on iOS for real-time market data and instant insights.](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/)
- [What artists taught us about creative tools in 2026](https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/)
#### Google Blog
- [How we’re partnering with Japan’s creative community to build AI responsibly](https://blog.google/company-news/inside-google/around-the-globe/google-asia/japan-creative-community-ai-responsible-2026/)
- [How we got Gemini back to the frontier](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)
- [GM is building its new in-car OnStar assistant with Google Cloud and Gemini](https://blog.google/innovation-and-ai/infrastructure-and-cloud/google-cloud/gm-onstar-gemini-cadillac-lyriq/)
- [Bringing real-time security oversight to AI agents](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/security-oversight-ai-agents/)
- [Spot market shifts faster with Google Trends in Ask Advisor.](https://blog.google/products/marketingplatform/analytics/google-trends-ask-advisor/)
#### Google Developers
- [Disaggregated Serving for Hybrid MoE Models: Scaling GLM-5.3-Flash on Ironwood TPU with SGLang-TorchTPU](https://developers.googleblog.com/disaggregated-serving-for-hybrid-moe-models-scaling-glm-53-flash-on-ironwood-tpu-with-sglang-torchtpu/)
- [How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)
- [Using decision models with A2UI](https://developers.googleblog.com/using-decision-models-with-a2ui/)
- [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/)
- [Self evolving AI in practice: Six emerging enterprise patterns](https://developers.googleblog.com/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-27 10:42:49`

#### Indices
- S&P 500: 7,430.93 ▲1.54%
- 台股加權: 38,040.02 ▲2.06%
- 日經 225: 60,245.04 ▼0.61%

### 🏠 台灣房市
> `2026-12-27 10:43:46`

#### AI 分析
**1. 整體趨勢**
2026年底台灣房市呈「量縮價穩、高總價撐盤」格局：央行選擇性信用管制與房貸緊縮未鬆綁，買方觀望、交易天數拉長，但精華區高總價住宅仍有實價支撐，單價站穩每坪90萬以上（換算約30萬/㎡起）。預售與成屋價差收斂，投資買盤退場、自住剛需成主力。

**2. 值得注意的地區/物件**
- **高總價住宅大樓**：實價登錄115S3出現單價45.6萬/㎡（約每坪150萬）成交，顯示台北核心區（信義、大安）高總價產品仍有人接手，但去化慢。
- **新北第二圈**：新店大坪林透天、林口中山路學區宅、三重力行路大坪數公寓——總價帶落在2,000～4,000萬，是自住換屋主力戰場。
- **桃竹**：桃園國信街、八德豐德路、竹北縣二重劃區（83坪3+1房雙平車）供給量大，竹北高總價產品議價空間明顯擴大。
- **租賃市場**：新莊、八德套房/兩房出租掛牌增加，反映部分屋主「以租待售」，租金投報率約2～3%。

**3. 給自住者**
優先鎖定捷運站步行10分鐘內、屋齡20年內、總價2,000～3,500萬的成屋；現在是買方市場，實價登錄可作為出價下限參考，議價空間普遍5～10%，可要求屋主負擔部分稅費或修繕。

**4. 給投資者**
高總價住宅租金投報率偏低（<2.5%），且持有稅與房貸成本上升，短線炒作風險高；建議聚焦「捷運+學區+小坪數」的剛需租賃產品，或等待政策鬆綁訊號再進場，避免追高竹北、桃園重劃區大量供給物件。

**5. 風險提醒**
留意2027年若央行仍未鬆綁信用管制，高總價產品去化恐進一步放緩；桃竹重劃區餘屋壓力大，議價空間可能擴大至15%以上，進場前務必查詢實價登錄近期同社區成交。

#### 591 最新
- [新北市新店區文化路大坪林稀有透天厝🌈8房2廳7衛🌈新店冠軍團隊鄒S](https://sale.591.com.tw/sale-detail-21490176.html)
- [桃園市桃園區國信街獨家專任⚡德友公園ONE～高樓景觀兩房＋平面車位](https://sale.591.com.tw/sale-detail-21490175.html)
- [新竹縣竹北市成功十一街✅竹北縣二五五侘｜83坪3＋1房｜雙平車竹北房產伯鈞](https://sale.591.com.tw/sale-detail-21490173.html)
- [新北市新莊區福壽街56巷新莊==幸福捷運站==福壽街全新套房出租,獨立陽台流理臺](https://rent.591.com.tw/rent-detail-22580166.html)
- [桃園市八德區豐德路20巷首月半價🌟可寵🌟陽台獨洗🌟電梯🌟近僑愛社區🌟八德](https://rent.591.com.tw/rent-detail-22580165.html)
- [台北市信義區忠孝東路五段💒正忠孝東路永春捷運傳家金店面✨中信承辦小謝](https://sale.591.com.tw/sale-detail-21490172.html)
- [新北市林口區中山路81巷永慶大倪推🎀中山源品🎀美裝潢景觀學區/市場/生活機能佳](https://sale.591.com.tw/sale-detail-21490171.html)
- [新北市三重區力行路一段⭐住商宗賢⭐出價來談!!!三重商工稀有大坪數漂亮三房美寓](https://sale.591.com.tw/sale-detail-21490170.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-27 10:43:16`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 141.83 ▲0.72% |
| Market Cap | $3.40T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.82 |
| Beta | 2.32 |
| 52-Week | 118.25 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Should You Buy Vanguard's S&P 500 ETF Now or Wait for Another Drop?](https://finance.yahoo.com/markets/stocks/articles/buy-vanguards-p-500-etf-015401157.html) — Motley Fool
- [Prediction: Nvidia Could Be the Safest Semiconductor Investment for 2027 Despite Export Restrictions](https://finance.yahoo.com/markets/stocks/articles/prediction-nvidia-could-safest-semiconductor-000502443.html) — Motley Fool
- [A 3% Position in Palantir Stock 4 Years Ago Could Be a Third of a Portfolio Today. Here's How Much I'd Keep.](https://finance.yahoo.com/markets/stocks/articles/3-position-palantir-stock-4-230702682.html) — Motley Fool

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 481.10 ▼1.34% |
| Market Cap | $789.05B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.51 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Taiwan Semiconductor (TSMC) Makes Chips for Nvidia, AMD, Apple, and Broadcom. Here's Why That's a Superpower.](https://finance.yahoo.com/technology/articles/taiwan-semiconductor-tsmc-makes-chips-203502458.html) — Motley Fool
- [Amazon's Chip Business Is Becoming a Moat of Its Own](https://finance.yahoo.com/technology/ai/articles/amazons-chip-business-becoming-moat-152002475.html) — Motley Fool
- [Oracle’s Cash Burn Ends Within “Another 10 Months,” per Jim Lebenthal. Michael Burry Thinks It Could Fail. Who’s Right?](https://finance.yahoo.com/markets/stocks/articles/oracle-cash-burn-ends-within-143834452.html) — TIKR

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 466.63 ▲1.40% |
| Market Cap | $3.47T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.36 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html) — Motley Fool
- [He Swears He’ll Never Give an AI Company a Dime. His $900,000 401(k) Just Bought One Without Asking Him, and the Wrong Way Out Comes With a $120,600 Tax Bill](https://finance.yahoo.com/markets/stocks/articles/swears-ll-never-ai-company-190341685.html) — 24/7 Wall St.
- [SCHD Doesn’t Own Apple or Nvidia. Fidelity’s High Dividend ETF Owns Both, Yields About 3% and Has Averaged Nearly 13% a Year Since 2016](https://finance.yahoo.com/markets/stocks/articles/schd-doesn-t-own-apple-173315905.html) — 24/7 Wall St.

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 292.91 ▲1.21% |
| Market Cap | $3.56T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.30 |
| Beta | 1.20 |
| 52-Week | 259.00 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html) — Motley Fool
- [He Swears He’ll Never Give an AI Company a Dime. His $900,000 401(k) Just Bought One Without Asking Him, and the Wrong Way Out Comes With a $120,600 Tax Bill](https://finance.yahoo.com/markets/stocks/articles/swears-ll-never-ai-company-190341685.html) — 24/7 Wall St.
- [Tesla Got a Cybercab “Out to a Regular Person Before 2027,” and Bears Lost a Talking Point](https://finance.yahoo.com/markets/stocks/articles/tesla-got-cybercab-regular-person-180648994.html) — TIKR

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 274.21 ▲0.35% |
| Market Cap | $2.97T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.83 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html) — Motley Fool
- [Should Joint Employer Ruling Require Action From Amazon (AMZN) Investors?](https://finance.yahoo.com/markets/stocks/articles/joint-employer-ruling-require-action-170831090.html) — Simply Wall St.
- [UPS Pays $5.4 Billion in Dividends and Just Ordered 20 Boeing 777s. Can Its Cash Cover Both?](https://finance.yahoo.com/markets/stocks/articles/ups-pays-5-4-billion-165033964.html) — TIKR

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 736.89 ▲0.91% |
| Market Cap | $1.88T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.90 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html) — Motley Fool
- [Oracle's tempting stock price hides $5 billion question](https://finance.yahoo.com/markets/stocks/articles/oracles-tempting-stock-price-hides-190913034.html) — TheStreet
- [He Swears He’ll Never Give an AI Company a Dime. His $900,000 401(k) Just Bought One Without Asking Him, and the Wrong Way Out Comes With a $120,600 Tax Bill](https://finance.yahoo.com/markets/stocks/articles/swears-ll-never-ai-company-190341685.html) — 24/7 Wall St.

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 398.38 ▲2.43% |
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
- [Taiwan Semiconductor (TSMC) Makes Chips for Nvidia, AMD, Apple, and Broadcom. Here's Why That's a Superpower.](https://finance.yahoo.com/technology/articles/taiwan-semiconductor-tsmc-makes-chips-203502458.html) — Motley Fool
- [Broadcom's Dividend Keeps Growing. Is It the Best AI Income Stock?](https://finance.yahoo.com/markets/stocks/articles/broadcoms-dividend-keeps-growing-best-175002837.html) — Motley Fool
- [Opinion: Semis Are “the Area That Could See More Buybacks” This Year. Nvidia and Broadcom Holders Should Collect](https://finance.yahoo.com/markets/stocks/articles/opinion-semis-area-could-see-125057590.html) — TIKR

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 184.79 ▼1.25% |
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
- [Linked to Nvidia’s Top Job, Arm’s CEO Is Now Up for a $273 Million Package](https://finance.yahoo.com/markets/stocks/articles/linked-nvidia-top-job-arm-155738652.html) — 24/7 Wall St.
- [3 Semiconductor Stocks to Watch as US China Chip Export Rules Tighten](https://finance.yahoo.com/technology/articles/3-semiconductor-stocks-watch-us-190855073.html) — Simply Wall St.
- [Can Arm Holdings' Royalty Growth Usher in a New Era of Expansion?](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-royalty-growth-usher-175700422.html) — Zacks

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 208.16 ▲0.16% |
| Market Cap | $480.16B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 44.60 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [A 3% Position in Palantir Stock 4 Years Ago Could Be a Third of a Portfolio Today. Here's How Much I'd Keep.](https://finance.yahoo.com/markets/stocks/articles/3-position-palantir-stock-4-230702682.html) — Motley Fool
- [Palantir CEO Alex Karp sends strong warning to wealthy Americans](https://finance.yahoo.com/technology/ai/articles/palantir-ceo-alex-karp-sends-230700431.html) — TheStreet
- [Okta vs. Palantir Technologies: Which Infrastructure Software Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/okta-vs-palantir-technologies-infrastructure-135506905.html) — Motley Fool

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 27.68 ▲6.54% |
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
- [Why Is Super Micro Computer (SMCI) Seeking 1.75 Billion Authorized Shares?](https://finance.yahoo.com/markets/stocks/articles/why-super-micro-computer-smci-160541054.html) — Simply Wall St.
- [Super Micro Wants Permission to Issue More Than Double Its Share Count](https://finance.yahoo.com/markets/stocks/articles/super-micro-wants-permission-issue-133342639.html) — 24/7 Wall St.
- [Forget Nvidia: Super Micro Has More to Lose From Singapore’s Megaspeed Charges](https://finance.yahoo.com/markets/stocks/articles/forget-nvidia-super-micro-more-054631144.html) — TIKR

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 393.52 ▼0.13% |
| Market Cap | $1.56T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.28 |
| Beta | 1.71 |
| 52-Week | 297.38 – 469.40 |
| Div. Yield | — |

**Recent News:**
- [Meet the Unstoppable Vanguard ETF With 56.9% of Its Portfolio Parked in the "Magnificent Seven" Stocks](https://finance.yahoo.com/markets/stocks/articles/meet-unstoppable-vanguard-etf-56-223502783.html) — Motley Fool
- [Warren Buffett Said Elon Musk Was Dedicated to ‘Solving the Impossible’ but Never Bought Tesla Stock and Wound Up with a Sliver of SpaceX Anyway](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-said-elon-musk-213005706.html) — Benzinga

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 680.68 ▲1.60% |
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
- [Should You Buy Vanguard's S&P 500 ETF Now or Wait for Another Drop?](https://finance.yahoo.com/markets/stocks/articles/buy-vanguards-p-500-etf-015401157.html) — Motley Fool
- [If a Recession Is Coming, History Says This Is the Single Best Investing Move to Make Right Now](https://finance.yahoo.com/markets/stocks/articles/recession-coming-history-says-single-205002181.html) — Motley Fool
- [Warren Buffett Wanted 90% of His Wife's Inheritance in an S&P 500 Index Fund. Here's Why.](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-wanted-90-wifes-193501431.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2026-12-27 10:43:49`

- [Hezbollah's top military commander targeted in air strike, Israel says](https://www.bbc.co.uk/news/articles/cw5yy4l24873o?at_medium=RSS&at_campaign=rss)
- [Scores injured as Pro-Netanyahu protesters clash with Israeli police](https://www.bbc.co.uk/news/articles/c50mmvep8xwzo?at_medium=RSS&at_campaign=rss)
- [Zelensky warns of potential 'massive' Russian strikes ahead of next ceasefire](https://www.bbc.co.uk/news/articles/cqlyyvv34eydo?at_medium=RSS&at_campaign=rss)
- [Finland accuses Russia of new airspace violation, days after shooting down suspected missile](https://www.bbc.co.uk/news/articles/cmq55l7xl5qpo?at_medium=RSS&at_campaign=rss)
- [Turkey put Hamas chief under protection over Israel assassination fears, Palestinian official tells BBC](https://www.bbc.co.uk/news/articles/crz99gl7dpdzo?at_medium=RSS&at_campaign=rss)
- [Beirut suspends all flights as protests block roads again after Christmas pause](https://www.bbc.co.uk/news/articles/c6y44ped40gzo?at_medium=RSS&at_campaign=rss)
- [Unrest grows in Bangladesh border town ahead of Sheikh Hasina's planned return](https://www.bbc.co.uk/news/articles/cqrkk011ggjno?at_medium=RSS&at_campaign=rss)
- [Crowd crush kills 21 people waiting for food and Christmas gifts in Nigeria](https://www.bbc.co.uk/news/articles/cwp883p2qeg5o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-27 10:43:58`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2026-12-27）

## 【購買優惠】12月採購攻略

**各通路定位（依你買什麼決定）**

| 通路 | 適合買 | 注意 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、急用 | 看「24h到貨」標籤；信用卡回饋常有 3–5%，比價後再下單 |
| **momo** | 促銷組合、配件 | 常綁「mo幣」回饋，實際折扣要看折現規則，別只看帳面 |
| **光華商場（台北）** | 議價、試機、水貨/平輸 | 現金價通常比刷卡低 2–3%；**當場驗貨**：序號、保固卡、盒裝配件、鏡頭入塵 |
| **日本代購（Bic Camera / Map Camera）** | 日系鏡頭、機身價差大時 | 12月日本年末促銷＋免稅；注意**保固僅限日本**、匯率、關稅（超過 2 萬元台幣需申報） |
| **二手（DCView、蝦皮、M01 市集）** | 預算有限、停產鏡頭 | 面交必查：快門數（機身）、鏡頭前後玉刮痕、對焦環順暢度、發霉（用手電筒斜照） |

**12月季節性重點**
- **年末清庫存**：12/25–12/31 各通路衝年度業績，機身/鏡頭常有「限時下殺」，但多是舊款——如果你要的是**現行款**，等 1 月新機發表前的降價更划算。
- **尾牙/年終檔期**：momo、PChome 常有「滿萬折千」＋信用卡加碼，**先加購物車觀察 3 天價格**再出手。
- **日本代購時機**：12 月下旬日本店家年末特賣，但**物流會塞車**，急用別選；1 月初「初賣」也有折扣。
- **二手市場**：

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-27 10:44:01`

#### AI Tips
# 台灣潛水裝備購買 & 12月實用建議（2026-12-27）

## 【購買優惠】

**實體店（可試穿、議價空間較大）**
- **台北**：潛水貨倉（松山）、海人潛水、Blue Ocean（公館一帶）— 適合試防寒衣、BCD，年底常出清展示品。
- **墾丁／恆春**：潛水店密集（如台灣潛水、水世界），12月淡季**議價空間最大**，可談「裝備+潛旅套裝」；但注意店家冬季營業時間縮短，先電話確認。
- **台中／高雄**：找有維修能力的店（調節器保養、氣瓶檢驗），長期成本較低。

**線上／社團**
- **Facebook 社團**：「潛水裝備買賣交換」「台灣潛水二手裝備」— 12月是**二手出清旺季**（不少人換新裝備過年），防寒衣、蛙鞋、電腦錶議價空間大；面交驗貨，調節器務必確認**上次保養日期與序號**。
- **蝦皮／露天**：只買非安全關鍵品（網袋、扣具、防曬衣）；**調節器、BCD、電腦錶建議實體店買**，保固與保養才有人負責。
- **日本代購**（Gull、Garmin Descent 等）：日圓匯率＋免稅，12月日本年末促銷可留意，但注意台灣保固不適用。

**12月季節提示**
- 12月是**台灣潛水淡季**（東北季風），墾丁、小琉球仍可潛但能見度與海況較不穩；**店家年底清

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-27 10:43:54`

#### AI Flight Tips — December
# Flight Deals Brief — Departing Taiwan (TPE/TSA), Booked 2026-12-27

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: late Dec–early Jan (New Year) is the priciest window; fares drop sharply after Jan 4 — if flexible, shift departure to Jan 5–15 for 20–30% savings.
- Book 6–10 weeks out for spring (Mar–Apr cherry blossom); for Jan–Feb travel, 4–6 weeks is the sweet spot.
- Cheapest: LCCs — Peach, Scoot, Tigerair Taiwan to Tokyo/Osaka (~NT$6,000–9,000 round trip); Sapporo via Peach direct or ANA/JAL promo fares.
- Watch: Peach and Scoot New Year sales (late Dec–early Jan) often drop Tokyo/Osaka to NT$5,000–7,000; JAL/ANA "Japan Explorer" add-on fares for domestic connections.

**Thailand (Bangkok/Chiang Mai)**
- Peak: Dec–Jan is high season (cool, dry) — Chiang Mai especially books out for NYE; Bangkok slightly softer.
- Book 6–8 weeks ahead for Dec–Jan; 8–12 weeks for Feb–Mar (still high season).
- Cheapest: Thai Lion Air, AirAsia, VietJet (via SGN/HAN) — NT$5,000–8,000 round trip; direct on China Airlines/EVA ~NT$9,000–12,000.
- Watch: AirAsia and VietJet flash sales (monthly, often Tue–Thu); Chiang Mai direct routes are limited — compare via BKK transfer.

**Europe (any major city)**
- Off-peak: Dec 27–Jan 3 is peak (holiday return traffic); mid-Jan–Feb is low season — cheapest window of winter.
- Book 8–12 weeks ahead for winter; 12–16 weeks for spring/summer (Jun–Aug peak).
- Cheapest: China Eastern, China Southern, Turkish Airlines via IST — NT$22,000–30,000 round trip to major hubs; avoid nonstop EVA/China Airlines (~NT$35,000+) unless promo.
- Watch: Turkish Airlines and Emirates January sales; China Eastern often has NT$20,000–25,000 promos to FRA/AMS/CDG in Jan–Feb.

**USA (West/East Coast)**
- Peak: Dec 27–Jan 5 is peak return; mid-Jan–Mar is low season (cheapest trans-Pacific window).
- Book 8–12 weeks ahead; for summer (Jun–Aug), 12–16 weeks.
- Cheapest: China Airlines/EVA direct to LAX/SFO/SEA (~NT$28,000–38,000); cheaper via HKG/ICN on Cathay/Korean (~NT$24,000–30,000); East Coast via ICN/ NRT adds ~NT$3,000–5,000.
- Watch: EVA and China Airlines Lunar New Year promos (Jan–Feb); Korean Air via ICN often undercuts direct by NT$5,000+.

**Egypt (Cairo)**
- Peak: Dec–Jan is peak tourist season (mild

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-27 10:44:03`

#### 📚 Today's Concept: Free Cash Flow (FCF)

What it is: Free Cash Flow is the cash a company generates from operations after paying for capital expenditures (equipment, buildings, software). It's the money actually left over that can be returned to shareholders, pay down debt, or reinvest.

Why it matters: Unlike net income, FCF is hard to manipulate with accounting tricks, so it's a cleaner signal of whether a business truly produces cash. Investors use it for valuation (discounted cash flow models) and to check if dividends and buybacks are sustainable.

Example: A company reports $500M net income. Add back $80M depreciation, subtract $120M in capital expenditures, and adjust for $20M increase in working capital. FCF = $500M + $80M - $120M - $20M = $440M. If it pays $300M in dividends, that's comfortably covered. If dividends were $500M, they'd be funded by debt — a red flag.

Rule of thumb: FCF should trend positive and grow over time; consistently negative FCF (outside high-growth reinvestment phases) or FCF far below net income for years signals earnings quality problems — treat it like a memory leak in your financial model.

### 🧩 LeetCode Blind 100
> `2026-12-27 10:44:06`

#### 🧩 Blind 100 — 20. Valid Parentheses [Stack]
**連結:** https://leetcode.com/problems/valid-parentheses/
> 📅 **Today's Daily Challenge:** #4275 Traffic Signal Color [Easy] — Tags: Math, String, Simulation — https://leetcode.com/problems/traffic-signal-color/

**Problem Type:** Stack / Balanced Delimiters

**Key Insight:** A closing bracket must match the *most recent* unmatched opening bracket — LIFO order is exactly what a stack gives you. Push openers, pop-and-verify on closers.

**Approach:**
1. Map each closer to its opener: `{')':'(', ']':'[', '}':'{'}`.
2. Iterate characters:
   - If opener → push onto stack.
   - If closer → if stack empty or `stack.pop() != match[ch]`, return `False`.
3. Return `len(stack) == 0` (catches leftover openers like `"((("`).

**Python3 Solution:**
```python
class Solution:
    def isValid(self, s: str) -> bool:
        match = {')': '(', ']': '[', '}': '{'}
        stack = []
        for ch in s:
            if ch in match:
                if not stack or stack.pop() != match[ch]:
                    return False
            else:
                stack.append(ch)
        return not stack
```

**Complexity:** Time O(n) | Space O(n)

**Blind 100 Note:** Canonical "stack for matching pairs" problem — the gateway to all bracket/expression/parsing problems. Practice: *Generate Parentheses* (22), *Longest Valid Parentheses* (32), *Min Remove to Make Valid Parentheses* (1249), *Evaluate Reverse Polish Notation* (150), *Remove Invalid Parentheses* (301).

**Contest Tips:**
- Edge cases: empty string (valid), single closer `")"` (invalid), odd length (always invalid — can early-return `len(s) % 2`).
- `stack.pop()` inside the `if` short-circuits — safe because `not stack` is checked first.
- Don't forget the final `not stack` check; `"((("` passes the loop but is invalid.
- `ch in match` is O(1) dict lookup — faster and cleaner than chained `if/elif`.
- Common mistake: using `stack[-1]` without checking emptiness → IndexError on `")"`.

### 📷 Learning — Photography
> `2026-12-27 10:44:14`

#### 📷 Today's Concept: Street — Shooting in Busy Environments without Detection

**What it is:** Shooting candid street portraits in crowded spaces by blending into the environment and using techniques that let you capture natural moments before subjects notice you. It's about invisibility through behavior, gear setup, and timing rather than hiding.

**Why it matters:** People who sense a camera stiffen, pose, or turn away—killing the authenticity that makes street work compelling. Working undetected preserves genuine expressions, gestures, and the unguarded energy of busy places.

**How to apply it:**
1. **Dress and move like a local**—no camera bag, no lens hood, camera at hip or on a short strap. Walk at crowd pace, pause naturally, and shoot while seeming to check your phone or look past subjects.
2. **Pre-focus and zone shoot**—set focus manually or use AF-C with a small zone, then shoot from the hip without raising the camera to your eye. The raised-camera gesture is what triggers awareness.
3. **Use the crowd as cover**—position yourself behind groups, market stalls, or doorways. Shoot across the street or through gaps between people; bodies become your blind.
4. **Wait for the decisive moment, then take one frame**—machine-gunning draws attention. Anticipate gestures, light, or interactions and fire once.
5. **Shoot wide and crop later**—a 28–35mm field of view lets you capture scenes from a natural distance and crop in post, keeping you outside subjects' personal space.

**Sony A7C tip:** Enable **Silent Shooting** (Shutter > Silent Shooting > On) to kill the mechanical shutter sound, and assign **AF On** to a back button with **AF-C + Tracking: Flexible Spot S** so you can focus discreetly without half-pressing. The compact A7C body with the **FE 35mm f/1.8** or **Samyang 35mm f/2.8** keeps the rig small and unobtrusive.

**Common mistake:** Sneaking and hiding—ducking behind objects or acting suspiciously actually draws more attention. Confidence and natural behavior are the best camouflage; if noticed, smile, nod, and move on.

### 📚 Learning — Tech
> `2026-12-27 10:44:08`

#### 📚 Today's Concept: CAP Theorem

**What it is:** CAP Theorem states that a distributed data store can only guarantee two of three properties simultaneously: Consistency (all nodes see the same data), Availability (every request gets a response), and Partition tolerance (system works despite network failures). Since network partitions are unavoidable in distributed systems, you're really choosing between consistency and availability during a partition.

**When to use it:** Use it to guide database/architecture selection based on your domain's tolerance for stale data. A banking ledger needs CP (reject writes during partition to avoid double-spend); a social media feed can be AP (serve slightly stale posts rather than error out).

**Example:**
```python
# CP choice (e.g., etcd, ZooKeeper): during partition, minority side rejects writes
if not has_quorum():
    raise UnavailableError("Cannot guarantee consistency")

# AP choice (e.g., Cassandra, DynamoDB): accept writes, reconcile later
write_local(replica, data)  # eventual consistency via read repair / CRDTs
```

**Gotcha:** CAP applies *only during a network partition* — not in normal operation. Many engineers mistakenly think choosing "AP" means the system is always eventually consistent or that "CA" systems exist; in practice, partitions happen, so CA is not a real option for distributed systems. Also, "consistency" here means linearizability, not ACID transactions.

### 🎬 Learning — YouTube
> `2026-12-27 10:44:17`

#### 🎬 今日主題：生活 — 生活 Vlog 的剪輯節奏：快切 vs 留白
**類別：** 生活

**是什麼：** 快切是用短鏡頭密集堆疊資訊量，留白是刻意放慢、讓畫面呼吸。兩者交替，決定 Vlog 的觀看體感。

**為什麼重要：** 節奏單一會讓觀眾 30 秒內滑走；懂得快慢切換，即使素材普通也能留住人。

**怎麼做：**
1. 先寫「情緒曲線」：開場快切 3-5 顆（每顆 1-2 秒）抓注意力。
2. 中段留白：放一顆 5-8 秒的環境鏡（咖啡、街景），配旁白或環境音。
3. 用音樂當節拍器：快切對鼓點，留白段落降音量。
4. AI 工具輔助：用自動剪輯抓「無聲／移動」片段做快切草稿，再手動補留白鏡。
5. 每 60 秒安排一次節奏轉換，避免疲乏。

**新手常犯的錯：** 全片都快切，像幻燈片。避免法：每段快切後強制放一顆長鏡頭。

**延伸 idea：** 「一台 A7C、一杯咖啡、一個下午」——用快切拍備料與出門，留白拍窗邊光影與街頭慢鏡，結尾 10 秒靜止畫面收尾。
