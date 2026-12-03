# Awesome Recomp 维护约定

项目索引集中在 `README.md`。沿用 awesome-retro 的单行条目、中英双语分类和中文简介。

## 收录项目

1. 确认项目面向经典游戏的原生 PC 移植、重制或相关开发工具。以项目自己的 README、开发文档和许可证为依据核对名称、原平台、移植方式和可玩进度。
2. 只收录有明确开源许可证的项目。GitHub 未识别许可证时，阅读上游许可文件，确认其适用范围。
3. 只登记项目主页或仓库地址。不要添加 ROM、BIOS、游戏资源、可执行文件或它们的下载链接。
4. 只有上游明确披露 AI 用于逆向、编码、测试等移植开发环节时，才归入「AI 辅助移植」，并写明具体用途。仅提供 AI 画质增强的项目按移植技术归类。
5. 直接执行 PS4 游戏代码并替换系统接口的项目归入「PS4 专用运行时」。其余项目按静态重编译游戏、源码还原与原生移植、开发工具归类，每个项目只出现一次。注明游戏来源平台，区分 Switch 与 Switch 2、原作与重制版。实验性或仅部分可玩的移植应注明上游报告的进度。

## 编辑与检查

使用 `- [项目名](URL) — 一句话中文描述。` 格式。加入前检查仓库是否重命名、迁移或已经收录。调整分类时同步更新目录。

- `FAIL_ON_DEAD=1 scripts/check-links.sh` 检查外部链接。
- `DRY_RUN=1 scripts/clone-all.sh` 预览按分类克隆的清单。实际克隆可用 `DEST` 指定目录，默认写入 `repos/`。

## 每晚链接检查

GitHub Actions 在默认分支于北京时间每天 23:00 检查 README 中的项目记录，也可通过 Actions 页面手动运行。作业跟随重定向，对首次返回 404 的地址间隔至少 5 秒再请求一次。两次均为 404 的记录汇总到同仓库的一个待审 PR，超时、限流和其他错误的记录保留。后续运行会刷新待审 PR，确认的 404 清空后会关闭 PR。`automation/prune-404` 是作业专用分支。

作业使用 GitHub 自动提供的 `GITHUB_TOKEN`。要允许它创建 PR，在仓库 **Settings → Actions → General → Workflow permissions** 中启用 **Allow GitHub Actions to create and approve pull requests**。
