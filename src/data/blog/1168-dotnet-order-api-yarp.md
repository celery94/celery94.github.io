---
pubDatetime: 2026-12-07T12:54:09+08:00
title: "YARP｜给订单和报价加一个入口"
description: "在订单 API 和物流报价服务之前放一个 YARP 反向代理，用路径选择后端并给 POST 下单单独限流。用三次下单和一次查单验证 429 的作用范围，再从统一入口请求报价。"
tags: ["dotnet", "YARP", "ASP.NET Core", "dotnet-order-api"]
slug: "dotnet-order-api-yarp"
ogImage: "../../assets/1168/01-cover.jpg"
source: "https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/config-files?view=aspnetcore-10.0"
---

下单和查单共享 `/orders`，成本却不同。用 YARP 在订单与物流报价服务前面放一个入口，可以按路径和方法匹配请求，只给 `POST /orders` 绑定限流。下单的配额用光后，已创建的订单仍能查询，报价也继续走自己的路由。

这是 .NET 订单 API 的第 8 篇。准备 .NET 10 SDK 和 Docker。示例的三个进程是订单 API、物流报价 API 和 YARP 网关，PostgreSQL、Redis 与遥测配置沿用前几篇。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-08/src/assets/1168/order-api.zip)

Git 标签为 `dotnet-order-api-08`。

## 一个路径按方法拆成两条路由

YARP 配置的 Route 决定哪些请求匹配，Cluster 指定转发的目的地。这里先匹配精确的 `POST /orders`，它的 `Order` 更小，转发到订单服务之前先经过命名限流策略。其他订单路径由 `/orders/{**catch-all}` 接住，报价路径走另一个 Cluster。

![同一入口分流下单、查单和报价，只有下单通道有闸口的概念示意](../../assets/1168/02-illustration-route-policy.jpg)

```json
{
  "ClusterId": "orders",
  "Order": -1,
  "RateLimiterPolicy": "order-write",
  "Match": {
    "Path": "/orders",
    "Methods": ["POST"]
  }
}
```

程序用 ASP.NET Core 的 `AddFixedWindowLimiter` 定义策略。练习每 15 秒给两次下单机会，排队上限为零。把拒绝状态明确配置成 `StatusCodes.Status429TooManyRequests`，客户端就可以区分超额和下游服务故障。同一网关实例上的请求共享这个示例配额。以后需要按用户分配时，选择已经验证的用户标识作为分区键。

## 从网关发第三次下单请求

在解压目录启动 `docker compose up -d --wait`，然后各开一个终端执行下面三条命令：

```powershell
dotnet run --project Quotes.Api --no-launch-profile -- --urls http://127.0.0.1:5081
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
dotnet run --project Gateway --no-launch-profile -- --urls http://127.0.0.1:5082
```

在另一个 PowerShell 里，先创建一笔订单并记录 ID，再快速发送两次下单请求。以下命令在一个新启动的网关上执行：

```powershell
$gateway = "http://127.0.0.1:5082"
$id = (Invoke-RestMethod "$gateway/orders" -Method Post -ContentType application/json -InFile requests/valid-order.json).id
2..3 | ForEach-Object {
    curl.exe -s -o NUL -w "%{http_code}`n" -H "Content-Type: application/json" --data-binary "@requests/valid-order.json" "$gateway/orders"
}
curl.exe -i "$gateway/orders/$id"
curl.exe -i "$gateway/shipping-quotes/$id"
```

在同一个 15 秒窗口内，接下来的两条下单请求依次返回 `201` 和 `429`，查单与报价都应返回 `200`。排错时，若第三笔还能成功，先检查三次请求是否都经过 5082、是否跨过窗口。若查单也被限流，检查策略是否挂在了全局或订单兜底路由。转发时得 `502` 则先确认 Cluster 的目标地址和服务是否在对应端口监听。

前一篇接入了持久通知，第六篇保留了遥测导出。完成网关实验后，可以从 5082 再发一笔下单和一次慢报价，观察网关的 `429`、订单提交记录与下游报价耗时分别出现在哪一处。这样遇到一次失败时，可以从有响应、持久化和追踪证据的那一段开始定位。

## 参考

- [YARP Routes 和 Clusters 配置](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/config-files?view=aspnetcore-10.0)
- [YARP 按路由限流](https://learn.microsoft.com/en-us/aspnet/core/fundamentals/servers/yarp/rate-limiting?view=aspnetcore-10.0)
- [ASP.NET Core 限流中间件](https://learn.microsoft.com/en-us/aspnet/core/performance/rate-limit?view=aspnetcore-10.0)
