> 使用 Plotly Express 轻松地进行数据可视化


https://waynestalk.com/python-pie-donut-sunburst-charts/

[Pandas 官方文件](https://pandas.pydata.org/docs/reference/api/pandas.read_excel.html)

* 產生圓餅圖，及百分比

```
import plotly.express as px
import pandas as pd

data = pd.DataFrame({'category': ['A', 'B', 'C'], 'value': [30, 40, 30]})

fig = px.pie(data, values='value', names='category', labels='category', hover_data=['value'], hole=0.4)
fig.update_traces(textposition='inside', texttemplate='%{percent:.1%f}')
fig.show()
# 存成圖檔
fig.write_image("pie_chart.png")
```

> 如果不想要中間中空，您可以將hole參數設置為0，或者完全刪除hole參數。
