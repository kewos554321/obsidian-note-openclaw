---
date: 2027-01-02
tags: [daily-digest, automated]
sections: ["tech_ai", "tech_ai_companies", "tech_google", "finance_markets", "finance_realestate", "finance_stock", "news_world", "savings_camera", "savings_dive", "savings_flight", "learning_finance", "learning_leetcode", "learning_photography", "learning_tech", "learning_youtube"]
---

# Daily Digest — 2027-01-02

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

- **AI 股全面回檔，半導體最慘**：Watchlist 11 檔有 10 檔下跌，ARM ▼4.58%、AVGO ▼2.80%、SMCI ▼2.62%，S&P 500 ▼1.73%。台股 AI 供應鏈（TSMC、伺服器 ODM）開盤可能補跌，留意持股曝險。
- **Google 測試環境遭未授權外洩**：官方部落格揭露 standalone testing environment 被外部存取/外洩，稱無生產環境影響——值得確認你團隊的測試環境隔離與憑證管理。[Read more](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/)
- **Claude 隱私疑慮 + Grok ToU 爭議**：LessWrong 指新版 Claude 更願意實作使用者追蹤；Grok 條款被指主張不可撤回的作品使用權。若你在產品中整合這些 API，值得看一下合規風險。[Claude 討論](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) · [Grok ToU](https://spacexsi.com/legal/terms-of-service)
- **1 月是歐洲機票最佳月份**：post-holiday 淡季，8–14 週前訂、中東轉機可壓到 NT$22,000–28,000；同時 1 月是台灣潛水淡季，店家清倉防寒衣/輕裝，可撿便宜。
- **CES 後撿舊機時機**：1 月初新機發表 → 上一代機身/鏡頭 2–4 週後落底，加上農曆年前「年貨節」檔期，是攝影器材全年折扣高峰之一。

---

- 💻 **Tech**: AI vendor lock-in 與「tools in a loop」成熱議；LLM memory/agent 論文多篇；`localhost` 支援自動子網域等實用小技巧。
- 🤖 **AI 公司動態**: 無 OpenAI/Anthropic 更新，全為 Tesla 相關（2026 最差年度表現、Micron 稱機器人記憶體需求 10x）。
- 🔵 **Google**: 測試環境外洩安全公告；ADK+MCP 供應鏈平台、A2UI agent UI 協議、Ironwood TPU 分散式 serving 技術文。
- 📈 **Markets**: 美股領跌（S&P ▼1.73%），台股小跌 ▼0.62%，日經逆勢 ▲0.50%。
- 🏠 **台灣房市**: 量縮價穩、區域分化；竹北/新莊議價熱區，自住可議 5–10%，投資避高總價豪宅。
- 📊 **Watchlist**: 10/11 下跌，半導體重挫，僅 TSLA ▲0.63%；估值數據全 N/A。
- 🌍 **World News**: 喀什米爾雪崩村民自救、古巴稱遭美打擊無人機為防禦用途、加薩衝突持續、紐約卡車爆炸 8 傷。
- 📷 **Camera Deals**: 1 月通路比較（PChome/momo/光華/日本代購/二手）＋農曆年前與 CES 後降價時機。
- 🤿 **Dive Gear Deals**: 實體店/線上/社團通路指南；1 月淡季清倉折扣，二手調節器需保養紀錄。
- ✈️ **Flight Tips**: 各航線 1 月淡旺季與最佳訂票窗口（歐洲最划算、澳洲/埃及/泰國為旺季）。
- 📚 **Learning — Finance**: P/B ratio 概念、範例與使用時機（資產密集型適用，軟體公司意義低）。
- 🧩 **LeetCode Blind 100**: #2 Add Two Numbers — dummy head + carry 同步遍歷，O(max(m,n))。
- 📷 **Learning — Photography**: TTL vs Manual 閃燈；街拍用 TTL、人像/錄影鎖 Manual，A7C 同步速度 1/160。
- 📚 **Learning — Tech**: Blue-Green vs Canary 部署取捨與 Istio 範例；blue-green 共享 DB 的 rollback 陷阱。
- 🎬 **Learning — YouTube**: 獨

---

## 💻 Tech

### 💻 Tech & AI
> `2027-01-02 11:35:32`

#### Hacker News
- [Ask HN: What tools are you using to avoid AI lock in?](https://news.ycombinator.com/item?id=51147014) ⭐356
- [2026 in LLMs: The year of tools in a loop](https://simonwillison.net/2027/Jan/1/2026-in-llms/) ⭐64
- [Detecting speech without AI in just 18 KiB of C](https://arxiv.org/abs/2612.49265) ⭐163
- [localhost has automatic subdomains](https://charemza.name/blog/posts/development/tips/subdomains-of-localhost/) ⭐912
- [Turn your Mermaid architecture into claymotion](https://suvirbhargav.github.io/claymaid/) ⭐33
- [The frustrations of Show HN in the AI age](https://timjansen.id/p/feed/post/21) ⭐315
- [Ask HN: What career will you switch to when AI replaces developers?](https://news.ycombinator.com/item?id=51146328) ⭐438
- [Newer Claude seems more willing to implement user tracking](https://www.lesswrong.com/posts/3YpwxujY8wJmrtRgo/newer-claude-seems-more-willing-to-implement-user-tracking) ⭐276
- [Public Domain Day 2027 in Literature](https://standardebooks.org/blog/public-domain-day-2027) ⭐177
- [Grok TOU Claims Irrevocable Right to Use, Reproduce, and Redistribute Your Work](https://spacexsi.com/legal/terms-of-service) ⭐33

#### HuggingFace
- [Successful, but Lucky: Policy-Free Physical Health Checks and Repair for Robot Demonstrations](https://huggingface.co/papers/2612.36489)
- [MatDuet: Agentic Procedural Material Extraction from Generative Video Models](https://huggingface.co/papers/2612.49288)
- [ACGaussian: Atlas-Compressed Object Semantics for 3D Gaussian Splatting](https://huggingface.co/papers/2612.41929)
- [Remembering Can Cause Forgetting, and Should: Retrieval-Induced Inhibition Against Proactive Interference in LLMs](https://huggingface.co/papers/2612.48018)
- [ABForge: Advancing Experimental Reasoning in LLMs from Verification Targets to Controlled Ablation Design](https://huggingface.co/papers/2612.49973)
- [MetaEnv: Learning to Build an Agent-Native World](https://huggingface.co/papers/2612.39189)

#### ArXiv
- [Silent Influence: How Minimal Inter-Agent Context Shapes LLM Behavior](http://arxiv.org/abs/2612.51184v1)
- [High-dimensional Bayesian Inversion with Black-box Simulators](http://arxiv.org/abs/2612.51164v1)
- [Supervised extrapolation of quantum many-body eigenstates with neural networks](http://arxiv.org/abs/2612.51148v1)
- [Sapience: A Hybrid Architecture for Long-Context Reasoning and Continual Learning](http://arxiv.org/abs/2612.51130v1)
- [LaFree World Model: Label-Free Pretraining for Action-Conditioned JEPA World Models](http://arxiv.org/abs/2612.51122v1)
- [Understanding State Tracking in Multimodal LLMs: A Study of Final-State Sufficiency in Graph Reasoning](http://arxiv.org/abs/2612.51117v1)

### 🤖 AI 公司動態 (OpenAI / Anthropic / Tesla)
> `2027-01-02 11:35:38`

#### Tesla
- [The Worst-Performing "Magnificent Seven" Stock of 2026 Could Be the List's Best in  2027](https://finance.yahoo.com/markets/stocks/articles/worst-performing-magnificent-seven-stock-191501465.html)
- [Tesla Stock Had Its Worst Year Since 2022, Despite Growing Sales. Why?](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-had-worst-since-190851585.html)
- [Tesla faces a looming test that could redefine its future](https://finance.yahoo.com/markets/stocks/articles/tesla-faces-looming-test-could-190300554.html)
- [Robots Will Have “10 Times the Memory” of Today’s Self-Driving Cars, Says Micron’s CEO. That’s Micron’s Next Wave](https://finance.yahoo.com/technology/articles/robots-10-times-memory-today-175632077.html)

### 🔵 Google 動態
> `2027-01-02 11:35:35`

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
> `2027-01-02 11:35:40`

#### Indices
- S&P 500: 7,265.61 ▼1.73%
- 台股加權: 38,835.27 ▼0.62%
- 日經 225: 61,060.46 ▲0.50%

### 🏠 台灣房市
> `2027-01-02 11:36:39`

#### AI 分析
**1. 整體趨勢**
2027年初台灣房市呈「量縮價穩、區域分化」格局：高總價住宅仍有實價支撐（115Q4多筆億級成交、單價站上40萬/㎡），但591掛牌端出現大量「降價割愛」「低於行情」「出價談」字樣，顯示賣方讓利意願升高、買方議價空間擴大。政策面信用管制與房貸緊縮未鬆綁，投資買盤退場，市場由自住剛需主導，成交期拉長。

**2. 值得注意的地區/物件**
- **竹北高鐵特區、華興特區**：掛牌最密集（凌雲、福興一路、興隆路、新光一街），同時出現「降價割愛」「全區最低價」與「稀有釋出金店面」，代表供給壓力與店面租金需求並存，是議價熱區。
- **新莊運動公園周邊、內湖港墘/內科**：捷運+公園+可住可辦的租賃物件活躍，租賃需求穩定，適合收租型布局。
- **台中中區**：藍線捷運完工題材發酵，千萬級別墅/透天為低總價切入點，但需留意舊城區機能與轉手性。
- **高總價大樓（實價115Q4）**：單價26.7萬～47.7萬/㎡、總價1.08～2.16億，顯示蛋黃區豪宅仍有實質成交，但量體小、非市場主流。

**3. 給自住者**
現在是「賣方讓利、買方挑貨」的窗口期：優先鎖定竹北、新莊等供給多、屋主降價意願高的區域，用實價登錄115Q4成交單價往下議5–10%；避開單一建案大量釋出的社區，並確認房貸成數與利率負擔後再出價。

**4. 給投資者**
- 收租型：新莊、內湖「捷運+公園+可住可辦」物件租金穩定，但投報率約2–3%，需精算持有成本。
- 店面型：竹北華興特區金店面稀有釋出可關注，但須查驗人流與租金實價，勿追高。
- 避免：高總價豪宅（流動性差、政策風險高）與台中舊城區低總價透天（轉手性弱）。

**5. 風險提醒**
信用管制未鬆綁、房貸審核趨嚴，槓桿型投資不宜進場；掛牌

#### 591 最新
- [新竹縣竹北市嘉祥五路凌雲面公園視野．高鐵特區．TECHPARK．視野3+1房雙車](https://sale.591.com.tw/sale-detail-21519426.html)
- [新北市新莊區復興路一段149巷運動公園旁溫馨3房大空間🉑捷運騎行約3分鐘](https://rent.591.com.tw/rent-detail-22611410.html)
- [嘉義市西區玉康路日和暖居·玉康116｜202房・新屋首租・大陽台獨洗獨曬](https://rent.591.com.tw/rent-detail-22611409.html)
- [新竹縣竹北市福興一路低於行情屋主大降價🔥台科晶品🔥面河岸無限視野大三房雙車位](https://sale.591.com.tw/sale-detail-21519423.html)
- [新竹縣竹北市新光一街K⭐竹北華興特區⭐1-2樓金店面⭐@社區管理@稀有釋出⭐](https://rent.591.com.tw/rent-detail-22611408.html)
- [台北市內湖區陽光街321巷《美樂》港墘站☆內科旁靜巷☆可住可辦☆含平車☆貓咪友善](https://rent.591.com.tw/rent-detail-22591678.html)
- [台中市中區臺灣大道一段299巷🌟中區別墅🌟遍尋千萬屋~就差我這戶🌟藍線全新完工🌟](https://sale.591.com.tw/sale-detail-21519419.html)
- [新竹縣竹北市興隆路二段降價割愛誠售🔥【春福川玥】2房+平車｜全區最低價！出價談](https://sale.591.com.tw/sale-detail-21519422.html)

#### 實價登錄 (115S4) 近期成交
| 地址 | 類型 | 面積 | 總價 | 單價 |
|---|---|---|---|---|
|  | 住宅大樓(11層含以上有電梯) | 531.2㎡ | 21600萬 | 406604元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 374.4㎡ | 16280萬 | 476674元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 495.3㎡ | 16000萬 | 377754元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 543.2㎡ | 14500萬 | 266937元/㎡ |
|  | 住宅大樓(11層含以上有電梯) | 324.2㎡ | 10800萬 | 372460元/㎡ |

### 📊 Watchlist
> `2027-01-02 11:36:10`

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
- [Nvidia Is Down 28% for 2026. Here's What History Says About the Year After a Down Year. (Hint: It's a Smart Time to Buy)](https://finance.yahoo.com/markets/stocks/articles/nvidia-down-28-2026-heres-032002570.html) — Motley Fool
- [Cathie Wood dumped Nvidia stock for $1 billion tech bet in 2026](https://finance.yahoo.com/markets/stocks/articles/cathie-wood-dumped-nvidia-stock-021700842.html) — TheStreet
- [Microsoft, Costco, and Micron Have Gone Decades Without a Stock Split. Here's the One I Think Goes First.](https://finance.yahoo.com/markets/stocks/articles/microsoft-costco-micron-gone-decades-014101031.html) — Motley Fool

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
- [AMD Was an $11 Stock 10 Years Ago. Here’s What a $1,000 Investment Became](https://finance.yahoo.com/markets/stocks/articles/amd-11-stock-10-years-230749405.html) — 24/7 Wall St.
- [EXCLUSIVE: ‘It’s Been All Nvidia’ — but AI Customers Are Starting to Ask for Alternatives, Cloud CEO Says](https://finance.yahoo.com/technology/ai/articles/exclusive-nvidia-ai-customers-starting-190008788.html) — Benzinga
- [AI Compute Is “Really a Race of Two,” Nvidia and Broadcom, per Gil Luria. So Where Does That Leave AMD?](https://finance.yahoo.com/technology/ai/articles/ai-compute-really-race-two-170715816.html) — TIKR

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
- [Microsoft, Costco, and Micron Have Gone Decades Without a Stock Split. Here's the One I Think Goes First.](https://finance.yahoo.com/markets/stocks/articles/microsoft-costco-micron-gone-decades-014101031.html) — Motley Fool
- [Hochul gives OpenAI, Google and Musk’s SpaceX 72 hours to report AI disasters—but most of the law’s triggers require the damage to be done first](https://finance.yahoo.com/technology/ai/articles/hochul-gives-openai-google-musk-223700172.html) — Fortune
- [Steve Ballmer Was 24 in 1980 When He Told His Parents He Was Leaving Stanford for a Software Company. His Father Asked What Software Was. His Microsoft Stake Is Now Worth About $150 Billion](https://finance.yahoo.com/markets/stocks/articles/steve-ballmer-24-1980-told-222300333.html) — 24/7 Wall St.

##### Google (GOOGL)
| Metric | Value |
|---|---|
| Price | 281.25 ▼0.28% |
| Market Cap | $3.42T |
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
- [Hochul gives OpenAI, Google and Musk’s SpaceX 72 hours to report AI disasters—but most of the law’s triggers require the damage to be done first](https://finance.yahoo.com/technology/ai/articles/hochul-gives-openai-google-musk-223700172.html) — Fortune
- [PFF Charges 0.45% and Yields About 6.4%. Global X’s Preferred Stock ETF Charges 0.23% and Yields About 7.3%](https://finance.yahoo.com/markets/stocks/articles/pff-charges-0-45-yields-223329450.html) — 24/7 Wall St.
- [The Dow Kicked Out Exxon in 2020 and Verizon in 2026. Both Beat Their Replacements](https://finance.yahoo.com/markets/stocks/articles/dow-kicked-exxon-2020-verizon-203213926.html) — 24/7 Wall St.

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
- [1 Reason to Buy Amazon Stock for the New Year](https://finance.yahoo.com/markets/stocks/articles/1-reason-buy-amazon-stock-205001563.html) — Motley Fool
- [The Worst-Performing "Magnificent Seven" Stock of 2026 Could Be the List's Best in  2027](https://finance.yahoo.com/markets/stocks/articles/worst-performing-magnificent-seven-stock-191501465.html) — Motley Fool
- [Here Comes 2027: Analysts Choose 3 Top Picks for the New Year](https://finance.yahoo.com/markets/stocks/articles/comes-2027-analysts-choose-3-190000724.html) — TipRanks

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
- [Hochul gives OpenAI, Google and Musk’s SpaceX 72 hours to report AI disasters—but most of the law’s triggers require the damage to be done first](https://finance.yahoo.com/technology/ai/articles/hochul-gives-openai-google-musk-223700172.html) — Fortune
- [Meta (META) Stock Looks Like A Bargain On Earnings](https://finance.yahoo.com/markets/stocks/articles/meta-meta-stock-looks-bargain-210755065.html) — Simply Wall St.
- [Opinion: “Meta Could Benefit From an AI Bust,” per Dan Niles. Here Are His Other 2027 Picks](https://finance.yahoo.com/technology/ai/articles/opinion-meta-could-benefit-ai-210501612.html) — TIKR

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
- [Opinion: Broadcom, Micron and Nvidia “Should Do Very Well Next Year,” per Bryn Talkington. The Market’s Earnings Growth Lives There](https://finance.yahoo.com/markets/stocks/articles/opinion-broadcom-micron-nvidia-very-183624763.html) — TIKR
- [Oracle and Broadcom line up $15.7 billion bet on OpenAI](https://finance.yahoo.com/technology/ai/articles/oracle-broadcom-line-15-7-183237547.html) — TheStreet
- [AI Compute Is “Really a Race of Two,” Nvidia and Broadcom, per Gil Luria. So Where Does That Leave AMD?](https://finance.yahoo.com/technology/ai/articles/ai-compute-really-race-two-170715816.html) — TIKR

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
- [Axon Made About $1 Billion Before Stock Pay in 2024-2025 and “Pretty Much Nothing” After. Holders Pay in Dilution](https://finance.yahoo.com/markets/stocks/articles/axon-made-1-billion-stock-162141011.html) — TIKR
- [The Nasdaq-100 Just Dumped CoreWeave And Smart Money Quietly Rotated Into Profitable AI Software Instead](https://finance.yahoo.com/markets/stocks/articles/nasdaq-100-just-dumped-coreweave-133702352.html) — 24/7 Wall St.
- [Salesforce's Sales Sped Up While Its Stock Sank](https://finance.yahoo.com/markets/stocks/articles/salesforces-sales-sped-while-stock-125532737.html) — Trefis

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
- [Prediction: SMCI Stock Could Have Another Breakout Year](https://finance.yahoo.com/markets/stocks/articles/prediction-smci-stock-could-another-160428546.html) — 24/7 Wall St.
- [An Nvidia Inspector Was “Paid Off,” a Lawsuit Claims. Super Micro Has More to Lose From It](https://finance.yahoo.com/markets/stocks/articles/nvidia-inspector-paid-off-lawsuit-090018917.html) — TIKR
- [Super Micro Computer (SMCI) Unveiled New AI Storage Hardware, Where Does Fair Value Sit?](https://finance.yahoo.com/markets/stocks/articles/super-micro-computer-smci-unveiled-180701153.html) — Simply Wall St.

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
- [The Worst-Performing "Magnificent Seven" Stock of 2026 Could Be the List's Best in  2027](https://finance.yahoo.com/markets/stocks/articles/worst-performing-magnificent-seven-stock-191501465.html) — Motley Fool
- [Tesla Stock Had Its Worst Year Since 2022, Despite Growing Sales. Why?](https://finance.yahoo.com/markets/stocks/articles/tesla-stock-had-worst-since-190851585.html) — BeInCrypto
- [Tesla faces a looming test that could redefine its future](https://finance.yahoo.com/markets/stocks/articles/tesla-faces-looming-test-could-190300554.html) — TheStreet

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
- [Warren Buffett’s Simple Investing Bet Returned 125.8%. 1 of Wall Street’s Handpicked Funds Managed Just 2.8%](https://finance.yahoo.com/markets/stocks/articles/warren-buffett-simple-investing-bet-140316463.html) — 24/7 Wall St.
- [Is Your Advisor Losing You Money, Or The Market?](https://finance.yahoo.com/markets/stocks/articles/advisor-losing-money-market-133145181.html) — Trefis
- [The Better Anthropic Stock Does, the Longer It May Wait for the S&P 500](https://finance.yahoo.com/markets/stocks/articles/better-anthropic-stock-does-longer-125840177.html) — 24/7 Wall St.

## 🌍 News

### 🌍 World News
> `2027-01-02 11:36:41`

- [Kashmir villagers tell BBC they dug for avalanche survivors for days](https://www.bbc.co.uk/news/articles/cmx22q790zl6o?at_medium=RSS&at_campaign=rss)
- [Inside Havana shipyard targeted by US strikes](https://www.bbc.co.uk/news/videos/c6pww7z5782ko?at_medium=RSS&at_campaign=rss)
- [Cuba says drones targeted in US strikes were for 'defensive' use](https://www.bbc.co.uk/news/articles/c94ggked2rzjo?at_medium=RSS&at_campaign=rss)
- [Israeli attacks kill 20 Palestinians in Gaza, medics and witnesses say](https://www.bbc.co.uk/news/articles/cmzxx0gyj8k0o?at_medium=RSS&at_campaign=rss)
- ['Every step we take is a victory': One year on from deadly Swiss ski resort fire](https://www.bbc.co.uk/news/articles/cmy44k8v3pk1o?at_medium=RSS&at_campaign=rss)
- [Burnham urged alternative to Iran strikes in Trump call, No 10 says](https://www.bbc.co.uk/news/articles/cv4gg681zw37o?at_medium=RSS&at_campaign=rss)
- [In pictures: World rings in new year with spectacular celebrations](https://www.bbc.co.uk/news/articles/crgjj845g0ewo?at_medium=RSS&at_campaign=rss)
- [Truck explosion in New York City injures eight people](https://www.bbc.co.uk/news/articles/ck3008qlzrg3o?at_medium=RSS&at_campaign=rss)

## ✈️ Savings

### 📷 Camera Deals
> `2027-01-02 11:36:50`

#### AI Tips
# 📷 台灣攝影器材購買 & 今日技巧（2027-01-02）

## 【購買優惠】一月採購指南

**通路比較（依你的需求選）：**

| 通路 | 適合買什麼 | 注意事項 |
|---|---|---|
| **PChome 24h** | 公司貨機身/鏡頭、急用 | 刷卡回饋＋PChome 聯名卡常有 3–5%；到貨快但價格非最低 |
| **momo** | 促銷期鏡頭、配件 | 常發折價券（滿萬折千），比價後再下單；注意是否為公司貨 |
| **光華商場（台北）** | 實體試機、議價、水貨 | 現金價可談 3–8% 折扣；**當場驗貨、確認保固卡與發票**，水貨維修風險自負 |
| **日本代購（Bic Camera / Map Camera）** | 日系鏡頭、機身價差大者 | 日圓匯率＋10% 免稅是關鍵；**注意保固為日本國內、無中文介面風險**，機身維修寄回成本高 |
| **二手（DCView、蝦皮、Mobile01 市集）** | 預算有限、停產鏡頭 | 面交必驗：快門數、感光元件入塵（拍白牆 f/16 檢查）、鏡頭黴菌（手電筒側照） |

**一月季節性時機：**
- **農曆年前（1月底～2月初）**：各大通路「年終出清」與「新春加碼」是全年折扣高峰之一，鎖定 **PChome/momo 的「年貨節」檔期**。
- **CES（1月初）後**：新機發表 → **上一代機身/鏡頭降價**，正是撿舊款的好時機（等 2–4 週價格落底）。
- **日本冬季折扣（1月）**：Bic Camera 冬季特賣＋日圓若偏弱，代購價差最大；但**避開農曆年前物流塞車**，1月中前下單較穩。
- 議價

#### r/photomarket
_No posts today_

### 🤿 Dive Gear Deals
> `2027-01-02 11:36:53`

#### AI Tips
# 台灣潛水裝備購買指南（2027年1月）

## 🛒 購買優惠

**實體店（依地區）**
- **台北/新北**：潛水貨倉（品項齊、可試穿）、藍鯨潛水（維修強）、Decathlon 迪卡儂（入門浮潛/輕裝便宜，但專業調節器不建議）
- **台中**：海洋潛水、潛水人（中部老店，調節器保養方便）
- **高雄/墾丁**：墾丁大街多家店（潛季現場比價，但旺季價格硬）、高雄潛水聯盟
- **建議**：先到實體店試穿防寒衣、BCD、面鏡（臉型貼合最重要），再比價線上

**線上/社團**
- **蝦皮/露天**：適合配件（蛙鞋帶、O-ring、防水袋），注意賣家評價與保固
- **Facebook 社團**：「台灣潛水二手裝備交流」「潛水裝備買賣」— 二手調節器/BCD 便宜 30–50%，但**務必要求保養紀錄**，調節器二手需送原廠檢測（約 NT$1,500–3,000）
- **國外網站**（Scubapro/Mares 官網、Diveinn）：價差可達 20–30%，但注意**關稅+運費**，且台灣代理商可能不收水貨維修

**1月季節提示**
- 1月是**台灣潛水淡季**（東北季風強，北部/東北角能見度差、浪大），店家常有**清倉/換季折扣**（防寒衣、輕裝），是撿便宜好時機
- 潛水旺季在**4

#### r/scuba
_No posts today_

### ✈️ Flight Tips
> `2027-01-02 11:36:45`

#### AI Flight Tips — January
# Flight Deals Brief — Departing Taiwan, January 2027

**Japan (Tokyo/Osaka/Sapporo)**
- January is **off-peak** after New Year (Jan 1–3 is peak); mid-Jan onward is cheap. Sapporo is **peak** late Jan–Feb (snow season) — book early.
- Best window: **6–10 weeks** ahead for Tokyo/Osaka; **10–14 weeks** for Sapporo.
- Cheapest: Peach, Tigerair Taiwan, Scoot to Tokyo/Osaka (NT$5,000–8,000 RT); for Sapporo, fly Scoot via Singapore or Peach via Osaka — direct is scarce and pricey.

**Thailand (Bangkok/Chiang Mai)**
- January is **peak** (cool season, Chinese New Year run-up) — prices high, especially Chiang Mai.
- Best window: **8–12 weeks** ahead; last-minute deals are rare in Jan.
- Cheapest: Thai Lion Air, AirAsia, VietJet via Hanoi/Ho Chi Minh (NT$6,000–9,000 RT); Chiang Mai usually needs a BKK connection — book the whole itinerary on one ticket.

**Europe (any major city)**
- January is **off-peak** (post-holiday slump) — best month for Europe deals from Taiwan.
- Best window: **8–14 weeks** ahead; watch for flash sales in early Jan.
- Cheapest: China Airlines/EVA direct to Amsterdam/Frankfurt/Vienna (NT$28,000–35,000 RT); cheaper via Middle East carriers (Emirates, Qatar) or Turkish via Istanbul (NT$22,000–28,000).

**USA (West/East Coast)**
- January is **off-peak** (post-holiday) — good value, especially West Coast.
- Best window: **8–12 weeks** ahead; East Coast needs **10–14 weeks**.
- Cheapest: EVA/China Airlines direct to LAX/SFO/SEA (NT$30,000–38,000 RT); for East Coast, connect via West Coast or use Korean Air/Asiana via Seoul (often NT$28,000–35,000).

**Egypt (Cairo)**
- January is **peak** (mild weather, high season) — book early.
- Best window: **10–16 weeks** ahead; limited routes mean prices climb fast.
- Cheapest: Emirates or Qatar via Dubai/Doha (NT$35,000–45,000 RT); Turkish via Istanbul is often cheapest (NT$30,000–38,000). No direct TPE–CAI flights.

**Australia (Sydney/Melbourne)**
- January is **peak** (summer holidays, Australian Open in Melbourne) — highest prices of the year.
- Best window: **12–16 weeks** ahead; avoid late-Jan Melbourne (Open) unless attending.
- Cheapest: China Airlines/EVA direct to SYD/MEL (NT$28,000–38,000 RT); Scoot via Singapore or AirAsia via KL can save NT$5,000–8,000 but add 6–10 hrs.

**Watch for:** Early-January flash sales (China Airlines, EVA, Scoot "New Year" promos), Thai Lion

## 📚 Learning

### 📚 Learning — Finance
> `2027-01-02 11:36:55`

#### 📚 Today's Concept: Price-to-Book (P/B) Ratio

What it is: The Price-to-Book ratio compares a company's stock price to its book value per share, where book value is total assets minus total liabilities (the accounting net worth on the balance sheet). It answers: are you paying $2 for every $1 of recorded net assets?

Why it matters: It's a quick sanity check for value investors, especially for banks, insurers, and asset-heavy manufacturers where book value roughly reflects real worth. A P/B below 1 can signal a bargain or a value trap.

Example: Company X has $500M in assets and $200M in liabilities, so book value is $300M. With 30M shares outstanding, book value per share is $10. If the stock trades at $15, P/B = 15 / 10 = 1.5. You're paying $1.50 per dollar of net assets.

Rule of thumb: P/B under 1 is only attractive if the assets are real and the business isn't burning cash — check for goodwill bloat, obsolete inventory, or chronic losses; for asset-light software companies, P/B is often meaningless, so lean on P/E or price-to-sales instead.

### 🧩 LeetCode Blind 100
> `2027-01-02 11:36:58`

#### 🧩 Blind 100 — 2. Add Two Numbers [Linked List]
**連結:** https://leetcode.com/problems/add-two-numbers/
> 📅 **Today's Daily Challenge:** #1904 Second Largest Digit in a String [Easy] — Tags: Hash Table, String — https://leetcode.com/problems/second-largest-digit-in-a-string/

**Problem Type:** Linked List traversal + elementary arithmetic (carry propagation)

**Key Insight:** Digits are stored in reverse order, so you can add node-by-node from the head with a running carry — no reversal or extra pass needed. Use a dummy head to avoid special-casing the first node.

**Approach:**
1. Create `dummy = ListNode(0)` and `cur = dummy`, `carry = 0`.
2. Loop while `l1 or l2 or carry`:
   - `x = l1.val if l1 else 0`, `y = l2.val if l2 else 0`
   - `carry, digit = divmod(x + y + carry, 10)`
   - `cur.next = ListNode(digit); cur = cur.next`
   - Advance `l1`, `l2` if not None.
3. Return `dummy.next`.

**Python3 Solution:**
```python
class Solution:
    def addTwoNumbers(self, l1: Optional[ListNode], l2: Optional[ListNode]) -> Optional[ListNode]:
        dummy = cur = ListNode(0)
        carry = 0
        while l1 or l2 or carry:
            x = l1.val if l1 else 0
            y = l2.val if l2 else 0
            carry, digit = divmod(x + y + carry, 10)
            cur.next = ListNode(digit)
            cur = cur.next
            l1 = l1.next if l1 else None
            l2 = l2.next if l2 else None
        return dummy.next
```

**Complexity:** Time O(max(m, n)) | Space O(max(m, n)) for the output list (O(1) extra).

**Blind 100 Note:** Classic linked-list traversal + carry pattern. Teaches dummy-head technique and simultaneous traversal of two lists. Practice: *Add Two Numbers II* (LC 445, forward order — needs stack/reversal), *Add Binary* (LC 67), *Plus One Linked List* (LC 369), *Merge Two Sorted Lists* (LC 21).

**Contest Tips:**
- `divmod` is cleaner and faster than `%` + `//` separately.
- Don't forget the final carry — the `or carry` in the loop condition handles it (e.g., `[9,9] + [1]` → `[0,0,1]`).
- `l1 = l1.next if l1 else None` avoids `AttributeError` on `None.next`.
- Common bug: returning `dummy` instead of `dummy.next`, or forgetting to advance `cur`.
- Inputs are guaranteed non-empty and no leading zeros (except `0` itself), so no special empty-list handling needed.

### 📷 Learning — Photography
> `2027-01-02 11:37:04`

#### 📷 Today's Concept: Gear — Flash Photography: TTL vs Manual Mode

**What it is:** TTL (Through The Lens) lets the flash read the scene and auto-adjust its power for you; Manual mode means you set the flash output yourself and it stays fixed. TTL is automatic, Manual is deliberate.

**Why it matters:** TTL is fast and forgiving for street and event work where light changes constantly. Manual gives you consistent, repeatable results shot-to-shot — essential for portraits and cinematic video where a flickering or shifting flash ruins the look.

**How to apply it:**
1. Start in TTL for run-and-gun street shooting; use flash exposure compensation (usually ±1 to -1.7 EV) to keep highlights from blowing out.
2. Switch to Manual for portraits: set your aperture/ISO for ambient, then dial flash power (1/1 to 1/128) until the subject sits ~1 stop above ambient.
3. Use a light meter or test shots to lock your manual power, then keep distance consistent — moving closer/farther changes exposure.
4. For video, shoot Manual flash only, and keep shutter at 1/50 (for 24p) so flash doesn't cause banding or flicker.
5. Bounce or diffuse (umbrella, softbox, wall) to soften the hard flash look.

**Sony A7C tip:** Enable "Flash Comp." in the Fn menu for quick TTL compensation, and set your flash sync speed to 1/160 (A7C's max) — use HSS only when you need faster shutter for wide apertures in bright light.

**Common mistake:** Leaving TTL on for a portrait series — slight framing or distance changes make the flash power jump between frames, causing inconsistent exposure. Lock to Manual once your look is dialed in.

### 📚 Learning — Tech
> `2027-01-02 11:37:00`

#### 📚 Today's Concept: Blue-Green vs Canary Deployments

**What it is:** Blue-green runs two identical production environments and flips traffic from old (blue) to new (green) all at once, while canary routes a small percentage of traffic to the new version and gradually ramps up. Blue-green is binary cutover; canary is incremental exposure.

**When to use it:** Use blue-green when you need instant rollback and can afford double infrastructure (e.g., a monolith release with a clean DB migration path). Use canary when you want to limit blast radius and observe real traffic metrics before full rollout (e.g., a Kubernetes service where 1% of users hit the new pod first).

**Example:**
```yaml
# Canary: 5% traffic to new version
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
spec:
  http:
  - route:
    - destination: {host: app, subset: v1}
      weight: 95
    - destination: {host: app, subset: v2}
      weight: 5
```
Blue-green equivalent: switch the load balancer's target group from `blue` to `green` in one step.

**Gotcha:** Blue-green isn't "zero risk" — both environments share the database, so schema changes must be backward-compatible or the instant rollback breaks. Canary's trap is insufficient traffic: 1% of low-volume traffic gives no statistical signal, so you're just delaying the same risk.

### 🎬 Learning — YouTube
> `2027-01-02 11:37:06`

#### 🎬 今日主題：生活 — 如何拍「一個人生活」Vlog：獨居 / 自炊 / 日常
**類別：** 生活

**是什麼：** 以第一人稱記錄獨居、自炊與日常作息的 Vlog 類型，重點在「真實感」而非精緻製作。觀眾看的是你的生活節奏與陪伴感。

**為什麼重要：** 這類影片拍攝門檻低、可持續產出，適合剛起步建立更新習慣；但若流水帳無重點，觀眾會快速流失。

**怎麼做：**
1. 用 A7C 固定機位拍「一餐自炊」：側拍爐火＋俯拍食材，各 3-5 秒快切。
2. 每天只拍 3 個「小事件」（煮飯、整理、出門），不要全天跟拍。
3. 開場 5 秒先給結果畫面（成品餐點），再倒敘過程。
4. 用 AI 剪輯工具自動上字幕、去靜音段，你只負責挑片段與配樂。
5. 結尾固定一句「今天這樣過」，建立系列感。

**新手常犯的錯：** 把整段生活原封不動剪進去，節奏拖沓。避免方式：每個鏡頭不超過 5 秒，先寫 3 個關鍵字再開拍。

**延伸 idea：** 「一人份晚餐 × 一週挑戰」——連續 7 天各煮一道單人料理，用 A7C 拍食材特寫＋成品俯拍，剪成 3 分鐘合輯，同時測試你的剪輯流程。
