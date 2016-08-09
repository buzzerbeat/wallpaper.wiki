API
===

注：

**\[REST\]**表示接口为RESTful风格接口

**\[Auth\]**表示Header需要传Authorization参数

\*表示参数可选

### 图集列表\[GET\]\[REST\]
       
       /albums

参数：

* *expand : images

返回：

    [
        {
            "title":"标题",
            "create_time":"创建时间，格式时间戳",
            "sid":"",
            "cat":{
                "sid":"",
                "name":"",
                "keyword":"cat关键词"
            },
            "iconImg":{
                "width":"图片宽",
                "height":"图片高",
                "mine":"图片mine类型",
                "md5":"",
                "size":"图片大小",
                "dynamic":"是否是动图",
                "sid":"",
                "dotExt":"图片后缀"
            },
        },
    ]


### 分类列表\[GET\]\[REST\]

       /category

参数：
* *expand : albums

返回：

    [
        {
            "sid": "",
            "name": "cat名称",
            "keyword": "cat关键词",
            "albums":"如果包含expand=albums时存在"[
                {结构同壁纸列表},
            ]
        }
    ]

### 壁纸列表\[GET\]\[REST\]

       /image

参数：
* *cat : "catSid"

返回：

    [
        {
            "sid": "",
            "image": {
                "width": 787,
                "height": 1396,
                "mime": "image/png",
                "md5": "f8d2c4e7adef8826dc1c6f80a881fa03",
                "size": 2216469,
                "dynamic": 0,
                "sid": "O4EcMknbIYw",
                "dotExt": ".png"
            },
            "album": [
                {结构同壁纸列表},
            ]
        },
    ]

### fav壁纸列表\[GET\]\[REST\]\[Auth\]

       /image/fav-list

返回：

    [{结构同壁纸列表}]

### fav壁纸\[POST\]\[Auth\]

       /image/fav

参数：
* sid : "壁纸sid"

返回：

    {
        "status":0,
        "message":""
    }

### like壁纸\[POST\]\[Auth\]

       /image/like

参数：
* sid : "壁纸sid"

返回：

    {
        "status":0,
        "message":""
    }

### photo列表\[GET\]\[REST\]

       /photo/photo-list

参数：
* album : "图集sid"
* photo : "壁纸sid"

返回：

    [{结构同壁纸列表}]