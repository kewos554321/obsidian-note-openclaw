---
date: 2026-12-22
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-22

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

- **Claude 5.6 / Opus 5.6 全面主導討論** — Simon Willison 的總覽 ([176pts](https://simonwillison.net/2026/Dec/21/claude-5-6/))，但同時出現 Opus 5.6 拒絕數論/代數幾何研究 ([227pts](https://twitter.com/littmath/status/2135122318204526837)) 與家族族譜研究 ([27pts](https://news.ycombinator.com/item?id=51000903)) 的回報；有人做了自動切換模型的 plugin ([unrefuse](https://github.com/day50-dev/unrefuse))。**如果你用 Claude 做研究型工作，今天值得實測一下 refusal 行為。**
- **Agent 安全是今天的真議題** — JFrog 在 skills.sh 發現 4,000 個惡意 agent skills 夾帶 Windows infostealer ([285pts](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/))。**任何會安裝第三方 agent skill 的環境，今天先別裝。**
- **Google 發表 Gemini Helium** — 主打 intelligence/speed/efficiency，並擴展到 Google Antigravity 的 agentic robotics（規劃、模擬、硬體設計、人機互動）([公告](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/))。同時 OpenAI 發表 **Voyager** ([571pts](https://openai.com/index/voyager/)) — 兩家同週出招。
- **美股大漲、台股獨弱** — S&P 500 +2.12% 至 7,349.16，但 TAIEX -0.95% 至 39,144.58，是三者中跌幅最大。Watchlist 全面收紅（AVGO +2.76%、GOOGL +2.72%、SMCI +3.97%），**AI 複合體 risk-on，但本地市場在獲利了結**。
- **美國國會通過 AI 晶片出口限制** ([BBC](https://www.bbc.co.uk/news/articles/ckq66r34m9z0o)) — 在 Nvidia 醜聞後收緊對中國的技術優勢管制，對台灣供應鏈是中期變數，值得追蹤。

---

- 💻 **Tech**: Claude 5.6 討論爆量但伴隨 refusal 爭議；agent skill 供應鏈出現 4k 惡意套件；OpenAI Voyager 與 Gemini Helium 同日搶版面。
- 🤖 **AI 公司動態**: 無 OpenAI/Anthropic 實質更新，僅 Tesla 相關市場雜訊（SpaceX/Tesla 合併案暫緩）— 今日可略過。
- 🔵 **Google 動態**: Gemini Helium + Antigravity 機器人、EmbeddingGemma 生醫版、A2UI 協議、TFLite→LiteRT 遷移指南、Gemma 4 在 BigQuery 的 GRPO 微調。
- 📈 **Markets**: 美股強、台股弱、日股平 — 資金明顯偏向美國資產。
- 🏠 **台灣房市**: 量縮價穩，高總價撐盤；自住鎖捷運中古屋，投資看學區/園區小坪數租金報酬。
- 📊 **Watchlist**: AI 複合體幾乎全綠（SMCI +3.97% 領漲），僅 AMD -1.54%、TSLA -0.46% 收黑；估值數據全 N/A。
- 🌍 **World News**: 美 AI 晶片出口限制過關、烏克蘭 Zaporizhzhia 攻勢加劇、加薩空襲、格陵蘭總理應變計畫、加拿大建議民眾備現金防 AI 網攻。
- 📷 **Camera Deals**: 12 月年末出清 + 雙12 尾聲，PChome/momo 疊加信用卡回饋，光華現金價最好談，日本代購免稅 10% 但無台灣保固。
- 🤿 **Dive Gear Deals**: 冬季北部海況差，轉墾丁/小琉球/綠島；12 月是保暖裝備（防寒衣）旺季，二手社團換季出清議價

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-22 12:02:50`

#### Hacker News
- [DeepSeek prices may be causing Anthropic to influence government regulations](https://mutable.cc/blog/deepseek-is-crushing-anthropic/) ⭐141
- [Claude 5.6 Sonnet and Opus, provided Anthropic will let them work for you](https://simonwillison.net/2026/Dec/21/claude-5-6/) ⭐176
- [Upload your agent logs to accelerate open-source LLM research](https://commontraces.org/) ⭐532
- [Apple Container (2025)](https://github.com/apple/container) ⭐149
- [slean: A faster, drop-in Lean 4 toolchain that just works](https://github.com/vjeux/slean) ⭐19
- [Opus 5.6 blocks any research in number theory and algebraic geometry](https://twitter.com/littmath/status/2135122318204526837) ⭐227
- [Anthropic and Opus 5.6 safeguards block researching your own family tree](https://news.ycombinator.com/item?id=51000903) ⭐27
- [OpenAI Voyager](https://openai.com/index/voyager/) ⭐571
- [4k malicious agent skills on skills.sh deliver a Windows infostealer](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐285
- [Show HN: Pi, Claude Code and OpenCode plugin that switches when you hit refusals](https://github.com/day50-dev/unrefuse) ⭐3

#### HuggingFace
- [CyberPlayground: A Controllable Benchmark for Repository-Level Agentic Vulnerability Discovery](https://huggingface.co/papers/2612.18102)
- [Supercharging Visual Generation: Observations, Insights, and Recipes for Scaling Diffusion Reinforcement Learning](https://huggingface.co/papers/2612.26994)
- [Mind the Gap: Unraveling Cross-Modal Interference and Evidence Attribution in Omni Models](https://huggingface.co/papers/2612.19105)
- [Waifu2D: We Animate Illustrations For You](https://huggingface.co/papers/2612.20310)
- [Solving Tasks or Building Spaghetti Repositories? SpaghettiCodeBench: Benchmarking Repository Maintainability Beyond Task Completion](https://huggingface.co/papers/2612.25624)
- [Etak: General Embodied Navigation with Evolving Associative Memory and Agentic Harness](https://huggingface.co/papers/2612.30218)

#### ArXiv
- [A Graded Delegation Architecture for Agentic Commerce](http://arxiv.org/abs/2612.31368v1)
- [Stochastic Constraint Sampling for Energy-Based Constraint Satisfaction Problems: A Two-Stage Analysis](http://arxiv.org/abs/2612.33108v1)
- [DNPMorph: Direct Noise-Path Optimization for Smooth and Consistent Diffusion Morphing](http://arxiv.org/abs/2612.33102v1)
- [Frontier vision-language models match specialised models on chest X-rays and locate findings better](http://arxiv.org/abs/2612.33094v1)
- [Before, After, and Four Years On: How ChatGPT Changed Global and Sri Lankan IT Careers (2022-2026)](http://arxiv.org/abs/2612.33093v1)
- [Transformers Are Hard for Machines, Not Only for Circuits](http://arxiv.org/abs/2612.33089v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-22 12:02:54`

#### Tesla
- [Could Archer Aviation Near $3 Turn $1,000 Into $100,000 by 2036?](https://finance.yahoo.com/markets/stocks/articles/could-archer-aviation-near-3-012002516.html)
- [The SpaceX/Tesla Merger Is Off (For Now) and Microsoft Wants More AI Safety](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-merger-off-now-000501437.html)
- [Stock Market Today, Dec. 21: Rivian Jumps Amid Autonomy and Santa Claus Rally Optimism](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-21-230519437.html)

### 🔵 Google 動態
> `2026-12-22 12:02:52`

#### Google AI Blog
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
- [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- [Try the new Google Finance app on iOS for real-time market data and instant insights.](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/)
- [What artists taught us about creative tools in 2026](https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/)
#### Google Blog
- [Spot market shifts faster with Google Trends in Ask Advisor.](https://blog.google/products/marketingplatform/analytics/google-trends-ask-advisor/)
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Here’s how we help cities time traffic lights to cut emissions.](https://blog.google/innovation-and-ai/models-and-research/google-research/green-light-ask-a-scientist-video/)
#### Google Developers
- [Using decision models with A2UI](https://developers.googleblog.com/using-decision-models-with-a2ui/)
- [Go agentic across robotics domains with Gemini Helium and Google Antigravity](https://developers.googleblog.com/go-agentic-across-robotics-domains-with-gemini-helium-and-google-antigravity/)
- [Upgrading from TensorFlow Lite to LiteRT for faster, smaller, more capable apps](https://developers.googleblog.com/upgrading-from-tensorflow-lite-to-litert-for-faster-smaller-more-capable-apps/)
- [Self evolving AI in practice: Six emerging enterprise patterns](https://developers.googleblog.com/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/)
- [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-22 12:02:56`

#### Indices
- S&P 500: 7,349.16 ▲2.12%
- 台股加權: 39,144.58 ▼0.95%
- 日經 225: 61,390.28 ▼0.08%

### 🏠 台灣房市
> `2026-12-22 12:03:40`

#### AI 分析
**1. 整體趨勢**
2026年底台灣房市呈「量縮價穩、高總價撐盤」格局：信用管制與房貸緊縮壓抑交易量，但精華區高總價住宅仍有實價成交支撐，價格未見明顯鬆動。租賃市場活躍，短租、可租補、寵物友善物件供給增加，反映買方觀望、租屋需求遞延。

**2. 值得注意的地區與物件**
- **高總價住宅大樓**：實價登錄單價落在27.5萬～45.7萬/㎡（約每坪91萬～151萬），144.7㎡成交單價45.6萬/㎡最高，顯示台北核心區小坪數高單價、大坪數總價破億的雙軌結構。
- **桃園、台中、台南租賃熱區**：桃園大廟商圈、台中一中街、台南東橋重劃區掛牌密集，主打可短租、可租補、含車位，反映就業與學區租屋剛需。
- **新北中和、台中大里**：捷運中和站周邊中古屋、大里全新電梯別墅為自住型產品主力，總價帶相對親民。

**3. 給自住者**
優先鎖定捷運站周邊中古大樓或重劃區新成屋，議價空間較2024年擴大；留意貸款成數與利率，避免追高總價。租屋者可利用「可租補、可短租」物件降低轉換成本。

**4. 給投資者**
高總價產品流動性低、持有成本高，短線轉手風險大；建議聚焦租賃需求穩定的學區、產業園區周邊小坪數物件，以租金報酬率為核心，勿以增值預期進場。

**5. 風險提醒**
實價登錄高總價樣本數少，易高估區域行情；信用管制與囤房稅2.0持續發酵，持有成本上升，投資前應以現金流壓力測試為準。

#### 591 最新
- [桃園市桃園區桃源街桃園大廟|室內機車/代收垃圾/獨立網路/可短租/友善毛孩🍒](https://rent.591.com.tw/rent-detail-22556954.html)
- [台中市北區一中街🌈真一房一廳✅中科大✅一中街✅氣密窗✅流理台✅子母車✅台體](https://rent.591.com.tw/rent-detail-22555064.html)
- [台北市中山區松江路AP10租松江南京站｜近捷運｜一層一戶｜採光明亮](https://rent.591.com.tw/rent-detail-22550330.html)
- [台中市大里區大里路406巷我是承辦~大里全新電梯別墅｜6米面寬好停車](https://sale.591.com.tw/sale-detail-21468476.html)
- [台南市永康區東橋五路🏡林媽媽租屋-全新東橋2房-含管含平車-可寵可雙租補🌳](https://rent.591.com.tw/rent-detail-22556950.html)
- [台北市信義區松高路🌟🌟【市府站】跨國企業首選｜優質辦公室｜周邊機能佳](https://rent.591.com.tw/rent-detail-22457350.html)
- [台北市中山區植福路R01租劍南路站有車位裝潢精美質感佳](https://rent.591.com.tw/rent-detail-22370474.html)
- [新北市中和區永和路90巷獨家🔥捷運中和站~近大全聯~方正美鼎家](https://sale.591.com.tw/sale-detail-21468406.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-22 12:03:18`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 141.44 ▲0.16% |
| Market Cap | $3.39T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.79 |
| Beta | 2.32 |
| 52-Week | 118.25 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Will Netflix Bounce Back in 2027? Hollywood Execs Think It's a Buy.](https://finance.yahoo.com/markets/stocks/articles/netflix-bounce-back-2027-hollywood-025002193.html) — Motley Fool
- [Moonshot Unveils New AI Model With Focus on Speed, Affordability](https://finance.yahoo.com/technology/ai/articles/moonshot-unveils-ai-model-focus-022130728.html) — Bloomberg
- [Broadcom To Lead The Next Big Wave Of AI Chips After Nvidia, Says Morningstar — Here Are 4 Other Stock Picks For 2027](https://finance.yahoo.com/markets/stocks/articles/broadcom-lead-next-big-wave-021543292.html) — Stocktwits

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 504.94 ▼1.54% |
| Market Cap | $828.15B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.08 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Wall Street and oil gain as investors eye AI, inflation risks](https://finance.yahoo.com/markets/world-indices/articles/shares-rise-asia-inflation-nvidia-005107009.html) — Reuters
- [28 of 30 Chip Stocks Are Now Beating Nvidia](https://finance.yahoo.com/markets/stocks/articles/28-30-chip-stocks-now-193201581.html) — 24/7 Wall St.
- [OpenAI Unveils GPT-Ada as AI Access Battle With Anthropic Intensifies](https://finance.yahoo.com/technology/ai/articles/openai-unveils-gpt-ada-ai-193008017.html) — Benzinga Prediction Markets

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 458.76 ▲1.46% |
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
- [How Investors Are Reacting To Microsoft (MSFT) AI Cyber Threat Warning](https://finance.yahoo.com/markets/stocks/articles/investors-reacting-microsoft-msft-ai-020910685.html) — Simply Wall St.
- [‘We Should Not Have Transition of Value From One Generation to the Next,’ Says Microsoft AI CEO Mustafa Suleyman, Who Just Called for a Massive Inheritance Tax Increase. A 68-Year-Old Widow With $2 Million Owes No Federal Estate Tax Today](https://finance.yahoo.com/economy/policy/articles/not-transition-value-one-generation-011700727.html) — 24/7 Wall St.
- [3 Cybersecurity Stocks Investors Are Watching As AI Threats Put Verification In Focus](https://finance.yahoo.com/markets/stocks/articles/3-cybersecurity-stocks-investors-watching-010932218.html) — Simply Wall St.

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 290.16 ▲2.72% |
| Market Cap | $3.52T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.25 |
| Beta | 1.20 |
| 52-Week | 259.00 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Dow, S&P 500 Futures Climb, Nasdaq Futures Slip Overnight As Markets Hope For Santa Claus Rally — SPCX, PLTR, GLD, SKHY In Focus](https://finance.yahoo.com/markets/stocks/articles/dow-p-500-futures-climb-033942171.html) — Stocktwits
- [Is Alphabet Stock a Buy After Google's Gemini Tied Claude Opus on an AI Test at About a Third of the Cost?](https://finance.yahoo.com/technology/ai/articles/alphabet-stock-buy-googles-gemini-014302340.html) — Motley Fool
- [Primoris Services (PRIM) Stock Looks Reasonable Despite A 44% Cash Flow Gap](https://finance.yahoo.com/markets/stocks/articles/primoris-services-prim-stock-looks-001303704.html) — Simply Wall St.

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 269.62 ▲1.98% |
| Market Cap | $2.92T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.74 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Could Archer Aviation Near $3 Turn $1,000 Into $100,000 by 2036?](https://finance.yahoo.com/markets/stocks/articles/could-archer-aviation-near-3-012002516.html) — Motley Fool
- [S&P 500 Jumps For Fourth Session Amid A Resurgence In AI Rally — NVDA, ANT, DKNG, AMZN, UBER In Focus](https://finance.yahoo.com/markets/stocks/articles/p-500-jumps-fourth-session-001746710.html) — Stocktwits
- [3 Nuclear Energy Stocks for AI Data Center Power](https://finance.yahoo.com/energy/articles/3-nuclear-energy-stocks-ai-001440348.html) — Simply Wall St.

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 722.49 ▲1.41% |
| Market Cap | $1.85T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.77 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Stock Market Today, Dec. 21: Google Parent Alphabet Rises on Praise for Gemini Helium AI Model](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-21-222015166.html) — Motley Fool
- [Oracle stock rises on AI trade optimism, US government data initiative](https://finance.yahoo.com/markets/article/oracle-stock-extends-gains-as-ai-trade-rebounds-143718155.html) — Yahoo Finance
- [Opinion: “Rates Are Not the Wall. Time Is the Wall.” Amazon and Meta Need Their AI to Pay Off Sooner](https://finance.yahoo.com/technology/ai/articles/opinion-rates-not-wall-time-213614762.html) — TIKR

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 399.79 ▲2.76% |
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
- [Broadcom To Lead The Next Big Wave Of AI Chips After Nvidia, Says Morningstar — Here Are 4 Other Stock Picks For 2027](https://finance.yahoo.com/markets/stocks/articles/broadcom-lead-next-big-wave-021543292.html) — Stocktwits
- [Oracle stock rises on AI trade optimism, US government data initiative](https://finance.yahoo.com/markets/article/oracle-stock-extends-gains-as-ai-trade-rebounds-143718155.html) — Yahoo Finance
- [Is KLA (KLAC) Still Undervalued On Its New Board Appointment?](https://finance.yahoo.com/markets/stocks/articles/kla-klac-still-undervalued-board-220627776.html) — Simply Wall St.

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 197.20 ▲2.39% |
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
- [Micron’s Phone and PC Unit Grew Just 3% and Missed Estimates by 5%. Consumers Are Pushing Back on Memory Prices](https://finance.yahoo.com/markets/stocks/articles/micron-phone-pc-unit-grew-005023312.html) — TIKR
- [ARM Holdings Has More Than Halved Over Half a Year: Barclays Says 70% Returns Within Reach](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-more-halved-over-121716240.html) — 24/7 Wall St.
- [OpenAI Faces “Harsher Demands From Lenders.” Arm Has a Big Problem: SoftBank’s $25 Billion Arm-Backed Loan](https://finance.yahoo.com/markets/stocks/articles/openai-faces-harsher-demands-lenders-070322930.html) — TIKR

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 207.04 ▲1.36% |
| Market Cap | $477.58B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 44.36 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Michael Burry Exits Nvidia Completely In Less Than A Week, Re-Shorts Palantir Over ‘Laughable’ Valuation](https://finance.yahoo.com/markets/stocks/articles/michael-burry-exits-nvidia-completely-232649600.html) — Stocktwits
- [Cathie Wood Is Selling Palantir. Is the AI Stock Still a Buy for 2027?](https://finance.yahoo.com/technology/ai/articles/cathie-wood-selling-palantir-ai-215001666.html) — Motley Fool
- [Anthropic vs. Palantir: Which Valuation Is Harder to Justify?](https://finance.yahoo.com/markets/stocks/articles/anthropic-vs-palantir-valuation-harder-212501356.html) — Motley Fool

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 26.45 ▲3.97% |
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
- [What Supermicro's Petascale Storage Launch Means For Shareholders](https://finance.yahoo.com/markets/stocks/articles/supermicros-petascale-storage-launch-means-181127147.html) — Simply Wall St.
- [Nvidia Is Driving “About a Quarter of S&P Earnings Growth,” per Goldman. Index Funds Can’t Escape Its Slump](https://finance.yahoo.com/markets/stocks/articles/nvidia-driving-quarter-p-earnings-172032728.html) — TIKR
- [Super Micro Computer (SMCI) Unveiled A Petascale All Flash Storage Server](https://finance.yahoo.com/technology/articles/super-micro-computer-smci-unveiled-171438317.html) — Simply Wall St.

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 391.54 ▼0.46% |
| Market Cap | $1.55T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.21 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Could Archer Aviation Near $3 Turn $1,000 Into $100,000 by 2036?](https://finance.yahoo.com/markets/stocks/articles/could-archer-aviation-near-3-012002516.html) — Motley Fool
- [The SpaceX/Tesla Merger Is Off (For Now) and Microsoft Wants More AI Safety](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-merger-off-now-000501437.html) — Motley Fool

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 672.50 ▲1.75% |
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
- [4 Big ETF Takeaways as 2026 Comes to a Close](https://finance.yahoo.com/markets/options/articles/4-big-etf-takeaways-2026-012745089.html) — etf.com
- [ETF Inflows Near $117B as 2026 Total Climbs to $2.16T](https://finance.yahoo.com/markets/stocks/articles/etf-inflows-near-117b-2026-230518360.html) — etf.com
- [The S&P 500 Rose 1% Three Days Straight](https://finance.yahoo.com/markets/stocks/articles/p-500-rose-1-three-205004153.html) — Trefis

## 🌍 News

### 🌍 World News
> `2026-12-22 12:03:42`

- [US Congress passes AI chip export restrictions in wake of Nvidia scandal](https://www.bbc.co.uk/news/articles/ckq66r34m9z0o?at_medium=RSS&at_campaign=rss)
- [Ukrainians in 'tormented city' see life upended by Russian strikes](https://www.bbc.co.uk/news/articles/cqrkkm5v2038o?at_medium=RSS&at_campaign=rss)
- [Large mosaic unearthed at school where Aristotle taught Alexander the Great](https://www.bbc.co.uk/news/articles/c9j3356xl2rno?at_medium=RSS&at_campaign=rss)
- [Israeli strikes in Gaza kill seven, health officials say, after Eisenkot meets Board of Peace](https://www.bbc.co.uk/news/articles/cmlyy90dlxdvo?at_medium=RSS&at_campaign=rss)
- [Two polar bears killed in Iceland after rare sighting in country](https://www.bbc.co.uk/news/articles/c5evvjwm0l7no?at_medium=RSS&at_campaign=rss)
- [Drug-carrying drones leave India's Punjab gripped by fear and addiction](https://www.bbc.co.uk/news/articles/c6pw4grlzepvo?at_medium=RSS&at_campaign=rss)
- [Greenland's PM says plan made in case he was seized by US](https://www.bbc.co.uk/news/articles/c6reed4zxn88o?at_medium=RSS&at_campaign=rss)
- [Why Canada is asking citizens to keep cash on hand](https://www.bbc.co.uk/news/articles/cm3eejk80n51o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-22 12:03:49`

#### AI Tips
# 📸 台灣攝影器材採購 & 今日技巧（2026-12-22）

## 一、購買優惠：台灣買相機哪裡最划算？

**1. PChome 24h**
- 適合：公司貨、刷卡分期、快速到貨
- 12月重點：**雙12檔期尾聲 + 年末出清**，留意「滿萬折千」與信用卡回饋疊加（國泰、台新常有 3–5%）
- 提醒：比價時看「含稅含運總價」，別只看標價

**2. momo購物網**
- 適合：機身+鏡頭組合、贈品多（記憶卡、相機包）
- 12月重點：**年終慶**常有「登記送」mo幣，等於再折 3–8%
- 提醒：確認是「台灣公司貨」還是「平行輸入」，保固差很多

**3. 光華商場（台北）／建國路（高雄）**
- 適合：議價、當場試機、買二手鏡頭
- 12月重點：**年底店家衝業績，現金價最好談**，可問「現金價 vs 刷卡價」差多少
- 提醒：一定要**當場驗貨**（快門數、入塵、對焦馬達聲），並索取保固卡

**4. 日本代購（Bic Camera / Map Camera / 二手 KITAMURA）**
- 適合：日系鏡頭、二手品項多、匯率有利時
- 12月重點：日本**年末促銷 + 免稅 10%**，但注意匯率與運費
- 提醒：**水貨無台灣保固**，維修要寄回日本；確認電壓與韌體語言

**5. 二手（DCView、蝦皮、Facebook 社團、Mercari）**
- 適合：預算有限、買停產鏡頭
- 12月重點：**年底換機潮，二手釋出多**，議價空間大
- 提醒：面交驗貨、查快門數（用 ShutterCount App）、確認無摔無修

**🎯 12月

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-22 12:03:52`

#### AI Tips
# 台灣潛水裝備購買＆12月實用建議（2026-12-22）

## 【購買優惠】

**實體店（可試穿、可議價）**
- **台北**：潛水貨倉（松山）、海人潛水、Blue Ocean（多家分店）— 冬季平日客少，試穿體驗好，可談配件搭售折扣。
- **台中**：潛水主義、Ocean Gate — 中部潛友常去，維修保養也方便。
- **高雄/墾丁**：墾丁大街周邊店家（如台灣潛水、水世界）— 12月淡季，老闆有空慢慢聊，常有出清價。
- **建議**：先電話/FB私訊問「12月有沒有年終出清或展示品折扣」，再決定跑哪家。

**線上＆社團**
- **PChome / momo**：12月有雙12尾聲＋年終檔期，防寒衣、蛙鞋、電腦錶常有信用卡回饋疊加。
- **Facebook社團**：「台灣潛水二手交流」「潛水裝備買賣」— 12月是**換季出清高峰**（有人賣夏季輕裝、也有人趁年終升級賣舊電腦錶），議價空間大；面交驗貨、當面試尺寸最保險。
- **蝦皮**：注意賣家評價與是否為公司貨（保固差很多）。

**12月季節提示**
- 台灣東北季風強，**北部/東北角海況差、能見度低**，多數人轉往**墾丁、小琉球、綠島**（綠島冬季仍可潛，但船班看天候）。
- 因此12月是**買「保暖裝備」的旺季**：防寒衣

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-22 12:03:46`

#### AI Flight Tips — December
**Japan (Tokyo/Osaka/Sapporo)** — December is peak (year-end travel + ski season for Sapporo); fares spike Dec 20–Jan 3. Book 8–12 weeks ahead; for late-Dec travel you're already late, so target Jan–Feb departures instead. Cheapest: Peach/Scoot to Osaka, Tigerair to Tokyo; Sapporo via Osaka on Peach often beats direct. Watch EVA/China Airlines early-bird sales (usually spring) and Peach's winter flash sales.

**Thailand (Bangkok/Chiang Mai)** — December is peak (cool season, high season); Chiang Mai especially books out. Book 6–10 weeks ahead; shoulder Jan–Feb is cheaper. Cheapest: Thai Lion Air, AirAsia, or Scoot via Singapore; direct on EVA/China Airlines only if on sale. Watch AirAsia's "Big Sale" (usually quarterly) and Thai Lion flash fares.

**Europe (any major city)** — December is peak for Christmas markets through Dec 24, then drops sharply; late Dec–early Jan is off-peak for business routes. Book 12–16 weeks ahead for peak; 8–10 weeks for January. Cheapest: China Eastern/China Southern via Shanghai, or Turkish via Istanbul; Emirates/Qatar via Gulf often undercut direct. Watch China Eastern's Taiwan–Europe promos and Turkish Airlines' winter sales.

**USA (West/East Coast)** — December is peak Dec 15–Jan 5 (holiday travel); early December is off-peak. Book 10–14 weeks ahead for holiday dates; 6–8 weeks for January. Cheapest: China Airlines/EVA direct to LAX/SFO/SEA are competitive; for East Coast, Delta/United via Tokyo or Korean Air via Seoul. Watch EVA's "Early Bird" and China Airlines' anniversary sales (usually spring/fall).

**Egypt (Cairo)** — December is peak (mild winter is high season for tourism); fares firm. Book 10–14 weeks ahead. No direct TPE–CAI; cheapest is Turkish via Istanbul, or Emirates/Qatar via Gulf; EgyptAir via Bangkok is an option. Watch Turkish Airlines' winter promos and Qatar's "Early Bird" fares.

**Australia (Sydney/Melbourne)** — December is peak (summer holidays + Christmas); Dec 20–Jan 10 is the most expensive window. Book 12–16 weeks ahead; late Jan–Feb is cheaper. Cheapest: China Airlines/EVA direct to SYD/MEL are often the value pick; Scoot via Singapore or AirAsia via KL for budget. Watch China Airlines' Australia sales and Scoot's "Fly" promos.

**Cross-cutting tip:** For all peak-December routes, set fare alerts now and book within 48 hours of a dip — December inventory only tightens. If dates are flexible, shifting departure to Jan 5–15 typically cuts fares 20–35% across all these markets.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-22 12:03:54`

#### 📚 Today's Concept: Dividend Yield and Payout Ratio

What it is: Dividend yield is the annual dividend per share divided by the stock price, showing the cash return you get for each dollar invested. Payout ratio is dividends divided by earnings per share, showing what fraction of profit the company returns to shareholders versus keeping for growth.

Why it matters: Yield tells you income potential, while payout ratio tells you whether that dividend is sustainable. A high yield with a low payout ratio is healthy; a high yield with a payout above 100% means the company is paying out more than it earns and may cut the dividend.

Example: Company A trades at $50, pays $2.00 annual dividend, and earns $4.00 EPS. Yield = 2.00/50 = 4%. Payout ratio = 2.00/4.00 = 50% — half of profits returned, half reinvested. Company B trades at $20, pays $2.00, earns $1.50 EPS. Yield = 10%, payout = 133% — paying out more than it earns, a red flag.

Rule of thumb: Treat payout ratios above 80-100% as a warning sign, and always check yield alongside payout ratio — a suspiciously high yield often signals a dividend at risk of being cut.

### 🧩 LeetCode Blind 100
> `2026-12-22 12:03:59`

#### 🧩 Blind 100 — 739. Daily Temperatures [Stack]
**連結:** https://leetcode.com/problems/daily-temperatures/
> 📅 **Today's Daily Challenge:** #3871 Minimum Deletions for At Most K Distinct Characters [Easy] — Tags: Hash Table, String, Greedy, Sorting, Counting — https://leetcode.com/problems/minimum-deletions-for-at-most-k-distinct-characters/

# 739. Daily Temperatures

**Problem Type:** Monotonic Stack (decreasing stack)

**Key Insight:** For each day, we need the *next* day with a strictly higher temperature. A monotonic decreasing stack of indices lets us resolve answers in one pass — when a new temperature exceeds the stack top, that top's answer is found.

**Approach:**
1. Maintain a stack of indices with **decreasing** temperatures (from bottom to top).
2. Iterate `i, t` over `temperatures`:
   - While stack is non-empty and `t > temperatures[stack[-1]]`: pop `j`, set `res[j] = i - j`.
   - Push `i`.
3. Any indices left in the stack have no warmer day → remain `0`.

**Python3 Solution:**
```python
class Solution:
    def dailyTemperatures(self, temperatures: list[int]) -> list[int]:
        n = len(temperatures)
        res = [0] * n
        stack = []  # indices, temps strictly decreasing
        for i, t in enumerate(temperatures):
            while stack and t > temperatures[stack[-1]]:
                j = stack.pop()
                res[j] = i - j
            stack.append(i)
        return res
```

**Complexity:** Time O(n) | Space O(n)

**Blind 100 Note:** Canonical monotonic stack problem — teaches the "next greater element" pattern where you resolve answers lazily as you scan. Practice: **496. Next Greater Element I**, **503. Next Greater Element II**, **84. Largest Rectangle in Histogram**, **42. Trapping Rain Water**, **901. Online Stock Span**.

**Contest Tips:**
- Use **strict** `>` (not `>=`) — equal temps don't count as warmer.
- Store **indices**, not values — you need the distance `i - j`.
- Leftover stack entries stay `0` (no warmer day) — don't forget to leave them.
- Common mistake: pushing values instead of indices, or using `>=` which breaks ties.
- Variant: for "previous greater/smaller", iterate left-to-right and pop on the opposite comparison; for "next smaller", flip the inequality.
- Python micro-trick: `res = [0] * n` is faster than `[0 for _ in range(n)]`; local-bind `temps = temperatures` if you want to shave a bit more.

### 📷 Learning — Photography
> `2026-12-22 12:04:04`

#### 📷 Today's Concept: Sony A7C — Custom Button Setup for Efficient Shooting

**What it is:** Custom button setup means reassigning the Sony A7C's buttons and dials so the settings you change most—ISO, focus mode, metering—sit under your thumb instead of buried in menus. It's the difference between reacting to a moment and fumbling for it.

**Why it matters:** Street and portrait work lives on split-second decisions; a missed focus mode or exposure comp tweak costs you the shot. Good button layout keeps your eye at the viewfinder and your hands on the camera.

**How to apply it:**
1. Map **C1** to Focus Mode (AF-S/AF-C/MF) and **C2** to Focus Area—you'll switch these constantly between street and portrait.
2. Set the **control wheel center button** to Eye AF (or AF On) so your thumb triggers tracking without leaving the shutter.
3. Assign **C3** (or the movie button) to Metering Mode, and use the **rear dial** for Exposure Compensation in Aperture Priority.
4. Set **Fn menu** to your six most-used items: ISO, White Balance, Creative Look, Silent Shutter, Peaking, and APS-C/Super 35mm crop.
5. For video, map **C1** to Movie recording and set the **front dial** to audio levels or shutter speed.

**Sony A7C tip:** Enable **My Menu** (Menu > My Menu1) and register your top 10 settings—it's faster than scrolling the main menu on the compact body. Pair with the 35mm f/1.8 for a light street/portrait kit.

**Common mistake:** Over-assigning buttons so nothing sticks in muscle memory. Pick 4–5 critical functions, shoot with them for a week, then refine—don't remap daily.

### 📚 Learning — Tech
> `2026-12-22 12:04:01`

#### 📚 Today's Concept: Database Indexing Strategies

**What it is:** A database index is a data structure (usually a B-tree) that lets the engine find rows without scanning the whole table. Indexing strategies are the decisions about which columns to index, what type (single, composite, covering, partial), and how to keep them useful.

**When to use it:** Index columns used in `WHERE`, `JOIN`, and `ORDER BY` clauses on large tables. Example: an orders table with millions of rows queried by `customer_id` and `created_at` — a composite index on `(customer_id, created_at)` makes per-customer date-range lookups fast.

**Example:**
```sql
CREATE INDEX idx_orders_customer_date
  ON orders (customer_id, created_at);
```
Column order matters: `(customer_id, created_at)` serves queries filtering on `customer_id` alone or both columns, but not `created_at` alone.

**Gotcha:** More indexes are not better. Every index slows down `INSERT`/`UPDATE`/`DELETE` and consumes storage. Also, wrapping an indexed column in a function (`WHERE YEAR(created_at) = 2024`) or using a leading wildcard (`LIKE '%foo'`) prevents the index from being used — a common reason "the index exists but the query is still slow."

### 🎬 Learning — YouTube
> `2026-12-22 12:04:06`

#### 🎬 今日主題：Script — 說故事結構：英雄旅程套用在 Vlog
**類別：** 腳本

**是什麼：** 英雄旅程是把影片分成「日常→遭遇挑戰→克服→改變」的敘事弧線。Vlog 用它，觀眾會跟著你經歷一趟有起伏的旅程，而不是看流水帳。

**為什麼重要：** 有結構的 Vlog 完播率明顯較高，也讓觀眾對「你這個人」產生記憶點，訂閱轉換率跟著提升。

**怎麼做：**
1. 開場 15 秒先丟「鉤子」：一個問題、意外或目標（例如「今天要挑戰只用一顆鏡頭拍完旅行」）。
2. 設定小關卡：迷路、天氣、器材出包都算，別急著剪掉。
3. 安排轉折點：一個決定或發現，讓故事換方向。
4. 結尾給「改變」：學到什麼、下次會怎麼做，一句話收尾。
5. 剪輯時用 AI 工具（如 Descript、CapCut 自動字幕）先粗剪出時間軸，再手動補節奏。

**新手常犯的錯：** 把旅程拍成「行程紀錄」而非「故事」。避免方法：拍攝前先寫一句「這支片的主角遇到什麼困難」，沒答案就先別開拍。

**延伸 idea：** 「一機一鏡挑戰」——只帶 A7C 加一顆 35mm，拍一天城市漫遊，記錄你如何用單一焦段解決構圖難題，結尾分享三個學到的技巧。
