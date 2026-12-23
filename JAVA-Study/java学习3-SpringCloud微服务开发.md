[SpringCloud微服务开发](#top)

- 一个微服务只做一件事（单一职责），多个微服务组合才能称之为一个完整的项目或产品。那么多个微服务的就需要来管理，而 SpringCloud 就是统筹这些微服务的大管家。它是一系列有序框架的集合，简单易懂、易部署易维护的分布式系统开发工具包
- 项目结构: 一个完整的项目，微服务架构一般包括下面这些服务：
  - 注册中心（常用的框架 Nacos、Eureka）
  - 统一网关（常用的框架 Gateway、Zuul）
  - 认证中心（常用技术实现方案 Jwt、OAuth）
  - 分布式事务（常用的框架 Txlcn、Seata）
  - 文件服务
  - 业务服务

![SpringCloud微服务](./images/SpringCloud微服务.png)

```
├── 📂 gateway/
│    └── 📂 gateway-admin/    - React app, imports ui and utils
│         ├── 📂 src/
│         │    ├── 📂 main/
│         │    │    ├── 📂 db/                                         - 项目初始化数据库脚本
│         │    │    ├── 📂 docker/                                     - Docker 配置文件目录，将微服务打包为 docker 镜像（image）
│         │    │    │    └── 📄 Dockerfile
│         │    │    ├── 📂 java/com/springboot/cloud/gateway/admin/
│         │    │    │    ├── 📂 config/                               - 项目配置信息目录，包括数据库配置，消息转化配置等
│         │    │    │    ├── 📂 dao/                                  - 数据库操作目录，主要对底层数据进行增删查改
│         │    │    │    ├── 📂 enitity/                              - 项目实体类目录
│         │    │    │    ├── 📂 events/
│         │    │    │    ├── 📂 exception/
│         │    │    │    ├── 📂 rest/                                 - 微服务控制器目录，也就是对外提供的接口
│         │    │    │    ├── 📂 service/                              - 微服务业务层目录
│         │    │    │    └── 📄 GatewayAdminApplication.java          - 微服务 SpringBoot 入口类
│         │    │    └── 📂 resources/                                 - 项目配置文件目录
│         │    │         ├── 🍞 application.yml                       - 主要配置 rabbitmq，redis， mysql 的连接信息
│         │    │         └── 🍞 bootstrap.yml                         - 主要配置服务基本信息（端口，服务名称），注册中心地址
│         │    └── 📂 test/
│         └── 📄 pom.xml
├── 📂 gateway-web/
├── 📄 pom.xml
```

- https://github.com/zhoutaoo/SpringCloud
- 框架源码： https://github.com/opensabre/opensabre-framework
- 在线文档： https://opensabre.github.io/docs
- [这23个优秀的SpringBoot/SpringCloud开源项目快收藏起来吧](https://zhuanlan.zhihu.com/p/447634933)
