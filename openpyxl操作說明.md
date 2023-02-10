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

### 讀取剛剛建立的Excel，並修改儲存格A1內容

其實跟上述做法雷同，將使用openpyxl 內 load_workbook 方法，讀取 Excel 檔案

[modify_excel.py](https://github.com/daniel-qa/Python/blob/master/Office%20Application/Excel/modify_excel.py)
```
import openpyxl

# 使用 load_workbook 讀取 test.xlsx
workbook = openpyxl.load_workbook('test.xlsx')

# 取得第一個工作表
sheet = workbook.worksheets[0]

# 設定 sheet 工作表 A2 儲存格內容為 "Test Excel"
sheet['A2'] = 'Test Excel.'

# 儲存檔案
workbook.save('test.xlsx')
```

### 顯示出剛修正後的「test.xlsx」內容的row及column總數，並把內容顯示出來

max_row:可取出row總數

max_column:可取出column總數

[show_cell.py](https://github.com/daniel-qa/Python/blob/master/Office%20Application/Excel/show_cell.py)

```
import openpyxl

# 使用 load_workbook 讀取 test.xlsx
workbook = openpyxl.load_workbook('test.xlsx')

# 取得第一個工作表
sheet = workbook.worksheets[0]

# 顯示 row總數 及 column總數
print('row總數:', sheet.max_row)
print('column總數:', sheet.max_column)

# 顯示 cell 資料
for i in range(1, sheet.max_row+1):
    for j in range(1, sheet.max_column+1):
        print(sheet.cell(row = i, column = j).value)
```

