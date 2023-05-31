https://stackoverflow.com/questions/70122764/how-search-data-in-excel-with-openpyxl

* Row,Column 操作

```
import openpyxl
wb = openpyxl.open('./test-2.xlsx')
ws = wb.active

# row 4
for row in range (4, 5):
    # column B ~ column F
    for column in range (2, 7):
        cell = ws.cell(row, column)
        if cell.value == "Pavel":
          print(ws.cell(row=cell.row, column=column).value)
```

* 計算總合

```
# Sum

index = sheet.max_row -1
indexs = "G"+ str( index)

# 於G415的位置填入加總後的費用
#sheet["G415"]= "=SUM(G2:G414)"
formula = "=SUM(G2:"+ indexs + ")"

print(formula)
#sheet["G426"]= formula
sheet[indexs]= formula
```

* 抓取不同分頁的 Cell 值在本頁 cell
```
# 打开Excel文件
workbook = openpyxl.load_workbook('your_file.xlsx')

# 获取原有工作表和新建工作表的对象
sheet1 = workbook['Sheet1']
sheet2 = workbook.create_sheet('Sheet2')

# 指定原有工作表的单元格和新建工作表的位置变量
source_cell = 'A1'
destination_cell = 'B2'

# 获取原有工作表指定单元格的值
cell_value = sheet1[source_cell].value

# 在新建工作表的指定位置单元格中写入原有工作表的值
sheet2[destination_cell].value = cell_value

# 保存修改后的Excel文件
workbook.save('your_file.xlsx')
```