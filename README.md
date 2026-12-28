# Pixel Mochi Cat · V3

一只带着烟灰色蓬松尾巴的金色虎斑猫，适用于支持本地 V3 宠物的 Codex 桌面客户端。

| 待机 | 敲键盘 | 等待确认 |
|:---:|:---:|:---:|
| ![轻眯眼](preview/idle.gif) | ![敲键盘](preview/typing.gif) | ![举起 HELP 木牌](preview/help.gif) |
| **完成待查看** | **任务出错** | **四向移动** |
| ![庆祝](preview/review.gif) | ![垂耳捂脸](preview/error.gif) | ![移动](preview/move.gif) |

## 预览

下载仓库后，用浏览器打开 [preview/index.html](preview/index.html)。预览内嵌图集，可离线拖动、切换动作和逐帧检查。选择 80 px 可以看小尺寸效果。

## 在 macOS 上使用

1. 下载仓库并解压，把整个 [pixel-mochi-cat-v3](pixel-mochi-cat-v3/) 文件夹复制到 `~/.codex/pets/`。若已存在同名目录，先把旧目录备份到别处。
2. 确认 `pet.json` 和 `spritesheet.webp` 直接位于 `~/.codex/pets/pixel-mochi-cat-v3/` 下。
3. 在 Codex 设置的「迷你界面和智能伙伴 → 我的宠物」刷新列表，选择 **Pixel Mochi Cat · V3**。不同客户端版本的菜单可能略有差异。

## 动作

- 四向移动采用相同步序，斜向拖动复用上移或下移动作。16 个视线角度独立于移动方向。
- 任务执行时敲键盘，等待确认时举起 HELP 木牌，完成待查看时抬爪庆祝，出错时垂耳捂脸。
- 客户端控制动作触发和播放节奏。预览按钮仅用于查看动画。审批和输入仍在 Codex 中操作。

安装只需配置和图集两个文件。GitHub 上的更新不会自动写入本地宠物目录。
