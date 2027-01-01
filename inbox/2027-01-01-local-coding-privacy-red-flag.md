---
date: 2027-01-01
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2027-01-01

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

- **ChatGPT Desktop 隱私紅旗**：即使關閉訓練與分析，桌面版仍被指會上傳本地程式碼（[1,348 pts](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass)）。在把任何桌面 AI 工具指向 repo 前，先做一次稽核。
- **美股全面回檔，AI 硬體股最痛**：S&P 500 ▼1.73%，watchlist 12 檔有 11 檔下跌，ARM ▼4.58%、AVGO ▼2.80% 最重；僅 TSLA ▲0.63% 逆勢。台股相對抗跌（TAIEX ▼0.62%），日經是唯一收紅（▲0.50%）。
- **地緣風險升溫＋油價跳漲 6%**：伊朗稱「locked and loaded」，川普據報考慮恢復大規模對伊打擊（[BBC](https://www.bbc.co.uk/news/articles/c6zjjnpp0nmko)）；同時川普對加拿大加徵汽車關稅。若你有美股/ADR 曝險，這是本週最需要盯的變數。
- **低成本模型在 coding benchmark 上追平 Claude Opus 5.5**（28 項任務，[report](https://pathguided.com/reports/workhorses)）——如果你在優化 cost-per-task，值得實測一輪。
- **1 月是機票與裝備的甜蜜點**：歐洲/美西 deep off-peak（提前 8–16 週訂）、日本 1/4 後價格驟降；潛水與攝影器材 1 月淡季議價空間大、二手尾牙換機潮釋出多。

---

- 💻 **Tech**：桌面 AI 隱私漏洞、便宜模型 coding 表現追平 Opus、agent 基礎設施（vLLM-Router agent-aware scheduling）與 eval 污染警告。
- 🤖 **AI 公司動態**：Tesla 三則——Optimus Gen 3 踢足球、Robotaxi 突破 2,000 萬自駕英里、股價創史上第二差年度表現；OpenAI/Anthropic 今日無更新。
- 🔵 **Google**：Ironwood TPU 上 GLM-5.3-Flash 分離式服務、ADK+MCP 供應鏈平台、A2UI agent-driven UI 協議、Gemma 4 GRPO 微調；另有測試環境未授權外洩的安全通告需留意。
- 📈 **Markets**：美股領跌（S&P ▼1.73%）、台股小跌（▼0.62%）、日經逆勢收紅（▲0.50%）。
- 🏠 **台灣房市**：量縮價穩、區域分化；高總價仍有實價支撐但單價落差大，台中西屯租賃供給過剩、投報率承壓，自住可鎖定雙北捷運小宅議價。
- 📊 **Watchlist**：AI 名稱全面走弱，半導體最重（ARM/AVGO），mega-cap 平台相對抗跌（GOOGL/META）；P/E、ROE、FCF 全部 N/A，僅能看價格行為。
- 🌍 **World News**：喀什米爾雪崩至少 60 死、川普加徵加拿大汽車關稅、伊朗警告＋油價漲 6%、俄烏新年停火大致維持、洛杉磯龍捲風。
- 📷 **Camera Deals**：1 月年終慶＋尾牙換機潮；PChome/momo 等檔期滿萬折千、光華現金價低 2–5%、日圓弱勢代購省 10–15%（無台灣保固）。
- 🤿 **Dive Gear**：1 月淡季議價空間大，套裝可省 10–15%；東北角需 5mm/乾衣、墾丁 3mm；墾丁/小琉球淡季有住宿+潛水套裝。
- ✈️ **Flight Tips**：歐洲 1 月全年最便宜（8–14 週前訂）、日本 1/4 後跳水、泰國/埃及/澳洲為旺季需 8–16 週前訂；埃及經 IST 最便宜。
- 📚 **Learning — Finance**：P/E 比率——同產業、對比 5 年平均，遠

---

## 💻 Tech

### 💻 Tech & AI
> `2027-01-01 11:54:05`

#### Hacker News
- [Three low-cost models scored above Claude Opus 5.5 on 28 coding tasks](https://pathguided.com/reports/workhorses) ⭐52
- [Claude Sift Beacon Evidence](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐722
- [Ask HN: Good Alternatives to Claude?](https://news.ycombinator.com/item?id=51139409) ⭐185
- [Honest errors or fraud? AI audits of scientific papers raise host of questions](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐145
- [AI isn't out of control. Its CEOs are](https://broligarchy.substack.com/p/ai-isnt-out-of-control-its-ceos-are) ⭐126
- [ChatGPT Desktop uploads local code with training and analytics off](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐1348
- [From Requests to Programs: Agent-Aware Scheduling in vLLM-Router](https://vllm.ai/blog/2026-12-28-vllm-router-agent-aware-scheduling) ⭐14
- [Open Game Master – Self Hosted D&D Server with AI DM](https://opengamemaster.com/) ⭐24
- [Ask HN: What explains Anthropic's recent string of unpopular decisions?](https://news.ycombinator.com/item?id=51140488) ⭐100
- [AI prevents racism by erasing races](https://benjaminhelfand.com/blog/ai-prevents-racism-by-erasing-races) ⭐11

#### HuggingFace
- [webProgramBench: Can Coding Agents Reconstruct Live Applications from Scratch via Black-Box Interaction?](https://huggingface.co/papers/2612.44359)
- [In Search of Lost Consistency in Dataset Distillation](https://huggingface.co/papers/2612.43762)
- [Compiling Omni-Modality via Unified Programmatic Representation](https://huggingface.co/papers/2612.48314)
- [Zero Wrong Actions Is Not Robustness: Multi-Objective Search for Stale-State Handoffs in LLM Agents](https://huggingface.co/papers/2612.45789)
- [Force-guided flow matching unlocks transition-state kinetics for heterogeneous catalyst discovery](https://huggingface.co/papers/2612.48191)
- [pyKMC: A modular framework for adaptive kinetic Monte Carlo](https://huggingface.co/papers/2612.36047)

#### ArXiv
- [Structure-Guided Generative Diffusion: A Dyson Brownian Motion Approach](http://arxiv.org/abs/2612.50269v1)
- [Cross-modal drifting](http://arxiv.org/abs/2612.50266v1)
- [Distill, Then Backtest: Evaluating Time Series Foundation Models on Years They May Have Seen](http://arxiv.org/abs/2612.50264v1)
- [CHAT: Automated, constrained and hard-label attacks on tabular models](http://arxiv.org/abs/2612.50258v1)
- [Bayesian Wavelets: Target-Connected Multiresolution Approximation of Bayesian Networks](http://arxiv.org/abs/2612.50257v1)
- [A Multiclass Dataset For Coronary Artery Segmentation With Segment-Level Anatomical Labels](http://arxiv.org/abs/2612.50256v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2027-01-01 11:54:10`

#### Tesla
- [Tesla’s new Gen 3 Optimus robot can play soccer. Can it work a full shift?](https://finance.yahoo.com/technology/ai/articles/tesla-gen-3-optimus-robot-214608550.html)
- [Tesla stock suffers second-worst annual decline of all time](https://finance.yahoo.com/technology/article/tesla-stock-suffers-second-worst-annual-decline-of-all-time-210422619.html)
- [Tesla’s Robotaxi Fleet Passes 20 Million Autonomous Miles. So When Do the Miles Show Up in Revenue?](https://finance.yahoo.com/markets/stocks/articles/tesla-robotaxi-fleet-passes-20-202608239.html)

### 🔵 Google 動態
> `2027-01-01 11:54:08`

#### Google AI Blog
- [60 of our biggest announcements in 2026](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)
- [The latest AI news we announced in December 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)
- [6 ways to stick to your 2027 resolutions with Search](https://blog.google/products-and-platforms/products/search/new-years-resolutions-tips-2027/)
- [70 of our most helpful tips and prompts of 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-tips-2026/)
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
#### Google Blog
- [60 of our biggest announcements in 2026](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)
- [The latest AI news we announced in December 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)
- [Unauthorized exfiltration from a testing environment](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
- [6 ways to stick to your 2027 resolutions with Search](https://blog.google/products-and-platforms/products/search/new-years-resolutions-tips-2027/)
- [How we’re partnering with Japan’s creative community to build AI responsibly](https://blog.google/company-news/inside-google/around-the-globe/google-asia/japan-creative-community-ai-responsible-2026/)
#### Google Developers
- [Disaggregated Serving for Hybrid MoE Models: Scaling GLM-5.3-Flash on Ironwood TPU with SGLang-TorchTPU](https://developers.googleblog.com/disaggregated-serving-for-hybrid-moe-models-scaling-glm-53-flash-on-ironwood-tpu-with-sglang-torchtpu/)
- [How Google Builds a Data Center Supply Chain AI Platform with ADK and MCP](https://developers.googleblog.com/how-google-builds-a-data-center-supply-chain-ai-platform-with-adk-and-mcp/)
- [Using decision models with A2UI](https://developers.googleblog.com/using-decision-models-with-a2ui/)
- [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/)
- [Self evolving AI in practice: Six emerging enterprise patterns](https://developers.googleblog.com/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/)

## 📈 Finance

### 📈 Markets Overview
> `2027-01-01 11:54:12`

#### Indices
- S&P 500: 7,265.61 ▼1.73%
- 台股加權: 38,835.27 ▼0.62%
- 日經 225: 61,060.46 ▲0.50%

### 🏠 台灣房市
> `2027-01-01 11:54:58`

#### AI 分析
**1. 整體趨勢**
2027年初台灣房市呈「量縮價穩、區域分化」格局：高總價住宅（億級以上）仍有實價成交支撐，但低總價租賃市場供給明顯增加（591租屋掛牌密集），顯示買方觀望、租轉買遞延。政策面信用管制與囤房稅效應持續，投資買盤退場，自住剛需成主力。

**2. 值得注意的地區/物件**
- **高總價住宅大樓**：實價登錄115S4出現多筆1.08~2.16億成交，單價26.7~47.7萬/㎡（約88~158萬/坪），集中在精華地段，顯示高端市場仍有剛性支撐，但單價落差大，需留意個案條件。
- **雙北租賃熱區**：萬華龍山寺、中和中原捷運、汐止景觀三房等掛牌密集，小坪數、捷運宅、可租補物件去化快。
- **台中逢甲/西屯**：整層4房2.2萬、大坪數共洗窗曬物件多，供給量大、租金競爭激烈，投資報酬率承壓。

**3. 對自住者建議**
- 雙北捷運沿線小宅（1~2房）議價空間浮現，可鎖定屋齡新、採光佳、獨立洗衣機等實用條件，優先爭取租屋補助資格物件轉購。
- 避免追高總價豪宅，除非長期持有且地段無可替代。

**4. 對投資者建議**
- 高總價產品單價落差大（26.7~47.7萬/㎡），進場前須逐案比價，勿以區域均價判斷。
- 台中西屯、大雅租賃供給過剩，租金投報率恐下修，建議轉向雙北捷運周邊小坪數、可租補物件，或觀望政策鬆綁訊號再布局。

**5. 風險提醒**
租賃掛牌量增、買賣實價高總價集中，反映市場「租強買弱」；若信用管制未鬆綁，2027上半年量能恐持續低檔，投資者宜保留現金、避免高槓桿。

#### 591 最新
- [台北市萬華區艋舺大道✨龍山寺站✨採光2房1廳裝潢新✨獨立洗衣機✨乾溼分離](https://rent.591.com.tw/rent-detail-22607633.html)
- [新北市新莊區民安西路173巷西盛夜市/一房一廳/租屋補助/廚房可煮食/免爬梯/家具可補](https://rent.591.com.tw/rent-detail-22607632.html)
- [台中市西屯區逢甲路20巷逢甲商圈！整層4房只要2.2萬｜間間有冷氣｜家具全配](https://rent.591.com.tw/rent-detail-22607631.html)
- [台北市南港區南港路一段南港展覽館旁正大馬路透天2層使用.自行規劃.](https://rent.591.com.tw/rent-detail-22607629.html)
- [台中市西屯區黎明路三段🍳藏在我的心間✨大坪數🥑共洗窗曬😎衛浴開窗🎉](https://rent.591.com.tw/rent-detail-21892745.html)
- [新北市汐止區宜興街59巷景中緣高樓三房｜開闊景觀・坡平車位～中信小恩](https://sale.591.com.tw/sale-detail-21515589.html)
- [新北市中和區中山路二段449巷中原捷運環球購物中心華中橋勝利市場全新裝修一房一廳魔術大空間](https://rent.591.com.tw/rent-detail-22607628.html)
- [台中市大雅區春亭街💕小資秒殺✨共洗窗曬🐧機車位🎈極新💫近洲際漢神](https://rent.591.com.tw/rent-detail-22580125.html)

#### 實價登錄 (115S4) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 531.2㎡ | 21600萬 | 406604元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 374.4㎡ | 16280萬 | 476674元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 495.3㎡ | 16000萬 | 377754元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 543.2㎡ | 14500萬 | 266937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 324.2㎡ | 10800萬 | 372460元/㎡ |

### 📊 Watchlist
> `2027-01-01 11:54:35`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 134.85 ▼1.33% |
| Market Cap | $3.24T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.19 |
| Beta | 2.32 |
| 52-Week | 118.25 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Broadcom, Marvell or Google? Michael Burry Picks a Winner on Nvidia’s Fall](https://finance.yahoo.com/technology/ai/articles/broadcom-marvell-google-michael-burry-023005191.html) — Benzinga
- [Quanta Services' $63.7 Billion Backlog, Explained](https://finance.yahoo.com/markets/stocks/articles/quanta-services-63-7-billion-015701898.html) — Motley Fool
- [Should You Sell the Semiconductor ETF After One of Its Worst Quarters Ever?](https://finance.yahoo.com/markets/stocks/articles/sell-semiconductor-etf-one-worst-015701757.html) — Motley Fool

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 466.37 ▼1.41% |
| Market Cap | $764.89B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.16 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Intel Stock Is Up About 50% in 2026, and AMD's Has More Than Doubled. My Choice Between Them for 2027 Comes Down to Price.](https://finance.yahoo.com/markets/stocks/articles/intel-stock-50-2026-amds-005602648.html) — Motley Fool
- [Stock Market Today, Dec. 31: Nvidia Ends 2026 Down Amid AI Chip Probe Fallout](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-31-223921054.html) — Motley Fool
- [Bad Timing for Meta: Its AI Chief Says AI Will Beat Humans “at Building Businesses” Before Zuckerberg Testifies](https://finance.yahoo.com/technology/ai/articles/bad-timing-meta-ai-chief-212027146.html) — TIKR

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 457.31 ▼1.05% |
| Market Cap | $3.40T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.22 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Foxit Provides Notice of Coordinated Cyberattack Affecting Foxit Systems](https://finance.yahoo.com/technology/ai/articles/foxit-provides-notice-coordinated-cyberattack-234500187.html) — Business Wire
- [Microsoft (MSFT) Declines More Than Market: Some Information for Investors](https://finance.yahoo.com/markets/stocks/articles/microsoft-msft-declines-more-market-214503765.html) — Zacks
- [Opinion: “The Next Bailout” Will Be for Altman, Huang and Nadella, per Scott Galloway. Nvidia and Microsoft Holders Should Worry](https://finance.yahoo.com/markets/stocks/articles/opinion-next-bailout-altman-huang-210714559.html) — TIKR

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 281.25 ▼0.28% |
| Market Cap | $3.41T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.09 |
| Beta | 1.20 |
| 52-Week | 259.00 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Broadcom, Marvell or Google? Michael Burry Picks a Winner on Nvidia’s Fall](https://finance.yahoo.com/technology/ai/articles/broadcom-marvell-google-michael-burry-023005191.html) — Benzinga
- [Musk on Google’s Gemini: “We Probably Need the 3.6T to Match Neon 2.” That’s a Win for Alphabet](https://finance.yahoo.com/technology/ai/articles/musk-google-gemini-probably-3-002024747.html) — TIKR
- [SpaceX Is Reportedly Nvidia's Biggest Customer. Is That Good News or Bad News for SpaceX Stock?](https://finance.yahoo.com/technology/ai/articles/spacex-reportedly-nvidias-biggest-customer-000501629.html) — Motley Fool

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 270.02 ▼0.67% |
| Market Cap | $2.92T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.75 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Amazon.com (AMZN) Starts Delivery Robot Trials In Austin](https://finance.yahoo.com/technology/ai/articles/amazon-com-amzn-starts-delivery-001018241.html) — Simply Wall St.
- [Is Corning (GLW) Undervalued As AI Data Center Deals Lift Its Growth Story?](https://finance.yahoo.com/markets/stocks/articles/corning-glw-undervalued-ai-data-231331540.html) — Simply Wall St.
- [MercadoLibre vs. Shopify: Which Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/mercadolibre-vs-shopify-stock-better-223602486.html) — Motley Fool

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 703.13 ▼0.29% |
| Market Cap | $1.80T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.59 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Is Corning (GLW) Undervalued As AI Data Center Deals Lift Its Growth Story?](https://finance.yahoo.com/markets/stocks/articles/corning-glw-undervalued-ai-data-231331540.html) — Simply Wall St.

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 386.85 ▼2.80% |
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
- [Broadcom, Marvell or Google? Michael Burry Picks a Winner on Nvidia’s Fall](https://finance.yahoo.com/technology/ai/articles/broadcom-marvell-google-michael-burry-023005191.html) — Benzinga
- [Broadcom Reportedly Agrees to Lend Oracle Up to $15.7 Billion for OpenAI’s Chips as Nvidia Pushes Back. That’s More OpenAI Risk for Broadcom](https://finance.yahoo.com/technology/ai/articles/broadcom-reportedly-agrees-lend-oracle-212025271.html) — TIKR
- [Why Credo Technology Group Holding (CRDO) Is Getting Attention Today](https://finance.yahoo.com/markets/stocks/articles/why-credo-technology-group-holding-210835166.html) — Simply Wall St.

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 171.56 ▼4.58% |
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
- [Navitas Semiconductor Is Down 18% in 2026 While Arm Is Up 56%: Which Is the Better Buy?](https://finance.yahoo.com/markets/stocks/articles/navitas-semiconductor-down-18-2026-190741246.html) — TIKR
- [Arm Is Up 56% in 2026 but Slipped This Week. Our Model Sees 42% More Upside](https://finance.yahoo.com/markets/stocks/articles/arm-56-2026-slipped-week-160304436.html) — 24/7 Wall St.
- [ARM vs. Western Digital: Steady Revenue Expansion Against Hyper-Growth Sales](https://finance.yahoo.com/markets/stocks/articles/arm-vs-western-digital-steady-185521827.html) — Motley Fool

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 210.54 ▼1.12% |
| Market Cap | $485.65B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 45.11 |
| Beta | 1.64 |
| 52-Week | 106.37 – 216.19 |
| Div. Yield | — |

**Recent News:**
- [Palantir Stock at a Record High: Strong Business, Steep Price](https://finance.yahoo.com/markets/stocks/articles/palantir-stock-record-high-strong-204739027.html) — Motley Fool
- [Palantir Stock Just Hit a Record High. Here's the Big Software Stock I Think Has an Easier 2027 Ahead.](https://finance.yahoo.com/markets/stocks/articles/palantir-stock-just-hit-record-190701761.html) — Motley Fool
- [Figma vs. Palantir Technologies: Which Tech Stock Is a Better Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/figma-vs-palantir-technologies-tech-163502382.html) — Motley Fool

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 25.65 ▼2.62% |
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
- [Super Micro Computer (SMCI) Unveiled New AI Storage Hardware, Where Does Fair Value Sit?](https://finance.yahoo.com/markets/stocks/articles/super-micro-computer-smci-unveiled-180701153.html) — Simply Wall St.
- [3 AI Stocks That Could Double by 2028](https://finance.yahoo.com/markets/stocks/articles/3-ai-stocks-could-double-143306329.html) — 24/7 Wall St.
- [Dell Is Down 40% From Its September High. What Will It Take to Get Back to $590?](https://finance.yahoo.com/markets/stocks/articles/dell-down-40-september-high-140941952.html) — TIKR

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 389.99 ▲0.63% |
| Market Cap | $1.54T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.15 |
| Beta | 1.71 |
| 52-Week | 297.38 – 458.34 |
| Div. Yield | — |

**Recent News:**
- [Tesla’s new Gen 3 Optimus robot can play soccer. Can it work a full shift?](https://finance.yahoo.com/technology/ai/articles/tesla-gen-3-optimus-robot-214608550.html) — Investing.com
- [Tesla stock suffers second-worst annual decline of all time](https://finance.yahoo.com/technology/article/tesla-stock-suffers-second-worst-annual-decline-of-all-time-210422619.html) — Yahoo Finance

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 665.01 ▼1.75% |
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
- [Your S&P 500 Index Fund Doesn't Own SpaceX or Anthropic. Here's My Estimate of the Cost So Far on Every $10,000.](https://finance.yahoo.com/markets/stocks/articles/p-500-index-fund-doesnt-225301108.html) — Motley Fool
- [My Wife Wants to Put All $800,000 of Our Savings in 10-Year Treasuries and Live on the $40,000 a Year. I Want to Keep Half in Stocks. We’re 67. Is She Too Careful, or Am I Too Greedy?](https://finance.yahoo.com/markets/options/articles/wife-wants-put-800-000-190411092.html) — 24/7 Wall St.
- [The S&P 500 Isn't as Passive as Most Investors Think. Here's What Happens Behind the Scenes.](https://finance.yahoo.com/markets/stocks/articles/p-500-isnt-passive-most-135502211.html) — Motley Fool

## 🌍 News

### 🌍 World News
> `2027-01-01 11:55:00`

- [At least 60 dead after avalanche buries Kashmir village](https://www.bbc.co.uk/news/articles/cw0778394981o?at_medium=RSS&at_campaign=rss)
- [Trump raises US auto tariffs on Canada in trade war escalation](https://www.bbc.co.uk/news/articles/cxr556j571y1o?at_medium=RSS&at_campaign=rss)
- ['The toughest year for Cubans' - BBC reports from Havana](https://www.bbc.co.uk/news/videos/crx22yjz8q5eo?at_medium=RSS&at_campaign=rss)
- [Trump says US working to get stranded Americans out of Cuba](https://www.bbc.co.uk/news/articles/c6d99l5721g3o?at_medium=RSS&at_campaign=rss)
- [Tornado hits LA as powerful storm upends California New Year celebrations](https://www.bbc.co.uk/news/articles/cw622g1xkmn2o?at_medium=RSS&at_campaign=rss)
- [Actor Kiefer Sutherland facing charges in alleged assault on Uber driver](https://www.bbc.co.uk/news/articles/cmwyynz2qyvlo?at_medium=RSS&at_campaign=rss)
- [Russia and Ukraine exchange more prisoners as new year ceasefire holds despite claims of violations](https://www.bbc.co.uk/news/articles/ckz66dxqwvqyo?at_medium=RSS&at_campaign=rss)
- [Iran warns it is 'locked and loaded', as Trump reportedly weighs major US strikes](https://www.bbc.co.uk/news/articles/c6zjjnpp0nmko?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2027-01-01 11:55:08`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2027/01/01）

## 【購買優惠】

#### 各通路比較（2027 年 1 月現況）

| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡、腳袋 | 常有「24h 到貨 + 信用卡回饋」，1 月可疊加**年終慶**與**刷卡滿額禮**；比價時看「含稅含運」總價 |
| **momo** | 促銷組合（機身+鏡頭 kit）、配件 | 1 月常有**開運/年貨節**檔期，moom 幣回饋可折現；注意是否為「平輸」 |
| **光華商場（台北）** | 議價空間大、二手鏡頭、維修 | 現金價通常比刷卡低 2–5%；**1 月平日早上**人少好議價；當場驗貨（快門數、入塵、對焦） |
| **日本代購（Bic/Yodobashi/Map Camera）** | 日系鏡頭、機身（匯率有利時） | 2027/1 日圓若維持弱勢，**免稅 + 匯差**可省 10–15%；但**無台灣保固**、需自付關稅（超過 NT$2,000 課稅） |
| **二手（DCView、蝦皮、Mercari 代購）** | 高階鏡頭、停產機 | 1 月是**尾牙/年終換機潮**，釋出量多、議價空間大；務必面交驗快門數與保固卡 |

#### 1 月季節性省錢技巧
- **年終/開運檔期（1 月中下旬）**：PChome、momo 常有「滿萬折千」與信用卡分期 0 利率，**先加入購物車等檔期**再結帳。
- **尾牙換機潮**：1 月二手市場釋出多，**高階鏡頭（如 24-70 f

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2027-01-01 11:55:11`

#### AI Tips
# 台灣潛水裝備購買指南（2027年1月）

## 🛒 購買優惠

**實體店（北/中/南）**
- **台北**：潛水貨倉（信義區）、Blue Ocean（公館）、Decathlon 南港店（入門款便宜，適合先試水）
- **台中**：海人潛水、潛水主義
- **高雄**：大洋潛水、藍鯨潛水
- **建議**：1月是淡季，實體店議價空間大。直接問「現金價」和「套裝價」（面鏡+呼吸管+蛙鞋一起買通常可省 10–15%）。

**線上 / 社團**
- **蝦皮 / PChome**：適合買耗材（矽油、O-ring、防霧劑）
- **Facebook 社團**：「台灣潛水二手裝備交流」、「潛水裝備買賣」— 1月很多人出清去年裝備，二手調節器/BCD 可撿便宜，但**務必要求看保養紀錄與上次檢修日期**
- **日本代購**：日圓仍偏弱，GULL、TUSA 面鏡從日本買可省 20–30%，注意保固在台灣不適用

**1月季節提示**
- 台灣東北角（龍洞、鼻頭角）水溫約 18–20°C，需 5mm 防寒衣或乾衣；墾丁約 24–25°C，3mm 即可
- **1月是墾丁/小琉球淡季**，潛店常有「住宿+潛水」套裝折扣，適合安排 2–3 天潛旅
- 農曆年前（2027年春節約 2/6）是裝備促

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2027-01-01 11:55:05`

#### AI Flight Tips — January
# January 2027 Flight Deals Guide (from TPE/TSA)

**Japan — Tokyo, Osaka, Sapporo**
January is off-peak after New Year (Jan 1–3 is peak; Jan 4 onward drops sharply) — Sapporo is the exception, as ski season keeps it moderately busy. Book 6–10 weeks out for Tokyo/Osaka; 8–12 weeks for Sapporo. Cheapest: Peach, Tigerair Taiwan, and Scoot to Narita/Kansai; for Sapporo, compare Peach (TPE–CTS direct) vs. ANA/JAL sale fares. Watch: airlines' "early bird" winter sales in November–December and post-New Year flash sales on Tigerair/Peach apps.

**Thailand — Bangkok, Chiang Mai**
January is peak season (cool, dry weather) — book 8–12 weeks ahead, especially for Chiang Mai where January is high season. Cheapest: Thai Lion Air, VietJet (via SGN/HAN), and AirAsia (via KUL) often undercut direct EVA/China Airlines; direct red-eyes on Thai Airways are worth it if under ~NT$9,000 return. Watch: AirAsia and VietJet New Year promos (usually late Dec–early Jan) and Thai Lion's Tuesday fare drops.

**Europe — any major city**
January is deep off-peak (post-holiday) — the cheapest month of the year for Europe; book 8–14 weeks out. Cheapest: China Airlines/EVA direct to Amsterdam, Frankfurt, Vienna, London, or Paris; or one-stop via Istanbul (Turkish), Doha (Qatar), or Dubai (Emirates) — Gulf carriers often beat direct by 15–25%. Watch: EVA/China Airlines "early bird" promos in January–February for spring/summer travel, and Turkish Airlines' January sale.

**USA — West Coast or East Coast**
January is off-peak (post-holiday) — book 10–16 weeks ahead; West Coast (LAX/SFO/SEA) is cheaper and easier than East Coast. Cheapest: China Airlines/EVA direct to LAX/SFO/SEA; for East Coast, one-stop via LAX/SFO on the same ticket or via Seoul (Korean Air) / Tokyo (ANA) — often NT$5,000–10,000 cheaper than direct JFK. Watch: EVA/China Airlines Lunar New Year–timed sales (late Jan) for spring travel, and Delta/United fare drops on TPE–SEA/LAX.

**Egypt — Cairo**
January is peak season (mild winter weather, high tourist demand) — book 10–14 weeks ahead. No direct TPE–CAI flights: cheapest routings are via Istanbul (Turkish), Doha (Qatar), or Dubai (Emirates) — Turkish via IST is usually cheapest and shortest. Watch: Qatar and Turkish January sales; EgyptAir promos via BKK/KUL connections occasionally undercut Gulf carriers.

**Australia — Sydney, Melbourne**
January is peak (summer holidays, school break) — book 10–16 weeks ahead; fares spike Dec–mid-Jan, so late January departures are noticeably cheaper. Cheapest: China Airlines and EVA direct to SYD/MEL; Scoot via SIN and AirAsia

## 📚 Learning

### 📚 Learning — Finance
> `2027-01-01 11:55:13`

#### 📚 Today's Concept: Price-to-Earnings (P/E) Ratio

What it is: The P/E ratio is a stock's share price divided by its earnings per share (EPS), telling you how many dollars investors pay for each dollar of annual profit. It's the market's shorthand for how expensive a company is relative to what it actually earns.

Why it matters: It lets you compare valuations across companies and against a company's own history, so you can judge whether a stock is priced for optimism or pessimism. It's the fastest sanity check before you dig deeper.

Example: Company A trades at $120 with EPS of $4, so P/E = 30. Company B trades at $60 with EPS of $5, so P/E = 12. Same industry, but you're paying 2.5x more per dollar of earnings for A — justified only if A is growing much faster or is lower risk.

Rule of thumb: Compare P/E only within the same industry and against the company's 5-year average; a P/E far above peers without matching earnings growth is a warning sign, and a very low P/E often signals declining profits rather than a bargain.

### 🧩 LeetCode Blind 100
> `2027-01-01 11:55:17`

#### 🧩 Blind 100 — 39. Combination Sum [Backtracking]
**連結:** https://leetcode.com/problems/combination-sum/
> 📅 **Today's Daily Challenge:** #278 First Bad Version [Easy] — Tags: Binary Search, Interactive — https://leetcode.com/problems/first-bad-version/

# 39. Combination Sum

**Problem Type:** Backtracking / DFS with pruning (unbounded knapsack-style recursion)

**Key Insight:** Since elements can be reused, at each index `i` we branch into two choices: **take `candidates[i]`** (stay at `i`) or **skip it** (move to `i+1`). Prune whenever the running sum exceeds `target` — sort first so you can `break` early instead of `continue`.

**Approach:**
1. Sort `candidates` ascending (enables early `break` pruning).
2. DFS with state `(start_index, remaining, path)`.
3. Base case: `remaining == 0` → append `path.copy()` to results.
4. Loop `i` from `start_index` to end:
   - If `candidates[i] > remaining`: `break` (sorted, so all later are too big).
   - Append `candidates[i]`, recurse with `(i, remaining - candidates[i], path)` — note `i`, not `i+1`, to allow reuse.
   - Pop to backtrack.

**Python3 Solution:**
```python
class Solution:
    def combinationSum(self, candidates: list[int], target: int) -> list[list[int]]:
        candidates.sort()
        res = []
        n = len(candidates)

        def dfs(start: int, rem: int, path: list[int]) -> None:
            if rem == 0:
                res.append(path.copy())
                return
            for i in range(start, n):
                c = candidates[i]
                if c > rem:
                    break
                path.append(c)
                dfs(i, rem - c, path)   # i, not i+1 → reuse allowed
                path.pop()

        dfs(0, target, [])
        return res
```

**Complexity:** Time O(N^(T/M)) where M = min candidate, T = target (bounded by number of valid combinations × depth) | Space O(T/M) recursion depth + output size

**Blind 100 Note:** Canonical "combination with reuse" backtracking template. Teaches the **take/skip branching with index control** — the `i` vs `i+1` distinction is the entire difference between Combination Sum (reuse) and Combination Sum II (no reuse, dedupe). Practice next: **Combination Sum II (40)**, **Combination Sum III (216)**, **Subsets (78)**, **Permutations (46)**, **Word Break (139)**.

**Contest Tips:**
- **Sort first** — turns `continue` into `break`, a real speedup on large inputs.
- `path.copy()` (or `path[:]`) is mandatory — appending `path` directly gives you references to a mutated list.
- Don't dedupe here — duplicates in output are impossible because indices are non-decreasing and each combination is generated once.
- Common bug: using `i+1` in the recursive call → misses reuse cases like `[2,2,2]` for target 6.
- If target is 0 or candidates empty, loop handles it naturally (returns `[]`).
- For very large targets, consider memoizing on `(start, rem)` if you only need the count (LeetCode 377 Coin Change II style).

### 📷 Learning — Photography
> `2027-01-01 11:55:22`

#### 📷 Today's Concept: Post — Sharpening and Clarity vs Texture

**What it is:** Post-processing sharpening and clarity boost edge contrast and local midtone contrast, while texture targets fine detail specifically. They're separate sliders doing different jobs — sharpening works on edges, clarity on broader midtone contrast, texture on micro-detail.

**Why it matters:** Overdoing clarity or sharpening creates halos and crunchy, artificial skin; texture lets you add detail without that harsh look. For portraits, street, and landscape, knowing which slider to reach for keeps images crisp but natural.

**How to apply it:**
1. In Lightroom/Camera Raw, start with Texture for fine detail (skin, foliage, brick) — it's gentler than clarity.
2. Use Clarity sparingly on midtones for punch; keep it low or negative on portraits to avoid harsh skin.
3. Apply Sharpening last, with a mask (hold Alt/Option to see edges) so you sharpen edges, not smooth areas.
4. Use a luminance mask to sharpen only detailed regions and protect skies/skin.
5. For cinematic video, keep sharpening low in-camera and add subtle texture in post — heavy sharpening looks video-ish.

**Sony A7C tip:** Set Picture Profile to PP10 (HLG) or PP6 for video and lower in-camera Sharpness; shoot RAW for stills so sharpening stays non-destructive. The 35mm f/1.8 is a great walk-around for street and environmental portraits.

**Common mistake:** Cranking Sharpening and Clarity together for "pop," causing halos and plastic skin. Fix: sharpen edges only via masking, and use Texture for detail instead of pushing Clarity.

### 📚 Learning — Tech
> `2027-01-01 11:55:19`

#### 📚 Today's Concept: CQRS and Event Sourcing

**What it is:** CQRS splits reads and writes into separate models, so your query side can be denormalized for fast lookups while the write side enforces business rules. Event Sourcing stores state as an append-only log of events rather than current-state rows, letting you rebuild any projection by replaying history. They pair naturally but are independent patterns.

**When to use it:** Use CQRS when read and write workloads have wildly different shapes or scaling needs (e.g., a high-traffic product catalog read from many replicas while writes are rare and validated). Add Event Sourcing when you need a full audit trail, temporal queries, or the ability to derive new read models retroactively — like a financial ledger or order lifecycle system.

**Example:**
```typescript
// Write side: append events, no updates
events.append({ streamId: orderId, type: 'OrderPlaced', data: { items, total } });
events.append({ streamId: orderId, type: 'OrderShipped', data: { carrier } });

// Read side: separate projection, rebuilt by replay
on('OrderPlaced', e => db.orders.insert({ id: e.streamId, status: 'placed', ...e.data }));
on('OrderShipped', e => db.orders.update(e.streamId, { status: 'shipped' }));
```

**Gotcha:** People treat Event Sourcing as "just an audit log" and keep mutating current-state tables as the source of truth. The event log *is* the source of truth — projections are disposable and must be rebuildable. Also, don't reach for this on simple CRUD; the operational complexity (event versioning, eventual consistency, replay tooling) is real.

### 🎬 Learning — YouTube
> `2027-01-01 11:55:24`

#### 🎬 今日主題：Filmora — 介面導覽與基本剪輯工作流程
**類別：** Filmora

**是什麼：** Filmora 是入門級剪輯軟體，介面直覺、內建 AI 工具（自動字幕、智慧去背、AI 配樂），適合不想花太多時間學剪輯的新手。它把「匯入→剪接→加字→輸出」流程簡化在一個畫面完成。

**為什麼重要：** 你拍 A7C 的 4K 素材檔案大，Filmora 的代理剪輯與 AI 字幕能省下大量時間，讓你每週穩定產出而不被剪輯卡住。

**怎麼做：**
1. 開新專案，設定 1920×1080、30fps（先別急著剪 4K）。
2. 匯入素材到媒體庫，拖到時間軸，用「分割」鍵（Ctrl+B）剪掉 NG 片段。
3. 用「自動字幕」生成字幕，再手動校正錯字。
4. 加背景音樂（音量降到 -20dB 左右），片頭片尾各留 3 秒。
5. 輸出選 MP4、H.264，直接上傳 YouTube。

**新手常犯的錯：** 一次把整段素材全丟時間軸才開始剪，導致時間軸混亂。建議先粗剪挑出可用片段，再精修。

**延伸 idea：** 拍「A7C 一週隨手拍 Vlog」：每天 10 秒生活片段，用 Filmora 自動字幕＋統一調色，剪成 2 分鐘週記，測試你的頻道風格。
