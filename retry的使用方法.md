```
retry 只是在出現錯誤時，幫你重試幾次，
如果重試失敗，最後還是會把異常拋出，
必須寫 Try except 去處理所拋出的異常
```

## retry的使用方法

> 如果使用默認值，會重試直到成功

* Redis 服務檢查 ( 有 Retry )

```
import os,sys
import redis
import datetime,time
import paramiko
from retrying import retry  # 引入retry函式裝飾器

# 設置 Redis 連接資訊
redis_host = '192.168.1.217'
redis_port = 6379

@retry(stop_max_attempt_number=3, wait_fixed=2000)  # 設定重試3次，每次重試間隔30秒(單位:ms)
def check_redis_service(host, port):

	try:
		redis_client = redis.StrictRedis(host, port)
		redis_client.ping()
		print(f"Successfully connected to Redis '{redis_host}:{redis_port}'")
		return True
	except redis.ConnectionError as e:	
		
		#print(f"An error occurred while trying to connect to Redis '{redis_host}:{redis_port}': {e}")
		print(f"Redis Connect Fail '{redis_host}:{redis_port}': {e}")
		#raise  # 重新拋出異常，讓 retry 函式裝飾器進行重試
		raise BaseException(f"Redis Connect Fail '{redis_host}:{redis_port}': {e}")
	except BaseException as be:
		print(f"BaseException occurred: {be}")
		#raise  # 重新拋出異常，讓 retry 函式裝飾器進行重試
		raise BaseException(f"Redis Connect Fail '{redis_host}:{redis_port}': {e}")

if __name__ == "__main__":

	try:
		check_redis_service(redis_host, redis_port)		
	except BaseException as e:
		print(str(e))

```


* 偵測網頁服務，並可設定重試次數，和發送錯誤通知
```
import requests
import os, sys
import datetime
import paramiko
from dingtalkchatbot.chatbot import DingtalkChatbot
from retrying import retry

def DingMsg(msg, flag=False):
    #WebHook地址
    webhook = 'https://oapi.dingtalk.com/robot/send?access_token=xxx'  # test
    #webhook = 'https://oapi.dingtalk.com/robot/send?access_token=xxx'    # Official

    # 初始化机器人小丁
    xiaoding = DingtalkChatbot(webhook)

    #Text消息@所有人
    if flag:
        xiaoding.send_text(msg, is_at_all=True)
    else:
        xiaoding.send_text(msg, is_at_all=False)

@retry(stop_max_attempt_number=3, wait_fixed=2000)  # 設定重試3次，每次重試間隔2秒(單位:ms)
def check_url(url):
    try:
        response = requests.get(url)
        if response.status_code == 200:
            print(f"The URL '{url}' is valid.")
            return True  # 成功訪問，回傳 True
        else:
            print(f"The URL '{url}' returned a non-OK status code: {response.status_code}")
            raise BaseException(f"The URL '{url}' returned a non-OK status code: {response.status_code}")
    except requests.RequestException as e:
        print(f"An error occurred while trying to access the URL '{url}': {e}")
        raise  # 重新拋出異常，讓 retry 函式裝飾器進行重試
    except BaseException as be:
        print(f"BaseException occurred: {be}")
        raise  # 重新拋出異常，讓 retry 函式裝飾器進行重試

if __name__ == "__main__":

	url_to_check = "https://www.google.com.tw"

	try:
		success = check_url(url_to_check)		
	except BaseException as e:
		print(str(e))
		DingMsg(str(e))

```

* [retry.py](https://github.com/daniel-qa/Python/blob/master/Tools/Retry/retry.py)

* [https://pypi.org/project/retry/](https://pypi.org/project/retry/)