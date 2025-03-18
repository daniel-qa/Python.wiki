# VSCode 設定 Python 開發環境

在 VS Code 中使用 Python 进行 Debug 并下断点，可以按照以下步骤进行：

## 1. 安装必要的扩展

在 VS Code 的扩展（Extensions）市场中，搜索 Python 并安装官方的 Python 扩展（由 Microsoft 提供）。

## 2. 配置 Debug 环境

* **打开你的 Python 项目或脚本文件（.py）**。

* 确保你的 VS Code **选择了正确的 Python 解释器**：

  * 按 Ctrl + Shift + P（macOS: Cmd + Shift + P）**打开命令面板**。

  * 输入 **Python: Select Interpreter**，然后选择你的 Python 版本（建议使用虚拟环境，如 venv 或 conda）。

* **在 VS Code 左侧 运行和调试（Run and Debug）面板中，点击 创建 launch.json 文件**，然后选择 Python，VS Code 会自动生成调试配置文件。

## 3. 设置断点

在 Python 代码中，点击代码行号左侧的 灰色圆点，它会变成红色圆点，表示已成功设置断点。

## 4. 启动调试

按 F5 或点击 运行和调试（Run and Debug）按钮，选择 Python File，代码会运行到断点处并暂停。

使用 调试控制面板（Debug Console）查看变量、执行单步调试（F10/F11）等。

## 5. 终止调试

在 调试工具栏 中点击 停止 按钮，或者按 Shift + F5 终止调试。