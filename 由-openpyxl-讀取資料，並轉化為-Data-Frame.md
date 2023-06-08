> 由 openpyxl 讀取資料，並轉化為 Data Frame 
> data_only=True, 才會取得計算公式的值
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