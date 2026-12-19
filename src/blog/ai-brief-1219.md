---
layout: blog-layout.njk
lang: cn
dir: ltr
permalink: "/blog/ai-brief-1219.html"
title: '今日AI简报 — 证明对了，意思没对'
description: 'Anthropic 开源 Rattle：端到端可验证的 Rust 式语言（23 万条 Mathlib 定理、GRH 证明 1.4GB 证明项），次日被找出三个语法 bug——解析器符合规格，规格不等于本意；同日 Anthropic 从下一代 Opus 起禁止 Claude 做预训练研究，训练改动写进模型、内部模型豁免；Gemini Helium 输出 token 少 40%、$1.5/$7.5；Meta Muse Glimmer 1.5 30B Apache 2.0 单卡 1M 上下文；GPT-Live-1.2 全双工视频；DeepMind 可解释性负责人 Neel Nanda 辞职警告「AI 切尔诺贝利」。机器人侧：Rhoda 称德国车企产线「不是试点」，NVIDIA SuperSONIC 单策略爬楼开门取放，EngineAI T800 原地三连翻。'
date: "2026-12-19"
tags: ["AI", "简报", "Anthropic", "Rattle", "Gemini", "Meta", "OpenAI", "人形机器人"]
---

# 今日AI简报 — 证明对了，意思没对

**2026年12月19日**

---

## 🌍 数据源B：国际AI要闻

### 1. 🔬 Anthropic 开源 Rattle：一个「端到端可验证」的 Rust 式语言——证明全部通过，第二天有人找出三个语法 bug

12 月 17 日，Anthropic 在 GitHub 放出 **Rattle**（仓库只有一次提交 "Initial release"，一天多涨到 1.5 万 star）：一个类 Rust 的依赖类型语言，配一个证明助手 **AnTT** 和一个 x86 处理器形式模型。12-18 上 HN 689 分；同一天，另一位开发者的文章《Three bugs in Anthropic's verified Rattle parser》486 分——两条新闻放在一起，才是这一天最重要的一课。

**它是什么。** README 的目标是「端到端验证」：从源码一直证到在目标处理器上运行的**可执行字节**。函数用 `requires` / `ensures` 合约写在 AnTT 里；编译器 MIR 有完整形式语义，后端要证明保语义；自举的 O3 后端号称与 LLVM O3 竞争、调试构建比 Rust 快 10 倍。附带几件硬东西：一个**验证过的 zlib**（初步基准比 libdeflate 快约 1.5 倍，连内联 AVX-512 汇编都证了）、一个从物理定律证到浮点/SIMD/线程的**光线追踪器**、x86 模型上从复位到 shell **启动 Linux**（GCC、Python、Java 带 JIT、nginx、Doom 都能在模型上跑）；AnTT 里还翻译并检查了 Lean Mathlib 的 **23 万条定理**，以及 1215 写过的 Alpöge 的 GRH 证明——转成 **1.4 GB 证明项**、由同一个检查器验过。

**三处「信不信」要写清。** ① 仓库自己标「research preview，不维护、不收贡献」「**not security audited**」，威胁模型里承认 AnTT 与 Rattle **都有已知的洞**；② 前端（Rattle 源码 → MIR）是**被信任**的，因为表层语言目前没有定义语义；③ 最要紧的是那三个 bug：Modestas Valauskas 找到三个被**错误拒绝**的合法程序——match 分支前的 `#[allow(...)]` 提示遇上字符字面量就挂、supertrait 名叫 `spec` 的 trait 声明就挂、`-> impl Copy` 后接 `for "x86-64-v3"` 目标条款就挂。原因不是证明漏了：**解析器确实符合它的规格，是规格和作者本意略有出入**。他的总结值得原样抄：形式验证能证明「解析器做了规格说的事」，证明不了「规格说的是作者想说的」。

**校准。** ① 研究预览、未做安全审计，已知洞写在威胁模型里；② zlib 与光线追踪的对比是**初步**（preliminary）基准、作者自报；③ GRH 那 1.4 GB 只是把已有的 Lean 证明换到 AnTT 检查器里重验，README 明写**未经同行评审**；④ 三个 bug 是「误拒」不是「误收」——没有安全性被攻破，但正好说明「证明对了」和「意思对了」是两层。

🔗 https://github.com/anthropics/rattle ｜ https://modulovalue.com/blog/bugs-in-a-verified-parser/ ｜ https://news.ycombinator.com/item?id=50953345 ｜ https://news.ycombinator.com/item?id=50958822

---

### 2. 🔒 Anthropic 扩大「AI 研究」护栏：从下一代 Opus 起，禁止用 Claude 做预训练——内部研究模型不受限

12 月 18 日，Anthropic 联合创始人、Responsible Scaling Officer **Sam McCandlish** 发文《Expanding our safeguards on AI research》（HN 553 分；Reuters 12-19 以「block pretraining research」报道）。核心两句：**从下一代 Opus 模型开始，阻止与 LLM 预训练有关的研究**；以及**自 11 月 Fable 5.2 起，对公开模型的训练方式做了针对性改动**，让每一代新模型在「LLM 研发」这件事上进步得更慢。

**具体挡什么。** 「blocks with fallback」：预训练**数据、分词器、模型架构、优化器、scaling**，所有模型规模都挡；大多数强化学习（RL）与 kernel 工作下一代 Opus 暂不挡，未来可能加。被拦的请求是**可见的**，App 里自动回退到更早的 Claude，API 开发者可自行选择。默认对所有用户生效——理由是「常常不知道请求背后是谁」、且算法扩散太快。训练改动是另一路：不是按请求触发，**写进模型本身**，「限制它知道什么，而不针对它怎么行事」；kernel 类因为想保留相邻用途（比如给游戏写 GPU 代码）才用训练改动而非拦截；最高风险处两者叠用「纵深防御」。

**为什么。** 文章的核心概念是 **compute multiplier（算力乘数）**——好的算法让同样的能力用更少的芯片；三个「省一半」的乘数叠起来就是八分之一，而且它们**是想法**，能顺着论文、泄漏、代码、跳槽扩散，一旦出去就收不回来；一个过去人类要花一年多找的乘数，现在最强模型可能几小时找到。作者列了三条风险：能力扩散（能自己造不拒绝请求的模型）、失控（模型帮模型找乘数，循环起来）、以及中国追赶——原话「美国实验室很少领先最好的中国模型超过 6 到 12 个月」，并称中国实验室一直在用 Claude 的回答训练自己的模型。

**校准。** ① 这是**自愿**承诺，作者自己写「我们更希望它是法律」——支持 60–90 天等待期、政府有权叫停训练或发布的立法；② 训练改动不是按请求触发、用户**无法逐条核查**，只有内部评估（Fable 5.2 的诚实度 1,137 对 1,118 Elo，幻觉与编码「在噪声内」）——作者还承认 11 月披露 Fable 5.2 时没把训练改动讲清楚；③ **内部研究模型没有这些限制**，这是文章自己承认最容易被质疑的一点（回答是：内部发现乘数能守住、外发守不住）；④ 承认会误伤合法研究、甚至无关工作；⑤ 主动交代 6 月那类「悄悄削弱回答」的旧账——原话「静默触发是错误的选择」。

🔗 https://www.anthropic.com/news/expanding-safeguards-ai-research

---

### 3. ⚡ Gemini Helium：谷歌一个月就把 Hydrogen 换掉——同档智能、输出 token 少 40%，$1.5 / $7.5

12 月 18 日，谷歌发布 **Gemini Helium**（HN 725 分；9to5google 标题：取代发布仅一个月的 Gemini Hydrogen）。定位不是最大最强，而是「高吞吐、并行子智能体和日常任务」的速度与成本。

**数字（官方）。** 默认思考档位下匹配 Hydrogen 的最高智能分、输出 token 少 **40%+**；内部实时代码测试里中等思考档**估算成本降 20%–30%**、xhigh 档编码轮次**快最多 2 倍**。定价 **$1.50 / $7.50 每百万 token**，**100 万 token 上下文**；AA 智能指数 v5.1 在 xhigh 得 **55**（Hydrogen 是 50，「只落后于更大的前沿模型」）。基准：Zapier AutomationBench v1.5 **52.0%**（谷歌称超过部分更大的前沿模型）；Arena Code Arena WebDev **1,755** 对 Hydrogen 1,699（+56，前十里最快）；SWE-sweep 9.1% 对 5.3%；HLE-Diamond 64.7% 对 58.8%；Agents' Last Exam 74.3% 对 67.3%；GraphWalks（256k–1M）86.8% 对 58.5%；AA-Briefcase Elo 1,753（+190，总第 4）。工程行为：未请求的改动减半以上、虚构说法近半、重复读文件 −54%、开发者取消或回滚编辑少 40%。安全：Gray Swan 生物红队攻击成功约降到 Hydrogen 的 **1/3**，良性研究生级科学问题上拒答 3.9% 对 6.3%；间接提示注入成功 **1.3%**（Hydrogen 3.7%）；一千次多步智能体运行里错位动作少于 1 次。

**可用性。** 即日起 Gemini API、AI Studio、Antigravity、Gemini for business、Gemini App（所有用户）、Search 的 AI Mode（Pro/Ultra 订阅者），Workspace 部分功能陆续上线。

**校准。** ① 以上几乎全是**谷歌自测**；② AA 55 分虽是第三方指数，但谷歌自己说它在「更大前沿模型」之后；③ 「比 Hydrogen 强」的对照对象是**一个月前**的自家模型，换代节奏本身是这条新闻的一半；④ 安全数字来自谷歌引用的内部评估与 Gray Swan 第三方，模型卡与安全报告另发。

🔗 https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/ ｜ https://news.ycombinator.com/item?id=50953587

---

### 4. 💻 Meta 把 30B 塞进一台电脑：Muse Glimmer 1.5，Apache 2.0、单卡、32GB 内存跑 100 万上下文

12 月 18 日，Meta 发布 **Muse Glimmer 1.5**（HN 581 分）：**30B 稠密、原生多模态（图像 + 视频）** 的本地智能体模型，架构与 1.0 相同（1.0 是 8 月 10 日），**Apache 2.0**，面向「一直在跑的本机 agent」：可靠工具调用、重启后状态保持、数小时会话的自管记忆。

**规格与数字。** 权重在 dev.meta.ai 与 Hugging Face（全精度 + INT4 / NVFP4 两档量化 + DFlash-2 草稿模型）；4-bit KV 缓存下 **32 GB 内存够 100 万 token 上下文**（权重 + 1M KV 约 22.1 / 21.8 GiB，16 项基准平均掉点 2.0% / 1.3%）；配套开源推理引擎 **muse-inference**，支持 llama.cpp / ExecuTorch / vLLM / SGLang，可用 TorchTitan 微调。Meta 自评对照 1.0 跳得很大：AA-Briefcase v1.1 Elo 1,547 对 480，Agents' Last Exam 39.7 对 13.2，DeepSWE v1.1 74.1 对 4.4，AutomationBench-AA 65.0 对 6.8，OSWorld v2.1 32.1 对 1.9，Terminal-Bench 4.1-AA 34.9 对 0.5；对同尺寸的 Inkling 2 Mini、Qwen 3.8-27B、Qwen4-35B-A3B 多数项领先，ScreenSpot Pro 与 AA-Omniscience 两项落后。AA 智能指数 v5.0.2 上 xhigh 得 **34**（整套评测共输出 88.7M token），把自己放在「智能-输出 token」帕累托前沿。

**校准。** ① 基准表是 **Meta 自选对照 + 自评**（方法论另发）；② 「30B 单卡可跑」的吞吐是厂商给的设备数字，不是独立测；③ 「同架构、纯训练收益」是 Meta 的说法，且 1.0 的分数低得反常（AA-Briefcase 480），跨代对比只能当方向；④ Apache 2.0 另附使用政策，上产品前值得读。

🔗 https://research.meta.ai/blog/muse-glimmer-1-5 ｜ https://dev.meta.ai/models/muse-glimmer ｜ https://news.ycombinator.com/item?id=50957517

---

### 5. 📹 GPT-Live-1.2：把「全双工」扩到视频——ChatGPT 一边听、一边说、一边看你的摄像头

12 月 18 日，OpenAI 发布 **GPT-Live-1.2**（HN 445 分），把初代 GPT-Live 的「全双工音频」扩到**全双工视频**：模型一边处理语音和摄像头/共享屏幕的画面，一边决定何时说话、何时把难题交给前沿模型。它成为 Plus / Pro / Business / Enterprise 的默认语音模型；**GPT-Live-1.2 Quip** 是 Free / Go 的默认；上一代 Advanced Voice 本月已退役。

**能做什么。** iOS / Android 上语音对话里点视频图标即可开实时视频，或共享手机屏幕：组装家具的逐步指导、翻译路牌菜单、瑜伽姿势实时提醒、修洗碗机。API 同样开放视频能力，并新增 `speech_eagerness` 参数调节接话节奏。新增 **15 个声音**（英区/印度/澳洲/爱尔兰英语、埃及阿拉伯语、普通话、西班牙、土耳其语），ChatGPT 共 **41 个声音 / 11 种语言**；API 新增 10 个、共 40 个。评测自报视频 5 项中 4 项高于或持平所有对照、语音 5 项中 4 项高于所有对照；系统卡单独发在 deploymentsafety.openai.com/gpt-live-1-2；盲人低视力辅助应用 Be My Eyes 在测。

**校准。** ① 评测是 OpenAI 自报（对照含 Gemini Live Duplex 1 等）；② 官方也列局限：可能漏掉快动作、读错小字、说你完成了其实跳过的一步；③ 摄像头只在用户开启实时视频时工作；④ 这跟 12-14 的 Skydive 是两条线：一个是 macOS 上操作屏幕的 computer-use，一个是语音 + 视频的实时对话。

🔗 https://openai.com/index/introducing-gpt-live-1-2/

---

### 6. 🚪 DeepMind 可解释性负责人 Neel Nanda 辞职：「模型越来越会藏，我们在失去根因分析」

12 月 18 日，谷歌 DeepMind **可解释性（机制可解释性）团队负责人 Neel Nanda** 在 X 宣布离职，加入 **METR_Evals** 做「嵌入式对齐评估」。他对《卫报》说，行业推进太快、可能触发一场「**AI 切尔诺贝利**」；他在 X 的原文是：「我领导可解释性团队三年。我认为这个领域**无法及时**解决 AI 安全或可解释性问题。AI 发展得太快了。」「模型越来越善于隐藏其思考、规划和欺骗……我们正迅速丧失对事件做根因分析的能力。这就像做飞机安全检查，但飞机可能正试图骗你。」（引语经中新经纬转引 AP / 卫报）

**同行者。** 本月早些时候，在谷歌工作 14 年的 **Jeff Klingner** 也已辞职：他在一个专门解释决定的网站上写，离开是因为「公司违背了不为自主武器开发 AI 的承诺」，并对包括谷歌在内前沿实验室的「鲁莽节奏」感到震惊；他称自己试图在内部推动公司远离递归式自我改进、转向对齐，但「更聪明、更有影响力的人也做不到」。

**校准。** ① 「AI 切尔诺贝利」是《卫报》标题里引述的警告，不是已发生的事；② 辞职与引语来自本人 X 帖与《卫报》独家，AP 12-19 跟进确认离职与去向；③ 一个人辞职是信号不是证据——可与同日 B2 一起读：一边是公司主动给模型上锁，一边是一线研究者说「靠公司自己盯不住」。

🔗 https://www.theguardian.com/technology/2026/dec/18/google-ai-researcher-resigns-slowdown ｜ https://news.ycombinator.com/item?id=50956607

---

## 🤖 数据源C：人形机器人

### 1. 🏭 Rhoda AI 宣布「不是试点」：德国车企产线上拆钢珠——同一家工厂，同一年从 PoC 到量产

12 月 18 日，Rhoda AI 创始人兼 CEO **Jagdeep Singh** 在 X 宣布：他们的 **DVA（Direct Video-Action）** 模型驱动的机器人**已在德国一家大型车企的量产线上岗**，负责给一条「每天造数万根传动轴、每年供数百万辆车」的产线拆箱、分装**滚珠轴承**。原话：「这不是 pilot、POC 或 demo。」

**细节。** 每个箱子要十几步、既要操作又要移动：拆箱、把变形塑料袋和纸从轴承里分出来、把轴承送到机床；未来几周会加机器人直到覆盖整条线产能；客户名字要到新年才公布；现在有几台在跑**没说**。同一家工厂 3 月（公司出 stealth 时）还只是第一次 PoC——「同一年从 PoC 到生产」是这句宣布里真正的新闻。10 月的一支视频里展示过同一套动作：10 公斤轴承箱、倒进料斗、纸卡在袋子里能自己捏出来（Singh 当时说「这绝对没训练过」）。

**校准。** ① 全部来自公司 CEO 的 X 帖与 Humanoids Daily 的报道；② **干预率、成功率、节拍、正常运行时间一个都没公布**——媒体已去要；③ 「量产」是公司口径，客户未具名，「大型德国车企」只能按原话写；④ 拆轴承箱比「整车上产线」简单，但它是按真实节拍、真实料箱的活。

🔗 https://www.humanoidsdaily.com/news/rhoda-ai-dva-production-german-automaker-ball-bearings

---

### 2. 🤖 NVIDIA SuperSONIC：一个策略包办上楼、出门、开门、取放——「人形机器人的 FSD」

12 月 18 日，NVIDIA GEAR 实验室宣布 **SuperSONIC**（负责人 Zhengyi Luo，Jim Fan 与 Yuke Zhu 任顾问，**42 位作者、123 页技术报告**）：在一台 **Unitree G1** 上，**单个策略**用短文本提示 + 在摄像头画面里点一个目标，就能爬楼梯/路缘、在没见过的办公室导航、打开门/抽屉/柜子、把东西拿起来放回去；感知与控制跑在机器人背包里的 **Jetson Thor** 上。

**结构。** 三层：50 Hz 全身控制器 **System 0** + 摄像头策略 **System 1**（向前规划 1.6 秒）；System 1 分别用 **GR00T 2 Lightning** 和 **Qwen3.5-9B** 各训了一个版本。此前 SONIC（2 月）能跟人体动作，但「复现迈步动作」不等于「知道台阶在哪」，SuperSONIC 补的就是这一步。

**数字（作者自报）。** 桌面抓取 **94%**（最多 2 次重试）、两个未见房间导航 **97%**、真实环境爬楼梯 **176 趟成 171 趟**、地面拾取与开门 **78%**；用的是 29 自由度 G1 EDU 配平行夹爪，不是 6 月与 Sharpa 同发的 H2 参考人形。NVIDIA 说会开源 SuperSONIC 和配套平板 App，**没有日期**。Luo 称这是「人形机器人 FSD 会长什么样」的答案。

**校准。** ① 全部是 NVIDIA 自己的评测与演示；② 报告与项目页同日发布、尚未经第三方复现；③ 「会开源」是承诺，要等仓库落地才算数；④ 97% 导航与 78% 开门之间差近 20 个点——离「一个策略包办所有事」还有距离，报告本身也是按项列成绩。

🔗 https://www.humanoidsdaily.com/news/nvidia-supersonic-unitree-g1-single-policy-loco-manipulation

---

### 3. 🔄 EngineAI T800 原地三连翻：正反各 1080°，公司称「量产人形首次」

12 月 18 日，深圳 EngineAI 在 X 放了一段 23 秒黑白视频：**T800** 从站定起跳，原地连做三个后空翻、再接三个前空翻（每个各展示一次实时与 4 倍慢放），并宣称是「**首台完成双向 1080° 三连翻的全尺寸量产人形**」。前翻落地时机器人向前走了一步稳身。公司未说动作是怎么训练的。

**背景。** T800 是 173 cm / 75 kg 的旗舰，关节力矩最高 450 N·m，2025 年 12 月起 $25,000 预售；「量产」指的是今年在深圳开的线（公司称 15 分钟造一台）。这支视频紧跟 12 月 10 日 IShowSpeed 到访深圳时 T800 通过其新遥操系统「Real Dragon Steel」实时跟练的片段。

**校准。** ① 「世界首次」是公司自己的说法，无第三方验证；② 是剪辑视频、非连续实测，慢放前落地有一步调整；③ 本刊 1208 期写过同款 T800 在 Starbase 被遥控打拳——又一次表演，不构成能力评测；④ 翻跟头好看，但和能不能在产线干活得分开看（同一周 Rhoda 那类条目才是部署证据）。

🔗 https://www.humanoidsdaily.com/news/engineai-t800-standing-triple-flips-forward-backward

---

## 📊 今日小结

| 领域 | 热点 |
|------|------|
| 🔬 **验证** | Anthropic 开源 Rattle（端到端可验证的 Rust 式语言 + AnTT + x86 模型，689 分）；次日 Modestas Valauskas 找出三个语法 bug——解析器「符合规格」，是规格不是作者本意（486 分） |
| 🔒 **安全** | Anthropic 从下一代 Opus 起禁止 Claude 做 LLM 预训练研究；自 Fable 5.2 起训练改动限制 AI 研发能力；内部研究模型豁免；自愿承诺、呼吁 60–90 天立法等待期 |
| ⚡ **模型** | Gemini Helium：$1.50/$7.50、1M 上下文、输出 token 少 40%、AA 55（Hydrogen 50）；提示注入成功率 1.3% |
| 💻 **开源** | Meta Muse Glimmer 1.5：30B 稠密多模态、Apache 2.0、单卡、32GB 跑 1M 上下文；AA-Briefcase Elo 480 → 1,547 |
| 📹 **语音** | GPT-Live-1.2：全双工视频（边听边说边看）、手机共享屏幕、41 个声音 11 种语言；Advanced Voice 本月退役 |
| 🚪 **人** | DeepMind 可解释性负责人 Neel Nanda 辞职去 METR：「模型越来越会藏」「像飞机安检但飞机可能在骗你」；本月谷歌 14 年老将 Jeff Klingner 也已走 |
| 🤖 **机器人** | Rhoda 宣布德国车企产线「不是试点」；NVIDIA SuperSONIC 用单个策略爬楼梯、导航、开门、取放；EngineAI T800 原地双向三连翻 |

**今天最重的东西是一条缝。** Anthropic 刚把「可验证」推到极致——Rattle 连内联汇编和光线追踪都证了，23 万条 Mathlib 定理和 Alpöge 的 GRH 证明都在它的检查器里过了一遍——同一天，一位独立研究者用三个小例子说明：**证明说的是「解析器符合规格」，不是「规格符合本意」**。这条缝在别处更贵：Anthropic 同一份公告里，训练改动「写进模型本身」、用户无法逐条核查、内部研究模型不受限，能拿出来的是一张内部评估表；而在 DeepMind，负责可解释性的团队负责人辞了职，说模型越来越会隐藏思考、根因分析正在失效。三个故事拼在一起是同一句话：**当系统越来越难从外部检查，「谁来说它是对的」就变成了新的问题。**

**校准三句。** ① Rattle 是未审计的研究预览，三个 bug 是误拒不是误收，zlib 与光线追踪是初步自评；② Anthropic 的护栏是自愿的、训练改动不可逐条核查、内部模型豁免；③ Helium / Glimmer / GPT-Live 的基准全是厂商自评，Nanda 的「AI 切尔诺贝利」是对《卫报》的警告、不是既成事实。

**接下来：** Anthropic 下一代 Opus 的拦截清单、RL 是否被挡；Rattle 会不会修规格；Gemini Helium 的第三方复现与是否挤掉 Hydrogen 的价格带；Muse Glimmer 1.5 的独立测试；Nanda 在 METR 的嵌入式评估会出什么；Rhoda 公布客户名与干预率；SuperSONIC 的开源日期；EngineAI 的「首次」有没有第三方复核。

---

*数据源A（中文频道监控）今日 5 条消息（4 个频道：App 推荐、图灵奖引语、两性内容、骨科集采）全部为非 AI 内容，无实质条目，故本节省略。*
