---
date: 2026-11-30
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-11-30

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

- **台股暴漲 +4.34% 至 41,014 點**，遠超全球市場，科技/半導體買盤集中；同時美股 S&P 500 +1.34%、日經 +1.90%，全球 risk-on 氛圍明確。你的 watchlist 全綠，ARM +6.20%、PLTR +5.24%、TSLA +5.22% 領漲。
- **SpaceX 與 Tesla 傳出接近全股票合併**，分析師推測 Tesla 股東可能獲得約 30% 溢價 — 這是今日最大的企業動態，值得追蹤後續 ([WSJ via Yahoo](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-near-stock-merger-033230313.html))。
- **Google Gemini API 推出 Tool Retrieval**：agent 可存取數百個工具同時降低 token 用量，對生產環境 agent 成本控制直接有幫助 ([link](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-tool-retrieval/))。另有 **Semantic Governance Policies** 用自然語言約束驗證每次 tool call，防間接 prompt injection ([link](https://developers.googleblog.com/did-the-user-ask-for-this-securing-ai-agents-against-intent-hijacking-with-semantic-governance-policies/))。
- **黑色星期五（11/27 前後）將至**：Cressi/Mares/Scubapro 官網調節器、電腦錶 20–30% off 可寄台灣；相機通路 momo/PChome 還有一波 3C 折扣，現在是撿前一代旗艦機身的好時機。
- **Anthropic 密碼分析突破傳聞**在社群瘋傳 — 值得留意技術 write-up，但在細節公開前保持懷疑 ([link](https://twitter.com/AndrewCurran_/status/2127127873802911864))。

---

- 💻 **Tech**: Gemini Tool Retrieval + Semantic Governance 上線；AI 文字生成 7.5x 加速研究；failover 實測與可驗證語言設計好文。
- 🤖 **AI 公司動態**: SpaceX/Tesla 合併傳聞主導版面；OpenAI、Anthropic 今日無產品更新。
- 🔵 **Google**: 五項 agent 相關更新（tool retrieval、managed ingestion、語意治理、跨雲異常偵測、Humanity's First Exam benchmark）。
- 📈 **Markets**: 台股 +4.34% 領漲全球，美日同步走高，全面 risk-on。
- 🏠 **台灣房市**: 高總價緩成交、租賃熱絡雙軌格局；自住鎖定捷運沿線中小坪數，投資避開偏遠高總價產品。
- 📊 **Watchlist**: 全員收紅，ARM/PLTR/TSLA/SMCI 領漲；估值欄位全 N/A，純動能盤。
- 🌍 **World News**: 西班牙大選 Vox 可能入閣、金正恩訪中、Duterte ICC 受審、克里特島移民潮、瑞士放寬軍售。
- 📷 **Camera Deals**: 黑五 + 年底換機潮，前一代旗艦降價；今日技巧：白平衡偏移救陰天膚色。
- 🤿 **Dive Gear Deals**: 淡季議價空間大，整套可談 8–8.5 折；黑五國際品牌官網最殺。
- ✈️ **Flight Tips**: 日本/歐洲/澳洲現在是 off-peak 好價窗口；泰國、埃及為旺季需提早 6–16 週訂。
- 📚 **Finance**: VIX 概念 — 低於 15 買保護、高於 30 別追買 put。
- 🧩 **LeetCode**: Blind 100 #3 滑動視窗（dict 跳躍優化 O(n)）；今日挑戰 #1459 Apply Discount。
- 📷 **Photography**: 風景焦點堆疊 — f/8 + 三腳架 + 手動對焦分段拍，A7C 開 peaking 輔助。
- 📚 **Tech Learning**: Token Bucket vs Leaky Bucket — 前者允許突發、後者平滑流量；注意固定視窗計數器的邊界突發問題。
- 🎬 **

---

## 💻 Tech

### 💻 Tech & AI
> `2026-11-30 12:23:28`

#### Hacker News
- [Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate) ⭐217
- [Anthropic has made a major breakthrough in theoretical cryptanalysis](https://twitter.com/AndrewCurran_/status/2127127873802911864) ⭐310
- [If you want failover to work well, use it often](https://bencane.com/posts/2026-11-25-failover-often/) ⭐334
- [Researchers make AI text generation up to 7.5x faster without changing output](https://arxiv.org/abs/2611.33896) ⭐53
- [Why I can't sell you a €1 email inbox](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐722
- [New York Ban AI Chatbot Toys for 5 Years](https://www.governor.ny.gov/news/consumers-begin-their-holiday-shopping-season-governor-hochul-signs-five-year-ban-ai-chatbot) ⭐42
- [Google Antigravity ACP using "custom-agent" consumes 4x quota per token](https://github.com/google-antigravity/antigravity-cli/issues/1890) ⭐619
- [Study explains why radiation-triggered failures occur in electronics](https://news.ncsu.edu/2026/11/why-single-event-burnout-happens/) ⭐59
- [Get a Cable Modem Go to Jail (1999)](http://telecom.csail.mit.edu/judy-sammel.html) ⭐204
- [So you want to build a mainstream formally verifiable language](https://danilafe.com/blog/verifiable_language/) ⭐104

#### HuggingFace
- [EponaX: Recipes for Training and Deploying World-Action Models in the Real World](https://huggingface.co/papers/2611.35081)
- [You CAN Teach an Old Model New Tricks: Domain Adaptation via Complementary Subspace Expansion](https://huggingface.co/papers/2611.35672)
- [LEAP: Lean as Policy for Verifiable Robot Control](https://huggingface.co/papers/2611.36564)
- [WISER-RL: A Wake-Sleep Learning Mechanism for Robot Reinforcement Learning from One Demonstration](https://huggingface.co/papers/2611.34043)
- [MaLiang: Painting Playable Game Worlds from Numbers](https://huggingface.co/papers/2611.35782)
- [Same Seed, Different Picture? Deciding Early at Low Resolution for Seed-Faithful Few-Step Flow Sampling](https://huggingface.co/papers/2611.30728)

#### ArXiv
- [Codec training with implicit bandwidth extension for high fidelity speech synthesis](http://arxiv.org/abs/2611.36094v1)
- [TAPD: TTS-Guided Acoustic Policy Distillation for Paralinguistic Generation in Speech Language Models](http://arxiv.org/abs/2611.36091v1)
- [Latent Class Concept Bottleneck Models](http://arxiv.org/abs/2611.36090v1)
- [The Target Betrays the Trigger: Defending Multivariate Time-Series Forecasters Against Backdoor Attacks](http://arxiv.org/abs/2611.36079v1)
- [From Source Bias to Target Evidence: Progressive Context Refinement for Vision-Language Models](http://arxiv.org/abs/2611.36077v1)
- [RULix: A Synthetically Pretrained Foundation Model for Remaining Useful Life Prediction](http://arxiv.org/abs/2611.36076v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-11-30 12:23:34`

#### Tesla
- [Dow Jones Futures Rise After Big Market Rally. SpaceX-Tesla Merger Seen Close.](https://finance.yahoo.com/m/5b917298-e5b5-3d87-b1fa-f7cad345af64/dow-jones-futures-rise-after.html)
- [Samsung takes on Tesla over a 2-hour daily household problem](https://finance.yahoo.com/technology/ai/articles/samsung-takes-tesla-over-2-034700258.html)
- [SpaceX and Tesla near all-stock merger deal, WSJ reports](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-near-stock-merger-033230313.html)
- [If SpaceX Buys Tesla at a 30% Premium, a $10,000 Tesla Stake Would Turn Into This Many SpaceX Shares](https://finance.yahoo.com/markets/stocks/articles/spacex-buys-tesla-30-premium-022502130.html)

### 🔵 Google 動態
> `2026-11-30 12:23:31`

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
> `2026-11-30 12:23:36`

#### Indices
- S&P 500: 7,297.49 ▲1.34%
- 台股加權: 41,014.44 ▲4.34%
- 日經 225: 59,824.93 ▲1.90%

### 🏠 台灣房市
> `2026-11-30 12:24:06`

#### AI 分析
## 台灣房市速報（2026-11-30）

**1. 整體趨勢**
高總價住宅大樓（11層以上）仍有穩定成交，實價登錄顯示單價落在27–46萬/㎡區間，蛋黃區高總價產品去化正常，但掛牌市場以租賃與低總價公寓為主，顯示買方觀望、租屋需求強勁，市場呈「高總價緩成交、租賃熱絡」的雙軌格局。

**2. 值得注意的地區／物件**
- **台北市蛋黃區小坪數店面／工作室**（大安區仁愛路三、四段、松山南京東路五段）：捷運沿線、可隔間、裝修佳，適合美業、工作室等微型商用，租金收益穩定。
- **高雄左營舊市區公寓**（左營大路）：稀有2樓三房、陽台進出，總價門檻低，屬自住型剛需產品。
- **台中七期外圍（市政南一路）**：全配租補物件，反映西屯租賃市場活躍，適合收租型投資人關注。

**3. 對自住者建議**
優先鎖定捷運沿線、屋齡較新或已裝修的中小坪數產品（如左營公寓、中和套房型），避開高總價大坪數，利用當前買方市場議價空間，並確認貸款成數與利率條件。

**4. 對投資者建議**
- **收租型**：台北蛋黃區小坪數店辦／工作室（仁愛路、南京東路）租金投報相對穩定，但須注意商用稅費與空置風險。
- **增值型**：高總價大樓單價已高（部分達45萬/㎡），短線追高風險大，建議聚焦捷運新興站點周邊中古屋，等待補漲。
- **避免**：偏遠、大坪數、無捷運支撐的高總價產品，流動性差。

**5. 風險提醒**
實價登錄高總價樣本集中在特定行政區，勿以個案推估全市；租賃掛牌量大增可能壓縮租金成長，投資前應實地查核區域空置率與租金行情。

#### 591 最新
- [台北市信義區吳興街世貿❣️可租補稅可寵🌟獨洗採光通風🌟傢俱齊全機能佳](https://rent.591.com.tw/rent-detail-22428441.html)
- [高雄市左營區左營大路6巷(稀有)公寓2樓｜左營大路陽台進出三房](https://sale.591.com.tw/sale-detail-21342417.html)
- [台中市西屯區市政南一路【文華匯】市政河南黎明惠文大墩向上可租補全配](https://rent.591.com.tw/rent-detail-22428440.html)
- [台北市大安區仁愛路三段5巷近捷運裝修新高cp值現有4隔間美甲/美業工作室佳](https://rent.591.com.tw/rent-detail-22400809.html)
- [台北市大安區仁愛路四段A12租忠孝敦化站大坪數店辦適百業](https://rent.591.com.tw/rent-detail-19012315.html)
- [新北市中和區中和路大套房-機能極好、乾淨、通風、明亮。](https://rent.591.com.tw/rent-detail-22428439.html)
- [台北市松山區南京東路五段出站就到好停車裝修佳/現有二隔間採光佳](https://rent.591.com.tw/rent-detail-22061089.html)
- [台北市中山區新生北路二段62巷品中山地下平面大車位](https://rent.591.com.tw/rent-detail-22428420.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-11-30 12:23:49`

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
- [Dow Jones Futures Rise After Big Market Rally. SpaceX-Tesla Merger Seen Close.](https://finance.yahoo.com/m/5b917298-e5b5-3d87-b1fa-f7cad345af64/dow-jones-futures-rise-after.html) — Investor's Business Daily
- [Here's Why the AI Stock Meltdown Has Created a Generational Buying Opportunity](https://finance.yahoo.com/markets/stocks/articles/heres-why-ai-stock-meltdown-035002443.html) — Motley Fool
- [If You Invested $1,000 in Anthropic at Its IPO Price, Here's What You'd Have Today](https://finance.yahoo.com/markets/stocks/articles/invested-1-000-anthropic-ipo-032002500.html) — Motley Fool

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
- [Why Retail Investors Are Watching AI Infrastructure Stocks For The Inference Shift](https://finance.yahoo.com/technology/ai/articles/why-retail-investors-watching-ai-010749325.html) — Simply Wall St.
- [Microsoft CEO Satya Nadella Says Jensen Huang Is a Unique Talent, but Founders Are ‘Not Gods’](https://finance.yahoo.com/technology/articles/microsoft-ceo-satya-nadella-says-165736941.html) — 24/7 Wall St.
- [Not Nvidia. Not AMD. This Is the Artificial Intelligence (AI) Chip Stock I'd Buy Before 2027.](https://finance.yahoo.com/technology/ai/articles/not-nvidia-not-amd-artificial-143202483.html) — Motley Fool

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
- [Bill Gates Parted With Most of His Microsoft Shares. Steve Ballmer Kept Most of His Through a 33% Fall, and They Now Pay Him About $3 Million a Day](https://finance.yahoo.com/markets/stocks/articles/bill-gates-parted-most-microsoft-024700919.html) — 24/7 Wall St.
- [Operational Risk to Australian Financial System Rising, RBA Says](https://finance.yahoo.com/economy/policy/articles/operational-risk-australian-financial-system-022000595.html) — Bloomberg
- [Microsoft (MSFT) is Officially the #3 Stock Among Hedge Funds](https://finance.yahoo.com/markets/stocks/articles/microsoft-msft-officially-3-stock-233903756.html) — Insider Monkey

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
- [Amazon Prepares To Sell Its AI Chips To External Customers – Here’s How Trainium Stacks Up Against Google TPUs And Nvidia Vera Rubins](https://finance.yahoo.com/technology/ai/articles/amazon-prepares-sell-ai-chips-031419537.html) — Stocktwits
- [AI Stocks Look Cheap, But Skeptics Say It’s a Mirage](https://finance.yahoo.com/m/8aac3dec-f044-3183-a015-8aec6bcef896/ai-stocks-look-cheap%2C-but.html) — The Wall Street Journal
- [Gene Munster Says AI Stock Owners “Will Be More Than Rewarded a Year From Now”](https://finance.yahoo.com/markets/stocks/articles/gene-munster-says-ai-stock-221716489.html) — 24/7 Wall St.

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
- [Amazon Prepares To Sell Its AI Chips To External Customers – Here’s How Trainium Stacks Up Against Google TPUs And Nvidia Vera Rubins](https://finance.yahoo.com/technology/ai/articles/amazon-prepares-sell-ai-chips-031419537.html) — Stocktwits
- [Amazon vs. Walmart: Where Would You Invest $1,000 Today?](https://finance.yahoo.com/markets/stocks/articles/amazon-vs-walmart-where-invest-004223463.html) — Motley Fool
- [Walmart, Amazon, and Target set holiday returns policies](https://finance.yahoo.com/small-business/articles/walmart-amazon-target-set-holiday-001700583.html) — TheStreet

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
- [Meta Platforms (META) is Officially the #2 Stock Among Hedge Funds](https://finance.yahoo.com/markets/stocks/articles/meta-platforms-meta-officially-2-233200335.html) — Insider Monkey
- [Gene Munster Says AI Stock Owners “Will Be More Than Rewarded a Year From Now”](https://finance.yahoo.com/markets/stocks/articles/gene-munster-says-ai-stock-221716489.html) — 24/7 Wall St.
- [WhatsApp and Verizon team up to fix a costly travel headache](https://finance.yahoo.com/technology/articles/whatsapp-verizon-team-fix-costly-183300958.html) — TheStreet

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
- [Gene Munster Says AI Stock Owners “Will Be More Than Rewarded a Year From Now”](https://finance.yahoo.com/markets/stocks/articles/gene-munster-says-ai-stock-221716489.html) — 24/7 Wall St.
- [One Eli Lilly Drug Is “Outselling the Top AI Lab on the Planet.” And It Actually Makes Money](https://finance.yahoo.com/healthcare/articles/one-eli-lilly-drug-outselling-182015201.html) — TIKR
- [Alphabet Just Shared Bad News For Broadcom Investors. Here’s Why I’m Not Selling.](https://finance.yahoo.com/technology/ai/articles/alphabet-just-shared-bad-news-182002608.html) — Motley Fool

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
- [What Arm Holders Bought Into](https://finance.yahoo.com/markets/stocks/articles/arm-holders-bought-170701301.html) — Simply Wall St.
- [Arm Is Down 25% in a Month, but Rene Haas Calls $2 Billion in Chip Sales “Now Very Achievable”](https://finance.yahoo.com/markets/stocks/articles/arm-down-25-month-rene-164547447.html) — TIKR
- [NVIDIA Soars 20% in a Week on Jensen Huang’s Return: “I Can’t Wait to Get Back to Work”](https://finance.yahoo.com/markets/stocks/articles/nvidia-soars-20-week-jensen-204334734.html) — TIKR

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
- [Palantir's Sales Multiple Has Nearly Halved This Year. Revenue, Not the Stock, Did the Work.](https://finance.yahoo.com/markets/stocks/articles/palantirs-sales-multiple-nearly-halved-015502017.html) — Motley Fool
- [SPCX, AAPL, NVDA, VZ, PLTR: Why Retail Traders Couldn’t Take Their Eyes Off These Stocks Last Week](https://finance.yahoo.com/markets/stocks/articles/spcx-aapl-nvda-vz-pltr-014802717.html) — Stocktwits
- [Palantir Went From Defense Contractor to AI Powerhouse. Here’s What Early Investors Made](https://finance.yahoo.com/markets/stocks/articles/palantir-went-defense-contractor-ai-183252928.html) — 24/7 Wall St.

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
- [How New Tariffs Could Hit Arista, HPE, And Super Micro Stock](https://finance.yahoo.com/economy/policy/articles/tariffs-could-hit-arista-hpe-180722405.html) — Simply Wall St.
- [Nvidia faces a troubling new threat in four countries](https://finance.yahoo.com/technology/ai/articles/nvidia-faces-troubling-threat-four-010300902.html) — TheStreet
- [Dell Stock Shrugged Off the Nvidia Shipment Pause Reports and Jumped 6.7%](https://finance.yahoo.com/markets/stocks/articles/dell-stock-shrugged-off-nvidia-143200803.html) — 24/7 Wall St.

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
- [Dow Jones Futures Rise After Big Market Rally. SpaceX-Tesla Merger Seen Close.](https://finance.yahoo.com/m/5b917298-e5b5-3d87-b1fa-f7cad345af64/dow-jones-futures-rise-after.html) — Investor's Business Daily
- [Samsung takes on Tesla over a 2-hour daily household problem](https://finance.yahoo.com/technology/ai/articles/samsung-takes-tesla-over-2-034700258.html) — TheStreet
- [SpaceX and Tesla near all-stock merger deal, WSJ reports](https://finance.yahoo.com/markets/stocks/articles/spacex-tesla-near-stock-merger-033230313.html) — Investing.com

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
- [If the S&P 500 Sinks by 20%, I'm Not Selling Anything. Here's Why.](https://finance.yahoo.com/markets/stocks/articles/p-500-sinks-20-im-173502173.html) — Motley Fool
- [The S&P 500 Just Had Its First Correction Since 2025. History Says Don't Panic.](https://finance.yahoo.com/markets/stocks/articles/p-500-just-had-first-160901258.html) — Motley Fool
- [Warren Buffett Told His Trustee to Put 90% of His Wife’s Inheritance in One S&P 500 Fund and Named Vanguard. On $500,000, VOO Costs $150 a Year and SPY Costs $472.50](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-told-trustee-put-172321815.html) — 24/7 Wall St.

## 🌍 News

### 🌍 World News
> `2026-11-30 12:24:08`

- [Watch: Questions remain as People's Party claims victory in Spain's election](https://www.bbc.co.uk/news/videos/c65y190jx9gqo?at_medium=RSS&at_campaign=rss)
- [North Korean barbecue boom points to cash influx from war and cyber-crime](https://www.bbc.co.uk/news/articles/c64gn0lkvzq9o?at_medium=RSS&at_campaign=rss)
- [Kim Jong Un to visit China, says state media](https://www.bbc.co.uk/news/articles/c6zjrp3lk84zo?at_medium=RSS&at_campaign=rss)
- [What you need to know about Rodrigo Duterte’s historic ICC trial](https://www.bbc.co.uk/news/videos/ckz74pv3q38no?at_medium=RSS&at_campaign=rss)
- [About 2,000 migrants arrive in Crete by boat since Friday, Greek officials say](https://www.bbc.co.uk/news/articles/c60rk0kgxklzo?at_medium=RSS&at_campaign=rss)
- [Harry Styles fan injured after falling from balcony at concert](https://www.bbc.co.uk/news/articles/c6174pld80rko?at_medium=RSS&at_campaign=rss)
- [Israeli leadership rivals discuss differences but no more talks planned, reports say](https://www.bbc.co.uk/news/articles/c862pnqlx73wo?at_medium=RSS&at_campaign=rss)
- [Switzerland votes to ease strict arms export rules](https://www.bbc.co.uk/news/articles/cm93r0zgwnreo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-11-30 12:24:20`

#### AI Tips
# 📷 台灣攝影採購 & 今日技巧 (2026-11-30)

## 【購買優惠】

**通路選擇（依需求）**
- **PChome 24h**：公司貨、到貨快，適合急用；留意「儲值金」與信用卡回饋疊加。
- **momo**：常有大檔期折扣碼，3C 品類回饋高，適合比價後下單。
- **光華商場（台北）**：可現場試機、議價空間大，買水貨/公司貨要先問清楚保固。建議平日去，老闆較有空談。
- **日本代購**：日圓匯率仍是關鍵，機身/鏡頭價差可達 10–20%，但**無台灣保固**、維修要寄回，適合已熟悉系統的老手。
- **二手（DCView、旋轉拍賣、FB 社團）**：11 月底很多人換機釋出，議價空間大；面交務必測快門數、感光元件壞點、鏡頭霉斑。

**11 月檔期提醒**
- **雙 11 剛過**，但**黑色星期五（11/27 前後）** 與 **Cyber Monday** 仍有 3C 折扣，momo/PChome 會再衝一波。
- **年底換機潮**：新機上市後，上一代機身常降價，現在是撿「前一代旗艦」的好時機。
- 提醒：11 月接近**資訊月/週年慶尾聲**，實體店可問「展示機出清」。

---

## 【今日攝影技巧】

**技巧：陰天/室內用「白平衡偏移」救回冷調膚色**

台灣 11 月常陰雨，自動白平衡容易把膚色拍得偏冷、偏綠。與其拍 RAW 後製，不如**進相機選單把白平衡往 Amber（琥珀/暖）偏移 1–2 格、往 Magenta 偏移 1 格**，直出 JPG 膚色就自然很多。

**實作練習（10 分鐘）**
1. 找一面窗（陰天光），請家人或自拍站在窗邊

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-11-30 12:24:24`

#### AI Tips
# 台灣潛水裝備購買 & 11月實用指南

## 【購買優惠】

**實體店（依地區）**
- **台北**：潛水貨倉、海人潛水、BlueTrend 藍色趨勢（忠孝復興附近，試穿方便）
- **東北角/龍洞**：龍洞灣海洋公園周邊店家，可現場試裝備＋當天下水測試
- **墾丁**：台灣潛水、CTdiver 等，冬季淡季議價空間較大
- **台中/高雄**：海灣潛水、大洋潛水等區域老店

**線上 & 社團**
- **Facebook 社團**：「台灣潛水二手裝備交流」「潛水裝備買賣」— 11月淡季很多人出清夏季裝備，防寒衣、BCD 常有 5–7 折
- **蝦皮/露天**：比價用，但注意水貨保固問題（調節器尤其）
- **品牌官網**：Cressi、Mares、Scubapro 官網黑五（Black Friday，11/27 前後）常有 20–30% off，可寄台灣

**11月時機建議**
- **黑色星期五（11月底）**：國際品牌官網折扣最殺，調節器、電腦錶值得等
- **台灣百貨週年慶（10–11月）**：部分戶外/潛水櫃位有滿額贈，適合買配件
- **淡季議價**：東北角、墾丁店家 11 月客人少，買整套（BCD＋調節器＋防寒衣）可談到 8–85 折或送保養
- **注意**：11月東北季風起，東北角浪大，試裝備

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-11-30 12:24:15`

#### AI Flight Tips — November
# Flight Deals Guide — Departing Taiwan (TPE/TSA), Booking Late November 2026

**Japan (Tokyo/Osaka/Sapporo)**
- November is **shoulder/off-peak** (post-foliage lull before ski season) — good fares now. Book **4–8 weeks out** for Tokyo/Osaka; Sapporo ski-season fares need **8–12 weeks**.
- Cheapest: LCCs (Peach, Scoot, Tigerair Taiwan) from TPE; TSA–HND only via full-service (ANA/EVA/China Airlines) — compare both airports.
- Watch: Peach/Tigerair Taiwan "early bird" winter sales and EVA Air promo fares; avoid booking Sapporo for late Dec–Feb without 3-month lead.

**Thailand (Bangkok/Chiang Mai)**
- November is **peak** (cool season start, Loy Krathong) — book **6–10 weeks ahead**; Chiang Mai peaks harder than Bangkok.
- Cheapest: Thai Lion Air, Nok Air, and Vietjet/Thai Vietjet via TPE; direct TPE–BKK on China Airlines/EVA often price-matches LCCs with bags included.
- Watch: Vietjet 0đ/promo sales and Thai Airways "Discover Thailand" fares; Chiang Mai direct is limited — consider BKK connection.

**Europe (any major city)**
- November is **off-peak** (pre-Christmas) — cheapest Europe window of the year. Book **8–14 weeks out**; Christmas/New Year travel needs 3–4 months.
- Cheapest: China Airlines/EVA direct to AMS/FRA/LHR/VIE; or one-stop via HKG/ICN/SIN on Cathay, Korean Air, Singapore Airlines — often 15–25% cheaper.
- Watch: EVA/China Airlines winter promo fares and Middle East carriers (Emirates/Qatar via DXB/DOH) flash sales; book by early December for pre-holiday travel.

**USA (West/East Coast)**
- November is **off-peak** except Thanksgiving week (avoid Nov 20–30). Book **8–12 weeks out**; peak summer/holidays need 3–4 months.
- Cheapest: EVA/China Airlines direct TPE–LAX/SFO/SEA/ONT; East Coast via one-stop (Korean Air via ICN, JAL via NRT) beats direct TPE–JFK/EWR pricing.
- Watch: EVA Air "Early Bird" and China Airlines promo fares; Thanksgiving/Christmas blackout dates — book those by September.

**Egypt (Cairo)**
- November is **peak** (ideal Red Sea/desert weather) — book **10–16 weeks ahead**; limited direct capacity means fares climb fast.
- Cheapest: No direct TPE–CAI; best value via Istanbul (Turkish Airlines), Doha (Qatar), or Dubai (Emirates) — Turkish often cheapest with good connections.
- Watch: Turkish Airlines and Qatar Airways seasonal promo fares; EgyptAir via BKK/SIN connections occasionally undercuts — compare multi-city.

**Australia (Sydney/Melbourne)**
- November is **shoulder/off-peak** (pre-summer peak) — solid deals now. Book

## 📚 Learning

### 📚 Learning — Finance
> `2026-11-30 12:24:27`

#### 📚 Today's Concept: The VIX (Fear Index)

What it is: The VIX is a real-time index calculated from S&P 500 option prices that measures how much volatility traders expect over the next 30 days, annualized. It's often called the "fear index" because it spikes when investors rush to buy protective puts during selloffs.

Why it matters: It tells you whether options are cheap or expensive right now, which directly affects hedging costs and how much premium you can collect selling options. It also gives you a quick read on market stress without digging through price charts.

Example: Suppose the VIX is at 14, meaning the market expects roughly a 14% annualized move, or about 4% over 30 days (14 divided by the square root of 12). A 30-day S&P 500 put costs $2.00. If a crash fear hits and the VIX jumps to 35, that same put might cost $6.00 to $8.00, so buying insurance after the panic is far more expensive than before it.

Rule of thumb: VIX below 15 means complacency and cheap hedges, so consider buying protection; VIX above 30 means panic and expensive options, so avoid buying puts and treat it as a signal to review your risk rather than chase the crowd.

### 🧩 LeetCode Blind 100
> `2026-11-30 12:24:30`

#### 🧩 Blind 100 — 3. Longest Substring Without Repeating Characters [Sliding Window]
**連結:** https://leetcode.com/problems/longest-substring-without-repeating-characters/
> 📅 **Today's Daily Challenge:** #1459 Apply Discount Every n Orders [Medium] — Tags: Array, Hash Table, Design — https://leetcode.com/problems/apply-discount-every-n-orders/

# 3. Longest Substring Without Repeating Characters

**Problem Type:** Sliding Window (variable-size) + Hash Set/Map

**Key Insight:** Maintain a window `[left, right]` with all unique chars. When `s[right]` is already in the window, shrink from the left until it's gone — but jump `left` directly to `last_seen[s[right]] + 1` for O(n) instead of O(n²).

**Approach:**
1. Use a dict `last` mapping char → most recent index.
2. Expand `right` across the string.
3. If `s[right]` is in `last` **and** its index ≥ `left`, move `left = last[s[right]] + 1`.
4. Update `last[s[right]] = right` and `best = max(best, right - left + 1)`.

**Python3 Solution:**
```python
class Solution:
    def lengthOfLongestSubstring(self, s: str) -> int:
        last = {}
        left = best = 0
        for right, ch in enumerate(s):
            if ch in last and last[ch] >= left:
                left = last[ch] + 1
            last[ch] = right
            best = max(best, right - left + 1)
        return best
```

**Complexity:** Time O(n) | Space O(min(n, 128)) — alphabet-bounded.

**Blind 100 Note:** Canonical variable-window sliding-window problem. Teaches the "shrink condition" pattern and the jump-left optimization. Practice next: *Longest Repeating Character Replacement (424)*, *Minimum Window Substring (76)*, *Permutation in String (567)*, *Fruit Into Baskets (904)*.

**Contest Tips:**
- **Edge cases:** empty string → 0; all same chars → 1; all unique → `len(s)`.
- **The `last[ch] >= left` guard is critical** — without it, a stale index from before the window will incorrectly shrink `left` backwards. Classic bug.
- Use `enumerate(s)` — faster than `range(len(s))` indexing in CPython.
- If you want a set-based version for clarity, remember to `while s[right] in seen: seen.remove(s[left]); left += 1` — but the dict-jump version is strictly faster.
- Don't confuse with *Longest Substring with At Most K Distinct* (340) — that needs a count map, not a last-index map.

### 📷 Learning — Photography
> `2026-11-30 12:24:36`

#### 📷 Today's Concept: Landscape — Focus Stacking for Maximum Sharpness

**What it is:** Focus stacking is shooting multiple frames at different focus distances and blending them in software so everything from foreground to background is sharp. It combines 5–15+ exposures into one image with depth of field no single shot could achieve.

**Why it matters:** Landscape shots often fail because you can't get both the foreground rock and distant peaks sharp at once. Focus stacking solves this without stopping down to f/16+ (which softens images via diffraction).

**How to apply it:**
1. Lock the camera on a sturdy tripod and switch to manual focus.
2. Set aperture around f/8 (the lens's sharpest zone) and use base ISO 100.
3. Frame your shot, then focus on the nearest element and take a frame.
4. Without moving the camera, refocus slightly farther and shoot again—repeat in small increments until you've covered the farthest point. Use focus peaking to judge steps.
5. Blend the frames in software (Photoshop's Auto-Blend Layers, or Helicon Focus) and export.

**Sony A7C tip:** Enable **Focus Peaking** (Menu → Camera Settings → Peaking Display) with red highlights and use **Focus Magnifier** to nail each focus step precisely—the A7C's EVF makes manual increments easy to judge.

**Common mistake:** Moving the camera between frames (bumping the tripod or zooming) ruins the blend with misaligned edges. Use a remote or 2-second timer, and never touch the zoom ring mid-stack.

### 📚 Learning — Tech
> `2026-11-30 12:24:32`

#### 📚 Today's Concept: Rate Limiting Algorithms (Token Bucket, Leaky Bucket)

**What it is:** Rate limiting algorithms control how many requests a system accepts per unit of time. Token Bucket allows bursts up to a bucket capacity while refilling tokens at a steady rate; Leaky Bucket smooths traffic by draining requests at a fixed rate, queuing or dropping overflow.

**When to use it:** Use Token Bucket when you want to allow short bursts but cap average throughput (e.g., API gateways letting clients send 10 requests instantly, then 1/sec). Use Leaky Bucket when downstream systems need strictly uniform load (e.g., protecting a legacy database from spikes).

**Example:**
```python
# Token Bucket
tokens = capacity = 10
rate = 1  # tokens/sec
last = now()
def allow():
    global tokens, last
    tokens = min(capacity, tokens + (now()-last)*rate)
    last = now()
    if tokens >= 1:
        tokens -= 1
        return True
    return False
```

**Gotcha:** Token Bucket is not the same as a fixed-window counter—bursts can exceed the nominal rate at window boundaries. Also, Leaky Bucket's queue can add latency; if the queue is unbounded, it silently becomes a bottleneck rather than a limiter.

### 🎬 Learning — YouTube
> `2026-11-30 12:24:39`

#### 🎬 今日主題：Filmora — AI 降噪與人聲增強功能
**類別：** Filmora

**是什麼：** Filmora 的 AI 降噪與人聲增強，是用 AI 自動偵測並壓低環境雜音（風聲、冷氣聲），同時把人聲拉清晰的功能。不需手動調等化器，一鍵就能處理。

**為什麼重要：** 你用 A7C 拍 Vlog 常收進環境噪音，觀眾聽不清就秒關。聲音清楚比畫面漂亮更影響留存率。

**怎麼做：**
1. 匯入影片後，選音訊軌，點「AI 音訊」→「降噪」。
2. 開啟「人聲增強」，強度先設 50% 試聽。
3. 戴耳機 A/B 對比開關前後，確認人聲自然不悶。
4. 若戶外風聲大，降噪拉到 70%，但別超過以免聲音變機械感。
5. 匯出前單獨聽一次純音訊，確認無殘留雜音。

**新手常犯的錯：** 降噪開到 100%，人聲變得像機器人、齒音消失。建議從 50% 起微調，寧可留一點底噪也要保住人聲自然度。

**延伸 idea：** 拍一支「A7C 戶外收音實測」——同一段話分別在安靜室內、路邊、風大處錄，剪成前後對比，展示 AI 降噪效果，正好符合攝影＋科技開箱方向。
