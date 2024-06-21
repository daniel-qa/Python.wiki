
## 在 Windows 環境下呼叫外部 python 函式

呼叫 module.py 的 my_function

```
from module1 import my_function

result = my_function()
print(result)
```

* module2.py
```
import sys
import os

# 获取当前脚本的目录
current_dir = print(os.getcwd())

# 构建相对路径来引入文件
target_dir = os.path.abspath(os.path.join(current_dir, '..', 'folder1'))
sys.path.append(target_dir)

from module1 import my_function

result = my_function()
print(result)
```
p.s 只是暫時加入sys.path 目錄

* 目錄結構
```
project_folder/
    folder1/
        module1.py
    folder2/
        module2.py

```

* module1.py
```
def my_function():
    return "Hello from module1!"
```
