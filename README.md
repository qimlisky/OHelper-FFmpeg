# OHelper-FFmpeg

为 [OHelper](https://github.com/qimlisky/OHelper) 投屏解码自建的 FFmpeg 精简共享库，固定版本构建，LGPL 许可。

## 构建内容

- 上游版本：**FFmpeg 8.1.4**
- 源码：完整源码树固定放在本仓库 `ffmpeg/`（不再用版本号新建目录）
  - 对应上游源码包：`https://ffmpeg.org/releases/ffmpeg-8.1.4.tar.xz`
  - 当前上游源码包 SHA-256：`8155bdaf6640bfcec206d543a152832d1737a225eb64edf7d9e4f912f0f04bac`
  - 源码保持上游原样，精简通过构建时的 `configure` 开关完成，方便直接查阅和对接
- 工具链：MSVC x64（GitHub Actions `windows-latest` + MSYS2 `make` / `nasm`）
- 许可：**LGPL v2.1+**（未启用 `--enable-gpl` / `--enable-version3` / `--enable-nonfree`）
  - 仓库内源码保持上游原样，源码中各文件许可见 `ffmpeg/LICENSE.md`、`ffmpeg/COPYING.*`；本仓库构建的共享库未启用 GPL 部分
- 只保留 OHelper 投屏真正的模块：
  - `avcodec-62.dll`：H.264 解码 + D3D11VA 硬解（`h264_d3d11va` / `h264_d3d11va2`）+ WebP 图标解码（`webp` / `vp8`）
  - `avutil-60.dll`
  - `swscale-9.dll`：YUV420P / NV12 → BGRA 转换
  - `swresample-6.dll`：预留音频重采样
- 不构建 `avformat` / `avfilter` / `avdevice` 和命令行程序。

## 发布包清单

`ffmpeg-<上游版本>-<本地版本>-win64.zip` 包含：

- `bin/x64/avcodec-62.dll`
- `bin/x64/avutil-60.dll`
- `bin/x64/swscale-9.dll`
- `bin/x64/swresample-6.dll`
- `LICENSE.md`
- `COPYING.LGPLv2.1`
- `COPYING.LGPLv3`
- `NOTICE.md`
- `BUILD-INFO.txt`
- `SHA256SUMS.txt`
