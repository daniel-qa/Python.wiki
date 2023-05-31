```
import openpyxl
from openpyxl.styles import PatternFill
from openpyxl.styles.colors import Color

"""
2023.05.16
"""

# 使用 load_workbook 讀取 test.xlsx
excel_file= '2023年04月.xlsx'

workbook = openpyxl.load_workbook(excel_file,data_only=True)
# wb = openpyxl.load_workbook('test.xlsx', data_only=True)  # 設定 data_only=True 只讀取計算後的數值

# 取得第二個工作表
sheet = workbook.worksheets[1]

# 創建一個新的工作表
new_sheet = workbook.create_sheet(title='資源群組')

# 在新工作表中寫入資料
new_sheet['B1'] = 'CORESERVICERESOURCEGROUP'
new_sheet['B3'] = 'TEAMModelOS'
new_sheet['B5'] = 'IESResourceGroup'


# 設定背景顏色為紅色
cell=new_sheet['B1']
cell.fill = PatternFill(start_color='FF0000', end_color='FF0000', fill_type='solid')

# 設定背景顏色為淡藍色
cell = new_sheet['B3']
cell.fill = PatternFill(start_color='b7dee8', end_color='b7dee8', fill_type='solid')

#cell = new_sheet['B5']
#cell.fill = fill


# 顯示 cell 資料

if(True):
	# 顯示 row總數 及 column總數
	print('row總數:', sheet.max_row)
	print('column總數:', sheet.max_column)

#	for i in range(1, sheet.max_row+1):
#		for j in range(1, sheet.max_column+1):
#			print(sheet.cell(row = i, column = j).value)
			
# Sum
if(True):
	index = sheet.max_row -1
	indexs = "R"+ str( index)
	index2s = "K"+ str( index)
	
	# 計算資源群組
	formula = '=SUMIFS(明細!R2:' + indexs + ', 明細!K2:' + index2s + ', "=CORESERVICERESOURCEGROUP")'	
	print(formula)		
	#new_sheet['C1'].value= formula.upper()
	new_sheet['C1']= formula	
		
# 將結果另存新檔
#workbook.save('網奕Habook_Azure使用費_2022年12月_Update.xlsx')
workbook.save('Update2_' + excel_file)
print("Done!")
```

***
p.s 要特別注意，如果如果使用 . 的方式，會造成英文變小寫，且公式無法計算

```
	#formula = '=SUMIFS($明細.R2:'+ indexs +  ',$明細.K2:' + index2s +',"=CORESERVICERESOURCEGROUP")'
	# 計算資源群組
	formula = '=SUMIFS(明細!R2:' + indexs + ', 明細!K2:' + index2s + ', "=CORESERVICERESOURCEGROUP")'	
```
