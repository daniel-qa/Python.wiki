## Debug Log

* 使用 logging 模块进行更丰富的日志记录：

```
import logging

# 配置日志记录
logging.basicConfig(level=logging.DEBUG, filename='app.log', filemode='w')

# 记录不同级别的日志信息
logging.debug("这是一条调试信息")
logging.info("这是一条信息")
logging.warning("这是一条警告信息")
logging.error("这是一条错误信息")
logging.critical("这是一条严重错误信息")
```

* 结合使用调试和日志：

```
import logging

# 配置日志记录
logging.basicConfig(level=logging.INFO, filename='app.log', filemode='w')

x = 10
print("x =", x)  # 输出调试信息

# 记录日志
logging.info("x = %d", x)  # 记录信息
```