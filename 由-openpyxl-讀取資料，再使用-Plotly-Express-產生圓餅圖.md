
* EX
```
import openpyxl
import pandas as pd
import plotly.express as px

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

# 指定索引
#df2 = df.set_index('Column1')

# 打印DataFrame
print(df)

fig = px.pie(df, values='Column2', names='Column1', title='Population')

# 存成圖檔
fig.write_image("pie_chart.png")

```
