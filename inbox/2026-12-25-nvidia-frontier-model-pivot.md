---
date: 2026-12-25
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-25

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

- **Nvidia 策略轉向：Jensen Huang 宣布 Nvidia 將成為「前沿 AI 模型公司」** — 對整個 AI stack 追蹤者來說是重大訊號，值得關注其對 GPU 需求與模型競爭格局的影響 ([link](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda))
- **台股單日大漲 2.06% 至 38,040，領漲三大指數** — 風險偏好明顯回升，但日經下跌 0.49% 顯示亞洲區域輪動；Watchlist 中 AVGO +2.43%、SMCI +6.54% 為 AI 族群亮點
- **Tesla Q4 交車預期 ~479,600 輛，分析師視為 2026 創紀錄年的門檻** — 搭配 Giga Berlin 擴編數千職位與 Cybercab 佈局，robotaxi 題材持續發酵 ([link](https://finance.yahoo.com/markets/stocks/articles/wall-street-expects-tesla-deliver-030501512.html))
- **年底實體店議價黃金期（12/26–12/31）** — 相機與潛水裝備皆建議此時進場談現金價（光華商場可談 3–8%、墾丁淡季 8–9 折），但鏡頭/機身可等 1 月 CES 後舊款再降
- **烏克蘭停火大致維持但盟友推動延長** — Zelensky 稱多數區域「平靜」，Putin 承認「輕微違規」；同時巴基斯坦葬禮自殺炸彈至少 19 死、加拿大網路攻擊警告引發擠兌現金 ([BBC](https://www.bbc.co.uk/news/articles/cmvggevxrdzno?at_medium=RSS&at_campaign=rss))

---

- 💻 **Tech & AI**: Nvidia 轉向前沿模型公司；Firecracker vs GVisor agent sandbox 比較；hybrid LLM KV cache eviction 導致重複迴圈陷阱；AirDrop 0-click 漏洞鏈
- 🤖 **AI 公司動態**: 僅 Tesla 項目（Q4 交車預期、Giga Berlin 擴編、Cybercab 效率宣稱）；OpenAI/Anthropic 今日無更新
- 🔵 **Google 動態**: EmbeddingGemma 生醫版、Ironwood TPU 分散式 serving 深入解析、ADK+MCP 供應鏈平台、A2UI 協議、Gemma 4 RL fine-tuning
- 📈 **Markets**: 台股 +2.06% 領漲、S&P +1.54%、日經 -0.49%；整體 risk-on 但亞洲分歧
- 🏠 **台灣房市**: 量縮價穩、區域分化；自住鎖定捷運/產業廊帶低公設中古屋，投資保守現金為王，留意 2027 重劃區賣壓
- 📊 **Watchlist**: AVGO/SMCI 領漲 AI 晶片股，AMD 逆勢下跌；估值欄位全 N/A 無法確認基本面
- 🌍 **World News**: 烏克蘭停火脆弱維持、美國聖誕風暴航班混亂、巴基斯坦爆炸案、加拿大網攻警告
- 📷 **Camera Deals**: 12/26–31 實體店議價黃金期；公司貨 vs 水貨價差 10–15%；日本代購注意 NT$20,000 免稅額
- 🤿 **Dive Gear Deals**: 墾丁/小琉球/綠島為冬季主潛點；防寒衣 3mm/5mm 剛需；社團二手與團購價低 10–15%
- ✈️ **Flight Tips**: 日本年底旺季避開 12/20–1/3；歐洲 12/1–18 最便宜；埃及冬季為旺季需早訂；泰國清邁 12–1 月最擠
- 📚 **Learning — Finance**: Gross vs Operating Margin — 毛利強但營益薄代表費用吃掉利潤，非生產成本問題
- 🧩 **LeetCode Blind 100**: #347 Top K Frequent Elements — bucket sort O(n) 為競賽首選；今日挑戰 #672 Bulb Switcher II
-

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-25 11:16:24`

#### Hacker News
- [Open-source AI backers are organizing for a Washington fight](https://www.semafor.com/article/12/23/2026/open-source-ai-backers-are-organizing-for-a-washington-fight) ⭐1132
- [A full 0-click AirDrop chain from a TLS bug](https://calif.io/research/airdrop) ⭐172
- [The IBM mainframe: How it runs and why it survives (2023)](https://arstechnica.com/information-technology/2023/07/the-ibm-mainframe-how-it-runs-and-why-it-survives/) ⭐130
- [Jensen Huang says Nvidia will now be a frontier AI model company](https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda) ⭐1110
- [Amazon Makes Its Pregnant Workers Hoist, Haul, and Strain in Violation](https://rewirenewsgroup.com/2026/12/23/amazon-pregnant-workers-lawsuit/) ⭐188
- [OpenAI Codex now refuses to compose original music via MIDI, notation, and code](https://github.com/openai/codex/issues/70477) ⭐463
- [White-tailed deer glow under UV light, generating photoluminescence](https://news.uga.edu/glowing-deer/) ⭐54
- [Community Sans: an average of crowdsourced handwriting](https://communitysans.com/) ⭐94
- [He Waited Nine Years in Prison for His Lawyer to File a Single Brief](https://www.propublica.org/article/post-conviction-legal-delays-pennsylvania) ⭐42
- [Firecracker vs. GVisor for AI Agent Sandboxes](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes) ⭐212

#### HuggingFace
- [From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets](https://huggingface.co/papers/2612.39800)
- [ReSink: Why Retaining Recurrent State Breaks Attention Sinks in Hybrid LLM](https://huggingface.co/papers/2612.32186)
- [LLaVA-OneVision-2.5: Towards Codec-Native Full-Frame-Rate Streaming Intelligence](https://huggingface.co/papers/2612.38897)
- [WorldVerse: Any Views To Compose, One World To Traverse](https://huggingface.co/papers/2612.39578)
- [DESA: Delivered-Energy Spectral Allocation for Merging Reinforced Experts](https://huggingface.co/papers/2612.39741)
- [Omni-Agent: Harnessing Agents for Any Modality](https://huggingface.co/papers/2612.35524)

#### ArXiv
- [Thinking with Metacognition: Rebalanced Exploration-Exploitation in LLMs](http://arxiv.org/abs/2612.40806v1)
- [Manushya-7B: Full-Duplex Spoken Dialogue in Hindi](http://arxiv.org/abs/2612.40799v1)
- [ORIGIN-0: Embracing Action-Centric Physical AI Pretraining](http://arxiv.org/abs/2612.40796v1)
- [Distribution-Aware Feature Response Explanations](http://arxiv.org/abs/2612.40779v1)
- [PlantTaxa: An Intelligent Context-Aware Plant Disease Diagnosis and Agricultural Advisory Framework Using Deep Learning and Environmental Intelligence](http://arxiv.org/abs/2612.40773v1)
- [All Gates Green: What Automated Checks Catch and Miss in an LLM Engine for Early-Stage Product Innovation](http://arxiv.org/abs/2612.40769v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-25 11:16:30`

#### Tesla
- [Wall Street Expects Tesla to Deliver About 479,600 Vehicles in Q4. This Is the Number That Would Make 2026 a Record Year.](https://finance.yahoo.com/markets/stocks/articles/wall-street-expects-tesla-deliver-030501512.html)
- [Uber founder sends Elon Musk a rare message](https://finance.yahoo.com/technology/articles/uber-founder-sends-elon-musk-023700088.html)
- [Tesla Plans Thousands of New Jobs in Germany’s Giga Berlin Facility as Elon Musk Ramps Up Cybercab Ambitions](https://finance.yahoo.com/technology/articles/tesla-plans-thousands-jobs-germany-013004664.html)
- [Musk Thinks Cybercab Could Hit “200 Miles per Gallon Equivalent.” That Widens Tesla’s Robotaxi Cost Edge](https://finance.yahoo.com/markets/stocks/articles/musk-thinks-cybercab-could-hit-214520351.html)

### 🔵 Google 動態
> `2026-12-25 11:16:27`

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
> `2026-12-25 11:16:32`

#### Indices
- S&P 500: 7,430.93 ▲1.54%
- 台股加權: 38,040.02 ▲2.06%
- 日經 225: 60,316.32 ▼0.49%

### 🏠 台灣房市
> `2026-12-25 11:17:20`

#### AI 分析
## 台灣房市快評（2026-12-25）

**1. 整體趨勢**
市場呈「量縮價穩、區域分化」格局：高總價住宅仍有實價支撐（115S3多筆單價破40萬/㎡），但掛牌量能集中在低總價、捷運/產業廊帶物件，買方觀望氣氛未散。政策面信用管制與房貸緊縮持續壓抑投資買盤，自住剛需成為成交主力。

**2. 值得注意的地區/物件**
- **桃園龜山A7、林口A9**：捷運+ASML/華亞科產業聚落，三房平車、一房車產品掛牌密集，屬「產業+軌道」雙題材，但供給量大需留意去化。
- **新竹東區埔頂（竹科悅揚）**：竹科剛需支撐，朝南三房平車為主流自住型。
- **中和景安站低公設華廈**：捷運沿線、低公設比物件在緊縮環境下抗跌性較佳。
- **淡水山河帝寶預售**：景觀高樓3房雙車，屬高總價休閒型產品，去化速度偏慢，議價空間較大。
- **左營榮總套房（可租補）**：醫療商圈+租補政策，適合收租型小資。

**3. 給自住者**
優先鎖定捷運/產業廊帶的中古低公設物件（中和、A7、竹科周邊），善用賣方讓利與議價空間；避開供給量過大的重劃區高樓層預售，交屋期風險高。

**4. 給投資者**
高總價住宅單價雖高但流動性差，不建議追高；可關注左營、龍潭等「租補+商圈」小坪數收租物件，但須精算投報率與空置風險。整體建議保守、現金為王，等待政策與利率明朗。

**5. 風險提醒**
實價登錄高總價樣本偏少，易失真；重劃區餘屋與預售交屋潮為2027年潛在賣壓，進場前務必查核區域待售量與建商財務。

#### 591 最新
- [高雄市左營區民族一路960巷可租補💞左營18坪陽光獨立套房，榮總正對面](https://rent.591.com.tw/rent-detail-22572827.html)
- [新北市淡水區中正東路二段5巷✨預售✨淡水山河帝寶👍最佳山海景觀高樓3房雙車~永慶安筑](https://sale.591.com.tw/sale-detail-21481973.html)
- [新北市林口區文化三路二段柳小真｜A9、近ASML、中山路商圈『幸福市』一房車](https://sale.591.com.tw/sale-detail-21481971.html)
- [桃園市龜山區文青路專任🌾A7體育大學站🌾麗寶快樂家🌾朝南三房平車](https://sale.591.com.tw/sale-detail-21481972.html)
- [桃園市桃園區三民路三段🍎專賣🍎🍎六福景觀極品三房🍎🍎0955036338](https://sale.591.com.tw/sale-detail-21481970.html)
- [新北市中和區景平路V+低公設景安站電梯華廈](https://sale.591.com.tw/sale-detail-21481969.html)
- [桃園市龍潭區中正路龍潭中正路整棟金透店](https://rent.591.com.tw/rent-detail-22572826.html)
- [新竹市東區埔頂二路專任竹科悅揚朝南美三房平車最優棟別有視野](https://sale.591.com.tw/sale-detail-21481968.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-25 11:16:55`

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
- [Asian markets mixed as US-China trade truce offsets chip tensions](https://finance.yahoo.com/markets/world-indices/articles/asian-markets-mixed-us-china-030233380.html) — AFP
- [Jensen Huang Just Said Nvidia's Chip Rental Plan Will "Turn Out Fantastic" for Shareholders. Here's Where I Stand on the Stock.](https://finance.yahoo.com/markets/stocks/articles/jensen-huang-just-said-nvidias-023701089.html) — Motley Fool
- [Netflix Stock Fell 33% in 2026. Is It Finally a Buy?](https://finance.yahoo.com/markets/stocks/articles/netflix-stock-fell-33-2026-021102724.html) — Motley Fool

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
- [Stock Market Today, Dec. 24: Nvidia Stock Climbs as SpaceX Reportedly Plans $250 Billion AI Chip Spending Spree](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-24-222447302.html) — Motley Fool
- [Jim Cramer splits Nvidia and AMD stocks with blunt CEO warning](https://finance.yahoo.com/markets/stocks/articles/jim-cramer-splits-nvidia-amd-221700566.html) — TheStreet
- [Explainer-Here's what's in the China chip curbs bill Trump will sign](https://finance.yahoo.com/news/explainer-tougher-curbs-ai-chip-185447554.html) — Reuters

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
- [Dan Ives Calls Chip Selloff Overdone Relative To AI Buildout Strength — Says Hyperscaler Capex Is The Next Catalyst](https://finance.yahoo.com/technology/ai/articles/dan-ives-calls-chip-selloff-232717806.html) — Stocktwits
- [Stock Market Today, Dec. 24: Anthropic Stock Hits Record High, Putting Its $2 Trillion Valuation in Focus](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-24-220842538.html) — Motley Fool
- [Big Tech Is Dragging the Market Lower. Here's Why That Matters for Your ETF Portfolio.](https://finance.yahoo.com/markets/stocks/articles/big-tech-dragging-market-lower-215702996.html) — Motley Fool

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
- [Stock Market Today, Dec. 24: Anthropic Stock Hits Record High, Putting Its $2 Trillion Valuation in Focus](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-24-220842538.html) — Motley Fool
- [Big Tech Is Dragging the Market Lower. Here's Why That Matters for Your ETF Portfolio.](https://finance.yahoo.com/markets/stocks/articles/big-tech-dragging-market-lower-215702996.html) — Motley Fool
- [Alphabet (GOOGL) Outpaces Stock Market Gains: What You Should Know](https://finance.yahoo.com/markets/stocks/articles/alphabet-googl-outpaces-stock-market-214505983.html) — Zacks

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
- [5 Stocks That Will Make You Rich Over the Next 5 Years](https://finance.yahoo.com/markets/stocks/articles/5-stocks-rich-over-next-021021479.html) — Insider Monkey
- [Amazon, Walmart, Netflix forced to drop endless AI customer calls](https://finance.yahoo.com/technology/ai/articles/ai-law-forces-companies-let-000000589.html) — TheStreet
- [Beloved toy retailer's comeback draws cheers from billionaire twins](https://finance.yahoo.com/markets/stocks/articles/beloved-toy-retailers-comeback-draws-200000808.html) — TheStreet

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
- [Shopify Stock Is 74 Cents From a Record at 109 Times Earnings. Time to Take Profits?](https://finance.yahoo.com/markets/stocks/articles/shopify-stock-74-cents-record-210244563.html) — 24/7 Wall St.
- [Wall Street ends higher on Christmas Eve on trade optimism, megacap gains](https://finance.yahoo.com/markets/stocks/articles/us-stock-futures-edge-higher-104241217.html) — Reuters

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
- [This Analyst Picks Bloom Energy As His ‘Single Best Idea’ For 2027, Broadcom ‘Safest’ Bet](https://finance.yahoo.com/markets/stocks/articles/analyst-picks-bloom-energy-single-223622195.html) — Stocktwits
- [Stock Market Today, Dec. 24: Nvidia Stock Climbs as SpaceX Reportedly Plans $250 Billion AI Chip Spending Spree](https://finance.yahoo.com/markets/stocks/articles/stock-market-today-dec-24-222447302.html) — Motley Fool
- [Explainer-Here's what's in the China chip curbs bill Trump will sign](https://finance.yahoo.com/news/explainer-tougher-curbs-ai-chip-185447554.html) — Reuters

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
- [Can Arm Holdings' Royalty Growth Usher in a New Era of Expansion?](https://finance.yahoo.com/markets/stocks/articles/arm-holdings-royalty-growth-usher-175700422.html) — Zacks
- [Sam Altman Wants a Federal Agency to Cap How Smart AI Can Get](https://finance.yahoo.com/technology/ai/articles/sam-altman-wants-federal-agency-152352387.html) — 24/7 Wall St.
- [Nvidia Has a Stronger Profit Shield Against a Brutal Slump](https://finance.yahoo.com/markets/stocks/articles/nvidia-stronger-profit-shield-against-134143661.html) — GuruFocus.com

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
- [Palantir Stock Hinges On Contracts, Not Sales Growth](https://finance.yahoo.com/markets/stocks/articles/palantir-stock-hinges-contracts-not-194515946.html) — Trefis
- [Stanley Druckenmiller Dumped Palantir Stock Earlier in the Artificial Intelligence (AI) Revolution. Here's Why He Just Bought It Back.](https://finance.yahoo.com/markets/stocks/articles/stanley-druckenmiller-dumped-palantir-stock-182002367.html) — Motley Fool
- [Michael Burry Shorts Palantir Stock Again, Calls Its $500 Billion Value 'Laughable'](https://finance.yahoo.com/markets/stocks/articles/michael-burry-shorts-palantir-stock-172824750.html) — GuruFocus.com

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
- [Forget Nvidia: Super Micro Has More Riding on SpaceX’s $250 Billion Chip Plan](https://finance.yahoo.com/markets/stocks/articles/forget-nvidia-super-micro-more-180623864.html) — TIKR
- [Super Micro Rises 1%, Dell Up 2% as U.S. and China Extend Trade Truce Six Months](https://finance.yahoo.com/markets/stocks/articles/super-micro-rises-1-dell-165031602.html) — TIKR
- [What Matters Now For Super Micro Stock?](https://finance.yahoo.com/markets/stocks/articles/matters-now-super-micro-stock-154505705.html) — Trefis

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
- [Wall Street Expects Tesla to Deliver About 479,600 Vehicles in Q4. This Is the Number That Would Make 2026 a Record Year.](https://finance.yahoo.com/markets/stocks/articles/wall-street-expects-tesla-deliver-030501512.html) — Motley Fool
- [Uber founder sends Elon Musk a rare message](https://finance.yahoo.com/technology/articles/uber-founder-sends-elon-musk-023700088.html) — TheStreet
- [Tesla Plans Thousands of New Jobs in Germany’s Giga Berlin Facility as Elon Musk Ramps Up Cybercab Ambitions](https://finance.yahoo.com/technology/articles/tesla-plans-thousands-jobs-germany-013004664.html) — Benzinga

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
> `2026-12-25 11:17:22`

- [Zelensky and Putin say truce largely holding as Ukraine and allies call for extension](https://www.bbc.co.uk/news/articles/cmvggevxrdzno?at_medium=RSS&at_campaign=rss)
- ['We're on constant combat alert': Uneasy Christmas near Ukraine front line as ceasefire begins](https://www.bbc.co.uk/news/articles/cmd77n2q87qno?at_medium=RSS&at_campaign=rss)
- [Christmas Eve storm bring flight chaos and flood warnings to US](https://www.bbc.co.uk/news/articles/c6n88g99jy72o?at_medium=RSS&at_campaign=rss)
- [At least 19 people killed in suicide bombing at Pakistan funeral](https://www.bbc.co.uk/news/articles/c3j44v14x8wzo?at_medium=RSS&at_campaign=rss)
- [Demand for cash jumps in Canada after cyber-attack warning](https://www.bbc.co.uk/news/articles/cm5yyxqy7nrwo?at_medium=RSS&at_campaign=rss)
- [Belgium's king uses Christmas message to call for end to political crisis](https://www.bbc.co.uk/news/articles/c65yyrjn18vno?at_medium=RSS&at_campaign=rss)
- [Christmas Eve spacewalk disrupted by 'finicky' connector on International Space Station](https://www.bbc.co.uk/news/articles/c6999rjzyrnlo?at_medium=RSS&at_campaign=rss)
- [Sale of Meta smart glasses banned in Netherlands](https://www.bbc.co.uk/news/articles/cqdrrd642v36o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-25 11:17:31`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2026-12-25）

## 【購買優惠】年底入手攻略

**各通路特性（2026 年底現況）**

| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡 | 常有「24h 閃購」與信用卡回饋疊加；比價後再下單 |
| **momo** | 配件、腳架、燈具 | 雙 12 後仍有「年終清倉」；momo 幣可折抵，但留意是否為水貨標示 |
| **光華商場（台北）** | 二手鏡頭、議價空間大 | 12 月底店家衝年度業績，現金價可談 3–8%；務必當場測焦、檢查序號與保固卡 |
| **日本代購（Bic Camera / Map Camera）** | 日系鏡頭、富士/索尼機身 | 日圓匯率仍是關鍵；注意「國際保固」與台灣海關免稅額（NT$20,000 以下免稅） |
| **二手（DCView、蝦皮、FB 社團）** | 高階鏡頭、停產機 | 年底換機潮釋出多；面交必測：快門數、感光元件壞點、鏡頭入塵與對焦馬達聲 |

**12 月季節性技巧**
- **年底清倉 + 年度業績壓力**：12/26–12/31 是實體店議價黃金期，比聖誕檔更敢給折扣。
- **公司貨 vs 水貨**：年底促銷常混賣，認明「台灣代理商保固卡」與發票；水貨價差 10–15% 但維修自付。
- **信用卡 + 平台回饋疊加**：先查當月回饋上限，大額分期的零利率方案常比現金折扣划算。
- **別在 12/31 前衝動買**：1 月 CES 後新機發表，舊款 2–3 月會再降；除非急需，鏡頭

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-25 11:17:37`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（依區域）**
- **台北/新北**：潛水貨倉（品項齊、可試穿）、海人潛水、Blue Ocean；建議先電話確認庫存再前往
- **台中**：潛水主義、海洋星球 — 中部選擇較少，熱門尺寸常缺貨，先預訂
- **高雄/墾丁**：墾丁大街周邊多家店（如台灣潛水、水世界），冬季淡季議價空間大，可談到 8–9 折或送保養
- **線上**：PChome/momo 潛水專區（比價方便但試穿難）、蝦皮官方店；大型裝備（BCD、調節器）建議實體試穿後再線上下單同款

**Facebook 社團（二手/團購）**
- 「潛水裝備買賣交換」類社團活躍，12 月不少人出清今年裝備；二手調節器務必要求保養紀錄，面交試壓
- 團購多在社團發起，冬季團購價常比店面低 10–15%

**12 月季節提示**
- 台灣東北季風強，**墾丁、小琉球、綠島**仍是主要潛點；北部（東北角）浪大，多數店轉做裝備保養與課程
- 年底促銷：聖誕/跨年檔期，店家常推「裝備+課程」組合價；年終出清舊款（如去年款防寒衣）折扣最深
- 防寒衣是冬季剛需（水溫約 22–26°C，建議 3mm 或 5mm），12 月買

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-25 11:17:27`

#### AI Flight Tips — December
# Flight Deals Brief — Departing Taiwan (TPE/TSA), December 2026

**Japan (Tokyo, Osaka, Sapporo)**
- Peak season (year-end holidays + ski season for Sapporo); fares spike Dec 20–Jan 3, so target early December or post–Jan 5 for savings.
- Book 6–10 weeks ahead for Tokyo/Osaka; Sapporo ski routes need 10–14 weeks (limited capacity).
- Cheapest: Peach, Scoot, and Tigerair Taiwan to Tokyo/Osaka (~NT$6–9k round trip); for Sapporo, fly Peach via Osaka or compare China Airlines direct.
- Watch: Year-end "early bird" sales from Scoot/Peach in October–November; JAL/ANA Taiwan resident fares occasionally undercut LCCs on checked-bag-inclusive trips.

**Thailand (Bangkok, Chiang Mai)**
- Peak (cool season + New Year); Chiang Mai is especially busy Dec–Jan — book early or shift to late December weekdays.
- Book 8–12 weeks ahead; Chiang Mai via Bangkok adds a cheap domestic leg (AirAsia/Nok) vs. limited direct flights.
- Cheapest: Thai Lion Air, Scoot via Singapore, or VietJet via Ho Chi Minh (~NT$7–10k); direct on China Airlines/EVA for ~NT$11–14k.
- Watch: Thai AirAsia and VietJet flash sales (monthly, 1–3 day windows); Chiang Mai direct charters appear sporadically in December.

**Europe (any major city)**
- Off-peak (winter, excluding Christmas week); December 1–18 and January are cheapest — avoid Dec 20–Jan 2.
- Book 12–20 weeks ahead; winter fares from Taipei are among the year's lowest.
- Cheapest: China Eastern/Air China via Shanghai (~NT$18–24k), or Turkish via Istanbul; Emirates/Qatar ~NT$26–30k with better connections.
- Watch: Turkish Airlines and Emirates December promos; China Eastern "winter sale" fares often drop below NT$20k to Paris/Frankfurt.

**USA (West Coast / East Coast)**
- Off-peak for West Coast (except Dec 20–Jan 3); East Coast is peak around Christmas — fly before Dec 18 or after Jan 4.
- Book 10–16 weeks ahead; LAX/SFO direct routes reward early booking, East Coast needs 14+ weeks for holiday dates.
- Cheapest: China Airlines/EVA direct to LAX/SFO (~NT$28–35k); for East Coast, Delta/United via Seoul or Tokyo (~NT$32–40k) beats one-stop Chinese carriers on time.
- Watch: EVA/China Airlines "early bird" promos in September–October; Delta/Korean Air joint fares via ICN.

**Egypt (Cairo)**
- Peak (winter is high season for Nile cruises and Red Sea); December is prime — book early.
- Book 12–16 weeks ahead; limited one-stop options mean capacity tightens fast.
- Cheapest: China Eastern via Shanghai or Emirates/Qatar via Gulf (~NT$30–38k); Turkish via Istanbul is often the best value (~NT$28–34k).
- Watch:

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-25 11:17:38`

#### 📚 Today's Concept: Gross Margin and Operating Margin

What it is: Gross margin is (revenue minus cost of goods sold) divided by revenue, showing how much you keep after making the product. Operating margin is operating income divided by revenue, showing what's left after also paying R&D, sales, marketing, and admin costs.

Why it matters: Comparing the two reveals where money leaks. A healthy gross margin with a weak operating margin means your overhead is eating profits, not your production costs.

Example: A SaaS company has $10M revenue, $2M in hosting and support costs (COGS), so gross margin is 80%. It spends $5M on sales, marketing, and engineering, leaving $3M operating income, so operating margin is 30%. A hardware company has $10M revenue, $6M in materials and manufacturing, so gross margin is 40%, and $2M overhead, so operating margin is 20%.

Rule of thumb: If gross margin is strong but operating margin is thin or negative, check whether sales and marketing spend is buying growth or just burning cash; if gross margin itself is low and shrinking, pricing power or production efficiency is the problem.

### 🧩 LeetCode Blind 100
> `2026-12-25 11:17:41`

#### 🧩 Blind 100 — 347. Top K Frequent Elements [Arrays & Hashing]
**連結:** https://leetcode.com/problems/top-k-frequent-elements/
> 📅 **Today's Daily Challenge:** #672 Bulb Switcher II [Medium] — Tags: Math, Bit Manipulation, Depth-First Search, Breadth-First Search — https://leetcode.com/problems/bulb-switcher-ii/

**Problem Type:** Frequency counting + Top-K selection (Heap / Bucket Sort)

**Key Insight:** Count frequencies with a hashmap, then either heapify the top-k in O(n log k) or use bucket sort by frequency for O(n) — bucket sort is the contest-winning move here since frequencies are bounded by `n`.

**Approach:**
1. Build `count = Counter(nums)` — O(n).
2. Bucket sort: create `buckets = [[] for _ in range(len(nums)+1)]`, place each `num` at index `count[num]`.
3. Iterate buckets from high to low, collect until `k` elements gathered.

**Python3 Solution:**
```python
class Solution:
    def topKFrequent(self, nums: List[int], k: int) -> List[int]:
        count = Counter(nums)
        buckets = [[] for _ in range(len(nums) + 1)]
        for num, freq in count.items():
            buckets[freq].append(num)
        res = []
        for freq in range(len(buckets) - 1, 0, -1):
            for num in buckets[freq]:
                res.append(num)
                if len(res) == k:
                    return res
        return res
```

**Complexity:** Time O(n) | Space O(n)

**Blind 100 Note:** Represents the "frequency map + top-k selection" pattern. Teaches you to recognize when bucket sort beats heap (bounded key range). Practice: 692 (Top K Frequent Words), 451 (Sort Characters by Frequency), 215 (Kth Largest Element), 973 (K Closest Points).

**Contest Tips:**
- `Counter` is your friend — one line, C-speed.
- Bucket size must be `len(nums)+1` (max possible frequency is `n`).
- Heap alternative: `heapq.nlargest(k, count, key=count.get)` — one-liner, O(n log k), great when you don't want to think.
- Edge cases: `k == len(count)` (return all keys), all elements identical, `k == 1`.
- Don't sort `count.items()` by value — that's O(n log n) and loses the point of the problem.
- Return order doesn't matter per problem statement — don't waste time sorting the result.

### 📷 Learning — Photography
> `2026-12-25 11:17:46`

#### 📷 Today's Concept: Composition — Rule of Thirds in Practice

**What it is:** The Rule of Thirds divides your frame into a 3x3 grid, placing key subjects and horizon lines along those lines or intersections instead of dead center. It's a compositional shortcut that creates balance and visual tension without feeling static.

**Why it matters:** Off-center placement gives viewers' eyes a natural path through the image and leaves "breathing room" that makes portraits feel intentional and landscapes feel expansive. Centered compositions often read as snapshots; thirds-based ones read as photographs.

**How to apply it:**
1. Turn on the grid: Menu → Camera Settings → Grid Line → Rule of 3x3 Grid (or press DISP to cycle overlays).
2. For portraits, place the nearest eye on the upper-left or upper-right intersection — never the center.
3. For landscapes, drop the horizon on the lower third (sky emphasis) or upper third (foreground emphasis) — avoid splitting it 50/50.
4. For street work, pre-compose with an intersection and wait for a subject to walk into it.
5. In video, keep your subject on a third line and leave negative space on the opposite side for movement or text.

**Sony A7C tip:** Enable "Grid Line" in the menu and pair it with Focus Magnifier or the level gauge for handheld cinematic work — the compact EVF makes grid discipline essential since you're not framing through a large monitor.

**Common mistake:** Treating thirds as a law — centering everything slightly off-center "just because." If the composition doesn't feel balanced, recenter deliberately or break the rule with intent.

### 📚 Learning — Tech
> `2026-12-25 11:17:43`

#### 📚 Today's Concept: Distributed Transactions and the Saga Pattern

**What it is:** A distributed transaction spans multiple services/databases that can't use a single ACID transaction. The Saga pattern replaces it with a sequence of local transactions, each publishing an event or message that triggers the next step; if a step fails, compensating transactions undo prior steps.

**When to use it:** When you need consistency across microservices without distributed locking (e.g., 2PC is too slow or unsupported). Real-world: an e-commerce order flow — reserve inventory, charge payment, create shipment — where each service owns its own database.

**Example:**
```python
def place_order(order):
    try:
        inventory.reserve(order)      # step 1
        payment.charge(order)         # step 2
        shipping.create(order)        # step 3
    except PaymentFailed:
        inventory.release(order)      # compensate step 1
    except ShippingFailed:
        payment.refund(order)         # compensate step 2
        inventory.release(order)      # compensate step 1
```

**Gotcha:** Sagas give you *eventual* consistency, not atomicity — intermediate states are visible to users, and compensations must be idempotent and retry-safe. Also, compensation isn't a true rollback: a refunded payment leaves an audit trail, and some side effects (sent emails, shipped goods) can't be undone.

### 🎬 Learning — YouTube
> `2026-12-25 11:17:50`

#### 🎬 今日主題：剪輯 — J-Cut 和 L-Cut：讓影片剪輯流暢的技巧
**類別：** 剪輯

**是什麼：** J-Cut 是先聽到下一段聲音、畫面才切過去；L-Cut 是畫面先切、上一段聲音延續。兩者都是讓聲音與畫面錯開的剪輯手法。

**為什麼重要：** 能消除「硬切」的突兀感，讓 Vlog 對話和轉場自然流暢，觀眾更願意看完。

**怎麼做：**
1. 在剪輯軟體中把音軌和畫軌分離（AI 工具如 Descript、CapCut 也支援）。
2. 找一段說話或環境音，把音訊往前拉 0.5–1 秒，覆蓋到前一個畫面 → J-Cut。
3. 或把音訊往後延，讓聲音延續到下一畫面 → L-Cut。
4. 轉場處保留 3–5 秒重疊，避免太短聽不清。
5. 用耳機反覆試聽，確認沒有突然斷音。

**新手常犯的錯：** 音畫錯開太多（超過 2 秒）造成對不上嘴。建議先從 0.5 秒練起，只用在轉場與對話銜接。

**延伸 idea：** 拍一支「A7C 一日隨拍」Vlog，用 J-Cut 讓街頭環境音先入、再帶出畫面，示範聲音先行如何讓旅遊片段更有臨場感。
