# Maintenance Guide / 维护规范

本文档定义小雪工具箱的代码风格、提交规范和测试要求。

## 目录

- [代码风格](#代码风格)
- [命名约定](#命名约定)
- [提交规范](#提交规范)
- [测试要求](#测试要求)
- [版本发布](#版本发布)

---

## 代码风格

### Python 规范

- 遵循 **PEP 8** 代码风格
- 使用 **4 空格缩进**（禁止 Tab）
- 行宽不超过 **120 字符**
- 使用 **UTF-8** 编码

### 文件头

每个 Python 文件应包含：

```python
# -*- coding: utf-8 -*-
"""
模块说明：简要描述模块功能。
"""
```

### 函数注释

使用 Google 风格的 docstring：

```python
def my_function(param1: str, param2: int = 0) -> bool:
    """
    函数说明。
    
    Args:
        param1: 参数1说明
        param2: 参数2说明（可选）
    
    Returns:
        返回值说明
    """
```

### 中文注释

- 代码注释使用**中文**
- 变量名、函数名使用**英文**
- GUI 显示文本使用**中文**

---

## 命名约定

| 类型     | 规范       | 示例                |
| -------- | ---------- | ------------------- |
| 模块文件 | 小写下划线 | `video_executor.py` |
| 类名     | 大驼峰     | `EncodeParams`      |
| 函数名   | 小写下划线 | `execute_encode()`  |
| 常量     | 大写下划线 | `QUALITY_PRESETS`   |
| 私有函数 | 下划线前缀 | `_build_command()`  |

### 执行器命名

- 执行器函数：`execute_<功能名>`
- 执行器文件：`<功能域>_executor.py`

### GUI 命名 (PyQt6)

- Tab 页面类：`<功能名>Tab` (如 `EncodeTab`、`RemuxTab`)
- Tab 页面文件：`<功能名>_tab.py` (位于 `src/ui/tabs/`)
- 基础组件文件：位于 `src/ui/` 目录

---

## 提交规范

### Commit 格式

```
<type>: <简短描述>

[可选的详细描述]
```

### Type 类型

| Type       | 说明                   |
| ---------- | ---------------------- |
| `feat`     | 新功能                 |
| `fix`      | Bug 修复               |
| `docs`     | 文档更新               |
| `style`    | 代码格式（不影响功能） |
| `refactor` | 重构                   |
| `test`     | 测试相关               |
| `chore`    | 构建/工具变动          |

### 示例

```
feat: 添加批量重命名功能

- 支持原地重命名和复制重命名
- 支持递归处理子目录
- 添加文件排序排除规则
```

---

## 测试要求

### 测试文件命名

- 测试文件：`test_<模块名>.py`
- 测试类：`Test<功能名>`
- 测试方法：`test_<场景描述>`

### 测试覆盖

每个新功能应包含以下测试：

1. **正常流程测试** - 测试正常参数的执行
2. **边界情况测试** - 测试边界值和特殊输入
3. **错误处理测试** - 测试错误输入的处理

### 运行测试

```powershell
# 安装测试依赖
pip install -r requirements-dev.txt

# 运行全量测试 (与 CI 一致)
$env:QT_QPA_PLATFORM='offscreen'; python -m pytest -q

# 运行特定测试文件
python -m pytest tests/test_p0_data_safety.py -v

# 运行带覆盖率报告
python -m pytest tests/ --cov=src --cov-report=html
```

CI 门禁：`.github/workflows/test.yml` 在 `main` 的 push / PR 上以 Python 3.12 + 离屏模式运行全量测试；打包 workflow 使用 Python 3.12，并固定 FFmpeg 快照版本 + SHA256 校验。依赖分为 `requirements.txt`（运行时）与 `requirements-dev.txt`（开发/测试），请勿把测试依赖写回运行时依赖。

### 测试示例

```python
class TestMyFeature:
    """我的功能测试"""
    
    @pytest.fixture
    def mock_input_file(self, tmp_path):
        """创建临时输入文件"""
        f = tmp_path / "input.txt"
        f.write_text("test content")
        return str(f)
    
    def test_normal_execution(self, mock_input_file):
        """测试正常执行"""
        # 准备
        args = MockArgs()
        args.input = mock_input_file
        
        # 执行
        result = execute_my_feature(args)
        
        # 验证
        assert result == 0
    
    def test_missing_input(self):
        """测试缺少输入时的错误处理"""
        args = MockArgs()
        args.input = "/nonexistent/path"
        
        result = execute_my_feature(args)
        
        assert result == 1
```

---

## 版本发布

### 版本号规范

采用 **语义化版本** (SemVer)：`主版本.次版本.修订号`

- **主版本**：不兼容的 API 变更
- **次版本**：向下兼容的功能新增
- **修订号**：向下兼容的问题修复

### 版本号管理

版本号定义在 `src/_version.py`，**无需手动修改**：

- **开发时**：自动从 `git describe --tags` 读取最近的 tag
- **CI 构建时**：GitHub Actions 从 tag 名称注入版本号（替换 `__version__` 行）
- **兜底值**：`_FALLBACK = "x.x.x-dev"`，仅在无 git 环境时生效

`src/gui_config.py` 和 `src/ui/main_window.py` 均从 `src/_version.py` 导入版本号。

### 构建变体

自 2.3.0 起仅构建单一标准版（Shield 增强版已停止发布）。依赖文件固定为 `requirements.txt`。

### Release Notes 生成

GitHub Release 说明从 `CHANGELOG.md` 自动提取对应版本的条目。CI 中使用 Python 脚本按 tag 版本号匹配 `## [x.y.z]` 段落，写入 Release body。

### 发布流程

1. 更新 `CHANGELOG.md`
2. 更新 `src/_version.py` 中的 `_FALLBACK` 版本号（可选，仅影响开发环境无 tag 时的显示）
3. 提交代码：`git add . && git commit -m "release: vX.Y.Z"`
4. 创建 Git Tag：`git tag vX.Y.Z`
5. 推送已验证的发布分支与指定Tag（只推送本次发布的标签）。
6. 正式版本由`build.yml`处理；`v*-alpha*`、`v*-beta*`、`v*-rc*`触发`Build Pre-release`。

### 双平台预发布（2.3.0-alpha.4起）

- 同一标签构建Windows x64和macOS arm64，两边执行全量测试、真实媒体测试、冻结包原片预览与启动检查；全部成功后统一创建一个Pre-release。
- 两个平台包分别为`XiaoXueToolbox_v版本_Windows_x64.zip`与`XiaoXueToolbox_v版本_macOS_arm64.zip`，均内置固定来源并校验SHA256的FFmpeg/ffprobe。
- `tools/release_notes.py`只接受准确版本的CHANGELOG条目，并要求两个包齐全；Release正文内嵌两个包的SHA256，供用户及更新器校验。
- 手动dispatch只构建验证并保存artifact；推送`release/v版本号`分支会先验证两个平台，通过后创建对应标签及Pre-release；直接推送预发布标签也可发布。预发布设置`prerelease=true`、`latest=false`，不替换正式版更新通道。
- Mac当前ad-hoc签名，尚未Developer ID公证；macOS 13实机、Intel版、VFR/HDR/4K/长GOP真实样本不能由固定帧率合成烟测替代。

> 更新器说明（2.3.0 起）：更新暂存目录迁移到缓存目录（`PlatformPaths.cache_dir/update`），不再写入安装目录的 `_update`；待应用更新判定与启动恢复以缓存暂存区为准，旧布局残留会在无待应用更新时被清理。macOS 首版为 check-only（仅提示新版本并打开 Release 页面，不下载不替换）。

### CHANGELOG 格式

```markdown
## [1.5.0] - 2026-01-15

### Added
- 新增批量重命名功能

### Changed
- 优化视频压制参数界面

### Fixed
- 修复 QC 报告中文显示问题
```

---

## 代码审查清单

提交 PR 前请检查：

- [ ] 代码符合 PEP 8 规范
- [ ] 新功能已添加测试
- [ ] 所有测试通过
- [ ] 更新了相关文档
- [ ] Commit 消息格式正确
- [ ] 无敏感信息泄露

---

## 相关文档

- [开发指南](Development-Guide)
- [常见问题](FAQ)
