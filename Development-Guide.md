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
│              (PyQt6 应用入口)                    │
└─────────────────────┬───────────────────────────┘
                      │
    ┌─────────────────┼─────────────────┐
    ▼                 ▼                 ▼
┌──────────┐   ┌───────────┐   ┌──────────────┐
│ src/ui/  │   │ executors │   │  core/presets│
│  (GUI)   │   │  (业务)   │   │  (命令/参数) │
└──────────┘   └─────┬─────┘   └──────┬───────┘
                     │                │
                     └───────┬────────┘
                             ▼
                    ┌─────────────────┐
                    │ FFmpeg / ffprobe │
                    └─────────────────┘
```

GUI 层使用 **PyQt6** 构建，通过 `QThread` 异步调用执行器，保证界面不卡顿。

`v2.3.0-alpha.4`新增单源片段链：`clip_plan.py`保存不可变区间计划，`clip_validation.py`经现有可取消runner逐段检查视频帧；`clip_editor.py`负责列表，`preview_panel.py`使用Qt Multimedia播放原片并记录显示帧PTS。摘要、进度与执行器共用片段快照。两平台PyInstaller均收集Qt Multimedia插件和动态库，冻结包通过`--media-diagnostics VIDEO --report JSON`验证解码与定位。

---

## 目录结构

```
小雪工具箱/
├── main.py                      # PyQt6 应用入口
├── requirements.txt             # 运行时依赖
├── requirements-dev.txt         # 开发/测试依赖 (pytest 等)
├── pyproject.toml               # 项目元数据 (requires-python>=3.12)
├── PYQT_REFACTOR.md             # PyQt6 重构方案文档
├── bin/                         # FFmpeg 和 AviSynth 依赖
│   ├── ffmpeg.exe
│   ├── ffprobe.exe
│   ├── AviSynth.dll
│   ├── LSMASHSource.dll
│   └── VSFilter.dll
├── src/                         # 核心模块
│   ├── gui_config.py            # GUI 配置常量 (窗口尺寸/图标)
│   ├── platform/                # 平台抽象: PlatformPaths / PlatformCapabilities / no_window
│   ├── capabilities/            # FFmpeg 能力探测 / 编码器能力 / 容器兼容矩阵
│   ├── update/                  # 更新后端 (backend/checker/version/windows/macos)
│   ├── ui/                      # PyQt6 界面层
│   │   ├── widgets.py           # 通用控件 (WheelGuardComboBox: 滚轮守卫 + 自绘三角箭头)
│   │   ├── main_window.py       # 主窗口 (侧边栏 + 页面 + 仪表盘 + 日志)
│   │   ├── sidebar.py           # 侧边栏导航 (药丸形指示器动画)
│   │   ├── log_panel.py         # 日志面板 (深色终端 + 平滑滚动)
│   │   ├── task_runner.py       # QThread 异步任务执行器
│   │   ├── animations.py        # 可复用动画 (页面滑动/按钮脉冲/淡入)
│   │   ├── ffmpeg_progress.py   # FFmpeg 输出进度解析器
│   │   ├── progress_dashboard.py# 旧进度仪表盘 (主窗口已改用 TaskArea)
│   │   ├── base_tab.py          # Tab 页面基类
│   │   ├── args_builder.py      # 参数构建 (Namespace 兼容)
│   │   ├── theme.py             # QSS 样式表 (Fluent Design 风格)
│   │   ├── task_state.py        # 任务视图状态 (TaskStatus/TaskViewState)
│   │   ├── task_card.py         # 任务卡/任务区组件
│   │   ├── error_card.py        # 失败错误卡与错误分类
│   │   ├── collapsible_log.py   # 可折叠日志容器
│   │   ├── home_page.py         # 首页
│   │   ├── settings_page.py     # 设置页
│   │   └── tabs/                # 各功能页面
│   │       ├── encode_tab.py        # 视频压制
│   │       ├── replace_audio_tab.py # 音频替换
│   │       ├── remux_tab.py         # 封装转换
│   │       ├── qc_tab.py            # 素材质量检测
│   │       ├── extract_av_tab.py    # 音视频抽取
│   │       ├── media_probe_tab.py   # 媒体元数据检测
│   │       ├── image_convert_tab.py # 图片转换
│   │       ├── folder_creator_tab.py# 文件夹创建
│   │       └── batch_rename_tab.py  # 批量重命名
│   ├── presets.py               # 编码器/预设配置
│   ├── core.py                  # FFmpeg 命令构建
│   ├── compat_encoder.py        # 兼容模式 (AviSynth)
│   ├── encode_params.py         # 编码参数数据类
│   ├── qc.py                    # 素材质量检测
│   ├── utils.py                 # 工具函数
│   ├── image_converter.py       # 图片格式转换
│   ├── folder_creator.py        # 批量文件夹创建
│   ├── batch_renamer.py         # 批量序列重命名
│   ├── post_transfer.py         # 压制后文件分发模块
│   └── executors/               # 执行器模块
│       ├── video_executor.py        # 视频/音频执行
│       ├── file_executor.py         # 文件转换执行
│       ├── batch_executor.py        # 批量操作执行
│       ├── qc_executor.py           # 质量检测执行
│       └── probe_executor.py        # 媒体检测执行
└── tests/                       # 测试用例
    ├── conftest.py
    ├── test_encode_params.py
    ├── test_video_executor.py
    ├── test_file_executor.py
    ├── test_p0_data_safety.py
    ├── test_command_snapshot.py
    ├── test_qc_executor.py
    ├── test_batch_renamer.py
    ├── test_post_transfer.py
    ├── capabilities/            # 能力探测/编码器/容器矩阵
    ├── platform/                # 平台路径/能力/进程参数
    ├── process/                 # ProcessRunner / 进度解析 / 取消
    ├── task/                    # TaskResult / TaskReport / TaskContext
    ├── ui/                      # 界面与组件测试
    └── update/                  # 更新后端测试
```

---

## 模块职责

| 模块                            | 职责                                      |
| ------------------------------- | ----------------------------------------- |
| `main.py`                       | PyQt6 应用入口，启动 GUI                   |
| `src/ui/main_window.py`         | 主窗口，集成侧边栏、页面堆叠、任务卡执行区、折叠日志 |
| `src/ui/task_card.py`           | 任务卡/任务区组件 (状态、进度、取消)       |
| `src/ui/widgets.py`             | 通用控件 (滚轮守卫下拉框 + 自绘三角箭头)   |
| `src/platform/`                 | 平台路径/能力/进程参数抽象                 |
| `src/capabilities/`             | FFmpeg/编码器/容器能力探测与预检           |
| `src/update/`                   | 更新后端 (Windows 自更新 / macOS check-only)|
| `src/ui/error_card.py`          | 失败错误卡与错误分类                       |
| `src/ui/collapsible_log.py`     | 可折叠日志容器                             |
| `src/ui/tabs/`                  | 各功能页面的表单定义                       |
| `src/ui/task_runner.py`         | QThread 异步任务执行                       |
| `src/ui/animations.py`          | 可复用动画 (页面滑动、按钮脉冲、淡入等)    |
| `src/ui/ffmpeg_progress.py`     | FFmpeg stderr 实时进度解析                 |
| `src/ui/progress_dashboard.py`  | 旧进度仪表盘 (主窗口已改用 TaskArea)        |
| `src/ui/sidebar.py`             | 侧边栏导航 (药丸形指示器 + 滑动动画)       |
| `src/ui/log_panel.py`           | 日志面板 (深色终端风格 + 平滑滚动)          |
| `src/ui/base_tab.py`            | Tab 页面基类，通用控件辅助方法             |
| `src/ui/theme.py`               | QSS 样式表 (Fluent Design 风格)            |
| `src/_version.py`               | 版本号 (从 git tag 自动读取或 CI 注入)     |
| `src/gui_config.py`             | 窗口配置常量、图标路径                     |
| `src/presets.py`                | 编码器、质量预设、输出格式、轨道选项等预设值 |
| `src/core.py`                   | FFmpeg 命令构建和执行                      |
| `src/post_transfer.py`          | 压制完成后文件的移动或复制                 |
| `src/executors/`                | 各功能的执行逻辑                           |

---

## 如何添加新功能

### 步骤 1：定义预设（如需要）

在 `src/presets.py` 中添加相关常量：

```python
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
    
    param1 = args.my_param1
    param2 = getattr(args, 'my_param2', '默认值')
    
    print(f"参数1: {param1}")
    print(f"参数2: {param2}")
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

### 步骤 4：创建 Tab 页面

在 `src/ui/tabs/` 下创建新文件：

```python
# src/ui/tabs/my_feature_tab.py
from ..base_tab import BaseTab
from ..args_builder import ArgsNamespace

class MyFeatureTab(BaseTab):
    def __init__(self, parent=None):
        super().__init__("我的新功能", parent)

        io = self.add_group("参数设置")
        self.param1_edit = self.add_text_input(
            io, "参数1", "", "参数1的说明",
        )
        self.param2_combo = self.add_combo(
            io, "参数2", ["选项1", "选项2"], "选项1",
        )
        self.add_stretch()

    def build_args(self):
        return ArgsNamespace(
            command=self.command_name,
            my_param1=self.param1_edit.text(),
            my_param2=self.param2_combo.currentText(),
        )
```

**可用的控件辅助方法：**

| 方法                   | 说明               | 返回值         |
|------------------------|--------------------|----------------|
| `add_file_chooser()`   | 单文件选择 (支持拖放) | `QLineEdit`    |
| `add_file_saver()`     | 文件保存路径       | `QLineEdit`    |
| `add_dir_chooser()`    | 目录选择 (支持拖放) | `QLineEdit`    |
| `add_multi_file_chooser()` | 多文件选择 (支持拖放) | `QLineEdit` |
| `add_combo()`          | 下拉选择框         | `QComboBox`    |
| `add_checkbox()`       | 复选框             | `QCheckBox`    |
| `add_spinbox()`        | 整数微调框         | `QSpinBox`     |
| `add_text_input()`     | 单行文本输入       | `QLineEdit`    |
| `add_text_area()`      | 多行文本输入       | `QPlainTextEdit`|
| `add_hint()`           | 内联提示标签 (info/warning/tip) | `QLabel` |
| `add_link()`           | 可点击超链接       | —              |

### 步骤 5：注册 Tab 到主窗口

在 `src/ui/tabs/__init__.py` 中导出：

```python
from .my_feature_tab import MyFeatureTab
```

在 `src/ui/main_window.py` 的 `tab_defs` 列表中添加：

```python
("我的新功能", MyFeatureTab(), execute_my_feature),
```

新增/调整导航分组时，同步更新 `_tab_defs` 与对应 UI 测试。

### 步骤 6：编写测试

在 `tests/` 目录下创建测试文件：

```python
# tests/test_my_feature_executor.py
import pytest
from src.executors.my_feature_executor import execute_my_feature

class TestExecuteMyFeature:
    def test_basic_execution(self):
        pass
```

### 步骤 7：更新文档

- 更新wiki中的开发指南结构目录。
- 更新wiki中的功能说明。
- 更新CHANGELOG.md。
- 更新help_texts.py。

---

## 代码示例

### 使用 PyQt6 控件辅助方法

```python
# 单文件选择器 (支持拖放)
self.input_edit = self.add_file_chooser(
    layout, "输入文件",
    "视频文件 (*.mp4 *.mkv);;所有文件 (*.*)",
    "选择要处理的视频文件",
)

# 多文件选择器 (支持拖放)
self.files_edit = self.add_multi_file_chooser(
    layout, "输入文件",
    "视频文件 (*.mp4 *.mkv);;所有文件 (*.*)",
)

# 目录选择器
self.output_dir = self.add_dir_chooser(
    layout, "输出目录",
)

# 下拉菜单
self.preset_combo = self.add_combo(
    layout, "预设",
    list(MY_PRESETS.keys()), "默认选项",
)

# 复选框
self.enable_cb = self.add_checkbox(
    layout, "启用功能", False,
)

# 整数输入
self.quality_spin = self.add_spinbox(
    layout, "质量值", 0, 51, 18,
)
```

### 内联提示

```python
# 三种样式: "info"(蓝), "warning"(橙), "tip"(绿)
self.add_hint(layout, "这是一条信息提示", "info")
self.add_hint(layout, "⚠ 注意事项", "warning")
self.add_hint(layout, "小技巧: ...", "tip")
```

### 控件联动 (动态 UI)

```python
# 在 Tab 的 __init__ 末尾连接信号
self.preset_combo.currentTextChanged.connect(self._on_preset_changed)
self.mode_combo.currentTextChanged.connect(self._on_mode_changed)

# 初始化时触发一次，设置正确的初始状态
self._on_preset_changed(self.preset_combo.currentText())
self._on_mode_changed(self.mode_combo.currentText())

def _on_preset_changed(self, name):
    """选择非自定义预设时禁用手动参数编辑。"""
    is_custom = "自定义" in name
    self.quality_spin.setEnabled(is_custom)
    self.speed_combo.setEnabled(is_custom)
    if not is_custom:
        preset = MY_PRESETS.get(name)
        if preset:
            self.quality_spin.setValue(preset["quality"])
            self.speed_combo.setCurrentText(preset["speed"])

def _on_mode_changed(self, mode):
    """仅在特定模式下启用关联输入框。"""
    self.custom_edit.setEnabled("自定义" in mode)
    self.output_dir_edit.setEnabled("原地" not in mode)
```

### 轨道自动检测 (ffprobe)

```python
import os
from PyQt6.QtWidgets import QGroupBox, QVBoxLayout, QCheckBox, QLabel
from ...media_probe import probe_detailed, LANGUAGE_NAMES

# 在 Tab 的 __init__ 中:
self._audio_checks = []
self.input_edit.textChanged.connect(self._on_input_changed)

def _on_input_changed(self):
    path = self.input_edit.text().strip()
    if not path or not os.path.isfile(path):
        return
    info = probe_detailed(path)
    if not info or info.errors:
        return
    # 动态创建复选框
    for stream in info.audio_streams:
        label = f"#{stream.index}  {stream.codec_name}"
        cb = QCheckBox(label)
        cb.setChecked(True)
        self._audio_layout.addWidget(cb)
        self._audio_checks.append((cb, stream.index))

# 在 build_args() 中:
checked = [idx for cb, idx in self._audio_checks if cb.isChecked()]
if len(checked) == len(self._audio_checks):
    audio_key, audio_custom = "全部保留", ""
elif not checked:
    audio_key, audio_custom = "不保留音轨", ""
else:
    audio_key = "自定义选择 (填写编号)"
    audio_custom = ",".join(str(i) for i in checked)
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

## 当前进度与后续路线

### 已完成（2.3.0 开发线）

- **数据安全**：图片转换/封装转换的源文件删除门控（仅成功且输出真实存在才删）、输出冲突保护。
- **任务内核**：`TaskResult` 四态（成功/失败/部分完成/已取消）、`ProcessRunner` 协作式取消（停止后无残留进程）、FFmpeg 结构化进度（`-progress pipe:1` + percent/ETA）、8 类用户可读错误分类。
- **能力模型**：FFmpeg 能力探测（编码器/滤镜/硬件加速）、编码器能力与真实硬件码率控制（硬件不再伪装 2-Pass）、容器兼容矩阵与执行前预检。
- **平台抽象**：`PlatformPaths`（便携模式 + 用户目录链式回退）、`PlatformCapabilities`、更新后端拆分（Windows 自更新 / macOS check-only）。
- **工程**：Python 3.12、PR 测试门禁（`.github/workflows/test.yml`）、依赖拆分（`requirements-dev.txt`）、`pyproject.toml`。
- **界面**：分组平铺导航 + 首页/设置页、视频压制页新 IA（输入媒体 → 常用设置 → 输出方案 → 高级设置 → 执行摘要）、任务卡/可折叠日志/错误卡、滚轮与滚动条交互修复。

### 工程约定（改代码前必读）

1. executor 只返回 `TaskResult`（四态可信），FFmpeg 非零退出一律算失败。
2. FFmpeg 调用一律走 `core.run_ffmpeg_streaming`（可取消 + stderr 归集 + 进度分流）。
3. 页面/Tab 内不写 `sys.platform`，平台差异统一用 `platform_capabilities()`。
4. 不向 `resource_dir` 写文件；用户数据走 `PlatformPaths` 的 config/data/cache/log。
5. 下拉框用 `WheelGuardComboBox`、数值框用 `WheelGuardSpinBox`（`base_tab.add_combo/add_spinbox` 已默认）。
6. 新页面注册在 `main_window._tab_defs()`；执行型页面实现 `is_executable()`。
7. 测试一律离屏：`$env:QT_QPA_PLATFORM='offscreen'; python -m pytest -q`。

### 后续路线

- **发版 2.3.0**：更新 CHANGELOG 后打 tag，CI 构建单一标准版并发布。
- **macOS Alpha（需 Apple Silicon 实机或 CI）**：打包 spec 与资源分离、VideoToolbox 预设、AviSynth 兼容模式隐藏、更新 check-only 真机验证。
- **可选增强**：容器矩阵扩展（AVI/MXF/M2TS）、任务日志通道迁移（去掉全局 stdout 重定向）、旧进度组件清理。

---

## 相关文档

- [维护规范](Maintenance-Guide)
- [视频压制功能](Features-Video-Encode)
- [常见问题](FAQ)
- [PyQt6 重构方案](PYQT_REFACTOR.md)
