# Davinci 项目结构与技术栈分析

## 项目概述
Davinci 是一个 DVAAS（Data Visualization as a Service）平台解决方案，面向业务人员/数据工程师/数据分析师/数据科学家，致力于提供一站式数据可视化解决方案。

## 项目结构
```
/workspace/
├── assembly/              # 项目打包装配模块
├── bin/                   # 启动脚本和数据库脚本
├── config/                # 配置文件目录
├── davinci-ui/            # 前端构建后的静态资源
├── docs/                  # 项目文档
├── lib/                   # 外部依赖库
├── server/                # 后端服务模块
├── webapp/                # 前端应用源码
└── ...
```

## 技术栈分析

### 后端技术栈
- **编程语言**: Java 8
- **框架**: Spring Boot 2.0.4.RELEASE
- **持久层**: MyBatis + MyBatis-Spring-Boot-Starter
- **数据库**: MySQL (默认) + 支持多种 JDBC 数据源
- **缓存**: Redis, Caffeine
- **安全**: JWT, JBCrypt, Spring Security
- **API文档**: Swagger2
- **任务调度**: Quartz
- **数据处理**: Apache POI, Commons CSV, Fastjson
- **搜索引擎**: Elasticsearch 5.1.2
- **消息队列**: Apache Kafka
- **其他**: Lombok, Apache Commons, HttpComponents

### 前端技术栈
- **编程语言**: JavaScript/TypeScript
- **框架**: React 16.8.6
- **状态管理**: Redux + Redux-Saga
- **UI组件库**: Ant Design 3.26.x
- **图表库**: ECharts 4.2.x + ECharts WordCloud
- **路由**: React Router
- **构建工具**: Webpack 4, Babel 7
- **测试**: Jest, Enzyme
- **其他**: CodeMirror, html2canvas, Three.js

### 数据库
- **主数据库**: MySQL
- **支持的数据源**: 
  - 文件: CSV
  - JDBC数据源: MySQL, Oracle, SQL Server, ClickHouse, H2, Phoenix, MongoDB, Presto, Cassandra, Kylin 等

### 部署与运维
- **构建工具**: Maven
- **打包方式**: Spring Boot Fat JAR
- **启动脚本**: Shell/Batch 脚本
- **配置管理**: application.yml
- **缓存策略**: Redis, Caffeine
- **日志**: Logback

## 核心功能模块
1. **数据源管理**: 支持多种 JDBC 数据源和 CSV 文件
2. **数据视图**: SQL 编辑器、数据模型设计
3. **可视化组件**: 拖拽式组件生成、多种图表类型
4. **仪表板**: 自动布局、组件联动、过滤器
5. **大屏展示**: 自由布局、图层管理、自适应
6. **用户权限**: 多租户、细粒度权限控制、LDAP 认证
7. **集成能力**: URL 嵌入、JS 集成、API 接口

## 项目特点
- **前后端分离**: 前端 React + 后端 Spring Boot
- **微服务架构**: 模块化设计，易于扩展
- **插件化**: 支持第三方系统集成
- **安全**: JWT + 细粒度权限控制
- **可扩展**: 支持多种数据源和可视化组件