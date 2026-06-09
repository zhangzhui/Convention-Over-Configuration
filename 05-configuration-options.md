# 配置与选项模式

> 适用对象：初学者入门 & 中级开发者参考  
> 官方文档：[ASP.NET Core 中的配置](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0)

---

## 目录

1. [配置系统概述](#1-配置系统概述)
2. [配置提供程序](#2-配置提供程序)
3. [读取配置值](#3-读取配置值)
4. [选项模式（Options Pattern）](#4-选项模式options-pattern)
5. [用户机密（User Secrets）](#5-用户机密user-secrets)
6. [环境变量配置](#6-环境变量配置)

---

## 1. 配置系统概述

ASP.NET Core 使用**分层配置系统**，支持多种配置来源，后面的配置会覆盖前面的。

### 1.1 默认加载顺序（优先级从低到高）

```
1. appsettings.json
2. appsettings.{Environment}.json（如 appsettings.Production.json）
3. 用户机密（User Secrets）—— 仅 Development 环境
4. 环境变量
5. 命令行参数                    ← 优先级最高
```

```json
// appsettings.json 示例
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=MyDb;Trusted_Connection=True;"
  },
  "AppSettings": {
    "AppName": "My Application",
    "MaxFileSize": 10485760,
    "AllowedHosts": ["example.com", "www.example.com"]
  },
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft.AspNetCore": "Warning"
    }
  }
}
```

```json
// appsettings.Development.json（覆盖开发环境配置）
{
  "ConnectionStrings": {
    "Default": "Server=localhost;Database=MyDb_Dev;Trusted_Connection=True;"
  },
  "Logging": {
    "LogLevel": {
      "Default": "Debug"
    }
  }
}
```

📖 [官方文档：ASP.NET Core 中的配置](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0)

---

## 2. 配置提供程序

ASP.NET Core 内置多种配置提供程序，也支持自定义。

### 2.1 内置提供程序

| 提供程序 | 说明 |
|---|---|
| JSON 文件 | `appsettings.json`（默认） |
| XML 文件 | XML 格式配置文件 |
| INI 文件 | INI 格式配置文件 |
| 环境变量 | 系统环境变量 |
| 命令行参数 | 启动时传入的参数 |
| 用户机密 | 开发环境本地敏感配置 |
| Azure Key Vault | 云端密钥保管库 |
| 内存集合 | 测试时用的内存配置 |

### 2.2 自定义配置源

```csharp
// Program.cs 中自定义配置加载
var builder = WebApplication.CreateBuilder(args);

// 添加额外的 JSON 配置文件
builder.Configuration.AddJsonFile("custom-settings.json", optional: true, reloadOnChange: true);

// 添加内存配置（适合测试）
builder.Configuration.AddInMemoryCollection(new Dictionary<string, string>
{
    ["TestKey"] = "TestValue",
    ["Nested:Key"] = "NestedValue"
});

// 添加 XML 配置文件
builder.Configuration.AddXmlFile("config.xml", optional: true);
```

📖 [官方文档：配置提供程序](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/?view=aspnetcore-9.0#configuration-providers)

---

## 3. 读取配置值

### 3.1 直接读取

```csharp
// 读取简单值
var appName = builder.Configuration["AppSettings:AppName"];
var port = builder.Configuration.GetValue<int>("AppSettings:Port", defaultValue: 5000);

// 读取连接字符串（专用方法）
var connStr = builder.Configuration.GetConnectionString("Default");

// 读取数组
var hosts = builder.Configuration.GetSection("AppSettings:AllowedHosts").Get<string[]>();
```

### 3.2 在服务中注入 IConfiguration

```csharp
public class MyService
{
    private readonly IConfiguration _config;

    public MyService(IConfiguration config)
    {
        _config = config;
    }

    public void DoSomething()
    {
        var maxSize = _config.GetValue<long>("AppSettings:MaxFileSize");
        var appName = _config["AppSettings:AppName"];
    }
}
```

> ⚠️ **不推荐**在服务中直接注入 `IConfiguration`，推荐使用下面的**选项模式**，更类型安全。

---

## 4. 选项模式（Options Pattern）

选项模式是读取配置的**推荐方式**，将配置绑定到强类型类，提供类型安全和验证支持。

### 4.1 基本用法

```csharp
// 1. 定义配置类
public class AppSettings
{
    public string AppName { get; set; }
    public long MaxFileSize { get; set; }
    public string[] AllowedHosts { get; set; }
}

// 2. 注册配置（配置节名与类名对应）
builder.Services.Configure<AppSettings>(
    builder.Configuration.GetSection("AppSettings"));

// 3. 在服务中注入使用
public class MyService
{
    private readonly AppSettings _settings;

    // 注入方式一：IOptions<T>（配置值不会更新）
    public MyService(IOptions<AppSettings> options)
    {
        _settings = options.Value;
    }
}
```

### 4.2 三种 IOptions 接口对比

| 接口 | 特点 | 适用场景 |
|---|---|---|
| `IOptions<T>` | 单例，配置值不会热更新 | 应用启动后不变的配置 |
| `IOptionsSnapshot<T>` | Scoped，每个请求读取最新配置 | 需要热更新的配置 |
| `IOptionsMonitor<T>` | 单例，支持变更通知和热更新 | 后台服务、需要实时监听配置变更 |

```csharp
// IOptionsMonitor：监听配置变更
public class BackgroundWorker : BackgroundService
{
    private readonly IOptionsMonitor<AppSettings> _optionsMonitor;

    public BackgroundWorker(IOptionsMonitor<AppSettings> optionsMonitor)
    {
        _optionsMonitor = optionsMonitor;
        // 注册变更监听
        _optionsMonitor.OnChange(settings =>
        {
            Console.WriteLine($"配置已更新：AppName = {settings.AppName}");
        });
    }
}
```

### 4.3 配置验证

```csharp
// 使用数据注解验证配置
public class AppSettings
{
    [Required]
    public string AppName { get; set; }

    [Range(1024, 104857600)]   // 1KB ~ 100MB
    public long MaxFileSize { get; set; }

    [Required]
    [MinLength(1)]
    public string[] AllowedHosts { get; set; }
}

// 注册时启用验证
builder.Services
    .AddOptions<AppSettings>()
    .Bind(builder.Configuration.GetSection("AppSettings"))
    .ValidateDataAnnotations()
    .ValidateOnStart();   // 应用启动时立即验证（推荐）
```

### 4.4 自定义验证逻辑

```csharp
builder.Services
    .AddOptions<AppSettings>()
    .Bind(builder.Configuration.GetSection("AppSettings"))
    .Validate(settings =>
    {
        if (settings.MaxFileSize > 0 && settings.AllowedHosts?.Length > 0)
            return true;
        return false;
    }, "MaxFileSize 和 AllowedHosts 不能为空");
```

📖 [官方文档：选项模式](https://learn.microsoft.com/zh-cn/aspnet/core/fundamentals/configuration/options?view=aspnetcore-9.0)

---

## 5. 用户机密（User Secrets）

用户机密用于在**开发环境**本地存储敏感配置（如 API 密钥、数据库密码），不会提交到代码仓库。

### 5.1 初始化用户机密

```bash
# 在项目目录下初始化（会在 .csproj 中添加 UserSecretsId）
dotnet user-secrets init

# 设置机密值
dotnet user-secrets set "Jwt:Key" "your-super-secret-key"
dotnet user-secrets set "ConnectionStrings:Default" "Server=...;Password=secret"

# 查看所有机密
dotnet user-secrets list

# 删除机密
dotnet user-secrets remove "Jwt:Key"
```

### 5.2 机密文件位置

```
Windows: %APPDATA%\Microsoft\UserSecrets\{UserSecretsId}\secrets.json
Linux/Mac: ~/.microsoft/usersecrets/{UserSecretsId}/secrets.json
```

```json
// secrets.json 内容示例（不在项目目录中，不会被 git 追踪）
{
  "Jwt:Key": "your-super-secret-key-that-should-not-be-in-git",
  "ConnectionStrings:Default": "Server=localhost;Password=secret_password"
}
```

> ✅ **最佳实践**：将 `appsettings.json` 中的敏感值设为占位符，实际值放在用户机密中：
> ```json
> // appsettings.json（可以提交到 git）
> { "Jwt": { "Key": "REPLACE_WITH_USER_SECRET" } }
> ```

📖 [官方文档：在 ASP.NET Core 中安全存储应用程序机密](https://learn.microsoft.com/zh-cn/aspnet/core/security/app-secrets?view=aspnetcore-9.0)

---

## 6. 环境变量配置

### 6.1 环境变量命名约定

```bash
# 约定：双下划线 __ 表示配置层级分隔符
# JSON:                            环境变量:
# { "AppSettings": { "Port": 5000 } }  →  AppSettings__Port=5000
# { "ConnectionStrings": { "Default": "..." } }  →  ConnectionStrings__Default=...

# Windows（命令行）
set AppSettings__Port=8080
set ConnectionStrings__Default=Server=prod;Database=MyDb

# Linux/Mac
export AppSettings__Port=8080
export ConnectionStrings__Default="Server=prod;Database=MyDb"
```

### 6.2 Docker / 容器环境

```yaml
# docker-compose.yml
services:
  myapp:
    image: myapp:latest
    environment:
      - ASPNETCORE_ENVIRONMENT=Production
      - ConnectionStrings__Default=Server=db;Database=MyDb;User=sa;Password=secret
      - Jwt__Key=production-jwt-secret-key
```

### 6.3 生产环境最佳实践

```
开发环境：appsettings.Development.json + User Secrets
生产环境：环境变量 / Azure Key Vault / AWS Secrets Manager

敏感信息（密码、密钥）绝对不要放在：
❌ appsettings.json（会提交到 git）
❌ 代码中硬编码
✅ 环境变量
✅ 云端密钥服务（Azure Key Vault 等）
✅ 开发时使用 User Secrets
```

### 6.4 Azure Key Vault 集成（生产推荐）

```bash
dotnet add package Azure.Extensions.AspNetCore.Configuration.Secrets
```

```csharp
// Program.cs
if (!builder.Environment.IsDevelopment())
{
    var keyVaultUri = builder.Configuration["KeyVaultUri"];
    builder.Configuration.AddAzureKeyVault(
        new Uri(keyVaultUri),
        new DefaultAzureCredential());
}
```
