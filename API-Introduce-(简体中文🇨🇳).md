# Welcome to the Beacon-API wiki!

* Beacon API 简介
* Root URL
* 视频基础
* 用户收藏

## Beacon API 简介

**Beacon API** 是用于爱奇艺最强开发者大赛中 echo 团队的 Beacon 应用中定制的网络 API 接口，是**爱奇艺**网络 API 接口的再封装，用于简化参数和接口请求 URI 时使用。

**Beacon-Flask** 通过 Flask 和 Python 3.6 构建，部署与 **Heroku** 平台。

## Root URL


> https://beacon-flask.herokuapp.com


## 视频基础

### 获取视频分类

> `[GET]`  `/beacon/v2/types`

#### Response Sample

```json
{
	"code": "200",
	"datas": [
	{
		"desc": "电影",
		"id": "1",
		"name": "电影"
	},
	{
		"desc": "电视剧",
		"id": "2",
		"name": "电视剧"
	},
	{
		"desc": "纪录片",
		"id": "3",
		"name": "纪录片"
	},
	{
		"desc": "动漫",
		"id": "4",
		"name": "动漫"
	},
    ......
```

### 获取5部当日视频

> `[GET, POST]`  `/beacon/v2/top5`

#### [GET] Response Sample

```json
// GET: 直接获取5个当日推荐视频
{
	"code": 200,
	"datas": [
	{
		"a_id": "687527600",
		"date_format": "2017-05-26",
		"date_timestamp": "1495814400000",
		"id": "687527600",
		"img": "http://m.qiyipic.com/common/lego/20170527/e4a98fb5867a4bac8c64a910483617ae.jpg",
		"is_vip": "0",
		"p_type": "3",
		"play_count": "1356622",
		"play_count_text": "135.7万",
		"short_title": "王大陆仇恨爆表遭众人围追堵截",
		"sns_score": "",
		"title": "高能少年团之王大陆惨遭围杀 张一山秀撩妹技能",
		"total_num": "1",
		"tv_id": "687527600",
		"type": "normal",
		"update_num": "1"
	},
	{
		"a_id": "686937100",
		"date_format": "2017-05-26",
		"date_timestamp": "1495814400000",
		"id": "686937100",
		"img": "http://pic7.qiyipic.com/image/20170527/09/e3/v_112407494_m_601.jpg",
		"is_vip": "0",
		"p_type": "3",
		"play_count": "31239",
		"play_count_text": "3.1万",
		"short_title": "大学教授纯工资不如保姆",
		"sns_score": "",
		"title": "大学教授纯工资不如保姆",
		"total_num": "1",
		"tv_id": "686937100",
		"type": "normal",
		"update_num": "1"
	},
......
```


#### [POST] Request Sample

```json
{
	"types": ["电影", "电视剧", "综艺"]
}
```

#### [POST] Response Sample

```json
{
  "code": 200,
  "msg": "today_top_5_filems",
  "datas": [
    {
      "a_id": "679554600",
      "date_format": "2017-05-26",
      "date_timestamp": "1495814400000",
      "id": "679554600",
      "img": "http://pic5.qiyipic.com/image/20170526/fa/48/v_112331085_m_601_m1.jpg",
      "is_vip": "1",
      "p_type": "1",
      "play_count": "47593",
      "play_count_text": "4.8万",
      "short_title": "轮回日",
      "sns_score": "6.5",
      "title": "轮回日",
      "total_num": "1",
      "tv_id": "679554600",
      "type": "normal",
      "update_num": "0"
    },
    {
      "a_id": "206452001",
      "date_format": "2017-05-10",
      "date_timestamp": "1494432000000",
      "id": "206452001",
      "img": "http://pic4.qiyipic.com/image/20170511/f4/bb/a_100049389_m_601_m2.jpg",
      "is_vip": "0",
      "p_type": "2",
      "play_count": "110416379",
      "play_count_text": "1.1亿",
      "short_title": "职场是个技术活",
      "sns_score": "7.6",
      "title": "职场是个技术活",
      "total_num": "56",
      "tv_id": "676916100",
      "type": "normal",
      "update_num": "29"
    },
    ......
    ]
}
```

## 用户收藏

### 添加用户

> `[GET]`  `/beacon/v2/add_uuid/<uuid>`

#### Response Sample

```json
# 成功
{
	"code": "200",
	"msg": "new_user_write"
}

# 失败
{
	"code": "206",
	"msg": "user_already_exists"
}
```

### 添加视频播放记录

> `[POST]`  `/beacon/v2/add_uuid/add_play_history`

#### Request Sample

```json
{
	"uuid": "123342121-3213-321321",
	"video_id": "12345678"
}
```

#### Response Sample

```json
# 用户不存在
{
	"msg": "user_already_exists",
	"code": "206"
}

# 新增记录成功
{
	"msg": "add_history_item",
	"code": "200"
}

# 原视频记录更新成功
{
	"msg": "record_success",
	"code": "200"
}
```

### 添加视频历史记录

> `[GET]` `/beacon/v2/add_uuid/get_like_video/<uuid>`

#### Response Sample

```json
{
  "code": 200,
  "data": [
    {
      "user_id": "Desgard_Duan",
      "video_id": 543435100,
      "watch_date": "Sun, 28 May 2017 21:47:40 GMT"
    },
    {
      "user_id": "Desgard_Duan",
      "video_id": 204049301,
      "watch_date": "Sun, 28 May 2017 21:47:31 GMT"
    },
    {
      "user_id": "Desgard_Duan",
      "video_id": 686568800,
      "watch_date": "Sun, 28 May 2017 21:46:46 GMT"
    }
  ],
  "msg": "get_all_histories"
}
```

### 添加用户收藏视频

> `[POST]`  `/beacon/v2/add_uuid/add_like_video`

#### Request Sample

```json
{
	"uuid": "123342121-3213-321321",
	"video_id": "12345678"
}
```

#### Response Sample

```json
# 用户不存在
{
	"msg": "user_not_exists",
	"code": "206"
}

# 参数非法
{
	"msg": "data_invalid",
	"code": "205"
}

# 新增记录成功
{
	"msg": "add_like_success",
	"code": "200"
}
```

### 查询用户收藏视频

> `[GET]`  `/beacon/v2/add_uuid/get_like_video/<uuid>`

#### Response Sample

```json
{
	"code": 200,
	"data": [
		{
			"a_id": "686568800",
			"date_format": "2017-05-25",
			"date_timestamp": "1495728000000",
			"id": "686568800",
			"img": "http://pic9.qiyipic.com/image/20170526/a6/f5/v_112400400_m_601.jpg",
			"is_vip": "0",
			"p_type": "3",
			"play_count": "6454773",
			"play_count_text": "645.5万",
			"short_title": "第17期剩男剩女该差不多得了吗",
			"sns_score": "",
			"title": "奇葩说第4季之马思纯曝金马奖内幕与周冬雨互怼",
			"total_num": "1",
			"tv_id": "686568800",
			"type": "normal",
			"update_num": "1"
		}
	],
	"msg": "get_all_like_videos"
}
```
