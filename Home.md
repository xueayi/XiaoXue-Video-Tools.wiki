# 欢迎使用小雪工具箱 (XiaoXue Video Tools)

**小雪工具箱** 是一个基于 FFmpeg 和 PyQt6 构建的轻量级视频处理工具，专为视频创作者设计。它提供了 Fluent Design 风格的现代化图形界面，无需记忆复杂的命令行参数，即可轻松完成视频压制、音频处理、封装转换等任务。

当前版本：[v3.1.0](https://github.com/xueayi/XiaoXue-Video-Tools/releases/tag/v3.1.0)，Windows x64 与 macOS Apple Silicon 安装包同处一个 Release，均内置 FFmpeg/ffprobe 并附 SHA256 校验和。本版本新增 macOS 字幕字体兼容增强（字体检查、显式映射与单帧效果快照），并调整压制页信息架构与字幕内嵌/内封选择；[查看更新日志](https://github.com/xueayi/XiaoXue-Video-Tools/blob/v3.1.0/CHANGELOG.md)。

## 主要功能

*   **视频压制**: 支持 H.264/H.265 编码，提供多种画质预设（CRF/2-Pass），支持 NVENC 硬件加速。支持精确选择保留哪条音轨和字幕流。启动后自动检测可用编码器。
*   **片段与预览**: 在高级设置前选择当前视频的一段或多段，按列表顺序拼接压制；支持手输时间、原片播放、拖动定位及I/O打点。
*   **macOS**: 面向 macOS 13+ Apple Silicon（原生 arm64），提供 Apple VideoToolbox H.264/HEVC 及 CPU 编码；ASS/SSA 烧录支持字体检查、显式映射与单帧字幕效果快照。默认 ad-hoc 签名，尚未 Developer ID 公证；不提供 Intel 包。
*   **音频工具**: 支持视频音轨替换、音视频抽取（分离纯视频或纯音频，支持转码或复制）。
*   **封装转换**: 将 MP4/MKV/MOV 等容器格式互转，不重新编码，速度极快。支持精确选择保留哪些流，以及输出自定义格式；转换前预检容器兼容性。
*   **媒体元数据检测**: 使用 `ffprobe` 查看视频/音频/图片的完整流信息，包括每条音频流和字幕流的编号、语言标签等，辅助精准选择音轨/字幕。
*   **质量检测**: 批量扫描视频素材，检测分辨率、码率及 PR 兼容性问题。
*   **图片工具**: 批量图片格式转换（支持 WebP/PNG/JPG 等）。
*   **效率工具**: 批量创建文件夹、批量序列化重命名文件。

> 说明：`Shield`（露骨图片识别）功能与 `Shield 增强版` 已停止发布与维护，后续版本仅提供标准版。

## Wiki 导航

*   **[安装指南 (Installation)](Installation)**: 如何下载、配置环境及运行。
*   **[视频压制指南 (Video Encode)](Features-Video-Encode)**: 详解压制参数、音轨/字幕流选择、兼容模式及 2-Pass 编码。
*   **[片段截取与原片预览 (Clip Editing)](Features-Clip-Editing)**: 多片段拼接、手输时间、I/O 打点、原片预览与诊断参数。
*   **[音视频抽取与替换 (AV Tools)](Features-Audio-Video-Tools)**: 音轨替换与音视频抽取功能说明。
*   **[封装与图片 (Remux & Image)](Features-Remux-Image)**: 格式转换、流选择、自定义格式等功能。
*   **[媒体元数据检测 (Media Probe)](Features-Media-Probe)**: 使用 ffprobe 查看媒体文件的完整流信息，辅助音轨/字幕精确选择。
*   **[批量与效率工具 (Batch Tools)](Features-Batch-Tools)**: 重命名与文件夹创建。
*   **[质量检测 (Quality Control)](Features-Quality-Control)**: 素材 QC 功能详解。
*   **[常见问题 (FAQ)](FAQ)**: 故障排除与技巧。

### 开发者文档

*   **[开发指南 (Development Guide)](Development-Guide)**: 项目架构、如何添加新功能。
*   **[维护规范 (Maintenance Guide)](Maintenance-Guide)**: 代码风格、提交规范、测试要求。

---
*项目地址: [GitHub - XiaoXue-Video-Tools](https://github.com/xueayi/XiaoXue-Video-Tools)*

