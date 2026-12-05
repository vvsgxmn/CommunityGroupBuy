# 基于SpringBoot+Vue的社区团购拼单系统

![Spring Boot](https://img.shields.io/badge/-Spring%20Boot-6DB33F?style=flat-square&logo=spring-boot&logoColor=white) ![Vue3](https://img.shields.io/badge/-Vue3-grey?style=flat-square) ![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![MyBatis](https://img.shields.io/badge/-MyBatis-000000?style=flat-square&logo=mybatis&logoColor=white) 

## 项目介绍

本系统是一款面向社区居民与平台运营管理员的数字化社区团购拼单平台，针对传统微信群接龙信息分散、拼单进度不透明、成团统计依赖人工、到站取货核销易出错及多站点商品库存难统一调度等痛点，将拼单集市、邻里拼团广场、自提驿站履约、6位核销码自提、晒单评价互动与ECharts经营分析整合到前后端分离工程中，构建“商品选品—发起/参团—满员成团—凭码自提—晒单反馈”的完整闭环。

系统采用 Spring Boot 2.7 + MyBatis-Plus + MySQL 与 Vue 3 + TypeScript + Element Plus 架构，通过 JWT 与路由守卫严格隔离社区居民（USER）与运营管理员（ADMIN）权限：居民可发起或加入同小区拼单并防重复参团，满员或直购自动发放6位自提核销码，取消或退款自动回退库存；管理端支持手动成团、关闭拼团、快验核销与数据看板统计，适合作为毕设与课设参考。

## 主要功能模块

- **统一认证与角色隔离**：支持居民自助注册、演示账号快捷填充登录与双端分流，基于 JWT 无状态令牌与路由守卫隔离居民前台与运营后台
- **拼单集市与多维检索**：首屏展示邻里实时热拼团与社区公告滚动条，支持商品名称/产地模糊搜索、分类胶囊筛选及三阶价格对比卡片
- **商品详情与下单模式**：展示规格库存、平均评分与正在进行的邻里团，支持48小时有效期发起拼单、一键参团（防重复参团）及单独直购
- **邻里拼团广场与进度追踪**：支持按自提站点筛选全部拼单中活动，实时展示成团进度条与参团成员头像，并在我的拼单记录追踪成团状态
- **自提站点与默认驿站绑定**：展示各社区驿站门店图、服务小区、地址、团长联系方式与营业时间，支持居民一键设为默认自提点并在下单时预选
- **我的订单与6位核销码自提**：按全部/待成团/待自提/已核销/已取消分类管理订单，满员成团或直购高亮展示6位自提核销码，取消自动回退库存
- **已核销订单晒单评价**：仅限本人已核销且未评价订单提交1-5星评分、文字体验及本地晒单图片，展示于商品详情页并支持管理员官方回复
- **社区公告与个人中心**：按拼单活动、自提通知与新品到站分类检索置顶公告并弹窗阅读全文；支持修改头像、小区楼栋、默认站点及账号密码
- **ECharts 经营数据看板**：实时统计累计交易总额、待核销订单、拼单成团率及商品驿站数，以柱折双轴图、品类环形图与站点/热销排行辅助决策
- **团购商品与站点供应管理**：支持商品分类维护、商品主图上传与三阶定价库存设置及上下架切换，同时管理自提站点营业状态与团长佣金比例
- **拼单履约干预与快验核销**：管理端支持对拼单中活动执行手动成团或关闭拼团并联动退款退库存，顶部凭6位核销码快验完成到站自提核销
- **社区治理与用户权限管控**：支持晒单评价图预览与回复删除、社区公告封面上传及置顶发布/草稿切换，以及社区用户启停与角色权限管理

## 技术架构

- **后端**：Spring Boot 2.7 + MyBatis-Plus + JWT + Hutool
- **前端**：Vue 3 + TypeScript + Vue Router + Pinia + Element Plus + Vite + ECharts
- **数据库**：MySQL 8.0

<!-- screenshots-start -->
## 系统截图

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E7%99%BB%E5%BD%95%E9%A1%B5%E9%9D%A2.png" alt="登录页面" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E6%8B%BC%E5%8D%95%E9%9B%86%E5%B8%82%E9%A6%96%E9%A1%B5.png" alt="拼单集市首页" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E9%82%BB%E9%87%8C%E6%8B%BC%E5%9B%A2%E5%B9%BF%E5%9C%BA.png" alt="邻里拼团广场" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E6%88%91%E7%9A%84%E8%AE%A2%E5%8D%95.png" alt="我的订单" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E7%AE%A1%E7%90%86%E5%91%98%E4%BB%AA%E8%A1%A8%E7%9B%98.png" alt="管理员仪表盘" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E5%9B%A2%E8%B4%AD%E5%95%86%E5%93%81%E7%AE%A1%E7%90%86.png" alt="团购商品管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E6%8B%BC%E5%8D%95%E8%AE%B0%E5%BD%95%E7%AE%A1%E7%90%86.png" alt="拼单记录管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E8%AE%A2%E5%8D%95%E6%A0%B8%E9%94%80%E7%AE%A1%E7%90%86.png" alt="订单核销管理" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E8%AE%BA%E6%96%87%E5%9B%BE1.png" alt="论文图1" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/%E8%AE%BA%E6%96%87%E5%9B%BE2.png" alt="论文图2" width="600" />

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/AutoUpload/screenshots/communitygroupbuy/UML%E5%9B%BE%E5%88%97%E8%A1%A8.png" alt="UML图列表" width="600" />

<!-- screenshots-end -->

---

## 接毕业设计和论文

### 作者微信：vvsgxmn  (支持修改、 部署调试、 支持代做毕设)

### 接网站建设、小程序

### 选题+开题报告+任务书+程序定制+安装调试+论文+答辩ppt 都可以做

### 购买地址：[https://www.vvxx.love](https://www.vvxx.love)（vv毕设网）

### 支持 **一键生成 UML 图**：上传项目压缩包即可自动产出功能模块图、用例图、流程图、E-R 图、时序图等全套毕设图表。

### 提供 **免费配套软件下载 + 安装说明 + 部署教程**

![vv毕设网 - 一键画图](https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/uml-draw.png)

<img src="https://fanhua-yingcai.oss-cn-shanghai.aliyuncs.com/image-20260825133349317.png" alt="image-20260825133349317" />

⚠️ Bug添加微信**免费修复**，免费修复。其他平台的私信一律不管（微信方便发送文件）
