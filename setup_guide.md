# Windows 11 + Python 3.11 环境配置指南

本指南帮助你在 Windows 11 上搭建运行 `poe-ultimatum-farmer` 所需的基础环境，包括 Python 3.11、必备系统依赖以及 Tesseract-OCR 中文语言包的安装步骤。

## 一、准备工作

1. **启用管理员权限**：某些安装步骤需要管理员权限，建议使用管理员 PowerShell 或 CMD。
2. **更新系统**：通过 Windows Update 保持系统处于最新状态，确保 Visual C++ 运行时与显卡驱动已更新。
3. **安装显卡驱动**：若计划使用 GPU 加速图像处理，请提前安装最新版 NVIDIA/AMD 驱动。

## 二、安装 Python 3.11

1. 访问 [Python 官方下载页面](https://www.python.org/downloads/windows/)，下载 `Python 3.11.x` 的 Windows 安装包 (64-bit)。
2. 运行安装程序，在第一页勾选 **"Add Python 3.11 to PATH"**，然后选择 **Customize installation**。
3. 保持默认选项继续，确保勾选 "pip"、"tcl/tk" 与 "Python test suite"（可选）。
4. 在 "Advanced Options" 页面勾选：
   - "Install for all users"（需要管理员权限）
   - "Precompile standard library"
5. 等待安装完成，在 PowerShell 执行：
   ```powershell
   python --version
   pip --version
   ```
   若成功显示 3.11.x 版本，说明 Python 安装完成。

## 三、创建虚拟环境

1. 在项目根目录打开 PowerShell。
2. 执行以下命令创建并激活虚拟环境：
   ```powershell
   python -m venv .venv
   .venv\Scripts\Activate.ps1
   ```
3. 激活后，命令行左侧会出现 `(.venv)` 提示。

## 四、安装项目依赖

1. 更新 pip：
   ```powershell
   python -m pip install --upgrade pip
   ```
2. 安装 `requirements.txt` 中列出的依赖：
   ```powershell
   pip install -r requirements.txt
   ```
3. 如遇到权限问题，可使用管理员 PowerShell 或添加 `--user` 参数（避免在虚拟环境中使用）。

## 五、安装 Tesseract-OCR

1. 前往 [UB Mannheim 镜像站](https://github.com/UB-Mannheim/tesseract/wiki) 下载最新的 Windows 安装程序（推荐，因为包含较新的语言包）。
2. 运行安装程序时：
   - 勾选 "Add tesseract.exe to the system path"。
   - 选择需要的额外语言包，可暂时保留默认。
3. 安装完成后，验证：
   ```powershell
   tesseract --version
   ```
   若显示版本信息即代表安装成功。

## 六、安装 Tesseract 中文语言包

1. 下载中文简体语言包（`chi_sim.traineddata`）与繁体语言包（`chi_tra.traineddata`，可选）：
   - [chi_sim.traineddata](https://github.com/tesseract-ocr/tessdata/raw/main/chi_sim.traineddata)
   - [chi_tra.traineddata](https://github.com/tesseract-ocr/tessdata/raw/main/chi_tra.traineddata)
2. 将下载的 `.traineddata` 文件复制到 Tesseract 的 `tessdata` 目录，默认路径为：
   ```
   C:\Program Files\Tesseract-OCR\tessdata
   ```
3. 通过以下命令验证是否识别中文语言包：
   ```powershell
   tesseract --list-langs
   ```
   输出中应包含 `chi_sim`（以及 `chi_tra` 如果已安装）。

## 七、配置环境变量（如需手动设置）

如果安装过程中未自动添加到系统 PATH，可手动配置：

1. 在「系统属性」→「高级」→「环境变量」，找到系统变量 `Path` 并点击编辑。
2. 添加以下路径：
   - `C:\Program Files\Python311\`
   - `C:\Program Files\Python311\Scripts\`
   - `C:\Program Files\Tesseract-OCR\`

## 八、验证依赖加载

1. 在虚拟环境内执行：
   ```powershell
   python
   >>> import cv2, numpy, PIL, pyautogui, pytesseract
   >>> pytesseract.get_languages(config="")
   ```
2. 若未报错且 `get_languages` 返回包含 `chi_sim`，说明依赖安装成功。

## 九、常见问题排查

| 问题 | 可能原因 | 解决方案 |
| ---- | -------- | -------- |
| `pip install` 超时 | 国内网络访问 PyPI 缓慢 | 配置清华源：`pip config set global.index-url https://pypi.tuna.tsinghua.edu.cn/simple` |
| `tesseract` 命令不可用 | PATH 未配置 | 手动添加 Tesseract 安装目录到 PATH |
| OCR 识别乱码 | 未安装中文语言包 或 截图质量差 | 确认 `chi_sim.traineddata` 已部署；调整截图分辨率与 OCR 前处理 |
| PyAutoGUI 报错缺少依赖 | 未安装 Pillow 或权限不足 | 重新安装 Pillow，并使用管理员权限运行脚本 |

环境准备完成后，即可根据 `README.md` 中的指引，复制配置模板并开始实现自动化逻辑。
