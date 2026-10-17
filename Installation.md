# 安装与运行指南

## 1. 系统要求

*   **操作系统**: Windows 10/11 (64位)
*   **核心依赖**: FFmpeg (必须正确安装并配置环境变量)

## 2. 运行方式

### 方式 A: 直接运行 (推荐)
如果您使用的是下载的 `.zip` 发布包：
1.  解压压缩包。
2.  直接双击 `小雪工具箱.exe` 即可启动。

### 方式 B: 源码运行 (开发/调试)
如果您想通过源码运行或参与开发：

1.  **安装 FFmpeg (可选)**:
    源码运行需要系统环境（环境变量或开发路径的bin目录下）中已配置 FFmpeg和FFprobe。
    1.  访问 [FFmpeg 官网下载页](https://ffmpeg.org/download.html) 或 [Gyan.dev](https://www.gyan.dev/ffmpeg/builds/) 下载最新发布的 **git-full** 版本。
    2.  将其 `bin` 文件夹路径添加至系统的 **PATH 环境变量**。
    3.  验证安装：打开 CMD 输入 `ffmpeg -version`。
    4.  另一种方式是保证开发路径的 `bin` 文件夹路径下有 `ffmpeg.exe`和`ffprobe.exe`。

2.  **安装 Python**: 需要 Python 3.12 或更高版本。

3.  **克隆仓库**:
    ```bash
    git clone https://github.com/xueayi/XiaoXue-Video-Tools.git
    cd XiaoXue-Video-Tools
    ```
4.  **创建虚拟环境 (推荐)**:
    ```bash
    python -m venv venv
    # 激活虚拟环境:
    # Windows CMD:
    venv\Scripts\activate.bat
    # PowerShell:
    .\venv\Scripts\Activate.ps1
    ```
5.  **安装依赖**:
    ```bash
    pip install -r requirements.txt            # 运行时依赖
    pip install -r requirements-dev.txt        # 开发/测试依赖 (含 pytest)
    ```
6.  **启动程序**:
    ```bash
    python main.py
    ```
7.  **运行测试 (可选)**:
    ```powershell
    $env:QT_QPA_PLATFORM='offscreen'; python -m pytest -q
    ```
   CI 已通过 `.github/workflows/test.yml` 在 `main` 的 push / PR 上自动执行同一命令。

## 4. 常见启动问题

*   **报错 "FFmpeg not found"**: 请仔细检查步骤 2，确保 `bin` 目录路径正确添加到了 Path 中，并重启电脑生效。
*   **界面显示乱码**: 请确保您的系统语言设置为中文，或在 Python 运行时指定 UTF-8 编码。
