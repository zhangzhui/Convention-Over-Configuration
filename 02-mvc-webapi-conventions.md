# MVC / Web API 约定

> 适用对象：初学者入门 & 中级开发者参考  
> 官方文档：[ASP.NET Core MVC 概述](https://learn.microsoft.com/zh-cn/aspnet/core/mvc/overview?view=aspnetcore-9.0)

---

## 目录

1. [MVC 模式概述](#1-mvc-模式概述)
2. [控制器路由约定](#2-控制器路由约定)
3. [模型绑定](#3-模型绑定)
4. [ApiController 约定](#4-apicontroller-约定)
5. [Minimal API](#5-minimal-api)
6. [过滤器（Filters）](#6-过滤器filters)
7. [模型验证](#7-模型验证)

---

## 1. MVC 模式概述

ASP.NET Core MVC 将应用分为三层：

| 层 | 职责 | 示例 |
|---|---|---|
| **Model（模型）** | 数据和业务逻辑 | `User`, `Order`, `IUserService` |
| **View（视图）** | 用户界面（Razor 页面） | `.cshtml` 文件 |
| **Controller（控制器）** | 处理请求，协调 Model 和 View | `UsersController` |

> 对于纯 Web API（前后端分离），通常只用 **Model + Controller**，不需要 View。

📖 [官方文档：ASP.NET Core MVC 概述](https://learn.microsoft.com/zh-cn/aspnet/core/mvc/overview?view=aspnetcore-9.0)

---

## 2. 控制器路由约定

### 2.1 特性路由（推荐用于 API）

```csharp
[ApiController]
[Route("api/[controller]")]   // [controller] 自动替换为 "users"（去掉 Controller 后缀）
public class UsersController : ControllerBase
{
    // GET api/users
    [HttpGet]
    public IActionResult GetAll() => Ok(_service.GetAll());

    // GET api/users/5
    [HttpGet("{id:int}")]
    public IActionResult GetById(int id) => Ok(_service.GetById(id));

    // POST api/users
    [HttpPost]
    public IActionResult Create([FromBody] CreateUserDto dto) { ... }

    // PUT api/users/5
    [HttpPut("{id}")]
    public IActionResult Update(int id, [FromBody] UpdateUserDto dto) { ... }

    // DELETE api/users/5
    [HttpDelete("{id}")]
    public IActionResult Delete(int id) { ... }
}
```

### 2.2 路由约束

```csharp
[HttpGet("{id:int}")]          // id 必须是整数
[HttpGet("{name:alpha}")]      // name 只能包含字母
[HttpGet("{id:int:min(1)}")]   // id 必须是大于等于 1 的整数
[HttpGet("{date:datetime}")]   // date 必须是日期格式
[HttpGet("{id:guid}")]         // id 必须是 GUID 格式
```

### 2.3 路由命名与链接生成

```csharp
[HttpGet("{id}", Name = "GetUser")]   // 命名路由
public IActionResult GetById(int id) { ... }

[HttpPost]
public IActionResult Create(CreateUserDto dto)
{
    var user = _service.Create(dto);
    // 生成指向 GetUser 路由的 URL
    return CreatedAtRoute("GetUser", new { id = user.Id }, user);
}
```

📖 [官方文档：控制器操作的路由](https://learn.microsoft.com/zh-cn/aspnet/core/mvc/controllers/routing?view=aspnetcore-9.0)

---

## 3. 模型绑定

模型绑定自动将 HTTP 请求数据映射到 Action 方法的参数。

### 3.1 绑定来源

```csharp
public IActionResult Example(
    [FromRoute]  int id,           // 路由参数：/users/{id}
    [FromQuery]  int page = 1,     // 查询字符串：?page=2
    [FromBody]   CreateDto dto,    // 请求体（JSON）
    [FromHeader] string token,     // 请求头：Authorization
    [FromForm]   IFormFile file    // 表单数据（文件上传）
)
```

### 3.2 [ApiController] 下的自动推断

使用 `[ApiController]` 特性后，框架会**自动推断**绑定来源，无需显式标注：

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    // 复杂类型 → 自动推断为 [FromBody]
    // 简单类型 → 自动推断为 [FromRoute] 或 [FromQuery]
    [HttpPost]
    public IActionResult Create(CreateUserDto dto)  // 自动 [FromBody]
    { ... }

    [HttpGet("{id}")]
    public IActionResult Get(int id)  // 自动 [FromRoute]
    { ... }
}
```

📖 [官方文档：模型绑定](https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/model-binding?view=aspnetcore-9.0)

---

## 4. ApiController 约定

`[ApiController]` 特性为 Web API 控制器启用一系列约定行为。

```csharp
[ApiController]
[Route("api/[controller]")]
public class UsersController : ControllerBase
{
    // 启用的约定：
    // 1. 自动模型验证（ModelState 无效时自动返回 400）
    // 2. 自动推断参数绑定来源
    // 3. 错误响应使用 ProblemDetails 格式
    // 4. 多部分/表单数据推断
}
```

### 4.1 自动模型验证

```csharp
// 无需手动检查 ModelState.IsValid
// [ApiController] 会自动在模型无效时返回 400 Bad Request

public class CreateUserDto
{
    [Required]
    [StringLength(50)]
    public string Name { get; set; }

    [Required]
    [EmailAddress]
    public string Email { get; set; }
}

[HttpPost]
public IActionResult Create(CreateUserDto dto)
{
    // 如果 dto 验证失败，这里的代码不会执行
    // 框架自动返回 400 + 错误详情
    var user = _service.Create(dto);
    return CreatedAtAction(nameof(GetById), new { id = user.Id }, user);
}
```

### 4.2 标准 HTTP 响应方法

```csharp
return Ok(data);                    // 200 OK
return Created(uri, data);          // 201 Created
return CreatedAtAction(...);        // 201 Created（带 Location 头）
return NoContent();                 // 204 No Content
return BadRequest(errors);          // 400 Bad Request
return Unauthorized();              // 401 Unauthorized
return Forbid();                    // 403 Forbidden
return NotFound();                  // 404 Not Found
return Conflict();                  // 409 Conflict
return StatusCode(500, message);    // 自定义状态码
```

📖 [官方文档：使用 Web API 约定](https://learn.microsoft.com/zh-cn/aspnet/core/web-api/?view=aspnetcore-9.0)

---

## 5. Minimal API

.NET 6+ 引入的轻量级 API 写法，适合微服务和简单 API。

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.Services.AddScoped<IUserService, UserService>();

var app = builder.Build();

// 直接在 Program.cs 定义路由和处理逻辑
app.MapGet("/api/users", (IUserService svc) => svc.GetAll());

app.MapGet("/api/users/{id:int}", (int id, IUserService svc) =>
{
    var user = svc.GetById(id);
    return user is null ? Results.NotFound() : Results.Ok(user);
});

app.MapPost("/api/users", (CreateUserDto dto, IUserService svc) =>
{
    var user = svc.Create(dto);
    return Results.CreatedAtRoute("GetUser", new { id = user.Id }, user);
});

app.MapPut("/api/users/{id}", (int id, UpdateUserDto dto, IUserService svc) =>
{
    svc.Update(id, dto);
    return Results.NoContent();
});

app.MapDelete("/api/users/{id}", (int id, IUserService svc) =>
{
    svc.Delete(id);
    return Results.NoContent();
});

app.Run();
```

### 5.1 Minimal API 分组（.NET 7+）

```csharp
// 使用 RouteGroupBuilder 组织路由
var users = app.MapGroup("/api/users").RequireAuthorization();

users.MapGet("/", (IUserService svc) => svc.GetAll());
users.MapGet("/{id}", (int id, IUserService svc) => svc.GetById(id));
users.MapPost("/", (CreateUserDto dto, IUserService svc) => svc.Create(dto));
```

📖 [官方文档：Minimal API 概述](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/minimal-apis/overview?view=aspnetcore-9.0)

---

## 6. 过滤器（Filters）

过滤器在 Action 执行的不同阶段插入自定义逻辑。

### 6.1 过滤器类型

| 过滤器类型 | 执行时机 | 常见用途 |
|---|---|---|
| `IAuthorizationFilter` | 最先执行 | 自定义授权逻辑 |
| `IResourceFilter` | 授权后 | 缓存、短路请求 |
| `IActionFilter` | Action 前后 | 日志、参数处理 |
| `IExceptionFilter` | 异常发生时 | 统一异常处理 |
| `IResultFilter` | 结果执行前后 | 响应格式化 |

### 6.2 自定义 Action 过滤器

```csharp
public class LogActionFilter : IActionFilter
{
    private readonly ILogger<LogActionFilter> _logger;
    public LogActionFilter(ILogger<LogActionFilter> logger) => _logger = logger;

    public void OnActionExecuting(ActionExecutingContext context)
    {
        _logger.LogInformation("执行 Action: {Action}", context.ActionDescriptor.DisplayName);
    }

    public void OnActionExecuted(ActionExecutedContext context)
    {
        _logger.LogInformation("Action 执行完成，耗时: {Elapsed}ms", ...);
    }
}

// 注册为全局过滤器
services.AddControllers(options =>
{
    options.Filters.Add<LogActionFilter>();
});

// 或在控制器/Action 上使用特性
[ServiceFilter(typeof(LogActionFilter))]
public class UsersController : ControllerBase { ... }
```

---

## 7. 模型验证

使用数据注解（Data Annotations）声明式验证模型。

### 7.1 常用验证特性

```csharp
public class CreateUserDto
{
    [Required(ErrorMessage = "姓名不能为空")]
    [StringLength(50, MinimumLength = 2, ErrorMessage = "姓名长度为 2-50 个字符")]
    public string Name { get; set; }

    [Required]
    [EmailAddress(ErrorMessage = "邮箱格式不正确")]
    public string Email { get; set; }

    [Required]
    [Range(18, 120, ErrorMessage = "年龄必须在 18-120 之间")]
    public int Age { get; set; }

    [Phone]
    public string PhoneNumber { get; set; }

    [Url]
    public string Website { get; set; }

    [RegularExpression(@"^\d{6}$", ErrorMessage = "邮政编码必须是 6 位数字")]
    public string PostalCode { get; set; }
}
```

### 7.2 自定义验证特性

```csharp
public class FutureDateAttribute : ValidationAttribute
{
    protected override ValidationResult IsValid(object value, ValidationContext context)
    {
        if (value is DateTime date && date > DateTime.Now)
            return ValidationResult.Success;

        return new ValidationResult("日期必须是未来的时间");
    }
}

// 使用
[FutureDate]
public DateTime ScheduledAt { get; set; }
```

📖 [官方文档：模型验证](https://learn.microsoft.com/zh-cn/aspnet/core/mvc/models/validation?view=aspnetcore-9.0)
