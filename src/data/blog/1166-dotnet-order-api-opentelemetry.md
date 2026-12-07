---
pubDatetime: 2026-12-07T12:54:09+08:00
title: "OpenTelemetry｜追踪一次报价超时"
description: "订单接口返回 504 时，沿一条 Trace 查看进入订单 API 的请求、向报价服务发出的尝试和下游日志。用 OpenTelemetry .NET 收集三类信号，通过 OTLP 导出到本机 Aspire Dashboard。"
tags: ["dotnet", "OpenTelemetry", "Aspire", "dotnet-order-api"]
slug: "dotnet-order-api-opentelemetry"
ogImage: "../../assets/1166/01-cover.jpg"
source: "https://opentelemetry.io/docs/languages/dotnet/getting-started/"
---

订单 API 返回 `504` 时，单看入口日志只能知道请求超时。把订单和报价两端的遥测都发到 Aspire Dashboard，就能在同一个 Trace 上找到订单 API 的入站请求、向报价服务发出的尝试，以及报价端记录的日志。沿着这条链路，可以判断时间花在了哪一段。

这是 .NET 订单 API 第 6 篇。准备 .NET 10 SDK、Docker 和上一章的故障场景。本机 Dashboard 接收三个信号。追踪记录一次请求经过哪些操作，指标把许多次请求汇总成次数和耗时分布，日志保存具体事件及其上下文。 [本篇源码压缩包](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-06/src/assets/1166/order-api.zip)

Git 标签为 `dotnet-order-api-06`。

## 把同一请求在两端连起来

订单 API 和报价 API 都用 ASP.NET Core 的入站追踪。订单端使用 `HttpClient` 发报价请求时，会在出站调用上记录操作并传递追踪上下文。报价服务收到它后，两端的操作可由同一个 Trace ID 关联。服务名分别设为 `orders-api` 与 `quotes-api`，在面板里可以分开筛选。

```csharp
builder.Services.AddOpenTelemetry()
    .ConfigureResource(resource => resource.AddService(serviceName))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation())
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()
        .AddHttpClientInstrumentation())
    .WithLogging(_ => { }, options => options.IncludeFormattedMessage = true)
    .UseOtlpExporter();
```

这段配置写在共享的 `Telemetry` 项目里。OTLP 是遥测数据的传输协议，Dashboard 是本地接收和查看这些数据的工具。日志在活动的请求上下文里产生时，OpenTelemetry 的日志提供程序会附上对应的 Trace ID 和 Span ID。这里不需要自己给每个日志消息拼一份关联字段。

## 启动面板并重跑一次慢报价

解压后从根目录启动 Compose，打开 `http://127.0.0.1:18888`。示例把界面与 OTLP 接收端口都绑定到本机回环地址，免登录配置用于本机练习：

```powershell
docker compose up -d --wait
```

分别在两个终端设定导出地址和协议，再启动对应服务。下列命令以报价服务为例，订单服务同样设置两个环境变量，项目和端口改成 `Orders.Api` 与 `5080`：

```powershell
$env:OTEL_EXPORTER_OTLP_ENDPOINT = "http://127.0.0.1:4318"
$env:OTEL_EXPORTER_OTLP_PROTOCOL = "http/protobuf"
dotnet run --project Quotes.Api --no-launch-profile -- --urls http://127.0.0.1:5081
```

在另一个终端创建订单，触发 `slow`。面板接收遥测可能稍晚于 HTTP 响应，保留服务进程运行片刻。

```powershell
$id = (Invoke-RestMethod http://127.0.0.1:5080/orders -Method Post -ContentType application/json -InFile requests/valid-order.json).id
curl.exe -i "http://127.0.0.1:5080/orders/$id/shipping-quote?scenario=slow"
```

## 顺着 Trace 看见等待发生在哪边

进入 Dashboard 的追踪页面，找 `orders-api` 的报价请求。展开操作，可以看到出站 HTTP 尝试和报价端对应的服务端操作。对照 `quotes-api` 的 `Quote slow attempt` 日志，就能区别入口等待和下游执行。重复触发两组请求时，可同时查看 `http.server.request.duration` 来比较请求时长的分布，再回到某一次异常追踪核对细节。

面板完全收不到数据时，先让两边使用同一协议和地址。这里的 `4318` 对应 HTTP/protobuf。只有一边可见时，检查是否两边启动前都设置了环境变量，再核对服务名与当前筛选条件。后续增加仪表时，保留少量稳定的指标维度。订单 ID 可以用于调试某次追踪，但应避免作为指标维度，避免为每个订单生成一组单独的时间序列。

## 参考

- [OpenTelemetry .NET 快速入门](https://opentelemetry.io/docs/languages/dotnet/getting-started/)
- [OpenTelemetry .NET 日志关联](https://opentelemetry.io/docs/languages/dotnet/logs/correlation/)
- [使用 Aspire Dashboard 独立接收遥测](https://aspire.dev/dashboard/standalone/)
