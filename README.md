# 综合博客与专栏管理系统

[99源码网 · 项目介绍](https://ym.maptoface.com/archives/51829) · [GitHub](https://github.com/ouyangxiaobai/personal-blog-columns) · [Gitee](https://gitee.com/asdfasdasdfe/personal-blog-columns)

博客按专栏组织文章，提供访客浏览与留言入口。文章和专栏分别由 ArticleController、ColumnController 维护，页面模板按前台、管理端和简历模块分开。

## 原项目运行截图

以下界面来自项目的运行记录，初始化空库后需另行准备本地测试数据。

### 博客首页

![博客首页](docs/1.png)

### 文章阅读

![文章阅读](docs/2.png)

### 留言入口

![留言入口](docs/3.png)

### 后台内容列表

![后台内容列表](docs/4.png)

## 初始化数据库

[SQL 脚本](schema.sql) 包含 12 张表的结构。请从仓库根目录启动 MySQL 客户端，使用独立的空库。

~~~sql
CREATE DATABASE drc CHARACTER SET utf8mb4;
USE drc;
SOURCE schema.sql;
~~~

## 部署应用

在 [主配置](src/main/resources/application.yml) 核对 Redis 地址与认证，当前使用 my 环境。修改 [数据库配置](src/main/resources/application-my.yml)，本地启动 Redis 后使用 BokeApplication 启动应用，默认端口 8050。使用 JDK 8 和 Maven，在项目根目录运行 `mvn spring-boot:run`。 按需配置 Kafka、ActiveMQ。邮件功能使用 BLOG_MAIL_HOST、BLOG_MAIL_PORT、BLOG_MAIL_USER、BLOG_MAIL_PWD、BLOG_MAIL_FROM、BLOG_MAIL_TO 环境变量，演示时关闭外发。

请勿将本机数据库口令提交到仓库。

## 功能检查

添加测试专栏及一篇草稿，发布后检查首页与文章页。更改标题后重新加载，检查列表及缓存是否同步。

## 许可与验证范围

自有代码采用 [MIT](LICENSE) 许可，第三方声明与许可保留。安装步骤根据源码和原目录整理，未完成部署测试。旧版框架仅建议在隔离的本地环境中使用。
