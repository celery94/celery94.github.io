---
pubDatetime: 2026-12-07T12:28:34+08:00
title: "Dapper｜订单筛选与游标分页"
description: "用 EF Core 保存订单和明细，用 Dapper 读取订单列表。给 PostgreSQL 查询传入状态和双字段游标，准备几笔创建时间完全相同的订单，验证翻到第二页时顺序稳定、记录完整。"
tags: ["dotnet", "Dapper", "PostgreSQL", "EF Core", "dotnet-order-api"]
slug: "dotnet-order-api-dapper"
ogImage: "../../assets/1162/01-cover.jpg"
source: "https://github.com/DapperLib/Dapper#parameterized-queries"
---

两笔订单的 `created_at` 一样。如果分页只记住上一条的时间，翻到下一页时，同一时间的另一笔可能就被跳过。订单列表可以用 Dapper 传入一对游标值，把创建时间和唯一的订单 ID 一起交给 PostgreSQL 比较。写入仍由 EF Core 负责，两条路径共用一座数据库。

这是 .NET 订单 API 的第 2 篇。示例依赖 .NET 10 SDK、Docker 和 PostgreSQL 18。订单详情只返回展示所需的字段。邮箱、地址和商品明细由写入模型保存。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-02/src/assets/1162/order-api.zip)

Git 标签为 `dotnet-order-api-02`。

## 写入和查询共用订单表

下单端点保留请求校验，再构造带明细的 `Order`，一次 `SaveChangesAsync` 把父表和明细表提交。API 启动时应用示例附带的 EF Core 迁移。请把自动迁移用在这个独立练习库。实际部署时可以由部署步骤统一审查和应用迁移。

查询端接收进程内共享的 `NpgsqlDataSource`。每次操作打开连接、执行 Dapper 查询并归还连接。下面的投影只取订单列表需要的四列：

```sql
SELECT id, status, created_at AS CreatedAt, total_quantity AS TotalQuantity
FROM orders
WHERE status = @Status
  AND (created_at, id) < (@CreatedAt, @Id)
ORDER BY created_at DESC, id DESC
LIMIT @Take;
```

这是同时筛选状态和翻页时使用的 SQL。首页没有游标，查询就省略元组比较。可选条件来自程序内固定的 SQL 片段，状态、游标值和页大小通过 `CommandDefinition` 的参数传入。新增筛选参数时沿用这个边界，调用者的输入只进入参数对象。

## 游标要记住排序的最后两列

`ORDER BY created_at DESC, id DESC` 先按时间倒序，再按 ID 倒序。有了唯一 ID，时间相同的行也能确定先后。下一页沿着这个顺序寻找小于上一页尾行的记录：

```csharp
var items = rows.Take(size).ToArray();
var next = rows.Length > size
    ? new OrderCursor(items[^1].CreatedAt, items[^1].Id)
    : null;
```

SQL 查 `size + 1` 条。额外一条用于判断还有没有下一页，`next` 取的是当前页实际返回的尾行。客户端复用响应里完整的时间字符串和 ID，再带上相同的状态筛选。把数据库的时间戳截到秒或毫秒，会丢掉原本用于定位的精度。分页期间订单状态发生变化时，符合条件的集合也会变化，做对账扫描时需要另定时间边界或使用一致性快照。

## 亲手翻两页同一时间的订单

解压后在示例根目录启动 PostgreSQL 和 API：

```powershell
docker compose up -d --wait
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
```

新开 PowerShell，把随源码附带的数据导进已完成迁移的空库。五条的创建时间完全相同，其中一条为 `cancelled`。

```powershell
Get-Content -Raw requests/seed-orders.sql | docker compose exec -T postgres psql -v ON_ERROR_STOP=1 -U orders -d orders
curl.exe -s "http://127.0.0.1:5080/orders?status=placed&pageSize=2"
curl.exe -s "http://127.0.0.1:5080/orders?status=placed&pageSize=2&beforeCreatedAt=2026-12-07T02%3A30%3A00Z&beforeId=00000000-0000-0000-0000-000000000003"
```

两页的订单 ID 依次以 `004`、`003` 和 `002`、`001` 结尾。第一页的 `next.id` 以 `003` 结尾，第二页没有下一页。只传游标的一个字段时，接口会回 `400`。若查询报 `relation "orders" does not exist`，先看 API 启动时是否已应用迁移，再核对导入脚本和 API 用的是不是同一个数据库。

给新列表加分页时，可以先写一组时间完全相同的测试数据。它会很快暴露游标漏带排序字段的问题。下一篇把这组请求交给集成测试，让每次验证都从一个临时库开始。

## 参考

- [Dapper 参数化查询和结果映射](https://github.com/DapperLib/Dapper#parameterized-queries)
- [PostgreSQL 18 行值比较](https://www.postgresql.org/docs/18/functions-comparisons.html#ROW-WISE-COMPARISON)
- [EF Core 应用迁移](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying)
