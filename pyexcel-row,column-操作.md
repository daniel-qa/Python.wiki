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