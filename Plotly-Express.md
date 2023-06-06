> 使用 Plotly Express 轻松地进行数据可视化


https://waynestalk.com/python-pie-donut-sunburst-charts/

[Pandas 官方文件](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html)

* 產生圓餅圖，及百分比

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
