# 安装与运行指南

## 1. 系统要求

*   **操作系统**: Windows 10/11 (64位)
*   **核心依赖**: FFmpeg (必须正确安装并配置环境变量)

## 2. 安装 FFmpeg (必须)

本工具依赖 FFmpeg 进行所有媒体处理。如果您尚未安装，请按以下步骤操作：

1.  访问 [FFmpeg 官网下载页](https://ffmpeg.org/download.html) 或 [Gyan.dev](https://www.gyan.dev/ffmpeg/builds/) 下载最新发布的 **git-full** 版本构建 (Release build)。
2.  解压下载的压缩包。
3.  将解压后的 `bin` 文件夹路径 (例如 `C:\ffmpeg\bin`) 添加到系统的 **PATH 环境变量** 中。
    *   *搜索 "编辑系统环境变量" -> 点击 "环境变量" -> 在 "系统变量" 中找到 "Path" -> 点击 "编辑" -> "新建" -> 粘贴路径 -> 确定。*
4.  验证安装：打开 CMD (命令提示符)，输入 `ffmpeg -version`，如果显示版本信息则安装成功。

## 3. 运行方式

### 方式 A: 直接运行 (推荐)
如果您使用的是打包好的 `.exe` 版本：
1.  直接双击 `小雪工具箱.exe` 即可启动。
2.  程序启动时会自动检测 FFmpeg 是否可用。

### 方式 B: 源码运行 (开发/调试)
如果您想通过源码运行或参与开发：

1.  **安装 Python**: 需要 Python 3.8 或更高版本。
2.  **克隆仓库**:
    ```bash
    git clone https://github.com/xueayi/XiaoXue-Video-Tools.git
    cd XiaoXue-Video-Tools
    ```
3.  **创建虚拟环境 (推荐)**:
    ```bash
    python -m venv venv
    # 激活虚拟环境:
    # Windows CMD:
    venv\Scripts\activate.bat
    # PowerShell:
    .\venv\Scripts\Activate.ps1
    ```
4.  **安装依赖**:
    ```bash
    pip install -r requirements.txt
    ```
5.  **启动程序**:
    ```bash
    python main.py
    ```

## 4. 常见启动问题

*   **报错 "FFmpeg not found"**: 请仔细检查步骤 2，确保 `bin` 目录路径正确添加到了 Path 中，并重启电脑生效。
*   **界面显示乱码**: 请确保您的系统语言设置为中文，或在 Python 运行时指定 UTF-8 编码。
