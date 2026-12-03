# Awesome Recomp [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 一份经典游戏原生 PC 移植的开源项目索引，关注 AI 辅助开发、静态重编译，以及通过源码还原或引擎重写实现的移植。

只收录有开源许可证的项目，只登记项目主页或仓库地址。运行游戏所需的原版数据请按上游说明自行提供。欢迎通过 PR 补充项目。

## 目录

- [AI 辅助移植 AI-Assisted Ports](#ai-辅助移植-ai-assisted-ports)
  - [Nintendo Switch](#nintendo-switch)
  - [Nintendo Switch 2](#nintendo-switch-2)
  - [初代 Xbox Original Xbox](#初代-xbox-original-xbox)
  - [Xbox 360](#xbox-360)
  - [其他平台 Other Platforms](#其他平台-other-platforms)
- [PS4 专用运行时 PlayStation 4 Runtimes](#ps4-专用运行时-playstation-4-runtimes)
- [静态重编译游戏 Statically Recompiled Games](#静态重编译游戏-statically-recompiled-games)
  - [Switch 重编译 Nintendo Switch Recompilations](#switch-重编译-nintendo-switch-recompilations)
  - [Switch 2 重编译 Nintendo Switch 2 Recompilations](#switch-2-重编译-nintendo-switch-2-recompilations)
  - [初代 Xbox 重编译 Original Xbox Recompilations](#初代-xbox-重编译-original-xbox-recompilations)
  - [Xbox 360 重编译 Xbox 360 Recompilations](#xbox-360-重编译-xbox-360-recompilations)
  - [PlayStation 重编译 PlayStation Recompilations](#playstation-重编译-playstation-recompilations)
  - [其他平台重编译 Other Recompilations](#其他平台重编译-other-recompilations)
- [源码还原与原生移植 Decompilation and Native Ports](#源码还原与原生移植-decompilation-and-native-ports)
- [开发工具 Porting Tools](#开发工具-porting-tools)

## AI 辅助移植 AI-Assisted Ports

本节依据维护者在项目文档中的说明，标明 AI 参与的开发环节。

### Nintendo Switch

- [Luigi’s Mansion 3 Recomp](https://github.com/thebigredder/lm3-recomp) — 用 Claude 辅助编写《路易吉洋馆 3》的 PC 移植代码，作者已从新游戏手动玩到地下室的博士实验室，多人模式尚未测试。
- [Super Mario Bros. Wonder Recomp](https://github.com/BluetufieBugado/SuperMarioWonderRecomp) — 通过静态重编译将 Switch《超级马力欧兄弟 惊奇》带到 PC，作者使用 Claude 辅助编写了大部分移植代码与工具。
- [FE3H Recomp](https://github.com/frankjniu/fe3h-recomp) — 用 Claude 编写《火焰之纹章：风花雪月》专用的移植代码，作者已在 Windows 上验证前期战斗、修道院和资料片开场。
- [Savage Wind Recomp](https://github.com/Revivedx/SavageWindRecomp) — 将 Switch 版《塞尔达传说：旷野之息》静态重编译到 Windows 和 Linux，主要代码由 Claude Code 编写，移植仍在开发中。
- [TotK Recomp](https://github.com/valentderah/totk-pc-recomp) — 用 Claude Code 辅助将《塞尔达传说：王国之泪》移植到 Windows 和 Linux，上游报告游戏已可玩，仍有画面错误和崩溃。
- [LAS Recomp](https://github.com/peiikai/LASRecomp) — 将 Switch 版《塞尔达传说：织梦岛》静态重编译到 Windows、macOS 和 Linux，作者用 Claude Code 完成了大部分逆向分析、移植代码和工具开发。
- [Super Odyssey PC Recomp](https://github.com/Simon3Sarkis/super-odyssey-pc-recomp) — 用 Claude Code 和 Codex 开发《超级马力欧 奥德赛》的原生 PC 移植，目前为预览版，Linux 和 Steam Deck 支持仍属实验性。
- [Metroid Dread Recomp](https://github.com/yozander2009-stack/Metroid-Dread-Recomp) — 将《密特罗德 生存恐惧》静态重编译到 Windows 和 Linux，Claude Code 参与运行时修复、性能优化和启动器开发。
- [Metroid Prime 4 Recomp](https://github.com/linuxopt/mp4-recomp) — 用 SwitchRecomp 将 Switch 版《密特罗德 究极 4：穿越未知》编译为 Linux 原生程序，作者使用 Claude 辅助开发这个分支。

- [EoWRecomp](https://github.com/Nycolazs/EoWRecomp) — 用 Claude Code 将《塞尔达传说：智慧的再现》重编译到桌面平台，目前已进入开场和首个可操作场景。
- [OpenSmash-Ultimate](https://github.com/OpenSmash-Ultimate/OpenSmash-Ultimate) — 《任天堂明星大乱斗 特别版》的原生 PC 移植，开发者使用 AI 分析游戏代码并编写运行时，原 WindowSmash 和 ssbu-recomp 已合并至此。
- [XC2 Recomp](https://github.com/AksharDP/xc2-recomp) — 用 Claude Code 辅助移植《异度神剑 2》，目前已验证新游戏、开场战斗并进入 Goldmouth 地区。
- [XC3 Recomp](https://github.com/jmars125/xc3-recomp) — 将《异度神剑 3》静态重编译到 Windows，Claude Code 参与代码和文档编写，上游已验证剧情、过场与战斗。
- [XCX Recomp](https://github.com/jmars125/xcx-recomp) — 用 Claude Code 辅助移植 Switch 版《异度神剑 X 终极版》，Windows 早期版本已能进入新游戏并运行过场和实机画面。
- [YW4 Recomp](https://github.com/ILFforever/YW4Recomp) — 用 Claude Code 辅助将《妖怪手表 4++》移植到 Windows 和 Linux，已测试战斗和部分地区，主线尚未完整验证。
- [KarPur](https://github.com/Grunttanamo/KarPur) — 使用 Claude Code 将《宝可梦 朱／紫》重编译到 Windows，Linux 支持为实验性，作者已宣布停止开发。

### Nintendo Switch 2

- [mkw-recomp](https://github.com/adriadam10/mkw-recomp) — 借助 Claude 将《马力欧卡丁车 世界》移植到 Windows 和 Linux，上游已验证开场影片、菜单和比赛。

- [DKB Recomp](https://github.com/Lucas-blip-png/dkb-pc-recomp) — 用 Claude Code 辅助将《咚奇刚 蕉力全开》静态重编译到 Windows，作者记录了近期 NVIDIA 显卡上的多关卡游玩进度。
- [SpaceAnimalsRecomp](https://github.com/SerenityG4K/SpaceAnimalsRecomp) — 用 Claude Code 辅助逆向并移植 Switch 2 版《星际火狐》，上游报告已多次验证完整流程。

### 初代 Xbox Original Xbox

- [Sneak King Recomp](https://github.com/Guuzzeji/sneaky-whopper-recomp) — 用 Claude Code 辅助将汉堡王的潜行动作游戏《Sneak King》移植到 Windows，选用双平台光盘中的初代 Xbox 版本。
- [TimeSplitters: Future Perfect Recomp](https://github.com/navasemanuel-lab/TSFP-XBE) — 用 Claude Code 辅助逆向初代 Xbox《TimeSplitters: Future Perfect》，PC 移植支持键鼠和 System Link 联机。
- [Otogi XUnchain](https://github.com/Guuzzeji/otogi-xunchain) — 用 Claude Code 辅助将 FromSoftware 的《御伽：百鬼讨伐绘卷》重编译到 Windows，原生 Linux 版仍在测试。
- [Orta Recompiled](https://github.com/almost-drowned-rat/Orta-Recompiled) — 借助 Claude Code 将 Xbox 欧洲版《铁甲飞龙 Orta》移植到 Windows 和 Linux，作者已验证从第一章到片尾的流程。
- [Blood Wake Recomp](https://github.com/minimalice92/bloodwake-recomp) — 将初代 Xbox《Blood Wake》重编译到 Windows，作者用 Claude 辅助分析文件格式、验证原版行为，并开发超宽屏等重制功能。
- [Unchained](https://github.com/devall96/Unchained) — 用 Claude Code 为初代 Xbox《Whiplash》开发 Windows 和 Linux 原生移植，作者已在两个平台测试开场关卡。
- [Redline Recompiled](https://github.com/DivxPlays/redline-recompiled) — 用 Claude 辅助重编译 2005 年初代《极限竞速》，目前为可通关的 Alpha 版，仍可能卡顿或崩溃。
- [PGR1 Recomp](https://github.com/hk21x/pgr1-recomp) — 用 Claude 辅助将初代 Xbox 首发赛车游戏《Project Gotham Racing》移植到 Windows，提供宽屏渲染。
- [007: Agent Under Fire Recomp](https://github.com/hk21x/007-agentunderfire-recomp) — 用 Claude 辅助将 Xbox 版《007：火线交锋》的 x86 代码重编译到 Windows，并适配宽屏和 PC 输入。
- [007: NightFire Recomp](https://github.com/hk21x/nightfire-recomp) — 用 Claude 辅助移植 Xbox 版《007：夜火》，重编译了步行射击与载具任务使用的游戏代码。
- [007: Everything or Nothing Recomp](https://github.com/hk21x/007eon-recomp) — 用 Claude 辅助将 Xbox 版《007：生死一线》的徒步和驾驶任务移植到 Windows。
- [OpenShao](https://github.com/OAleex/OpenShao) — 将《真人快打：少林武僧》移植到 PC，作者用 AI 辅助代码分析、调试、测试和文档编写。
- [DOAXVB Native PC Port](https://github.com/NoRain211/doaxvb-re) — 用 AI 编码代理辅助重编译《死或生 沙滩排球》，上游报告当前测试版已可玩。
- [Def Jam: Fight for NY Recomp](https://github.com/vyanhursky/DefJamFFNY-recomp) — 借助 Claude Code 将《Def Jam: Fight for NY》移植到桌面平台，支持现代手柄和模组。
- [Call of Duty 2: Big Red One Custom Engine](https://github.com/SmokeDoggy044/CoD2-BRO-Native-Loader) — 借助 AI 为《使命召唤 2：红一纵队》重写渲染、音频和脚本等引擎组件，在 Linux 和 Windows 上加载原作数据。

### Xbox 360

- [Crackdown Recompiled](https://github.com/saulob/crackdown-xbox360-recompiled) — 用 ReXGlue 将 Xbox 360 初代《除暴战警》重编译到 PC，作者用 AI 辅助代码分析、开发和调试。
- [Hard Corps: Uprising Recompiled](https://github.com/saulob/hard-corps-uprising-recompiled) — 借助 AI 分析和调试 Xbox Live Arcade《Hard Corps: Uprising》的移植代码，另有实验性 Linux 原生版。
- [Far Cry Instincts Predator Recomp](https://github.com/bugcoder00/FarCryInstinctsPredatorRecomp) — 用 Claude Code 辅助将 Xbox 360 版《孤岛惊魂：本能 掠食者》移植到 Windows，上游报告两条战役均可通关。
- [Cristalis](https://github.com/Claudio5702/Cristalis) — 用 Claude Code 编写移植代码和工具，将 Xbox 360 塔防游戏《最终幻想 水晶守卫》重编译到 PC。
- [F.E.A.R. 360 Recomp](https://github.com/Juansolo457/fear360-recomp) — 用 Claude Code 辅助移植 Xbox 360 版《F.E.A.R.》，上游已验证战役和即时行动模式，支持 Windows 和 Linux。
- [GRAW 360 Recomp](https://github.com/Juansolo457/graw360-recomp) — 用 Claude Code 辅助移植 Xbox 360 的第三人称版《幽灵行动：尖峰战士》，Windows 和 Linux 版已能游玩战役。
- [Saw II Recomp](https://github.com/Matt-code-d/Saw2Recomp) — 将《电锯惊魂 2：血肉之躯》移植到 Windows，开发者用 AI 辅助识别函数边界、整合启动器及排查崩溃。
- [Guitar Hero: Warriors of Rock Recomp](https://github.com/ElGuslml/GHWoRRecomp) — 借助 Claude 将 Xbox 360《吉他英雄：摇滚战士》带到 Windows，支持使用 Xbox 360 吉他控制器。
- [Guitar Hero: Metallica Recomp](https://github.com/ElGuslml/GHMetalRecomp) — 借助 Claude 开发 Xbox 360《吉他英雄：金属乐队》的 Windows 重编译版。
- [Guitar Hero: Van Halen Recomp](https://github.com/ElGuslml/GHVanHRecomp) — 借助 Claude 开发 Xbox 360《吉他英雄：范海伦》的 Windows 重编译版。
- [Band Hero Recomp](https://github.com/ElGuslml/BandHRecomp) — 借助 Claude 将 Xbox 360《Band Hero》移植到 Windows，作者注明鼓组控制器仍待实测。
- [Guitar Hero 5 Recomp](https://github.com/ElGuslml/GH5Recomp) — 借助 Claude 将 Xbox 360《吉他英雄 5》移植到 Windows，保留原版吉他控制器输入。
- [At World’s End Recomp](https://github.com/ElGuslml/PiratesAtWorldsEndRecomp) — 借助 Claude 将 Xbox 360 版《加勒比海盗：世界的尽头》重编译到 Windows，支持宽屏显示。
- [Madden NFL 08 Recompiled](https://github.com/anishchandra24/MaddenNFL08-Recompiled) — 用 Claude 辅助开发 Xbox 360《Madden NFL 08》的 Windows 移植，作者已验证即时比赛、球场和球员渲染。
- [Crash: Mind Over Mutant Recomp](https://github.com/Maxilure/MindOver-Recomp) — 借助 Claude Code 逆向分析并将 Xbox 360《古惑狼：变异心灵》带到 PC，Alpha 版已可游玩，作者尚未完成全程测试。
- [Fable 2 ReXGlue Recompiled](https://github.com/himdo/Fable-2-Recomp) — 用本地 Qwen 模型辅助启动《神鬼寓言 II》的重编译，再由作者逐步修正函数和移植问题。
- [PGR4 Recomp](https://github.com/beatrixzy/PGR4-Recomp) — 将《Project Gotham Racing 4》移植到 PC，作者披露在第二版中使用 AI 实现部分功能。
- [Project Avalanche](https://github.com/MnkyArts/ProjectAvalanche) — 借助 Claude 移植 Xbox 360 版《SSX》，上游报告已验证从启动到通关的流程。
- [DimensionsRecomp](https://github.com/NeverCookFirst/DimensionsRecomp) — 用 Claude 辅助开发《乐高 次元》的 PC 重编译版，目前处于 Beta 阶段。
- [Battlefield 1943 Reborn](https://github.com/TekRantGaming/Battlefield-1943-Reborn) — 用 Claude Code 辅助重编译《战地 1943》并恢复服务器对战，目前处于 Alpha 联机测试阶段。
- [King Kong Recompiled](https://github.com/TekRantGaming/king-kong-recompiled) — 用 Claude Code 辅助分析和移植 Xbox 360 版《彼得·杰克逊的金刚》，提供实验性的双人合作模式。
- [Izuna Recomp](https://github.com/YaibaKamikaze/IzunaRecomp) — 用 Claude Code 编写移植代码与工具，将 Xbox 360 原版《忍者龙剑传 II》带到 PC。
- [Geometry Wars: Retro Evolved 2 Recompiled](https://github.com/saulob/geometry-wars-retro-evolved-2-recompiled) — 将《几何战争 2》带到 PC，作者用 AI 辅助分析代码、开发和调试。
- [Free Riders Recompiled](https://github.com/YuutaTsubasa/Free-Riders-Recompiled) — 借助 GPT 和 Claude 移植体感竞速游戏《索尼克 自由骑手》，已测试菜单和比赛，部分赛道与模式仍待验证。
- [Crash of the Titans PC](https://github.com/VitoMiguelF/crashott-pc) — 用 Claude Code 编写 Xbox 360 版《Crash of the Titans》的 PC 移植代码。
- [The Simpsons Game Recomp](https://github.com/YesterMester/TheSimpsonsGameRecomp) — 将《辛普森一家》移植到 Linux 和 Windows，作者在开发后期使用 ChatGPT 和 Claude 辅助解决问题。
- [ReStreet](https://github.com/samuelit0davila/fifa-street-pc-port) — 借助 Codex 和 Claude 等工具将 2012 年版《FIFA Street》移植到 PC，提供联机测试版。
- [SmackDown vs. Raw 2011 PC](https://github.com/KaikoClanworth1/wwe-svr2011-pc) — 用 Claude Code 辅助将 Xbox 360 版《WWE SmackDown vs. Raw 2011》移植到 PC。
- [Naruto: Rise of a Ninja Recomp](https://github.com/jorjbarbosa/naruto-rise-recomp) — 借助 AI 工具开发《火影忍者：忍者的崛起》的 PC 移植，目前需从源码构建。

### 其他平台 Other Platforms

- [Nebula](https://github.com/keepvaibin/nebula) — 将 Wii《超级马力欧银河》移植到 PC，开发者用 AI 编码代理编写宿主程序、渲染器和测试，Windows 有稳定版，跨平台新版仍在测试。
- [Uprising Recompiled](https://github.com/Angle-Brackets/UprisingRecompiled) — 借助 AI 工具重编译 3DS《新·光神话 帕尔提娜之镜》，把双屏菜单和战斗界面适配为单屏，并支持鼠标与体感瞄准。
- [Egg of Time](https://github.com/power-pudu/egg-of-time) — 用 Claude Code 辅助移植 Nintendo DS 版《时空之轮》，作者报告已验证从开场到结局的流程。
- [OpenGP](https://github.com/OpenGP-dev/OpenGP) — 用 Claude Code 辅助移植 Triforce 街机《马力欧卡丁车 Arcade GP》及续作，将街机的 PowerPC 游戏代码重编译到 PC。
- [Birdman64](https://github.com/NoahVl/Birdman64) — 由维护者指导 AI 编码代理，将 N64 飞行游戏《Pilotwings 64》移植到 Windows 和 Linux，支持宽屏和现代手柄。
- [GoldenEye 007 PC Port](https://github.com/jkdansereau/goldeneye-pc-port) — 从 N64《黄金眼 007》反编译源码移植到 PC，作者用 AI 编码代理辅助开发，已验证战役和分屏对战。
- [Mario Party Recomp](https://github.com/n64hub/mario-party-recomp) — 借助 Claude 编写代码和测试，将 N64 初代《马力欧派对》重编译到 PC。
- [Monster Hunter Forever](https://github.com/Mango77x/MHForever) — 在 AI 辅助下将 PSP《怪物猎人 携带版》和《怪物猎人 携带版 2nd G》对应的多个地区版本重编译到 PC。
- [SOCOM Unzipped](https://github.com/Scotho/socom-unzipped) — 借助 Claude 等编码代理将 PS2《海豹突击队 2》重编译到 PC，目前是可进入菜单和任务的早期原型。
- [Stuntman PC](https://github.com/LAB0ULANGE/stuntman-pc) — 用 Claude Code 开发 PS2《Stuntman》的 PC 移植，Alpha 版已可游玩生涯和特技任务。
- [Guitar Hero Classic](https://github.com/noahbaxter/GHClassic) — 以 PS2《吉他英雄 II》的重编译版为基础制作原生移植，开发者使用生成式 AI 辅助编码，并支持系列多作的战役。
- [DS Kart Recompiled](https://github.com/AlonsoTlol/DS-Kart-Recompiled) — 作者与 Claude 合作编写移植代码，将欧洲版《马力欧卡丁车 DS》重编译到 PC，Windows 版已可完整游玩，Linux 和 macOS 版仍在测试。
- [New Super Mario Bros. Wii Recompilation](https://github.com/WitherBlitz/NSMB-Wii-Multiplayer-Recompilation) — 用 Claude 编写 Wii《新超级马力欧兄弟 Wii》的原生移植，已能进入关卡和游玩，尚未逐关验证。
- [bo2-mac](https://github.com/adrbn/bo2-mac) — 用 AI 编码代理编写系统接口适配并定位差异，将 Windows 版《使命召唤：黑色行动 II》的 32 位 x86 代码重编译到 Apple 芯片 Mac。
- [P.T. for PC](https://github.com/LoreanXavier/pt-pc) — 根据 PS4《P.T.》的行为用 C++ 重写游戏逻辑，从玩家的原版数据读取场景和素材，作者用 AI 工具辅助开发与调试。
- [God of War: Ascension PC](https://github.com/otavix010/gow-ascension-pc) — 用 Claude 辅助编写和测试 PS3《战神：升天》的移植代码，作者已在 Windows 上打通战役，Linux 版仍在测试。
- [Yu-Gi-Oh! Forbidden Memories Recompiled](https://github.com/krystalgamer/Yu-Gi-Oh-Forbidden-Memories-Recompiled) — 通过人工和 AI 将 PS1《游戏王：被封印的记忆》还原为可逐字节匹配原版的源码，再移植到 Windows 和 Linux。
- [OpenSOW](https://github.com/lukassolvar/opensow) — 用 Rust 重写即时战略游戏《State of War》，由 AI 编码代理逐个移植例程，并与原版可执行文件的运行结果比对。
- [Project Helghast](https://github.com/undecuple/project-helghast) — 借助 AI 编码代理将 PS3《杀戮地带 3》静态重编译到 PC，由维护者审查并合入改动，目前部分内容可玩。
- [Project Pyrrhus](https://github.com/undecuple/project-pyrrhus) — 借助 AI 编码代理将 PS3《杀戮地带 2》静态重编译到 Windows x64，目前部分内容可玩。

- [Silent Hill Native PC Port](https://github.com/SlickAmogus/silent-hill-decomp) — 用 Claude 辅助修改从 PS1《寂静岭》还原的 C 源码，构建可原生运行且支持模组的 PC 版。
- [Conker’s Bad Fur Day: Recompiled](https://github.com/sciaschi/CBFD-Recompiled) — 用 Claude Code 辅助配置 N64 重编译和修补工具，将《康克的坏毛日》移植到 PC，作者已验证通关。
- [Snap64 Recomp](https://github.com/JackandBeans/Snap64Recomp) — 用 Claude Code 编写移植代码和工具，将 N64《宝可梦随乐拍》带到 Windows、Linux 和 macOS。

## PS4 专用运行时 PlayStation 4 Runtimes

PS4 和 x86-64 PC 使用同一套 CPU 指令集。这些项目针对具体游戏实现 PS4 系统接口，让原版游戏逻辑在兼容的 CPU 上直接执行，并将图形指令转交给桌面图形 API。

- [Odin Sphere Leifthrasir PC](https://github.com/saulob/odin-sphere-leifthrasir-pc) — 以替代系统库和 Vulkan 后端运行 PS4《奥丁领域：里普特拉西尔》，作者用 AI 辅助分析和调试，支持原作的经典与重制模式。
- [Matterfall PC](https://github.com/bc160201983/Matterfall-PC-port) — 将 Housemarque 的 PS4 横版射击游戏《Matterfall》带到 Windows，让游戏原有 x86-64 代码直接执行。
- [LEGO Dimensions PS4 PC](https://github.com/vascon-es/lego-dimensions-pc) — 在 Windows 上运行 PS4《乐高 次元》，作者用 AI 辅助制作启动器和诊断信息，上游已验证剧情和 DLC 关卡。
- [Project Zeus](https://github.com/petrishevgeorgii-debug/prototype-pc-slop) — 从 PS4《Prototype Biohazard Bundle》移植《虐杀原形》，初代已验证前期任务和存读档，二代支持仍属实验性。
- [The Last of Us Remastered PC](https://github.com/ravencaio/tlou-remastered-pc) — 通过专用运行时和 Vulkan 渲染器运行 PS4《最后生还者 重制版》，已有玩家报告通关，过程中遇到过崩溃。
- [Killzone Shadow Fall for PC](https://github.com/lesca-191204/killzone-shadowfall-pc) — 让 PS4《杀戮地带：暗影坠落》在 Windows 上直接运行，作者报告已在公开测试版中打通战役。
- [Lost Paradise Native](https://github.com/Fwha/Lost-Paradise) — 在 Linux 和 Windows 上加载 PS4《北斗如龙》的原始 x86-64 程序，支持多档渲染分辨率。
- [Alienation PC](https://github.com/saulob/alienation-pc) — 用专用运行时移植 PS4《异化》，作者借助 AI 分析和调试代码，已实测双人在线合作，三至四人模式主要通过自动化验证。
- [SpartanPort](https://github.com/FelipePrado0/SpartanPort) — 将 PS4《战神 III 重制版》带到 Windows，使用 Vulkan 渲染，另提供实验性 Linux 版本。
- [bbport](https://github.com/deadinside28/bloodborne_pc) — 让 PS4《血源诅咒》的 x86-64 程序在 Linux 和 Windows 上直接运行，上游将当前状态标为实验性可玩。
- [Bloodborne for Windows](https://github.com/Supermedo/bloodborne_pc) — 基于 bbport 的《血源诅咒》Windows 分支，支持导入 PS4 和 shadPS4 存档。
- [Driveclub Native](https://github.com/BlackLineInteractive/Driveclub-Port) — 将《驾驶俱乐部》移植到 macOS 和 Windows，两个平台分别使用 Metal 和 Vulkan 图形后端。
- [Gravity Rush Remastered](https://github.com/LucaPazienza/gravityrush_pc) — 让 PS4《重力异想世界 重制版》在 Windows 上运行，使用 shadPS4 的图形核心将 GPU 指令转换为 Vulkan，作者已测试完整主线。
- [Gravity Rush 2](https://github.com/HayatoG/gr2_pc) — 面向 PS4《重力异想世界 2》的 PC 运行时，上游已验证标题画面、菜单和游戏内操作。
- [The Last Guardian](https://github.com/HayatoG/tlg_pc) — 在 PC 上运行 PS4《最后的守护者》，通过 Vulkan 绘图，默认沿用原版 30 FPS，另有实验性解锁帧率模式。
- [inFAMOUS Second Son](https://github.com/HayatoG/iss_pc) — 在 PC 上运行《恶名昭彰：第二之子》和《破晓》，上游报告两作均可通关，仍有部分图形错误。
- [Uncharted: The Nathan Drake Collection for Windows](https://github.com/Supermedo/uncharted_pc) — 基于 bbport 将 PS4《神秘海域：德雷克合集》带到 Windows，可从同一启动器进入前三部作品。

- [Shadow of the Colossus PC](https://github.com/AjncSystem/ShadowOfTheColossus-PC) — 在 PC 上运行 PS4 重制版《旺达与巨像》，上游报告已验证从开场到结局的流程。
- [Until Dawn PC](https://github.com/SuperCatElvis/UntilDawn_PC) — 针对 2015 年 PS4 原版《直到黎明》的 Windows 移植，较早版本已通关，当前版本仍有图形和性能问题。
- [The Order: 1886 PC Port](https://github.com/mateussmeneses/theorder1886-port) — 面向 Windows 的《教团：1886》早期移植，序章之后的流程和音频仍待验证。
- [Knack PC](https://github.com/AbdelmoumenDeghbouche/knack_pc) — 在 Windows 和 Linux 上运行《Knack》的 PS4 代码，早期版本已验证前几个章节。
- [WipEout Omega Collection PC](https://github.com/AbdelmoumenDeghbouche/wipeout_pc) — 让《反重力赛车 欧米伽合集》在 Windows 上运行，已验证 HD 和 2048 的菜单及比赛。
- [MediEvil PC](https://github.com/bc160201983/medievil_2019_pc_port) — 将 2019 年 PS4 重制版《骷髅骑士》带到 Windows 和 Steam Deck。
- [13 Sentinels: Aegis Rim PC](https://github.com/saulob/13-sentinels-aegis-rim-pc) — 以替代系统库和 Vulkan 渲染器运行《十三机兵防卫圈》，Linux 版本尚未验证完整流程。
- [Dragon’s Crown Pro PC](https://github.com/saulob/dragons-crown-pro-pc) — 以专用运行时执行《龙之皇冠 Pro》，作者用 AI 辅助代码分析和调试，支持管理原版存档。
- [Unicorn Overlord PC](https://github.com/hachi23/unicorn_overlord_pc) — 将《圣兽之王》移植到 Linux 和 Windows，可选择实验性原生渲染器或源自 shadPS4 的后端。
- [Sengoku Basara 4 Sumeragi PC](https://github.com/razzconnect/basara4-native-pc) — 在 Windows 上逐个实现《战国 BASARA 4 皇》所需的 PS4 系统接口，让游戏代码直接执行。
- [SanctuaryPort](https://github.com/CaduGimenes/SanctuaryPort) — 在 PC 上运行 PS4 版《暗黑破坏神 III：夺魂之镰 终极邪恶版》，上游已验证多个地区版本。
- [CTR Nitro-Fueled PC](https://github.com/GetLostIn/CTR-NitroFueled-PC) — 以 SacredFire 为基础并借助 Claude 将 PS4《古惑狼赛车 氮气加速》移植到 Windows，已验证冒险和街机模式。
- [EA Sports UFC 3 PC](https://github.com/GNSB/UFC-3-PS4-PORT-LINUX-WINDOWS) — 让 PS4《EA Sports UFC 3》通过专用运行时在 Windows 和 Linux 上运行。
- [EA Sports UFC 4 PC](https://github.com/schans-arg/UFC4-PC-Port) — 将 UFC 3 的运行时适配到 PS4《EA Sports UFC 4》，作者已在 Windows 上进行离线测试。

## 静态重编译游戏 Statically Recompiled Games

这些项目将原平台的机器码预先翻译，再编译为 PC 原生程序。

### Switch 重编译 Nintendo Switch Recompilations

- [Kirby and the Forgotten Land Recompiled](https://github.com/scarxity/kirby-forgotten-land-recompiled) — 将 Switch《星之卡比 探索发现》重编译到 Windows，目前已用脚本验证开场及首关，其他关卡有逐关启动测试。
- [NX](https://github.com/drakolordx7/nxrecomp) — 将 Switch《密特罗德 究极 复刻版》重编译到 Windows 和 Linux，同仓库的《塞尔达无双 灾厄启示录》已验证到首场战斗。
- [MHGU Recomp](https://github.com/morerokk/MHGURecomp) — 将 Switch《怪物猎人 GU》的 32 位 ARM 代码翻译为 C，上游报告单人与多人模式均可玩。
- [Astral Chain Recomp](https://github.com/captainj-sparrow/astral-chain-pc-recomp) — 将 Switch《异界锁链》移植到 Windows，上游报告已验证从标题画面到制作人员名单的流程。
- [B2recomp](https://github.com/K0NL/B2recomp) — 将 Switch 版《猎天使魔女 2》的 AArch64 代码转为 C 并使用 Vulkan 绘图，目前已验证序章和开场战斗。
- [Brothership Recomp](https://github.com/Coaltergeist/Brothership-Recomp) — 将《马力欧＆路易吉 RPG 兄弟齐航！》重编译到 Windows 和 Linux，以 Vulkan 实现原版图形接口。
- [Let’s Go Recomp](https://github.com/raulzrrs/letsgo-recomp) — 将《精灵宝可梦 Let’s Go! 皮卡丘／伊布》移植到 Windows，作者尚未验证完整通关流程。
- [Sword and Shield Recomp](https://github.com/raulzrrs/swsh-recomp) — 将《宝可梦 剑／盾》移植到 Windows，目前实测对象为《剑》及其扩展票，《盾》仍待验证。
- [Super Mario Maker 2 Recomp](https://github.com/smm2recomp/smm2recomp) — 将《超级马力欧创作家 2》的 AArch64 代码翻译为 C，在桌面平台使用 Metal 或 Vulkan 渲染。
- [KirbyRecomp](https://github.com/xtamqispeak/KirbyRecomp) — 面向 Switch《超级卡比猎人队》的实验性 Windows 原生移植，用玩家自备的游戏数据在本机构建。

### Switch 2 重编译 Nintendo Switch 2 Recompilations

- [SPR Recomp](https://github.com/Elie-0066/SPR-Recomp-Project) — 将 Switch 2《Splatoon Raiders》重编译到 PC，提供 Windows 和 Linux 构建，开发与测试针对特定游戏更新版本。
- [XCDE NS2 Recomp](https://github.com/Duck912/xcde-ns2-recomp) — 将 Switch 2 版《异度神剑 终极版》静态重编译为 Windows 原生程序。
- [Recompia](https://github.com/Dittobyte/Recompia) — 将 Switch 2《Pokémon Pokopia》重编译到 Windows、Linux 和 macOS，支持多人联机。
- [FEFW Recomp](https://github.com/metrist38/fefw-recomp) — 将 Switch 2《Fire Emblem: Fortune’s Weave》翻译为 C++ 并用 Vulkan 在 Windows 上绘图。
- [Project ReLink](https://github.com/pixl27/ProjectReLink) — 将 Switch 2 重制版《塞尔达传说：时之笛》在本机重编译为 Windows 程序，上游主要在 NVIDIA 显卡上测试。

### 初代 Xbox 重编译 Original Xbox Recompilations

- [Sega GT Online Recompilation](https://github.com/PanosK92/sega_gt_online_recompilation) — 将初代 Xbox 赛车游戏《Sega GT Online》重编译为 Windows 原生程序，并适配现代手柄的扳机反馈。
- [TimeSplitters 2 XBE Recomp](https://github.com/navasemanuel-lab/TimeSplitters-2-XBERecomp) — 将美版 Xbox《TimeSplitters 2》重编译到 PC，使用 Direct3D 12 渲染，保留地图编辑器并扩展其容量。
- [Amped 2 Recomp](https://github.com/bertibertig/Amped2-Recomp) — 将初代 Xbox 单板滑雪游戏《Amped 2》移植到 x86-64 PC，Windows 后端仍使用软件渲染，尚未达到可玩速度。
- [Crimson Skies Recomp](https://github.com/saironbusatto/CrimsonSkiesRecomp) — 将初代 Xbox 飞行射击游戏《Crimson Skies: High Road to Revenge》静态重编译到现代 PC。
- [Takedawn](https://github.com/xenophobentx/takedawn) — 将初代 Xbox《Burnout 3: Takedown》移植到 PC，可在本机用 AI 将菜单背景和车辆图片放大四倍。
- [Ninja Gaiden Black Recomp](https://github.com/gamboozino/ngbrecomp) — 将 2005 年 Xbox 版《忍者龙剑传 黑》重编译到 Linux 和 Windows，以 Vulkan 接管原版 Direct3D 调用。
- [Jet Set Radio Future Unleashed](https://github.com/JuMatt/JetSetRadioFuture-Unleashed) — 将初代 Xbox《Jet Set Radio Future》的游戏代码翻译为 C，编译到 macOS、Windows 和 Linux 等平台。
- [Shadow Recompiled](https://github.com/FoxWorkshop/ShadowRecomp) — 将 2005 年 Xbox 版《夏特》静态重编译到 Windows 和 Linux。
- [SCDA XBE Recomp](https://github.com/TGP482/SCDA-XBERecomp) — 将初代 Xbox 版《细胞分裂：双重间谍》翻译为 C++，在 Windows 上用 Direct3D 12 绘图。
- [Arizona Vamp Recomp](https://github.com/Clergyman0013/arizona-vamp-recomp) — 将 Xbox 版《Darkwatch》重编译到 PC，把原版 Direct3D 8 和 DirectSound 调用分别接到 Direct3D 12 和 XAudio2。
- [Midnight Club 3 Native](https://github.com/laureladastra/mcdub3-nx) — 将《午夜俱乐部 3：DUB 版》及 Remix 版移植到桌面平台，两作均以初代 Xbox 版为基础。
- [True Crime: New York City Recomp](https://github.com/roz1077/true-crime-new-york-city-recomp) — 将 Xbox 版《真实犯罪：纽约城》重编译到 Windows 和 Linux，提供现代图形与输入选项，目前为测试版。
- [Soulcalibur II Recomp](https://github.com/tmcleroy/soulcalibur2-recomp) — 以 Xbox《灵魂能力 II》为基础移植到桌面平台，已验证街机、对战和武器大师模式，测试以 macOS 为主。
- [Conker: Recomped & Reloaded](https://github.com/Mabec-games/Conker-Recomped-and-Reloaded) — 将 Xbox 重制版《Conker: Live & Reloaded》带到 Windows 和 Linux，支持通过房间码联机。
- [Spider-Man (2002) PC](https://github.com/xdivorex-gif/spiderman-2002-pc) — 用 xboxrecomp 将初代 Xbox 版《蜘蛛侠》（2002）的游戏代码转为 C，再构建为 Windows 程序。
- [Half-Life 2 Xbox Recomp](https://github.com/sp00nznet/hl2-recomp) — 研究将初代 Xbox《半衰期 2》重编译到 Windows，目前能绘制主菜单，尚未进入可玩流程。

### Xbox 360 重编译 Xbox 360 Recompilations

- [Tenchu Z PC](https://github.com/8bitninja64/TenchuZ-PC) — 将 Xbox 360《天诛 千乱》重编译到 Windows 和 Linux，支持原版过场、音乐和潜行任务。
- [Forgotten Sands Recomp](https://github.com/retrogameworld/ForgottenSandsRecomp) — 将 Xbox 360 版《波斯王子：遗忘之沙》静态重编译到 Windows，同时提供 Android 移植。
- [Majistic Recomp](https://github.com/kelvynzucco/majistic-recomp) — 面向 Xbox 360《魔人与被遗弃的王国》的早期 Windows 移植，基础渲染与部分游戏流程已能运行。
- [Enchanted Arms Recomp](https://github.com/IAndrewJJ/EnchantedArmsRecomp) — 将 FromSoftware 的 Xbox 360 角色扮演游戏《赋法战争》移植到 Windows，Linux 版目前为预览版。
- [Need for Speed: Carbon CE Recomp](https://github.com/mkalkhoven-po/nfs-carbon-ce-recomp) — 将 Xbox 360《极品飞车：卡本峡谷》典藏版移植到 PC，目前为公开测试版，作者主要在 NVIDIA 显卡上验证。
- [Proving Ground Recompiled](https://github.com/Newbie1337x/ProvingGroundRecomp) — 重编译 Xbox 360《Tony Hawk’s Proving Ground》，作者已在 Windows 上验证滑板操作和过场动画。
- [3 on 3 NHL Arcade Recomp](https://github.com/Wndwsqrrl/3on3NHL-recomp) — 将 Xbox 360 三对三冰球游戏《3 on 3 NHL Arcade》移植到 PC，原 Xbox Live 菜单仍受在线服务限制。
- [Asura’s Wrath Recompiled](https://github.com/PauloUbirajara/asuras-wrath-recomp) — 将《阿修罗之怒》的 Xbox 360 PowerPC 代码翻译为 C++，在 PC 上使用项目自带的 Vulkan 渲染器。
- [Beautiful Katamari Recompilation](https://github.com/elfhuo-Github/beautiful-katamari-recomp) — 将 Xbox 360《美丽的块魂》重编译为 x86-64 程序，Vulkan 渲染器已可绘制场景，移植仍在开发中。
- [Unleashed Recompiled](https://github.com/hedge-dev/UnleashedRecomp) — 将 Xbox 360《Sonic Unleashed》移植到 Windows 和 Linux，支持超宽屏和高帧率。
- [Marathon Recompiled](https://github.com/sonicnext-dev/MarathonRecomp) — 将 Xbox 360《Sonic the Hedgehog》（2006）移植到 Windows、Linux 和 macOS。
- [Lost Odyssey Recomp](https://github.com/freefrank/LostOdysseyRecomp) — 面向 Xbox 360《失落的奥德赛》的实验性原生 PC 移植。
- [re:Blue](https://github.com/zolaware/reblue) — 将 Xbox 360 角色扮演游戏《蓝龙》的原始代码静态重编译为原生应用。
- [COGBox](https://github.com/Shagg88/COGBox) — 将 Xbox 360《战争机器》前三部及《审判》整合到一套 PC 启动器中，上游列出了逐作验证的光盘和更新版本。
- [EdgeOfTimeRecompiled](https://github.com/goliathret/EdgeOfTimeRecomp) — 将《蜘蛛侠：时间边缘》静态重编译到 Windows、macOS 和 Linux，并适配鼠标瞄准。
- [Xerenge](https://github.com/shipa-2/Xerenge) — 重编译 Xbox 360《火爆狂飙：复仇》，上游已在欧美两个版本中验证比赛、撞车模式和回放。
- [Army of Two Recompilation](https://github.com/OpenPortroid/ArmyOfTwoRecompilation) — 面向 Xbox 360 初代《战地双雄》的 PC 重编译项目。
- [Pinyon Shift](https://github.com/arcanite24/pinyon-shift) — 将初代《极限竞速：地平线》移植到桌面平台，目前是可玩的预览版，仍有渲染错误和性能波动。
- [Forza Motorsport 4 Recomp](https://github.com/Alexbeav/fm4-recomp) — 面向 Xbox 360《极限竞速 4》的实验性 Windows Alpha 移植。
- [Ace Combat 6 Recomp](https://github.com/sal063/AC6_recomp) — 将《皇牌空战 6：解放的战火》重编译为 PC 程序，目前可进入游戏，仍有崩溃和缺失功能。
- [Ridge Racer 6 Recompilation](https://github.com/Sirhalo23/RidgeRacer6-Recompilation) — 使用 ReXGlue 移植 Xbox 360《山脊赛车 6》，目前处于早期测试阶段。
- [SpeedBreaker](https://github.com/SpeedBreakerProject/speedbreaker) — 面向 Xbox 360 版《极品飞车：最高通缉》（2005）的 PC 移植，提供 Windows 测试版。
- [Skate 2 Recompiled](https://github.com/christianortel/skate2-recompile-pc) — 将 Xbox 360 滑板游戏《Skate 2》移植到 Windows。
- [Skate 3 Recomp](https://github.com/mchughalex/skate3recomp) — 将《Skate 3》移植到 PC，新渲染器仍在开发，作者尚未测试完整流程。
- [NocturneRecomp](https://github.com/birabittoh/NocturneRecomp) — 针对 Xbox Live Arcade 版《恶魔城：月下夜想曲》的原生重编译。
- [Eternal Sonata Reprise](https://github.com/birabittoh/EternalSonataReprise) — 从 Xbox 360 欧洲版《信赖铃音》重编译 PC 程序，运行时也支持读取 PS3 版的游戏数据。
- [Rayman 3 HD Recompiled](https://github.com/MysteriousAeon/rayman3-hd-recompiled) — 移植 Xbox 360 的《雷曼 3 HD》，主要面向 Windows，Linux 版为实验性预发行版本。
- [Condemned 2 Recomp](https://github.com/psxrestore/Condemned2Recomp) — 将《死刑犯 2：充血》重编译到 PC，目前可玩，仍可能出现错误和崩溃。
- [Estacado](https://github.com/invinceble55-wq/Estacado-The-Darkness-Recomp) — 面向 Xbox 360《黑暗领域》的 PC 移植，上游报告已验证战役从开场到结局的流程。
- [MW2 Recompiled](https://github.com/PaulCombal/mw2-recompiled) — 将 Xbox 360 版《使命召唤：现代战争 2》带到 PC，另有导入自定义地图的测试功能。
- [Project 1944](https://github.com/zenit2893-cmyk/project-1944) — 将 Xbox 360《使命召唤 3》移植到 PC，目前仍有战役关卡未经完整测试。
- [LibertyRecomp](https://github.com/OZORDI/LibertyRecomp) — 基于 MarathonRecomp 框架研究 Xbox 360 版《侠盗猎车手 IV》的重编译，目前处于早期开发阶段。
- [El Chavo Kart Recompiled](https://github.com/saulob/el-chavo-kart-recompiled) — 将 Xbox 360 卡丁车游戏《El Chavo Kart》移植到 PC，并在原有本地多人模式上增加在线对战。
- [WWE 2K14 Recomp](https://github.com/PromethenDev/wwe2k14-recomp) — 将 Xbox 360 版《WWE 2K14》移植到 PC，支持导入自建摔角手和擂台。
- [Crazy Taxi XBLA Recomp](https://github.com/sp00nznet/ctxbla) — 以 Xbox Live Arcade 版《疯狂出租车》为基础，将街机驾驶玩法重编译到 PC。
- [DBZ Budokai 3 HD Collection](https://github.com/novapowers0/DBZ-Budokai-3-HD-Collection) — 通过 ReXGlue 将 Xbox 360 版《龙珠 Z 武道会 3 HD》的 PowerPC 代码重编译到 PC，另附模组系统。
- [DOAX2 Recomp](https://github.com/hibikifukui22/Dead-or-Alive-Xtreme-2-Recompilation) — 将《死或生 沙滩排球 2》重编译到 Windows，目前正招募玩家测试 DirectX 12 和 Vulkan 后端。
- [WWE ’12 PC](https://github.com/iMrBurn/wwe12-pc) — 通过 ReXGlue 将《WWE ’12》移植到 Windows，渲染器将原版 Xenos 图形命令转交给桌面图形 API。
- [Midnight Club: Los Angeles Recomp](https://github.com/holdmysocks/mcla-recomp) — 面向 Xbox 360《午夜俱乐部：洛杉矶》的 PC 重编译项目，Windows 的 Vulkan 路径已验证到标题画面。

### PlayStation 重编译 PlayStation Recompilations

- [God of War PSP Recomp](https://github.com/DrummingBird1/gow-psp-recomp) — 从 PSP 原版光盘重编译《战神：奥林匹斯之链》和《战神：斯巴达之魂》，在 Windows 上支持高分辨率和高刷新率。
- [Ace Combat 5 Recomp](https://github.com/sal063/Ace-Combat-5-Static-recompilation) — 面向 PS2《皇牌空战 5：未颂的战争》的静态重编译移植，上游报告游戏可完整游玩。
- [Zone of the Enders Recompiled](https://github.com/Yaz-Myst/ZOE-Recompiled) — 将 PS2《终极地带》的 MIPS 代码翻译为 C++，在 Windows 上以 OpenGL 绘图，上游已验证从开场到最终区域。
- [Dragon Quest VIII Recompiled](https://github.com/Sinan-Karakaya/DQ8-Recompiled) — 将 PS2 美版《勇者斗恶龙 VIII》重编译到 PC，目前已能启动、读取存档并进入野外，持续运行性能和全流程仍待验证。
- [Haunting Ground Recomp](https://github.com/N900x4/HauntingGround-Recomp-Project) — 将 PS2《狂城丽影》移植到 Windows 和 Linux，目前为早期测试版，已验证开场和城堡庭院。
- [Rogue Galaxy Recomp](https://github.com/victor-takai/rogue-galaxy-recomp) — 以 PS2Recomp 将 Level-5 的 PS2 角色扮演游戏《银河游侠》移植到 Windows。
- [Twisted Metal: Black Recomp](https://github.com/TheBozos/TMB_Recomp) — 将 PS2《烈火战车：黑》重编译到 PC，BozoEngine 版本以原作的每秒 60 次逻辑更新为目标。
- [Road Trip Adventure Recomp](https://github.com/silentsudin/RoadTripAdventure-recomp) — 将 PS2《Road Trip Adventure》移植到 PC，上游已验证冒险模式中的城镇、商店和比赛以及快速竞赛模式。
- [Urban Reign Recomp](https://github.com/thiagordsfx/urban-reign-recomp) — 将 PS2 街头格斗游戏《Urban Reign》重编译到 PC。
- [Shinobi PS2 Recomp](https://github.com/TheRealAfsan/Shinobi-PS2-Recomp) — 面向 PS2《忍 Shinobi》的 PC 重编译版，支持在运行中切换高清纹理包。
- [CTR Static Recomp](https://github.com/LorenzoAlfaro/CTRStaticRecomp) — 将 PS1 原版《古惑狼赛车》的 MIPS 代码翻译为 C 并在 Windows 上运行，过场视频和多人手柄仍未实现。
- [Mega Man X4 Recompiled](https://github.com/mstan/MegaManX4Recomp) — 将 PS1《洛克人 X4》带到 Windows 和 Linux，公开测试版加入了双人合作。
- [deception2-recomp](https://github.com/dannyowelch/deception2-recomp) — 面向 PS1《影牢：刻命馆 真章》的早期重编译项目，目前能识别美版光盘，尚不能启动游戏。
- [Killzone Recomp](https://github.com/drakolordx7/KillzoneRecomp) — 以 2004 年 PS2 初代《杀戮地带》为基础，用 PS2Recomp 将游戏代码翻译为 C++ 并编译为 Windows 程序。
- [Demon’s Souls Recomp](https://github.com/timboat/demons-souls-recomp) — 将 PS3 原版《恶魔之魂》的 PPU 和 SPU 代码重编译为 C/C++，上游报告游戏可完整游玩，各地区版本的测试范围有所不同。
- [Drakengard 3 Recompiled](https://github.com/soyjxck/dod3-recomp) — 将 PS3《龙背上的骑兵 3》带到 Windows、macOS 和 Linux，Linux 的 Vulkan 后端仍属实验性，已在 Steam Deck 上验证第一章战斗。
- [Tools of Destruction Recompiled](https://github.com/Re-TeRo17/ratchet-tod-recomp) — 将 PS3《瑞奇与叮当：毁灭工具》静态重编译到 Windows，作者已验证跨星球的完整剧情流程。
- [Resistance: Fall of Man Recomp](https://github.com/miroslavdanutalexandru-alt/Resistance-Fall-of-Man-Recomp) — 将 PS3 初代《抵抗：灭绝人类》的 PowerPC 和 SPU 代码重编译为 Windows 程序，使用 Direct3D 12 绘图。
- [inFAMOUS 2 PC](https://github.com/SamiEnazi/infamous2-port) — 面向 PS3《恶名昭彰 2》的原生 PC 移植，提供高分辨率渲染和手柄适配。
- [God of War II HD Recomp](https://github.com/andrebrumdev/gow2-recomp) — 将 PS3《战神 II HD》重编译到 Apple 芯片 Mac，以 Metal 渲染，已能操作奎托斯迎战罗德岛巨像。
- [The Simpsons Arcade Game PS3 Recomp](https://github.com/sp00nznet/simpsonsarcade-ps3) — 将 PS3／PSN 版《辛普森一家 街机版》重编译到 PC，支持原版街机流程、存档和手柄操作。
- [flOw Recomp](https://github.com/sp00nznet/flow) — 将 PS3《flOw》的 PowerPC 代码翻译为 C，目前仍在排查游戏状态初始化，尚未验证完整玩法。
- [Yakumo](https://github.com/TeamGDB/Yakumo) — 从 PS3 发行的《怪物猎人 携带版 3rd HD Ver.》中重编译其 PSP 游戏代码，以 C++ 和 PSP 系统接口实现桌面移植。
- [tkdr-recomp](https://github.com/gasparegas/tkdr-recomp) — 将 PSP《铁拳：暗之复苏》重编译为原生程序，上游已验证快速对战、存读档和带声音的影片，尚未实现无线联机。
- [Pataport](https://github.com/AlessioGiacobbe/pataport) — 基于 Nakagawa 将 PSP《啪嗒砰 3》移植到 Apple 芯片 Mac 和 Windows，作者已测试战斗任务，尚未验证完整战役。
- [God of War PC Port](https://github.com/danielalves96/gow-pc-port) — 将 PS2 初代《战神》的 MIPS 游戏程序静态翻译为 C++，主要面向 Windows，Linux 支持仍属实验性。
- [Burnout Dominator Reversed](https://github.com/literalynn/BurnoutDominatorReversed) — 将 PS2《火爆狂飙：统治者》重编译到 PC，作者已在 Windows 上验证从开场到通关。
- [Shadow of the Colossus PC (PS2)](https://github.com/GenissonEmilio/ShadowOfTheColossusPC) — 面向 PS2 原版《旺达与巨像》的 PC 移植，作者按巨像记录验证进度，结局仍待测试。

### 其他平台重编译 Other Recompilations

- [Harvest Moon 64: Recompiled](https://github.com/HarvestMoon64Recomp/HarvestMoon64Recomp) — 用 N64Recomp 将 N64《牧场物语 2》移植到 PC，使用 RT64 渲染并支持模组。
- [Sin and Punishment Recomp](https://github.com/wootbeer/snprecomp) — 将 N64《罪与罚：地球的继承者》重编译到 Windows，另提供尚未实测的 Linux 和 Steam Deck 构建。
- [Shadows of the Empire Recomp](https://github.com/GTTeancum/SotE-Recomp) — 将 N64 版《星球大战：帝国阴影》重编译到 Windows，提供针对现代控制器的操作设置。
- [Mario Kart 64: Recompiled](https://github.com/sonicdcer/MarioKart64Recomp) — 将 N64《马力欧卡丁车 64》静态重编译到 PC，以 RT64 提供图形增强。
- [Body Harvest Recomp](https://github.com/LunarLaurus/adams-ant-farm-recomp) — 将 N64《Body Harvest》重编译到 Windows 和 Linux，支持欧美版，上游报告可通关，仍在完善。
- [Marchwind 64](https://github.com/dyzz/srw64-recomp) — 将 N64《超级机器人大战 64》原生移植到现代平台，项目提供中文和英文翻译。
- [Eternal Darkness Recomp](https://github.com/griches/EternalDarknessRecomp) — 从欧洲版 GameCube 光盘构建《永恒的黑暗：理智的安魂曲》的原生移植，支持 Mac、Windows 和 Linux。
- [Golden Fist Launcher](https://github.com/Petexy/Golden-Fist-Launcher) — 从 Wii U 版《铁拳 Tag Tournament 2》构建原生 PC 游戏，上游已手动打通街机模式。
- [Wario Land: Shake It! Native PC](https://github.com/santiagovalencia109/Wario-Land-Shake-It-Native-PC) — 将 Wii《瓦力欧大陆 Shake》移植到 PC，测试版可启动、游玩和存档，部分内容尚未验证。
- [Sonic Riders Recomp](https://github.com/teclilla18/sonic-riders-recomp) — 将 GameCube《索尼克 滑板竞速》带到 PC，上游已验证故事模式和四人自由竞赛。
- [Metroid Prime Hunters Recomp](https://github.com/mstan/MetroidPrimeHuntersRecomp) — 面向 Nintendo DS《密特罗德 究极 猎人》的 Windows 和 Linux 公开测试版，联机功能仍在测试。
- [DKR-R](https://github.com/ThatGuyMcd/DKR-R) — 重编译 N64《迪迪刚赛车》，在 PC 上加入赛道回放、计时榜和联机功能。
- [Daytona USA Arcade Recomp](https://github.com/alphanu1/daytona-arcade-recomp) — 将世嘉 Model 2 街机《Daytona USA》的 i960 主程序与 TGP 几何处理程序一并翻译为 C++。
- [Luigi’s Mansion 2 Recompiled](https://github.com/Okxmir/luigis-mansion-2-recompiled) — 面向欧洲版 3DS《路易吉洋馆 2》的实验性移植，将 ARM 和 Thumb 代码编译为 Windows 和 Linux 原生程序。
- [Zelda 64: Recompiled](https://github.com/Zelda64Recomp/Zelda64Recomp) — 通过 N64Recomp 将 N64《塞尔达传说：姆吉拉的假面》移植到 PC，使用 RT64 渲染并支持模组。
- [slingshot-animals-recomp](https://github.com/Berny23/slingshot-animals-recomp) — 将旧版 Android《愤怒的小鸟》系列重编译到桌面平台，涵盖初代、四季、里约和太空等作品。
- [Banjo: Recompiled](https://github.com/BanjoRecomp/BanjoRecomp) — 用 N64Recomp 将《班卓熊大冒险》移植到 Windows、Linux 和 macOS。
- [Blast Corps: Recompiled](https://github.com/SlaveOfIDO/blastcorps-recomp) — 用 N64Recomp 重编译 N64 的拆除载具游戏《Blast Corps》，通过 RT64 渲染。
- [Donkey Kong 64: Recompiled](https://github.com/Rainchus/Donkey-Kong-64-Recompiled) — 将 N64《大金刚 64》静态重编译为原生移植版，支持宽屏和高帧率。
- [Goemon 64: Recompiled](https://github.com/klorfmorf/Goemon64Recomp) — 通过 N64Recomp 将 N64《Mystical Ninja Starring Goemon》移植到 PC。
- [WiiCompiled](https://github.com/patchzyy/Wiicompiled) — 将《马力欧卡丁车 Wii》静态重编译为 PC 程序，目前为测试版。
- [The Wind Waker HD Recomp](https://github.com/ZeldaWWHDRecomp/ZeldaWWHDRecomp) — 将 Wii U《塞尔达传说：风之杖 HD》静态重编译到 Windows、Linux 和 macOS。
- [Twin Snakes Recomp](https://github.com/gminustwo/mgs-snakes) — 将 GameCube《合金装备：孪蛇》静态重编译到 Windows、Linux 和 macOS。

## 源码还原与原生移植 Decompilation and Native Ports

- [Code: Veronica X PC](https://github.com/ViolentlyVia/recvx-pc) — 从 PS2《生化危机 代号：维罗妮卡 完全版》还原的 C 源码构建 Windows 移植，已测试监狱等开篇场景。
- [OpenRAC](https://github.com/OpenRAC/OpenRAC) — 从还原的 C 源码移植 PS2《瑞奇与叮当》系列，上游已验证初代和《Going Commando》，其余作品进度各异。
- [Perfect Dark Port](https://github.com/perfect-dark-pc-port/perfect_dark) — 基于 N64《完美黑暗》的反编译源码移植到现代平台，支持单人和分屏模式，项目仍在开发。
- [Super Mario Sunshine PC](https://github.com/chasem-dev/sms-pc-port) — 从美版 GameCube《超级马力欧阳光》的反编译源码构建原生 PC 程序，模型、关卡和影片读取自原版光盘。
- [RampageRE](https://github.com/jjmhalew/RampageRE) — 以 PS2《Rampage: Total Destruction》的重编译版验证原生重实现的行为，上游报告原生版已能从开场玩到结局。
- [PaperBoat](https://github.com/HarbourMasters/PaperBoat) — 将 N64《纸片马力欧》移植到桌面平台，提供 DirectX、OpenGL 和 Metal 渲染选项。
- [Severed Chains](https://github.com/Legend-of-Dragoon-Modding/Severed-Chains) — 将 PS1《龙骑士传说》的汇编逻辑还原为 Java 并提供模组接口，维护者报告游戏已可完整游玩。
- [DW2-PC](https://github.com/Wyrelade/DW2-PC) — 基于 PS1《数码宝贝世界 2》还原的 C 源码构建 Windows 和 Linux 移植，目前为测试版。
- [Digimon World 2003 Native Port](https://github.com/Feerdus95/dw3-native-port) — 从 PS1 欧洲版《数码宝贝世界 2003》的反编译源码构建 PC 移植，以 OpenGL 和 SDL 适配图形与输入。
- [Azel](https://github.com/yaz0r/Azel) — 通过逆向工程将世嘉土星《飞龙战记》（Panzer Dragoon Saga）移植到 PC，目前开篇可部分游玩至 Arachnoth 战斗。
- [OpenLara](https://github.com/XProger/OpenLara) — 重实现经典《古墓丽影》引擎，可用原版关卡数据在现代 PC 上运行。
- [OpenGOAL](https://github.com/open-goal/jak-project) — 将 PS2《Jak and Daxter》系列的游戏逻辑还原为 GOAL 源码，再用自研编译器编译到 x86-64。
- [REDRIVER2](https://github.com/OpenDriver2/REDRIVER2) — 通过逆向工程重实现初代 PlayStation《Driver 2》，使其能在 PC 上原生运行。

- [Dusklight](https://github.com/TwilitRealm/dusklight) — 基于 GameCube《塞尔达传说：黄昏公主》的反编译源码构建原生移植，也可读取受支持的 Wii 版光盘数据。
- [OutRunners Port](https://github.com/cheviman/outrunners-port) — 从世嘉街机《OutRunners》还原的源码构建桌面移植，保留双人赛车玩法。
- [Teenage Mutant Ninja Turtles Port](https://github.com/cheviman/tmnt-port) — 基于科乐美 1989 年街机《忍者神龟》的反编译工程构建桌面移植，支持多人合作。
- [OpenCE](https://github.com/OpenCommunityEdition/OpenCE) — 基于初代 Xbox《光环：战斗进化》早期开发版本的反编译工程，构建 Windows 和 Linux 等平台的原生移植。
- [ico-pc](https://github.com/nathanialf/ico-pc) — PS2《ICO》的 PC 移植，支持从多个地区版本及部分早期试玩光盘提取游戏数据。
- [Mush8](https://github.com/c22dev/mush8) — 将 Switch《马力欧卡丁车 8 豪华版》移植到 Apple 芯片 Mac 和 iOS，支持局域网多人游玩。
- [manosaba-ios](https://github.com/iceorange-dev/manosaba-ios) — 让 Switch《魔法少女的魔女审判》的 ARM64 代码直接在 Mac 等设备上执行，并适配宿主系统接口。
- [kartnative](https://github.com/pahorema/kartnative) — 基于 nxnative 在 Apple 芯片 Mac 上执行 Switch 2《马力欧卡丁车 世界》的游戏代码，并以 Metal 实现 NVN2 图形接口。
- [d2r-mobile](https://github.com/jhaizhou-ops/d2r-mobile) — 为 Switch 版《暗黑破坏神 II：狱火重生》实现专用兼容层，可在 Apple 芯片 Mac 等设备上运行。

## 开发工具 Porting Tools

- [PS2Recomp](https://github.com/ran-j/PS2Recomp) — 为 PS2 游戏静态重编译提供代码生成器和 PC 运行时，供《银河游侠》等游戏移植使用。
- [PSPRecomp](https://github.com/sp00nznet/psprecomp) — 为 PSP 游戏的静态重编译提供工具和宿主运行时，目前为 Alpha 版。
- [PS1Recomp](https://github.com/PS1Recomp/ps1-recomp) — 将初代 PlayStation 的 MIPS R3000A 游戏代码静态翻译为 C++，各款游戏可分别配置函数识别和运行时。
- [Nakagawa Recomp](https://github.com/Jstar269/Nakagawa-Recomp) — 把 PSP 游戏程序翻译为 C 并在 Windows 本机构建，当前为实验性预发行版，上游已验证一款零售游戏可玩。
- [DreamcastRecompiled](https://github.com/Duw0ng/DreamcastRecompiled) — 将 Dreamcast 的 SH-4 指令路径编译为原生 C++，配合硬件运行时在 Windows 上运行，兼容性按游戏验证。
- [dcrecomp](https://github.com/sp00nznet/dcrecomp) — 面向 Dreamcast 与 Naomi 街机的 SH-4 到 C 静态重编译框架，目前为 Alpha，《疯狂出租车》已完成链接。
- [satrecomp](https://github.com/tmcleroy/satrecomp) — 为世嘉土星游戏的静态重编译提供工具和运行时，支持与 Ymir 模拟器逐项对照验证。
- [ReXGlue SDK](https://github.com/rexglue/rexglue-sdk) — 将 Xbox 360 的 PowerPC 代码翻译为 C++ 并提供宿主运行时，供各游戏的 PC 移植共用。
- [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) — 将 PS4《血源诅咒》的 x86-64 函数逐个转为 C，在玩家的 Mac 上编译为原生库，尚未覆盖的指令交由运行时转译。
- [N64: Recompiled](https://github.com/N64Recomp/N64Recomp) — 将 N64 二进制程序静态翻译为 C 代码，供原生移植项目编译使用。
- [xboxrecomp](https://github.com/sp00nznet/xboxrecomp) — 面向初代 Xbox 的静态重编译工具链，将 XBE 游戏程序转换为可在桌面系统编译的代码。
- [XenonRecomp](https://github.com/hedge-dev/XenonRecomp) — 将 Xbox 360 可执行文件中的 PowerPC 代码转换为可在其他平台编译的 C++。
- [decompdecomp](https://github.com/RetroReversing/decompdecomp) — 让 AI 代理逐函数还原 C 或 C++，并比较编译后的机器码与原版是否逐字节匹配。

- [ps3recomp](https://github.com/sp00nznet/ps3recomp) — 为 PS3 游戏的 PC 静态重编译提供运行时库、系统接口和分析工具。
- [Xbox XBE Recomp](https://github.com/TGP482/XboxXBERecomp) — 将初代 Xbox 的 XBE 游戏程序预先翻译为 C++，并在 Windows 上实现游戏所需的内核、图形和音频接口。
- [Kirikae](https://github.com/Cor3Duo/kirikae) — 用 Rust 编写的 Switch 静态重编译器，目标是将 ARM64 游戏程序编译为 PC 原生代码，目前为早期预览版。
- [nxnative](https://github.com/seedds/nxnative) — 让 Switch 和 Switch 2 游戏的 ARM 代码在 Apple 芯片 Mac 上直接运行，以 Metal 实现图形接口，兼容情况按游戏记录。

## License

本索引以 [MIT License](LICENSE) 授权。各项目的代码及依赖遵循其各自的许可证。
