# Welcome to the Beacon-API wiki!

## Beacon API 简介

**Beacon API** 是用于爱奇艺最强开发者大赛中 echo 团队的 Beacon 应用中定制的网络 API 接口，是**爱奇艺**网络 API 接口的再封装，用于简化参数和接口请求 URI 时使用。

**Beacon-Flask** 通过 Flask 和 Python 3.6 构建，部署与 **Heroku** 平台。

## Root URL

```
https://beacon-flask.herokuapp.com
```

## 获取视频类别

* `/beacon/v2/types`
* `GET`

### Response Sample

```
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
{
"desc": "音乐",
"id": "5",
"name": "音乐"
},
{
"desc": "综艺",
"id": "6",
"name": "综艺"
},
...
```





