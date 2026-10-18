# 安装与运行指南

## 系统要求与下载

从[Release](https://github.com/xueayi/XiaoXue-Video-Tools/releases)下载对应系统的安装包。当前双平台预发布为[v2.3.0-alpha.2](https://github.com/xueayi/XiaoXue-Video-Tools/releases/tag/v2.3.0-alpha.2)，Release正文提供两份安装包SHA256校验和。

| 平台 | 安装包 | 运行方式 |
| --- | --- | --- |
| Windows 10/11 x64 | `XiaoXueToolbox_v2.3.0-alpha.2_Windows_x64.zip` | 完整解压，双击`小雪工具箱.exe` |
| macOS 13+ Apple Silicon | `XiaoXueToolbox_v2.3.0-alpha.2_macOS_arm64.zip` | 解压，将`小雪工具箱.app`拖入“应用程序” |

两种包均内置FFmpeg/ffprobe，无需另装或配置PATH。Windows不要单独移动exe或删除`_internal`；Mac不需要Homebrew。Mac包仅做ad-hoc签名，尚未Developer ID公证；如系统拦截，请确认下载来源后按macOS“隐私与安全性”提示打开。目前不提供Intel Mac包，macOS 13最低系统仍需实机验收。

## 平台差异与存储

- Windows默认便携模式，目录不可写时回退到`%APPDATA%` / `%LOCALAPPDATA%`。
- macOS配置、数据、缓存及日志保存在用户`~/Library`，可在设置页查看和打开实际位置。
- Windows可使用AviSynth/VSFilter字幕兼容模式；Mac隐藏此选项，字幕使用libass。
- Mac支持Apple VideoToolbox H.264/HEVC和CPU编码；Apple质量值0–100，越高画质越好。
- Mac首版检查更新后打开Release下载页；预发布不会替换正式版更新通道。

## 从源码运行

需要Python 3.12。克隆仓库并创建虚拟环境：

```bash
git clone https://github.com/xueayi/XiaoXue-Video-Tools.git
cd XiaoXue-Video-Tools
# 使用本次预发布代码
git checkout v2.3.0-alpha.2
python -m venv .venv
```

Windows PowerShell激活：`.\.venv\Scripts\Activate.ps1`；macOS激活：`source .venv/bin/activate`。

```bash
pip install -r requirements.txt -r requirements-dev.txt
python main.py
```

源码运行需要对应平台的FFmpeg和ffprobe。查找顺序为资源/安装目录`bin`、`XIAOXUE_FFMPEG`/`XIAOXUE_FFPROBE`环境变量或配置、系统PATH。Mac可按主仓库README使用固定SHA256媒体构建准备脚本。

## 测试与播放诊断

Windows：

```powershell
$env:QT_QPA_PLATFORM='offscreen'
$env:XIAOXUE_NO_UPDATE_CHECK='1'
python -m pytest -ra
```

macOS：

```bash
QT_QPA_PLATFORM=offscreen XIAOXUE_NO_UPDATE_CHECK=1 python -m pytest -ra
```

冻结入口支持静音原片解码和定位诊断：

```text
XiaoXueToolbox --media-diagnostics 输入视频.mp4 --report preview-report.json
```

Windows入口名为`小雪工具箱.exe`，Mac入口位于`小雪工具箱.app/Contents/MacOS/XiaoXueToolbox`。诊断输入应为可定位、长于1秒的视频，最多等待10秒。

片段截取与预览操作见[视频压制指南](Features-Video-Encode#视频片段截取与原片预览)。
