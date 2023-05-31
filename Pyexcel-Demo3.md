```
import openpyxl
from openpyxl.styles import PatternFill
from openpyxl.styles.colors import Color

"""
2023.05.31
"""

excel_file = '使用費.xlsx'

workbook = openpyxl.load_workbook(excel_file, data_only=True)

sheet = workbook.worksheets[1]

# New Sheet
new_sheet = workbook.create_sheet(title='資源群組')

new_sheet['B1'] = 'CORESERVICERESOURCEGROUP'
new_sheet['B3'] = 'TEAMModelOS'
new_sheet['B5'] = 'IESResourceGroup'

# Set Color
fill_color = PatternFill(start_color='b7dee8', end_color='b7dee8', fill_type='solid')

cell = new_sheet['B1']
cell.fill = fill_color

cell = new_sheet['B3']
cell.fill = fill_color

cell = new_sheet['B5']
cell.fill = fill_color


# Calculate Sum 

if True:

    print('row總數:', sheet.max_row)
    print('column總數:', sheet.max_column)

	index = sheet.max_row - 1
	indexs = "R" + str(index)
	index2s = "K" + str(index)

	formula = 'SUMIFS(明細!R2:' + indexs + ', 明細!K2:' + index2s + ', "=CORESERVICERESOURCEGROUP")'
	new_sheet['C1'].value = "=" + formula

	formula2 = 'SUMIFS(明細!R2:' + indexs + ', 明細!K2:' + index2s + ', "=IESResourceGroup")'
	new_sheet['C5'].value = "=" + formula2

	formula3 = '明細!R'+ str(sheet.max_row)
	new_sheet['C3'].value = "=" + formula3

	new_sheet['C3'].value = "=" + formula3 + ' - ' + formula + ' - ' + formula2

	# Save as New File
	workbook.save('Update2_' + excel_file)
	workbook.close()
	print("Done!")
```
