# Awesome Recomp [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 一份经典游戏原生 PC 移植的开源项目索引，关注 AI 辅助开发、静态重编译，以及通过源码还原或引擎重写实现的移植。

只收录有开源许可证的项目，只登记项目主页或仓库地址。运行游戏所需的原版数据请按上游说明自行提供。欢迎通过 PR 补充项目。

## 目录

- [AI 辅助移植 AI-Assisted Ports](#ai-辅助移植-ai-assisted-ports)
  - [Nintendo Switch](#nintendo-switch)
  - [Nintendo Switch 2](#nintendo-switch-2)
  - [其他平台 Other Platforms](#其他平台-other-platforms)
- [PS4 专用运行时 PlayStation 4 Runtimes](#ps4-专用运行时-playstation-4-runtimes)
- [静态重编译游戏 Statically Recompiled Games](#静态重编译游戏-statically-recompiled-games)
- [源码还原与原生移植 Decompilation and Native Ports](#源码还原与原生移植-decompilation-and-native-ports)
- [开发工具 Porting Tools](#开发工具-porting-tools)

## AI 辅助移植 AI-Assisted Ports

本节依据维护者在项目文档中的说明，标明 AI 参与的开发环节。

### Nintendo Switch

- [Savage Wind Recomp](https://github.com/Revivedx/SavageWindRecomp) — 将 Switch 版《塞尔达传说：旷野之息》静态重编译到 Windows 和 Linux，主要代码由 Claude Code 编写，移植仍在开发中。
- [TotK Recomp](https://github.com/valentderah/totk-pc-recomp) — 用 Claude Code 辅助将《塞尔达传说：王国之泪》移植到 Windows 和 Linux，上游报告游戏已可玩，仍有画面错误和崩溃。
- [LAS Recomp](https://github.com/peiikai/LASRecomp) — 将 Switch 版《塞尔达传说：织梦岛》静态重编译到 Windows、macOS 和 Linux，作者用 Claude Code 完成了大部分逆向分析、移植代码和工具开发。
- [Super Odyssey PC Recomp](https://github.com/Simon3Sarkis/super-odyssey-pc-recomp) — 用 Claude Code 和 Codex 开发《超级马力欧 奥德赛》的原生 PC 移植，目前为预览版，Linux 和 Steam Deck 支持仍属实验性。
- [Metroid Dread Recomp](https://github.com/yozander2009-stack/Metroid-Dread-Recomp) — 将《密特罗德 生存恐惧》静态重编译到 Windows 和 Linux，Claude Code 参与运行时修复、性能优化和启动器开发。
- [Metroid Prime 4 Recomp](https://github.com/linuxopt/mp4-recomp) — 用 SwitchRecomp 将 Switch 版《密特罗德 究极 4：穿越未知》编译为 Linux 原生程序，作者使用 Claude 辅助开发这个分支。

### Nintendo Switch 2

- [mkw-recomp](https://github.com/adriadam10/mkw-recomp) — 借助 Claude 将《马力欧卡丁车 世界》移植到 Windows 和 Linux，上游已验证开场影片、菜单和比赛。

### 其他平台 Other Platforms

- [Blood Wake Recomp](https://github.com/minimalice92/bloodwake-recomp) — 将初代 Xbox《Blood Wake》重编译到 Windows，作者用 Claude 辅助分析文件格式、验证原版行为，并开发超宽屏等重制功能。
- [OpenSOW](https://github.com/lukassolvar/opensow) — 用 Rust 重写即时战略游戏《State of War》，由 AI 编码代理逐个移植例程，并与原版可执行文件的运行结果比对。
- [Project Helghast](https://github.com/undecuple/project-helghast) — 借助 AI 编码代理将 PS3《杀戮地带 3》静态重编译到 PC，由维护者审查并合入改动，目前部分内容可玩。
- [Project Pyrrhus](https://github.com/undecuple/project-pyrrhus) — 借助 AI 编码代理将 PS3《杀戮地带 2》静态重编译到 Windows x64，目前部分内容可玩。
- [Unchained](https://github.com/devall96/Unchained) — 用 Claude Code 为初代 Xbox《Whiplash》开发 Windows 和 Linux 原生移植，作者已在两个平台测试开场关卡。

## PS4 专用运行时 PlayStation 4 Runtimes

PS4 和 x86-64 PC 使用同一套 CPU 指令集。这些项目针对具体游戏实现 PS4 系统接口，让原版游戏逻辑在兼容的 CPU 上直接执行，并将图形指令转交给桌面图形 API。

- [SpartanPort](https://github.com/FelipePrado0/SpartanPort) — 将 PS4《战神 III 重制版》带到 Windows，使用 Vulkan 渲染，另提供实验性 Linux 版本。
- [bbport](https://github.com/deadinside28/bloodborne_pc) — 让 PS4《血源诅咒》的 x86-64 程序在 Linux 和 Windows 上直接运行，上游将当前状态标为实验性可玩。
- [Bloodborne for Windows](https://github.com/Supermedo/bloodborne_pc) — 基于 bbport 的《血源诅咒》Windows 分支，支持导入 PS4 和 shadPS4 存档。
- [Driveclub Native](https://github.com/BlackLineInteractive/Driveclub-Port) — 将《驾驶俱乐部》移植到 macOS 和 Windows，两个平台分别使用 Metal 和 Vulkan 图形后端。
- [Gravity Rush Remastered](https://github.com/LucaPazienza/gravityrush_pc) — 让 PS4《重力异想世界 重制版》在 Windows 上运行，使用 shadPS4 的图形核心将 GPU 指令转换为 Vulkan，作者已测试完整主线。
- [Gravity Rush 2](https://github.com/HayatoG/gr2_pc) — 面向 PS4《重力异想世界 2》的 PC 运行时，上游已验证标题画面、菜单和游戏内操作。
- [The Last Guardian](https://github.com/HayatoG/tlg_pc) — 在 PC 上运行 PS4《最后的守护者》，通过 Vulkan 绘图，默认沿用原版 30 FPS，另有实验性解锁帧率模式。
- [inFAMOUS Second Son](https://github.com/HayatoG/iss_pc) — 在 PC 上运行《恶名昭彰：第二之子》和《破晓》，上游报告两作均可通关，仍有部分图形错误。
- [Uncharted: The Nathan Drake Collection for Windows](https://github.com/Supermedo/uncharted_pc) — 基于 bbport 将 PS4《神秘海域：德雷克合集》带到 Windows，可从同一启动器进入前三部作品。

## 静态重编译游戏 Statically Recompiled Games

这些项目将原平台的机器码预先翻译，再编译为 PC 原生程序。

- [God of War PC Port](https://github.com/danielalves96/gow-pc-port) — 将 PS2 初代《战神》的 MIPS 游戏程序静态翻译为 C++，主要面向 Windows，Linux 支持仍属实验性。
- [Recompia](https://github.com/Dittobyte/Recompia) — 将 Switch 2《Pokémon Pokopia》重编译到 Windows、Linux 和 macOS，支持多人联机。
- [Zelda 64: Recompiled](https://github.com/Zelda64Recomp/Zelda64Recomp) — 通过 N64Recomp 将 N64《塞尔达传说：姆吉拉的假面》移植到 PC，使用 RT64 渲染并支持模组。
- [Takedawn](https://github.com/xenophobentx/takedawn) — 将初代 Xbox《Burnout 3: Takedown》移植到 PC，可在本机用 AI 将菜单背景和车辆图片放大四倍。
- [Unleashed Recompiled](https://github.com/hedge-dev/UnleashedRecomp) — 将 Xbox 360《Sonic Unleashed》移植到 Windows 和 Linux，支持超宽屏和高帧率。
- [Marathon Recompiled](https://github.com/sonicnext-dev/MarathonRecomp) — 将 Xbox 360《Sonic the Hedgehog》（2006）移植到 Windows、Linux 和 macOS。
- [Lost Odyssey Recomp](https://github.com/freefrank/LostOdysseyRecomp) — 面向 Xbox 360《失落的奥德赛》的实验性原生 PC 移植。
- [slingshot-animals-recomp](https://github.com/Berny23/slingshot-animals-recomp) — 将旧版 Android《愤怒的小鸟》系列重编译到桌面平台，涵盖初代、四季、里约和太空等作品。

## 源码还原与原生移植 Decompilation and Native Ports

- [OpenGOAL](https://github.com/open-goal/jak-project) — 将 PS2《Jak and Daxter》系列的游戏逻辑还原为 GOAL 源码，再用自研编译器编译到 x86-64。
- [REDRIVER2](https://github.com/OpenDriver2/REDRIVER2) — 通过逆向工程重实现初代 PlayStation《Driver 2》，使其能在 PC 上原生运行。

## 开发工具 Porting Tools

- [bloodborne-recomp](https://github.com/bloodborne-native/bloodborne-recomp) — 将 PS4《血源诅咒》的 x86-64 函数逐个转为 C，在玩家的 Mac 上编译为原生库，尚未覆盖的指令交由运行时转译。
- [N64: Recompiled](https://github.com/N64Recomp/N64Recomp) — 将 N64 二进制程序静态翻译为 C 代码，供原生移植项目编译使用。
- [xboxrecomp](https://github.com/sp00nznet/xboxrecomp) — 面向初代 Xbox 的静态重编译工具链，将 XBE 游戏程序转换为可在桌面系统编译的代码。
- [XenonRecomp](https://github.com/hedge-dev/XenonRecomp) — 将 Xbox 360 可执行文件中的 PowerPC 代码转换为可在其他平台编译的 C++。
- [decompdecomp](https://github.com/RetroReversing/decompdecomp) — 让 AI 代理逐函数还原 C 或 C++，并比较编译后的机器码与原版是否逐字节匹配。

## License

本索引以 [MIT License](LICENSE) 授权。各项目的代码及依赖遵循其各自的许可证。
