---
pubDatetime: 2026-12-07T12:28:34+08:00
title: "Testcontainers｜在真实数据库上测订单"
description: "让 xUnit 测试自己启动 PostgreSQL，用容器连接串启动 ASP.NET Core 测试宿主，让实际迁移、EF Core 写入和 Dapper 读取都跑一遍。验证非法下单不会写表，合法订单能从详情接口读回。"
tags: ["dotnet", "Testcontainers", "PostgreSQL", "dotnet-order-api"]
slug: "dotnet-order-api-testcontainers"
ogImage: "../../assets/1163/01-cover.jpg"
source: "https://dotnet.testcontainers.org/modules/postgres/"
---

订单接口在内存测试里返回了 `201`，接上 PostgreSQL 后却可能因为迁移未应用或 SQL 别名写错而失败。用 Testcontainers 给 xUnit 测试启动一座临时 PostgreSQL，再用 ASP.NET Core 测试宿主跑真实的下单和查询路径，这些问题就会出现在 `dotnet test` 里。

这是 .NET 订单 API 第 3 篇。需要 .NET 10 SDK 和一个测试进程能访问的 Docker 运行环境，能够拉取 Linux 镜像。应用由 `WebApplicationFactory<Program>` 在进程内启动，PostgreSQL 在容器里。你会测到 HTTP 端点、数据库迁移和实际 SQL 调用。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-03/src/assets/1163/order-api.zip)

Git 标签为 `dotnet-order-api-03`。

## 先让测试拿到容器的真实连接串

xUnit 的类夹具负责数据库生命周期。构建容器时给出 PostgreSQL 镜像和练习库配置，调用 `StartAsync` 后再使用 `GetConnectionString()`。宿主端口由 Testcontainers 分配，本机已有 PostgreSQL 也能运行用例。

```csharp
public sealed class PostgresFixture : IAsyncLifetime
{
    public PostgreSqlContainer Database { get; } =
        new PostgreSqlBuilder("postgres:18-alpine")
            .WithDatabase("orders")
            .WithUsername("orders")
            .WithPassword("orders-local")
            .Build();

    public Task InitializeAsync() => Database.StartAsync();
    public Task DisposeAsync() => Database.DisposeAsync().AsTask();
}
```

这些凭据只属于容器里的临时库。测试集可以复用一个容器，彼此隔离仍要靠用例设计。示例把用例放在同一测试类中，读写验收使用该次创建的 ID，拒绝校验用例比较自己运行前后的行数。以后把写入测试拆成多个并行类时，可以为每个类分配独立数据库或容器。

## 把两条数据访问路径都指到临时库

测试宿主覆盖 `ConnectionStrings:Orders`。应用从最终的依赖注入配置中获取连接串，因此 EF Core 和供 Dapper 使用的 `NpgsqlDataSource` 会连到同一座临时库。宿主启动时也会走应用里的 `MigrateAsync`。

```csharp
protected override void ConfigureWebHost(IWebHostBuilder builder)
{
    builder.ConfigureAppConfiguration((_, config) =>
        config.AddInMemoryCollection(new Dictionary<string, string?>
        {
            ["ConnectionStrings:Orders"] = connectionString
        }));
}
```

如果项目用顶层语句声明启动入口，在 API 的 `Program.cs` 末尾保留 `public partial class Program { }`，测试项目就能引用它。测试连接覆盖失效时，应优先检查应用是不是在构建宿主前就把默认连接字符串拷进了闭包，以及 EF Core 和读连接是否用了不同的配置键。

## 测一次拒绝，再读回一笔真实订单

一个用例向 `POST /orders` 发送错误邮箱、空地址和零数量的商品，验证 `400` 和对应的字段路径，再比较 `orders` 的行数。另一个用例下单后跟随 `Location` 查询，验证 ID、状态和数量与写入结果相同。两条断言关注不同结果，校验分支守住数据库，读写分支守住真实 SQL 路径。

```powershell
docker info
dotnet test Orders.Api.Tests
```

从解压目录执行。首次启动可能要拉 PostgreSQL 镜像和 Testcontainers 的资源清理容器。测试应报告两条通过。若提示找不到 Docker endpoint，先确认 `docker info` 与测试使用的是同一个 Docker 环境。若已连上 Docker 但容器起不来，再检查镜像拉取、Linux 容器支持和测试日志中的启动输出。

适合留给真实数据库的用例，往往依赖了数据库本身的行为。例如上一章的同时间游标比较、外键约束和迁移能否应用。校验器里的纯字段规则仍可以用轻量测试覆盖，容器用在能抓到真实集成问题的位置。

## 参考

- [Testcontainers PostgreSQL 模块](https://dotnet.testcontainers.org/modules/postgres/)
- [在 xUnit 中管理容器测试生命周期](https://dotnet.testcontainers.org/test_frameworks/xunit_net/)
- [ASP.NET Core 集成测试与 WebApplicationFactory](https://learn.microsoft.com/en-us/aspnet/core/test/integration-tests?view=aspnetcore-10.0)
