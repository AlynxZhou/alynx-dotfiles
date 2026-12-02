---
name: distro-package
description: 当项目发布新版本或打完新 git tag 后，自动更新 `packages/` 目录下各 Linux 发行版（Arch Linux / AUR、openSUSE / OBS）的打包文件、校验和与 changelog。在用户提到“更新打包文件”、“发版打包”、“更新 AUR / OBS”、“bump package”时使用此技能。
---
# 多发行版发版打包工作流

## 通用前置步骤

1. **版本号**：如无其他说明，优先使用 `git tag --sort=-v:refname | head -n 2` 获取该项目最新 tag 和上个 tag，最新版本号为最新 tag 去掉 `v` 前缀。
2. **更新内容**：在主项目运行 `git log <上个 tag>..<最新 tag> --oneline`，总结实际更新内容。

## 发行版识别与路由

扫描主项目 `packages/` 目录下的子目录，按打包特征按需读取对应参考文档并逐个处理；若不存在对应发行版目录，则跳过：

- **Arch Linux / AUR**（子目录包含 `PKGBUILD`）：读取并严格执行 [references/archlinux.md](references/archlinux.md)。
- **openSUSE / OBS**（子目录包含 `spec` 文件）：读取并严格执行 [references/opensuse.md](references/opensuse.md)。

## 审核与安全红线

- **严禁** 在任何仓库执行 `git push` 或 `osc commit`。
- **严禁** 自行查找当前工作目录以外的发行版打包文件并修改。
- 全部处理完毕后，按发行版列出修改的文件清单、提交信息或 changelog 摘要，等待用户人工检查后推送。
