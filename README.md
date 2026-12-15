# 基于SpringBoot+Vue的网络音乐平台的设计与实现

**项目编号** `A-188`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-188，基于SpringBoot+Vue的网络音乐平台的设计与实现」。具体材料以回复为准。

## 项目简介

本项目是一个基于个性化推荐的网络音乐平台，提供音乐在线欣赏、下载、分类浏览、歌手详情、排行榜、歌单管理、音乐评论、智能推荐等功能。系统通过分析用户收听音乐的数据，实现个性化音乐推荐。

为管理员提供Music、用户、Playlist、角色、Singer、分类等后台管理能力，保证基础数据可维护、业务记录可追溯。

#### 适用角色

- **管理员(admin)**　系统管理，包括用户管理、音乐管理、歌手管理、分类管理、歌单管理、评论管理、角色权限管理、数据统计等。
- **普通用户(user)**　音乐浏览、在线播放、下载、收藏、评论、歌单创建管理、查看推荐等。

#### 核心功能

**用户模块**

- **用户注册**　用户名、密码、昵称、邮箱、手机号。
- **个人信息管理**　修改昵称、头像、邮箱、手机号、个人简介。
- **密码修改**　旧密码验证+新密码设置。
- **头像上传**　上传头像图片，右上角同步显示。

**音乐管理模块**

- **音乐列表**　展示所有音乐，支持搜索（按名称、歌手、分类）、分页。
- **音乐添加**　音乐名称、歌手、所属分类、歌词、音乐文件上传、封面图片上传、简介。
- **音乐删除**　删除音乐及关联数据。
- **音乐详情**　展示音乐完整信息、歌词、评论。

**歌手管理模块**

- **歌手列表**　展示所有歌手，支持搜索（按名称、地区、类型）、分页。
- **歌手添加**　歌手名称、头像上传、地区、类型（男歌手/女歌手/组合）、简介。
- **歌手删除**　删除歌手及关联数据。
- **歌手详情**　展示歌手信息及其所有音乐。

- **分类列表**　展示所有分类，支持搜索、分页。

**歌单管理模块**

- **歌单列表**　展示所有歌单，支持搜索、分页。
- **歌单创建**　歌单名称、封面图片上传、描述、标签。
- **歌单音乐管理**　向歌单添加/移除音乐。

**排行榜模块**

- **播放排行榜**　按播放次数排名。
- **下载排行榜**　按下载次数排名。
- **收藏排行榜**　按收藏次数排名。

**音乐评论模块**

- **评论列表**　展示音乐评论，支持分页。
- **发表评论**　用户对音乐发表评论。
- **删除评论**　用户删除自己的评论，管理员可删除任意评论。
- **评论管理**　管理员查看、删除评论。

**音乐播放模块**

- **播放控制**　播放/暂停、上一首/下一首、音量控制、进度控制。
- **播放列表**　当前播放列表管理。
- **播放记录**　记录用户播放历史。

**音乐收藏模块**

- **收藏音乐**　用户收藏/取消收藏音乐。
- **收藏列表**　查看用户收藏的音乐。

**智能推荐模块**

- **基于用户行为推荐**　分析用户播放、收藏、下载数据，推荐相似音乐。
- **基于分类推荐**　根据用户偏好分类推荐。
- **热门推荐**　基于全站热度推荐。
- **个性化首页推荐**　用户首页展示个性化推荐内容。

**后台数据统计模块（管理员首页）**

- **用户统计图表**　用户注册趋势。
- **音乐统计图表**　音乐数量趋势。
- **播放统计图表**　每日播放量趋势。
- **分类统计图表**　各分类音乐数量分布。
- **歌手统计图表**　各类型歌手数量分布。
- **热门音乐TOP10**　播放量前10的音乐。

**系统管理模块**

- **用户管理**　查看、编辑、禁用用户。
- **菜单管理**　菜单的增删改查（隐藏菜单管理选项）。
- **角色菜单分配**　为角色分配菜单权限（隐藏菜单管理选项）。
- **动态菜单**　根据用户角色动态加载菜单。

#### 系统设计

请求自上而下穿过各层，返回值再自下而上封装。跨域、登录态校验等横切逻辑放在拦截器 / 中间件中统一处理，避免在每个接口里重复编写。

## 界面截图

[![演示视频 00:02](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/01.jpg)
[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/02.jpg)

[![演示视频 00:46](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/03.jpg)
[![演示视频 01:05](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/04.jpg)

[![项目界面 5](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/05.jpg)
[![项目界面 6](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/06.jpg)

[![项目界面 7](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/07.jpg)
[![项目界面 8](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/08.jpg)

[![项目界面 9](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/09.jpg)
[![项目界面 10](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/6d930672c55237ec0a916b5a9e23ee1d4687b75d/assets/project-details/a-188/10.jpg)

图片来自项目原始截图、演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-188」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
