# Awesome AI-Made Games

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e2a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)

> A curated list of the hottest games built with AI — ChatGPT, Claude, Gemini, Codex, Cursor and friends.

**中文版**: [README.zh-CN.md](README.zh-CN.md)

This list focuses on **games made with AI** — where a language model wrote the code, generated the assets, or both. It also covers **AI-native games**, where the model is part of the game loop itself. Entries are ranked by real signals: GitHub stars, play counts, sales, DAU, and independent media coverage.

*Last updated: 2026-12-09 · 60+ entries · Every link checked*

---

## Contents

- [🔥 Hall of Fame — The Hottest Right Now](#-hall-of-fame--the-hottest-right-now)
- [🎮 Games by AI Tool](#-games-by-ai-tool)
  - [Claude / Claude Code](#claude--claude-code)
  - [ChatGPT / Codex](#chatgpt--codex)
  - [Gemini & Others](#gemini--others)
- [🕹️ Games by Engine](#️-games-by-engine)
  - [Three.js / WebGL](#threejs--webgl)
  - [Canvas — No Engine](#canvas--no-engine)
  - [Phaser](#phaser)
  - [Godot / Unity / Unreal](#godot--unity--unreal)
- [🤖 AI-Native Games — The Model Is the Game](#-ai-native-games--the-model-is-the-game)
- [🛠️ Frameworks, Engines & Generators](#️-frameworks-engines--generators)
- [📝 Prompt Collections & Tutorials](#-prompt-collections--tutorials)
- [🎁 Claude Code Mods — Games While You Wait](#-claude-code-mods--games-while-you-wait)
- [📊 Rankings & Data Sources](#-rankings--data-sources)
- [Contributing](#contributing)
- [License](#license)

---

## 🔥 Hall of Fame — The Hottest Right Now

The ones with numbers behind them. Sorted by reach, not by recency.

| Game | What it is | AI tool | The numbers |
| --- | --- | --- | --- |
| [Claude of Duty](https://github.com/mshumer/Claude-of-Duty) | Browser FPS, CoD-scale, **55,000 lines** across 11 subsystems. Zero art assets — every texture, mesh, animation and sound is generated in code at load time using Three.js r180 + WebGL2. | Claude Opus 5 (one prompt) | **3k+ GitHub stars**, MIT |
| [Death by AI](https://deathbyai.gg) | Party game: write your survival plan, an AI judge decides if you live.Jackbox meets LLM referee. | LLM judge | **20M players in 3 months**, peak **700k DAU** in 3 days, $2M led by a16z Speedrun |
| [Slotbound](https://store.steampowered.com/) | Slots + auto-battler roguelite. A solo dev's first AI-built game. | AI-assisted | **50k copies in 48h**, **100k by day 3**, $356k revenue, 30k peak concurrent, 100k wishlists before launch |
| [38-0-0](https://apps.apple.com/) | Football draft game by Deniz Sancar. | Claude Code | **#1 free iOS game in the UK**, ~300k iOS + 700k+ Android downloads |
| [Battle Drones](https://vibegamedb.com/en/games/battle-drones) | Multi-model RTS — models pause every 5s to read the board and issue orders. MIT-open sourced; forked into a full steampunk remake (*Panache*) within 24 hours. | Claude Code | Apache-2.0, widely covered |
| [Void Balls](https://vibegamedb.com/) | Bullet-heaven platformer: 29,000 lines of C#, 173 scripts, 88 test files, 5 enemy types, 15 powerups — in **10 days**. | 8 parallel Claude Code agents | Assets from Flux / Recraft / ElevenLabs |
| [awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2) | Curated directory of 300 playable works + 172 video demos made with Claude Fable 5.2, links checked daily. | Claude Fable 5.2 | **2,161 stars**, 130 forks in 27 days |
| [Oasis](https://github.com/etched-ai/open-oasis) | Interactive world model — no game engine. A diffusion transformer generates every frame from WASD input. | Neural world model | **2,100+ stars**, MIT, 500M weights released |
| [Whispers from the Star](https://store.steampowered.com/app/3730100/Whispers_from_the_Star/) | First-Person Talker by Cai Haoyu (ex-miHoYo founder). Open AI dialogue with real-time facial expression and emotion. | Multimodal LLM | **93–95% positive** on Steam day one, $9.99 |
| [AI Roguelite](https://store.steampowered.com/app/1889620/AI_Roguelite/) | The first RPG where *every* entity is AI-generated. No maps, items or recipes — the DM is always-on and infinite. | LLM as game engine | **83% positive**, $14.99, new DLC in 2026 |
| [Claude of Duty: VibeZone](https://claudeofduty.xyz) | Warzone-style battle royale, vibe-coded in a browser tab. | Claude | **7.5k plays** on Foundplay |
| [Neon Intercept](https://gameer.io) | Courier chase through a neon cyber city, phone-friendly. | Gameer AI | **9.3k plays** — #1 on Foundplay |
| [World of Claudecraft](https://worldofclaudecraft.com) | Browser MMO, multiplayer, phone-friendly. | Claude | **5.2k plays** |
| [Opus 5.5 NBA 2K](https://genex.games) | Solo hoops: dribble, shoot, dunk. | Claude Opus 5.5 | **4.6k plays** |
| [Ride Tales](https://ridetales.lumaris.works) | Drive anywhere on Earth with quests. | AI-assisted | **3k plays** |

---

## 🎮 Games by AI Tool

### Claude / Claude Code

- **[Claude of Duty](https://github.com/mshumer/Claude-of-Duty)** — 55k-line FPS from one prompt; the full prompt and engineering methodology (screenshot tooling, pixel regression, frame profiling, adversarial review) are open source. MIT.
- **[Battle Drones](https://vibegamedb.com/en/games/battle-drones)** — MIT-licensed multi-model RTS, forked into *Panache* within 24h of release.
- **[Void Balls](https://vibegamedb.com/)** — 29k lines of C# in 10 days with 8 parallel agents; art via Flux 2D + Recraft V4 Pro, audio via ElevenLabs.
- **[Grumbulus](https://app.cinevva.com/zh-CN/news/2026-03-22-solo-devs-shipping-games-with-ai)** — A thunderstorm cloud that destroys cities. 15,000 lines of vanilla JS, procedural audio, parallax rendering — built in two nights, no framework, no engine.
- **[Catvivors](https://store.steampowered.com/)** — Roguelite auto-battler where you play a cat. Released to Steam Early Access on 2026-03-13 by AI researcher Przemek Chojecki; built with Claude Code and Codex.
- **[MicroPlastic Blaster](https://marcdeller.com)** — Edutainment shooter by Marc Deller. **115 versions**, 200→2,000+ lines, still a single zero-dependency HTML file. Built in ~6 hours with natural-language prompts; images by Nano Banana, music by Lyria, SFX synthesized with Web Audio. Firebase leaderboard.
- **[Wave Racer / INK TIDE](https://wave-racer.vercel.app/)** — One ~2,000-word prompt → cartoon speedboat racer via Opus 5. ~690M tokens / $423. A $5 re-creation with GPT-5.6 Sol + Luna Max in Codex took ~5 hours.
- **[Vibe Fighter](https://vibegamedev.com/resources/vibe-fighter)** — Full Street Fighter-style fighter, zero hand-written code. Cursor + Codex + Opus 4.8 + GPT Images 2.0. Complete light/heavy attacks, blocking, super meter, character-specific combos, rounds and 1vAI.
- **[WotAI Games](https://wotai.dev)** — 10 arcade classics (Pac-Man, Tetris, Space Invaders, Snake, Flappy Bird…) cloned with Claude Code. Next.js + HTML Canvas + Vercel, with leaderboards and touch controls.
- **[Vectoroids](https://github.com/rgmarquez/claude-code-fable-game)** — A 1979 *Asteroids* tribute with **the complete initial prompt committed** as `.notes/initial-prompt.md`. Pure ES6 modules, no bundler, TDD, Playwright screenshot tests.
- **[The Binding of Isaac: Repentance+ (Browser)](https://tboi.online)** — Isaac Repentance+ ported to the browser with Claude. 2.5k plays.
- **[Claude of Duty: VibeZone](https://claudeofduty.xyz)** / **[World of Claudecraft](https://worldofclaudecraft.com)** — See Hall of Fame.
- **[1 in 8 Billion](https://vibegamedb.com/en/games/1-in-8-billion)** / **[Outrun 2026 (Amstrad CPC 6128)](https://vibegamedb.com/en/games/outrun-2026-amstrad-cpc)** — Trending on VibeGameDB, Claude / Claude Code.
- **[Planet Opus 5.5](https://ohmyunicorn.com)** — A tiny planet an AI built in 14 minutes.
- **[Bubble Ocean Friends](https://apps.apple.com/us/app/bubble-ocean-friends/id6835361966)** — Offline sea-creature adventure for ages 6–8 across 13 ocean zones and 64 stages with zero game-over screens and a spoken English, Japanese, and Korean Friend Book for 37 animals ([Google Play](https://play.google.com/store/apps/details?id=com.yong076.oceanfriends) · [Browser Preview](https://ocean-friends.vercel.app/)). Built with Claude Code and HTML5 Canvas.

### ChatGPT / Codex

- **[산사 (Sansa)](https://vibegamedb.com/en/games/sansa)** — #1 trending AI-made game on VibeGameDB (Nov 2026), built with Codex. Korean only.
- **[Hex Reverse](https://vibegamedb.com/en/games/hex-reverse)** — Codex-built, trending Oct 2026.
- **[Void Explorer](https://vibegamedb.com/en/games/void-explorer)** — Spaceship-over-planet exploration, Codex, Sep 2026.
- **[야구 못하면 또 환생함: 투수 키우기](https://vibegamedb.com/en/games/yagu-mothamyeon-tto-hwansaengham)** — Korean baseball pitcher roguelite, Codex.
- **[Floniks Seven-Step Pipeline](https://github.com/rust_bevy_lua_game)** — Rust/Bevy/Lua engine (Rust renders, Lua handles gameplay, command queue decouples them). Claude Code orchestrates; **Floniks MCP** supplies generated textures/music/TTS; WASM output runs in the browser.
- **[38-0-0](https://apps.apple.com/)** — UK #1 free iOS game; ~1M combined downloads.

### Gemini & Others

- **[Dr. Drive 3D Car Simulator](https://claude.ai)** — 3D car simulator built in Gemini 4.0 Argon.
- **[Bank and Boat](https://bank-and-boat.grok.me)** — Free fishing game built with Grok Build; design by a solo angler.
- **[Perigee](https://csaf.itch.io/perigee)** — God game where you only move the moon. Made with AI.
- **[Turkish Hairlines](https://kral.games)** — Fictional clinic parody, 12 cases; AI-assisted art and code by Brothers IT.

---

## 🕹️ Games by Engine

### Three.js / WebGL

- **[Claude of Duty](https://github.com/mshumer/Claude-of-Duty)** — Three.js r180 + WebGL2, 100% procedural assets.
- **[Wave Racer / INK TIDE](https://wave-racer.vercel.app/)** — Vite + TypeScript + Three.js, no external assets.
- **[HEAT](https://vibegamer.io/blog/webgl-games)** — Open-world 1986 Miami driving game with its own WebGL2 renderer (no three.js).
- **[The Lost Storm](https://vibegamer.io/blog/webgl-games)** — Isometric action RPG in Three.js + TypeScript, no engine.
- **[Baron](https://vibegamer.io/blog/webgl-games)** — Biplane flying game, Three.js + WebGL2, all art generated in code.
- **[Castle Valley](https://vibegamer.io/blog/webgl-games)** — Oil-painting-style sword duel, ~2.5 million brush strokes.
- **[fly.pieter.com](https://fly.pieter.com)** — Multiplayer dogfighting, Three.js.
- **[Snowball](https://vibegamer.io/blog/webgl-games)** — Multiplayer snowball fight, Three.js.
- **18 browser 3D games** in [Vibes Gamer's WebGL roundup](https://vibegamer.io/blog/webgl-games), all tested on mobile.

### Canvas — No Engine

> *"Canvas is the sweet spot for vibe coding — simple API, plentiful training data, almost no room for bad AI-generated abstractions."* — WotAI

- **[WotAI Games](https://wotai.dev)** — 10 arcade classics, Next.js + HTML Canvas + Claude Code.
- **[MicroPlastic Blaster](https://marcdeller.com)** — Single-file HTML5 Canvas, 115 iterations.
- **[Floppy Brawler](https://floppybrawler.vercel.app)** — Floppy physics fighting.
- **[Blockzilla](https://blockzilla.io)** — Be the kaiju wrecking New York.

### Phaser

- **[Vibe Fighter](https://vibegamedev.com/resources/vibe-fighter)** — Full fighting game via Phaser skills + Character Gym + Playground workflow.
- **[VibeGame (NJU PRLab × NTU)](https://www.yeyulingfeng.com/a/1532942.html)** — AI-native engine + self-evolving multi-agent framework, Apache-2.0, ~268 stars. Agents implement, playtest, screenshot-verify and write reflection reports; problems flow back automatically. 8 prototypes including Civilization, Hollow Knight boss fight, KOF, dungeon roguelite, Fruit Ninja, pixel Sekiro and AI Werewolf.

### Godot / Unity / Unreal

- **[Orca Engine](https://github.com/orca-gamedev/orca-engine)** — Chatbot with full Godot 4 editor access: read/write/create/delete files, function-level indexing (~2.7× smarter than line chunking), signal-flow debugging, style-consistent image generation. C++, 85+ stars. *Note: upstream Godot is MIT; Simplifine's own parts are non-commercial source-available.*
- **[Microverse In Box](https://store.steampowered.com/app/3902630/Microverse_In_Box/)** — 8 AI characters with distinct personalities, long-term memory and autonomous action in a Godot 4 town. MIT open source, 7 model providers + Ollama local support.
- **[3AGameFactory](https://github.com/OpenDCAI/GameFactory-3A)** — Peking University OpenDCAI's AAA asset + code framework. Apache-2.0, ~1k stars 2 months after release. Supports UE5 / Blender / Unity / Godot 4 / three.js.

---

## 🤖 AI-Native Games — The Model Is the Game

Here the LLM is not a development tool but the core mechanic.

| Game | Hook | Developer | Signal |
| --- | --- | --- | --- |
| [AI Roguelite](https://store.steampowered.com/app/1889620/AI_Roguelite/) | Every entity generated on the fly;合理性 check + dice + AI narration | Max Loh | 83% positive, $14.99 |
| [历史模拟器：崇祯 / Chongzhen Simulator](https://store.steampowered.com/app/4304230/_/) | Write imperial edicts in natural language; 3-layer AI deduction | 青干工作室 | China's first commercial AI-native game; 75% D1 retention, 7h avg session, ¥48 + tokens |
| [盒中小世界 / Microverse In Box](https://store.steampowered.com/app/3902630/Microverse_In_Box/) | Observe and intervene in an 8-agent AI society | KsanaDock | MIT open source |
| [昭阳传 / Zhaoyang Chronicle](https://store.steampowered.com/) | AI-agent NPCs remember grudges and favours; dynamic-story roguelike | XVERSE | **89% positive** — one of the best-reviewed AI games on Steam |
| [Whispers from the Star](https://store.steampowered.com/app/3730100/Whispers_from_the_Star/) | Open voice/video dialogue with a stranded alien girl; real-time expressions | Anuttacon (Cai Haoyu) | 93–95% day-one positive |
| [Hostage Down](https://store.steampowered.com/app/4596790/Hostage_Down/) | Negotiate with a hostage-taker by typing or speaking; no dialogue tree | — | Released 2026-06-10 |
| [Death by AI](https://deathbyai.gg) | AI judge decides who survives your survival plan | Little Umbrella | 20M players, 700k DAU |
| [Mentiss Werewolf: Human vs AI](https://store.steampowered.com/app/4586780/Mentiss_Werewolf_Human_vs_AI/) | Werewolf against Claude, GPT and Gemini; 18 roles, AI bluffs and leads | mentiss.ai | Steam |
| [AI2U – With You 'Til The End](https://store.steampowered.com/app/2880730/AI2U_With_You_Til_The_End/) | Yandere AI girlfriend with independent emotion and memory | — | Steam |
| [逆水寒 · 造梦模式](https://n.163.com) | Voice/text directs story; AI generates scenes, characters and endings | NetEase | #1 mobile trending on launch, 2026-04-03 |
| [和平精英 · 绝地指挥 2.0](https://gp.qq.com) | AI teammates that understand tactical slang, revive you and trash-talk | Tencent | 110M players, 17.7M DAU |
| [超自然行动组 · AI 大模型挑战](https://www.163.com) | LLM-driven "fake players" go undercover and ambush you | Giant Network | 25M AI matches in 2 months |
| [蛋仔派对 · 模型 AIGC](https://party.163.com) | Natural language generates levels and skins | NetEase | 1M+ player-created items |
| [EVE](https://www.natureselect.ai) / [猫箱](https://www.catbox.ai) / [星野](https://www.xingye.ai) / [PolyBuzz](https://www.polybuzz.ai) | AI roleplay / companionship at scale | Nature Select / ByteDance / MiniMax / 作业帮 | See [2026 AI Games TOP20](http://www.enet.com.cn/article/2026/1010/A202610101277943.html) |

---

## 🛠️ Frameworks, Engines & Generators

- **[Oasis](https://github.com/etched-ai/open-oasis)** — Interactive world model: DiT + ViT-VAE, WASD-conditioned frame generation. 500M weights, MIT.
- **[OpenGame](https://github.com/leigest519/OpenGame)** — End-to-end web-game generation agent (CUHK MMLab, Apr 2026). GameCoder-27B trained in 3 stages; Template + Debug skills; OpenGame-Bench scores build health, visual usability and intent alignment.
- **[3AGameFactory](https://github.com/OpenDCAI/GameFactory-3A)** — AAA game asset + engine-code factory. Images / 3D (Meshy, Hunyuan3D) / motion (Puppeteer + MoMask) / audio / CG video (MiniMax H3).
- **[VibeGame (Hugging Face)](https://huggingface.co/blog)** — Declarative XML syntax for 3D games: three.js + rapier + bitECS. Ships `llms.txt` so the engine docs become the model's initial context.
- **[VibeGame (NJU PRLab × NTU)](https://www.yeyulingfeng.com/a/1532942.html)** — Self-evolving multi-agent game framework on Phaser, Claude Code and Codex.
- **[Orca Engine](https://github.com/orca-gamedev/orca-engine)** — Godot 4 with an AI agent embedded in the editor.
- **[Floniks](https://github.com/rust_bevy_lua_game)** — Rust/Bevy/Lua game engine + MCP asset pipeline.
- **[Rosebud AI](https://rosebud.ai)** — Prompt-to-complete-JS-game platform; backed by Jeff Dean and Ilya Sutskever.
- **[Seele](https://seele.ai)** — One sentence → 3D game. Pre-A round from Baidu and Meitu.
- **[Playables Builder](https://playables.com)** — Google/YouTube's official AI game generator based on Gemini 3.
- **[WebSim](https://websim.ai)** — Natural language → playable web prototypes. $11M raised.
- **[RPGGO](https://rpggo.ai)** — AI-driven RPG / text-adventure creation, text-to-openworld.
- **[KuranGames / Funloom AI](https://www.kurangames.com)** — Upload a Word/PDF, get a narrative game.
- **[Claude Fable 5.2](https://www.anthropic.com)** — One prompt → complete playable game (Snake, Strata, Duino…). See also [awesome-fable-5.2](https://github.com/fengyiqicoder/awesome-fable-5.2).
- **[Gameer](https://gameer.io)** / **[VibeGameDev](https://vibegamedev.com)** — AI game makers with active game directories.

---

## 📝 Prompt Collections & Tutorials

- **[The 20-project prompt compilation](https://www.yeyulingfeng.com/a/1532942.html)** — Verbatim prompts from OpenGame, MicroPlastic Blaster, WotAI, Vectoroids and more, plus two reusable structured templates.
- **[Vectoroids `initial-prompt.md`](https://github.com/rgmarquez/claude-code-fable-game)** — A complete, real-world game prompt committed to the repo. The best single document for learning prompt structure.
- **[Vibe Fighter tutorial](https://vibegamedev.com/resources/vibe-fighter)** — Step-by-step Phaser vibe-coding course with free source files and [video](https://youtube.com/watch?v=en37mtF42eQ).
- **[Floniks Seven-Step Method](https://www.yeyulingfeng.com/a/1532942.html)** — From agent-ready repo → one-sentence spec → code + assets via MCP → test, self-fix, auto-commit → WASM build.
- **[A five-step starter](https://www.yeyulingfeng.com/a/1532942.html)** — One-line mechanic → single-file Canvas → one change per prompt → version control → outsource assets to multimodal AI.
- **The 8-part prompt skeleton**: `Goal` / `Player does` / `Win + lose` / `Must ship` / `Visual refs` / `Tech + limits` / `Do NOT` / `Done when`.

---

## 🎁 Claude Code Mods — Games While You Wait

Two days after Claude Code shipped Mods on 2026-10-01, GitHub filled up with "while Claude works" games. The game runs while Claude works and **freezes the instant Claude needs your input**.

- **[claude-arcade](https://github.com/zaho92/claude-arcade)** — Breakout, Snake, Merge, Minesweeper, Guess-the-Number in one plugin. ~5,100 lines; `/arcade` opens the panel; four events implement the freeze logic.
- **[Clawd Quest](https://github.com/sangularvilue)** — Every Claude action becomes a game event: editing a file drops an energy pellet, running a command lowers context, a tool error spawns a bug.
- **[intermission](https://github.com/jarrodwatts)** — Headless Doom engine (Odamex) rendered into the terminal via shared memory — deathmatch with everyone else also waiting for Claude.

---

## 📊 Rankings & Data Sources

This list is built on public, continuously updated sources rather than one-off hype:

- **[VibeGameDB — Trending AI-Made Games](https://vibegamedb.com/en/rankings/trending-ai-made-games)** — Ranks games by independent press coverage in the last 90 days. Filter by platform (Browser / GitHub / Steam / App Store / itch.io) and AI tool.
- **[Foundplay — Best AI Games](https://foundplay.io/lists/best-ai-games)** — 262 AI-made games, ranked by plays. Evidence-based inclusion: AI-game jams, AI makers' own sites, creator disclosures.
- **[Vibes Gamer — 18 WebGL games](https://vibegamer.io/blog/webgl-games)** — Mobile-tested browser 3D games.
- **[AI-Native Games Panorama 2025–2026](https://nexworld.wiki/tw/ai-games/ai-games-panorama-2026)** — 14-game industry report, 3-layer AI involvement model, trend analysis.
- **[2026 AI Games TOP20](http://www.enet.com.cn/article/2026/1010/A202610101277943.html)** — Chinese market ranking.
- **[Open-source AI game collection, 20 projects](https://www.yeyulingfeng.com/a/1532942.html)** — Screenshots, prompts and links for every project.
- **[Cinevva — Solo devs shipping games with AI](https://app.cinevva.com/zh-CN/news/2026-03-22-solo-devs-shipping-games-with-ai)** — March 2026 wave of complete AI-built releases.

---

## Contributing

Contributions are very welcome. See [CONTRIBUTING.md](CONTRIBUTING.md).

The bar for inclusion: **there must be evidence a language model was involved in making the game** — a public prompt, a creator disclosure, an AI-game jam entry, a repo with AI-generated code, or an independent article. Popularity helps but is not required; a great small project belongs here too.

Please include for each entry: name, one-line description, playable/source link, AI tool used, and a popularity signal if you have one.

---

## License

[MIT](LICENSE) © 2026 awesome-ai-made-games contributors
