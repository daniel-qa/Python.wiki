### [安裝python3](https://linux.cn/article-14878-1.html)

* 将 python3 链接为 python
```
你可以在你的 .bashrc 文件中创建一个永久别名，像这样：
alias python='python3'
```
对于 Ubuntu 20.04 和更高版本，如果你安装了 python-is-python3 软件包，你有一个软件包可以自动完成所有链接创建。这也是原始错误信息所提示的。
```
sudo apt install python-is-python3
```
## [辦公室應用](https://github.com/daniel-qa/Python/wiki/%E8%BE%A6%E5%85%AC%E5%AE%A4%E6%87%89%E7%94%A8) 

## [基礎應用](https://github.com/daniel-qa/Python/wiki/%E5%9F%BA%E7%A4%8E%E6%87%89%E7%94%A8)

## [檔案處理](https://github.com/daniel-qa/Python/wiki/%E6%AA%94%E6%A1%88%E8%99%95%E7%90%86)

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