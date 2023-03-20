https://openpyxl.readthedocs.io/en/stable/

## Python openpyxl 指令

* Sheet 由 0 開始計數

### 删除行，列  
```
# 刪除指定欄位
if(True):
	sheet.delete_cols(1,6) 

	sheet.delete_cols(2)

	sheet.delete_cols(3)

	sheet.delete_cols(4,3)
```
```
sheet.delete_cols(1)  # 刪除第一欄
ws.delete_cols(6, 3) # 从第六行（F列）开始，删除3行即（F:H）
ws.delete_rows(3) # 删除第三列
```

### SUM
加總欄位，並填入總和
```
import openpyxl
import os

dir_path = os.path.dirname(os.path.realpath(__file__))

filename = "九月份工時表.xlsx"

# 開啟檔案        
workbook = openpyxl.load_workbook(filename)

# 指定Sheet1頁籤
sheet = workbook["Sheet1"]

# 於C10的位置填入總工時文字
sheet["C10"]= "總工時: "

# 於D10的位置填入加總後的工時
sheet["D10"]= "=SUM(C2:AF6)"

# 儲存檔案
workbook.save(filename)
```
