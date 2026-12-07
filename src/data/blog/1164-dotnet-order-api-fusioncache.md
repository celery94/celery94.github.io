---
pubDatetime: 2026-12-07T12:49:12+08:00
title: "FusionCache｜热点订单的缓存与回源"
description: "热门订单的缓存一过期，十几个请求可能同时查库。用 FusionCache 把内存和 Redis 串起来，通过回源计数复现单实例请求合并，观察数据库短时故障时如何返回旧快照，以及写入后怎样让缓存失效。"
tags: ["dotnet", "FusionCache", "Redis", "PostgreSQL", "dotnet-order-api"]
slug: "dotnet-order-api-fusioncache"
ogImage: "../../assets/1164/01-cover.jpg"
source: "https://github.com/ZiggyCreatures/FusionCache/blob/main/docs/StepByStep.md"
---

一笔订单详情刚过期，十几个浏览器同时刷新。如果每个请求都绕过缓存去查 PostgreSQL，数据库会收到一批内容相同的查询。FusionCache 可以在单实例内合并同一个键的回源请求。已有的旧值也能在一次短暂查询失败后继续用于展示，前提是业务接受这段陈旧时间。

这是 .NET 订单 API 第 4 篇。准备 .NET 10 SDK、运行 Linux 容器的 Docker 和 PowerShell 7。练习只缓存只读的订单摘要，订单写入和状态判断仍访问数据库。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-04/src/assets/1164/order-api.zip)

Git 标签为 `dotnet-order-api-04`。

## 详情走两层缓存，列表直接查询

L1 在 API 进程内，L2 在 Redis。查询 `GET /orders/{id}` 时，FusionCache 可以先找本机内存，再找共享缓存。两边缺少新鲜数据时，才运行传给 `GetOrSetAsync` 的函数读 PostgreSQL。列表的状态筛选和游标分页仍使用上一版 Dapper 查询。

![多个订单请求共用内存缓存、共享 Redis 和一次数据库回源的概念示意](../../assets/1164/02-illustration-cache-path.jpg)

缓存键使用 `orders:detail:v1:{id}`。单个 ID 的详情只有一组展示字段，适合用这个简单键。扩展到多租户或同一个订单返回不同权限视图时，要把有效租户或投影范围放进键，并在应用读取缓存之前完成授权判断。

示例的五秒有效期是为了让等待可见，旧值最长保留一分钟。回源失败后用三秒的间隔压住紧接而来的尝试：

```csharp
.WithDefaultEntryOptions(new FusionCacheEntryOptions
{
    Duration = TimeSpan.FromSeconds(5),
    IsFailSafeEnabled = true,
    FailSafeMaxDuration = TimeSpan.FromMinutes(1),
    FailSafeThrottleDuration = TimeSpan.FromSeconds(3)
});
```

Redis 通过 `AddStackExchangeRedisCache` 注册，FusionCache 用 `WithRegisteredDistributedCache()` 接上它，并用 System.Text.Json 序列化订单摘要。故障回退要先有旧条目，冷键首次读取失败时，缓存没有快照可返回。

## 计数器只记真的进入回源的请求

解压后在示例根目录启动两个依赖和 API。开发环境会开放一个供演练使用的计数接口和故障开关。

```powershell
docker compose up -d --wait
$env:ASPNETCORE_ENVIRONMENT = "Development"
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
```

在另一个 PowerShell 里创建订单，查一次详情并记下 `reads`。等待条目变旧后，并发查 16 次同一个键：

```powershell
$id = (Invoke-RestMethod http://127.0.0.1:5080/orders -Method Post -ContentType application/json -InFile requests/valid-order.json).id
Invoke-RestMethod "http://127.0.0.1:5080/orders/$id"
Invoke-RestMethod http://127.0.0.1:5080/lab/cache
Start-Sleep -Seconds 6
1..16 | ForEach-Object -Parallel {
    Invoke-RestMethod "http://127.0.0.1:5080/orders/$using:id" | Out-Null
} -ThrottleLimit 16
Invoke-RestMethod http://127.0.0.1:5080/lab/cache
```

在单实例、同一个缓存键和这批并发请求的条件下，预期只新增一次回源。计数记录进入读取函数的次数，模拟异常也计一次。多个 API 实例各有自己的内存和并发协调机制，跨实例更新时还要核对失效通知是否及时送达。

## 故障时读旧值，写入后清除详情

开启故障开关后等六秒，读取同一笔订单。已有快照还在允许窗口内，接口会返回 `200`。恢复读取后取消订单，端点先提交数据库状态，再移除这个订单的缓存条目。下一次详情查询会回源拿到 `cancelled`。

```powershell
Invoke-RestMethod http://127.0.0.1:5080/lab/cache/failure/true -Method Post
Start-Sleep -Seconds 6
Invoke-RestMethod "http://127.0.0.1:5080/orders/$id"
Invoke-RestMethod http://127.0.0.1:5080/lab/cache/failure/false -Method Post
Invoke-RestMethod "http://127.0.0.1:5080/orders/$id/cancel" -Method Patch
Invoke-RestMethod "http://127.0.0.1:5080/orders/$id"
```

排错时先看这次请求的 ID 是否和预热时相同，再看 `reads` 和故障开关是否在同一个进程。展示页面可以接受短暂旧值的情况下，再考虑开启 Fail-Safe。扣库存、确认退款等操作依据写入时的数据库状态，缓存的生命周期可以按这些读写边界来定。

## 参考

- [FusionCache 逐步配置指南](https://github.com/ZiggyCreatures/FusionCache/blob/main/docs/StepByStep.md)
- [FusionCache Fail-Safe 行为](https://github.com/ZiggyCreatures/FusionCache/blob/main/docs/FailSafe.md)
- [FusionCache 功能与多实例失效通知](https://github.com/ZiggyCreatures/FusionCache)
