## openpyxl操作說明


### 新建一份Excel，並新增資料內容

* 使用openpyxl 內 Workbook 方法建立一個新的工作簿
```
sheet = workbook.worksheets[0]
```
* 取得第一個工作表
```
sheet = workbook.worksheets[0]
```
* 設定 sheet 工作表 A1 儲存格內容為 "Hello Python, Hello Excel."
```
sheet['A1'] = 'Hello Python, Hello Excel.'
```
* 儲存檔案
```
workbook.save('test.xlsx')
```

* 完整代碼

[new_excel.py](https://github.com/daniel-qa/Python/blob/master/Office%20Application/Excel/new_excel.py)

```
import openpyxl

# 利用 Workbook 建立一個新的工作簿
workbook = openpyxl.Workbook()

# 取得第一個工作表
sheet = workbook.worksheets[0]

# 設定 sheet 工作表 A1 儲存格內容為 "Hello Python, Hello Excel."
sheet['A1'] = 'Hello Python, Hello Excel.'

# 儲存檔案
workbook.save('test.xlsx')
```