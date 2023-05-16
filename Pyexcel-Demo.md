```
import openpyxl

"""
2023.04.18
"""

# 使用 load_workbook 讀取 test.xlsx
#workbook = openpyxl.load_workbook('網奕Habook_Azure使用費_2022年12月.xlsx')

excel_file= '網奕Habook_Azure使用費_2023年03月.xlsx'

workbook = openpyxl.load_workbook(excel_file)

# 取得第二個工作表
sheet = workbook.worksheets[1]


# 刪除指定欄位
if(True):
	sheet.delete_cols(1,6) 

	sheet.delete_cols(2)

	sheet.delete_cols(3)

	sheet.delete_cols(4,3)

# 顯示 cell 資料

if(False):
	# 顯示 row總數 及 column總數
	print('row總數:', sheet.max_row)
	print('column總數:', sheet.max_column)

	for i in range(1, sheet.max_row+1):
		for j in range(1, sheet.max_column+1):
			print(sheet.cell(row = i, column = j).value)
# Sum
if(True)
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

		
		
# 將結果另存新檔
#workbook.save('網奕Habook_Azure使用費_2022年12月_Update.xlsx')
workbook.save('Update_' + excel_file)
print("Done!")		

```


* 搜尋指定字串位置

* 對特定欄位下 excel 指令