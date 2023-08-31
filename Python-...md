# **[About Python](https://github.com/Alexandra-Jo/root/wiki/Python-..)**
## _[About Python](https://github.com/Alexandra-Jo/root/wiki/Python-..)_
### [About Python](https://github.com/Alexandra-Jo/root/wiki/Python-..)
* [About Python](https://github.com/Alexandra-Jo/root/wiki/Python-..)
1. 下载豆瓣惊悚类电影60部的电影海报，以电影的名字作为图片名
 
***

`import json`  
`import requests`  

`TargetUrl = 'https://m.douban.com/rexxar/api/v2/movie/recommend'`  

`res = requests.get(TargetUrl,`  
`                   params={`  
`                       "refresh": 0,`  
`                       "start": 0,`  
`                       "count": 60,`  
`                       "uncollect": "false",`  
`                       "tags": "惊悚",`  
`                       "sort": "T"`  
`                   },`  
`                   headers={`  
`                       "User-Agent": "",`  
`                       "Referer": "https://movie.douban.com/explore",`  
`                       "cookie": ""`  
`                            }`  
`                   )`  

`data = json.loads(res.text)`  
`img_url = data["items"]`  

`for Key_Value in img_url:`  
`    if "pic" in Key_Value:`  
`        img_url = Key_Value["pic"].get("large", "未找到大图链接")`  
`        img_name = Key_Value["title"]`  
`        print(img_url)`  
`        img = requests.get(img_url)`  
`        with open(f"C:/{img_name}.jpg", "wb") as f:`  
`            f.write(img.content)`  