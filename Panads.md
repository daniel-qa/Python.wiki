
[Pandas常用的數據結構](https://github.com/daniel-qa/Python/wiki/Panads---%E5%B8%B8%E7%94%A8%E6%95%B8%E6%93%9A%E7%B5%90%E6%A7%8B)

* [Data Frame 的 index 用法](https://github.com/daniel-qa/Python/wiki/Data-Frame-%E7%9A%84-index-%E7%94%A8%E6%B3%95)
> 由 openpyxl 讀取資料，並轉化為 Data Frame 

```
import openpyxl
import pandas as pd

# 读取Excel文件
workbook = openpyxl.load_workbook('your_file.xlsx',data_only=True)
sheet = workbook['Sheet1']

# 选择数据范围（假设数据在A2:B6）
data = sheet['A2:B6']

# 读取数据并存储到一个列表中
rows = []
for row in data:
    values = []
    for cell in row:
        values.append(cell.value)
    rows.append(values)

# 将数据转换为pandas的DataFrame
df = pd.DataFrame(rows, columns=['Column1', 'Column2'])

# 打印DataFrame
print(df)

```
> 輸出為
```
  Column1  Column2
0       A       10
1       B       11
2       C       12
3       D       13
4       E       14
```

> 原始數據

<html>
<body>

  |  
-- | --
A | 10
B | 11
C | 12
D | 13
E | 14
F | 15
G | 16
H | 17
I | 18


</body>
</html>

*P.S* Data Frame 會有自已的 Index，去指定位置


