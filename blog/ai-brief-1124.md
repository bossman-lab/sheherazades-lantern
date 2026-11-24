---
layout: blog-layout.njk
lang: cn
dir: ltr
permalink: "/blog/ai-brief-1124.html"
title: "今日AI简报 — Claude 证出 VP≠VNP，OpenAI 同日交出自己的证明"
description: "Anthropic 放出由内部 Claude 模型发现、AI 撰写并经 Lean 4 校验的 VP≠VNP 证明（每域成立、不触及 P vs NP），OpenAI 同日发布独立证明与 Lean 代码，第三方补上「语句是否忠实」的桥；黄仁勋在白宫介入下复职，Nvidia 盘中涨 33%；Anthropic 推出把合并审批交给 agent 的 Claude Ship；OpenAI 与 Cisco 开源 eBPF 运行时 Shirudo；宇树涨停与蚂蚁领投的 Simplexity。"
date: "2026-11-24"
tags: ["AI", "简报", "计算复杂性", "Anthropic", "Nvidia", "机器人"]
---

# 今日AI简报 — Claude 证出 VP≠VNP，OpenAI 同日交出自己的证明

**2026年11月24日**

---

## 🌍 数据源B：国际AI要闻

### 1. 🧮 Claude 证出 VP≠VNP，OpenAI 同一天交了自己的证明，第三方又把「语句对不对」补上了

11 月 23 日，Anthropic 在 GitHub 放出 70 页的《VP ≠ VNP over every field》，作者一栏写的是 **Claude (Anthropic)**。README 说得很直接：**结果由一个内部研究版 Claude 模型发现，论文与 Lean 4 形式化都由 AI 模型撰写，且没有人类数学家检查过这份证明**。同一天，OpenAI 也发布了 30 页的《VP and VNP are different》，附带的 Lean 证明在自己的仓库里（`lean/OAI/Computability/VPVNP/ClassSeparation.lean`）。两家独立撞在同一天、同一道题上。

结论是什么：**对任意特征的域**，算一个 m×m 矩阵的 permanent（特征 2 除外）或 Hamiltonian cycle 多项式的算术电路，门数都超过 **m^{c(log m)^{1/3}}**，即 **2^Ω((log m)^{4/3})**——超多项式下界，于是 **VP 是 VNP 的真子集，且 VNP 连 VP 的闭包（border VP）都进不去**。作为对照：此前一般算术电路（不限深度、不限常数、允许相消）对显式多项式的下界，最好只到 **Ω(n log d)** 量级（Strassen、Baur–Strassen）；这一步直接跨到超多项式。但作者强调的边界同样重要：**这不解决 P vs NP**——算术电路要对域及其扩域的所有元素成立，不能搬到布尔电路；最高上界仍是 2^O(m) 的指数级，所以下界离紧还很远；特征 2 下 permanent 与 determinant 重合，那条结论自然失效。

OpenAI 那份的界稍弱（**exp(Ω((log n)^{5/4}))**，同样只针对 border 电路、对每个域成立），但把推论写得更狠：除了 HC 多项式和特征≠2 的 permanent，还给出 **determinantal complexity** 版本——足够大的 padded permanent 不在 determinant 的 orbit closure 里，也就是几何复杂性理论（Mulmuley–Sohoni）瞄的那句话。两份的技术路线不同：Anthropic 走张量、「价格即距离」与非正曲率，把论证分成 contracting / flat 两种情形；OpenAI 的办法是拿两种硬度对赌——张量网络在欧氏空间里的刚性，和在「线预算」内重放退化非一致电路的计算能力。Anthropic 的论文还引用了 OpenAI 今年那份三次方 determinantal 下界手稿，说明两家在这一带已经咬了很久。

验证到哪一步，是这条新闻最该看清的地方。**Lean 只保证证明合法，不保证 `Statement.lean` 写的就是论文声称的那句话**——这个缺口 Anthropic 自己写在 README 里。11 月 24 日凌晨，第三方补上了：`2opremio/vp-vnp-statement-check` **不读原仓库**、直接按 Valiant 1979 与 Bürgisser 的教科书重述命题，再证原定理蕴含这些重述命题，Comparator 在 Lean 内核和第二个独立内核 nanoda 里都过了。桥是单向的（原定理 ⇒ 重述命题），方向上正好是需要的那个。

**保留：** 两份都是 GitHub 上的 research artifact，未经同行评审；「没有人类数学家检查过」是 Anthropic 自述；OpenAI 未说明论文是否也由模型发现；Anthropic 有一条编号结论（determinantal complexity 的推论）没有形式化。按 1121、1122 两期立的阶梯，这条现在的位置是：**声称 → 形式化 → 独立语句核验**都齐了，**可读化（人能读懂的证明思路）还没有**。🔗 https://github.com/anthropics/formal-math/tree/main/vp-vnp ｜ https://github.com/openai/math/tree/main/preprints/VP-and-VNP-are-different-November-23-2026 ｜ https://github.com/2opremio/vp-vnp-statement-check

### 2. 🏛️ 黄仁勋复职：董事会称收到「美国政府高层」意见，特朗普说「这个交易是我做的」

11 月 23 日，Nvidia 董事会**一致决定**让 11 天前辞职的黄仁勋复任总裁、CEO 与董事，即刻生效；股价盘中最高涨 **33%** 至 **167.20 美元**，市值回到约 **3.91 万亿美元**，补回近 1 万亿。黄仁勋回到办公室时员工起立鼓掌，他的第一句话是「谢谢大家给我第二次机会，第二次我会当个更好的 CEO」。

程序上最值得记的是那句声明：董事会称**收到「美国政府高层」的意见**，据此确信复职「不构成国家安全风险」；特朗普对 CNBC 直说「**I made the deal**」，NYT 报道他周末让副总统万斯协助董事会拿到「它需要的保证」。国会这边立刻炸开：共和党众议员 Don Bacon（众议院网络与信息技术小组委员会主席）说「无法理解为什么要把这个人请回来……在我看来这是品格上的失败」；黄仁勋 **12 月 1 日**先闭门见三个众议院委员会，**12 月 3 日**出席参议院银行委员会公开听证。1117 那期写的是「董事会公开排除他回归并设国家安全委员会」，今天这一格正好翻转——从排除到复职，且是**带政府背书的复职**，所以它领这条线，而不是重复。**保留：** 股价与市值为当日盘中口径。🔗 https://www.cnbc.com/2026/11/23/nvidia-jensen-huang-congress-trump.html ｜ https://www.theverge.com/tech/1040487/nvidia-ceo-jensen-huang-staff-applauds-return ｜ https://www.cnbctv18.com/market/nvidia-stock-gains-nearly-usd1-trillion-in-market-value-as-jensen-huang-returns-as-ceo-shares-surge-33-20040244.htm

### 3. 🚢 Anthropic 推出 Claude Ship：把「这个 PR 能不能合」的审批权交给 agent

11 月 23 日 Anthropic 发布 **Claude Ship**，把产品线从「Claude 帮你写代码」推到「Claude 帮你决定代码能不能上线」。它由三块组成：**Code Review 已正式可用**；两个 beta agent 是 **PR Steward**（处理 CI 失败、合并冲突、Code Review 反馈，每次 push 后评论它改了什么、需要时怎么回滚）和 **Claude Approvals**（把审批策略写成一个放进仓库的文件，用自然语言描述，可以引用 Code Review 结论和 Anthropic 自家的分类器，达到条件就自动批准）。面向 Claude Team / Enterprise 计划、GitHub 仓库。

官方博文给的理由是自家团队的实况：「大部分团队希望每个改动都有人批，人写每一行时这跟得上；但现在很多人用 agent 写代码。在 Claude Code 团队，大部分代码是 Claude 写的，我们希望 PR 之后的一切也这么快。」**保留：** 毕竟是让 agent 自己批准自己改的东西，Anthropic 自己的建议是先跑 **observe-only**、先接一个仓库、设月度花费上限，并保留哪些改动必须升级给人的设置。🔗 https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/

### 4. 🛡️ OpenAI 与 Cisco 开源 Shirudo：补丁还没打，先用 eBPF 把漏洞挡在门外

11 月 23 日 OpenAI 与 Cisco 联合开源 **Shirudo**（日语「盾」），一个基于 **eBPF** 的运行时防护层，目标是解决「补丁要测几天、几周，但服务不能下线」这段空窗。做法是：eBPF 程序挂在系统调用的具体点上观察行为，先测一个临时「shield」能不能拦住利用行为、同时放行正常请求——因为**利用请求和合法请求可能用的是同一个 Linux 操作**，一刀切会把服务打死；运维批准后热部署，无需重启。官方给的受控测试里，一个**由 Codex 生成的 shield** 挡下了针对运行中 Elasticsearch 的 Java4Shell 尝试。Brockman 的说法是「今天发现一个 bug，不等于明天就能给所有系统打上补丁……这么多团队依赖同一批软件，工具就该在开放环境里做」。🔗 https://openai.com/index/introducing-shirudo/

### 5. 📺 Google 申请专利：一个 24 小时播你为主角的 AI 电视频道

404 Media 11 月 23 日报道，Google 申请了一项名为「creating a channel of video experiences tailored to a user」的专利，设想一个叫 **My Channel** 的频道：用人口统计、观看历史等已知信息生成 AI 节目，**让用户本人当整段视频的主角**，广告也按人定制。专利里连示例 prompt 都写了：「你是一个定制视频生成模型，为用户生成一段由用户扮演主角的视频……风格与格式参照该用户最近观看的内容。」**保留：** 这是专利申请，不是产品——科技公司常年申请大量不落地的专利；但它指向的「无限量、按人定制的内容」确实是大厂正在往那边走的方向。🔗 https://www.404media.co/google-wants-to-make-a-24-7-ai-tv-channel-youll-be-the-main-character/

---

## 🤖 数据源C：机器人与具身智能

### 1. 💰 成立一年多、前理想高管创办的 Simplexity 拿 1 亿美元 pre-A，蚂蚁领投、估值 16 亿美元

11 月 23 日，中国机器人创业公司 **Simplexity Robotics** 完成 **1 亿美元 pre-A 轮**，由**蚂蚁集团领投**，估值 **16 亿美元**——董事长兼联合创始人王凯对彭博给出的数字。老股东腾讯、HSG（红杉中国）、蓝驰创投跟投。公司由**前理想汽车高管**创办，做具身智能与在物理环境里干活的机器人；同日发布轮式人形 **iX**，演示内容是调饮并送饮品、取物、引导访客。蚂蚁此前已投过宇树、星尘智能、原典智能，这一笔把它在中国具身智能的盘子又铺宽了一格。**保留：** 估值与金额为公司自述（经彭博），产品演示是厂商自家素材。🔗 https://technode.com/2026/11/23/ant-group-leads-100-million-round-in-humanoid-startup-simplexity-robotics/ ｜ https://humanoidbeat.com/news/simplexity-robotics-100-million-ant-group-1-6-billion-valuation-ix-wheeled-humanoid.html

### 2. 📈 宇树 20% 涨停、市值 2863 亿元：四部门养老方案 + 证监会放杠杆，一起把机器人股点着

11 月 23 日 A 股，**宇树科技 20% 涨停收于 708 元，市值 2863.6 亿元**；上纬新材、汉威科技等同类也涨停，机器人零部件、运动控制、自动化设备全线走强（当天上证仅涨 0.15%，创业板指涨 3.08%）。直接触发有两件事：周一**国家发改委等四部门联合发布养老与托育服务实施方案**，明确鼓励面向养老的 AI 智能体、服务机器人、智能穿戴与外骨骼，支持进养老院和社区照护机构；以及前一天证监会为稳住 A 股抛出的流动性组合（融资保证金最低比例 **100% → 80%**，11 月 30 日生效，另有创业板做市与降费）。分析师马继华提醒得很实在：这轮上涨**有一部分是情绪与短线投机**，人形机器人可靠性、适应性、成本三关都还没过，长期要看能不能把技术变成买得起、用得住的商品。🔗 https://www.globaltimes.cn/page/202611/1374872.shtml

---

## 📊 今日小结

| 领域 | 热点 |
|------|------|
| 🧮 **复杂性理论** | Claude 发现并写出 70 页《VP ≠ VNP over every field》+ Lean 4 形式化（permanent/HC 需 > m^{c(log m)^{1/3}} 门，VP ⊊ VNP，VNP ⊄ border VP），不触及 P vs NP；OpenAI 同日独立给出 exp(Ω((log n)^{5/4})) border 下界与 Lean 证明；第三方已在 24 小时内补上「Lean 语句是否忠实于声称」的桥，但无人读懂、未经同行评审 |
| 🏛️ **英伟达** | 董事会一致复职黄仁勋，声明称收到「美国政府高层」意见；特朗普「I made the deal」、万斯周末斡旋；股价盘中 +33% 至 $167.20、市值约 $3.91T；国会两党反弹，12/1 闭门、12/3 公开听证 |
| 🚢 **Anthropic 产品** | Claude Ship：Code Review 转正，PR Steward 修 CI/冲突，Claude Approvals 用仓库里的自然语言策略自动批准合并；官方建议先 observe-only |
| 🛡️ **安全** | OpenAI + Cisco 开源 eBPF 运行时 Shirudo，补丁前用 AI 生成的 shield 挡利用行为、不重启；受控测试挡住 Java4Shell 打 Elasticsearch |
| 📺 **内容** | Google 专利设想 24 小时「My Channel」：以用户为主角的 AI 生成节目 + 定制广告（专利 ≠ 产品） |
| 🤖 **机器人** | Simplexity 拿蚂蚁领投 1 亿美元 pre-A、估值 16 亿美元、发布轮式人形 iX；宇树 20% 涨停至 708 元/市值 2863 亿元，四部门养老方案与证监会放杠杆共同点火 |
