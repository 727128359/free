# poe-ultimatum-farmer

一个面向《流放之路》(Path of Exile) "Ultimatum" 赛季的自动化辅助框架，旨在帮助玩家完成重复性的地图开荒、掉落识别与战利品管理工作。本项目当前处于基础结构搭建阶段，提供统一的配置模板、工具脚本框架以及环境准备指南，方便后续快速扩展实际功能。

## 功能目标

- **画面识别与交互**：基于 OpenCV、PyAutoGUI 与 Pillow 获取屏幕截图、识别地图元素，并按照设定的热键执行点击、拖拽等操作。
- **文字识别**：利用 Tesseract OCR 与中文语言包识别战利品词缀、赛季交互内容，辅助自动判断是否需要拾取或筛选。
- **配置驱动的逻辑**：以 JSON 配置文件定义战利品颜色、位置坐标、词缀规则与热键映射，实现无需改动代码即可调整策略。
- **可扩展的核心模块**：预留 `core/`、`tools/`、`utils/` 等目录，用于后续实现 Ultimatum 事件流程控制、掉落过滤、数据分析与调试工具。
- **测试与日志**：提供 `tests/` 与 `logs/` 目录，方便为关键逻辑编写自动化测试与收集运行日志。

## 目录结构

```
poe-ultimatum-farmer/
├── config/          # JSON 配置模板与未来的自定义设置
├── core/            # 核心业务逻辑模块（待实现）
├── tools/           # 辅助脚本与命令行工具入口
├── utils/           # 通用工具函数与封装
├── tests/           # 自动化测试用例
├── data/            # 运行时产生或需要加载的数据文件
├── logs/            # 日志输出目录（默认被 .gitignore 忽略）
├── README.md        # 项目说明文档
├── requirements.txt # Python 依赖列表
└── setup_guide.md   # 环境配置与安装指南
```

## 安装步骤

1. **准备 Python 环境**
   - 建议使用 Python 3.11，与项目脚本兼容性最佳。
   - Windows 11 用户请参考 [setup_guide.md](./setup_guide.md) 进行环境搭建与 Tesseract OCR 中文语言包安装。

2. **创建虚拟环境（可选但强烈推荐）**
   ```bash
   python -m venv .venv
   .venv\\Scripts\\activate  # Windows PowerShell
   # 或 source .venv/bin/activate  # Linux / macOS
   ```

3. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

4. **配置项目**
   - 复制 `config/` 目录下的 JSON 模板，根据自身需求填写。
   - 常用配置包括分辨率、拾取策略、词缀过滤以及热键设置。

5. **开始开发或调试**
   - 在 `core/` 中实现地图循环、Ultimatum 事件处理等核心逻辑。
   - 使用 `tools/` 编写辅助脚本，如窗口定位、颜色校准或调试面板。
   - 通过 `tests/` 编写单元测试，确保逻辑改动安全可靠。

## 配置文件说明

- `settings.json`：全局参数，例如分辨率、截图间隔、OCR 置信度阈值等。
- `positions.json`：鼠标或窗口的关键位置坐标，包含地图设备、NPC、储物箱等位置。
- `loot_colors.json`：在识别屏幕元素时使用的颜色范围或标记颜色，用于区分战利品类型。
- `affix_rules.json`：词缀过滤规则，定义关键字、优先级及处理策略。
- `hotkeys.json`：键鼠操作与功能映射，统一管理启动、暂停、拾取等快捷键。

## 下一步计划

- 实现核心的 Ultimatum 事件循环控制逻辑。
- 集成战利品识别与自动拾取的基础流程。
- 构建日志分析与数据可视化工具，评估运行效率。

欢迎贡献新的策略、识别算法或流程优化建议，让 Ultimatum 的刷图体验更加轻松自动化。
