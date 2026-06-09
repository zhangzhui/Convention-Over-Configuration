# .NET Core 约定优于配置 — 学习文档索引

> 适用对象：初学者入门 & 中级开发者参考  
> 基于 ASP.NET Core 9.0 / EF Core 9.0  
> 官方文档主页：[learn.microsoft.com/zh-cn/aspnet/core](https://learn.microsoft.com/zh-cn/aspnet/core/?view=aspnetcore-9.0)

---

## 什么是「约定优于配置」？

「约定优于配置」（Convention over Configuration）是一种软件设计范式：

> **框架预设了大量合理的默认行为，开发者只需在偏离默认行为时才需要显式配置。**

.NET Core 在各个层面都大量应用了这一理念，让你在 80% 的常见场景下**零配置**即可运行，剩余 20% 的特殊需求通过**特性标注**或 **Fluent API** 显式覆盖。

---

## 📚 文档目录

| # | 文档 | 内容概述 | 适合人群 |
|---|---|---|---|
| 1 | [ASP.NET Core 基础](./01-aspnetcore-fundamentals.md) | Program.cs、依赖注入、中间件、路由、配置、日志、环境区分 | 初学者 |
| 2 | [MVC / Web API 约定](./02-mvc-webapi-conventions.md) | 控制器路由、模型绑定、ApiController 约定、Minimal API、过滤器、模型验证 | 初学者 ~ 中级 |
| 3 | [EF Core 约定](./03-efcore-conventions.md) | 建模约定、表列约定、关系约定、主键、Migration 迁移、Fluent API | 初学者 ~ 中级 |
| 4 | [Identity / 认证授权](./04-identity-auth.md) | ASP.NET Core Identity、JWT 认证、角色授权、策略授权、IdentityServer | 中级 |
| 5 | [配置与选项模式](./05-configuration-options.md) | 配置提供程序、读取配置、选项模式、用户机密、环境变量 | 初学者 ~ 中级 |

---

## 🗺️ 学习路径建议

### 初学者路径

```
1. ASP.NET Core 基础（了解框架整体结构）
   ↓
2. MVC / Web API 约定（学会写 API）
   ↓
3. EF Core 约定（学会操作数据库）
   ↓
4. 配置与选项模式（学会管理配置）
   ↓
5. Identity / 认证授权（学会保护 API）
```

### 中级开发者查阅

- 需要了解**路由约定**？→ [MVC / Web API 约定 §2](./02-mvc-webapi-conventions.md#2-控制器路由约定)
- 需要了解 **EF Core Migration**？→ [EF Core 约定 §6](./03-efcore-conventions.md#6-migration-数据库迁移)
- 需要实现 **JWT 认证**？→ [Identity / 认证授权 §3](./04-identity-auth.md#3-jwt-认证)
- 需要了解**选项模式**？→ [配置与选项模式 §4](./05-configuration-options.md#4-选项模式options-pattern)
- 需要了解**中间件顺序**？→ [ASP.NET Core 基础 §3](./01-aspnetcore-fundamentals.md#3-中间件管道)

---

## 🔗 官方文档快速链接

### ASP.NET Core

| 主题 | 链接 |
|---|---|
| 基础知识概述 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/?view=aspnetcore-9.0 |
| 依赖注入 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-9.0 |
| 中间件 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/middleware/?view=aspnetcore-9.0 |
| 路由 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/routing?view=aspnetcore-9.0 |
| 配置系统 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0 |
| 日志记录 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/logging/?view=aspnetcore-9.0 |
| 多环境 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/environments?view=aspnetcore-9.0 |

### MVC / Web API

| 主题 | 链接 |
|---|---|
| MVC 概述 | https://learn.microsoft.com/zh-cn/aspnet/core/mvc/overview?view=aspnetcore-9.0 |
| 控制器路由 | https://learn.microsoft.com/zh-cn/aspnet/core/mvc/controllers/routing?view=aspnetcore-9.0 |
| 模型绑定 | https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/model-binding?view=aspnetcore-9.0 |
| ApiController 约定 | https://learn.microsoft.com/zh-cn/aspnet/core/web-api/?view=aspnetcore-9.0 |
| Minimal API | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/minimal-apis/overview?view=aspnetcore-9.0 |
| 模型验证 | https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/validation?view=aspnetcore-9.0 |

### EF Core

| 主题 | 链接 |
|---|---|
| EF Core 概述 | https://learn.microsoft.com/zh-cn/ef/core/ |
| 建模约定 | https://learn.microsoft.com/zh-cn/ef/core/modeling/conventions |
| 实体类型 | https://learn.microsoft.com/zh-cn/ef/core/modeling/entity-types |
| 关系 | https://learn.microsoft.com/zh-cn/ef/core/modeling/relationships |
| 键（主键） | https://learn.microsoft.com/zh-cn/ef/core/modeling/keys |
| Migration 迁移 | https://learn.microsoft.com/zh-cn/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli |
| 批量配置 | https://learn.microsoft.com/zh-cn/ef/core/modeling/bulk-configuration |

### Identity / 认证授权

| 主题 | 链接 |
|---|---|
| ASP.NET Core Identity | https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/identity?view=aspnetcore-9.0 |
| JWT 认证 | https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/jwt-authn?view=aspnetcore-9.0 |
| 基于角色的授权 | https://learn.microsoft.com/zh-cn/aspnet/core/security/authorization/roles?view=aspnetcore-9.0 |
| 基于策略的授权 | https://learn.microsoft.com/zh-cn/aspnet/core/security/authorization/policies?view=aspnetcore-9.0 |
| API 授权 | https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/identity-api-authorization?view=aspnetcore-9.0 |

### 配置与选项

| 主题 | 链接 |
|---|---|
| 配置系统 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0 |
| 选项模式 | https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/options?view=aspnetcore-9.0 |
| 用户机密 | https://learn.microsoft.com/zh-cn/aspnet/core/security/app-secrets?view=aspnetcore-9.0 |

---

## 📖 延伸阅读

- [.NET 架构指南（微服务/DDD）](https://learn.microsoft.com/zh-cn/dotnet/architecture/)
- [ASP.NET Core 性能最佳实践](https://learn.microsoft.com/zh-cn/aspnet/core/performance/performance-best-practices?view=aspnetcore-9.0)
- [ASP.NET Core 安全性概述](https://learn.microsoft.com/zh-cn/aspnet/core/security/?view=aspnetcore-9.0)
