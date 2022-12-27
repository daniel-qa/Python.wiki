＃　Welcome to the Python wiki!

## [檔案處理]()

## Application & Tools

### 中文字串轉換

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