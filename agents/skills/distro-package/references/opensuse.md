# openSUSE / OBS 打包更新规则

进入对应的 openSUSE / OBS 打包子目录后，根据是否存在 `_service` 文件选择对应流程执行。

## 情况一：存在 `_service` 文件

1. 读取 `_service` 文件中对应该项目的 `revision` 参数，获取打包使用的上个 tag。
2. 更新 `revision` 为最新 tag。
3. 执行 `osc service runall` 自动更新源码文件和 `spec` 文件。
4. 若有新增依赖，同步更新 `spec` 文件中的 `BuildRequires` / `Requires`。
5. 执行 `osc rm <上个 tag 对应的源码的 obscpio 文件>` 移除上个版本的 `obscpio` 文件。
6. 执行 `osc add <最新 tag 对应的源码的 obscpio 文件>` 添加最新版本的 `obscpio` 文件，清理服务运行过程中下载的源码目录和源码 tar 包。
7. 将主项目 `git log` 里的更新内容总结为 changelog（仅做格式转换，不需要查询无关信息），执行 `osc vc --message "<总结的 changelog>"` 更新 `changes` 文件，并检查新添加的内容是否有超过 65 个字符的行需要换行。
8. 执行 `osc status`，确认变更仅包含 `_service`（`M`）、上个版本的 `obscpio` 文件（`D`）、最新版本的 `obscpio` 文件（`A`）、`spec`（`M`）和 `changes`（`M`）；若存在多余的未跟踪文件（`?`）或其他未期望的变更，暂停并提醒用户手动处理。

## 情况二：不存在 `_service` 文件

1. 读取 `spec` 文件中的 `Version:` 字段，获取打包使用的上个版本号。
2. 更新 `spec` 文件中的 `Version:` 为最新版本号。
3. 若有新增依赖，同步更新 `spec` 文件中的 `BuildRequires` / `Requires`。
4. 读取 `spec` 文件中 `Source:` 或 `Source0:` 的路径，将其中的宏（如 `%{name}`、`%{version}`）替换为实际值，执行 `curl -fL "<展开后的 URL>" -o "<目标文件名>"` 下载最新版本的源码包（确保保存的文件名与 `Source` 字段末尾的文件名完全一致），并执行 `tar -tf <最新版本号对应的源码包> >/dev/null` 确认压缩包完整有效。
5. 执行 `osc rm <上个版本号对应的源码包>` 移除上个版本的源码包。
6. 执行 `osc add <最新版本号对应的源码包>` 添加最新版本的源码包。
7. 将主项目 `git log` 里的更新内容总结为 changelog（仅做格式转换，不需要查询无关信息），执行 `osc vc --message "<总结的 changelog>"` 更新 `changes` 文件，并检查新添加的内容是否有超过 65 个字符的行需要换行。
8. 执行 `osc status`，确认变更仅包含旧源码包（`D`）、新源码包（`A`）、`spec`（`M`）和 `changes`（`M`）；若存在多余的未跟踪文件（`?`）或其他未期望的变更，暂停并提醒用户手动处理。
