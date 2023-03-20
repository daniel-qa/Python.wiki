
### 讀取 Excel 檔，並篩選欄位，另存新檔

* 讀取 / 另存新檔
```
import openpyxl
from openpyxl.styles import Font 
import os


# os.chdir 是 python 切換到電腦指定路徑的方法
os.chdir(r"D:\\")
# 請填寫自己電腦裡Excel檔案的絕對路徑
wb = openpyxl.load_workbook('produceSales.xlsx')
# 請填寫要處理的Excel檔案名稱
sheet = wb.worksheets[0]

# 要更正的品名與其單價
#price_updates_dict = {'Garlic': 1.99}
price_updates_dict = {'Yellow peppers': 3.99}

#使用for loop掃描所有A欄品名，如果比對一致，就進行更正與上色
print("Processing...")
for rowNum in range(2, sheet.max_row, 1):
    produceName = sheet.cell(rowNum, 1).value
    if produceName in price_updates_dict:
        sheet.cell(rowNum, 2).value = price_updates_dict[produceName]
        sheet.cell(rowNum, 2).font = Font(color='FF0000')
# 將結果另存新檔
wb.save('produceSales_update.xlsx')
print("Done!")

```
* 篩選


* [欄列操作](https://github.com/daniel-qa/Python/wiki/%E6%AC%84%E5%88%97%E6%93%8D%E4%BD%9C)

## Python openpyxl 指令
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


***
# Python-openpyxl

https://hackmd.io/@howkii-studio/python_autoporcessing_xl

* Install openpyxl
```
pip install openpyxl
```
在終端機輸入指令pip list，看到openpyxl即表示安裝完成

* 名詞定義
```
在寫程式以前，我們先了解Excel文件在openpyxl的名詞代號

一個Excel文件就是 『workbook』

Excel文件中的分頁表就是 『worksheet』

分頁表中的資料儲存格，每一格稱為『cell（row, col）』，其中row是列，col是行
```
* 使用範例

我們示範第一個Python透過openpyxl Library來操作Excel文件的例子

請先從連結中，下載要處理的範例Excel檔案

[下載連結](https://github.com/asweigart/inventwithpythondotcom/blob/master/static/produceSales.xlsx)

## 範例

* [demo.py](https://github.com/daniel-qa/Python/blob/master/Office%20Application/Excel/demo.py)

