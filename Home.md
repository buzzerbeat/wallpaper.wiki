API
===

注：

**\[REST\]**表示接口为RESTful风格接口

**\[Auth\]**表示Header需要传Authorization参数

\*表示参数可选

### 壁纸列表\[GET\]\[REST\]
       
       /albums

参数：
       \*cat=[id]
       \*expand=images

返回：

       [
              {
                     "title":"标题",
                     "icon":"壁纸图标",
                     "create_time":"创建时间，格式时间戳",
                     "sid":"",
                     "cat":{
                            "sid":"",
                            "name":"",
                            "keyword":
                     }
              }
       ]

