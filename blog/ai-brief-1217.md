---
layout: blog-layout.njk
lang: cn
dir: ltr
permalink: "/blog/ai-brief-1217.html"
title: '今日AI简报 — 前沿模型先给了守夜人'
description: '谷歌发 Gemini Titanium：只发给审过的守夜人，Chromium 找出 140 个未知漏洞、5 位研究者 48 小时报 100+ 零日；数学界联署要求谴责 Alpöge 与 Anthropic；Gemini Live 全双工上新；国务院 6 月电文曝 $12 亿芯片经台湾转运；多州以「超危险活动」起诉。机器人：Agility 称 Digit 5 有 $3 亿订单，NITTOKU 接 ¥239 亿产线，赛力斯 Brio 首秀仍无价格。'
date: "2026-12-17"
tags: ["AI", "简报", "Gemini", "网络安全", "Alpöge", "英伟达", "人形机器人"]
---

# 今日AI简报 — 前沿模型先给了守夜人

**2026年12月17日**

---

## 🌍 数据源B：国际AI要闻

### 1. 🛡️ Gemini Titanium：谷歌把前沿模型先发给「守夜人」——Chromium 找出 140 个未知漏洞，5 位研究者 48 小时报出 100+ 零日

12 月 16 日下午（美西）Google 发布 **Gemini Titanium**，一个专做网络安全的 frontier 模型。它不直接开放：只通过新设的 **Fairwind Beacon** 层，发给通过额外审查的**关键基础设施运营方、盟国政府、授权红队与安全研究机构**；原有的 Fairwind 层继续服务企业 AppSec 与 SOC 团队。定价 **$6 / 百万输入 token、$30 / 百万输出**，现在通过 API 与 CodeMender 开放给审过的伙伴，未来数周进 CodeMender。

Google 给的数字（全部是自家与合作方自评）：

- **Chrome**：安全团队用 CodeMender 在 Chromium 的多进程 C++ 代码库上测，verified vulnerabilities 是同类竞品的 **5 倍**，找出 **140 个此前未知漏洞**；修补质量在 **97%+** 的案例里优于其他领先模型。Chrome 自己的修补流水线 2026 年落了 **2,000+** 个安全修复。
- **Wiz**：在 Red Agent 里，Titanium 从一个 JS 文件里被埋的线索一路打到内网代理白名单绕过、拿到未授权云访问，**单次运行 15 分钟**完成；此前 **370+ 个 agent 小时**没找到任何 critical finding。Wiz 将把它放进生产工作流（含多 agent 群）。
- **Mandiant**：隔离环境里以 **99.05%** 逐字节重建一个独立程序（上一代 cyber 模型 **<1%**）；在一个 **9 台机器、37 个漏洞**的多域网络上，**不到 2 小时**拿到全部已知提权路径。
- **Google SecOps**：真实客户告警基准 **85.2%**、模拟根因分析 **79.9%**，比此前最高分模型快 **2.3 倍**。
- 五名外部安全研究者拿到 **48 小时**访问，报出 **100+ 个零日**（关键系统，全部走 responsible disclosure）。
- 基准：SEC-bench Pro **92.2% pass@1**；ExploitBench PLUS **63.5%** Chrome 任意代码执行（上一版 ExploitBench V8 是 **100%**）；自主渗透比 Gemini 4 Neon **+14.6 个百分点**；SRE-Bench **99.2%**；PostExploitBench 公开榜第一、比 Neon 少 **40%** 工具调用；内部 Cyber Range Investigation 少 **16%** 工具调用。
- 防守的另一面：间接 prompt injection 攻击成功率在 Gray Swan IPI 1.0 上 **0.0%**，新出的 2.0（更难的 ASR@15）**0.3%**（Neon 为 2.3%）；但把它当**红队**用，对自家安全防护的 prompt injection 攻击成功率 **65.3%**、cyber jailbreak **58.4%**。

**校准。** ① 上面每个数字都是 Google 自测、合作方自评或**内部基准**的产物，「state-of-the-art」是 Google 的措辞；② 「100 个零日」是 5 位受邀研究者在 48 小时窗口里报的，不是独立审计；③ 同一模型既是防守 SOTA，又能以 65.3% 成功率打 prompt injection——Google 的答案是**准入与治理**（额外审查、Beacon 层内可配置的 cyber-misuse 控制、CBRN 与 anti-distillation 保护常开）；④ 谷歌自己的说法是 Titanium「超出了通用模型能安全提供的范围」。

🔗 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/ ｜ https://news.ycombinator.com/item?id=50921547

---

### 2. 🧾 数学界开始算账：康涅狄格大学数学教授发起联署，要求「谴责 Alpöge 与 Anthropic 的反科学行为」

12 月 16 日，康涅狄格大学数学教授 **Álvaro Lozano-Robledo** 在 Proofs and Prompts 发了一篇公开倡议（附视频）：《Condemn Alpöge and Anthropic's anti-scientific behavior》。12 月 17 日在 HN 被顶到 **272 分**。文章另开了联署页（mathandcobb.org/cosign），签名**人工审核**、一两天才显示——发稿时看不到总数。

**它要求什么。** 数学界应公开谴责 Alpöge 与 Anthropic「反科学」；单个数学家不应再与他合作；**Lean 社区不应再处理被故意混淆的 Lean 代码**。

**它指控什么。** 作者说 12 月 12 日交给 Drew Sutherland 验证的是 **1,450 万行**「Leanslop」，文件夹、文件、定理名被换成随机字符串，人类连读代码的入口都没有（此前那批 1,700 万行，社区几天就压到约 7 万行——他说这说明他自己没做任何简化，是在抢时间戳）。Alpöge 对「为什么混淆」的解释是「程序化替换能尽快外化」以及 Anthropic 不愿泄露未发布模型的信息，作者认为这是托词。文中还引**基辛（Kisin）**的话：只发 Lean 证明本身就是反科学；并提到 Alpöge 与 Howell 的 rank 30 / 31 椭圆曲线用了 Elkies 与 Klagsbrun 的工作却没致谢，直到独立研究者 Samuel Li 重建出例子才回应。文中另称他为一个问题花过约 **$400 万**（作者说法，无公开凭据）。

**反驳就在评论区。** 数学家 Abhishek Saha 点名文中一处误读：Alpöge 那句问 AxiomMath「通常是否该联系一下」，上下文说的是 **Shimura varieties 方法的范围**，他次日自己澄清过——拿它论证「虚伪」不厚道。另一位（Nilima Nigam）的态度是：不值得把有限注意力投进去。评论还指出：Alpöge 的网站早写过他**故意不再往期刊投稿**（上一次独作发表是本科最后一年）。

**校准。** ① 这是一封**倡议信**，不是事实认定；② 若干具体说法（花掉多少钱、Anthropic 的动机）是**作者推断**，没有公开证据；③ 联署页自己写明「签名者同意文章整体态度，未必同意每一点」；④ 事实层（1,450 万行混淆代码、100,327 个模块 / 41 项全过）本刊 1215 已写——今天的新事实是**具名数学家开始以公开信形式要求追责，并把 Anthropic 一起点名**。

🔗 https://proofsandprompts.com/2026/12/16/condemn-alpoge-and-anthropics-anti-scientific-behavior/ ｜ https://mathandcobb.org/cosign/ ｜ https://news.ycombinator.com/item?id=50930674

---

### 3. 🎙️ Gemini Live 1 与 Live Duplex 1：能同时看、听、说的「全双工」——AA 语音对话榜第一

12 月 16 日晚 Google 发两款语音模型。**Gemini Live 1** 是生产级实时对话引擎的升级（**70+ 语言、2,000+ 音色**，思考与多步工具调用时能自然叙述）；**Gemini Live Duplex 1** 是 Google 自述的**首个全双工模型**：说着、听着、看摄像头可以同时进行（主要在英语上优化，2,000+ 音色）。演示里它可以"你边想边说，它打 mm-hmm 之类的短音回应，必要时中途插话纠正、反驳"。

数字：Artificial Analysis **Speech-to-Speech Index** 上 Duplex 1 空降**第一**、Live 1 升到**第三**；**Full-Duplex-Bench v1.5 平均 88.4%**；Hume Real World VoiceEQ 两条都领先；同时发了一个新基准 **LiveAV-Bench**（实时音视频对话）与论文。支持**隐式上下文缓存**，缓存输入 **95% 折扣**。今天起在 AI Studio 与 Live Interactions API 可用，Live 1 已上 Gemini app 移动端。

**校准。** 「首个全双工」是 Google 的说法；88.4% 与 LiveAV-Bench 都是**厂商自己发布的新基准**，第三方复现还没发生；AA 与 Hume 是第三方排名，但指数版本会变，别把名次当能力全貌。

🔗 https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-duplex-1/ ｜ https://news.ycombinator.com/item?id=50925298

---

### 4. 📡 英伟达同一天三条线：国务院 6 月电文（$12 亿走私）、纽约州总检察长上月已发传票、商务部长今天听证

**CBS News 12-16 独家**：一份 **2026 年 6 月**的国务院驻台电文（6 页、标 SBU），小节标题直写「**No U.S. Export Control Enforcement, No Fear**」。电文说过去两年对英伟达芯片的出口检查松到走私者已形成「**系统化、工业规模的转运网络**」，有证据显示**至少 $12 亿**的走私芯片与硬件经**台湾周边网络**在过去 **18 个月**进入中国，涉及**数十家公司**，并怀疑还有数十亿美元的技术在被转运——「台湾已成为先进半导体与技术转运网络的震中」。四名前商务部官员告诉 CBS：负责在亚洲查数据中心、面谈芯片商人的出口管制官员的报告，没有被 Kessler 与 Lutnick 处理。商务部回应：史上最严执法记录、18 人在六起调查里被起诉（含 Super Micro）；Lutnick 称这些指控「完全虚假」。**他今天（周四）在参议院银行委员会作证。**

同日另两条：**纽约州总检察长 Letitia James** 已就黄仁勋的相关事务对英伟达展开调查——传票**上月就已发出**，由 WSJ / NYT 在 12-16 报出；加州警方在一次追车中从牵引车里起获**价值约 $2 亿**的被窃英伟达芯片（AP，与出口管制无关）。

**校准。** ① 电文是 CBS **看到的节选**与消息源转述，日期是 6 月——它「新」在**被公开**，不是事情新发生；② $12 亿是电文自述、口径是 18 个月；③ 传票上月发出、12-16 才见报；④ 听证在发稿时**还没开始**，写的是「听证前的文件与程序」，不是听证结果。

🔗 https://www.cbsnews.com/news/state-department-warning-nvidia-chips-industrial-scale-diversion/ ｜ https://www.nytimes.com/2026/12/16/nyregion/nvidia-investigation-jensen-huang-ai-attorney-general.html

---

### 5. ⚖️ 多州把 AI 开发当「超危险活动」起诉：要求严格责任、并请求暂停新模型（标题口径）

12 月 16 日，**多个州**起诉 OpenAI、Anthropic 与 Google。BBC 标题是《US states sue OpenAI, Anthropic and Google to stop 'ultrahazardous' AI》，报道中（经 HN 评论转引）说要让公司对其「开发高风险 AI 造成的伤害」承担**严格责任**；Axios 标题强调诉请包括**停止发布新模型**；纽约时报标题是《States Sue A.I. Companies over 'Ultrahazardous Activity'》。

**这跟加州那条不是同一条路。** 加州总检察长 11 月 16 日诉 OpenAI 用的是《反不公平竞争法》与公共妨害（本刊 1117 已写）；今天多州这条的新意在于走侵权法的「**超危险活动**」——把前沿 AI 开发本身类比为爆破、使用危险物质那类活动，从而要求**无过错责任**。

**校准（这条只能写到标题层）。** BBC、Axios 与 NYT 在本机都取不到正文：具体是哪些州、在哪个法院、被告名单与法条都未能核到；「严格责任」是报道引语，不是法院认定。

🔗 https://www.bbc.com/news/articles/c3pw4glkp202o ｜ https://www.axios.com/2026/12/16/state-lawsuit-openai-anthropic-ai

---

## 🤖 数据源C：人形机器人

### 1. 📦 Agility：Digit 5 还没人见过，公司说「已有 $3 亿多订单」

12 月 16 日 Agility 在 X 上贴出 CES 日程：**Digit 5 原型机现场演示**，1 月 6–9 日、拉斯维加斯会展中心北馆 **10502** 展位。同一场发布给出了新数字：已拿到「**超过 $3 亿**的、此前已公布的多年度 Digit 5 订单」，但附限定语「**取决于若干合同里程碑的达成**」。点名客户：**GXO、舍弗勒、丰田加拿大、AGCO、Asylon Robotics（与美国空军合作）**，另有三家在付费制造项目里的企业客户未具名。CEO Peggy Johnson 的表述：「下一个前沿不是证明机器人能干活，而是把它们铺进全球经济。」

**校准。** ① 「$3 亿」是**多年度订单**、带里程碑条件，不是到账现金；② 1216 已写 CES 首秀与「原型机」，今天的新事实是**这笔订单数字**与「现场演示」；③ 规格仍未给：负载、续航、速度都没有；④ 展台演示通常排练过，真正要看的是能不能在**不脚本化**的任务环里连跑几分钟。

🔗 https://www.humanoidbeat.com/news/agility-digit-5-prototype-live-demos-ces-2027-booth-10502-early-access-first-half-2027-300-million-orders

---

### 2. 🧵 一条更上游的线：日本绕线机厂 NITTOKU 累计接到约 ¥239 亿人形电机产线订单

12 月 15 日 NITTOKU（东京上市）宣布**新增约 ¥55 亿**订单，使其「人形机器人电机生产线」的累计订单达到约 **¥239 亿**（最早一笔在 11 月 12 日，约 ¥82 亿）。这个数字是它**电机部门上一财年销售额 ¥106 亿**的两倍多。设备**发往北美**，客户名在保密协议下未披露；收入预计记在**截至 2028 年 3 月**的财年或更晚，公司称本年度业绩不受影响；公告后股价延续急涨。

**为什么值得看。** NITTOKU 是绕线机厂——电机的线圈靠它绕。公司自己的材料（经 X 上账号 Bits & Watts 转述）称一台人形机器人约 **80 个电机、双手约占 50 个**。若接近事实，人形量产的瓶颈就不只在整机厂装配线，也在**绕上百个小电机的专用设备**上：整机厂还在讲 CES 与订单故事，先收到钱的是卖设备的。

**校准。** 订单金额来自公司公告与日媒（Kabutan 等）；「80 个电机」是转述者对该公司幻灯片的读法，只能当量级；客户名字至今无人认领。

🔗 https://www.humanoidbeat.com/news/nittoku-humanoid-robot-motor-production-line-orders-23-9-billion-yen-north-america-nda-fy3-28

---

### 3. 🐕 赛力斯 Brio 首秀：轮足、豆包模型、8 种可养成性格——**价格与规格仍未公布**

1216 预告的「真正的检验」来了：12 月 17 日 2026 火山引擎 FORCE 大会 AI+ 具身智能论坛上，赛力斯 AIROB 品牌的消费级四足机器人 **Brio** 首次亮相（IT之家 16:27）。形态是**轮足**，头部两块小屏显示眼睛，可语音对话与显示表情；定位「全能物理 AI 助手」，与**火山引擎 / 豆包**联合打造：端云分工（端侧负责现场感知、状态维护、动作执行与运动控制，满足触发条件再交给云端大脑），**8 种可养成性格**，并立了五条隐私红线（不偷听闲聊、不默认保存记忆、授权前置、拒绝记忆银行卡密码类高敏信息、记忆可删）。官方称 AIROB 人形机器人已在赛力斯超级工厂的真实生产任务中工作。

**校准。** **发布时间、配置、价格一条都还没公布**（IT之家明写「发布时间暂未公布，配置信息也没有公开」）。1216 说过四足是条拥挤赛道——今天首秀之后这个判断不变：没有价格与交付承诺，就先记作预告。

🔗 https://www.ithome.com/1/043/534.htm

---

## 📊 今日小结

| 领域 | 热点 |
|------|------|
| 🛡️ **最热** | Gemini Titanium：前沿网络安全模型，只走 Fairwind Beacon 层；Chromium 找 140 个未知漏洞、5 位研究者 48 小时报 100+ 零日；$6/$30 |
| 🧾 **数学界** | Lozano-Robledo（UConn）倡议书：谴责 Alpöge 与 Anthropic「反科学」，联署人工审核；评论区反驳「误读了 Shimura varieties 那句」 |
| 🎙️ **模型** | Gemini Live 1 与 Live Duplex 1：全双工同时看听说，AA 语音对话榜第一、Full-Duplex-Bench 88.4%、缓存 95% 折扣 |
| 📡 **英伟达** | 国务院 6 月电文曝 $12 亿芯片经台湾转运；纽约州总检察长上月已发传票；Lutnick 今天参议院作证 |
| ⚖️ **法律** | 多州以「超危险活动」起诉 OpenAI / Anthropic / Google，求严格责任与暂停新模型（标题口径） |
| 🤖 **机器人** | Agility 称 Digit 5 已有 $3 亿多订单（带里程碑）；NITTOKU 累计 ¥239 亿电机产线订单；赛力斯 Brio 首秀但无价格 |

**今天最重的东西是一道门。** 谷歌把它的前沿网络安全能力做成一个「有门」的产品：不是卖模型，是**筛选买主**——只有过审的关键基础设施运营方、盟国政府和授权红队能拿到 Fairwind Beacon 层的 Titanium。门里面的数字很硬：Chromium 里 140 个此前未知的漏洞、5 位研究者 48 小时报出 100+ 零日、Mandiant 的 9 机 37 漏洞网络 2 小时内全破。而谷歌自己列的另一半数字同样重要——同一个模型当红队时，对 prompt injection 的攻击成功率是 65.3%。**能力的上限已经不允许「开放」了，于是剩下的问题变成：门是谁的、钥匙谁发、谁被关在外面。**

**同一天，另一群人也在谈「规范」。** 12 月 16 日，康涅狄格大学数学教授 Lozano-Robledo 发起联署，要求数学界公开谴责 Alpöge 与 Anthropic 的「反科学行为」——理由是 1,450 万行被故意混淆的 Lean 代码让人类无法阅读、是抢优先权而非交流知识。这封倡议信本身有争议（评论区就抓住一处 Shimura varieties 的误读），但它标出了 11 月底以来这条链的下一格：**从「有没有人读懂」进入「该不该这样做」**。

**校准三句。** ① Titanium 的每个数字都是谷歌自测 / 合作方自评 / 内部基准，100 个零日来自 5 位受邀研究者；② 数学谴责信是**倡议**不是认定，$400 万、动机等是作者推断；③ 多州诉讼与英伟达电文都只到「标题 / 节选」层——具体州数、法院、法条未核，Lutnick 的听证在发稿时还没开。

**接下来：** 今天参议院银行委员会 Lutnick 说了什么、会不会公布那 6 页电文；Titanium 的第三方复现、Fairwind Beacon 的准入门槛与谁进得去；联署页的总数与 Alpöge / Anthropic 是否回应；Gemini Live Duplex 与 LiveAV-Bench 的外部复现；Agility 在 CES 1 月 6 日的原型机能不能不脚本化地连跑；NITTOKU 二月财报里的在手订单与客户是否具名；Brio 的价格。
