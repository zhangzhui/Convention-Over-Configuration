# EF Core 约定

> 适用对象：初学者入门 & 中级开发者参考  
> 官方文档：[EF Core 概述](https://learn.microsoft.com/zh-cn/ef/core/)

---

## 目录

1. [EF Core 简介](#1-ef-core-简介)
2. [建模约定](#2-建模约定)
3. [表和列约定](#3-表和列约定)
4. [关系约定](#4-关系约定)
5. [主键约定](#5-主键约定)
6. [Migration 数据库迁移](#6-migration-数据库迁移)
7. [查询与保存数据](#7-查询与保存数据)
8. [自定义约定（Fluent API）](#8-自定义约定fluent-api)

---

## 1. EF Core 简介

Entity Framework Core (EF Core) 是 .NET 的**对象关系映射（ORM）**框架，让你用 C# 对象操作数据库，无需手写 SQL。

### 1.1 安装

```bash
# 安装 EF Core（以 SQL Server 为例）
dotnet add package Microsoft.EntityFrameworkCore.SqlServer
dotnet add package Microsoft.EntityFrameworkCore.Tools   # 用于 Migration 命令行工具
```

### 1.2 基本结构

```csharp
// 1. 定义实体类（Model）
public class User
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public DateTime CreatedAt { get; set; }
}

// 2. 定义 DbContext
public class AppDbContext : DbContext
{
    public AppDbContext(DbContextOptions<AppDbContext> options) : base(options) { }

    public DbSet<User> Users { get; set; }   // 对应数据库中的 Users 表
}

// 3. 注册到 DI 容器
builder.Services.AddDbContext<AppDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
```

📖 [官方文档：EF Core 入门](https://learn.microsoft.com/zh-cn/ef/core/get-started/overview/first-app)

---

## 2. 建模约定

EF Core 通过**约定**自动推断数据库结构，无需显式配置。

### 2.1 约定发现规则

| 约定 | 说明 |
|---|---|
| `DbSet<T>` 属性 | 自动将 T 类型包含到模型中 |
| 导航属性 | 自动发现关联实体 |
| 公共属性 | 自动映射为数据库列 |
| 私有/只读属性 | 默认不映射 |

```csharp
public class AppDbContext : DbContext
{
    public DbSet<User> Users { get; set; }     // User 被包含
    public DbSet<Order> Orders { get; set; }   // Order 被包含
    // OrderItem 通过 Order 的导航属性自动发现
}

public class Order
{
    public int Id { get; set; }
    public ICollection<OrderItem> Items { get; set; }  // 自动发现 OrderItem
}
```

📖 [官方文档：EF Core 建模约定](https://learn.microsoft.com/zh-cn/ef/core/modeling/conventions)

---

## 3. 表和列约定

### 3.1 表名约定

```csharp
// 约定：DbSet 属性名作为表名
public DbSet<User> Users { get; set; }         // → 表名：Users
public DbSet<OrderItem> OrderItems { get; set; } // → 表名：OrderItems

// 覆盖约定：使用 [Table] 特性
[Table("tbl_users")]
public class User { ... }

// 或使用 Fluent API
modelBuilder.Entity<User>().ToTable("tbl_users");
```

### 3.2 列名约定

```csharp
public class User
{
    public int Id { get; set; }              // → 列名：Id
    public string FirstName { get; set; }    // → 列名：FirstName
    public DateTime CreatedAt { get; set; }  // → 列名：CreatedAt
}

// 覆盖约定：使用 [Column] 特性
[Column("first_name")]
public string FirstName { get; set; }

// 或使用 Fluent API
modelBuilder.Entity<User>()
    .Property(u => u.FirstName)
    .HasColumnName("first_name");
```

### 3.3 列类型约定

| C# 类型 | SQL Server 类型 | 说明 |
|---|---|---|
| `int` | `int` | |
| `long` | `bigint` | |
| `string` | `nvarchar(max)` | 默认无长度限制 |
| `bool` | `bit` | |
| `DateTime` | `datetime2` | |
| `decimal` | `decimal(18,2)` | |
| `Guid` | `uniqueidentifier` | |
| `byte[]` | `varbinary(max)` | |

```csharp
// 限制字符串长度（推荐，避免 nvarchar(max)）
[MaxLength(100)]
public string Name { get; set; }   // → nvarchar(100)

[StringLength(200)]
public string Description { get; set; }  // → nvarchar(200)
```

📖 [官方文档：实体类型](https://learn.microsoft.com/zh-cn/ef/core/modeling/entity-types)

---

## 4. 关系约定

### 4.1 一对多关系

```csharp
public class Blog
{
    public int Id { get; set; }
    public string Title { get; set; }
    public ICollection<Post> Posts { get; set; }  // 导航属性（一对多）
}

public class Post
{
    public int Id { get; set; }
    public string Content { get; set; }
    public int BlogId { get; set; }    // 外键（约定：导航属性名 + Id）
    public Blog Blog { get; set; }     // 导航属性（反向引用）
}
// EF Core 自动识别 BlogId 为外键，建立一对多关系
```

### 4.2 多对多关系（EF Core 5+）

```csharp
public class Student
{
    public int Id { get; set; }
    public string Name { get; set; }
    public ICollection<Course> Courses { get; set; }  // 多对多
}

public class Course
{
    public int Id { get; set; }
    public string Title { get; set; }
    public ICollection<Student> Students { get; set; }  // 多对多
}
// EF Core 自动创建 CourseStudent 中间表（无需手动定义）
```

### 4.3 一对一关系

```csharp
public class User
{
    public int Id { get; set; }
    public UserProfile Profile { get; set; }  // 一对一导航属性
}

public class UserProfile
{
    public int Id { get; set; }
    public int UserId { get; set; }   // 外键
    public User User { get; set; }    // 反向导航属性
    public string Bio { get; set; }
}
```

📖 [官方文档：关系](https://learn.microsoft.com/zh-cn/ef/core/modeling/relationships)

---

## 5. 主键约定

### 5.1 主键识别规则

EF Core 按以下顺序识别主键：

1. 名为 `Id` 的属性
2. 名为 `{类名}Id` 的属性（如 `UserId`）

```csharp
public class User
{
    public int Id { get; set; }       // ✅ 自动识别为主键
}

public class Product
{
    public int ProductId { get; set; }  // ✅ 自动识别为主键（类名 + Id）
}
```

### 5.2 自增主键

```csharp
// int/long 类型主键默认自增（IDENTITY）
public int Id { get; set; }

// Guid 主键（分布式系统推荐）
public Guid Id { get; set; } = Guid.NewGuid();

// 覆盖：禁用自增
[DatabaseGenerated(DatabaseGeneratedOption.None)]
public int Id { get; set; }
```

### 5.3 复合主键（必须用 Fluent API）

```csharp
public class StudentCourse
{
    public int StudentId { get; set; }
    public int CourseId { get; set; }
}

// 复合主键只能通过 Fluent API 配置
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.Entity<StudentCourse>()
        .HasKey(sc => new { sc.StudentId, sc.CourseId });
}
```

📖 [官方文档：键（主键）](https://learn.microsoft.com/zh-cn/ef/core/modeling/keys)

---

## 6. Migration 数据库迁移

Migration 是 EF Core 管理数据库 Schema 变更的机制，类似数据库的"版本控制"。

### 6.1 基本工作流

```bash
# 1. 修改实体类后，生成迁移文件
dotnet ef migrations add InitialCreate

# 2. 查看将要执行的 SQL（可选）
dotnet ef migrations script

# 3. 应用迁移到数据库
dotnet ef database update

# 4. 回滚到指定迁移
dotnet ef database update PreviousMigrationName

# 5. 删除最后一个迁移（未应用到数据库时）
dotnet ef migrations remove
```

### 6.2 迁移文件结构

```csharp
// 自动生成的迁移文件（不要手动修改）
public partial class AddUserTable : Migration
{
    protected override void Up(MigrationBuilder migrationBuilder)
    {
        // 升级操作（应用迁移时执行）
        migrationBuilder.CreateTable(
            name: "Users",
            columns: table => new
            {
                Id = table.Column<int>(nullable: false)
                    .Annotation("SqlServer:Identity", "1, 1"),
                Name = table.Column<string>(maxLength: 100, nullable: false),
                Email = table.Column<string>(nullable: true)
            },
            constraints: table =>
            {
                table.PrimaryKey("PK_Users", x => x.Id);
            });
    }

    protected override void Down(MigrationBuilder migrationBuilder)
    {
        // 降级操作（回滚迁移时执行）
        migrationBuilder.DropTable(name: "Users");
    }
}
```

### 6.3 生产环境部署

```bash
# 生成 SQL 脚本（用于生产环境手动执行）
dotnet ef migrations script --output migration.sql

# 生成从指定版本到最新版本的脚本
dotnet ef migrations script FromMigration ToMigration

# 程序启动时自动应用迁移（适合开发/测试环境）
```

```csharp
// 程序启动时自动迁移（谨慎用于生产）
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();  // 自动应用所有待执行的迁移
}
```

📖 [官方文档：迁移概述](https://learn.microsoft.com/zh-cn/ef/core/managing-schemas/migrations/?tabs=dotnet-core-cli)

---

## 7. 查询与保存数据

### 7.1 基本查询（LINQ）

```csharp
public class UserRepository
{
    private readonly AppDbContext _db;
    public UserRepository(AppDbContext db) => _db = db;

    // 查询所有
    public async Task<List<User>> GetAllAsync()
        => await _db.Users.ToListAsync();

    // 条件查询
    public async Task<List<User>> GetActiveUsersAsync()
        => await _db.Users
            .Where(u => u.IsActive)
            .OrderBy(u => u.Name)
            .ToListAsync();

    // 查询单个
    public async Task<User?> GetByIdAsync(int id)
        => await _db.Users.FindAsync(id);

    // 分页查询
    public async Task<List<User>> GetPagedAsync(int page, int pageSize)
        => await _db.Users
            .Skip((page - 1) * pageSize)
            .Take(pageSize)
            .ToListAsync();

    // 关联查询（Include）
    public async Task<List<Order>> GetOrdersWithItemsAsync()
        => await _db.Orders
            .Include(o => o.Items)           // 加载关联数据
            .Include(o => o.User)            // 加载用户信息
            .ToListAsync();
}
```

### 7.2 保存数据

```csharp
// 新增
var user = new User { Name = "张三", Email = "zhang@example.com" };
_db.Users.Add(user);
await _db.SaveChangesAsync();   // 提交到数据库

// 更新
var user = await _db.Users.FindAsync(id);
user.Name = "李四";
await _db.SaveChangesAsync();   // EF Core 自动检测变更

// 删除
var user = await _db.Users.FindAsync(id);
_db.Users.Remove(user);
await _db.SaveChangesAsync();
```

---

## 8. 自定义约定（Fluent API）

当默认约定不满足需求时，使用 Fluent API 进行精细配置。

```csharp
public class AppDbContext : DbContext
{
    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<User>(entity =>
        {
            entity.ToTable("tbl_users");                    // 自定义表名
            entity.HasKey(u => u.Id);                       // 显式指定主键
            entity.Property(u => u.Name)
                .HasColumnName("user_name")                 // 自定义列名
                .HasMaxLength(100)                          // 最大长度
                .IsRequired();                              // NOT NULL

            entity.Property(u => u.Email)
                .HasMaxLength(200)
                .IsRequired(false);                         // 允许 NULL

            entity.HasIndex(u => u.Email).IsUnique();       // 唯一索引

            // 一对多关系配置
            entity.HasMany(u => u.Orders)
                .WithOne(o => o.User)
                .HasForeignKey(o => o.UserId)
                .OnDelete(DeleteBehavior.Cascade);          // 级联删除
        });
    }
}
```

### 8.1 使用独立配置类（推荐大型项目）

```csharp
// 将配置分离到独立类
public class UserConfiguration : IEntityTypeConfiguration<User>
{
    public void Configure(EntityTypeBuilder<User> builder)
    {
        builder.ToTable("tbl_users");
        builder.Property(u => u.Name).HasMaxLength(100).IsRequired();
        builder.HasIndex(u => u.Email).IsUnique();
    }
}

// 在 DbContext 中应用
protected override void OnModelCreating(ModelBuilder modelBuilder)
{
    modelBuilder.ApplyConfiguration(new UserConfiguration());
    // 或自动应用当前程序集中所有配置
    modelBuilder.ApplyConfigurationsFromAssembly(typeof(AppDbContext).Assembly);
}
```

📖 [官方文档：批量配置（自定义约定）](https://learn.microsoft.com/zh-cn/ef/core/modeling/bulk-configuration)
