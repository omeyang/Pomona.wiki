# 识别规则与 hooks

## 包是怎么识别的

大小阈值 + 扩展名清单，两者取并集：

- **大小**：任一版本超过 `--min-size` 的路径即视为包。不看扩展名，几百 MB 的包必中，无扩展名或奇怪格式也能抓到。
- **扩展名**：内置只含归档、包、磁盘镜像格式（`.tar` `.tar.gz` `.tgz` `.tar.bz2` `.tar.xz` `.tar.zst` `.zip` `.jar` `.war` `.7z` `.rar` `.gz` `.bz2` `.xz` `.zst` `.iso` `.img` `.qcow2` `.ova` `.rpm` `.deb` `.whl` `.apk` `.msi` `.pkg` `.dmg` 等），不含图片、PDF、数据库、共享库。

不同分支的包可以不同名、不同格式：KEEP 是所有分支 tip 当前内容的并集，各分支各留各的。

`--orphans` 额外选中「历史里出现过、但不在任何保留 ref 树里」的路径，无视大小。这类路径全是历史遗留，没有任何 tip 在用。

## profile：把公司特有的规律放在配置里

识别规则可以用 TOML 覆盖，代码里不写任何公司特有的内容。加载顺序，后者覆盖前者：

1. 内置默认
2. `$XDG_CONFIG_HOME/pomona/profile.toml`（`XDG_CONFIG_HOME` 未设置时为 `~/.config/pomona/profile.toml`），存在则叠加
3. `--profile <文件>` 指定的文件
4. 命令行 `--min-size`

只写需要覆盖的字段，未出现的字段保留上一层的值：

```toml
min_size = "100M"
archive_suffixes = [".tar.gz", ".tgz", ".zip", ".bundle"]
source_suffixes = [".go", ".py", ".sql", "Makefile"]
```

| 字段 | 说明 |
| --- | --- |
| `min_size` | 大小阈值，`50M` / `100K` / `2G` / 字节 |
| `archive_suffixes` | 包扩展名表；以 `.` 开头的按后缀匹配（忽略大小写），否则按文件名整体匹配 |
| `source_suffixes` | 源码扩展名表，只影响交互模式里「这是源码」的提示 |

未知字段会报错，避免拼错字段名后被静默忽略。

## hooks：推送前后的自定义动作

`push --yes` 时，若 hooks 目录（`--hooks-dir`，默认 `$XDG_CONFIG_HOME/pomona/hooks`）下存在可执行文件 `pre-push` / `post-push`，会分别在强推前后执行。机制与 git hooks 相同，脚本本身放在你自己的目录或私有仓库里。

| hook | 时机 | 失败时 |
| --- | --- | --- |
| `pre-push` | 校验通过、强推之前 | 退出码非 0 则中止，不推送 |
| `post-push` | 强推成功之后 | 退出码非 0 则报错退出（推送已完成） |

通过环境变量传参：

| 变量 | 内容 |
| --- | --- |
| `POMONA_MIRROR` | 镜像目录 |
| `POMONA_URL` | 推送目标 URL |
| `POMONA_BRANCHES` | 分支名，逗号分隔 |
| `POMONA_REMOVED_BLOBS` | 删除的历史 blob 数 |
| `POMONA_RECLAIMED_BYTES` | 预计回收字节数 |

典型用途：`pre-push` 里检查是否在维护窗口、通知协作者；`post-push` 里调用 GitLab 的 housekeeping 接口回收服务端磁盘、发消息提醒大家重新 clone。例如：

```sh
#!/bin/sh
# ~/.config/pomona/hooks/post-push
set -eu
printf '%s 已瘦身：删除 %s 个历史 blob，约回收 %s 字节，请重新 clone。\n' \
  "$POMONA_URL" "$POMONA_REMOVED_BLOBS" "$POMONA_RECLAIMED_BYTES"
```
