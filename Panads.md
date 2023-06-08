
[Pandas常用的數據結構](https://github.com/daniel-qa/Python/wiki/Panads---%E5%B8%B8%E7%94%A8%E6%95%B8%E6%93%9A%E7%B5%90%E6%A7%8B)

* EX
> Data Frame 的 index 用法
```
import pandas as pd

# 创建示例DataFrame
data = {'Name': ['Alice', 'Bob', 'Charlie', 'Dave'],
        'Age': [25, 30, 35, 40],
        'City': ['New York', 'London', 'Paris', 'Tokyo']}
df = pd.DataFrame(data)
df = df.set_index('Name')  # 将 'Name' 列设置为索引

# 打印DataFrame
print(df)
```
> 輸出
```
         Age      City
Name                  
Alice     25  New York
Bob       30    London
Charlie   35     Paris
Dave      40     Tokyo
```

> 使用索引选择特定的行
```
print(df.loc['Bob'])
```
> 輸出
```
Age         30
City    London
Name: Bob, dtype: object
```

> 只取得特定欄位置 ( city)
```
# 获取 'Bob' 的城市信息
bob_city = df.loc['Bob', 'City']
print(bob_city)
```
>　輸出
```
London
```


* EX: 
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


