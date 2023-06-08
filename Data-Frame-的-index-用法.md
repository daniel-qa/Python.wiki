* Data Frame 的 index 用法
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

