* pyexcel-開新Excel檔

[new_excel.py](https://github.com/daniel-qa/Python/blob/master/Office%20Application/Excel/new_excel.py)


* 設定只顯示數值
```
wb = openpyxl.load_workbook('test.xlsx', data_only=True)  # 設定 data_only=True 只讀取計算後的數值
```

* 開新工作表

```
from openpyxl import Workbook, load_workbook

# 載入現有的Excel檔案
workbook = load_workbook('原始檔案.xlsx')

# 創建一個新的工作表
new_sheet = workbook.create_sheet(title='新工作表')

# 在新工作表中寫入資料
new_sheet['A1'] = '姓名'
new_sheet['B1'] = '年齡'
new_sheet['A2'] = 'John'
new_sheet['B2'] = 25

# 儲存變更到原始檔案
workbook.save('原始檔案.xlsx')
```