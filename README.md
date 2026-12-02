# Table of content

- [简介](#%E7%AE%80%E4%BB%8B)
- [性能](#%E6%80%A7%E8%83%BD)
- [changelog](#changelog)
- [how to run demo](#how-to-run-demo)
- [常见Q&A](#%E5%B8%B8%E8%A7%81qa)
- [作者提供的服务](#%E4%BD%9C%E8%80%85%E6%8F%90%E4%BE%9B%E7%9A%84%E6%9C%8D%E5%8A%A1)
- [作者联系方式、寻求帮助、合作](#%E4%BD%9C%E8%80%85%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F--%E5%AF%BB%E6%B1%82%E5%B8%AE%E5%8A%A9--%E5%90%88%E4%BD%9C)
- [Star History](#star-history)

![Static Badge](https://img.shields.io/badge/author-submato-gree)
![Static Badge](https://img.shields.io/badge/GitHub-blue?logo=GitHub&labelColor=black)
![Static Badge](https://img.shields.io/badge/author-3.7%2F3.8-blue?logo=Python&label=python&labelColor=black)
![Static Badge](https://img.shields.io/badge/Node.js-v18.16.1-blue?logo=Node.js&labelColor=black)
![Static Badge](https://img.shields.io/badge/java-1.8-blue?logo=java&labelColor=black)

# 声明


**作者声明：没有在任何平台进行代码售卖，请谨慎鉴别，上当受骗作者一律不负责**

**本项目仅供学习交流，严禁用于任何商业和非法用途，非本人使用而产生的纠纷与一切后果均与本人无关。**

# 简介

1. 本项项目是针对web端。小红书web的api都有加密，主要就是x-s。本项目是用python逆向小红书x-s。

2.由于小红书风控愈发严格，作者也提供在线获取小红书app端数据接口。



# 作者提供的服务

## 1.在线获取xhs数据等（REST API & 云端托管 MCP）

在线获取xhs数据，无需提供账号，无需考虑封控 等

telegram： https://t.me/xhsdatasever

Email: lukalaoban@gmail.com

接口文档：https://dataflow.apifox.cn/

后台：https://dataflowserver.org/?utm_source=github&utm_medium=repo&utm_campaign=xhs_mcp&utm_content=xhscrawl_readme （如使用chrome浏览器出现安全提醒，请切换浏览器）

**云端直连小红书 MCP（零安装，Cursor / Claude Code / Cherry Studio / Trae 直接配置）：**
- 远程 MCP 端点（Streamable HTTP）：`https://dataflowserver.org/mcp?src=xhscrawl`
- 开源仓库与配置说明：https://github.com/submato/apiserver-xhs-mcp
- 无需小红书账号、无需 Cookie、无需本地装 Playwright，填入 `Authorization: Bearer YOUR_DATAFLOW_TOKEN` 即可直接搜笔记、看详情、拉评论和查达人。

**高频批量采集 / 团队月包（按量 ¥10 起，月度流量包 60万～1,200万 Token 低至 5 折）：**
- [小红书评论批量采集 API（一级评论 + 子评论高并发）](https://dataflowserver.org/guides/xiaohongshu-comment-api/?utm_source=github&utm_medium=repo&utm_campaign=xhs_api&utm_content=xhscrawl_comment_guide)
- [小红书关键词搜索 & 笔记详情批量 API](https://dataflowserver.org/guides/xiaohongshu-search-notes-api/?utm_source=github&utm_medium=repo&utm_campaign=xhs_api&utm_content=xhscrawl_search_guide)
- [小红书达人主页与全部笔记采集 API](https://dataflowserver.org/guides/xiaohongshu-creator-data-api/?utm_source=github&utm_medium=repo&utm_campaign=xhs_api&utm_content=xhscrawl_creator_guide)

```python
import requests

HEADERS = {"Authorization": "Token YOUR_DATAFLOW_TOKEN"}
# 1) 关键词搜笔记（免 Cookie / 免 x-s）
notes = requests.get(
    "https://dataflowserver.org/api/xhs/v2/appsearch",
    headers=HEADERS,
    params={"keyword": "防晒霜测评", "page": 1, "sort": "最多点赞"},
    timeout=30,
).json()
# 2) 拉取笔记一级评论
comments = requests.get(
    "https://dataflowserver.org/api/xhs/v2/getcomment",
    headers=HEADERS,
    params={"noteId": "TARGET_NOTE_ID", "sort": "最新"},
    timeout=30,
).json()
```

同时我们寻求其他更多平台、价格更低的api供应商合作


## MCP

https://github.com/submato/apiserver-xhs-mcp


## 感谢以下赞助商

| | | 
| --- | --- | 
| <img width="512" height="512" alt="IMAGE 2026-11-02 19:20:06" src="https://github.com/user-attachments/assets/7224230f-ddf8-4937-a1fc-b2eefc241952" /> | <a href="https://9527shop.cc/"> 9527小卖部 </a> 是专业的红书账号售卖一手源头商家。长期稳定提供国内外多区红书账号、CK/SID、采集API、及国内外纯净住宅IP，一手资源，专业靠谱！商务合作 [TG: @bendanwwww](https://t.me/bendanwwww) | 



## 2.创建小红书账号指南

[创建小红书账号指南](https://github.com/submato/xhscrawl/blob/main/service/service_index/account_manual.md)   


## 3.提供逆向单个api的源码

### 性能
本项目采用js计算，请求rt百毫秒级


### how to run demo

找到[demo/xhs.py](https://github.com/submato/xhscrawl/blob/main/demo/xhs.py) ,将自己需要的参数、cookie进行手动替换运行即可

- python环境
  - execjs包(可能编辑器会找不到这个包，真正名字叫PyExecJS)
  - 等其他import依赖
- java环境
- node js环境，需要支持ES13的 node js版本，也就是node js版本要晚于June 2022


### api源码列表
- **以下api均为web端api**

| 名称(里面有返回参数及价格)    | 
| ------------------------------------ |
|[发送评论](https://github.com/submato/xhscrawl/blob/main/service/service_index/comment.md)                   |
| [获取笔记详情](https://github.com/submato/xhscrawl/blob/main/service/service_index/note_detail.md)    |
| [笔记搜索](https://github.com/submato/xhscrawl/blob/main/service/service_index/search.md)                  |
| [用户搜索](https://github.com/submato/xhscrawl/blob/main/service/service_index/usersearch.md)                  |
| [获取笔记评论](https://github.com/submato/xhscrawl/blob/main/service/service_index/get_comment.md)                  |
| [收藏笔记](https://github.com/submato/xhscrawl/blob/main/service/service_index/collect_note.md)                |
| [给笔记点赞](https://github.com/submato/xhscrawl/blob/main/service/service_index/like_note.md)  |
| [给评论点赞](https://github.com/submato/xhscrawl/blob/main/service/service_index/like_comment.md)  |
| [获取用户所有笔记](https://github.com/submato/xhscrawl/blob/main/service/service_index/user_notes.md)  |
| [获取用户详情](https://github.com/submato/xhscrawl/blob/main/service/service_index/user_info.md)  |
| [获取关键词搜索推荐信息](https://github.com/submato/xhscrawl/blob/main/service/service_index/search_keyword_recommend.md)  |
| [homefeed首页推荐](https://github.com/submato/xhscrawl/blob/main/service/service_index/homefeed.md)  |
| [自动发布笔记](https://github.com/submato/xhscrawl/blob/main/service/service_index/creat_note.md) |
| [消息-评论和@列表](https://github.com/submato/xhscrawl/blob/main/service/service_index/mentions.md)  |
| [消息-赞和收藏](https://github.com/submato/xhscrawl/blob/main/service/service_index/likes.md)  |
| [消息-新增关注列表](https://github.com/submato/xhscrawl/blob/main/service/service_index/connections.md)  |
| [未读通知数](https://github.com/submato/xhscrawl/blob/main/service/service_index/unread.md)  |
| [关注用户](https://github.com/submato/xhscrawl/blob/main/service/service_index/follow.md)  |
| [专业号-发送私信](https://github.com/submato/xhscrawl/blob/main/service/service_index/pro_chat_sent_msg.md)  |
| [专业号-私信列表](https://github.com/submato/xhscrawl/blob/main/service/service_index/pro_msg_list.md)  |
| [专业号-与某用户历史聊天消息](https://github.com/submato/xhscrawl/blob/main/service/service_index/pro_chat_history.md)  |
| [创作中心-笔记列表](https://github.com/submato/xhscrawl/blob/main/service/service_index/creator_note_list.md)  |
| [二维码登录获取cookie](https://github.com/submato/xhscrawl/blob/main/service/service_index/login_qrcode.md)  |
| [创作中心-话题推荐接口](https://github.com/submato/xhscrawl/blob/main/service/service_index/topic_recommend.md)  |
| [话题下笔记列表](https://github.com/submato/xhscrawl/blob/main/service/service_index/topic_notes.md)  |
| [本账号用户信息](https://github.com/submato/xhscrawl/blob/main/service/service_index/user_me.md)  |
| [专业号名片](https://github.com/submato/xhscrawl/blob/main/service/service_index/pro-card.md)  |
| 若没有你需要的接口,联系作者有偿开发，[提需前必看](https://github.com/submato/xhscrawl/blob/main/service/service_index/feature_notice.md)    |

# 常见Q&A

[常见Q&A](https://github.com/submato/xhscrawl/blob/main/service/service_index/feature_notice.md) 

# 联系作者
telegram： https://t.me/xhsdatasever

Email: lukalaoban@gmail.com

接口文档：https://dataflow.apifox.cn/

后台充值页面：https://dataflowserver.org

同时我们寻求其他更多平台、价格更低的api供应商合作

# Star History

[![Star History Chart](https://api.star-history.com/svg?repos=submato/xhscrawl&type=Date)](https://star-history.com/#submato/xhscrawl&Date)

