# python 虛擬環境

* 安裝套件
```
pip install virtualenv
```

```
python3 -m venv env
env\Scripts\activate
pip3 install -r requirements.txt
```

**python3 -m venv env**：这个命令在当前目录创建一个名为“env”的虚拟环境。**venv** 模块用于创建隔离的 Python 环境。

**env\Scripts\activate**：这个命令**激活虚拟环境**。激活虚拟环境确保接下来的 Python 或 pip 命令使用环境的 Python 解释器和安装的包。

**pip3 install -r requirements.txt**：这个命令**从 requirements.txt 文件中安装依赖项**。requirements.txt 文件通常包含项目所需的所有 Python 包及其版本信息。