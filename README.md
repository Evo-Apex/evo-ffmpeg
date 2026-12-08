# evo-ffmpeg

[Evo](https://github.com/Evo-Apex/Evo)（Apex Legends 的 PC 战绩记录器）录像用的精简版 ffmpeg：编译脚本、对 ffmpeg 源码的补丁。以后还会放录像兼容性的实测工具和结果。

## 是什么

一个 `ffmpeg.exe`（约 11 MB，压缩后约 4 MB，不带 dll），只带 Evo 用得到的部分：

- 抓画面：Windows Graphics Capture（只抓游戏窗口）、桌面复制
- 显卡硬件编码：NVIDIA（NVENC）、AMD（AMF）、Intel（QSV）的 H.264 和 AV1
- 声音 AAC；封装 MP4、MKV、MPEG-TS；缩略图 JPEG；AV1 解码（dav1d）
- 不联网（`--disable-network`），不带 x264 等 GPL 的部分

完整列表见 `build_ffmpeg.py` 的 `ENABLE`。

## 和官方版、常见的完整版有什么不一样

| | evo-ffmpeg | 完整版（如 gyan.dev full） |
|---|---|---|
| 大小 | 约 11 MB | ffmpeg.exe 约 228 MB |
| NVIDIA 驱动最低 | 531.61（固定用 NVENC 12.1 的头文件） | 570 |
| AMD 显卡直接编码抓到的画面 | 能（打了补丁） | 不能（报 `SubmitInput() failed with error 18`） |
| 许可证 | LGPL 2.1 或更新版本 | GPL |

两处补丁（`build_ffmpeg.py` 的 `PATCHES`，改过的地方写着 `Evo 2026-11-28`）：`libavfilter/vsrc_gfxcapture_winrt.cpp`、`libavfilter/vsrc_ddagrab.c` 抓到的画面加上 `D3D11_BIND_SHADER_RESOURCE`，AMD 的编码器才读得了。截至 2026-12-08 官方代码还没改。

## 怎么编

1. 装 MSYS2：`winget install MSYS2.MSYS2 --location E:\msys64`（装在别处时设环境变量 `MSYS2_ROOT`）
2. `python build_ffmpeg.py`（只用 Python 自带的库）：装编译要用的 MSYS2 包，下载源码和 NVIDIA 头文件并核对 SHA-256，打补丁，configure、make，自检
3. 结果在 `dist/ffmpeg/`：`ffmpeg.exe`、`licenses/`、`BUILD.txt`（版本、源码地址、configure 参数、这个仓库的提交）

## Evo 怎么用它

Evo 打包时把 `dist/ffmpeg/` 复制进安装包的 `Evo\ffmpeg\`。以后改成由 GitHub Actions 自动编、发在这个仓库的 Releases 里，Evo 打包时按版本号和 SHA-256 下载（还在做）。

Evo 要用 ffmpeg 的新功能（新的滤镜、编码器、格式）时，先在这里的 `ENABLE` 加上、编一版，Evo 再改成用这一版。

## 许可证

这个仓库里的脚本和补丁：LGPL 2.1 或更新版本（见 [LICENSE](LICENSE)），和 ffmpeg 一样。编出来的 `ffmpeg.exe` 和静态链进去的库（libvpl、dav1d 等）的许可证见 `dist/ffmpeg/licenses/`。
