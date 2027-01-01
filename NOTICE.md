# NOTICE

本仓库构建的 FFmpeg 共享库为 **LGPL v2.1+** 精简构建：

- 上游项目：FFmpeg 8.1.4
- 源码：<https://ffmpeg.org/releases/ffmpeg-8.1.4.tar.xz>
- 源码 SHA-256：`8155bdaf6640bfcec206d543a152832d1737a225eb64edf7d9e4f912f0f04bac`
- 未启用 `--enable-gpl`、`--enable-version3`、`--enable-nonfree`
- 仅启用 H.264 解码、D3D11VA 硬件加速、swscale、swresample 等投屏所需功能
- 动态链接使用，未修改 FFmpeg 源代码；FFmpeg 许可证见压缩包内 `LICENSE.md`

FFmpeg 项目主页：<https://ffmpeg.org>；许可说明：<https://ffmpeg.org/legal.html>。
