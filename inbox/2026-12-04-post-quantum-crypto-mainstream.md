---
date: 2026-12-04
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2026-12-04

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

- **亞股重挫、美股持平**：台股加權指數大跌 2.57% 至 40,963.46，日經跌 2.70%，但 S&P 500 幾乎持平（+0.02%）——這是區域性賣壓而非全球風險事件，台股曝險部位今天會明顯拖累。
- **PQC 遷移訊號明確**：Tailscale v1.106 正式出貨後量子金鑰交換，搭配新的 TLS scanner 驗證資料集——如果你在規劃 ML-KEM 遷移，這是本週最值得讀的兩篇。[Tailscale blog](https://tailscale.com/blog/pqc-key-exchange) · [HF paper](https://huggingface.co/papers/2612.05462)
- **Gemini API 支援對話中更新 system instructions 與 tools**（保留 context）——對做 agent 的人來說是實質能力升級，動態行為更好設計。[Link](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- **AMD 單日 +7.14% 領漲 watchlist**，但 MSFT/META/AMZN 同步回落，NVDA 小跌——像是 AI 晶片內部輪動而非全面拋售；不過多個報價位（AMD $490、MSFT $467）與近期行情不符，**下單前務必先核對報價來源**。
- **12 月檔期攻略**：雙 12（12/12）是 momo/PChome 全年第二波大檔，相機與潛水配件都適用；日本代購甜蜜點在 12 月上旬（聖誕後日本也漲）；潛水則因東北季風北海岸能見度差，正是送保養、買裝備的時機。

---

- 💻 **Tech**：PQC 進主流（Tailscale）、Gemini API 對話中更新指令、便宜訓練配方（FLUNG 8B、video diffusion <50 GPU hrs）、OpenAI 募資傳聞值得留意 vendor 風險。
- 🤖 **AI 公司動態**：Tesla 中國下架 Enhanced Autopilot、英國 11 月掛牌 +37.5%、股價出現一年多未見的看多技術訊號；今日無 OpenAI/Anthropic 更新。
- 🔵 **Google**：Gemini API 對話中更新、Antigravity 進 Eclipse、Agent token 濫用偵測器、MedGemma 2 開源、Ironwood TPU 上 MoE 訓練 8k 晶片實測。
- 📈 **Markets**：台股 -2.57%、日經 -2.70%、S&P 500 持平——亞洲區域性賣壓，防禦性看待本地曝險。
- 🏠 **台灣房市**：信用管制下量縮盤整，「蛋黃抗跌、蛋白修正」；自住可談 8–9 折，投資短炒空間幾乎消失，觀察央行理監事會鬆綁訊號。
- 📊 **Watchlist**：AMD +7.14% 一枝獨秀，hyperscaler（MSFT/META/AMZN）回落，其餘混合持平；P/E、ROE、FCF 全為 N/A，今日僅有價格訊號。
- 🌍 **World News**：俄核研究中心事故 5 死、Jensen Huang 赴參院作證 AI 晶片走私中國、Abby Choi 案前夫與公婆謀殺罪成、González 返委內瑞拉、全球億萬富翁人數與財富創新高（近 $20tn）。
- 📷 **Camera Deals**：雙 12 先加購物車觀察一週；光華 12 月下旬現金議價空間最大；日本代購省 15–25% 但無台灣保固；二手面交必測霉斑與快門數。
- 🤿 **Dive Gear**：12 月墾丁/小琉球淡季議價空間大、年度出清舊款；北海岸東北季風能見度差，正是買裝備與送保養的時機。
- ✈️ **Flight Tips**：日本避開 12/28–1/3、歐洲聖誕市集挑 12 月上旬、埃及/澳洲走轉機（土耳其/卡達）通常最便宜、澳洲 12/15–1/5 最貴

---

## 💻 Tech

### 💻 Tech & AI
> `2026-12-04 19:36:29`

#### Hacker News
- [I quit big tech to build with AI](https://drawsolve.com/blog/building-with-ai) ⭐630
- [Intellectual Debt After Generative AI](https://www.noemamag.com/intellectual-debt-after-generative-ai/) ⭐192
- [Rex is now available to everyone](https://www.superlogical.com/updates/rex-available-to-everyone) ⭐900
- [Post-quantum key exchange in Tailscale v1.106](https://tailscale.com/blog/pqc-key-exchange) ⭐446
- [Man hooks up his 1994 Jeep Cherokee to ChatGPT](https://www.thedrive.com/news/man-hooks-up-his-1994-jeep-cherokee-to-chatgpt-and-the-results-are-astounding) ⭐231
- [Plain Text Accounting](https://plaintextaccounting.org/) ⭐32
- [OpenAI Is Struggling to Raise Capital: "Air has come out of the bubble"](https://futurism.com/artificial-intelligence/openai-financial-trouble) ⭐241
- [Honeypots that hack the hacking agent back](https://github.com/NebuSec/ArtexPot) ⭐105
- [Personal Finance in Claude](https://claude.com/resources/articles/introducing-personal-finance-in-claude) ⭐176
- [Show HN: Nixorium – NixOS fleet management, in daily use in my school's labs](https://github.com/giovantenne/nixorium) ⭐140

#### HuggingFace
- [Towards Training Your Language Flow Model from Scratch](https://huggingface.co/papers/2612.06003)
- [Compiling Deterministic and Continuous Programs into Pretrained Transformer Weights](https://huggingface.co/papers/2612.04520)
- [Same Answer, Different Evidence: Visual Dependence Rewards for Test-Time Reinforcement Learning](https://huggingface.co/papers/2611.40308)
- [A Ground-Truth Lab Dataset for Testing How TLS Scanners Report ML-KEM Key Exchange](https://huggingface.co/papers/2612.05462)
- [PunctumOmni: An Evidence-Centric Audiovisual Question Answering Dataset for Temporally Grounded Omni-MLLMs](https://huggingface.co/papers/2612.05855)
- [Small Vision-Language Models Are Fast Self-Checking Pointing Decision Models](https://huggingface.co/papers/2611.38866)

#### ArXiv
- [Agentic Geometric Perception](http://arxiv.org/abs/2612.06322v1)
- [Linear? Representation? Hypothesis?](http://arxiv.org/abs/2612.06321v1)
- [Learning to Learn Experiential Knowledge](http://arxiv.org/abs/2612.06319v1)
- [LiteCa: Memory-Efficient Feature Caching for Diffusion Acceleration](http://arxiv.org/abs/2612.06318v1)
- [Training Expressive Video Diffusion World Models from Scratch in Under 50 GPU Hours](http://arxiv.org/abs/2612.06312v1)
- [Sphere Encoders for One-Step Text-to-Image Generation](http://arxiv.org/abs/2612.06311v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2026-12-04 19:36:36`

#### Tesla
- [Tesla Stock Flashes Signal That Preceded a 12% Rally(edit1)](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-flashes-signal-preceded-112925351.html)
- [Tesla Reportedly Removes Enhanced Autopilot Purchase Option From China Website](https://finance.yahoo.com/technology/articles/tesla-reportedly-removes-enhanced-autopilot-112350210.html)
- [Tesla's UK Car Registrations Surge 37.5% While Ford Declines 33.6% in November](https://finance.yahoo.com/markets/stocks/articles/tesla-apos-uk-car-registrations-111913583.html)
- [Tesla stock flashes a bullish signal investors haven't seen in over a year](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-flashes-bullish-signal-111601129.html)

### 🔵 Google 動態
> `2026-12-04 19:36:33`

#### Google AI Blog
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [3 Gemini holiday trends — and prompts to try](https://blog.google/innovation-and-ai/products/gemini-app/holiday-trends-tips-prompts-2026/)
- [How agents are reshaping software engineering](https://blog.google/innovation-and-ai/technology/developers-tools/google-antigravity-varun-mohan/)
- [We're rolling out a new model training control for Search Services History.](https://blog.google/products-and-platforms/products/search/search-services-history-controls/)
#### Google Blog
- [Googlebook’s December update makes organizing, multitasking, and gaming easier.](https://blog.google/products-and-platforms/devices/googlebook/december-2026-update/)
- [Try Pillowfort, an experimental game creation tool built with game creators](https://blog.google/innovation-and-ai/models-and-research/google-labs/try-pillowfort/)
- [Introducing mid-conversation instructions in the Gemini API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/)
- [The latest AI news we announced in November 2026](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-november-2026/)
- [Introducing MedGemma 2: our most advanced open model for healthcare](https://blog.google/innovation-and-ai/technology/health/medgemma-2/)
#### Google Developers
- [Catch token misuse with Agent Anomaly Detection](https://developers.googleblog.com/catch-token-misuse-with-agent-anomaly-detection/)
- [Bringing Google Antigravity to Your Eclipse IDE!](https://developers.googleblog.com/bringing-google-antigravity-to-your-eclipse-ide/)
- [How PayerMax lifted checkout conversion by 6.3% and Payment Success Rate by 3.8% with the dynamic Google Pay button](https://developers.googleblog.com/how-payermax-lifted-checkout-conversion-by-63-and-payment-success-rate-by-38-with-the-dynamic-google-pay-button/)
- [Benchmarking MoE Training on Ironwood, Part 2: Pursuing peak performance](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-2-pursuing-peak-performance/)
- [Benchmarking MoE Training on Ironwood, Part 1: Scaling to 8K Chips](https://developers.googleblog.com/benchmarking-moe-training-on-ironwood-part-1-scaling-to-8k-chips/)

## 📈 Finance

### 📈 Markets Overview
> `2026-12-04 19:36:39`

#### Indices
- S&P 500: 7,405.98 ▲0.02%
- 台股加權: 40,963.46 ▼2.57%
- 日經 225: 59,944.73 ▼2.70%

### 🏠 台灣房市
> `2026-12-04 19:37:36`

#### AI 分析
## 台灣房市速報（2026-12-04）

**1. 整體趨勢**
央行選擇性信用管制持續發酵，投資買盤退場，市場以自住剛需為主軸，成交量低檔盤整、價格呈「蛋黃抗跌、蛋白修正」格局。高總價產品靠稀缺地段與品牌建商撐盤，但議價空間明顯擴大。

**2. 值得注意的訊號**
- **高總價仍見成交**：115Q3 實價揭露多筆 5,700 萬～2.96 億住宅大樓交易，單價 27～46 萬/㎡（約 8～15 萬/坪換算區間帶），顯示蛋黃區大坪數、精華地段仍有自住換屋與資產配置買盤進場，並非全面凍結。
- **租賃市場熱度不減**：591 掛牌以台北市中山、中正、信義、文山等捷運沿線小宅/挑高產品為主，租屋需求強勁，反映「先租後買」與高房價下的居住替代效應。
- **蛋白區讓利明顯**：台中北屯、新北新店等重劃區新案以「面公園永久視野、三房平車」為訴求搶客，供給量大區域議價空間最大。

**3. 對自住者建議**
- 蛋黃區捷運宅、屋齡新、管理佳者仍可進場，但務必以實價登錄近半年成交為錨點，議價從 8～9 折起談；避開單一重劃區供給過剩、點燈率低的物件。
- 優先鎖定「租賃需求強」的區位（中山、中正、信義捷運沿線），未來轉手與出租都有撐。

**4. 對投資者建議**
- 短線炒作空間已幾乎消失，信用管制下槓桿成本高，不建議追高；若布局，聚焦蛋黃區高總價稀缺產品長期持有，或改以租金收益率（台北小宅約 2～2.5%）為核心評估。
- 密切觀察央行理監事會與選擇性信用管制是否鬆綁，作為進場時機訊號。

**5. 風險提醒**
高總價成交樣本仍屬個案，不宜過度解讀為市場回溫；蛋白區餘屋與建商讓利壓力將在未來 1～2 季持續，價格修正風險集中於供給量大之重劃區。

#### 591 最新
- [台北市中山區八德路二段光華商圈，溫馨裝潢，機能強，挑高可站，優質社區](https://rent.591.com.tw/rent-detail-22454517.html)
- [台北市中正區師大路台電大樓，貓咪友善，鬧中取靜，屋齡新，優質住宅](https://rent.591.com.tw/rent-detail-22440840.html)
- [台中市北屯區環太東路若棠專任｜心之所向前棟【面心之谷永久視野】🌲三房平車](https://sale.591.com.tw/sale-detail-21372439.html)
- [台北市中山區五常街榮星花園，公園綠茵，機能強，採光佳，優質住宅](https://rent.591.com.tw/rent-detail-22408728.html)
- [台北市中山區長春路松江南京，挑高4米5，鬧中取靜，機能強，近捷運，優質住宅](https://rent.591.com.tw/rent-detail-22403392.html)
- [新北市新店區中興路一段新店區公所春池吉品景觀宅-中信鉑曜林大展](https://sale.591.com.tw/sale-detail-21372437.html)
- [台北市信義區永吉路120巷市府商圈，機能強，採光佳，鬧中取靜，優質住宅](https://rent.591.com.tw/rent-detail-22408732.html)
- [台北市文山區羅斯福路六段景美商圈，全新首租，傢俱彈性，機能強，採光佳，近捷運](https://rent.591.com.tw/rent-detail-22454531.html)

#### 實價登錄 (115S3) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 963.3㎡ | 29664萬 | 307937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 399.6㎡ | 14468萬 | 449312元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 379.7㎡ | 10438萬 | 274908元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 267.7㎡ | 8558萬 | 367305元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 144.7㎡ | 5700萬 | 456525元/㎡ |

### 📊 Watchlist
> `2026-12-04 19:37:08`

##### NVIDIA (NVDA)
| Metric | Value |
|---|---|
| Price | 150.57 ▼0.76% |
| Market Cap | $3.63T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 74.9% / 66.1% / 62.5% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 13.61 |
| Beta | 2.25 |
| 52-Week | 124.50 – 243.37 |
| Div. Yield | — |

**Recent News:**
- [Stock market today: Dow, S&P 500, Nasdaq waver as OpenAI report revives AI fears, with jobs report on deck](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-4-dow-sp-500-nasdaq-openai-jobs-090432413.html) — Yahoo Finance
- [Nvidia, AMD and Micron stocks tumble as a new AI fear grips Wall Street](https://finance.yahoo.com/technology/ai/articles/nvidia-amd-micron-stocks-tumble-112516509.html) — GuruFocus.com
- [Dow Jones Futures Rise But Techs Tumble As OpenAI News Hit Anthropic, Nvidia, Other AI Stocks](https://finance.yahoo.com/m/5f57383d-d872-3c97-b1dd-a5bcf9a1aa43/dow-jones-futures-rise-but.html) — Investor's Business Daily

##### AMD (AMD)
| Metric | Value |
|---|---|
| Price | 490.43 ▲7.14% |
| Market Cap | $804.35B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 53.7% / 17.7% / 16.8% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 11.73 |
| Beta | 2.54 |
| 52-Week | 188.22 – 658.52 |
| Div. Yield | — |

**Recent News:**
- [Social Buzz: Wallstreetbets Stocks Down Pre-Bell Friday; AMD, Nebius to Open Lower](https://finance.yahoo.com/markets/stocks/articles/social-buzz-wallstreetbets-stocks-down-113524441.html) — MT Newswires
- [Stock market today: Dow, S&P 500, Nasdaq waver as OpenAI report revives AI fears, with jobs report on deck](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-4-dow-sp-500-nasdaq-openai-jobs-090432413.html) — Yahoo Finance
- [Nvidia, AMD and Micron stocks tumble as a new AI fear grips Wall Street](https://finance.yahoo.com/technology/ai/articles/nvidia-amd-micron-stocks-tumble-112516509.html) — GuruFocus.com

##### Microsoft (MSFT)
| Metric | Value |
|---|---|
| Price | 467.11 ▼1.98% |
| Market Cap | $3.47T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 67.7% / 47.1% / 41.2% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 7.37 |
| Beta | 1.04 |
| 52-Week | 349.20 – 559.15 |
| Div. Yield | — |

**Recent News:**
- [Stock market today: Dow, S&P 500, Nasdaq waver as OpenAI report revives AI fears, with jobs report on deck](https://finance.yahoo.com/markets/live/stock-market-today-friday-december-4-dow-sp-500-nasdaq-openai-jobs-090432413.html) — Yahoo Finance
- [‘Water or power might be next’: Doomsday preppers finalize plans as outages worsen — Generac CEO warns ‘plan ahead’](https://finance.yahoo.com/markets/articles/water-power-might-next-doomsday-111500701.html) — Moneywise
- [Own Microsoft? Falls This Deep Usually End Within Months](https://finance.yahoo.com/markets/stocks/articles/own-microsoft-falls-deep-usually-110246932.html) — Trefis

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 291.71 ▲0.03% |
| Market Cap | $3.55T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 60.9% / 33.3% / 50.0% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.28 |
| Beta | 1.23 |
| 52-Week | 262.73 – 408.61 |
| Div. Yield | — |

**Recent News:**
- [Palo Alto Up 31% In 6 Days. Too Late?](https://finance.yahoo.com/markets/stocks/articles/palo-alto-31-6-days-111524954.html) — Trefis
- [3 Canadian AI Stocks To Own In December 2026](https://finance.yahoo.com/technology/ai/articles/3-canadian-ai-stocks-own-101305911.html) — Simply Wall St.
- ['Code red': Coinbase CEO sounds the alarm as bitcoin's collapse deepens](https://finance.yahoo.com/markets/crypto/article/code-red-coinbase-ceo-sounds-the-alarm-as-bitcoins-collapse-deepens-100824267.html) — Yahoo Finance

##### Amazon (AMZN)
| Metric | Value |
|---|---|
| Price | 258.78 ▼1.41% |
| Market Cap | $2.80T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 51.4% / 13.1% / 16.9% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 4.55 |
| Beta | 1.50 |
| 52-Week | 196.00 – 287.20 |
| Div. Yield | — |

**Recent News:**
- [From Amazon's Early Days to Building Brands in America](https://finance.yahoo.com/small-business/articles/amazons-early-days-building-brands-110000577.html) — ACCESS Newswire
- [Stock Futures Slide As AI Fears Rattle Tech — NVDA, S, AMZN In Focus, While Jobs Data Looms](https://finance.yahoo.com/markets/stocks/articles/stock-futures-slide-ai-fears-104930289.html) — Stocktwits
- ['Code red': Coinbase CEO sounds the alarm as bitcoin's collapse deepens](https://finance.yahoo.com/markets/crypto/article/code-red-coinbase-ceo-sounds-the-alarm-as-bitcoins-collapse-deepens-100824267.html) — Yahoo Finance

##### Meta (META)
| Metric | Value |
|---|---|
| Price | 627.51 ▼2.91% |
| Market Cap | $1.60T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 81.0% / 32.9% / 31.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 5.88 |
| Beta | 1.28 |
| 52-Week | 520.26 – 779.82 |
| Div. Yield | — |

**Recent News:**
- [Wall Street Wrap: Goldman, Scotiabank See Bargains In MU And META Stocks While TMUS Faces A Starlink Reckoning](https://finance.yahoo.com/markets/stocks/articles/wall-street-wrap-goldman-scotiabank-101154050.html) — Stocktwits
- [Zelestra secures $754m financing for three Texas solar projects](https://finance.yahoo.com/news/zelestra-secures-754m-financing-three-081522516.html) — Power Technology
- [The “Bank of Nvidia” Is Closing Its Windows. CoreWeave Leans on a $6.3 Billion Backstop](https://finance.yahoo.com/markets/stocks/articles/bank-nvidia-closing-windows-coreweave-041946709.html) — TIKR

##### Broadcom (AVGO)
| Metric | Value |
|---|---|
| Price | Broadcom: 344.08 ▲0.65% |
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
- [Fubon Securities Adjusts Price Target on Broadcom to $450 From $600](https://finance.yahoo.com/markets/stocks/articles/fubon-securities-adjusts-price-target-112113110.html) — MT Newswires
- [Why Nvidia Stock Is Down Today and Broadcom, Oracle and AMD Are Falling With It After a Report That OpenAI’s Revenue Stalled at $50 Billion](https://finance.yahoo.com/markets/stocks/articles/why-nvidia-stock-down-today-105300115.html) — 24/7 Wall St.
- [Global AI chip stocks fall on report OpenAI revenue missed internal target](https://finance.yahoo.com/technology/ai/articles/global-ai-chip-stocks-fall-104210466.html) — Investing.com

##### Arm Holdings (ARM)
| Metric | Value |
|---|---|
| Price | Arm Holdings: 179.63 ▲0.08% |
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
- [3 AI Stocks With Revenue Growth Over 14%](https://finance.yahoo.com/technology/ai/articles/3-ai-stocks-revenue-growth-051840083.html) — Simply Wall St.
- [Hunterbrook and Bear Cave allege SoftBank props up Arm amid AI debt strain](https://finance.yahoo.com/technology/ai/articles/hunterbrook-bear-cave-allege-softbank-190246951.html) — Investing.com
- [Marvell Rallies 6% as Chip Stocks Rebound During Huang’s Senate Testimony; Arm and Applied Materials Gain 5%](https://finance.yahoo.com/markets/stocks/articles/marvell-rallies-6-chip-stocks-165311153.html) — 24/7 Wall St.

##### Palantir (PLTR)
| Metric | Value |
|---|---|
| Price | 181.77 ▼1.13% |
| Market Cap | $419.29B |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 84.7% / 45.6% / 50.3% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 38.95 |
| Beta | 1.62 |
| 52-Week | 106.37 – 212.94 |
| Div. Yield | — |

**Recent News:**
- [Surf Air Mobility Provides Commercial Progress Update and Highlights SurfOS Efficiencies For On Demand and Airline Businesses](https://finance.yahoo.com/technology/articles/surf-air-mobility-provides-commercial-113000600.html) — Business Wire
- [Is Palantir Still a Millionaire-Maker Stock?](https://finance.yahoo.com/markets/stocks/articles/palantir-still-millionaire-maker-stock-105302858.html) — Motley Fool
- [Palantir Technologies Insider Sold Shares Worth $20,182,937, According to a Recent SEC Filing](https://finance.yahoo.com/markets/stocks/articles/palantir-technologies-insider-sold-shares-093655136.html) — MT Newswires

##### Super Micro (SMCI)
| Metric | Value |
|---|---|
| Price | Super Micro: 25.93 ▲1.17% |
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
- [Bloom Energy Rose 38-Fold. Next Nvidia Or Super Micro?](https://finance.yahoo.com/markets/stocks/articles/bloom-energy-rose-38-fold-111317104.html) — Trefis
- [“The Entire AI Bubble Rests on Nvidia” Selling $670 Billion of GPUs Next Year, Warns Ed Zitron](https://finance.yahoo.com/technology/ai/articles/entire-ai-bubble-rests-nvidia-042732244.html) — TIKR
- [5 Best Growth Stocks to Buy Under $25](https://finance.yahoo.com/markets/stocks/articles/5-best-growth-stocks-buy-033904540.html) — Insider Monkey

##### Tesla (TSLA)
| Metric | Value |
|---|---|
| Price | 424.76 ▲0.04% |
| Market Cap | $1.68T |
| P/E (TTM / Fwd) | N/A / N/A |
| EPS (TTM / Fwd) | N/A / N/A |
| Revenue (TTM) | N/A |
| Gross / Op / Net Margin | 19.3% / 3.3% / 3.1% |
| Free Cash Flow | N/A |
| ROE | N/A |
| D/E Ratio | N/A |
| P/B | 15.41 |
| Beta | 1.74 |
| 52-Week | 297.38 – 498.83 |
| Div. Yield | — |

**Recent News:**
- [Tesla Stock Flashes Signal That Preceded a 12% Rally(edit1)](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-flashes-signal-preceded-112925351.html) — GuruFocus.com
- [Tesla Reportedly Removes Enhanced Autopilot Purchase Option From China Website](https://finance.yahoo.com/technology/articles/tesla-reportedly-removes-enhanced-autopilot-112350210.html) — MT Newswires
- [Tesla's UK Car Registrations Surge 37.5% While Ford Declines 33.6% in November](https://finance.yahoo.com/markets/stocks/articles/tesla-apos-uk-car-registrations-111913583.html) — MT Newswires

##### Vanguard S&P 500 ETF (VOO)
| Metric | Value |
|---|---|
| Price | Vanguard S&P 500 ETF: 679.48 ▲0.02% |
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
- [If I Were in My 30s, I'd Buy This 1 ETF Warren Buffett Recommended and Hold It for 30 Years](https://finance.yahoo.com/markets/stocks/articles/were-30s-id-buy-1-101002196.html) — Motley Fool
- [Can Vanguard's Value ETF Crush VOO and VUG Again in 2027?](https://finance.yahoo.com/markets/stocks/articles/vanguards-value-etf-crush-voo-235524717.html) — Motley Fool
- [23/5 Trading is here. I need a nap.](https://finance.yahoo.com/markets/options/articles/23-5-trading-nap-211829204.html) — etf.com

## 🌍 News

### 🌍 World News
> `2026-12-04 19:37:38`

- [Five dead in serious incident at Russian nuclear centre, officials say](https://www.bbc.co.uk/news/articles/c8zx9325q13eo?at_medium=RSS&at_campaign=rss)
- [Jensen Huang says AI chips were smuggled into China in bruising Senate hearing](https://www.bbc.co.uk/news/articles/cmrrgn7k29wdo?at_medium=RSS&at_campaign=rss)
- [Hong Kong influencer Abby Choi's ex-husband and in-laws convicted of her brutal murder](https://www.bbc.co.uk/news/articles/ckm2my74gn6ro?at_medium=RSS&at_campaign=rss)
- [BBC boss warns of 'real jeopardy' for UK media amid BBC funding debate](https://www.bbc.co.uk/news/articles/cm5y1526nr29o?at_medium=RSS&at_campaign=rss)
- [Exiled opposition leader Edmundo González returns to Venezuela](https://www.bbc.co.uk/news/articles/c3702117kdj5o?at_medium=RSS&at_campaign=rss)
- [Carney abandons 2030 climate target as his major projects bill advances](https://www.bbc.co.uk/news/articles/cmdx1jkl51wlo?at_medium=RSS&at_campaign=rss)
- [Number of billionaires hits record high, banking giant says](https://www.bbc.co.uk/news/articles/cm742wxl49p1o?at_medium=RSS&at_campaign=rss)
- [Young Africans increasingly keen to study and work in China, report shows](https://www.bbc.co.uk/news/articles/cvze7jj07lexo?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2026-12-04 19:37:48`

#### AI Tips
# 📷 2026年12月4日 攝影顧問日報

## 【購買優惠】台灣相機器材採購指南

#### 各通路優劣分析

| 通路 | 適合買什麼 | 注意事項 |
|------|-----------|---------|
| **PChome 24h** | 公司貨機身/鏡頭、記憶卡、配件 | 常有「儲值金回饋」，比價後下單；退貨乾脆 |
| **momo** | 促銷組合、平輸品 | 雙12檔期折扣深，但注意「平輸 vs 公司貨」保固差異 |
| **光華商場** | 議價空間大、二手鏡頭、當場試機 | 找有店面的老店（如相機街），現金價可再殺 3–5% |
| **日本代購** | 日系鏡頭、富士/索尼機身 | 匯率好時省 15–25%，但**無台灣保固**、維修寄回麻煩 |
| **二手（旋轉拍賣/DCView）** | 鏡頭、腳架、閃燈 | 面交必測：對焦、光圈葉片、霉斑（手電筒照）、快門數 |

#### 🎯 12月檔期攻略
- **雙12（12/12）**：momo、PChome 全年第二波大檔，機身+鏡頭組合常下殺，**先加購物車觀察一週價格**再出手。
- **週年慶尾聲**：百貨公司相機專櫃（法雅客、集雅社）滿千送百，適合買公司貨機身。
- **年末出清**：光華店家衝年度業績，12月下旬議價空間最大，**帶現金**談。
- **日本代購**：年底日幣常偏弱，但注意聖誕後日本也漲價，**12月上旬**是相對甜蜜點。

> 💡 **顧問提醒**：買平輸前先確認「台灣是否有維修據點」，鏡頭維修費可能吃掉價差。

---

## 【今日攝影技巧】善用「負空間」讓主體呼吸

**技巧：負空間構圖（

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2026-12-04 19:37:52`

#### AI Tips
# 台灣潛水裝備購買指南（2026年12月）

## 購買優惠

**實體店（北台灣）**
- **潛水貨倉（Diving Warehouse）**：台北市區，代理多個國際品牌（Scubapro、Mares、Aqua Lung），常有組合優惠，適合一次購足。
- **海人潛水**：新北、桃園均有據點，教練群專業，購買裝備可搭配課程折扣。
- **藍鯨潛水**：台中老字號，維修服務口碑好，適合購買後長期保養。

**線上通路**
- **PChome 24h / momo**：適合買配件（蛙鞋袋、防水盒、防霧劑），比價方便、到貨快。
- **蝦皮商城**：找有實體店的賣家（如上述店家開的賣場），避免來路不明的平行輸入品。
- **Facebook 社團**：「台灣潛水二手裝備交流」、「潛水裝備買賣」— 12月常有潛水員出清換年度新裝備，二手調節器、BCD 可撿便宜，但**務必要求看保養紀錄、當面測試**。

**12月季節提示**
- 12月是**墾丁、小琉球潛季淡季**，店家衝年度業績，議價空間大；也是**年度出清舊款**的時機（新款通常春季到貨）。
- 年底週年慶／雙12檔期，線上配件折扣多。
- 注意：東北季風期間**北海岸、東北角能見度差、浪大**，多數人轉往墾丁、小琉球或室內潛水池練習——正好是添購裝備、送保養的時機。

## 裝備建議

**調節

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2026-12-04 19:37:44`

#### AI Flight Tips — December
# December Flight Deals from Taiwan (TPE/TSA) — Quick Reference

**Japan (Tokyo/Osaka/Sapporo)**
- Peak: late Dec (Christmas–New Year) is Japan's busiest inbound season; early-mid Dec is shoulder. Book 6–10 weeks out for early Dec, 10–14 weeks for holiday week.
- Cheapest: LCCs — Peach, Tigerair Taiwan, Scoot via TPE; fly into Osaka (KIX) or Tokyo (NRT) midweek. Sapporo via CTS is pricier — consider flying to Tokyo then a domestic LCC hop.
- Watch: Peach/Tigerair Taiwan "early bird" fares and year-end sales; avoid Dec 28–Jan 3 unless necessary.

**Thailand (Bangkok/Chiang Mai)**
- Peak: Dec is high season (cool, dry) — Bangkok busy but manageable; Chiang Mai peaks around Christmas/New Year. Book 6–8 weeks ahead.
- Cheapest: Thai Lion Air, Nok Air, or Vietjet via TPE; direct TPE–BKK on LCCs (Thai Vietjet, Scoot) often cheapest midweek.
- Watch: Vietjet/Thai AirAsia flash sales; Chiang Mai fares spike Dec 20–Jan 2 — book early or shift to early Dec.

**Europe (any major city)**
- Off-peak: December is low season except Christmas markets (early-mid Dec) and holiday travel (Dec 20–Jan 2). Book 8–12 weeks out; holiday dates 12+ weeks.
- Cheapest: China Airlines/EVA Air direct to major hubs, or one-stop via Hong Kong/Istanbul (Turkish) / Middle East carriers for lowest fares. Compare TPE–LHR/CDG/FRA.
- Watch: EVA/China Airlines winter promos and Turkish Airlines early-bird; book Christmas-market trips for early Dec to dodge peak pricing.

**USA (West/East Coast)**
- Peak: Dec 15–Jan 2 is peak (holiday). Early Dec is shoulder. Book 8–12 weeks ahead; holiday travel 12–16 weeks.
- Cheapest: Direct TPE–LAX/SFO/SEA on EVA/China Airlines/Starlux; East Coast via one-stop (Seoul/Tokyo) on Korean/ANA can undercut. Midweek departures cheapest.
- Watch: Starlux and EVA year-end sales; set alerts for TPE–LAX/SFO — fares swing widely in December.

**Egypt (Cairo)**
- Peak: Dec is high season (mild weather) — book 8–10 weeks out; Christmas/New Year 12+ weeks.
- Cheapest: One-stop via Istanbul (Turkish), Dubai (Emirates), or Doha (Qatar) — usually cheapest and most reliable; no direct TPE–CAI.
- Watch: Turkish/Qatar seasonal promos; avoid Dec 20–Jan 2 for best fares, or book now for holiday dates.

**Australia (Sydney/Melbourne)**
- Peak: Dec is peak (summer holidays + Christmas) — book 10–14 weeks ahead; fares highest Dec 15–Jan 5.
- Cheapest: China Airlines/EVA direct TPE–SYD/MEL

## 📚 Learning

### 📚 Learning — Finance
> `2026-12-04 19:37:54`

#### 📚 Today's Concept: Debt-to-Equity Ratio

What it is: The Debt-to-Equity (D/E) ratio measures how much a company relies on borrowed money versus shareholder money to finance its assets. You calculate it by dividing total liabilities by total shareholders' equity.

Why it matters: It tells you how leveraged a company is, which directly affects its risk profile—high debt means fixed interest payments that can crush earnings during downturns. As an investor, you use it to compare capital structures across companies in the same industry and spot balance sheet fragility before it becomes a problem.

Example: Suppose Company X has $500 million in total liabilities and $250 million in shareholders' equity. D/E = 500 / 250 = 2.0. That means for every $1 of equity, the company carries $2 of debt. If a competitor has a D/E of 0.5, Company X is four times more leveraged and far more sensitive to rising interest rates.

Rule of thumb: Compare D/E only within the same industry (banks and utilities run high D/E by design), and treat a ratio above 2.0 as a warning sign unless the business has stable, predictable cash flows.

### 🧩 LeetCode Blind 100
> `2026-12-04 19:37:58`

#### 🧩 Blind 100 — 226. Invert Binary Tree [Trees]
**連結:** https://leetcode.com/problems/invert-binary-tree/
> 📅 **Today's Daily Challenge:** #4264 First Matching Character From Both Ends [Easy] — Tags: Two Pointers, String — https://leetcode.com/problems/first-matching-character-from-both-ends/

## 226. Invert Binary Tree

**Problem Type:** Binary Tree DFS / Recursion (structural transformation)

**Key Insight:** Inverting a tree = swap each node's left and right children, recursively. Every node gets the same treatment, so a single recursive rule covers the whole tree.

**Approach:**
1. Base case: if `root is None`, return `None`.
2. Swap `root.left` and `root.right`.
3. Recurse into both children (order doesn't matter).
4. Return `root`.

**Python3 Solution:**
```python
# Definition for a binary tree node.
# class TreeNode:
#     def __init__(self, val=0, left=None, right=None):
#         self.val = val
#         self.left = left
#         self.right = right

class Solution:
    def invertTree(self, root: Optional[TreeNode]) -> Optional[TreeNode]:
        if not root:
            return None
        root.left, root.right = self.invertTree(root.right), self.invertTree(root.left)
        return root
```

**Complexity:** Time O(n) | Space O(h) — recursion stack, h = tree height (O(n) worst case skewed, O(log n) balanced).

**Blind 100 Note:** Canonical "warm-up" tree recursion problem — it teaches the *swap-then-recurse* template that generalizes to Symmetric Tree, Same Tree, and Mirror problems. It's on the list because it's the simplest possible demonstration of "apply the same operation at every node." Practice next: **101. Symmetric Tree**, **100. Same Tree**, **617. Merge Two Binary Trees**.

**Contest Tips:**
- **Iterative fallback** (avoids recursion limit on deep trees, and is a common follow-up): use a stack — `stack=[root]`, pop, swap children, push non-null children.
- **BFS variant** with `deque` works identically; pick whichever you can type fastest.
- **Common mistake:** swapping *after* recursing into the original children (still correct here, but be careful in variants where order matters — e.g., mirror checks).
- **Edge cases:** empty tree → return `None`; single node → swap is a no-op, still return it.
- **Python trick:** the tuple-swap `root.left, root.right = root.right, root.left` is atomic and clean — but when recursing, evaluate the recursive calls *before* the swap (as shown) to avoid operating on already-inverted subtrees.

### 📷 Learning — Photography
> `2026-12-04 19:38:03`

#### 📷 Today's Concept: Exposure — Exposure Compensation in Tricky Situations

**What it is:** Exposure compensation is the dial that tells your camera's auto-exposure system to deliberately over- or under-expose from what it thinks is "correct." You're overriding the meter, not fighting it manually.

**Why it matters:** Camera meters are fooled by extremes—bright skies, white shirts, dark alleys—and compensation lets you protect highlights or lift shadows in one twist instead of fiddling with shutter/aperture/ISO.

**How to apply it:**
1. Set your A7C to Aperture Priority (A) or Shutter Priority (S) so the camera auto-adjusts one variable.
2. Assign the rear dial or a custom button to Exposure Compensation (it's the +/- dial by default).
3. Watch the live histogram/EVF—for bright skies, dial down (-1 to -2 EV) to keep highlights; for backlit portraits, dial up (+1 to +1.5 EV) to expose faces.
4. Use zebras (set to ~100%) to spot blown highlights before you shoot.
5. Review and adjust in 1/3-stop increments—small moves matter.

**Sony A7C tip:** Enable "Zebra" in the menu (Exposure/Color → Zebra Display) and set your custom dial to Exposure Comp—the A7C's compact body makes the rear dial your fastest tool. For portraits, pair with Eye AF and +0.7 EV when shooting against bright windows.

**Common mistake:** Beginners "fix" a dark backlit subject by cranking compensation without checking the histogram—then blow out the background. Watch the histogram, not just the EVF brightness, which auto-adjusts and lies to you.

### 📚 Learning — Tech
> `2026-12-04 19:38:00`

#### 📚 Today's Concept: Caching Strategies (Cache-aside, Write-through, Write-back)

**What it is:** Caching strategies define how data flows between your cache and primary store. Cache-aside loads data on demand, write-through writes to both synchronously, and write-back writes to cache first and persists later.

**When to use it:** Cache-aside for read-heavy workloads with tolerable staleness (product listings). Write-through for consistency-critical reads (user profiles). Write-back for write-heavy, latency-sensitive workloads (counters, session data).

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

**Gotcha:** Write-back risks data loss if the cache dies before flushing to the database—don't use it for financial or audit data. Also, write-through doesn't protect against cache failures; a write can succeed in cache but fail in the DB unless you handle both atomically.

### 🎬 Learning — YouTube
> `2026-12-04 19:38:06`

#### 🎬 今日主題：剪輯 — 字幕設計：字型 / 位置 / 動畫風格
**類別：** 剪輯

**是什麼：** 字幕設計指字型選擇、畫面位置與進出動畫風格的整體搭配，讓觀眾看得清楚又感受頻道調性。它是影片視覺識別的一部分，不只是把話打上去。

**為什麼重要：** 多數人靜音滑手機，字幕決定觀眾是否留下；一致的設計能讓初學者快速建立專業感與記憶點。

**怎麼做：**
1. 字型選 1 款黑體（如思源黑體）為主，標題可搭 1 款手寫或襯線，全頻道固定。
2. 位置置中偏下、避開人物臉部與 YouTube 介面遮擋區。
3. 動畫用「淡入淡出」或「上滑 0.2 秒」即可，別用花俏彈跳。
4. 字級至少 48pt、加半透明底框提升可讀性。
5. 用 AI 工具（如 CapCut 自動字幕、Submagic）生成後人工校對時間軸。

**新手常犯的錯：** 每支片換字型與顏色，導致頻道無識別。解法：先做一份「字幕樣式預設」存進剪輯軟體，之後一鍵套用。

**延伸 idea：** 拍一支「我的 A7C 旅行隨拍一週」Vlog，全程用同一套字幕樣式，順便實測 AI 字幕準確度並分享心得。
