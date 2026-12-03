# Awesome Recomp [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 一份经典游戏原生 PC 移植的开源项目索引，关注 AI 辅助开发、静态重编译，以及通过源码还原或引擎重写实现的移植。

只收录有开源许可证的项目，只登记项目主页或仓库地址。运行游戏所需的原版数据请按上游说明自行提供。欢迎通过 PR 补充项目。

## 目录

- [AI 辅助移植 AI-Assisted Ports](#ai-辅助移植-ai-assisted-ports)
- [静态重编译游戏 Statically Recompiled Games](#静态重编译游戏-statically-recompiled-games)
- [源码还原与原生移植 Decompilation and Native Ports](#源码还原与原生移植-decompilation-and-native-ports)
- [开发工具 Porting Tools](#开发工具-porting-tools)

## AI 辅助移植 AI-Assisted Ports

本节依据维护者在项目文档中的说明，标明 AI 参与的开发环节。

- [Blood Wake Recomp](https://github.com/minimalice92/bloodwake-recomp) — 将初代 Xbox《Blood Wake》重编译到 Windows，作者用 Claude 辅助分析文件格式、验证原版行为，并开发超宽屏等重制功能。
- [LAS Recomp](https://github.com/peiikai/LASRecomp) — 将 Switch 版《塞尔达传说：织梦岛》静态重编译到 Windows、macOS 和 Linux，作者用 Claude Code 完成了大部分逆向分析、移植代码和工具开发。
- [OpenSOW](https://github.com/lukassolvar/opensow) — 用 Rust 重写即时战略游戏《State of War》，由 AI 编码代理逐个移植例程，并与原版可执行文件的运行结果比对。
- [Project Helghast](https://github.com/undecuple/project-helghast) — 借助 AI 编码代理将 PS3《杀戮地带 3》静态重编译到 PC，由维护者审查并合入改动，目前部分内容可玩。
- [Project Pyrrhus](https://github.com/undecuple/project-pyrrhus) — 借助 AI 编码代理将 PS3《杀戮地带 2》静态重编译到 Windows x64，目前部分内容可玩。
- [Unchained](https://github.com/devall96/Unchained) — 用 Claude Code 为初代 Xbox《Whiplash》开发 Windows 和 Linux 原生移植，作者已在两个平台测试开场关卡。

## 静态重编译游戏 Statically Recompiled Games

这些项目将原平台的机器码预先翻译，再编译为 PC 原生程序。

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

- [N64: Recompiled](https://github.com/N64Recomp/N64Recomp) — 将 N64 二进制程序静态翻译为 C 代码，供原生移植项目编译使用。
- [xboxrecomp](https://github.com/sp00nznet/xboxrecomp) — 面向初代 Xbox 的静态重编译工具链，将 XBE 游戏程序转换为可在桌面系统编译的代码。
- [XenonRecomp](https://github.com/hedge-dev/XenonRecomp) — 将 Xbox 360 可执行文件中的 PowerPC 代码转换为可在其他平台编译的 C++。
- [decompdecomp](https://github.com/RetroReversing/decompdecomp) — 让 AI 代理逐函数还原 C 或 C++，并比较编译后的机器码与原版是否逐字节匹配。

## License

本索引以 [MIT License](LICENSE) 授权。各项目的代码及依赖遵循其各自的许可证。
