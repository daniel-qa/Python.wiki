> 使用 Plotly Express 轻松地进行数据可视化


https://waynestalk.com/python-pie-donut-sunburst-charts/

[Pandas 官方文件](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html)

### 產生圓餅圖，及百分比

* [由 openpyxl 讀取資料，再使用 Plotly Express 產生圓餅圖](https://github.com/daniel-qa/Python/wiki/%E7%94%B1-openpyxl-%E8%AE%80%E5%8F%96%E8%B3%87%E6%96%99%EF%BC%8C%E5%86%8D%E4%BD%BF%E7%94%A8-Plotly-Express-%E7%94%A2%E7%94%9F%E5%9C%93%E9%A4%85%E5%9C%96)


* EX1:
```
import pandas as pd
import plotly.express as px
df = pd.DataFrame([
    ['Czech Republic', 10228744], ['France', 61083916], ['Germany', 82400996],
    ['Greece', 10706290], ['Italy', 58147733], ['Netherlands', 16570613],
    ['Poland', 38518241], ['Portugal', 10642836], ['Romania', 22276056],
    ['Spain', 40448191], ['Turkey', 71158647], ['United Kingdom', 60776238]],
    columns=['country', 'pop'])
fig = px.pie(df, values='pop', names='country', title='Population')

# 存成圖檔
fig.write_image("pie_chart.png")
```
EX2:
```
import plotly.express as px

# 创建示例数据
data = {'Category': ['A', 'B', 'C', 'D'],
        'Value': [30, 20, 40, 10]}

# 创建实心饼图
fig = px.pie(data, values='Value', names='Category')

# 在饼图上显示百分比
fig.update_traces(textposition='inside', textinfo='percent+label')

# 显示图表
#fig.show()

fig.write_image("pie_chart.png")
```

> 如果不想要中間中空，您可以將hole參數設置為0，或者完全刪除hole參數。


