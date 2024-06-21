## 在同一層目錄

> 檔名.函式()

* string_finder.py
```
def find_string_main(input_file, output_file):
    content = read_file(input_file)
    quoted_strings = find_single_quoted_strings(content)
    string_counts = Counter(quoted_strings)
    repeated_strings = [
        string for string, count in string_counts.items()
        if count == 2 and not are_traditional_and_simplified_same(string)
    ]
    write_output(repeated_strings, output_file)
```

```
import string_finder

def main():
    input_file = "IES5 找到中文字串.txt"
    output_file = "output.txt"
    
    # 調用 find_string_main 函數
    string_finder.find_string_main(input_file, output_file)

if __name__ == "__main__":
    main()

```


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
