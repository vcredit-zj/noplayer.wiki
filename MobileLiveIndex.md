
#手机直播首页#

+ ##接口地址 ： AppNewIndex/common

	- 请求方式： **GET**
	- 参数信息

| 参数名      | 必选 | 类型| 说明|
| :-----: | :-----:| :------ | -----|
| _device | 是 | String | 运行设备（如 android/ios）
| platform|   是 | String| 运行平台（如 android/ios）
| scale|   是 | String| 分辨率（如 xxhdpi）

#### 返回示例： ###




```
 {
    "code": 0,
    "message": "ok",
    "data": {
        "banner": [{
                "title": "深空无止境，吾辈的征途亦无止境！",
                "img": "http://i0.hdslb.com/bfs/live/0e9e81a130e26f5eba791aefe3bd3ea40d703f67.jpg",
                "remark": "深空远征",
                "link": "http://live.bilibili.com/AppBanner/index?id=356"
            }, 
            ...
        ],
        "entranceIcons": [{
                "id": 11,
                "name": "手机直播",
                "entrance_icon": {
                    "src": "http://static.hdslb.com/live-static/images/mobile/android/big/xxhdpi/11_big.png?201611101426",
                    "height": "132",
                    "width": "132"
                }
            }, 
            ...
        ],
        "partitions": [{
                "partition": {
                    "id": 9,
                    "name": "绘画专区",
                    "area": "draw",
                    "sub_icon": {
                        "src": "http://static.hdslb.com/live-static/images/mobile/android/small/xxhdpi/9.png?201611101426",
                        "height": "63",
                        "width": "63"
                    },
                    "count": 124
                },
                "lives": [ {
                        "owner": {
                            "face": "http://i0.hdslb.com/bfs/face/effbe54414657ed89b2a48fd822abeed90d67f67.jpg",
                            "mid": 2084445,
                            "name": "怒又ir37n"
                        },
                        "cover": {
                            "src": "http://i0.hdslb.com/bfs/live/af6b3f4fbb60f18704267ac044eb7180cf372304.jpg",
                            "height": 180,
                            "width": 320
                        },
                        "title": "鱼",
                        "room_id": 95974,
                        "check_version": 0,
                        "online": 881,
                        "area": "绘画专区",
                        "area_id": 9,
                        "playurl": "http://xl.live-play.acgvideo.com/live-xl/862107/live_2084445_6133208.flv?wsSecret=c1407333ea7525881065bd4a16405721&wsTime=1478769661",
                        "accept_quality": "4",
                        "broadcast_type": 0,
                        "is_tv": 0
                    }, 
                    ....
                ]
            }, 
            ....
        ]
    }
}
		
```

#### 返回参数说明： ###

| 参数名      | 类型 | 说明|
|:--------- | :-----:| :------ |
| ***-- banner***  | object | 滚动条信息 |
| title     |   String | 标题|
| img      |    String | 图片链接地址|
| remark    |    String | 描述|
| link    |    String | 详情链接地址|
| ***-- entranceIcons***  | object | 全部入口分类信息 |
| id     |   int | 入口分类标识|
| name      |    String | 入口名称|
| ***-- -- entrance_icon***  |    object | 入口图片信息|
| src     |   String | 入口图标链接地址|
| height      |    String | 图片的宽|
| width    |    String | 图片的高|
| ***-- partitions***  | object | 全部模块分类信息 |
| ***-- -- partition***  | object | 单个的模块信息 |
| id     |   String | 地域id|
| area    |    String | 所属区域标识|
| name      |    String | 所属区域名称|
| img      |    String | 图片链接地址|
| count    |    int | 在线人数|
| ***-- -- -- sub_icon***  |    object | 分类图片信息|
| src     |   String | 分类图标链接地址|
| height      |    String | 图片的宽|
| width    |    String | 图片的高|
| ***-- -- lives***  | object | 直播信息详情 |
| accept_quality    |    int | 展示的数量|
| area    |    String | 所属于区域|
| area_id    |    int | 所属于区域标识id|
| broadcast_type    |    int | 广播类型|
| check_version    |    int | 版本检查|
| is_tv    |    int | 是否为电视|
| online   |    int | 在线人数|
| playurl  |    String | 播放地址|
| room_id  |    String | 房间id地址|
| title  |    String | 视频标题|
| ***-- -- -- cover***  | object | 视频展示图信息 |
| height  |    int | 展示图的高度|
| width  |    int | 展示图的宽度|
| src  |    String | 展示图的的链接|
| ***-- -- -- owner***  | object | 发布者信息 |
| face  |    String | 发布者头像图片链接|
| mid  |    int | 发布者id信息|
| name  |    String | 发布者注册姓名|