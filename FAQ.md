# 常见问题 (FAQ)

## Q1: 打开软件提示 "FFmpeg not found"？
**A**: Windows与Mac发布包均内置FFmpeg/ffprobe。请完整解压，不要单独移动exe或删除`_internal`/应用包内文件。源码运行则需要在`bin/`、环境变量、配置或PATH中提供对应平台的FFmpeg和ffprobe，详见[安装指南](Installation)。

## Q2: 压制视频时速度很慢？
**A**:
*   检查您选择的 **预设**。CRF16 或 "placebo" 速度档位会非常慢。
*   如果您的电脑有 NVIDIA 显卡，建议选择 **N卡硬件加速** 预设，速度通常是 CPU 的 5-10 倍。
*   2-Pass 模式本身就是双倍耗时，非必要不推荐。

## Q3: 兼容模式生成的字幕字体不对？
**A**: 兼容模式依赖 Windows 系统安装的字体。请确保 ASS 字幕样式中指定的字体（如 "SimHei"）已经安装在您的电脑系统中。

## Q4: 杀毒软件报错？
**A**: 由于本工具是使用 PyInstaller 打包的 EXE，且未购买数字签名证书，某些杀毒软件（如 360、Windows Defender）可能会误报。
*   请将 `小雪工具箱.exe` 添加到信任白名单。
*   或者您可以下载源码自己运行。

## Q5: macOS如何安装，有哪些差异？
**A**: [v2.3.0-alpha.4](https://github.com/xueayi/XiaoXue-Video-Tools/releases/tag/v2.3.0-alpha.4)提供macOS 13+ Apple Silicon原生`.app`，解压后拖入“应用程序”，无需Homebrew。支持Apple VideoToolbox与CPU编码，字幕使用libass；AviSynth仅Windows可用，Mac更新暂为检查版本并打开下载页。Mac包尚未Developer ID公证，最低系统实机及Intel版尚未验收/提供。

## Q6: 遇到 "Permission denied" 错误？
**A**:
*   请不要将工具放在 C 盘 Program Files 等受限目录。
*   确保没有其他播放器正在占用您要处理的视频文件。
*   尝试以管理员身份运行工具。

## Q7: 为什么截取片段后音频不再直接复制？
**A**: 精确裁切和拼接使用音频滤镜，需要重新编码。片段模式将“复制”策略改为AAC，并在摘要明确显示；所选多音轨分别处理。整段模式保留原复制策略。

## Q8: 预览里看不到字幕，或者片段模式不能保留软字幕？
**A**: 预览用于观察原片和I/O打点，不模拟导出字幕、缩放或压缩效果。外挂硬字幕会按原素材时间烧录并随片段走；内封软字幕需要重新编排时间轴，首版片段模式暂不支持，执行时会明确拒绝。需要保留软字幕可关闭片段模式。
