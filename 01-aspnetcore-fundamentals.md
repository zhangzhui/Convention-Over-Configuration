# ASP.NET Core 基础知识

> 适用对象：初学者入门 & 中级开发者参考  
> 官方文档：[ASP.NET Core 基础知识概述](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/?view=aspnetcore-9.0)

---

## 目录

1. [Program.cs 入口](#1-programcs-入口)
2. [依赖注入（DI）](#2-依赖注入di)
3. [中间件管道](#3-中间件管道)
4. [Host 主机](#4-host-主机)
5. [路由](#5-路由)
6. [配置](#6-配置)
7. [日志记录](#7-日志记录)
8. [环境区分](#8-环境区分)

---

## 1. Program.cs 入口

从 .NET 6 起，ASP.NET Core 使用**顶级语句**，`Program.cs` 是应用的唯一入口。

```csharp
var builder = WebApplication.CreateBuilder(args);

// 1. 注册服务（DI 容器）
builder.Services.AddControllers();
builder.Services.AddScoped<IUserService, UserService>();

var app = builder.Build();

// 2. 配置中间件管道
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();

app.Run();
```

**约定要点：**
- `builder.Services` 阶段只能注册服务，不能使用服务
- `app.Use*` 的注册顺序决定了中间件的执行顺序
- `app.Run()` 是阻塞调用，启动 HTTP 监听

📖 [官方文档：Program.cs](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/?view=aspnetcore-9.0#programcs)

---

## 2. 依赖注入（DI）

ASP.NET Core 内置 IoC 容器，所有服务通过**构造函数注入**自动解析。

### 2.1 服务注册

```csharp
// 三种生命周期
services.AddSingleton<IEmailService, EmailService>();   // 全局唯一实例
services.AddScoped<IUserRepository, UserRepository>();   // 每个 HTTP 请求一个实例
services.AddTransient<IOrderService, OrderService>();    // 每次注入创建新实例
```

### 2.2 生命周期说明

| 生命周期 | 实例范围 | 适用场景 |
|---|---|---|
| `Singleton` | 整个应用 | 配置类、缓存、无状态服务 |
| `Scoped` | 每个请求 | 数据库上下文（DbContext）、业务服务 |
| `Transient` | 每次注入 | 轻量级、无状态的工具类 |

> ⚠️ **注意**：不要在 `Singleton` 服务中注入 `Scoped` 服务，会导致"Captive Dependency"问题。

### 2.3 构造函数注入

```csharp
public class UserService : IUserService
{
    private readonly IUserRepository _repo;
    private readonly ILogger<UserService> _logger;

    // 框架自动解析并注入依赖
    public UserService(IUserRepository repo, ILogger<UserService> logger)
    {
        _repo = repo;
        _logger = logger;
    }
}
```

📖 [官方文档：依赖关系注入](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-9.0)

---

## 3. 中间件管道

中间件是处理 HTTP 请求和响应的组件，按**注册顺序**依次执行，形成管道。

### 3.1 标准中间件顺序（约定）

```csharp
// ⚠️ 顺序不能随意调换，这是约定
app.UseExceptionHandler("/error");    // 1. 全局异常处理（最外层）
app.UseHttpsRedirection();            // 2. HTTPS 重定向
app.UseStaticFiles();                 // 3. 静态文件（短路，不进入后续）
app.UseRouting();                     // 4. 路由解析
app.UseCors();                        // 5. 跨域（在认证之前）
app.UseAuthentication();              // 6. 认证（必须在授权之前）
app.UseAuthorization();               // 7. 授权
app.MapControllers();                 // 8. 端点映射
```

### 3.2 自定义中间件

```csharp
// 方式一：Lambda 中间件（简单场景）
app.Use(async (context, next) =>
{
    // 请求前处理
    Console.WriteLine($"Request: {context.Request.Path}");
    await next(context);   // 调用下一个中间件
    // 响应后处理
    Console.WriteLine($"Response: {context.Response.StatusCode}");
});

// 方式二：类中间件（推荐，可复用）
public class RequestLoggingMiddleware
{
    private readonly RequestDelegate _next;
    public RequestLoggingMiddleware(RequestDelegate next) => _next = next;

    public async Task InvokeAsync(HttpContext context)
    {
        Console.WriteLine($"Request: {context.Request.Path}");
        await _next(context);
        Console.WriteLine($"Response: {context.Response.StatusCode}");
    }
}
// 注册：app.UseMiddleware<RequestLoggingMiddleware>();
```

📖 [官方文档：中间件](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/middleware/?view=aspnetcore-9.0)

---

## 4. Host 主机

Host 负责管理应用的**生命周期**、**依赖注入**、**配置**和**日志**。

```csharp
// WebApplication.CreateBuilder 创建 WebApplicationBuilder
// 内部会自动配置：
// - Kestrel Web 服务器
// - 从 appsettings.json 加载配置
// - 日志提供程序（Console、Debug、EventSource）
// - 依赖注入容器

var builder = WebApplication.CreateBuilder(args);
```

### 4.1 通用主机 vs Web 主机

| 类型 | 用途 |
|---|---|
| `WebApplication` | Web 应用（HTTP 服务） |
| `Host.CreateDefaultBuilder` | 后台服务、Worker Service |

📖 [官方文档：.NET 通用主机](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/host/generic-host?view=aspnetcore-9.0)

---

## 5. 路由

路由负责将 HTTP 请求映射到对应的处理程序。

```csharp
// 特性路由（推荐用于 API）
[ApiController]
[Route("api/[controller]")]   // [controller] 自动替换为控制器名
public class UsersController : ControllerBase
{
    [HttpGet]                  // GET api/users
    [HttpGet("{id:int}")]      // GET api/users/1（带类型约束）
    [HttpPost]                 // POST api/users
    [HttpPut("{id}")]          // PUT api/users/1
    [HttpDelete("{id}")]       // DELETE api/users/1
}
```

📖 [官方文档：ASP.NET Core 中的路由](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/routing?view=aspnetcore-9.0)

---

## 6. 配置

ASP.NET Core 使用分层配置系统，支持多种来源。

```csharp
// 读取配置
var connectionString = builder.Configuration.GetConnectionString("Default");
var port = builder.Configuration.GetValue<int>("AppSettings:Port");

// appsettings.json 结构：
// {
//   "ConnectionStrings": { "Default": "Server=..." },
//   "AppSettings": { "Port": 5000 }
// }
```

📖 [官方文档：ASP.NET Core 中的配置](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0)

---

## 7. 日志记录

通过 `ILogger<T>` 注入使用，`T` 作为日志分类名。

```csharp
public class UserService
{
    private readonly ILogger<UserService> _logger;

    public UserService(ILogger<UserService> logger) => _logger = logger;

    public async Task<User> GetUserAsync(int id)
    {
        _logger.LogInformation("查询用户 {UserId}", id);   // 结构化日志
        try
        {
            return await _repo.FindAsync(id);
        }
        catch (Exception ex)
        {
            _logger.LogError(ex, "查询用户 {UserId} 失败", id);
            throw;
        }
    }
}
```

### 日志级别（从低到高）

| 级别 | 方法 | 用途 |
|---|---|---|
| Trace | `LogTrace` | 最详细的诊断信息 |
| Debug | `LogDebug` | 调试信息 |
| Information | `LogInformation` | 正常流程信息 |
| Warning | `LogWarning` | 异常但可恢复的情况 |
| Error | `LogError` | 错误，需要关注 |
| Critical | `LogCritical` | 致命错误，系统崩溃 |

📖 [官方文档：.NET 中的日志记录](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/logging/?view=aspnetcore-9.0)

---

## 8. 环境区分

通过 `ASPNETCORE_ENVIRONMENT` 环境变量区分运行环境。

```csharp
// 读取当前环境
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();  // 开发环境显示详细错误
}
else
{
    app.UseExceptionHandler("/error");  // 生产环境友好错误页
}
```

### 配置文件加载顺序

```
appsettings.json
  ↓ 被覆盖
appsettings.Development.json   （开发环境）
appsettings.Staging.json       （预发布环境）
appsettings.Production.json    （生产环境）
  ↓ 被覆盖
环境变量
  ↓ 被覆盖
命令行参数                      （优先级最高）
```

📖 [官方文档：在 ASP.NET Core 中使用多个环境](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/environments?view=aspnetcore-9.0)
