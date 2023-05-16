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

#print(indexs)

print(type(indexs)) 
# 於G415的位置填入加總後的費用
#sheet["G415"]= "=SUM(G2:G414)"
formula = "=SUM(G2:"+ indexs + ")"

print(formula)
#id = str(sheet.max_row)
#sheet["G426"]= formula
sheet[indexs]= formula
```