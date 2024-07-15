# 用 Request 登入

* 使用 Python 發送 POST 請求模擬登入步驟
```
import requests

# 定義登入的 URL 和 payload 資料

url = 'https://guest.net/login'
payload = {
    "product_id": "xxxx-aaaa-bbbb",
    "id": "ironman",
    "pwd": "iamiroman",
}

try:
    # 發送 POST 請求並取得回應
    response = requests.post(url, json=payload)

    # 檢查回應狀態碼
    if response.status_code == 200:
        print("登入成功！")
        # 如果需要取得登入後的 token 或其他資料，可以在這裡處理 response 內容
        # 例如，如果回應是 JSON 格式，可以使用 response.json() 來處理
        # token = response.json().get('access_token')
    else:
        print(f"登入失敗，狀態碼: {response.status_code}")

except requests.exceptions.RequestException as e:
    print(f"發生錯誤: {e}")

```

* 檢查簡體字