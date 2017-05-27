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
	"msg": "user_already_exists",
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


