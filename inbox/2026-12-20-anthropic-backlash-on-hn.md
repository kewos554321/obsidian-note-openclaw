---
date: 2026-12-20
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-20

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

- **AI 硬體供應鏈訊號浮現**：Micron 指出單台人形機器人可能需超過 100GB DRAM，機器人艦隊將與 AI 伺服器爭奪記憶體晶圓產能 — 值得追蹤的長期瓶頸題材。[Link](https://finance.yahoo.com/technology/ai/articles/micron-says-one-humanoid-could-000622173.html)
- **美股 AI 基礎設施股大爆發**：ARM +14.32%、SMCI +13.11%、AVGO +8.42%，S&P 500 單日 +4.69% 至 7,301 — 資金明顯輪動到客製化晶片/網路/IP 授權，但注意估值數據全為 N/A，目前只有動能訊號。
- **Google 一口氣推三款 Gemini 新模型**：Helium（前沿通用+機器人）、Titanium（資安防禦）、EmbeddingGemma（生醫檢索）— 若你在評估 LLM 供應商，這週值得重新比價。[Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- **Anthropic 遭 HN 洗版批評**：科學自由爭議 + MIT 推 NO CLAUDE License（MITNC-1.0），另有「別付 Claude API 費率」一文 — 若你在調 LLM pipeline 成本，這篇必讀。[Link](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)
- **年底採購窗口開啟**：相機/潛水裝備 12/25–12/31 年終清倉議價空間最大（光華實體店、潛水整套 8–85 折）；機票方面日本/澳洲正值旺季，改期到 1 月中可省 25–35%。

---

- 💻 **Tech**: Anthropic 爭議主導 HN；OpenAI 宣稱證明 BSD 秩猜想（AI 輔助形式數學訊號）；多篇 agent 安全與效率論文。
- 🤖 **AI 公司動態**: Tesla 聚焦機器人記憶體需求與估值；Musk 預測 SpaceX 2027 年 ARR 上看 1 兆美元；OpenAI/Anthropic 無更新。
- 🔵 **Google 動態**: Gemini Helium/Titanium 雙模型 + 機器人佈局；LiteRT 遷移指南；A2A 讓外部 App 呼叫 Gemini Enterprise agents。
- 📈 **Markets**: S&P 500 +4.69% 領漲，台股僅 +0.44%、日經 +1.20%，亞洲市場明顯落後。
- 🏠 **台灣房市**: 量縮價穩、高總價撐盤；自住鎖定捷運+車位低總價二至三房，投資看竹科外溢與可租補套房。
- 📊 **Watchlist**: ARM/SMCI/AVGO 領漲，AI 半導體與 IP 股獨強；估值數據缺失，僅動能訊號。
- 🌍 **World News**: 羅馬尼亞指控俄攻擊北約水域貨船；美對以色列 60 億軍售引發民主黨反彈；烏克蘭基輔汽車炸彈案鎖定嫌犯。
- 📷 **Camera Deals**: 12 月底年終清倉議價空間最大；今日技巧：逆光輪廓光+補光人像。
- 🤿 **Dive Gear Deals**: 淡季整套購買可談 8–85 折並要求含首次保養；日本代購便宜 15–25% 但保固無效。
- ✈️ **Flight Tips**: 日本/澳洲旺季票價高點，1 月中出發省 25–35%；歐洲淡季土耳其/阿聯酋轉機可省 6–10k。
- 📚 **Learning — Finance**: 52 週高低點 + 均線；200 日線當趨勢濾網，但 52 週新高仍可能高估。
- 🧩 **LeetCode Blind 100**: 252 Meeting Rooms — 排序後比較相鄰端點，注意用 `<` 而非 `<=`。
- 📷 **Learning — Photography**: 人像擺姿：身體轉 30–45°、相機略高於眼、下巴微收、手要有事做。
-

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-20 10:05:47`

#### Hacker News
- [Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html) ⭐413
- [City Wikis could make the internet kinda fun again](https://weirdgloop.org/blog/i-think-city-wikis-could-make-the-internet-kinda-fun-again) ⭐168
- [Mateo Flórez, 90-year-old inventor creating paintings with X-ray and a scalpel](https://en.ara.cat/sunday/mateo-florez-the-ninety-year-old-inventor-who-has-gone-viral-with-an-x-ray-and-scalpel_130_5935510.html) ⭐69
- [Anthropic is becoming one of the greatest threats to scientific freedom](https://twitter.com/mark_k/status/2134189805395120497) ⭐2038
- [OpenAI's proof of the rank conjecture of Birch and Swinnerton-Dyer for EC over ℚ](https://github.com/openai/math/tree/82134501e62799757b9ca899d24403885c3dd1bf/preprints/The-rank-conjecture-of-Birch-and-Swinnerton-Dyer-for-elliptic-curves-over-Q-December-19-2026) ⭐46
- [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc) ⭐1689
- [Signal Desktop Retains Contact Info After You Delete a Chat](https://resident.ngo/lab/writeups/signals-of-contact-what-signal-desktop-keeps-after-you-delete-a-chat/) ⭐44
- [The Core Math Behind Transformers Was Invented in Soviet Georgia](https://valeman.medium.com/the-core-math-behind-transformers-was-not-invented-at-google-it-was-published-53-years-earlier-in-a07b44f37e01) ⭐49
- [SSHush – a policy-aware SSH agent](https://sshu.sh/) ⭐29
- [Manifold Open-Sources Chicane to Help Defend Against AI-Powered Attacks](https://www.manifold.security/blog/chicane-open-source-web-decoy) ⭐67

#### HuggingFace
- [Playing the Long Game: Adversarial Self-Play for Multi-Turn Safety](https://huggingface.co/papers/2612.23707)
- [Surround: Camera-Controllable 360° Video Generation from Sparse Views via Persistent 3D Conditioning](https://huggingface.co/papers/2612.22924)
- [BSM Atlas: Forces and Matter Beyond the Standard Model](https://huggingface.co/papers/2612.27739)
- [Training at the Capability Frontier: Self-Improving Search Agents via Policy-Guided Task Synthesis](https://huggingface.co/papers/2612.28290)
- [Benchmarking Embodied Fluid Intelligence](https://huggingface.co/papers/2612.29393)
- [FEAL: The First Exam for Agentic Laboratories](https://huggingface.co/papers/2612.25628)

#### ArXiv
- [On Post-Hoc Dimensionality Reduction of Text Embeddings](http://arxiv.org/abs/2612.29450v1)
- [Self-Sparsifying Representations in Joint-Embedding Predictive Architectures](http://arxiv.org/abs/2612.29447v1)
- [Accelerating Video World Models at the Edge via Defect-Adaptive Reanchoring](http://arxiv.org/abs/2612.29444v1)
- [Joint Discrete Diffusion](http://arxiv.org/abs/2612.29437v1)
- [Inside a Visual Token: Modeling Bit Dependencies with Walsh Amplitudes](http://arxiv.org/abs/2612.29435v1)
- [Hybrid Analytic Differentiability for Physics Simulation](http://arxiv.org/abs/2612.29429v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-20 10:05:51`

#### Tesla
- [Micron Says One Humanoid Could Need Over 100GB of DRAM. Robot Fleets Would Compete With AI Servers for Its Wafers](https://finance.yahoo.com/technology/ai/articles/micron-says-one-humanoid-could-000622173.html)
- [Bought Tesla Stock for the SpaceX Merger? Here Are Your 3 Options Now.](https://finance.yahoo.com/markets/stocks/articles/bought-tesla-stock-spacex-merger-233501148.html)
- [Tesla (TSLA) Stock Looks Fully Priced Despite Big Sales Ambitions](https://finance.yahoo.com/markets/stocks/articles/tesla-tsla-stock-looks-fully-230708888.html)
- [Elon Musk Predicts SpaceX Could Have up to $1 Trillion in Annual Recurring Revenue in 2027. Here’s What That Would Mean for Investors.](https://finance.yahoo.com/technology/ai/articles/elon-musk-predicts-spacex-could-213502452.html)

### 🔵 Google 動態
> `2026-12-20 10:05:49`

#### Google AI Blog
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
- [Introducing EmbeddingGemma for Biomedicine](https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/)
- [Try the new Google Finance app on iOS for real-time market data and instant insights.](https://blog.google/products-and-platforms/products/search/google-finance-ios-app/)
- [What artists taught us about creative tools in 2026](https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/)
- [Advancing frontier cyber defense with Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
#### Google Blog
- [Google’s 2026 year in review: Research breakthroughs for the agentic era](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
- [Introducing Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)
- [Here’s how we help cities time traffic lights to cut emissions.](https://blog.google/innovation-and-ai/models-and-research/google-research/green-light-ask-a-scientist-video/)
- [Google.org supports pediatric literacy in Georgia.](https://blog.google/company-news/outreach-and-initiatives/google-org/wellstar-small-talk-georgia-literacy/)
- [Inside our project to curb stop-and-go traffic](https://blog.google/innovation-and-ai/models-and-research/google-research/green-light-traffic-reduction/)
#### Google Developers
- [Upgrading from TensorFlow Lite to LiteRT for faster, smaller, more capable apps](https://developers.googleblog.com/upgrading-from-tensorflow-lite-to-litert-for-faster-smaller-more-capable-apps/)
- [Thinking Less, Answering Faster: RL Fine-Tuning Gemma 4 for BigQuery Conversational Analytics with Tunix on TPUs](https://developers.googleblog.com/thinking-less-answering-faster-rl-fine-tuning-gemma-4-for-bigquery-conversational-analytics-with-tunix-on-tpus/)
- [Self evolving AI in practice: Six emerging enterprise patterns](https://developers.googleblog.com/self-evolving-ai-in-practice-six-emerging-enterprise-patterns/)
- [Go agentic across robotics domains with Gemini Helium and Google Antigravity](https://developers.googleblog.com/go-agentic-across-robotics-domains-with-gemini-helium-and-google-antigravity/)
- [Beyond the chat window: Calling Gemini Enterprise agents with A2A](https://developers.googleblog.com/beyond-the-chat-window-calling-gemini-enterprise-agents-with-a2a/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-20 10:05:53`

#### Indices
- S&P 500: 7,301.33 ▲4.69%
- 台股加權: 38,437.38 ▲0.44%
- 日經 225: 60,482.35 ▲1.20%

### 🏠 台灣房市
> `2026-12-20 10:06:21`

#### AI 分析
**1. 整體趨勢（2026年底）**
- 房市呈「量縮價穩、高總價撐盤」格局：實價登錄115S3仍見多筆總價5,700萬～2.96億成交，單價普遍站上27～45萬/㎡（約9～15萬/坪），蛋黃區高總價產品買氣未斷。
- 供給端以「低總價小宅、捷運/商圈機能宅」去化較快；毛胚、大坪數與非核心區透天則靠議價與特殊需求（員工宿舍、辦公）支撐。
- 租賃市場活躍，可租補、獨立洗衣機、採光套房與樓中樓等物件掛牌密集，反映自住轉租、退休與竹科外溢需求。

**2. 值得注意地區/物件**
- **台北士林天母靜巷**：70坪樓中樓、5房4衛，屬高總價自住/換屋型，稀有性高但流動性慢。
- **高雄左營榮總商圈**：高樓層二房+平移車位，屬「低總價+機能+車位」抗跌組合，自住投資雙效。
- **新北土城裕生路、桃園藝文總圖首排**：低樓層與首排帝王視野3+1房雙車，前者投資自住、後者換屋毛胚，議價空間可談。
- **新竹（竹東星都匯、寶山有謙透天）**：竹科外溢效應明顯，全新大三房與可停4車透天，租賃/員工宿舍需求強。
- **基隆仁愛區**：可租補、退休友善物件，屬低總價租金報酬型。

**3. 建議**
- **自住**：優先鎖定「捷運/商圈+車位+低總價二至三房」，土城、左營榮總、竹東星都匯類型；天母樓中樓適合長期持有、不急售者，務必議價並確認稅補籍條件。
- **投資**：聚焦可租補、獨立洗衣機、採光套房與竹科周邊透天（宿舍/辦公），租金報酬較穩；高總價毛胚（桃園藝文）僅適合資金充裕、能承受長去化期者。
- **風險控管**：高總價物件單價已高，留意利率與貸款成數；非核心區透天、毛胚須預留裝修與空置成本，實價登錄比價後再出價。

#### 591 最新
- [台北市士林區中山北路七段191巷天母靜巷70坪樓中樓|5房4衛6陽台|可稅補籍](https://rent.591.com.tw/rent-detail-22534544.html)
- [高雄市左營區大中二路榮總商圈/高樓層時尚二房+平移車位](https://sale.591.com.tw/sale-detail-21458116.html)
- [基隆市仁愛區成功一路113巷仁愛區成功市場邊可租補退休朋友或有年紀都歡迎](https://rent.591.com.tw/rent-detail-22545899.html)
- [新竹市北區中正路452巷地下室機車停放有陽台獨立洗衣機採光套房](https://rent.591.com.tw/rent-detail-22545898.html)
- [新北市土城區裕生路52巷舒適低樓層🔆投資自住雙效併進歡迎鑑賞談價🌞住商芸蓁姐](https://sale.591.com.tw/sale-detail-21458115.html)
- [桃園市桃園區同安街獨賣🌤️懷恩❤️藝文總圖首排帝王視野3+1房雙車毛胚好規劃](https://sale.591.com.tw/sale-detail-21458114.html)
- [新竹縣寶山鄉有謙路9巷有謙邊間透天｜可停4車｜近竹科台積電｜員工宿舍／辦公首選](https://rent.591.com.tw/rent-detail-20144666.html)
- [新竹縣竹東鎮旭光一路星都匯D區｜全新高樓邊間大三房質感裝潢｜家電齊全](https://rent.591.com.tw/rent-detail-22528641.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-20 10:06:07`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 141.22 ▲2.50% |
| Market Cap | $3.39T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.77 |
| Beta | 2.32 |
| 52-Week | 118.25 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Trump admin’s clumsy Nvidia moves are more crony than capitalism — and have crippled its stock price](https://finance.yahoo.com/markets/stocks/articles/trump-admin-clumsy-nvidia-moves-013917704.html) — NY Post
- [QQQ Is the Growth Fund Everyone Knows. Fidelity’s Blue Chip Growth ETF Has Averaged About 17.4% a Year Since 2020](https://finance.yahoo.com/markets/stocks/articles/qqq-growth-fund-everyone-knows-003349615.html) — 24/7 Wall St.
- [Tech’s perfect storm isn’t over: Why Yorkville is still betting on AI](https://finance.yahoo.com/technology/ai/articles/tech-perfect-storm-isn-t-002500736.html) — Investing.com

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 512.84 ▲1.12% |
| Market Cap | $841.10B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 12.27 |
| Beta | 2.57 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [The Top Stocks to Double Up on for 2027](https://finance.yahoo.com/markets/stocks/articles/top-stocks-double-2027-161001648.html) — Motley Fool
- [Breakfast News: Two Fools Duel Over AMD](https://finance.yahoo.com/markets/stocks/articles/breakfast-news-two-fools-duel-125002547.html) — Motley Fool
- [Taiwan to investigate U.S.-blacklisted firms over alleged AI chip smuggling](https://finance.yahoo.com/technology/ai/articles/taiwan-investigate-u-blacklisted-firms-112933298.html) — Investing.com

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 452.15 ▲2.95% |
| Market Cap | $3.36T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.14 |
| Beta | 1.06 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [IREN Is Down 80% From Its June High. What Will It Take to Get Back to $70?](https://finance.yahoo.com/markets/stocks/articles/iren-down-80-june-high-233618682.html) — TIKR
- [Satya Nadella Sold Half His Microsoft Stock for $285 Million in 2021, Weeks Before Washington’s 7% Capital Gains Tax. A 66-Year-Old With 2,500 Shares Can Sell Half and Owe the State $0](https://finance.yahoo.com/markets/stocks/articles/satya-nadella-sold-half-microsoft-201700353.html) — 24/7 Wall St.
- [Banks Face “a Massive Capex Cycle” for a Post-Quantum World, per Josh Brown. That’s Bad News for JPMorgan](https://finance.yahoo.com/markets/stocks/articles/banks-face-massive-capex-cycle-192109581.html) — TIKR

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 282.49 ▲0.92% |
| Market Cap | $3.43T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.11 |
| Beta | 1.20 |
| 52-Week | 259.00 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Cramer’s OpenAI warning sends a signal to Oracle stock investors](https://finance.yahoo.com/technology/ai/articles/cramer-openai-warning-sends-signal-230700805.html) — TheStreet
- [Bill Ackman Owns 30 Million Uber Shares. Jim Cramer Says Avoid the Stock as Waymo and Tesla Robotaxis Close In](https://finance.yahoo.com/markets/stocks/articles/bill-ackman-owns-30-million-200725315.html) — 24/7 Wall St.
- [Berkshire Hathaway Owns $700 Million of SpaceX -- but It's Not What You Think](https://finance.yahoo.com/markets/stocks/articles/berkshire-hathaway-owns-700-million-173501520.html) — Motley Fool

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 264.38 ▲1.91% |
| Market Cap | $2.86T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.65 |
| Beta | 1.46 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [Amazon Could Be the Catalyst Vistra Stock Needs](https://finance.yahoo.com/energy/articles/amazon-could-catalyst-vistra-stock-011626358.html) — 24/7 Wall St.
- [Amazon loses NYC delivery fight, warns of potential $5 fee](https://finance.yahoo.com/economy/policy/articles/amazon-loses-nyc-delivery-fight-003700507.html) — TheStreet
- [Week in review: Lutnick testifies, NYC takes on Amazon and fresh economic data](https://finance.yahoo.com/economy/policy/articles/week-review-lutnick-testifies-nyc-213530985.html) — Fox Business

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 712.46 ▲1.23% |
| Market Cap | $1.82T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 6.68 |
| Beta | 1.26 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Tech Billionaire Marc Andreessen’s Firm Has 92% of Its $19.89 Billion Stock Portfolio in Just One Stock](https://finance.yahoo.com/markets/stocks/articles/tech-billionaire-marc-andreessen-firm-210350416.html) — 24/7 Wall St.
- [Cathie Wood Keeps Selling Nvidia, Ark Also Cuts Meta, Palantir, Amazon Stakes](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-keeps-selling-nvidia-190007139.html) — Benzinga
- [500 Million Reasons to Buy Meta Platforms Stock Today](https://finance.yahoo.com/markets/stocks/articles/500-million-reasons-buy-meta-183004603.html) — Barchart

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 391.05 ▲8.42% |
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
- [A $2.8 Billion Fund Bought These 3 Stocks Last Quarter](https://finance.yahoo.com/markets/stocks/articles/2-8-billion-fund-bought-132246868.html) — TIKR
- [MarketBeat Week In Review - 12/14 - 12/18](https://finance.yahoo.com/markets/stocks/articles/marketbeat-week-review-12-14-120000017.html) — MarketBeat
- [Broadcom Is Down 28% From Its High. Is It a Buy for 2027?](https://finance.yahoo.com/markets/stocks/articles/broadcom-down-28-high-buy-113502106.html) — Motley Fool

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 195.25 ▲14.32% |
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
- [Arm Soars 24% in a Week on Anthropic’s Robotics Tie-Up and a Chip Rebound. Time to Buy?](https://finance.yahoo.com/markets/stocks/articles/arm-soars-24-week-anthropic-160809753.html) — TIKR
- [People Are “a Little Sleeping” on Amazon’s Chips, per Jeff Bezos. Jim Cramer Says Amazon Is Due for a Breakout](https://finance.yahoo.com/markets/stocks/articles/people-little-sleeping-amazon-chips-081437146.html) — TIKR
- [Arm Holdings Stocks Slip 2.29% as the AI Chip Rally Cools](https://finance.yahoo.com/technology/ai/articles/arm-holdings-stocks-slip-2-181149596.html) — GuruFocus.com

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 204.26 ▲4.86% |
| Market Cap | $471.17B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 43.76 |
| Beta | 1.64 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Palantir's Stock Is Back Where It Started 2026. Its Business Isn't.](https://finance.yahoo.com/markets/stocks/articles/palantirs-stock-back-where-started-232402715.html) — Motley Fool
- [Cathie Wood Keeps Selling Nvidia, Ark Also Cuts Meta, Palantir, Amazon Stakes](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-keeps-selling-nvidia-190007139.html) — Benzinga
- [The Pentagon Reportedly Wants a $50 Billion Compute Infusion. Amazon, Microsoft and Oracle Are First in Line](https://finance.yahoo.com/technology/ai/articles/pentagon-reportedly-wants-50-billion-150628053.html) — TIKR

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 26.06 ▲13.11% |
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
- [Chips Reached Megaspeed via a Packager “Like Dell or Super Micro,” Says Trump’s Commerce Chief. Super Micro Holders Should Worry](https://finance.yahoo.com/markets/stocks/articles/chips-reached-megaspeed-via-packager-210635837.html) — TIKR
- [Credo Falls 5%, Applied Optoelectronics Down 6% as Micron’s $68 Billion Outlook Cools AI Chip Rally](https://finance.yahoo.com/markets/stocks/articles/credo-falls-5-applied-optoelectronics-165836323.html) — TIKR
- [Can Super Micro Computer Stock Hit $38?](https://finance.yahoo.com/markets/stocks/articles/super-micro-computer-stock-hit-152827388.html) — Trefis

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 393.33 ▲4.60% |
| Market Cap | $1.55T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 14.27 |
| Beta | 1.71 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Micron Says One Humanoid Could Need Over 100GB of DRAM. Robot Fleets Would Compete With AI Servers for Its Wafers](https://finance.yahoo.com/technology/ai/articles/micron-says-one-humanoid-could-000622173.html) — TIKR
- [Bought Tesla Stock for the SpaceX Merger? Here Are Your 3 Options Now.](https://finance.yahoo.com/markets/stocks/articles/bought-tesla-stock-spacex-merger-233501148.html) — Motley Fool
- [Tesla (TSLA) Stock Looks Fully Priced Despite Big Sales Ambitions](https://finance.yahoo.com/markets/stocks/articles/tesla-tsla-stock-looks-fully-230708888.html) — Simply Wall St.

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 670.70 ▲4.82% |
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
- [This Alternative S&P 500 Index Fund Is Outperforming SPY This Year and Is Worth a Look](https://finance.yahoo.com/markets/stocks/articles/alternative-p-500-index-fund-162002530.html) — Motley Fool
- [The S&P 500 Is 43 Points From Ending a 3-Month Losing Streak](https://finance.yahoo.com/markets/stocks/articles/p-500-43-points-ending-121751504.html) — 24/7 Wall St.
- [VTV Is on Pace for One of Its Best Years Ever](https://finance.yahoo.com/markets/stocks/articles/vtv-pace-one-best-years-045010089.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-20 10:06:23`

- [Romania accuses Russia of attacking three cargo ships in Nato country's waters](https://www.bbc.co.uk/news/articles/ck1wrwzzd1vxo?at_medium=RSS&at_campaign=rss)
- [Top Democrat 'outraged' by US plan to ship $6bn in arms to Israel](https://www.bbc.co.uk/news/articles/cqy7r713k6m4o?at_medium=RSS&at_campaign=rss)
- [Ukraine says it has identified suspect in Kyiv car bomb that killed senior general](https://www.bbc.co.uk/news/articles/cm62p2r1109wo?at_medium=RSS&at_campaign=rss)
- [Anglo American copper mine in Chile ordered to suspend operations after spill](https://www.bbc.co.uk/news/articles/cm8686eyen6vo?at_medium=RSS&at_campaign=rss)
- [US says thousands of Somali refugees could be deported](https://www.bbc.co.uk/news/articles/c60qjqldx1kxo?at_medium=RSS&at_campaign=rss)
- [Fiji extends state of disaster as El Niño fuels severe drought](https://www.bbc.co.uk/news/articles/cknv4v5pg1leo?at_medium=RSS&at_campaign=rss)
- [Dune distributor apologises for costume designer's comments after China premiere cancelled](https://www.bbc.co.uk/news/articles/c6y80857zv9no?at_medium=RSS&at_campaign=rss)
- [First Lady Melania Trump calls Republican's Epstein allegations 'lies'](https://www.bbc.co.uk/news/articles/c6wy4y2m19vdo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-20 10:06:33`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2026-12-20）

## 【購買優惠】

#### 各通路特性與建議
| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、急用 | 常有「24h到貨」+ 信用卡回饋；比價後再下單 |
| **momo** | 促銷組合、配件 | 雙12後仍有「年終清倉」，注意是否為平輸 |
| **光華商場（台北）** | 議價、試機、二手鏡 | 現金價可談；當場驗貨、確認保固卡與發票 |
| **日本代購（Bic Camera/Yodobashi）** | 價差大的鏡頭、機身 | 匯率+運費+關稅算總價；**無台灣保固**，維修麻煩 |
| **二手（DCView、蝦皮、FB社團）** | 高階鏡頭、停產機 | 面交驗快門數、入塵、霉斑；要求原盒保卡 |

#### 12月季節性優惠重點
- **年終清倉（12/25–12/31）**：店家衝年度業績，議價空間最大，尤其光華實體店。
- **聖誕檔期（12/20–12/25）**：電商滿額折、刷卡回饋疊加，適合買配件（記憶卡、腳架、濾鏡）。
- **尾牙/年前換機潮**：1月前舊機型降價，**上一代機身**是撿便宜時機。
- **提醒**：12月底下單注意物流塞車；公司貨確認「台灣代理商保固卡」；代購算清關稅（相機鏡頭約 5–10%）。

**今日可做**：把想買的 2–3 個品項丟進 PChome/momo 比價，截圖光華現金價去談。

---

## 【今日攝影技巧】

#### 技巧：逆光「輪廓光 + 補光」人像
冬季午後 3–4 點低角度

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-20 10:06:37`

#### AI Tips
# 台灣潛水裝備購買 & 12月實用建議（2026-12-20）

## 【購買優惠】

**實體店（可試穿、議價空間較大）**
- **台北**：潛水貨倉（松山）、海人潛水、Blue Ocean；**台中**：潛水人、海洋潛水；**高雄**：潛水家、大洋潛水。12月是淡季，店家衝年終，**整套購買（BCD+調節器+電腦錶）通常可談到8–85折**，並要求含首次免費保養。
- **線上**：PChome/蝦皮潛水專賣店（比價快，但注意是否為公司貨、有無保固）；日本樂天/Amazon JP 買調節器、電腦錶常比台灣便宜15–25%，但**保固多在台灣無效**，維修要寄回日本。
- **Facebook 社團**：搜「台灣潛水二手交流」「潛水裝備買賣」——12月不少人出清換新，**二手BCD、蛙鞋、防寒衣**議價空間大；面交時務必檢查：防寒衣接縫、BCD充排氣閥、調節器一級頭是否有鹽結晶。

**12月季節提示**
- 台灣東北季風強，**墾丁、小琉球、綠島**仍是主力潛點；北部（東北角）12月風浪大、能見度差，多數店轉做**裝備保養與課程**，此時送保養常免工資或打折。
- 年底**週年慶尾聲＋聖誕/跨年促銷**：留意店家「年終出清」與「預購2027新款」折扣；電腦錶、潛水燈這

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-20 10:06:30`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Dec 20, 2026

**Japan (Tokyo/Osaka/Sapporo)**
Peak season (year-end holidays + ski season for Sapporo); fares spike Dec 20–Jan 3. Book 6–10 weeks ahead for shoulder dates, or grab last-minute seats ~2 weeks out on Peach/Scoot/Thai AirAsia X for Tokyo/Osaka (~NT$6–9k round trip). Sapporo: fly Peach or Scoot via Tokyo/Seoul; direct EVA/China Airlines runs NT$15–20k+ in peak — watch EVA's "Early Bird" promos in October.

**Thailand (Bangkok/Chiang Mai)**
Peak (cool season, Dec–Feb); Chiang Mai especially tight around New Year. Book 8–12 weeks out; budget carriers (Tigerair Taiwan, Thai Lion Air, VietJet via Hanoi) hit NT$5–8k round trip to BKK. Chiang Mai: no direct LCC — connect via BKK on AirAsia or fly China Airlines direct (~NT$11–14k); watch VietJet's "12.12" and Tet-adjacent sales.

**Europe (any major city)**
Off-peak for flights (winter lull after Christmas), though Dec 20–24 departures are still pricey. Book 10–16 weeks ahead for best fares; China Airlines/EVA direct to Amsterdam/Frankfurt/Vienna run NT$28–38k, but Turkish Airlines via Istanbul or Emirates via Dubai often undercut to NT$22–28k. Watch China Airlines' "Winter Sale" (usually late Nov) and KLM/AF Taiwan-origin promos.

**USA (West/East Coast)**
Peak (Christmas/New Year return traffic); Dec 20 departures are near-peak — consider Dec 24–25 or Jan 5+ for 20–30% savings. Book 12–16 weeks ahead; EVA/China Airlines direct to LAX/SFO/SEA/JFK run NT$35–50k, but Korean Air via Seoul or JAL via Tokyo often hit NT$28–35k. Watch EVA's "Hello Kitty" fare sales and Delta/United Taiwan-origin promos in September–October.

**Egypt (Cairo)**
Shoulder/peak mix — winter is high season for tourism but flight demand from Taiwan is moderate. Book 10–14 weeks ahead; no direct flights — best value is Emirates via Dubai (~NT$32–40k) or Turkish Airlines via Istanbul (~NT$28–35k); Qatar Airways via Doha is the comfort pick. Watch Emirates' "Early Bird" and Qatar's frequent Taiwan-origin sales (usually NT$26–30k).

**Australia (Sydney/Melbourne)**
Peak (summer holidays + Christmas); Dec 20–Jan 5 is the most expensive window — shift to mid-January for 25–35% savings. Book 12–16 weeks ahead; China Airlines direct to SYD/MEL (~NT$28–38k) vs. Vietnam Airlines via Ho Chi Minh or Scoot via Singapore (~NT$18–25k). Watch China Airlines' "Southern Hemisphere" promos and Scoot's monthly Tuesday sales.

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-20 10:06:38`

#### 📚 Today's Concept: 52-Week High/Low and Moving Averages

What it is: The 52-week high/low is the highest and lowest price a stock traded at over the past year, while a moving average (MA) is the average closing price over a set window (e.g., 50-day or 200-day), recalculated daily like a rolling window function. The MA smooths out daily noise so you see the underlying trend.

Why it matters: Prices near 52-week highs often signal strong momentum (and near lows, persistent weakness), while price crossing above or below a key MA is a common trend-change signal traders use for entry and exit timing.

Example: Stock XYZ traded between $80 and $120 over the past year, currently at $118 — near its 52-week high. Its 50-day MA is $112 and 200-day MA is $105. Price above both MAs, with the 50-day above the 200-day ("golden cross"), suggests an uptrend. If price fell to $100, it would break below both MAs — a warning.

Rule of thumb: Treat the 200-day MA as the trend line — buying only when price is above it filters out downtrends, but remember a stock at its 52-week high can still be overvalued, so pair momentum with fundamentals.

### 🧩 LeetCode Blind 100
> `2026-12-20 10:06:40`

#### 🧩 Blind 100 — 252. Meeting Rooms [Intervals]
**連結:** https://leetcode.com/problems/meeting-rooms/
> 📅 **Today's Daily Challenge:** #2227 Sum of Subarray Ranges [Medium] — Tags: Array, Stack, Monotonic Stack — https://leetcode.com/problems/sum-of-subarray-ranges/

**Problem Type:** Intervals / Sorting

**Key Insight:** A person can attend all meetings iff no two consecutive meetings (after sorting by start time) overlap — i.e., `prev_end <= curr_start` for every adjacent pair.

**Approach:**
1. Sort intervals by start time.
2. Iterate through consecutive pairs; if `intervals[i][0] < intervals[i-1][1]`, return `False`.
3. Return `True`.

**Python3 Solution:**
```python
class Solution:
    def canAttendMeetings(self, intervals: List[List[int]]) -> bool:
        intervals.sort()
        for i in range(1, len(intervals)):
            if intervals[i][0] < intervals[i - 1][1]:
                return False
        return True
```

**Complexity:** Time O(n log n) | Space O(1) (in-place sort; O(n) if counting sort input)

**Blind 100 Note:** Canonical "sort-then-scan" interval problem — the foundation for the entire interval family. Represents the pattern: *sort by start, compare adjacent endpoints*. Practice next: **253 Meeting Rooms II** (heap), **56 Merge Intervals**, **435 Non-overlapping Intervals**, **57 Insert Interval**.

**Contest Tips:**
- `intervals.sort()` sorts by first element then second — no key needed.
- Edge cases: empty list → `True`; single meeting → `True`; touching intervals (`[0,5],[5,10]`) → `True` (use `<`, not `<=`).
- Common mistake: using `<=` instead of `<` — meetings ending exactly when another starts do NOT conflict.
- If asked for O(n) follow-up, mention bucket/coordinate sort when times are bounded.

### 📷 Learning — Photography
> `2026-12-20 10:06:46`

#### 📷 Today's Concept: Portrait — Posing Techniques for Flattering Angles

**What it is:** Posing techniques for flattering angles are deliberate choices of camera height, subject rotation, and head position that slim the body, define the jawline, and create pleasing proportions. Rather than "stand there and smile," you direct small adjustments that flatter every face and body type.

**Why it matters:** A few degrees of rotation or a slight chin adjustment can transform a stiff snapshot into a confident portrait — and it works on any subject, in any light, with any lens.

**How to apply it:**
1. **Rotate the body 30–45° from the camera** — never shoot square-on. This narrows shoulders and creates a slimming line.
2. **Raise the camera slightly above eye level** and tilt the chin down a touch; this defines the jaw and avoids nostril shots.
3. **Angle the face toward the light**, not away — turn the head independently of the body toward the key light.
4. **Extend the neck** by having the subject push their forehead slightly forward and down ("turtle" cue) — instantly sharpens the jawline.
5. **Give hands a job** — touch hair, collar, or pocket; idle hands read as tension.

**Sony A7C tip:** Use the flip-out screen at waist height for a subtle low angle, and enable **Eye AF (AF-C, Human)** so the tilted face stays locked sharp. A 50mm or 85mm lens flatters proportions best.

**Common mistake:** Shooting from the subject's eye level square-on, which flattens features and widens the face. Step back, rotate them, and raise the camera slightly instead.

### 📚 Learning — Tech
> `2026-12-20 10:06:42`

#### 📚 Today's Concept: Rate Limiting Algorithms (Token Bucket, Leaky Bucket)

**What it is:** Rate limiting algorithms control how many requests a system accepts per unit of time. Token Bucket refills tokens at a fixed rate and allows bursts up to bucket capacity; Leaky Bucket drains requests at a constant rate, smoothing traffic.

**When to use it:** Use Token Bucket when you want to allow short bursts (e.g., an API permitting 100 req/min but tolerating a 20-request spike). Use Leaky Bucket when downstream systems need steady, predictable load (e.g., forwarding to a legacy service that chokes on bursts).

**Example:**
```python
# Token Bucket
class TokenBucket:
    def __init__(self, rate, capacity):
        self.rate, self.capacity = rate, capacity
        self.tokens = capacity
        self.last = time.time()

    def allow(self):
        now = time.time()
        self.tokens = min(self.capacity,
                          self.tokens + (now - self.last) * self.rate)
        self.last = now
        if self.tokens >= 1:
            self.tokens -= 1
            return True
        return False
```

**Gotcha:** Token Bucket is often confused with Leaky Bucket as "the same thing reversed" — but they behave differently under burst: Token Bucket *permits* bursts (up to capacity), Leaky Bucket *queues/smooths* them. Also, in distributed systems, per-instance buckets don't enforce a global limit — you need shared state (Redis) or you'll multiply your effective rate by the number of nodes.

### 🎬 Learning — YouTube
> `2026-12-20 10:06:50`

#### 🎬 今日主題：Filmora — 音樂與音效庫：免版權素材直接使用
**類別：** Filmora

**是什麼：** Filmora 內建音樂與音效庫，提供免版權的配樂、音效可直接拖進時間軸使用，不需另外找素材或擔心版權問題。

**為什麼重要：** 對剛起步的你，省去找音樂的時間與版權風險，讓攝影 Vlog、旅遊影片能快速加上氛圍感，專心在畫面與剪輯節奏上。

**怎麼做：**
1. 開啟 Filmora，點「音訊」→「音樂」或「音效」分頁。
2. 用關鍵字（如 travel、cinematic、camera）搜尋，試聽後按「+」加入時間軸。
3. 依影片情緒分段選曲：開場用輕快、轉場用音效（whoosh、click）點綴。
4. 用「自動音量」或手動調低背景音樂至 -15～-20dB，避免蓋過人聲。
5. 匯出前確認授權標示，部分素材需標註來源。

**新手常犯的錯：** 音樂太大聲蓋掉旁白。避免方式：先剪好口白，再配樂，並用耳機確認人聲清晰。

**延伸 idea：** 拍一支「用 A7C 拍一整天」的攝影 Vlog，全程用 Filmora 音效庫搭配環境音與轉場音效，展示免版權素材如何撐起影片氛圍。
