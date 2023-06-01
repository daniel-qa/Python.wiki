* [開新Excel檔](https://github.com/daniel-qa/Python/wiki/pyexcel-%E9%96%8B%E6%96%B0Excel%E6%AA%94)

* [ Row,Column 操作](https://github.com/daniel-qa/Python/wiki/pyexcel-row,column-%E6%93%8D%E4%BD%9C)

* [pyexcel demo](https://github.com/daniel-qa/Python/wiki/Pyexcel-Demo)

* [pyexcel demo2](https://github.com/daniel-qa/Python/wiki/Pyexcel-Demo2)

* [pyexcel demo3](https://github.com/daniel-qa/Python/wiki/Pyexcel-Demo3)

* [Python openpyxl 指令](https://github.com/daniel-qa/Python/wiki/Python-openpyxl-%E6%8C%87%E4%BB%A4)

* [圓餅圖](https://github.com/daniel-qa/Python/wiki/%E5%9C%93%E9%A4%85%E5%9C%96)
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

