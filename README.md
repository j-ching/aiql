# AIQL

以统一语义层为核心的 AI 数据分析平台，面向数据开发和数据分析师，规划支持语义资产管理、找数据、自然语言生成 SQL 和计算平台任务提交。

当前已建立 Maven 多模块工程和应用运行配置，业务功能尚未实现。

## 模块结构

| 模块 | 职责 | 项目内直接依赖 |
| --- | --- | --- |
| `aiql-app` | Spring Boot 启动、HTTP 接口、认证及运行配置 | agent、semantic、model、execution |
| `aiql-semantic` | 语义资产、导入、版本、检索与依赖解析 | model |
| `aiql-model` | 模型配置、供应商适配、生成与 embedding 调用 | 无 |
| `aiql-agent` | 会话、口径澄清、语义工具编排与 SQL 生成 | semantic、model |
| `aiql-execution` | 计算引擎适配、执行前校验、任务与结果管理 | 无 |

根项目负责聚合构建及版本管理；只有 `aiql-app` 生成可执行 Spring Boot JAR，其余模块为普通库 JAR。项目仍作为一个应用部署。

每个业务模块自行维护实体、业务逻辑和 Repository，通过明确的接口交互，不跨模块直接操作对方的 Repository。暂不拆分 `common` 或统一 `dao` 模块。
库模块目前仅有职责包声明；后续实现功能时再引入各自需要的框架依赖。现有 Web、Security、JPA 和数据库运行依赖由 `aiql-app` 装配。

## 构建与运行

需要 JDK 25 和 Maven，在项目根目录运行：

```sh
mvn clean verify
```

自动化测试使用独立的进程内 H2 数据库和临时 SQLite 文件来验证应用装配与数据库连接。

本地用 SQLite 测试时，在项目根目录启动应用，默认连接当前目录的 `aiql.db`：

```sh
java -jar aiql-app/target/aiql-app-0.0.1-SNAPSHOT.jar --spring.profiles.active=sqlite
```

使用默认的 PostgreSQL 配置时，先准备数据库并设置 `DB_PASSWORD`，再启动应用：

```sh
java -jar aiql-app/target/aiql-app-0.0.1-SNAPSHOT.jar
```

默认端口为 `8080`，默认数据库为 `localhost:5432/aiql`，默认用户名为 `aiql`。
更多环境变量及 IDE 启动方式见 [启动配置](docs/README.md)。

## 设计资料

- [需求与设计讨论记录](docs/specs/2026-10-26-ai-data-analysis-platform-design.md)
- [五模块重构计划与验证记录](docs/plans/2026-11-11-maven-modules.md)
