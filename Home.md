

### [VSCode 設定 Python 開發環境](https://github.com/daniel-qa/Python/wiki/VSCode-%E8%A8%AD%E5%AE%9A-Python-%E9%96%8B%E7%99%BC%E7%92%B0%E5%A2%83)

### [鍵盤控制](https://github.com/daniel-qa/Python/wiki/%E9%8D%B5%E7%9B%A4%E6%8E%A7%E5%88%B6)


***

* [安裝python3](https://github.com/daniel-qa/Python/wiki/%E5%AE%89%E8%A3%9Dpython3)

### [測試框架](https://github.com/daniel-qa/Python/wiki/%E6%B8%AC%E8%A9%A6%E6%A1%86%E6%9E%B6)

> - [Debug Log](https://github.com/daniel-qa/Python/wiki/Debug-Log) 

### [網路應用](https://github.com/daniel-qa/Python/wiki/%E7%B6%B2%E8%B7%AF%E6%87%89%E7%94%A8)

### [辦公室應用](https://github.com/daniel-qa/Python/wiki/%E8%BE%A6%E5%85%AC%E5%AE%A4%E6%87%89%E7%94%A8) 

### [基礎應用](https://github.com/daniel-qa/Python/wiki/%E5%9F%BA%E7%A4%8E%E6%87%89%E7%94%A8)

> * [呼叫應用程式](https://github.com/daniel-qa/Python/wiki/%E5%91%BC%E5%8F%AB%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F)
> * [呼叫外部 python 函式](https://github.com/daniel-qa/Python/wiki/%E5%91%BC%E5%8F%AB%E5%A4%96%E9%83%A8-python-%E5%87%BD%E5%BC%8F)

### [檔案處理](https://github.com/daniel-qa/Python/wiki/%E6%AA%94%E6%A1%88%E8%99%95%E7%90%86)

### [應用程式&工具](https://github.com/daniel-qa/Python/wiki/%E6%87%89%E7%94%A8%E7%A8%8B%E5%BC%8F&%E5%B7%A5%E5%85%B7) [#](https://github.com/daniel-qa/Python/tree/master/Tools)

> - 中文字串轉換

* [chinese-converter](https://pypi.org/project/chinese-converter/?fbclid=IwAR1JVromv-hXDIH-3oIAy7YOgM-3iUbAfMESILA5SIeJo2BzCFPi1igD-zg)
```
pip install chinese-converter
```
* Usage
```
import chinese_converter

chinese_converter.to_traditional("simplified chinese text...")
chinese_converter.to_simplified("traditional chinese text...")
```

> p.s python本身对string长度无强制性限制。使用过程中主要需要考虑电脑性能和程序效率。