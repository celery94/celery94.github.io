---
pubDatetime: 2026-12-07T12:54:09+08:00
title: "Wolverine｜订单通知怎样在重启后恢复"
description: "订单入库后进程突然结束，如何让通知任务还能继续？用 Wolverine 和 EF Core 将订单与消息一起提交到 PostgreSQL，在持久化本地队列里做一次失败重启，并用事件 ID 验证重复处理。"
tags: ["dotnet", "Wolverine", "PostgreSQL", "dotnet-order-api"]
slug: "dotnet-order-api-wolverine"
ogImage: "../../assets/1167/01-cover.jpg"
source: "https://wolverinefx.net/guide/durability/efcore/transactional-middleware"
---

一笔订单已经存入 PostgreSQL，进程还没来得及发通知便停掉。恢复后如果数据库里只有订单，后台工作就缺了可重跑的凭据。给下单接入 Wolverine 的事务发件箱，可以让订单和待处理消息一起提交到 PostgreSQL。进程恢复后重新处理消息，再由数据库唯一键约束通知只记一条。

这是 .NET 订单 API 第 7 篇。需要 .NET 10 SDK、Docker 和示例的 PostgreSQL。通知在练习中写入一张本地记录表，便于看到失败、恢复和去重的结果。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-07/src/assets/1167/order-api.zip)

Git 标签为 `dotnet-order-api-07`。

## 把订单和消息放进同一次提交

下单端点仍然先验证请求。校验通过后，把订单加入发件箱关联的 EF Core 上下文，再登记 `OrderPlaced` 消息。发件箱会在提交订单时一起持久化待发送消息，提交完成后才安排后续投递。本篇用 PostgreSQL 持久化本地队列，演练只需现有数据库和一个订单进程。源码锁定 Wolverine 6.67.1，同时引用 `WolverineFx.RuntimeCompilation`，供示例在启动时生成消息处理代码。Wolverine 从依赖注入容器取得同一个 `NpgsqlDataSource`。测试把连接切到临时数据库时，订单和消息表就会一起切换。

![订单和待处理事件一并进入持久存储，后台工作台恢复后重新领走事件的概念示意](../../assets/1167/02-illustration-transactional-outbox.jpg)

```csharp
var order = Order.From(request, DateTime.UtcNow);
outbox.DbContext.Orders.Add(order);
await outbox.PublishAsync(new OrderPlaced(order.Id, order.Id));
await outbox.SaveChangesAndFlushMessagesAsync(cancellationToken);
```

在这个版本，每笔订单产生一次下单事件，所以示例用订单 ID 同时充当该事件的业务标识。将来有取消、支付等事件时，给不同事件独立的标识，并把标识一同保存。事务回滚时订单和待处理消息一起回滚。API 返回 `201` 表示订单已提交，通知由后台另外处理。

## 让重复投递只留下一个结果

`OrderPlacedHandler` 以事件 ID 向通知表写入一条记录。数据库的 `event_id` 是主键，重复事件会命中唯一约束，SQL 通过 `ON CONFLICT (event_id) DO NOTHING` 把它视为已经完成。两个消费者同一时间处理同一个事件时，唯一键也会参与约束。

消息投递与第三方邮件发送仍是独立操作。如果换成外部通知服务，应传递稳定的幂等键，或让对方按同一个事件编号去重。只有本地已处理标记，无法覆盖外部服务已经成功、当前进程却在记标记前停止的间隔。

## 实际停一次进程，再重放同一个事件

从解压目录启动 Compose，再用开发环境打开通知故障开关：

```powershell
docker compose up -d --wait
$env:ASPNETCORE_ENVIRONMENT = "Development"
$env:NotificationLab__Fail = "true"
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
```

在另一终端提交订单，记录 `$id` 并请求通知计数。此时下单成功，而通知计数为零。看到通知尝试失败的日志后，用 Ctrl+C 停掉第一个进程，把 `NotificationLab__Fail` 改为 `false` 后以同样的命令重启。保留 Docker 和数据库。等计划中的重试开始，再重复查询，计数应变为一：

```powershell
$id = (Invoke-RestMethod http://127.0.0.1:5080/orders -Method Post -ContentType application/json -InFile requests/valid-order.json).id
Invoke-RestMethod "http://127.0.0.1:5080/lab/notifications/$id"
```

保留同一个 `$id`。恢复后还可以重放一次事件，看处理日志和通知计数：

```powershell
Invoke-RestMethod "http://127.0.0.1:5080/lab/notifications/$id/replay" -Method Post
Start-Sleep -Seconds 2
Invoke-RestMethod "http://127.0.0.1:5080/lab/notifications/$id"
```

第二次处理后，计数仍应为一。长时间停留在零时，先检查重启后故障开关和连接串，再看 Wolverine 是否仍有计划重试，或失败次数是否用完。这个练习同时检验了两个状态，订单是否持久化、通知是否恢复。两条证据都保留，才能区分订单写入失败与后台处理暂时积压。

## 参考

- [Wolverine EF Core 事务中间件](https://wolverinefx.net/guide/durability/efcore/transactional-middleware)
- [Wolverine PostgreSQL 消息持久化](https://wolverinefx.net/guide/durability/postgresql)
- [Wolverine 消息错误处理与计划重试](https://wolverinefx.net/guide/handlers/error-handling)

- [Wolverine 处理器代码生成](https://wolverinefx.net/guide/codegen.html)
