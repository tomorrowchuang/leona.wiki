### 获取最新一期数据

- URL:
> GET      /episode/latest

- Response: 200
```
{
  "id": 1,
  "index": 3,
  "content": "できるかできないかなんて聞いてないよ,やるのかやらないのか聞いてんの！",
  "fav_nums": 0,
  "image": "https://img3.doubanio.com/view/photo/l/public/p2410999254.jpg",
  "like_status": 0,
  "pubdate": "2018-08-22",
  "title": "風夏",
  "type": 100,
  "url": ""
}

```
- Response_description:
  - id:数据中序号，供对应照片墙/点赞用
  - index: 期号（必须是正整数）
  - content: 内容（台词）
  - fav_nums: 点赞数（TBA）
  - image: 图片
  - like_status: 点赞状态（TBA，提出一个独立的？）
  - pubdate: 发布日期
  - title: 标题
  - type: 类型：(100 日影 200 日剧 300 动漫 400 漫画 500 音乐)

### 获取下一期
- URL
> GET      /episode/<int:index>/next

- Parameters
  - index: 当前期号(正整数)

- Response: 200
同上

### 获取前一期
- URL
> GET      /episode/<int:index>/pre

- Parameters
  - index: 当前期号(正整数)

- Response: 200
同上

### 获取某一期
- URL
> GET      /episode/<int:type>/<int:id>

- Parameters
  - id：id号(正整数)
  - type: 类型号(100,200,300,400,500)

- Response: 200
同上

### 点赞信息(TBA)
- URL
> GET      /episode/<int:type>/<int:id>/like

- Parameters
  - id：id号(正整数)
  - type: 类型号(100,200,300,400,500)

- Response: 200
```
{
  "id": 1,
  "fav_nums": 1,
  "like_status": 1
}
```

### 期刊对应图片
- URL:
> GET      /episode/<int:type>/<int:id>/photos

- Parameters
  - id：id号(正整数)
  - type: 类型号(100,200,300,400,500)
  - page: 页数,每页条目数，默认 1
  - page_size: 每页条目数，默认 10

- Response: 200
```
{
    "total": 60,
    "data": [
        {
            "photo": {
                "oresolution": {
                    "width": 1280,
                    "height": 720
                },
                "small_url": "https://img3.doubanio.com/view/photo/s/public/p2410996141.webp",
                "large_url": "https://img3.doubanio.com/view/photo/l/public/p2410996141.webp",
            }
        }
    ]
}
```
- Response_description:
  - total: 总数
  - data: 图片对象数组


### 返回码

- 状态码

状态码 | 含义 | 说明
---- | ---- | ---- 
200 | OK | 请求成功
301 | MOVED PERMANENTLY | 永久重定向
400 | BAD REQUEST | 请求包含不支持的参数
403 | FORBIDDEN | 被禁止访问
404 | NOT FOUND | 请求的资源不存在
500 | NTERNAL SERVER ERROR | 内部错误

- error_code

错误码 | 含义
---- | ---- 
0	| OK, 成功
1000 |	输入参数错误
1001 | 输入的json格式不正确
1002 | 找不到资源
1003 | 未知错误
1004 | 禁止访问
1006 | 服务器内部错误

200x 点赞 （TBA）

`key(appkey)访问Api ? (TBA)`