---
layout: blog-layout.njk
lang: cn
dir: ltr
permalink: "/blog/ai-brief-1216.html"
title: '今日AI简报 — 证明还在天上，股价已经砍半'
description: '清华 Kaiyi Zhang 与 OpenAI Codex 四天发五篇预印本，声称把椭圆曲线离散对数做到 L[1/2]（单带常数 √12）——Lean 只验了「存在某个 c」，作者自述「没有任何部分被人同时检查并理解」；英伟达收 119.18 美元、从 10 月高点腰斩，纽约时报爆闭门听证新料；Google 发 Gemini Decision 2：不写文字只吐分数、$0 输出 token；872 分公开信反对 TRACE Act 给模型下载装实名；Anthropic 联合 OpenAI、Meta 发俄罗斯招工网络报告。机器人：现代 WIA 接 CarbonSix 模仿学习，Walker S2 进韩国产线，Agility Digit 5 定档 CES，赛力斯发 AIROB。'
date: "2026-12-16"
tags: ["AI", "简报", "椭圆曲线", "Gemini", "TRACE Act", "英伟达", "人形机器人"]
---

# 今日AI简报 — 证明还在天上，股价已经砍半

**2026年12月16日**

---

## 📡 数据源A：中文频道动态

### 1. 🔓 Skydive 发布不到一天，开源平替长出一片：Freefall 13,257★，四个仓库都在 12 月 14–15 日建仓

昨天（12 月 14 日）OpenAI 发布 **Skydive**（macOS 上用语音与屏幕操控电脑，本刊 1215 已写）。今天频道 @openclaw1024 推了一个叫 **Freefall** 的开源平替，说「开发者只花 30 分钟」手搓出来、GitHub 已 11,000+ 星：支持语音加屏幕实时操控、可接任意 Agent、可随意换模型（OpenAI / Claude / Gemini / 本地 Ollama）；有 Dry-run、Background、Drive 等模式，默认后台不抢鼠标；只抓变化帧、模型按行吐指令、写一行执行一行；单窗口隐私遮罩、本地语音识别、高危操作先弹窗确认、连按两下 Esc 急停；内置 MCP、有 macOS 安装包与一键脚本。

**先把数核了。** GitHub API（12 月 16 日晚）：`walidboulanouar/freefall` **created_at 2026-12-15T00:03:35Z**，**13,257★**，MIT，Python，README 写明 macOS 14+、**仅 Apple silicon（Intel Mac 不支持）**，DMG 还没签名、首开要在「隐私与安全性」里点「仍要打开」。也就是说它不是「今日开源」，而是 **Skydive 发布后几小时建仓、一天多涨到 1.3 万星**。

**同一波不止一个。** GitHub API 上 12 月 14–15 日建仓的还有：`saadkamal/opensky`（**12-14T22:23Z**，1,620★，JavaScript，MIT）、`lymvista/DeskDive`（**12-15T09:45Z**，240★，Rust，Apache-2.0，自述 16 MB 安装包）、`zicojiao/opendive`（**12-15T09:09Z**，113★，Swift，MIT）；HN 上还出现过 `nafisfaysal/OpenSkydive`。**最早的一个（Opensky）比 Freefall 还早约一个半小时**。

**校准。** ① 「30 分钟」是频道说法，**Freefall 的 README 里没有**，也找不到可核的时间戳；② 这些都是**社区复刻/逆向同类产品**，不是 OpenAI 发布的东西，能力取决于你接的模型与权限；③ 值得记的是形态：**Skydive 把「语音 + 屏幕」做成了一个产品，24 小时内它变成了一个开源品类**——连 README 里都在比「快判用 Decisions API 736 ms，对比首字 2,619 ms」（单次，非基准）。

🔗 https://github.com/walidboulanouar/freefall ｜ https://github.com/saadkamal/opensky

---

## 🌍 数据源B：国际AI要闻

### 1. 🧮 四天五篇、Codex 参与、没有一处被人读懂：清华 Kaiyi Zhang 声称把椭圆曲线离散对数做到 L[1/2]

**先把这条接回上周的链。** 12 月 3 日以来本刊一直在写「某个现用密码被破」的传闻线：NSA 的含糊建议 → Schneier 从排除项反推出 ECC 家族 → 12 月 14 日 Bernstein 与 Lange 说那个「2^86 次运算的机器」是 2012 年论文里的旧机器（1215 已写）。**12 月 13–16 日，清华大学的 Kaiyi Zhang 在 GitHub（`kzoacn/math`）连发五篇预印本**，把离散对数这条路从有限域一路推到椭圆曲线：

- **12-13（v2.4，12-16）《Deterministic discrete logarithms in finite fields via lattice Gaussian sums》**：有限域 F_q^× 上的确定性经典算法，**L_q[1/2, 2√6]** 位运算、**(log q)^O(1)** 工作位。
- **12-14（v1.3，12-16）《A deterministic polynomial-time algorithm for discrete logarithms in binary fields》**：F_{2^n}^× 上**确定性多项式时间**——含预处理 **Õ(n^14) 时间、Õ(n^9) 空间**，117 页，声称在 Lean 4 里证了正确性与多项式时间。
- **12-15《A deterministic subexponential algorithm for elliptic curve discrete logarithms》**：球面 / theta 方法，**多带机**，同一个主常数、空间界更小。
- **12-16《A machine-checked subexponential algorithm for elliptic curve discrete logarithms》**（29 页）：定理 1.1 —— **存在绝对常数 c>0**，固定确定性**单带机**在最坏情况下以 **L_q[1/2, c]** 位时间求解 ECDLP；**完整 Lean 4 证明**（规格 + 总定理）。
- **12-16《Elliptic Curve Discrete Logarithms in L[1/2] Time》**（37 页）：定理 1.2 —— 同输入输出与单带计时约定下可取 **c = √12 ≈ 3.4641**；数学证明在第 3–10 节与附录 A、**「仍待人工审阅」**；Lean 附件只在显式假设下核了若干推论，**「这个常数的完整算法没有端到端形式化验证」**。

**比的是什么。** 论文第 1.3 节列出此前最好结果：素数域上，已知点的阶时 Akshima 等给期望时间 2^{O(b/(log b)^{1/4})}、Kaarelson 给 p^{2/h+o(1)}、Liu–Zhang–Ren 在张量收缩假设下给确定性 2^{O(b/√(log log b))}；Diem 与 Semaev 的结果只覆盖某些扩域或依赖启发式。论文原话是：**「上述界都达不到 L[1/2] 的速率」**；并且因为算法全程用点坐标，**Shoup 的通用群下界不适用**。参照系是通用做法 Pollard rho 的 ~√q（即 L[1, 1/2]）；这里 b = ⌈log₂ q⌉ 时 L[1/2] 写成 2^{O(√(b log b))}。

**作者自己写的限定，要整段照抄。** 「Kaiyi Zhang 设定研究目标；**OpenAI Codex 在设计、推导、形式化、有限测试与写作上贡献重大**；文稿**主要由 AI 生成**；截至本版，**没有任何部分被人同时检查并理解**（no part of the work has been both checked and understood by a human）。」12-15 那篇的措辞一模一样，并自称**「一份等待独立审阅的拟议证明」**。论文自己还写了两句：**「两个时间界都不预示实际交叉点」**；**√12 不能直接填进已公开的 Lean 机器定理**（那条 Lean 证的是「存在某个 c」，不是 √12）。

**HN 上没人当笑话（item 50914594，约 130 分，12-16）。** 密码学者 **tptacek** 的评论被顶在最前：**「所有人都在认真对待这篇论文。还没有人知道这算不算 The Attack。」** 他的读法值得记全：L[1/2, c] 意味着攻击是**次指数**；c = √12 这个写进仓库的界**对真实曲线仍不可行**（与 rho 的交叉点超出任何可行算力，也超出我们在用曲线的强度）；但它**不是 index calculus、也不是把目标曲线搬到别的群**，而是「一个除离散对数以外处处塌缩的函数，再用格方法分块搜索」——密码分析里的经典套路，只是数学复杂得多。他还给了一句冷水：**「考虑到这一点，加上 Lean 似乎确实过了，我认为 c = √12 是一个稳固界的信心很低。对 j 不变量为 0 的曲线（比如 secp256k1），界据称是 c = √6。也许所有曲线都会是 √6，也许更低。在 c = 2 时，我们说的是只有 RSA-1024 强度的曲线。」** 另有评论者按 L_N(1/2, √6)、N = 2^256 估出 log₂ ≈ 107 位——**这是读者估算，不是论文数字**；评论区还贴出作者的博士生导师、前 IACR 编委会成员 **Yu Yu** 在 X 上转发该文的截图，以及作者自称用的是公开的 **Astra 6.3**（随后被封）——均为**转述**。

**校准。** 三层要分开：① **机器核验的是「存在某个 c」**（定理 1.1，Lean 4 全过）；② **√12 这个具体的界只有纸笔证明、待人工审阅**（定理 1.2）；③ **两者都不等于它已经把 P-256 / secp256k1 破了**——论文自己说不预示实用交叉点，HN 上也只说「如果这个方向被继续压常数」。与 1203–1215 的链合起来：NSA 的放话 → 各家反推 → Bernstein/Lange 指认旧机器 → 现在是一个 AI 主导的新方向。**下一格不是「谁再发一篇」，而是有没有独立的人把定理 1.2 的 37 页读完、把常数压到离实用更近。**

🔗 https://github.com/kzoacn/math/tree/main/preprints/Elliptic-Curve-Discrete-Logarithms-in-L-half-Time-December-16-2026 ｜ https://news.ycombinator.com/item?id=50914594

### 2. 📉 英伟达收 119.18 美元、从 10 月高点腰斩，跌回复职前；纽约时报：闭门听证里承认与更多外籍女性有性关系

**价格。** 12 月 15 日（周二）CNBC：英伟达再跌 **3.6%**，收 **119.18 美元**，**2025 年 5 月以来最低收盘**；已低于 11 月 20 日的 **125.53 美元**（复职公告前最后一个交易日），把 11 月 23 日复职消息带来的 **+31%** 全部吐回去。Bloomberg 同日写**「从历史高点跌了 50%」**，FT 标题是《Nvidia stock halves from October's record high》——**「腰斩」是从 10 月的历史高点算**，不是从复职前算（从复职前算是 −5% 左右）。

**证词。** 纽约时报 12-15（Bloomberg 12-16 跟进）：黄仁勋在上周的国会**闭门**听证中承认，**与比此前承认更多的外籍女性有性关系**，其中至少一名是**身在台湾**的女性（据熟悉其陈述的人）。另一条来自纽约时报 12-14、CNBC 转述：**国家情报总监 Jay Clayton** 与**副总统万斯的国安顾问 Cliff Sims** 在董事会复职前「帮他背书」——Clayton 把董事会外部律师（Cooley 的 Patrick E. Gibbs）介绍给 Sims，Sims 说黄不构成国安威胁、当时也不在司法部调查中。

**同一天的两笔账。** FT：**英伟达给亚马逊最长一年付款期**（Bloomberg 转述，标题口径）；FT 12-16 标题：**甲骨文因美国收紧 AI 芯片出口规则要向客户退款 133 亿美元**（付费墙，仅标题口径）。背景是 1215 已写的**英伟达暂停向中国出货合规版芯片**（L20、RTX Pro 5000、6000D，并取消 12 月 RTX Pro 5500 小批量）。

**校准。** ① 「腰斩」是**从 10 月高点**算，别和「复职以来」混在一起；② Bloomberg 的归因措辞是「围绕公司的戏剧与对黄仁勋的审视」，**没有单一因果**；③ 纽约时报的细节来自**闭门听证的知情人士**，不是公开证词记录，黄本人未就此公开回应；④ 亚马逊账期与甲骨文两条是**标题口径**，正文未取。

🔗 https://www.cnbc.com/2026/12/15/nvidia-stock-jensen-huang-return.html ｜ https://www.nytimes.com/2026/12/15/us/politics/nvidia-chief-affairs-testimony.html

### 3. 🎯 Gemini Decision 2：不写字、只吐分数——输出 token 免费，120–170 ms，一个月跑了 300 亿次决策

12 月 15 日 Google 发布 **Gemini Decision 2**。它不是会写字的模型：**输入**（文本、图像、音频、视频、PDF）加**固定问题**，**一步直接返回每个选项的概率分数**——同一条输入上可以一次问**几百个**是/否、多选或评分标准（rubric）问题，毫秒级返回。关键数字：**在 Artificial Analysis 的 Decision Index 上以 79 分并列第一**（比 Decision 1 高 13 分）；**端到端 API 延迟 120–170 ms**；**每 100 万输入 token $0.10、输出 token $0**（与一代同价）；上下文 **256K**；今天起在 **Google AI Studio** 可用，**Gemini for business 公开预览**。Google 说自**上个月** Decisions API 上线以来，内部与外部开发者已通过它跑了**超过 300 亿次决策**。

**五个实际提速点**（Google 自列）：256K 的长文档 / 长对话合规与评分检查；图像与视频判断（智能体点击前先核屏幕状态、直接给视频帧打分）；知识密集任务（AA-Omniscience-Decision、MMLU-Pro）；**智能体路由与工具选择**；单请求内重排 RAG 候选。

**同一天另一篇：Gemini 4 做科学。** Google DeepMind 12-15 的案例集里，斯坦福物理学家、访问 DeepMind 的 **Patrick Hayden** 与 Antigravity 里的 Gemini 一起给出一族显式的 **3D 局部量子模型**，同时扛热噪声与小扰动，**并在 Lean 4 里形式化了证明**，预印本 **arXiv 2611.21749**（**尚未同行评审**）——Google 的说法是首次证明**3D 被动量子存储**在数学上可能（1990 年代以来已知 4 维可以、3 维不行）。同篇还有：Gemini 智能体群在 **CASP17** 的 15 个新结构上，把 AlphaFold 3 的平均 **TM-score 从 0.66 提到 0.84**、「接近实验精度（≥0.90）」的靶标从 5 个到 10 个；设计并湿实验测了 **800+ 个酶**，约 300 个细菌 Rubisco 设计里约**三分之一**比天然酶快（最高 **1.37×**）；免费访问试点已有 **10,000+ 研究者**。

**校准。** ① Decision 2 是**评分 API 不是聊天模型**，写不出文字——它站的是智能体的「判官 / 路由」层；同一天 Source A 的 Freefall README 里就在测 **OpenAI 的 Decisions API**（一次截图上五个判断 736 ms，对比 Responses API 首字 2,619 ms，单次、非基准），说明这条产品线不止一家。② 79 分是 Google 自己引用的第三方指数，五个提速点也是 Google 自评。③ 量子存储那条：**预印本、未同行评审；Lean 4 验的是形式化后的命题**——「机器核验」与「语句忠实」仍要分开写，和本刊 11 月底以来 AI 数学的阶梯一致。

🔗 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/ ｜ https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-4-accelerating-science/

### 4. 🪪 872 分的致国会公开信：反对 TRACE Act 给「下载外国模型」装实名，签名里有 Andrew Ng、Clem Delangue、Percy Liang

**这封信 12 月 12 日就挂出来了（页面元数据 12-12、12-13 更新），到 12 月 16 日才在 HN 被顶到 872 分。** 发起方是旧金山的 **Open Intelligence Foundation**（501(c)(3)），标题《Protect Open Models. Protect Free Speech. Protect American Innovation.》，开头两句是「**知识不是违禁品。代码是表达。**」

**它反对什么。** 信里点名 **TRACE Act（H.R. 11301）**——本刊 1212 已写过它要求平台对上传 / 下载「受关注外国实体」模型及**衍生**（微调、蒸馏、合并、量化）的用户**做实名登记**（平台最高 $50K、用户最高 $10K 罚则、30 天泄露通知）——信里说这等于「让平台收集上传或下载指定外国来源 AI 模型及其衍生品者的个人身份信息，并把身份与所访问的模型连成记录」。它还列了同在推进的 Ban Artificial Superintelligence Act、SAFE AI Act、MONITOR Act、RSI Safety Act、半导体出口限制、Remote Access Security Act 与商务部新规。

**五条诉求**：以现有形式否决 TRACE Act（去掉对合法访问与发布公开模型的强制身份登记）；保护第一修正案（含「计算表达」、知识隐私、匿名科学探究）；保留开源 / 开放权重（学习、修改、分发、独立运行）；防止监管俘获；按证据、成比例监管。法律先例引了 **Lamont v. Postmaster General（1965，收外国政治刊物不得设行政门槛）、Bernstein v. 国务院（1996）与 Junger v. Daley（2000，源代码属受保护表达）、Sorrell v. IMS Health（2011）、McIntyre v. Ohio Elections Commission（1995，匿名表达）**。

**签名名单（页面按页列出，前几页可见）**：Andrew Ng（Learn Vector CEO）、Ion Stoica（UC Berkeley）、Clem Delangue（Hugging Face CEO）、David Heinemeier Hansson、Sebastian Raschka、Eric S. Raymond、Matei Zaharia、Percy Liang（斯坦福）、Martin Casado（a16z）、Jennifer Chayes、Bryan Catanzaro 与 Justin Boitano（英伟达）、Anima Anandkumar（Caltech）、Daniel Han（Unsloth）、Joseph Spisak（Google / PyTorch 维护者）、Sara Hooker（Adaption）、Illia Polosukhin（NEAR）、Emad Mostaque、David Kanter（MLCommons）、Stella Biderman（EleutherAI）、Talia Ringer（UIUC）等；机构栏注明「仅为标识，不代表所在机构背书」。发起方执行主任为 Matt White。

**校准。** ① 这是**一个倡导组织的公开信与请愿**，不是立法进展；② 日期要写对：**信 12-12 上线、12-16 才被 HN 顶起**，别写成「今日发布」；③ HN 评论里有人当时看到「签名者是空的」——页面被流量压到 503，名单是动态加载的；④ 新的事实不是论点（实名制与第一修正案之争早已有之），而是**开源这一侧第一次把「名单 + 宪法判例 + 五条诉求」摆成一份可签的文件**。

🔗 https://openintelligence.foundation/protect-open-models/ ｜ https://news.ycombinator.com/item?id=50913048

### 5. 🕵️ Anthropic、OpenAI、Meta 同日各发一份报告：同一个招工网络把 Claude 当后台，至少 15 人已被送到俄罗斯

12 月 15 日，Anthropic 发布威胁情报报告 **GTG-23003**《Disrupting the use of Claude in a deceptive recruitment operation for Russia's war in Ukraine》——**同一篇里带 Meta 撰写的章节，OpenAI 同日发自己的报告**，三家各看到自己平台上的那一块。

**操作本身。** Anthropic 说 2026 年 9 月自动系统标记了一个违规账号，封禁时它已活跃约**三个半月**；追下去发现它是**至少 12 个账号**中的一个，背后是一个**至少 52 人**的团队，在一家注册在莫斯科的软件公司名下（调查认定是招工业务的前台）。目标人群是**津巴布韦、刚果（金）、厄瓜多尔**等低收入国家的经济困难求职者；以「非战斗岗位」（司机、水管工、技术员）招工，承诺**一次性约 $15,000 + 月薪约 $2,500**——Anthropic 说按它看到的记录，**这笔一次性款从未打算全额支付**，人到俄罗斯是要被编入前线部队的；Anthropic 称有证据表明**至少 15 人已经抵达俄罗斯**。

**Claude 是「后台」。** 用来写、维护追踪招聘全流程的软件；起草招聘话术；**规划绕路的行程**（从本国到俄罗斯而掩盖目的地）；做工资表、日报和绩效看板；还让 Claude 写了一个**监控招募对象位置、能读通话记录和短信的手机 App**——新兵在 App 里签文件，授权对方使用一个到俄后以自己名义开的俄罗斯银行账户并从中扣费。Meta 那侧：Facebook / Instagram / Threads / WhatsApp 上冒充招聘、签证与安置中介，把人引到网站和 Telegram，中途从 **OneClickVisa 改名 ReloCare**；Meta 说已清掉该网络并封了相关 WhatsApp 账号。Anthropic 说 Claude 拒绝过其中一些请求（比如伪造银行流水、抄官方旅行凭证），但**逐条看都像家小软件公司的日常**，合起来才看得出。处置：封号、新检测方法、把「欺骗性招聘」单列为一类执法，并公开 IoC 与 YARA 规则。

**校准。** ① 「12 个账号」「52 人」「15 人已抵达」都是 **Anthropic 自己调查的数字**，不是第三方核验；② Anthropic 自己也写「没有一家公司能看见全貌」——这份报告的价值正在于**三家竞争者同一天把各自那一块拼出来**，而不是任何一家单独的证据链；③ 「Claude 拒绝过部分请求」与「整体上帮着跑了后台」并不矛盾，**按任务拆开看全是普通工作**，这正是报告想说的检测难点。

🔗 https://www.anthropic.com/news/disrupting-deceptive-recruitment-russia

---

## 🤖 数据源C：人形机器人

### 1. 🇰🇷 韩国工厂同周两条：现代 WIA 把机器人接上 CarbonSix 的模仿学习套件；Bigwave 让宇树 Walker S2 去管凸轮轴校直机

**现代 WIA × CarbonSix（12-16）。** 现代汽车集团旗下做工业与协作机器人的**现代 WIA** 把自家机器人平台接上了 **CarbonSix**（旧金山 + 首尔初创）的模仿学习系统 **SigmaKit**——不再靠手写运动程序，而是从**人演示与车间数据**学动作。两家在现代 WIA 位于首尔以南**义王（Uiwang）**的研究设施建了联合测试台：技术集成已完成，**现在才开始验证**（测性能、稳定性、工艺适配、采数据训模型）。目标工艺四类：形状 / 位置不一的零件、频繁换型的高混线、靠老师傅「手感」的重复人工、过去要专机重工程才能自动化的工序。演示里：机械臂给合金轮毂**撕保护膜**；现代 WIA 的双臂 **H-Motion 移动拣选机器人**做连接器任务。现代 WIA 是**波士顿动力的兄弟公司**；**双方没公布涉及哪些机器人、交易金额、时间表**，量产项目要等客户演示与商业可行性评审。

**Bigwave Robotics × 宇树 Walker S2（12-15）。** 韩国系统集成商 **Bigwave** 把一台**宇树 Walker S2** 放上发动机零件**校直线**：从进料口抓凸轮轴放进校直机，**走约 10 米**到出料口把成品逐件码到料车上，再走回进料口开始下一轮；它不是另加一套控制，而是通过 Bigwave 的 **SOLlink** 给校直机的 **PLC** 发启动信号——**校直机本身保留**。训练上，行走用强化学习、抓取用模仿学习，都在仿真里的 **Hyper Foundry** 平台（Bigwave 称已与英伟达的机器人仿真与训练工具集成）上跑。这条线 **11 月 24 日**在韩国首发、**12 月 11 日**发英文版，本月放出视频《Humanoid at Work》；CTO **Junbong Song** 说双足人形与产线设备深度联动「**在韩国是第一次**，在全球机器人厂商里也极罕见」。**零件厂名字、试运行时长、节拍、成功率都没公布。**

**校准。** 两条都是**公告与产线试运行**，不是量产数据：现代 WIA 的交易金额与时间表未披露，Bigwave 的成功率与节拍未披露，「韩国第一次」是 Bigwave 自己的说法。值得记的共同点：**两家都把「模仿学习 / 仿真训练 + 与现有产线设备对接」当成落地路径**——不换机器、先接控制系统，和 1213 写的宇树「把技能写成文件」是同一方向的不同做法。

🔗 https://www.humanoidsdaily.com/news/hyundai-wia-carbonsix-sigmakit-imitation-learning-testbed ｜ https://www.humanoidsdaily.com/news/bigwave-robotics-ubtech-walker-s2-korea-engine-parts-line

### 2. 🚀 Agility 定档：Digit 5 第一次公开露面是 CES 2027 的 1 月 6 日，带去的还是原型机

12 月 15 日 Agility 宣布：**Digit 5 的世界首秀在 CES 2027**（1 月 6 日 10:30 PT，拉斯维加斯会展中心北馆 10502 展位），现场演示到 1 月 9 日；**带去的是一台原型机**。量产节奏没变：**2027 年上半年早期访问、2027 年底全面上市**。客户侧新增**三家**进入**付费制造项目**的企业（汽车、汽车技术、消费产品），加上已点名的 GXO、舍弗勒、丰田加拿大、AGCO。首秀还有一场安全主题座谈：Agility CTO **Pras Velagapudi**、英伟达 **Deepu Talla**、FORT Robotics CEO **Samuel Reeves**、Synapticon CEO **Simon Fischinger**。

**为什么值得等这一面。** Digit 5 是 **9 月**发布的：**50 磅（22.7 kg）负载、9 分钟充电**、一套让它能比 Digit 4 更贴近人工作的安全系统；已拿到 CES 2027 创新奖机器人、供应链与物流两个类别 honoree。9 月那条发布片**大部分是 CG**；**12 月 15 日的 56 秒预告**里第一次有了实机短镜头——一只青绿色的 Digit 5 在围栏测试区蹲下站起、腿在厂房地面行走、夹爪与手臂特写。**CES 是公司与客户之外的人第一次能亲眼看到它动。**

**校准。** ① 展的是**原型机**，不是量产件；② 「三家新付费客户」没有名字、金额或规模；③ 「早期访问 H1 2027 / 全面上市 2027 年底」是目标不是承诺；④ 预告片里的实机镜头很短，**能确认的是「有实体机在动」，不能确认的是多稳、多快、多耐用**。

🔗 https://www.humanoidsdaily.com/news/agility-digit-5-ces-2027-world-premiere

### 3. 🐕 赛力斯发机器人品牌 AIROB：周四首发消费级四足 Brio，还称人形已在自家工厂干活

**赛力斯（Seres，与华为合造 AITO 的车企）**发布机器人品牌 **AIROB**（Ai + Robot，周一宣布），覆盖工业、服务与消费机器人。首款消费级产品是四足 **Brio**，**12 月 17 日**在**字节火山引擎 FORCE 大会**（上海世博中心）首发；**规格、价格、交付时间都没给**。品牌微博还亮了三台：**R11**（面向交互与场馆服务的人形）、**W11**（轮式双臂，分拣、装配、上下料）、**D20**（轮足，园区 / 展厅巡逻、导览、巡检）。更早的铺垫是 6 月 15 日副总裁**康波**的人形 **Xiaosai** 视频（带演员黄渤逛工厂），以及 2025 年 10 月与火山引擎的具身智能合作。

**它自称的进度。** 依据 CnEVPost 与 Pandaily：赛力斯说 **AIROB 的人形已进入「赛力斯超级工厂」连续干真实生产任务**，把数据反馈给下一代——**这是公司口径，没给台数、任务与运行时长**。

**校准。** 品牌发布 + 预告，**没有参数也没价格**；「已在工厂干活」是**公司自述、无数字**；真正的检验在 12 月 17 日：四足是拥挤赛道，**车厂给的价格与售后承诺比任何工厂视频都说明问题**。

🔗 https://www.humanoidsdaily.com/news/seres-airob-robotics-brand-brio-quadruped

---

## 📊 今日小结

| 领域 | 热点 |
|------|------|
| 🧮 **最热** | 清华 Kaiyi Zhang + OpenAI Codex 四天五篇：ECDLP 声称 L[1/2]（单带常数 √12）；Lean 只验「存在某个 c」；作者写「没有任何部分被人同时检查并理解」 |
| 📉 **市场** | 英伟达收 $119.18、从 10 月高点腰斩、跌回复职前；NYT 闭门听证承认更多外籍性关系；FT：给亚马逊一年账期、甲骨文退 133 亿美元 |
| 🎯 **模型** | Gemini Decision 2：不写字只吐分数，79 分并列第一、120–170 ms、$0 输出 token、一个月 300 亿次决策 |
| 🪪 **政策** | 872 分致国会公开信：反对 TRACE Act 实名下载，Andrew Ng、Clem Delangue、Percy Liang 等在列 |
| 🕵️ **安全** | Anthropic + OpenAI + Meta 同日发同一俄罗斯招工网络报告：12+ 账号、52 人、至少 15 人抵俄 |
| 🤖 **机器人** | 现代 WIA × CarbonSix 模仿学习测试台；Bigwave 用 Walker S2 管校直线；Agility Digit 5 定档 CES 1-6；赛力斯 AIROB 周四首秀 Brio |

**今天最重的东西是一条「界」，而且是一条没人读懂的界。** 12 月 13 日到 16 日，清华大学 Kaiyi Zhang 在 GitHub 上连发五篇预印本，把离散对数从有限域推到椭圆曲线，最后两篇声称 **ECDLP 可在 L[1/2] 时间**（单带、常数可到 √12）——如果成立，这是椭圆曲线密码学少见的渐进突破：素数域上此前最好的界都还没到 L[1/2] 的速率。但每一篇都写着同一句：**主要由 AI 生成（OpenAI Codex 深度参与），没有任何部分被人同时检查并理解**；论文自己还说「两个时间界都不预示实际交叉点」。HN 上的密码学者认真对待它，同时提醒 √12 只是当前上界、j=0 曲线可能只有 √6——**「如果到 c = 2，那些曲线只有 RSA-1024 的强度」**。这正好接在 1215 那条线后面：Bernstein 与 Lange 刚说「那个 2^86 的机器是 2012 年的旧东西」，第二天就出现了一篇界更小、也还不可行的新方向。

**另一头是账面在兑现「审视」的代价。** 英伟达收 119.18 美元，从 10 月高点腰斩、跌回 11 月 23 日复职消息之前；同一天纽约时报写出闭门听证里「更多外籍女性」的新料，以及情报总监与副总统国安顾问在复职前给董事会的背书。这是 1203 以来那条「董事会—白宫—证词」长链的又一步，只是这次**价格第一次把故事讲得比文件更直白**。

**校准三句。** ① ECDLP 那条：**Lean 过的是「存在某个 c」，√12 是待审的纸笔证明**，两者都不等于 P-256 被破；② 「腰斩」从 10 月高点算，不是从复职前；③ Gemini Decision 2 的 79 分与五个提速点是 Google 自述 / 自引，而量子存储那条是**未同行评审的预印本**，Lean 4 验的是形式化命题。

**接下来：** 有没有独立的人把定理 1.2 的 37 页读完、把常数压到离实用更近（以及那个 12-14 的「二进制域多项式时间」会招来什么样的复核）；英伟达周四参议院银行委员会的出口管制听证（商务部长 Lutnick 作证）；TRACE Act 在国会的下一步与公开信的签名总数；Decision 模型这条产品线（Google 与 OpenAI 各自有 Decisions API）会不会成为智能体栈的默认「判官层」；CES 1 月 6 日 Agility 原型机的实机演示；CarbonSix 与现代 WIA、Bigwave 与 Walker S2 的试运行**数据**——成功率、节拍、跑了多久，一个都还没给。
