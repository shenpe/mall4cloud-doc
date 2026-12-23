# mall4cloud 多仓库拆分清单

源单仓：https://github.com/shenpe/mall4cloud（commit `2328bbf8284ec6f5b76ee4e4bf78e8b0a63b20d4`）

| 仓库 | 角色 | 入口 | 依赖上游 | 内容 |
|---|---|---|---|---|
| mall4cloud-common-api | LIBRARY | 否 | - | 公共基础库与服务间契约（16 个子模块）：mall4cloud-common 下 common-core 统一响应/异常/分页/工具、common-database 数据源与 MyBatis、common-cache Redis 缓存、common-security 认证鉴权、common-order 订单通用、common-rocketmq 消息封装；mall4cloud-api 下 10 个 api-* 模块定义服务间 OpenFeign 接口与 DTO（api-auth / api-biz / api-rbac / api-leaf / api-product / api-multishop / api-user / api-order / api-search / api-platform）。common-security 与 common-database 反向依赖部分 api-* 模块，两者须同仓构建，故合并为一个基础仓库。 |
| mall4cloud-gateway | ENTRY | 是 | - | Spring Cloud Gateway 统一网关，系统唯一入口。按 Nacos 路由把 /mall4cloud_xxx/** 转发到对应微服务，处理跨域、统一鉴权与接口文档聚合。 |
| mall4cloud-auth | SERVICE | 否 | mall4cloud-common-api | 认证服务：账号登录、验证码、Token 发放与校验。 |
| mall4cloud-rbac | SERVICE | 否 | mall4cloud-common-api | 权限服务：菜单、角色、按钮权限、接口权限。 |
| mall4cloud-leaf | SERVICE | 否 | mall4cloud-common-api | 分布式 ID 服务（Leaf）：为各业务表提供全局唯一主键。 |
| mall4cloud-platform | SERVICE | 否 | mall4cloud-common-api | 平台端后台业务：平台用户、系统配置、平台运营相关接口。 |
| mall4cloud-multishop | SERVICE | 否 | mall4cloud-common-api | 商家端后台业务：店铺用户、店铺装修、商家运营相关接口。 |
| mall4cloud-product | SERVICE | 否 | mall4cloud-common-api | 商品服务：商品、分类、品牌、SKU、库存。 |
| mall4cloud-user | SERVICE | 否 | mall4cloud-common-api | 用户服务：用户资料、收货地址、行政区域。 |
| mall4cloud-order | SERVICE | 否 | mall4cloud-common-api | 订单服务：订单、订单项、收货地址、发货。 |
| mall4cloud-search | SERVICE | 否 | mall4cloud-common-api | 搜索服务：Elasticsearch 检索与 Canal 消息消费（商品/订单索引同步）。 |
| mall4cloud-payment | SERVICE | 否 | mall4cloud-common-api | 支付服务：支付信息、支付通知与回调。 |
| mall4cloud-biz | SERVICE | 否 | mall4cloud-common-api | 通用业务服务：文件上传、附件管理等。 |
| mall4cloud-frontend-platform | FRONTEND | 否 | mall4cloud-gateway | 平台端管理后台（Vue 3 + Vite + Pinia + Element Plus），通过网关访问平台端接口。 |
| mall4cloud-frontend-multishop | FRONTEND | 否 | mall4cloud-gateway | 商家端管理后台（Vue 3 + Vite + Pinia + Element Plus），通过网关访问商家端接口。 |
| mall4cloud-frontend-uniapp | FRONTEND | 否 | mall4cloud-gateway | 用户端 uni-app（H5 / 微信小程序 / App），通过网关访问用户端接口。 |
| mall4cloud-doc | DOC | 否 | - | 系统文档与数据资产：doc/ 项目文档（架构、环境搭建、二次开发、业务说明）、db/ 数据库初始化脚本（MySQL）、es/ Elasticsearch 索引映射。 |
