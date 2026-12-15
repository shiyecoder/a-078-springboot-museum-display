# 基于SpringBoot+Vue的博物馆线上数字化展示

**项目编号** `A-078`  
**技术栈** SpringBoot / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-078，基于SpringBoot+Vue的博物馆线上数字化展示」。具体材料以回复为准。

## 项目简介

**项目名称**　博物馆线上数字化展示系统。

**技术栈**　Spring Boot + MyBatis + MySQL（后端） / Vue3 + Element Plus + ECharts（前端）。

本系统旨在设计并实现一个功能完整、界面友好的Web数字博物馆系统，整合展品数字化资源，打破传统博物馆的物理限制，实现展品在线展示、分类浏览、互动交流等功能。

#### 适用角色

- **超级管理员**　拥有系统全部权限，可管理所有模块。
- **普通管理员**　可管理展品、展览、资讯等业务模块。
- **普通用户**　可浏览展品、发表评论、收藏展品。
- 分配菜单权限（弹出菜单树形选择器）。

#### 核心功能

**系统管理模块**

- **用户管理**　用户的增删改查、状态启用/禁用、密码重置、角色分配。
- **角色管理**　角色的增删改查、为角色分配菜单权限。
- **菜单管理**　菜单的增删改查、树形结构展示、菜单排序。

**展品管理模块**

- **展品分类管理**　分类的增删改查、分类图片上传、排序管理。
- **展品信息管理**　展品的增删改查、多图片上传、展品详情编辑。
- **展品字段**　名称、分类、朝代/年代、材质、尺寸、描述、封面图、详情图集、是否推荐、状态。

**展览管理模块**

- **展览信息管理**　展览的增删改查、展览封面图上传。
- **展览字段**　标题、简介、封面图、开始日期、结束日期、展览地点、状态。
- **展览展品关联**　为展览添加/移除展品。

**资讯管理模块**

- **新闻资讯管理**　资讯的增删改查、富文本编辑、封面图上传。
- **资讯字段**　标题、内容、封面图、作者、浏览量、状态。

**互动管理模块**

- **评论管理**　查看/删除用户评论、评论审核。
- **收藏管理**　查看用户收藏记录。

**数据统计模块（后台首页）**

- **图表1**　用户注册趋势图（折线图）。
- **图表3**　近7天访问量统计（柱状图）。
- **图表4**　展品收藏排行TOP10（水平柱状图）。
- **图表5**　评论数量趋势（折线图）。
- **图表7**　资讯浏览量排行（柱状图）。

**前台展示模块**

- **首页**　轮播图、推荐展品、最新展览、最新资讯。
- **展品浏览**　分类筛选、搜索、分页展示、展品详情。
- **展览浏览**　展览列表、展览详情（含关联展品）。
- **资讯浏览**　资讯列表、资讯详情。
- **个人中心**　个人信息修改、我的收藏、我的评论。

**系统特点**

- **前后台分离**　前台面向公众提供浏览、互动功能，后台面向管理员提供内容管理和数据统计。
- **权限管理**　基于角色的菜单权限控制（RBAC），支持超级管理员、普通管理员、普通用户三种角色。

- **界面采用经典后台三栏结构**　顶部栏（系统名称 + 当前用户 + 退出） + 左侧菜单（按模块折叠） + 右侧内容区（路由视图）。菜单项与路由表一一对应，登录后按角色加载。

- **展示列**　标题 / 内容 / 封面图 / 作者 / 浏览量 / 状态：1-已发布 0-草稿 / 创建时间 / 更新时间。

- **展示列**　用户名 / 密码 / 昵称 / 头像 / 邮箱 / 手机号 / 性别：0-未知 1-男 2-女 / 角色ID。

- **布局**　管理端固定侧边栏 + 自适应内容区。小程序单列纵向滚动，底部 tabBar 不超过 5 项。

该模块的接口由框架路由直接映射到处理函数，核心逻辑集中在服务端对数据表的读写与参数校验上。请求参数与返回结构遵循第 2 章 3.4 节的统一约定。

MyBatis开启驼峰命名自动转换（map-underscore-to-camel-case: true）。

## 界面截图

[![演示视频 00:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/01.jpg)
[![演示视频 00:26](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/02.jpg)

[![演示视频 00:47](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/03.jpg)
[![演示视频 00:52](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/04.jpg)

[![演示视频 00:55](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/05.jpg)
[![演示视频 01:07](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/06.jpg)

[![用户注册页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/07.jpg)
[![用户登录页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/08.jpg)

[![后台展品列表管理页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/09.jpg)
[![前台展品浏览页面截图](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-078/10.jpg)

图片来自演示视频截帧、项目文档中的界面图。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-078」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
