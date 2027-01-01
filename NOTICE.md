# NOTICE

本仓库构建的 FFmpeg 共享库为 **LGPL v2.1+** 精简构建：

- 上游项目：FFmpeg 8.1.4
- 当前构建版本：`8.1.4-1.0`（上游 FFmpeg 8.1.4 + 本仓库修订号）
- 仓库内源码目录：`ffmpeg/`
- 对应上游源码包：<https://ffmpeg.org/releases/ffmpeg-8.1.4.tar.xz>
- 当前上游源码包 SHA-256：`8155bdaf6640bfcec206d543a152832d1737a225eb64edf7d9e4f912f0f04bac`
- 未启用 `--enable-gpl`、`--enable-version3`、`--enable-nonfree`
- 仅启用 H.264 / WebP 解码、D3D11VA 硬件加速、swscale、swresample 等所需功能
- 动态链接使用，未修改 FFmpeg 源代码；FFmpeg 许可证见仓库内 `ffmpeg/LICENSE.md`、`ffmpeg/COPYING.LGPLv2.1`、`ffmpeg/COPYING.LGPLv3`
  - 仓库内源码文件各依上游许可（多数为 LGPL v2.1+，另有少量 GPL/BSD/MIT 文件）；发布压缩包只包含 LGPL 许可文本和本构建的 LGPL 共享库

FFmpeg 项目主页：<https://ffmpeg.org>；许可说明：<https://ffmpeg.org/legal.html>。
