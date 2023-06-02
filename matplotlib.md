https://steam.oxxostudio.tw/category/python/example/matplotlib-pie.html

圓餅圖的內部百分比 
設定 autopct 參數後，會自動計算個別資料在總資料裡所佔的百分比，並顯示計算後的百分比，預設使用「串格式化 %」的方式呈現。

參考：[文字與字串 ( 格式化 )](http://localhost:3003/category/python/basic/format.html)

```
import matplotlib.pyplot as plt
x = [1,2,3,4,5]
plt.pie(x,
        radius=1.5,
        labels=x,
        autopct='%.1f%%')   # %.1f%% 表示顯示小數點一位的浮點數，後方加上百分比符號
plt.show()

```