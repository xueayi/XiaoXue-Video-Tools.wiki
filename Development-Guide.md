# Development Guide / 开发指南

本文档介绍如何为小雪工具箱开发新功能或插件。

## 目录

- [项目架构](#项目架构)
- [目录结构](#目录结构)
- [模块职责](#模块职责)
- [如何添加新功能](#如何添加新功能)
- [代码示例](#代码示例)

---

## 项目架构

小雪工具箱采用 **模块化分层架构**，将 GUI、业务逻辑、核心功能解耦：

```
┌─────────────────────────────────────────────────┐
│                   main.py                       │
│              (程序入口 + 命令分发)               │
└─────────────────────┬───────────────────────────┘
                      │
    ┌─────────────────┼─────────────────┐
    ▼                 ▼                 ▼
┌──────────┐   ┌───────────┐   ┌──────────────┐
│ gui_tabs │   │ executors │   │ notify_config│
│  (GUI)   │   │  (业务)   │   │   (配置)     │
└────┬─────┘   └─────┬─────┘   └──────────────┘
     │               │
     └───────┬───────┘
             ▼
    ┌─────────────────┐
    │  core / presets │
    │    (核心功能)    │
    └─────────────────┘
```

---

## 目录结构

```
小雪工具箱/
├── main.py                  # 程序入口 (命令分发)
├── requirements.txt         # Python 依赖
├── requirements-shield.txt  # Shield 版额外依赖
├── bin/                     # FFmpeg 和 AviSynth 依赖
│   ├── ffmpeg.exe
│   ├── ffprobe.exe
│   ├── AviSynth.dll         # AviSynth 核心
│   ├── LSMASHSource.dll     # 视频解码插件
│   └── VSFilter.dll         # 字幕渲染插件
├── src/                     # 核心模块
│   ├── gui_config.py        # GUI 配置常量
│   ├── gui_tabs.py          # GUI 标签页定义
│   ├── notify_config.py     # 通知配置管理
│   ├── presets.py           # 编码器/预设配置
│   ├── core.py              # FFmpeg 命令构建
│   ├── compat_encoder.py    # 兼容模式 (AviSynth)
│   ├── encode_params.py     # 编码参数数据类
│   ├── qc.py                # 素材质量检测
│   ├── utils.py             # 工具函数
│   ├── notify.py            # 通知发送模块
│   ├── nsfw_detect.py       # 露骨图片识别 (Shield)
│   ├── image_converter.py   # 图片格式转换
│   ├── folder_creator.py    # 批量文件夹创建
│   ├── batch_renamer.py     # 批量序列重命名
│   ├── post_transfer.py     # 压制后文件分发模块
│   ├── help_texts.py        # 使用说明文本
│   └── executors/           # 执行器模块
│       ├── video_executor.py    # 视频/音频执行
│       ├── file_executor.py     # 文件转换执行
│       ├── batch_executor.py    # 批量操作执行
│       ├── qc_executor.py       # 质量检测执行
│       ├── shield_executor.py   # Shield 功能执行
│       └── misc_executor.py     # 杂项功能执行
└── tests/                   # 测试用例
    ├── conftest.py              # pytest fixtures
    ├── test_encode_params.py    # 编码参数测试
    ├── test_notify_config.py    # 通知配置测试
    ├── test_video_executor.py   # 视频执行器测试
    ├── test_file_executor.py    # 文件执行器测试
    ├── test_qc_executor.py      # QC 执行器测试
    ├── test_batch_renamer.py    # 批量重命名测试
    └── test_post_transfer.py    # 文件分发模块测试
```

---

## 模块职责

| 模块                   | 职责                               |
| ---------------------- | ---------------------------------- |
| `main.py`              | 程序入口，命令分发，不包含业务逻辑 |
| `src/gui_config.py`    | Gooey GUI 配置常量                 |
| `src/gui_tabs.py`      | 各功能标签页的参数定义             |
| `src/notify_config.py` | 通知配置的加载、保存、发送         |
| `src/presets.py`       | 编码器、分辨率、格式等预设值       |
| `src/core.py`          | FFmpeg 命令构建和执行              |
| `src/post_transfer.py` | 压制完成后文件的移动或复制         |
| `src/executors/`       | 各功能的执行逻辑                   |

---

## 如何添加新功能

### 步骤 1：定义预设（如需要）

在 `src/presets.py` 中添加相关常量：

```python
# 新功能预设示例
MY_FEATURE_OPTIONS = {
    "选项A": "value_a",
    "选项B": "value_b",
}
```

### 步骤 2：创建执行器

在 `src/executors/` 目录下创建新的执行器文件：

```python
# src/executors/my_feature_executor.py
from colorama import Fore, Style
from .common import print_task_header

def execute_my_feature(args):
    """执行我的新功能。"""
    print_task_header("我的新功能")
    
    # 获取参数
    param1 = args.my_param1
    param2 = getattr(args, 'my_param2', '默认值')
    
    # 执行逻辑
    print(f"参数1: {param1}")
    print(f"参数2: {param2}")
    
    # 返回结果
    print(f"{Fore.GREEN}✓ 任务完成{Style.RESET_ALL}")
```

### 步骤 3：注册执行器

在 `src/executors/__init__.py` 中导出：

```python
from .my_feature_executor import execute_my_feature

__all__ = [
    # ... 其他执行器
    "execute_my_feature",
]
```

### 步骤 4：创建 GUI 标签页

在 `src/gui_tabs.py` 中添加注册函数：

```python
def register_my_feature_tab(subs):
    """注册我的新功能标签页。"""
    parser = subs.add_parser(
        "我的新功能",
        help="功能描述"
    )
    
    group = parser.add_argument_group("参数设置")
    
    group.add_argument(
        "--my_param1",
        metavar="参数1",
        help="参数1的说明",
        widget="TextField",
    )
    
    group.add_argument(
        "--my_param2",
        metavar="参数2",
        default="默认值",
        choices=["选项1", "选项2"],
        help="参数2的说明",
        widget="Dropdown",
    )
```

### 步骤 5：在 main.py 中集成

```python
# 导入
from src.gui_tabs import register_my_feature_tab
from src.executors import execute_my_feature

# 在 main() 中注册标签页
register_my_feature_tab(subs)

# 在 dispatch_command() 中添加处理
auto_notify_tasks["我的新功能"] = execute_my_feature
```

### 步骤 6：编写测试

在 `tests/` 目录下创建测试文件：

```python
# tests/test_my_feature_executor.py
import pytest
from src.executors.my_feature_executor import execute_my_feature

class TestExecuteMyFeature:
    def test_basic_execution(self):
        # 测试基本执行流程
        pass
```

### 步骤 7：更新文档

- 更新wiki中的开发指南结构目录。

- 更新wiki中的功能说明。

- 更新CHANGELOG.md。

- 更新help_texts.py。

---

## 代码示例

### 使用 Gooey 控件

```python
# 文件选择器
group.add_argument(
    "--input",
    metavar="输入文件",
    widget="FileChooser",
    gooey_options={"wildcard": "视频文件|*.mp4;*.mkv"},
)

# 多文件选择器
group.add_argument(
    "--inputs",
    metavar="输入文件",
    widget="MultiFileChooser",
    nargs="+",
)

# 目录选择器
group.add_argument(
    "--output_dir",
    metavar="输出目录",
    widget="DirChooser",
)

# 下拉菜单
group.add_argument(
    "--preset",
    metavar="预设",
    choices=list(MY_PRESETS.keys()),
    default="默认选项",
    widget="Dropdown",
)

# 勾选框
group.add_argument(
    "--enable_feature",
    metavar="启用功能",
    action="store_true",
    widget="BlockCheckbox",
)
```

### 调用 FFmpeg

```python
from src.core import run_ffmpeg_command

cmd = [
    "ffmpeg",
    "-i", input_path,
    "-c:v", "libx264",
    "-crf", "18",
    output_path
]

return_code = run_ffmpeg_command(cmd)
```

---

## 相关文档

- [维护规范](Maintenance-Guide)
- [视频压制功能](Features-Video-Encode)
- [常见问题](FAQ)
