
#分类直播#

+ ##接口地址 ： mobile/rooms

	- 请求方式： **GET**
	- 参数信息

| 参数名      | 必选 | 类型| 说明|
| :-----: | :-----:| :------ | -----|
| _device | 是 | String | 运行设备（如 android/ios）
| _hwid | 是 | String | 12f957357901e986
| appkey | 是 | String | 1d8b6e7d45233436(密钥)
| sign | 是 | String | cb59283121c3746864254d119e8b9733（签名）
| area_id | 否 | String | 1（单机联机），2（御宅文化），3（网络游戏），4（电子竞技），5（暂无数据），6（生活娱乐）,7(放映厅),8（萌宅推荐），9（绘画专区），10（唱见舞见），11（手机直播），12（手游直播）
| build | 是 | String | 429001（版本号）
| mobi_app | 是 | String | android（平台app）
| page | 否 | String | 1（请求页数）
| tag | 否 | String | 户外旅行（URLcode编码，详情分类）
| sort | 否 | String | latest（最新），hottest(最热)
| platform|   是 | String| 运行平台（如 android/ios）


#### 返回示例： ###

```
{
  "code": 0,
  "message": "ok",
  "data": [
    {
      "owner": {
        "face": "http://i0.hdslb.com/bfs/face/00a467fed47f6aa0fa4e0d99d095d6afe97f3f43.jpg",
        "mid": 25908702,
        "name": "青柠檬Limer"
      },
      "cover": {
        "src": "http://i0.hdslb.com/bfs/live/f41f577e1c2533f3b5e909a98fcfdfc8e38584f1.jpg",
        "height": 180,
        "width": 320
      },
      "title": "B---来自1080P的日漫",
      "room_id": 1583793,
      "online": 10,
      "playurl": "http://live-play.acgvideo.com/live/426/live_25908702_7214596.flv?wsSecret=cace2004400c13d80869a817df1dcf65&wsTime=58044d75",
      "accept_quality": "4",
      "broadcast_type": 1,
      "area": "手机直播",
      "area_id": 11
    }
  ]
}
		
```

#### 返回参数说明： ###

| 参数名      | 类型 | 说明|
|:--------- | :-----:| :------ |
| accept_quality    |    int | 展示的数量|
| area    |    String | 所属于区域|
| area_id    |    int | 所属于区域标识id|
| broadcast_type    |    int | 广播类型|
| online   |    int | 在线人数|
| playurl  |    String | 播放地址|
| room_id  |    String | 房间id地址|
| title  |    String | 视频标题|
| ***-- cover***  | object | 视频展示图信息 |
| height  |    int | 展示图的高度|
| width  |    int | 展示图的宽度|
| src  |    String | 展示图的的链接|
| ***-- owner***  | object | 发布者信息 |
| face  |    String | 发布者头像图片链接|
| mid  |    int | 发布者id信息|
| name  |    String | 发布者注册姓名|