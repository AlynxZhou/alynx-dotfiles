# Arch Linux / AUR 打包更新规则

进入对应的 Arch Linux / AUR 打包子目录后，按以下顺序执行：

1. 更新 `PKGBUILD` 中的 `pkgver` 为最新版本号，重置 `pkgrel` 为 `1`。
2. 若有新增依赖，同步更新 `depends` / `makedepends`。
3. 若 `source` 中有非 `git` 项，执行 `makepkg -g` 自动下载源码文件并生成校验和，读取输出后替换 `PKGBUILD` 中原有的校验和，更新完成后清理下载的源码文件。
4. 执行 `makepkg --printsrcinfo > .SRCINFO` 更新 `.SRCINFO`。
5. 执行 `git status -s -uno` 检查修改文件：
   - 正常情况下应仅有 `PKGBUILD` 和 `.SRCINFO`；若出现其他文件，暂停并提醒用户手动处理。
   - 若无异常，执行 `git add PKGBUILD .SRCINFO`，参照以往 `git log` 的风格生成 commit message（使用最新 tag），并执行 `git commit -m "<本次修改的 commit message>"` 提交。
