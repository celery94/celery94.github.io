---
pubDatetime: 2026-12-07T12:49:12+08:00
title: ".NET HTTP 弹性｜物流报价超时怎么办"
description: "物流报价偶发 503 时可以给一次重试机会，持续变慢时要及时结束等待。用 Microsoft.Extensions.Resilience 和 HttpClient 弹性处理器复现重试、双层超时与断路，核对实际调用次数。"
tags: ["dotnet", "HttpClient", "Polly", "Resilience", "dotnet-order-api"]
slug: "dotnet-order-api-http-resilience"
ogImage: "../../assets/1165/01-cover.jpg"
source: "https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience"
---

订单页面请求物流报价。下游连续两次返回 `503`，第三次就恢复了。用户可以等一次短重试，但如果报价一直无响应，等待也要尽快结束。用 `Microsoft.Extensions.Http.Resilience` 给报价客户端配置重试、单次超时和总超时，再用断路器限制持续故障期间的新调用。

这是 .NET 订单 API 第 5 篇。需要 .NET 10 SDK、Docker 和两个运行中的 ASP.NET Core 进程。订单服务仍使用前几篇的 PostgreSQL 和 Redis，本篇另带一个可控制失败方式的本地报价服务。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-05/src/assets/1165/order-api.zip)

Git 标签为 `dotnet-order-api-05`。

## 通用管道和 HTTP 处理器各管一段

`Microsoft.Extensions.Resilience` 负责注册通用的弹性管道。示例给本地异步任务加超时，用名字注册管道，再从 `ResiliencePipelineProvider<string>` 取出执行。这个入口也可用于给不走 HTTP 的操作加独立策略。

报价请求已有 `HttpClient`，直接使用 HTTP 专用包。它认识 HTTP 响应和异常，也负责组合标准处理器的策略。示例把总等待设为 2.5 秒，把单次尝试限制在 1 秒，允许最多两次重试。为了便于观察，请求间隔采用固定值：

```csharp
options.TotalRequestTimeout.Timeout = TimeSpan.FromSeconds(2.5);
options.AttemptTimeout.Timeout = TimeSpan.FromSeconds(1);
options.Retry.MaxRetryAttempts = 2;
options.Retry.Delay = TimeSpan.FromMilliseconds(150);
options.Retry.BackoffType = DelayBackoffType.Constant;
options.Retry.UseJitter = false;
options.Retry.DisableForUnsafeHttpMethods();
```

重试两次意味着一次初始调用加最多两次重试。总超时覆盖尝试和尝试之间的等候，预算用完时后续尝试也会结束。这里的报价 GET 只读取价格。给扣款或下单操作启用重试前，应先约定幂等键和重复请求结果，让同一笔动作只产生一份业务记录。

## 让 503 和慢响应分别出现

在示例根目录启动依赖和服务。报价服务的本地地址默认是 `http://127.0.0.1:5081`。

```powershell
docker compose up -d --wait
dotnet run --project Quotes.Api --no-launch-profile -- --urls http://127.0.0.1:5081
```

保留报价进程，在另一个终端启动订单 API：

```powershell
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
```

在根目录创建一笔订单，然后分别触发两类故障：

```powershell
$id = (Invoke-RestMethod http://127.0.0.1:5080/orders -Method Post -ContentType application/json -InFile requests/valid-order.json).id
curl.exe -i "http://127.0.0.1:5080/orders/$id/shipping-quote?scenario=flaky"
curl.exe -i "http://127.0.0.1:5080/orders/$id/shipping-quote?scenario=slow"
```

对这个新 ID，`flaky` 的前两次报价返回 `503`，第三次返回成功，订单 API 最终给出 `200`。观察服务端的尝试日志，能分清三次报价调用与一次订单 API 请求。`slow` 每次在发响应头之前等三秒，受单次和总超时约束，订单 API 转成 `504`。

## 持续失败时，让调用暂时停下来

订单 API 的同一个报价客户端共享断路器状态。把参数改为 `scenario=down`，在短时间内连发足够多的请求，持续 `503` 达到采样窗口内的阈值后会打开断路器。订单 API 仍会回 `503`，这时查看报价服务日志，会发现部分请求已经在客户端被拦下。断路器的最小吞吐量按它看到的下游尝试计数，一次带重试的上游请求可能贡献多次。

如果一开始就失败，先检查两个服务的端口和 `Quotes__BaseUrl`。重复做 `flaky` 时可以换新订单 ID。验证断路时最好从一次新的订单进程开始，避免上一轮演练留下的共享状态影响结果。下一篇会把两端日志、请求耗时和同一条追踪放进一个面板。

## 参考

- [微软 .NET HTTP 弹性文档](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)
- [微软 .NET 通用弹性管道文档](https://learn.microsoft.com/en-us/dotnet/core/resilience/)
