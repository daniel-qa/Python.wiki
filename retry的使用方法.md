## retry的使用方法

> 如果使用默認值，會重試直到成功


```
import requests
import os,sys
import datetime
import paramiko
from retrying import retry  # 引入retry函式裝飾器

@retry(stop_max_attempt_number=3, wait_fixed=2000)  # 設定重試3次，每次重試間隔2秒(單位:ms)
def check_url(url):
    try:
        response = requests.get(url)
        if response.status_code == 200:
            print(f"The URL '{url}' is valid.")
        else:
            print(f"The URL '{url}' returned a non-OK status code: {response.status_code}")
    except requests.RequestException as e:
        print(f"An error occurred while trying to access the URL '{url}': {e}")
        raise  # 重新拋出異常，讓retry函式裝飾器進行重試


if __name__ == "__main__":
    url_to_check = "https://ies.aclass.com.tw/ies3"
    check_url(url_to_check)

```