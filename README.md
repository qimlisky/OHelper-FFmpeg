# OHelper-FFmpeg

为 [OHelper](https://github.com/qimlisky/OHelper) 投屏解码自建的 FFmpeg 精简共享库，固定版本构建，LGPL 许可。

## 构建内容

- 源码：FFmpeg **8.1.4**（`https://ffmpeg.org/releases/ffmpeg-8.1.4.tar.xz`）
  - SHA-256：`8155bdaf6640bfcec206d543a152832d1737a225eb64edf7d9e4f912f0f04bac`
- 工具链：MSVC x64（GitHub Actions `windows-latest` + MSYS2 `make` / `nasm`）
- 许可：**LGPL v2.1+**（未启用 `--enable-gpl` / `--enable-version3` / `--enable-nonfree`）
- 只保留 OHelper 投屏真正的模块：
  - `avcodec-62.dll`：H.264 解码 + D3D11VA 硬解（`h264_d3d11va` / `h264_d3d11va2`）
  - `avutil-60.dll`
  - `swscale-9.dll`：YUV420P / NV12 → BGRA 转换
  - `swresample-6.dll`：预留音频重采样
- 不构建 `avformat` / `avfilter` / `avdevice` 和命令行程序。
