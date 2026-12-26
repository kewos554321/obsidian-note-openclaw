---
date: 2026-12-26
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-26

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

- **Claude Opus 5.6 登上 Artificial Analysis Intelligence Index 第一** — 但同時有員工爆料其「對規則與護欄的偏執」，HN 上也出現質疑 Anthropic 是否用已 opt-out 的 Claude 對話來建 RL 環境的討論。值得留意，尤其你若依賴 CoT 做監控。[Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) · [Ask HN](https://news.ycombinator.com/item?id=51050528)
- **兩篇論文質疑 LLM 的「內省能力」** — 模型回報自身偏誤或行為變化的能力有限，reasoning 可能只是「不在場證明」而非真正自我觀察。對有做 CoT oversight 的團隊是重要警訊。[Reasoning as Alibi](https://huggingface.co/papers/2612.34295) · [Observing Own Bias](https://huggingface.co/papers/2612.34280)
- **台股加權大漲 2.06% 至 38,040，跑贏 S&P 500（+1.54%）** — 風險偏好明顯回升；但日經 225 逆勢下跌 0.61%，區域走勢分歧，留意後續是否跟進。
- **AI 晶片股分歧：Broadcom +2.43%、NVDA +0.72%，AMD −1.34%、ARM −1.25%** — SMCI 暴漲 6.54% 但仍是清單中波動風險最高者；watchlist 的 P/E、ROE、FCF 全為 N/A，基本面判讀受限。
- **中國警告美國晶片法案恐引發全球經濟混亂**，川普也承認該法案「可能導致大規模貿易戰，甚至更糟」— 對半導體供應鏈與台廠是持續性風險因子。[BBC](https://www.bbc.co.uk/news/articles/c9x22ny8pjpno)

---

- 💻 **Tech & AI**: Claude Opus 5.6 登頂智慧指數；agent harness 自我改進（RSIBench）與 LLM 內省懷疑論成焦點；世界模型 vs VLA 對比出爐。
- 🤖 **AI 公司動態**: 今日無 OpenAI／Anthropic 更新，全為 Tesla 相關（FSD 獲 Musk 盛讚、$29,990 新車、GM 股價連兩年跑贏 Tesla）。
- 🔵 **Google 動態**: EmbeddingGemma 生醫版、Ironwood TPU 上 Hybrid MoE 分離式服務、ADK+MCP 供應鏈平台、A2UI agent-to-UI 協議、Gemma 4 RL 微調。
- 📈 **Markets**: 台股領漲 +2.06%，S&P 500 +1.54%，日經逆勢 −0.61%，整體偏多但區域分歧。
- 🏠 **台灣房市**: 量縮價穩、高總價撐盤；自住鎖定捷運＋管理型成屋，投資避高總價、留意林口／北屯供給壓力。
- 📊 **Watchlist**: AVGO、SMCI 領漲，AMD、ARM 走弱；估值欄位全 N/A，僅能看價格動能。
- 🌍 **World News**: 俄羅斯停火到期後飛彈襲基輔、中國警告美晶片法、美東風暴癱瘓聖誕旅運、剛果金洪水至少 115 死、教宗聖誕為烏克蘭／加薩／蘇丹兒童祈禱。
- 📷 **Camera Deals**: 12 月下旬光華／NOVA 議價空間最大；PChome／momo 年終感謝祭信用卡加碼；日本代購注意保固與關稅。
- 🤿 **Dive Gear Deals**: 12 月淡季＋店家換季出清，防寒衣（3mm→5mm）與過季蛙鞋議價空間大；二手防寒衣務必當面試穿檢查縫線拉鍊。
- ✈️ **Flight Tips**: 12 月為日／泰／歐／美／埃及旺季，建議提前 8–16 週訂；LCC 與中東轉機是省錢主力，留意年末 flash sale。
- 📚 **Learning — Finance**: 空頭持倉與

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-26 11:13:37`

#### Hacker News
- [Claude Opus 5.6 takes the #1 spot on the Artificial Analysis Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6) ⭐48
- [Evil Attractor States in LLMs](https://www.lesswrong.com/posts/Ya4d5kYsj4Epxo4W9/evil-attractor-states-in-llms) ⭐98
- [Astronauts conduct Christmas Eve spacewalk to repair ISS](https://www.washingtonpost.com/world/2026/12/24/astronauts-conduct-christmas-eve-spacewalk-repair-iss/) ⭐130
- [Daedlock/hyperbox: Hyper fast email client. Linux, macOS and Windows](https://github.com/daedlock/hyperbox) ⭐131
- [The Grug Brained Developer (2022)](https://grugbrain.dev/) ⭐589
- [Bash is the only tool a coding agent needs](https://ytimesy.com/blog/bash-only) ⭐75
- [Ask HN: Does Anthropic use opted-out Claude traces to build RL environments?](https://news.ycombinator.com/item?id=51050528) ⭐266
- [Hardening Neural Networks for Space](https://bair.berkeley.edu/blog/2026/12/22/hardening-intelligence/) ⭐18
- [Anthropic employee confirms Opus 5.6's paranoia about rules and guardrails](https://twitter.com/_sholtodouglas/status/2136543791209455758) ⭐243
- [How Google builds a data center supply chain AI platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/) ⭐54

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
> `2026-12-26 11:13:42`

#### Tesla
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html)
- [Tesla's new $29,990 car comes with an expensive catch](https://finance.yahoo.com/markets/stocks/articles/teslas-29-990-car-comes-190300481.html)
- [‘Tesla FSD Is Mindblowing,’ Says Elon Musk, Who Also Floated 200 MPGe for Cybercab. Tesla Has Jumped 8% in a Week](https://finance.yahoo.com/markets/stocks/articles/tesla-fsd-mindblowing-says-elon-170717835.html)
- [GM Is About to Beat Tesla Stock Two Years in a Row for the First Time Since Its 2010 IPO](https://finance.yahoo.com/markets/stocks/articles/gm-beat-tesla-stock-two-164246793.html)

### 🔵 Google 動態
> `2026-12-26 11:13:39`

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
> `2026-12-26 11:13:43`

#### Indices
- S&P 500: 7,430.93 ▲1.54%
- 台股加權: 38,040.02 ▲2.06%
- 日經 225: 60,245.04 ▼0.61%

### 🏠 台灣房市
> `2026-12-26 11:14:32`

#### AI 分析
**1. 整體趨勢**
2026年底台灣房市呈「量縮價穩、高總價撐盤」格局：信用管制與房貸緊縮壓抑交易量，但精華區高總價住宅仍有實價支撐，單價站上每坪90萬至150萬元（換算每平方公尺約27萬至45萬元）。租賃市場因買方觀望而需求穩定，捷運沿線小宅、套房去化較快。

**2. 值得注意的地區與物件**
- **台北市信義計畫區、松山區**：實價登錄高總價住宅單價達每平方公尺45萬元（約每坪149萬元），顯示蛋黃區抗跌；信義區飯店式管理一房、中山國中站貓咪友善套房反映租賃需求集中在捷運與管理型物件。
- **台南東區（南紡、副都心）**：崇賢一路露臺三房、中華東路角窗店面掛牌，顯示南台灣資金轉向「稀有格局＋店面」；但東區單價已高，需留意追高風險。
- **新北林口**：工六路套房、中山路四房車位供給多，屬自住型產品，租金報酬率較穩但轉手競爭大。
- **台中北屯**：四套房臨路別墅屬投資型產品，需計算滿租率與管理成本。

**3. 對自住者建議**
優先鎖定捷運站步行10分鐘內、有管理與垃圾代收的成屋；林口、北屯等供給量大區域可議價，避免預售屋高槓桿。台南東區若自住可選副都心新成屋，但勿追高單價。

**4. 對投資者建議**
高總價住宅單價已高，租金報酬率偏低，不宜短線進出；可關注台北市套房、林口四房車位等「總價可控、租需穩定」物件。店面（如台南東區角窗）需實地評估人流與租金承受力，並預留空置期。

**5. 風險提醒**
信用管制未鬆綁前，高總價產品流動性差；實價登錄高單價多為個案，勿直接外推全區。租賃市場雖穩，但供給增加區域（林口、北屯）租金漲幅有限，投資前應以保守滿租率試算。

#### 591 最新
- [台北市松山區民權東路三段103巷中山國中站，兩面採光，貓咪友善，垃圾代收，水泥隔間](https://rent.591.com.tw/rent-detail-22576702.html)
- [台北市信義區信義路五段美樂~信義計畫區~精緻一房~飯店式管理~近捷運~鬧中取靜](https://rent.591.com.tw/rent-detail-22462072.html)
- [新北市林口區工六路林口醒吾/工六路套房出租](https://rent.591.com.tw/rent-detail-22576701.html)
- [台南市東區崇賢一路東區研森副都心稀有露臺三房格局平面車位](https://sale.591.com.tw/sale-detail-21486353.html)
- [新北市林口區中山路林口稀有四房車使用坪數32.61坪採光明亮](https://rent.591.com.tw/rent-detail-22537923.html)
- [台南市東區中華東路二段⭐依婷推薦⭐️東區近南紡臨30米路大面寬企業角窗金店面](https://sale.591.com.tw/sale-detail-21486352.html)
- [台北市內湖區舊宗路一段美樂~內湖五期~2房挑高絕版5米~有管理~含車含管~可寵](https://rent.591.com.tw/rent-detail-22328986.html)
- [台中市北屯區太安中街精選廣💎佑崧千境｜四套房｜臨路別墅](https://sale.591.com.tw/sale-detail-21486354.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-26 11:14:06`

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
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [If Wall Street’s Most Bullish Analyst Is Right, Nvidia Will Be an $8.4 Trillion Company by the End of 2027](https://finance.yahoo.com/markets/stocks/articles/wall-street-most-bullish-analyst-012002818.html) — Motley Fool
- [Could Investing $300 a Month in SpaceX Help You Retire a Millionaire?](https://finance.yahoo.com/markets/stocks/articles/could-investing-300-month-spacex-002002295.html) — Motley Fool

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
- [Every S&P 500 Sector Is Up This Quarter Except Tech, and It’s Dragging the Whole Market Down](https://finance.yahoo.com/markets/stocks/articles/every-p-500-sector-quarter-210245442.html) — 24/7 Wall St.
- [Hold AMD Near $480: Export Headlines Keep Volatility High—Here’s What I Need to See to Add More](https://finance.yahoo.com/markets/stocks/articles/hold-amd-near-480-export-174751086.html) — 24/7 Wall St.
- [‘We’re Essentially Going to Be Renting the Product,’ Says Jensen Huang. NVIDIA Is Up 15% in a Week. Here’s What It Means for a 65-Year-Old With $150,000 in NVDA](https://finance.yahoo.com/markets/stocks/articles/essentially-going-renting-product-says-160512366.html) — 24/7 Wall St.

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
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [Is Microsoft (MSFT) Fully Valued Following Its Bosch AI Partnership?](https://finance.yahoo.com/markets/stocks/articles/microsoft-msft-fully-valued-following-190740239.html) — Simply Wall St.
- [Opinion: AI’s Capex Boom Will Probably “Crest” by End of 2027, per Gary Gensler. That’s a Warning for Nvidia Holders](https://finance.yahoo.com/technology/ai/articles/opinion-ai-capex-boom-probably-175556107.html) — TIKR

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
- [Alphabet (GOOGL) Draws $2.5 Million Fine Proposal Over Unaccompanied Minors Rides](https://finance.yahoo.com/markets/stocks/articles/alphabet-googl-draws-2-5-020539455.html) — Simply Wall St.
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [Spotify and YouTube have a Jan. 1 problem](https://finance.yahoo.com/media-advertising/articles/spotify-youtube-jan-1-problem-001700770.html) — TheStreet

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
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [Amazon.com (AMZN) Cancels $45 Million Sam Altman Biopic](https://finance.yahoo.com/technology/ai/articles/amazon-com-amzn-cancels-45-220707874.html) — Simply Wall St.
- [Should You Buy Amazon Stock After U.S. Retailers' Fastest Holiday Sales Growth Since 2022?](https://finance.yahoo.com/markets/stocks/articles/buy-amazon-stock-u-retailers-201101770.html) — Motley Fool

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
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [Billionaire George Soros’ Fund Increased Its Stake in One Magnificent Seven Stock by 596% While Cutting Another by 26%](https://finance.yahoo.com/markets/stocks/articles/billionaire-george-soros-fund-increased-214835727.html) — 24/7 Wall St.
- [Hold AMD Near $480: Export Headlines Keep Volatility High—Here’s What I Need to See to Add More](https://finance.yahoo.com/markets/stocks/articles/hold-amd-near-480-export-174751086.html) — 24/7 Wall St.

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
- [How Investors Are Reacting To Broadcom (AVGO) AI Chip Growth](https://finance.yahoo.com/technology/ai/articles/investors-reacting-broadcom-avgo-ai-230904051.html) — Simply Wall St.
- [Should AI Chip Growth Require Action From Broadcom (AVGO) Investors?](https://finance.yahoo.com/technology/ai/articles/ai-chip-growth-require-action-220749950.html) — Simply Wall St.
- [The 3 Best Stocks to Buy Before the New Year](https://finance.yahoo.com/markets/stocks/articles/3-best-stocks-buy-184901921.html) — Motley Fool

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
- [3 Semiconductor Stocks to Watch as US China Chip Export Rules Tighten](https://finance.yahoo.com/technology/articles/3-semiconductor-stocks-watch-us-190855073.html) — Simply Wall St.
- [Can Arm Holdings' Royalty Growth Usher in a New Era of Expansion?](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-royalty-growth-usher-175700422.html) — Zacks
- [Sam Altman Wants a Federal Agency to Cap How Smart AI Can Get](https://finance.yahoo.com/technology/ai/articles/sam-altman-wants-federal-agency-152352387.html) — 24/7 Wall St.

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
- [Billionaire Alex Karp Says Americans Are 'Not Into Five Trillionaires' While They Make No Money](https://finance.yahoo.com/technology/ai/articles/billionaire-alex-karp-says-americans-000005610.html) — Benzinga
- [Michael Burry is buying a chip supplier to Google](https://finance.yahoo.com/technology/articles/michael-burry-buying-chip-supplier-184700647.html) — TheStreet
- [ServiceNow vs. Palantir: Which AI Software Stock Is a Better Investment for 2027?](https://finance.yahoo.com/technology/ai/articles/servicenow-vs-palantir-ai-software-162808659.html) — Motley Fool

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
- [Dell Is the Real Winner in SpaceX’s Reported $250 Billion Nvidia Order](https://finance.yahoo.com/markets/stocks/articles/dell-real-winner-spacex-reported-182032028.html) — TIKR
- [Selling AI Servers Beat Owning Nvidia in 2026: HPE, Dell and Cisco Crushed Nvidia](https://finance.yahoo.com/technology/ai/articles/selling-ai-servers-beat-owning-181722860.html) — 24/7 Wall St.
- [Supermicro Is Shipping More AI Systems Than Ever. Could Its Stock Follow?](https://finance.yahoo.com/markets/stocks/articles/supermicro-shipping-more-ai-systems-150319263.html) — 24/7 Wall St.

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
| 52-Week | 297.38 – 489.09 |
| Div. Yield | — |

**Recent News:**
- [Vanguard's Tech ETF Leaves Out 4 "Magnificent Seven" Stocks. Here's the Fund I'd Pair With It in 2027.](https://finance.yahoo.com/markets/stocks/articles/vanguards-tech-etf-leaves-4-015102981.html) — Motley Fool
- [Tesla's new $29,990 car comes with an expensive catch](https://finance.yahoo.com/markets/stocks/articles/teslas-29-990-car-comes-190300481.html) — TheStreet
- [‘Tesla FSD Is Mindblowing,’ Says Elon Musk, Who Also Floated 200 MPGe for Cybercab. Tesla Has Jumped 8% in a Week](https://finance.yahoo.com/markets/stocks/articles/tesla-fsd-mindblowing-says-elon-170717835.html) — 24/7 Wall St.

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
- [Warren Buffett Wanted 90% of His Wife's Inheritance in an S&P 500 Index Fund. Here's Why.](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-wanted-90-wifes-193501431.html) — Motley Fool
- [The Man Behind the 4% Rule Moved 70% of His Own Money to Cash in 2022. The S&P 500 Has Nearly Doubled Since](https://finance.yahoo.com/markets/stocks/articles/man-behind-4-rule-moved-161222786.html) — 24/7 Wall St.
- [Cliff Cornell and the Truth About Zoomer Wealth](https://finance.yahoo.com/small-business/articles/cliff-cornell-truth-zoomer-wealth-154517987.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-26 11:14:33`

- [Russia launches missile attack on Kyiv after Christmas ceasefire expires](https://www.bbc.co.uk/news/articles/cqlyyvv34eydo?at_medium=RSS&at_campaign=rss)
- [China warns of global economic chaos over US chip law](https://www.bbc.co.uk/news/articles/c9x22ny8pjpno?at_medium=RSS&at_campaign=rss)
- [US storms leave thousands without power and travel disrupted on Christmas Day](https://www.bbc.co.uk/news/articles/ck055pjm7gyno?at_medium=RSS&at_campaign=rss)
- [Pope Leo prays for children in Ukraine, Gaza and Sudan in Christmas blessing](https://www.bbc.co.uk/news/articles/crp331wp7gnlo?at_medium=RSS&at_campaign=rss)
- [South African influencer Sbahle Mpisane, 33, found dead in Johannesburg](https://www.bbc.co.uk/news/articles/c3ewwx2r91eko?at_medium=RSS&at_campaign=rss)
- [Demand for cash jumps in Canada after cyber-attack warning](https://www.bbc.co.uk/news/articles/cm5yyxqy7nrwo?at_medium=RSS&at_campaign=rss)
- [As Bangladesh's ousted leader says she'll return any minute, people fear violence](https://www.bbc.co.uk/news/articles/cqj33m7vg8exo?at_medium=RSS&at_campaign=rss)
- [DR Congo floods kill at least 115 in Kinshasa](https://www.bbc.co.uk/news/articles/cmx22n1ekdz3o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-26 11:14:42`

#### AI Tips
# 📸 台灣攝影器材購買 & 今日技巧（2026/12/26）

## 【購買優惠】

#### 通路比較（以公司貨為前提）

| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 機身、鏡頭、記憶卡、腳架 | 常有「刷卡回饋＋P幣」疊加；到貨快、退貨方便，適合急用或想試用後退貨 |
| **momo** | 促銷組合（機身＋鏡頭 kit）、配件 | 雙12／年末檔期折扣深，但常是「組合價」而非單品最低價，先比價 |
| **光華商場（台北）／NOVA（台中、高雄）** | 機身、鏡頭、二手、議價 | 現金價通常比網路低 3–8%；可當場試機、測對焦；記得要**發票＋保固卡**，並確認是「台灣公司貨」而非水貨 |
| **日本代購（Bic Camera、Map Camera、Kitamura）** | 日系鏡頭、富士／Olympus 機身 | 日圓匯率是關鍵；注意**保固僅限日本**、關稅（超過 2 萬元台幣需申報）、電壓與韌體語言 |
| **二手（DCView、Mobile01 市集、蝦皮、Camera 二手社團）** | 高階機身、定焦鏡 | 必查：快門數（機身）、鏡頭黴菌／入塵（手電筒斜照）、保固剩餘、原廠盒單；面交當場測 |

#### 12 月季節性購買建議
1. **年末清庫存**：12 月下旬是經銷商衝年度業績的時機，光華／NOVA 議價空間最大，尤其上一代機身（如剛發表新機後的舊款）。
2. **雙12 已過，但「年終感謝祭」接續**：PChome／momo 12/25–12/31 常有信用卡加碼（留意國泰、玉山、台新等卡別回饋），比雙12

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-26 11:14:45`

#### AI Tips
# 台灣潛水裝備購買 & 12月實用建議（2026-12-26）

## 【購買優惠】

**實體店（依區域）**
- **台北/新北**：潛水貨倉（中和，品項齊、可試穿）、海人潛水（公館）、藍鯨潛水（板橋）— 建議先電話確認庫存再前往，年底盤點期部分尺碼會缺。
- **桃園/新竹**：IDiver（桃園）、深潛者（新竹）— 適合順路比價。
- **台中**：潛水主義、Ocean Gate — 中部最大選擇之一。
- **高雄/屏東**：潛水家（高雄）、墾丁大街多家店 — 12月墾丁淡季，店家常有出清價，但要注意是否為展示品/過季款。
- **線上**：PChome 24h、momo 的潛水專區（防寒衣、面鏡、蛙鞋常有年末折扣）；蝦皮慎選賣家，確認是否為公司貨與保固。
- **Facebook 社團**：搜「台灣潛水二手交流」「潛水裝備買賣」— 12月是不少人換裝出清舊防寒衣的時機，二手防寒衣要當面試穿、檢查縫線與拉鍊。

**12月季節性提示**
- 12月是**台灣潛水淡季**（東北季風），墾丁、小琉球仍可潛但能見度與海況較不穩；**店家年底清庫存、換季出清**是全年議價空間較大的時段之一，尤其防寒衣（3mm→5mm 換季）、過季蛙鞋。
- 農曆年前（1–2月）是

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-26 11:14:38`

#### AI Flight Tips — December
**Japan (Tokyo, Osaka, Sapporo)**
- December is peak (year-end holidays + ski season for Sapporo); fares spike Dec 20–Jan 3, so aim for early December if flexible.
- Book 8–12 weeks ahead for peak dates; 6–8 weeks is fine for early/mid-December departures.
- Cheapest: LCCs (Peach, Tigerair Taiwan) to Tokyo/Osaka; for Sapporo, fly into Tokyo and take a domestic LCC or JR pass rather than a direct TPE–CTS flight.
- Watch Peach and Scoot year-end sales in October–November, and Taiwan bank co-branded card promos (e.g., EVA/China Airlines flash fares) around Double 11 and 12/12.

**Thailand (Bangkok, Chiang Mai)**
- December is peak (cool season + New Year); Chiang Mai especially books out fast for Dec 25–Jan 1.
- Book 6–10 weeks ahead; Chiang Mai direct seats are limited, so lock those earlier than Bangkok.
- Cheapest: LCCs (Thai Lion Air, AirAsia via DMK, VietJet via SGN/HAN); for Chiang Mai, consider a Bangkok connection on Thai AirAsia rather than a pricier direct.
- Watch AirAsia and VietJet "12.12" and New Year promos; also check EVA Air early-bird for Bangkok if you want baggage included.

**Europe (any major city)**
- December is shoulder-to-peak: early December is cheap, Dec 20–Jan 2 is peak; Christmas market routes (Vienna, Prague, Munich) sell out early.
- Book 10–16 weeks ahead for December travel; use a 1-stop Middle East or Chinese carrier for the best fares.
- Cheapest: China Airlines/EVA direct to Vienna/Amsterdam/Frankfurt are convenient but pricier; Turkish Airlines via IST, Emirates/Qatar via Gulf, or China Eastern via PVG often undercut by 20–30%.
- Watch Turkish Airlines and Qatar Airways December promos, plus EVA/China Airlines "early bird" fares released ~4–5 months out.

**USA (West Coast or East Coast)**
- December is peak around Dec 18–Jan 3 (holiday travel); early December is the sweet spot for deals.
- Book 8–14 weeks ahead; West Coast (LAX/SFO/SEA) is easier and cheaper than East Coast (JFK/EWR/BOS).
- Cheapest: China Airlines/EVA direct to LAX/SFO/SEA; for East Coast, compare Korean Air/Asiana via ICN or Japanese carriers via NRT/HND — often cheaper than direct.
- Watch EVA/China Airlines year-end flash sales and Delta/United Taiwan-origin promos; set Google Flights alerts for TPE–LAX/SFO in early December.

**Egypt (Cairo)**
- December is peak (mild weather + Christmas/Nile cruise season); Cairo flights fill fast around Dec 20–Jan 5.
- Book 10–14 weeks ahead; limited one-stop options mean prices climb steeply late.
- Cheapest: Emirates via DXB, Qatar via DOH, or Turkish via IST — compare all three; EgyptAir via BKK or a Chinese carrier

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-26 11:14:47`

#### 📚 Today's Concept: Short Interest and Days to Cover

What it is: Short interest is the total number of shares sold short but not yet covered, usually expressed as a percentage of float. Days to cover divides short interest by average daily trading volume, estimating how many days shorts would need to buy back every borrowed share.

Why it matters: High short interest plus high days to cover signals crowded bearish positioning and squeeze risk, while rising short interest can flag deteriorating fundamentals. It helps you gauge sentiment and potential volatility.

Example: A stock has 20 million shares short, 100 million float (20% short interest), and average daily volume of 2 million shares. Days to cover = 20M / 2M = 10 days. If a positive earnings surprise hits, shorts scrambling to cover 20M shares against thin 2M daily volume can spike the price sharply.

Rule of thumb: Treat days to cover above 5 as elevated squeeze potential, but remember high short interest often reflects real problems — don't confuse a crowded short with a guaranteed rally.

### 🧩 LeetCode Blind 100
> `2026-12-26 11:14:50`

#### 🧩 Blind 100 — 5. Longest Palindromic Substring [1D DP]
**連結:** https://leetcode.com/problems/longest-palindromic-substring/
> 📅 **Today's Daily Challenge:** #4212 Toggle Light Bulbs [Easy] — Tags: Array, Hash Table, Sorting, Simulation — https://leetcode.com/problems/toggle-light-bulbs/

# 5. Longest Palindromic Substring

**Problem Type:** Interval DP / Expand Around Center (1D DP variant)

**Key Insight:** A substring `s[i..j]` is a palindrome iff `s[i] == s[j]` and `s[i+1..j-1]` is a palindrome. You only need the previous length's DP row — hence "1D DP" (rolling array). But for contests, **expand-around-center** is simpler, faster, and O(1) space.

**Approach (Expand Around Center — recommended):**
1. Iterate over every index `i` as a center.
2. Expand around odd center `(i, i)` and even center `(i, i+1)`.
3. Track the longest palindrome found.
4. Return the slice.

**Python3 Solution:**
```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        if len(s) < 2:
            return s
        start, max_len = 0, 1

        def expand(l: int, r: int) -> None:
            nonlocal start, max_len
            while l >= 0 and r < len(s) and s[l] == s[r]:
                if r - l + 1 > max_len:
                    start, max_len = l, r - l + 1
                l -= 1
                r += 1

        for i in range(len(s)):
            expand(i, i)       # odd length
            expand(i, i + 1)   # even length
        return s[start:start + max_len]
```

**1D DP alternative (if interviewer insists):**
```python
class Solution:
    def longestPalindrome(self, s: str) -> str:
        n = len(s)
        dp = [False] * n
        start, max_len = 0, 1
        for j in range(n):
            for i in range(j, -1, -1):
                if s[i] == s[j] and (j - i < 2 or dp[i + 1]):
                    dp[i] = True
                    if j - i + 1 > max_len:
                        start, max_len = i, j - i + 1
                else:
                    dp[i] = False
        return s[start:start + max_len]
```
Note: `dp[i]` here means "is `s[i..j]` a palindrome" for the **current** `j`. Iterate `i` **downward** so `dp[i+1]` still holds the previous `j-1` value.

**Complexity:** Time O(n²) | Space O(1) (expand) / O(n) (1D DP)

**Blind 100 Note:** Represents **interval DP** — the gateway to Palindrome Partitioning (131), Palindromic Substrings (647), Longest Palindromic Subsequence (516), and Edit Distance. The "expand around center" trick is a reusable pattern for any palindrome-counting problem.

**Contest Tips:**
- **Edge cases:** empty string, single char, all-same chars (`"aaaa"`), no palindrome > 1 (`"abc"`).
- **Common mistake:** forgetting even-length centers — `"abba"` is missed if you only expand `(i, i)`.
- **Python trick:** `s[l:r+1] == s[l:r+1][::-1]` is O(n) per check — fine for small n but TLE on n=1000. Don't brute-force.
- **Manacher's algorithm** gives O(n) — overkill for contests unless n is huge; expand-around-center is the sweet spot.
- If asked "return the substring" vs "return length" — read carefully; off-by-one in slicing `s[start:start+max_len]` is the #1 bug.

### 📷 Learning — Photography
> `2026-12-26 11:14:56`

#### 📷 Today's Concept: Color — Teal and Orange Look: Why It Works

**What it is:** A color grading approach that pushes shadows and midtones toward cool teal while keeping skin tones and highlights warm orange. It exploits the natural complementary contrast between blue-green and orange on the color wheel.

**Why it matters:** The cool/warm split creates instant depth and separation — subjects pop from backgrounds, and skin looks healthy against moody environments. It's the backbone of modern cinematic looks and works across portraits, street, and video.

**How to apply it:**
1. Shoot with warm light on your subject (golden hour, tungsten) and cooler ambient or shaded backgrounds — get the split in-camera first.
2. In post, use HSL/Color Grading: push shadows toward teal (hue ~180–200), highlights toward orange (~30–40).
3. Protect skin: mask or use hue-vs-hue so oranges on faces stay natural, not neon.
4. Desaturate competing colors (greens, magentas) so teal/orange dominates.
5. Keep it subtle — a split-tone, not a filter. Check skin tones at 100%.

**Sony A7C tip:** Set Picture Profile PP1 or use Creative Look "FL" for a filmic base, and enable Zebras at 70% to protect highlights before grading. For video, shoot S-Log3 (PP8) with 10-bit 4:2:2 for cleaner teal/orange separation in post.

**Common mistake:** Over-tealing shadows until skin turns cyan or backgrounds look radioactive. Fix: grade skin first, then push the split only as far as skin tolerates — and compare against a neutral reference.

### 📚 Learning — Tech
> `2026-12-26 11:14:53`

#### 📚 Today's Concept: Blue-Green vs Canary Deployments

**What it is:** Blue-green keeps two identical production environments and switches all traffic from the old (blue) to the new (green) at once, giving instant rollback. Canary routes a small percentage of live traffic to the new version, then gradually increases it while monitoring for errors.

**When to use it:** Use blue-green when you need atomic cutover and fast rollback with low tolerance for mixed-version states (e.g., a schema change). Use canary when you want to validate a risky change against real traffic and can tolerate two versions running simultaneously (e.g., a new recommendation algorithm).

**Example:**
```yaml
# Canary: 5% -> 25% -> 100%
weight: 5   # new version
weight: 95  # stable
# Blue-green: flip the router
target: green  # was: blue
```

**Gotcha:** Canary requires backward-compatible changes—both versions share the database, so a breaking schema migration will break the old version still serving 95% of traffic. Blue-green isn't free either: you pay for double infrastructure and must handle in-flight sessions during the switch.

### 🎬 Learning — YouTube
> `2026-12-26 11:15:00`

#### 🎬 今日主題：旅遊 — 旅遊影片的 3 幕結構：期待 / 現場 / 反思
**類別：** 旅遊

**是什麼：** 把旅遊影片分成「期待（出發前）／現場（旅途中）／反思（回來後）」三幕，讓觀眾跟著你走完一趟完整旅程。這不是流水帳，而是有情緒起伏的故事線。

**為什麼重要：** 沒有結構的旅遊片容易變成風景幻燈片，觀眾看不到 30 秒就離開；三幕結構能讓你的 A7C 素材有邏輯地被串起來，也讓 AI 剪輯工具更容易依段落自動生成節奏。

**怎麼做：**
1. 出發前拍 3-5 個「期待」鏡頭：收行李、查地圖、說出這趟最想拍到什麼。
2. 現場用「一景一動作」拍法：每個點拍一個 wide、一個 close、一個你自己入鏡的反應。
3. 回來後補錄 30 秒「反思」：對著鏡頭講這趟最意外的一件事。
4. 用 AI 工具（如 CapCut 自動剪輯、Descript）先粗剪，再手動把三幕分開標記。
5. 每幕配一句字幕卡，讓觀眾知道現在在哪一幕。

**新手常犯的錯：** 把「現場」拍成無止境的空景。避免方式：每個場景限制 3 個鏡頭就換，強迫自己取捨。

**延伸 idea：** 「帶 A7C 去一個沒查資料的地方」——出發前只拍期待、現場故意不規劃路線、回來反思「沒計畫反而拍到什麼」，三幕一次到位。
