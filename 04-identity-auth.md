# Identity / 认证授权

> 适用对象：初学者入门 & 中级开发者参考  
> 官方文档：[ASP.NET Core Identity 简介](https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/identity?view=aspnetcore-9.0)

---

## 目录

1. [认证 vs 授权](#1-认证-vs-授权)
2. [ASP.NET Core Identity](#2-aspnet-core-identity)
3. [JWT 认证](#3-jwt-认证)
4. [基于角色的授权](#4-基于角色的授权)
5. [基于策略的授权](#5-基于策略的授权)
6. [IdentityServer / Duende](#6-identityserver--duende)

---

## 1. 认证 vs 授权

| 概念 | 说明 | 类比 |
|---|---|---|
| **认证（Authentication）** | 验证"你是谁" | 出示身份证 |
| **授权（Authorization）** | 验证"你能做什么" | 检查权限 |

```
请求 → UseAuthentication()（认证：解析 JWT/Cookie，确定用户身份）
     → UseAuthorization()（授权：检查用户是否有权限访问资源）
     → Controller/Action
```

> ⚠️ **顺序约定**：`UseAuthentication()` 必须在 `UseAuthorization()` 之前注册。

---

## 2. ASP.NET Core Identity

Identity 是 ASP.NET Core 内置的用户管理系统，提供用户注册、登录、角色管理等功能。

### 2.1 安装与配置

```bash
dotnet add package Microsoft.AspNetCore.Identity.EntityFrameworkCore
```

```csharp
// 1. 定义用户类（可扩展）
public class ApplicationUser : IdentityUser
{
    public string FullName { get; set; }
    public DateTime Birthday { get; set; }
}

// 2. DbContext 继承 IdentityDbContext
public class AppDbContext : IdentityDbContext<ApplicationUser>
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }
}

// 3. 注册 Identity 服务
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

builder.Services.AddIdentity<ApplicationUser, IdentityRole>(options =>
{
    // 密码策略（覆盖默认约定）
    options.Password.RequiredLength = 8;
    options.Password.RequireNonAlphanumeric = false;
    // 账户锁定策略
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    // 用户名约定
    options.User.RequireUniqueEmail = true;
})
.AddEntityFrameworkStores<AppDbContext>()
.AddDefaultTokenProviders();
```

### 2.2 Identity 自动创建的数据库表

继承 `IdentityDbContext` 后，执行 Migration 会自动创建以下表：

| 表名 | 说明 |
|---|---|
| `AspNetUsers` | 用户表 |
| `AspNetRoles` | 角色表 |
| `AspNetUserRoles` | 用户-角色关联表 |
| `AspNetUserClaims` | 用户声明表 |
| `AspNetRoleClaims` | 角色声明表 |
| `AspNetUserLogins` | 第三方登录表 |
| `AspNetUserTokens` | 令牌表（密码重置等） |

### 2.3 用户注册与登录

```csharp
[ApiController]
[Route("api/[controller]")]
public class AuthController : ControllerBase
{
    private readonly UserManager<ApplicationUser> _userManager;
    private readonly SignInManager<ApplicationUser> _signInManager;

    public AuthController(
        UserManager<ApplicationUser> userManager,
        SignInManager<ApplicationUser> signInManager)
    {
        _userManager = userManager;
        _signInManager = signInManager;
    }

    // 注册
    [HttpPost("register")]
    public async Task<IActionResult> Register(RegisterDto dto)
    {
        var user = new ApplicationUser
        {
            UserName = dto.Email,
            Email = dto.Email,
            FullName = dto.FullName
        };

        var result = await _userManager.CreateAsync(user, dto.Password);

        if (!result.Succeeded)
            return BadRequest(result.Errors);

        // 分配角色
        await _userManager.AddToRoleAsync(user, "User");

        return Ok("注册成功");
    }

    // 登录
    [HttpPost("login")]
    public async Task<IActionResult> Login(LoginDto dto)
    {
        var result = await _signInManager.PasswordSignInAsync(
            dto.Email, dto.Password,
            isPersistent: false,
            lockoutOnFailure: true);

        if (!result.Succeeded)
            return Unauthorized("用户名或密码错误");

        return Ok("登录成功");
    }
}
```

📖 [官方文档：ASP.NET Core Identity](https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/identity?view=aspnetcore-9.0)

---

## 3. JWT 认证

JWT（JSON Web Token）是无状态认证的标准方案，适合前后端分离和微服务架构。

### 3.1 安装与配置

```bash
dotnet add package Microsoft.AspNetCore.Authentication.JwtBearer
dotnet add package System.IdentityModel.Tokens.Jwt
```

```csharp
// appsettings.json
{
  "Jwt": {
    "Key": "your-super-secret-key-at-least-32-chars",
    "Issuer": "https://yourapp.com",
    "Audience": "https://yourapp.com",
    "ExpiryMinutes": 60
  }
}
```

```csharp
// 注册 JWT 认证
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidateAudience = true,
            ValidateLifetime = true,
            ValidateIssuerSigningKey = true,
            ValidIssuer = builder.Configuration["Jwt:Issuer"],
            ValidAudience = builder.Configuration["Jwt:Audience"],
            IssuerSigningKey = new SymmetricSecurityKey(
                Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]))
        };
    });

builder.Services.AddAuthorization();
```

### 3.2 生成 JWT Token

```csharp
public class JwtService
{
    private readonly IConfiguration _config;
    public JwtService(IConfiguration config) => _config = config;

    public string GenerateToken(ApplicationUser user, IList<string> roles)
    {
        var claims = new List<Claim>
        {
            new Claim(ClaimTypes.NameIdentifier, user.Id),
            new Claim(ClaimTypes.Email, user.Email),
            new Claim(ClaimTypes.Name, user.FullName),
        };

        // 添加角色声明
        foreach (var role in roles)
            claims.Add(new Claim(ClaimTypes.Role, role));

        var key = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(_config["Jwt:Key"]));
        var credentials = new SigningCredentials(key, SecurityAlgorithms.HmacSha256);

        var token = new JwtSecurityToken(
            issuer: _config["Jwt:Issuer"],
            audience: _config["Jwt:Audience"],
            claims: claims,
            expires: DateTime.UtcNow.AddMinutes(
                _config.GetValue<int>("Jwt:ExpiryMinutes")),
            signingCredentials: credentials
        );

        return new JwtSecurityTokenHandler().WriteToken(token);
    }
}
```

### 3.3 保护 API 端点

```csharp
// 要求认证（需要有效 JWT Token）
[Authorize]
[HttpGet("profile")]
public IActionResult GetProfile()
{
    var userId = User.FindFirstValue(ClaimTypes.NameIdentifier);
    var email = User.FindFirstValue(ClaimTypes.Email);
    return Ok(new { userId, email });
}

// 允许匿名访问
[AllowAnonymous]
[HttpPost("login")]
public IActionResult Login(LoginDto dto) { ... }
```

📖 [官方文档：JWT 持有者身份验证](https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/jwt-authn?view=aspnetcore-9.0)

---

## 4. 基于角色的授权

```csharp
// 注册角色
builder.Services.AddIdentity<ApplicationUser, IdentityRole>()
    .AddEntityFrameworkStores<AppDbContext>();

// 初始化角色数据
public static async Task SeedRolesAsync(RoleManager<IdentityRole> roleManager)
{
    string[] roles = { "Admin", "Manager", "User" };
    foreach (var role in roles)
    {
        if (!await roleManager.RoleExistsAsync(role))
            await roleManager.CreateAsync(new IdentityRole(role));
    }
}
```

```csharp
// 控制器/Action 上使用角色授权
[Authorize(Roles = "Admin")]
[HttpDelete("{id}")]
public IActionResult Delete(int id) { ... }

[Authorize(Roles = "Admin,Manager")]   // 多角色（OR 关系）
[HttpGet("reports")]
public IActionResult GetReports() { ... }

// 多个 [Authorize] 特性是 AND 关系
[Authorize(Roles = "Admin")]
[Authorize(Roles = "Manager")]   // 必须同时是 Admin 和 Manager
public IActionResult AdminManagerOnly() { ... }
```

📖 [官方文档：基于角色的授权](https://learn.microsoft.com/zh-cn/aspnet/core/security/authorization/roles?view=aspnetcore-9.0)

---

## 5. 基于策略的授权

策略授权比角色授权更灵活，支持复杂的授权逻辑。

### 5.1 定义策略

```csharp
builder.Services.AddAuthorization(options =>
{
    // 简单策略：要求特定角色
    options.AddPolicy("AdminOnly", policy =>
        policy.RequireRole("Admin"));

    // 声明策略：要求特定 Claim
    options.AddPolicy("VerifiedUser", policy =>
        policy.RequireClaim("EmailVerified", "true"));

    // 组合策略
    options.AddPolicy("SeniorManager", policy =>
        policy.RequireRole("Manager")
              .RequireClaim("YearsOfService", "5", "6", "7", "8", "9", "10"));

    // 自定义策略（使用 Requirement）
    options.AddPolicy("MinAge18", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
});
```

### 5.2 自定义授权需求

```csharp
// 1. 定义需求
public class MinimumAgeRequirement : IAuthorizationRequirement
{
    public int MinimumAge { get; }
    public MinimumAgeRequirement(int minimumAge) => MinimumAge = minimumAge;
}

// 2. 实现处理器
public class MinimumAgeHandler : AuthorizationHandler<MinimumAgeRequirement>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context,
        MinimumAgeRequirement requirement)
    {
        var birthDateClaim = context.User.FindFirst("BirthDate");
        if (birthDateClaim != null)
        {
            var birthDate = DateTime.Parse(birthDateClaim.Value);
            var age = DateTime.Today.Year - birthDate.Year;
            if (age >= requirement.MinimumAge)
                context.Succeed(requirement);
        }
        return Task.CompletedTask;
    }
}

// 3. 注册处理器
builder.Services.AddSingleton<IAuthorizationHandler, MinimumAgeHandler>();
```

### 5.3 使用策略

```csharp
[Authorize(Policy = "AdminOnly")]
[HttpGet("admin-dashboard")]
public IActionResult AdminDashboard() { ... }

[Authorize(Policy = "MinAge18")]
[HttpGet("adult-content")]
public IActionResult AdultContent() { ... }
```

📖 [官方文档：基于策略的授权](https://learn.microsoft.com/zh-cn/aspnet/core/security/authorization/policies?view=aspnetcore-9.0)

---

## 6. IdentityServer / Duende

对于需要 **OAuth 2.0 / OpenID Connect** 的场景（如单点登录 SSO、第三方授权），可以使用 Duende IdentityServer。

### 6.1 适用场景

| 场景 | 推荐方案 |
|---|---|
| 单体应用用户认证 | ASP.NET Core Identity + JWT |
| 多应用单点登录（SSO） | Duende IdentityServer |
| 第三方 OAuth 登录（微信、GitHub） | `AddAuthentication().AddOAuth()` |
| 微服务间认证 | JWT + API Gateway |

### 6.2 第三方 OAuth 登录

```csharp
// 添加 GitHub 登录
builder.Services.AddAuthentication()
    .AddGitHub(options =>
    {
        options.ClientId = builder.Configuration["GitHub:ClientId"];
        options.ClientSecret = builder.Configuration["GitHub:ClientSecret"];
    });

// 添加 Google 登录
builder.Services.AddAuthentication()
    .AddGoogle(options =>
    {
        options.ClientId = builder.Configuration["Google:ClientId"];
        options.ClientSecret = builder.Configuration["Google:ClientSecret"];
    });
```

📖 [官方文档：API 授权](https://learn.microsoft.com/zh-cn/aspnet/core/security/authentication/identity-api-authorization?view=aspnetcore-9.0)
