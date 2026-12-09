# 用 AI 开发的游戏精选

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e2a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> 全网最火的 AI 开发游戏合集 —— 用 ChatGPT、Claude、Gemini、Codex、Cursor 等工具制作的游戏。

**Default language**: [README.md](README.md) (English)

本列表聚焦**用 AI 制作的游戏** —— 由大模型写代码、生成素材、或两者兼而有之。同时也收录**AI 原生游戏**（模型本身是玩法的一部分）。收录依据是真实数据：GitHub star、试玩量、销量、DAU 和独立媒体报道。

*最后更新：2026-12-09 · 60+ 条目 · 链接均已核对*

---

## 目录

- [🔥 热度榜 —— 当下最火](#-热度榜--当下最火)
- [🎮 按 AI 工具分类](#-按-ai-工具分类)
  - [Claude / Claude Code](#claude--claude-code)
  - [ChatGPT / Codex](#chatgpt--codex)
  - [Gemini 及其他](#gemini-及其他)
- [🕹️ 按引擎分类](#️-按引擎分类)
  - [Three.js / WebGL](#threejs--webgl)
  - [Canvas —— 无引擎](#canvas--无引擎)
  - [Phaser](#phaser)
  - [Godot / Unity / Unreal](#godot--unity--unreal)
- [🤖 AI 原生游戏 —— 模型即游戏](#-ai-原生游戏--模型即游戏)
- [🛠️ 框架、引擎与生成器](#️-框架引擎与生成器)
- [📝 提示词合集与教程](#-提示词合集与教程)
- [🎁 Claude Code Mods —— 等 AI 干活时玩两把](#-claude-code-mods--等-ai-干活时玩两把)
- [📊 榜单与数据源](#-榜单与数据源)
- [贡献指南](#贡献指南)
- [许可](#许可)

---

## 🔥 热度榜 —— 当下最火

有数据支撑的作品，按影响力而非时间排序。

| 游戏 | 简介 | AI 工具 | 数据 |
| --- | --- | --- | --- |
| [Claude of Duty](https://github.com/mshumer/Claude-of-Duty) | 浏览器 FPS，CoD 级别，**5.5 万行代码**、11 个子系统。零美术资产 —— 纹理、网格、动画和声音全部在加载时由代码生成，Three.js r180 + WebGL2。 | Claude Opus 5（单条提示词） | **3k+ GitHub star**，MIT |
| [Death by AI](https://deathbyai.gg) | 派对游戏：写下你的求生方案，AI 裁判决定你死不死。Jackbox + LLM 裁判。 | LLM 裁判 | **3 个月 2000 万玩家**，上线 3 天峰值 **70 万 DAU**，a16z 领投 200 万美元 |
| [Slotbound](https://store.steampowered.com/) | 老虎机 + 自动战斗肉鸽，单人开发者的首款 AI 游戏。 | AI 辅助 | **48 小时 5 万份**，**第 3 天 10 万份**，收入 35.6 万美元，峰值同时在线 3 万，发售前愿望单 10 万 |
| [38-0-0](https://apps.apple.com/) | Deniz Sancar 制作的足球选秀游戏。 | Claude Code | **英国 iOS 免费榜第一**，iOS 约 30 万 + Android 70 万+ 下载 |
| [Battle Drones](https://vibegamedb.com/en/games/battle-drones) | 多模型对战 RTS —— 每 5 秒暂停一次，让各家模型读局势、下指令。Apache 2.0 开源；开源 24 小时内就被 fork 成完整蒸汽朋克重制版 *Panache*。 | Claude Code | Apache-2.0，媒体广泛报道 |
| [Void Balls](https://vibegamedb.com/) | 弹幕跳台：2.9 万行 C#、173 个脚本、88 个测试文件、5 种敌人、15 种强化道具 —— **10 天**完成。 | 8 个并行 Claude Code 智能体 | 素材来自 Flux / Recraft / ElevenLabs |
| [awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) | 300 个可玩作品 + 172 个视频演示的精选目录，由 Claude Fable 5.2 制作，链接每日核查。 | Claude Fable 5.2 | **2161 star**，27 天内 130 fork |
| [Oasis](https://github.com/etched-ai/open-oasis) | 交互式世界模型 —— 没有游戏引擎，扩散 Transformer 根据 WASD 输入逐帧生成画面。 | 神经世界模型 | **2100+ star**，MIT，放出 500M 权重 |
| [Whispers from the Star](https://store.steampowered.com/app/3730100/Whispers_from_the_Star/) | 蔡浩宇（原米哈游创始人）打造的第一人称对话者（FPT）。开放式 AI 对话，表情与情绪实时生成。 | 多模态 LLM | Steam 首日 **93–95% 好评**，$9.99 |
| [AI Roguelite](https://store.steampowered.com/app/1889620/AI_Roguelite/) | 第一款「所有实体均由 AI 生成」的 RPG。没有地图、物品或配方 —— DM 永远在线且无限。 | LLM 作为游戏引擎 | **83% 好评**，$14.99，2026 年推出新 DLC |
| [Claude of Duty: VibeZone](https://claudeofduty.xyz) | 浏览器里 vibe coding 出的大逃杀游戏。 | Claude | Foundplay **7500 次试玩** |
| [Neon Intercept](https://gameer.io) | 霓虹赛博都市快递追逐，支持手机。 | Gameer AI | **9300 次试玩**，Foundplay 排名第一 |
| [World of Claudecraft](https://worldofclaudecraft.com) | 浏览器 MMO，多人，支持手机。 | Claude | **5200 次试玩** |
| [Opus 5.5 NBA 2K](https://genex.games) | 单人篮球：运球、投篮、扣篮。 | Claude Opus 5.5 | **4600 次试玩** |
| [Ride Tales](https://ridetales.lumaris.works) | 在地球上任意驾驶，带任务系统。 | AI 辅助 | **3000 次试玩** |

---

## 🎮 按 AI 工具分类

### Claude / Claude Code

- **[Claude of Duty](https://github.com/mshumer/Claude-of-Duty)** —— 单条提示词生成 5.5 万行 FPS；完整提示词和工程方法论（截图工具、逐像素回归、帧率剖析、对抗评审）全部开源，MIT。
- **[Battle Drones](https://vibegamedb.com/en/games/battle-drones)** —— MIT 开源多模型 RTS，发布 24 小时内被 fork 成 *Panache*。
- **[Void Balls](https://vibegamedb.com/)** —— 8 个并行智能体 10 天写出 2.9 万行 C#；素材用 Flux 2D + Recraft V4 Pro，音频用 ElevenLabs。
- **[Grumbulus](https://app.cinevva.com/zh-CN/news/2026-03-22-solo-devs-shipping-games-with-ai)** —— 扮演摧毁城市的雷暴云。1.5 万行原生 JS，程序化音频、视差渲染，两晚完成，无框架无引擎。
- **[Catvivors](https://store.steampowered.com/)** —— 扮演猫咪的 Roguelite 自动战斗游戏。AI 研究员 Przemek Chojecki 于 2026-03-13 上架 Steam EA，用 Claude Code 和 Codex 制作。
- **[MicroPlastic Blaster](https://marcdeller.com)** —— Marc Deller 制作的科普射击游戏。**115 个版本**，从 200 行滚到 2000+ 行，始终是单文件零依赖 HTML。约 6 小时用自然语言提示词完成；图片用 Nano Banana，音乐用 Lyria，音效用 Web Audio 合成。Firebase 实时排行榜。
- **[Wave Racer / INK TIDE](https://wave-racer.vercel.app/)** —— 约 2000 字的单条提示词 → 美式卡通快艇竞速，Opus 5 生成，约 6.9 亿 token / 423 美元。Codex 里用 GPT-5.6 Sol + Luna Max 花约 5 小时、5 美元做了粗装版。
- **[Vibe Fighter](https://vibegamedev.com/resources/vibe-fighter)** —— 完整街霸式格斗游戏，零手写代码。Cursor + Codex + Opus 4.8 + GPT Images 2.0。轻重攻击、格挡、能量条、角色专属必杀连段、回合制和 1vAI 一应俱全。
- **[WotAI Games](https://wotai.dev)** —— 用 Claude Code 从零复刻 10 款街机经典（吃豆人、俄罗斯方块、太空侵略者、贪吃蛇、Flappy Bird…）。Next.js + HTML Canvas + Vercel，带排行榜和触控。
- **[Vectoroids](https://github.com/rgmarquez/claude-code-fable-game)** —— 1979 年《Asteroids》致敬作，**完整初始提示词**作为 `.notes/initial-prompt.md` 提交进仓库。纯 ES6 模块、无打包器、TDD、Playwright 截图测试。
- **[The Binding of Isaac: Repentance+ (Browser)](https://tboi.online)** —— 用 Claude 移植到浏览器的以撒悔恨+。2500 次试玩。
- **[Claude of Duty: VibeZone](https://claudeofduty.xyz)** / **[World of Claudecraft](https://worldofclaudecraft.com)** —— 见热度榜。
- **[1 in 8 Billion](https://vibegamedb.com/en/games/1-in-8-billion)** / **[Outrun 2026 (Amstrad CPC 6128)](https://vibegamedb.com/en/games/outrun-2026-amstrad-cpc)** —— VibeGameDB 趋势榜，Claude / Claude Code。
- **[Planet Opus 5.5](https://ohmyunicorn.com)** —— AI 用 14 分钟造出的小行星。

### ChatGPT / Codex

- **[산사 (Sansa)](https://vibegamedb.com/en/games/sansa)** —— VibeGameDB 趋势榜第一（2026 年 11 月），Codex 制作，仅韩语。
- **[Hex Reverse](https://vibegamedb.com/en/games/hex-reverse)** —— Codex 制作，2026 年 10 月趋势榜。
- **[Void Explorer](https://vibegamedb.com/en/games/void-explorer)** —— 飞船探索游戏，Codex，2026 年 9 月。
- **[야구 못하면 또 환생함: 투수 키우기](https://vibegamedb.com/en/games/yagu-mothamyeon-tto-hwansaengham)** —— 韩语棒球投手肉鸽，Codex。
- **[Floniks 七步法流水线](https://github.com/rust_bevy_lua_game)** —— Rust/Bevy/Lua 引擎（Rust 负责渲染，Lua 负责玩法，命令队列解耦两端）。Claude Code 编排，**Floniks MCP** 提供生成的贴图/音乐/TTS；WASM 输出直接在浏览器玩。
- **[38-0-0](https://apps.apple.com/)** —— 英国 iOS 免费榜第一；iOS + Android 合计约 100 万下载。

### Gemini 及其他

- **[Dr. Drive 3D Car Simulator](https://claude.ai)** —— 用 Gemini 4.0 Argon 制作的 3D 汽车模拟器。
- **[Bank and Boat](https://bank-and-boat.grok.me)** —— 用 Grok Build 制作的免费钓鱼游戏，设计来自一位独立钓友。
- **[Perigee](https://csaf.itch.io/perigee)** —— 你只能移动月亮的上帝模拟游戏，用 AI 制作。
- **[Turkish Hairlines](https://kral.games)** —— 虚构诊所恶搞游戏，12 个病例；Brothers IT 用 AI 辅助美术和代码。

---

## 🕹️ 按引擎分类

### Three.js / WebGL

- **[Claude of Duty](https://github.com/mshumer/Claude-of-Duty)** —— Three.js r180 + WebGL2，100% 程序化素材。
- **[Wave Racer / INK TIDE](https://wave-racer.vercel.app/)** —— Vite + TypeScript + Three.js，无外部资源。
- **[HEAT](https://vibegamer.io/blog/webgl-games)** —— 1986 年霓虹迈阿密开放世界驾驶游戏，自研 WebGL2 渲染器（不用 three.js）。
- **[The Lost Storm](https://vibegamer.io/blog/webgl-games)** —— Three.js + TypeScript 等距视角动作 RPG，无引擎。
- **[Baron](https://vibegamer.io/blog/webgl-games)** —— 双翼机飞行游戏，Three.js + WebGL2，美术全由代码生成。
- **[Castle Valley](https://vibegamer.io/blog/webgl-games)** —— 油画风格剑斗，约 250 万个笔触。
- **[fly.pieter.com](https://fly.pieter.com)** —— Three.js 多人空战。
- **[Snowball](https://vibegamer.io/blog/webgl-games)** —— Three.js 多人滚雪球。
- **18 款浏览器 3D 游戏**，见 [Vibes Gamer 的 WebGL 盘点](https://vibegamer.io/blog/webgl-games)，均在手机上测试过。

### Canvas —— 无引擎

> *「Canvas 是 vibe coding 游戏的甜区 —— API 简单、训练数据充足，几乎没有『AI 生成的坏抽象』空间。」* —— WotAI

- **[WotAI Games](https://wotai.dev)** —— 10 款街机经典，Next.js + HTML Canvas + Claude Code。
- **[MicroPlastic Blaster](https://marcdeller.com)** —— 单文件 HTML5 Canvas，115 次迭代。
- **[Floppy Brawler](https://floppybrawler.vercel.app)** —— 物理格斗。
- **[Blockzilla](https://blockzilla.io)** —— 扮演哥斯拉摧毁纽约。

### Phaser

- **[Vibe Fighter](https://vibegamedev.com/resources/vibe-fighter)** —— 用 Phaser skills + Character Gym + Playground 工作流做的完整格斗游戏。
- **[VibeGame（南大 PRLab × 南洋理工）](https://www.yeyulingfeng.com/a/1532942.html)** —— AI 原生引擎 + 自进化多智能体框架，Apache-2.0，约 268 star。一组 Agent 负责实现，另一组试玩、截图验证、写反思报告，问题自动回流修复。8 个原型包括文明、空洞骑士 Boss 战、KOF、地牢肉鸽、水果忍者、像素只狼和 AI 狼人杀。

### Godot / Unity / Unreal

- **[Orca Engine](https://github.com/orca-gamedev/orca-engine)** —— 编辑器内嵌聊天机器人，对 Godot 4 工程有完全访问权：读写/创建/删除文件、函数级索引（比按行切块聪明约 2.7 倍）、信号流调试、风格一致的图片生成。C++，85+ star。*注意：上游 Godot 是 MIT；Simplifine 自研部分为非商用 source-available。*
- **[盒中小世界 / Microverse In Box](https://store.steampowered.com/app/3902630/Microverse_In_Box/)** —— 8 个 AI 角色拥有独立人格、长期记忆和自主行动，生活在 Godot 4 小镇里。MIT 开源，支持 7 种 AI 模型和 Ollama 本地部署。
- **[3AGameFactory](https://github.com/OpenDCAI/GameFactory-3A)** —— 北大 OpenDCAI 的 3A 游戏资产 + 代码框架。Apache-2.0，发布两月接近千星。支持 UE5 / Blender / Unity / Godot 4 / three.js。

---

## 🤖 AI 原生游戏 —— 模型即游戏

这里的 LLM 不是开发工具，而是核心玩法。

| 游戏 | 亮点 | 开发商 | 数据 |
| --- | --- | --- | --- |
| [AI Roguelite](https://store.steampowered.com/app/1889620/AI_Roguelite/) | 所有实体即时生成；合理性检定 + 掷骰 + AI 叙事 | Max Loh | 83% 好评，$14.99 |
| [历史模拟器：崇祯](https://store.steampowered.com/app/4304230/_/) | 用自然语言写圣旨，三层 AI 推演 | 青干工作室 | 国内首款商业化 AI 原生游戏；次日留存 75%，平均在线 7 小时，¥48 + Token |
| [盒中小世界 / Microverse In Box](https://store.steampowered.com/app/3902630/Microverse_In_Box/) | 以上帝视角观察和干预 8 个 AI 角色的社会 | KsanaDock | MIT 开源 |
| [昭阳传](https://store.steampowered.com/) | AI 智能体 NPC 会记仇、会报恩；动态剧情肉鸽 | 元象 XVERSE | **89% 好评**，Steam 上口碑最好的 AI 游戏之一 |
| [Whispers from the Star](https://store.steampowered.com/app/3730100/Whispers_from_the_Star/) | 与坠落异星女孩开放式语音/视频对话，表情实时生成 | Anuttacon（蔡浩宇） | 首日 93–95% 好评 |
| [Hostage Down](https://store.steampowered.com/app/4596790/Hostage_Down/) | 打字或说话与绑匪谈判，没有对话树 | — | 2026-06-10 发售 |
| [Death by AI](https://deathbyai.gg) | AI 裁判决定你的求生方案是否成立 | Little Umbrella | 2000 万玩家，70 万 DAU |
| [Mentiss Werewolf: Human vs AI](https://store.steampowered.com/app/4586780/Mentiss_Werewolf_Human_vs_AI/) | 跟 Claude、GPT、Gemini 玩狼人杀；18 种角色，AI 会推理、骗人、带节奏 | mentiss.ai | Steam |
| [AI2U – With You 'Til The End](https://store.steampowered.com/app/2880730/AI2U_With_You_Til_The_End/) | 病娇 AI 女友，独立情感系统和记忆 | — | Steam |
| [逆水寒 · 造梦模式](https://n.163.com) | 语音/文字指挥剧情，AI 生成场景、人物、对话和结局 | 网易 | 2026-04-03 上线即登顶手游热度榜 |
| [和平精英 · 绝地指挥 2.0](https://gp.qq.com) | AI 队友听得懂战术黑话，会架枪救援、开麦吐槽 | 腾讯 | 1.1 亿玩家，日均活跃 1770 万 |
| [超自然行动组 · AI 大模型挑战](https://www.163.com) | 大模型驱动的「假人」会模仿玩家、卧底偷袭 | 巨人网络 | 上线 2 个月 AI 对局 2500 万场 |
| [蛋仔派对 · 模型 AIGC](https://party.163.com) | 自然语言生成关卡和皮肤 | 网易 | 玩家共创内容突破百万条 |
| [EVE](https://www.natureselect.ai) / [猫箱](https://www.catbox.ai) / [星野](https://www.xingye.ai) / [PolyBuzz](https://www.polybuzz.ai) | AI 角色扮演 / 陪伴 | Nature Select / 字节跳动 / MiniMax / 作业帮 | 见 [2026 AI 游戏 TOP20](http://www.enet.com.cn/article/2026/1010/A202610101277943.html) |

---

## 🛠️ 框架、引擎与生成器

- **[Oasis](https://github.com/etched-ai/open-oasis)** —— 交互式世界模型：DiT + ViT-VAE，WASD 条件逐帧生成。500M 权重，MIT。
- **[OpenGame](https://github.com/leigest519/OpenGame)** —— 端到端网页游戏生成 Agent（港中文 MMLab，2026 年 4 月）。GameCoder-27B 三阶段训练；Template + Debug skills；OpenGame-Bench 从构建健康、视觉可用、意图对齐三维度打分。
- **[3AGameFactory](https://github.com/OpenDCAI/GameFactory-3A)** —— 3A 游戏资产 + 引擎代码工厂。图片 / 3D（Meshy、Hunyuan3D）/ 动作（Puppeteer + MoMask）/ 音频 / CG 视频（MiniMax H3）。
- **[VibeGame（Hugging Face）](https://huggingface.co/blog)** —— 声明式 XML 语法做 3D 游戏：three.js + rapier + bitECS。自带 `llms.txt`，让引擎文档成为模型的初始上下文。
- **[VibeGame（南大 PRLab × 南洋理工）](https://www.yeyulingfeng.com/a/1532942.html)** —— 基于 Phaser、Claude Code 和 Codex 的自进化多智能体游戏框架。
- **[Orca Engine](https://github.com/orca-gamedev/orca-engine)** —— Godot 4 + 编辑器内嵌 AI Agent。
- **[Floniks](https://github.com/rust_bevy_lua_game)** —— Rust/Bevy/Lua 游戏引擎 + MCP 资产流水线。
- **[Rosebud AI](https://rosebud.ai)** —— 对话即生成完整 JS 游戏；Jeff Dean 和 Ilya Sutskever 投资。
- **[Seele](https://seele.ai)** —— 一句话生成 3D 游戏。百度 / 美图 Pre-A 轮投资。
- **[Playables Builder](https://playables.com)** —— Google/YouTube 官方 AI 游戏生成器，基于 Gemini 3。
- **[WebSim](https://websim.ai)** —— 自然语言生成可玩网页原型。融资 1100 万美元。
- **[RPGGO](https://rpggo.ai)** —— AI 驱动的 RPG / 文字冒险创作平台，text-to-openworld。
- **[KuranGames / Funloom AI](https://www.kurangames.com)** —— 上传 Word/PDF，一键生成叙事游戏。
- **[Claude Fable 5.2](https://www.anthropic.com)** —— 一条提示词生成完整可玩游戏（Snake、Strata、Duino…）。另见 [awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2)。
- **[Gameer](https://gameer.io)** / **[VibeGameDev](https://vibegamedev.com)** —— 带活跃游戏目录的 AI 游戏制作平台。

---

## 📝 提示词合集与教程

- **[20 个项目提示词合订本](https://www.yeyulingfeng.com/a/1532942.html)** —— OpenGame、MicroPlastic Blaster、WotAI、Vectoroids 等的逐字原文提示词，外加两个结构化模板。
- **[Vectoroids `initial-prompt.md`](https://github.com/rgmarquez/claude-code-fable-game)** —— 提交进仓库的完整真实游戏提示词，学习提示词结构的最佳单篇文档。
- **[Vibe Fighter 教程](https://vibegamedev.com/resources/vibe-fighter)** —— 分步 Phaser vibe coding 课程，免费源码 + [视频](https://youtube.com/watch?v=en37mtF42eQ)。
- **[Floniks 七步法](https://www.yeyulingfeng.com/a/1532942.html)** —— 智能体就绪仓库 → 一句话需求 → 代码 + MCP 素材 → 测试、自修 bug、自动提交 → WASM 构建。
- **[五步入门法](https://www.yeyulingfeng.com/a/1532942.html)** —— 一句话玩法 → 单文件 Canvas → 一次只改一件事 → 版本控制 → 素材交给多模态 AI。
- **八段式提示词骨架**：`Goal` / `Player does` / `Win + lose` / `Must ship` / `Visual refs` / `Tech + limits` / `Do NOT` / `Done when`。

---

## 🎁 Claude Code Mods —— 等 AI 干活时玩两把

2026 年 10 月 1 日 Claude Code 上线 Mods 后两天，GitHub 就冒出一批「while Claude works」游戏：Claude 干活时游戏开跑，需要你回答时立刻冻结。

- **[claude-arcade](https://github.com/zaho92/claude-arcade)** —— 打砖块、贪吃蛇、Merge、扫雷、猜数字五合一，约 5100 行；`/arcade` 开面板，四个事件实现冻结逻辑。
- **[Clawd Quest](https://github.com/sangularvilue)** —— Claude 的每个动作都变成游戏事件：编辑文件掉能量豆、跑命令降 context、工具报错爬进一只 bug。
- **[intermission](https://github.com/jarrodwatts)** —— 后台无窗口跑 Doom 引擎 Odamex，共享内存把画面画进终端，和所有「同样在等 Claude 的人」死斗。

---

## 📊 榜单与数据源

本列表基于公开且持续更新的来源，而非一次性炒作：

- **[VibeGameDB — Trending AI-Made Games](https://vibegamedb.com/en/rankings/trending-ai-made-games)** —— 按过去 90 天独立媒体报道排名。可按平台（Browser / GitHub / Steam / App Store / itch.io）和 AI 工具筛选。
- **[Foundplay — Best AI Games](https://foundplay.io/lists/best-ai-games)** —— 262 款 AI 游戏，按试玩量排名。收录有据可查：AI 游戏 jam、AI 制作平台、创作者声明。
- **[Vibes Gamer — 18 款 WebGL 游戏](https://vibegamer.io/blog/webgl-games)** —— 手机实测的浏览器 3D 游戏。
- **[AI 原生游戏全景报告 2025–2026](https://nexworld.wiki/tw/ai-games/ai-games-panorama-2026)** —— 14 款游戏的行业报告，三层 AI 参与度模型，趋势分析。
- **[2026 AI 游戏 TOP20](http://www.enet.com.cn/article/2026/1010/A202610101277943.html)** —— 中国市场排名。
- **[开源 AI 游戏合集，20 个项目](https://www.yeyulingfeng.com/a/1532942.html)** —— 每个项目都附图、提示词和链接。
- **[Cinevva — 独立开发者用 AI 上线完整游戏](https://app.cinevva.com/zh-CN/news/2026-03-22-solo-devs-shipping-games-with-ai)** —— 2026 年 3 月完整 AI 游戏发布潮。

---

## 贡献指南

欢迎贡献，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

收录门槛：**必须有证据表明大模型参与了游戏制作** —— 公开提示词、创作者声明、AI 游戏 jam 参赛、含 AI 生成代码的仓库，或独立媒体报道。人气是加分项，但不是必需；优秀的小项目同样欢迎。

每条请包含：名称、一句话简介、可玩/源码链接、所用 AI 工具，以及（如有）人气数据。

---

## 许可

[MIT](LICENSE) © 2026 awesome-ai-made-games 贡献者
