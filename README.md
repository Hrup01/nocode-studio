# NoCode Studio

> 个人学习与二次开发项目，维护者：Hrup  
> 本仓库用于沉淀 AI 零代码应用生成平台的工程实践、架构理解和简历展示材料。

## 项目简介

NoCode Studio 是一个面向 AI 应用生成场景的全栈项目。用户输入自然语言需求后，系统通过大模型能力分析生成策略，自动生成可运行的网页应用代码，并支持应用预览、编辑、部署、管理和监控。

项目重点不只是调用 AI 接口，而是围绕真实业务链路完成后端架构、前端交互、AI 工作流、缓存、存储、权限、监控等能力的整合，适合作为 Java 后端 / AI 应用开发方向的综合项目。

## 核心能力

- AI 代码生成：根据用户需求生成 HTML 或多文件项目代码，支持流式输出生成过程。
- 智能路由：根据需求复杂度选择不同生成策略，提升生成质量和响应效率。
- 应用管理：支持应用创建、查询、编辑、精选、下载和分享。
- 用户体系：支持用户注册、登录、会话管理和角色权限控制。
- 可视化编辑：前端展示生成结果，并支持围绕页面内容继续对话修改。
- 对象存储：支持应用截图、封面图等静态资源上传和访问。
- 系统监控：集成 Actuator、Prometheus、Grafana 相关配置，便于观察服务状态。

## 技术栈

后端：

- Java 21
- Spring Boot 3.5
- MyBatis-Flex
- MySQL
- Redis / Redisson / Spring Session
- LangChain4j
- LangGraph4j
- Caffeine
- Knife4j / OpenAPI
- Selenium / WebDriverManager
- Tencent COS
- Prometheus / Grafana

前端：

- Vue 3
- TypeScript
- Vite
- Pinia
- Vue Router
- Ant Design Vue
- Axios
- Markdown-It / Highlight.js

## 项目结构

```text
.
├── src/                              # 单体版后端服务
├── sql/                              # 数据库脚本
├── grafana/                          # Grafana 配置
├── yu-ai-code-mother-frontend/       # 前端工程
├── yu-ai-code-mother-microservice/   # 微服务拆分版本
├── pom.xml                           # 后端 Maven 配置
└── prometheus.yml                    # Prometheus 配置
```

## 本地运行

### 1. 后端

准备 MySQL、Redis，并按需修改 `src/main/resources/application.yml` 中的数据库、Redis、AI 模型和对象存储配置。

```bash
./mvnw spring-boot:run
```

默认后端地址：

```text
http://localhost:8123/api
```

接口文档：

```text
http://localhost:8123/api/doc.html
```

### 2. 前端

```bash
cd yu-ai-code-mother-frontend
npm install
npm run dev
```

## 简历亮点

- 基于 Spring Boot 3 设计 AI 应用生成平台后端，完成用户、应用、对话历史、代码生成、文件保存等核心模块。
- 接入 LangChain4j 和多模型配置，实现普通对话模型、流式模型、推理模型、路由模型的分工使用。
- 使用 Redis、Caffeine 和 Redisson 处理会话、缓存、分布式能力和高频访问性能优化。
- 结合 MyBatis-Flex 完成数据访问层开发，并通过代码生成器提升实体、Mapper、Service 层开发效率。
- 通过 Selenium 实现网页截图能力，结合对象存储完成生成应用的封面与静态资源管理。
- 使用 Vue 3、TypeScript、Pinia、Ant Design Vue 实现前端应用管理、用户登录注册、生成结果展示等页面。
- 引入 Actuator、Prometheus、Grafana，补充服务健康检查和运行状态观测能力。

## 后续计划

- 重命名包名和前端品牌标识，统一为 NoCode Studio。
- 增加 Docker Compose，一键启动 MySQL、Redis、后端和前端。
- 补充核心接口测试和 AI 代码生成流程测试。
- 增加个人定制功能，例如模板市场、生成历史对比、应用版本管理。
- 优化 README 截图、架构图和在线演示说明。

## 来源说明

本项目基于开源/公开学习项目 `liyupi/yu-ai-code-mother` 进行学习、整理和二次开发，用于个人技术沉淀与简历展示。原项目作者与历史贡献归原作者所有；本仓库中的后续修改、整理、文档和扩展由 Hrup 维护。
