[安裝python3](https://linux.cn/article-14878-1.html)


* 将 python3 链接为 python
```
你可以在你的 .bashrc 文件中创建一个永久别名，像这样：
alias python='python3'
```
对于 Ubuntu 20.04 和更高版本，如果你安装了 python-is-python3 软件包，你有一个软件包可以自动完成所有链接创建。这也是原始错误信息所提示的。
```
sudo apt install python-is-python3
```