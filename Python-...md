# **[About Python](https://www.baidu.com)**
## _[About Python](https://www.baidu.com)_
### [About Python](https://www.baidu.com)
* [About Python](https://www.baidu.com)
* [About Python](https://www.baidu.com)
1. [About Python](https://www.baidu.com)

***

``下载豆瓣惊悚类电影60部的电影海报，以电影的名字作为图片名。

import re
import os
import json
import requests

TargetUrl = 'https://m.douban.com/rexxar/api/v2/movie/recommend'

res = requests.get(TargetUrl,
                   params={
                       "refresh": 0,
                       "start": 0,
                       "count": 60,
                       # "selected_categories": "{%7B%22%E7%B1%BB%E5%9E%8B%22:%22%E6%83%8A%E6%82%9A%22%7D}",
                       "uncollect": "false",
                       "tags": "惊悚",
                       "sort": "T"
                   },
                   headers={
                       # "Host": "<calculated when request is sent>",
                       "User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/116.0.0.0 Safari/537.36 Edg/116.0.1938.62",
                       "Referer": "https://movie.douban.com/explore",
                       "cookie": "bid=3jBYwXN0Npw"
                            }
                   )

data = json.loads(res.text)
img_url = data["items"]

for Key_Value in img_url:
    if "pic" in Key_Value:
        img_url = Key_Value["pic"].get("large", "未找到大图链接")
        img_name = Key_Value["title"]
        print(img_url)
        # img = requests.get(img_url)
        # with open(f"C:/Users/Admin/pythonProject1/pic/{img_name}.jpg", "wb") as f:
        #     f.write(img.content)

`