# evo-ffmpeg（给 AI 编程助手的项目说明）

给在这个仓库里干活的 AI 编程助手（Claude Code、Codex、Antigravity 等）读。这个仓库给 [Evo](https://github.com/Evo-Apex/Evo) 编录像用的精简版 ffmpeg，是什么、怎么编见 [README.md](README.md)。

- **维护者本机**：上一层文件夹有 `../AGENTS.md`（维护者本人的工作方式，不进仓库）时先读它，说法不同以它为准
- 和 Evo 一样：界面、文档、提交说明用简体中文，代码里的名字用英文；提交说明第一行「模块：说明」，下面写改了什么、为什么、怎么验证的；一个提交、一个 PR 只做一件事；改动前先说明计划，要拍板的先问维护者
- Evo 的项目原则同样适用（见 Evo 的 `AGENTS.md`），这里特别要守的是原则 1「只看不动」、原则 2「轻量」

## 不能随便改的（要改先问维护者）

1. **只用 LGPL 的部分**：不加 `--enable-gpl`、`--enable-nonfree`，不链 x264、x265 这类 GPL 的库。改了 ffmpeg.exe 的许可证就跟着变
2. **NVIDIA 头文件的版本（`NV_HEADERS`）**：它决定玩家的 NVIDIA 驱动最低要多新（12.1 → 531.61，13.0 → 570）。升级会让驱动旧的玩家录不了
3. **ffmpeg 的版本（`VERSION`）**：换版本要重新核对源码签名（FFmpeg 的发布密钥）、SHA-256，`PATCHES` 那几行还在不在
4. **补丁（`PATCHES`）**：每处改动都写在 `PATCHES` 里，改过的地方加 `Evo <日期>` 注释，`BUILD.txt` 自动列出来（LGPL 要求写明改了什么）。不要直接改解压出来的源码
5. **只抓画面、不注入**：不加会注入游戏、hook 渲染的东西；`--disable-network` 留着（录像用不着网）

## 发版本

- 正式版：推 `v<ffmpeg 版本>-<第几版>` 的标签（如 `v9.0.2-1`），`.github/workflows/build.yml` 编好以后发 Release。推标签、发 Release 之前先问维护者（Evo 打包会下载它）
- 一个标签只发一次，发了不改、不删：Evo 按版本号和 SHA-256 认它，要改就发下一版（`-2`）

## 加功能

- `ENABLE` 只列 Evo 用得到的：Evo 的 `code/recorder.py`、`code/panel_recordings.py`、`code/highlights.py`、`tests/test_recorder.py` 等用到了什么就列什么。新加一项写清为什么要、编出来大了多少
- 用到新的外部库时加进 `PACKAGES`（MSYS2 包）和 `LICENSES`（许可证文件），静态链接，不带 dll

## 改完怎么验证

1. `python build_ffmpeg.py`：编完会自检（`ENABLE` 里的都在、NVIDIA 驱动最低版本对得上），自检不过会停下
2. 把 `dist/ffmpeg/` 放进 Evo 的 `dist/ffmpeg/`，在 Evo 里跑录像的测试（`tests/test_recorder.py`、`tests/test_obs.py`、`tests/test_recordings_page.py`，用到显卡编码器的要在有显卡的电脑上跑）
3. 改了抓画面、编码器：至少在一种显卡上真录一段；汇报时写清在哪种显卡（NVIDIA / AMD / Intel）、哪个 Windows 版本上试过，没试的也写上
