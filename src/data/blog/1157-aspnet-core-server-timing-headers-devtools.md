---
pubDatetime: 2026-11-30T08:24:00+08:00
title: "用 Server-Timing 在 DevTools 看后端耗时"
description: "在 ASP.NET Core 里写 Server-Timing 响应头，让数据库和 API 耗时直接显示在 Chrome、Edge、Firefox 的 DevTools 中。含中间件、度量、OpenTelemetry 复用和访问限制。"
tags: [".NET", "ASP.NET Core", "Observability"]
slug: "aspnet-core-server-timing-headers-devtools"
ogImage: "../../assets/1157/01-cover.jpg"
source: "https://blog.maartenballiauw.be/posts/2026-10-22-server-timing-headers-in-aspnet-core/"
---

浏览器 DevTools 的 Network 面板能告诉你 DNS 解析和 TLS 握手各花了多久，轮到服务器时只剩一条 “Waiting for server response”。应用到底是在等数据库，还是在等另一个 API，这条等待条回答不了。

`Server-Timing` 响应头可以补上这一块：应用把自己的测量值写进响应头，Chrome、Edge 和 Firefox 会把它们和浏览器自己收集的耗时放在一起显示。本文跟随 Maarten Balliauw 的示例，在 ASP.NET Core 里用一个中间件加一个 `HttpContext` 特性实现它：中间件记录总耗时，业务代码用 `using` 块追加数据库和下游 API 的耗时，最后用一个开关限制谁能收到这些数字。

已经接入 OpenTelemetry 的团队，追踪后端里大概已有这些数据。但在 DevTools 里查看一个请求时，数据库和 API 耗时就在眼前，省去切换工具的步骤。如果不想自己维护代码，Tomasz Pęczek 的 [Lib.AspNetCore.ServerTiming](https://github.com/tpeczek/dotnet-server-timing) 是存在多年的现成方案。自己写一遍，可以顺便看清各部分如何配合。

示例用到 `System.Threading.Lock`，需要 .NET 9 或更高版本；用更早的版本，把它换成普通的 `object` 锁即可。

## 响应头的格式

`Server-Timing` 的每一项有名称，可选的时长（毫秒）和可选的描述，多项之间用逗号隔开：

```text
Server-Timing: db;dur=23.5;desc="Database query", api;dur=80.1;desc="External API call", total;dur=108.5
```

这里 `db` 是度量名称，`dur=23.5` 是数据库查询花的毫秒数，浏览器把 `desc` 的内容当作显示标签。名称里不能有空格，描述里可以有空格，但要加引号。格式细节见 MDN 的 Server-Timing 页面，该页面标明这个响应头自 2023 年 3 月起已在各主流浏览器中可用。

也可以自定义一个 `X-Processing-Time` 之类的头，只是需要自己做界面去显示。`Server-Timing` 的价值在于浏览器已经知道怎么展示它。

## 用 OnStarting 写入总耗时

先从进入中间件到响应开始之间的时间做起。响应一旦开始就不能再加响应头，所以在 `await next(context)` 之后测量为时已晚。`HttpResponse.OnStarting` 回调正好在响应头发送之前执行，可以在这里记录经过的时间：

```csharp
using System.Diagnostics;
using System.Globalization;

public sealed class ServerTimingMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var startTimestamp = Stopwatch.GetTimestamp();

        context.Response.OnStarting(() =>
        {
            var elapsed = Stopwatch.GetElapsedTime(startTimestamp);
            context.Response.Headers.Append(
                "Server-Timing",
                $"total;dur={elapsed.TotalMilliseconds.ToString("F1", CultureInfo.InvariantCulture)};desc=\"Total\"");
            return Task.CompletedTask;
        });

        await next(context);
    }
}
```

`Stopwatch.GetTimestamp()` 和 `Stopwatch.GetElapsedTime()` 不必为每个请求创建 `Stopwatch` 对象。再加一个扩展方法，就有了熟悉的注册写法：

```csharp
public static class ServerTimingApplicationBuilderExtensions
{
    public static IApplicationBuilder UseServerTiming(this IApplicationBuilder app)
        => app.UseMiddleware<ServerTimingMiddleware>();
}
```

```csharp
var app = builder.Build();

app.UseServerTiming();
app.UseRouting();
app.MapControllers();

app.Run();
```

计时从 `UseServerTiming()` 在管道里的位置开始，排在它前面的中间件不计入。`total` 这个名字也容易引起误解：它统计的是到响应开始为止的时间，不含发送完整个响应体的时间。

在 Chrome 里，这些数据出现在 Network 中选中某个请求后的 Timing 标签页，位于浏览器自带耗时下方的 Server Timing 区域。它们属于携带该响应头的那个响应，可能是一次 API 调用，而不是页面本身。

HTTP 有一个绕开这个限制的办法：trailer，即响应体之后发送的头。Tomasz 的库可以把 `Server-Timing` 作为 trailer 发出，这样度量能包含写出响应体的时间。限制在浏览器支持：原文指出只有 Firefox 在 DevTools（Network，选中请求，Timings）里读取这种 trailer，Chrome、Edge 和 Safari 都忽略它，JavaScript 也无法通过 Fetch API 或 `PerformanceServerTiming` 读到 trailer。下面仍使用普通响应头。

## 让下游代码追加自己的度量

总耗时只给出一个数字，找不到慢在哪里。中间件无法知道一次数据库查询何时开始、何时结束，这件事得由执行查询的代码来报告。

做法是用 `HttpContext.Features` 为当前请求共享一个度量集合。中间件创建它，其他代码通过 `IServerTimingFeature` 追加条目：

```csharp
public readonly record struct ServerTimingMetric(string Name, double DurationMs, string? Description);

public interface IServerTimingFeature
{
    void AddMetric(string name, TimeSpan duration, string? description = null);
    void AddMetric(string name, double durationMs, string? description = null);
    IReadOnlyList<ServerTimingMetric> Metrics { get; }
}
```

同一个请求里可能有多个操作并行，对 `AddMetric` 的调用会重叠，所以列表访问需要加锁，专用的 `System.Threading.Lock` 很合适：

```csharp
public sealed class ServerTimingFeature : IServerTimingFeature
{
    private readonly List<ServerTimingMetric> _metrics = [];
    private readonly Lock _sync = new();

    public void AddMetric(string name, TimeSpan duration, string? description = null)
        => AddMetric(name, duration.TotalMilliseconds, description);

    public void AddMetric(string name, double durationMs, string? description = null)
    {
        lock (_sync)
        {
            _metrics.Add(new ServerTimingMetric(name, durationMs, description));
        }
    }

    public IReadOnlyList<ServerTimingMetric> Metrics
    {
        get
        {
            lock (_sync)
            {
                return _metrics.ToArray();
            }
        }
    }
}
```

拼响应头比简单连接字符串麻烦一点。下面的辅助类把度量名称中不支持的字符替换成下划线，并转义描述里的引号和反斜杠：

```csharp
using System.Globalization;
using System.Text;

public static class ServerTimingHeader
{
    public static string Format(IEnumerable<ServerTimingMetric> metrics)
    {
        var builder = new StringBuilder();

        foreach (var metric in metrics)
        {
            if (builder.Length > 0)
            {
                builder.Append(", ");
            }

            builder.Append(SanitizeName(metric.Name));
            builder.Append(";dur=");
            builder.Append(metric.DurationMs.ToString("F1", CultureInfo.InvariantCulture));

            if (!string.IsNullOrEmpty(metric.Description))
            {
                builder.Append(";desc=\"");
                builder.Append(Escape(metric.Description));
                builder.Append('"');
            }
        }

        return builder.ToString();
    }

    private static string SanitizeName(string name)
    {
        if (string.IsNullOrEmpty(name))
        {
            return "unnamed";
        }

        return string.Create(name.Length, name, static (buffer, source) =>
        {
            for (var i = 0; i < source.Length; i++)
            {
                var c = source[i];
                buffer[i] = char.IsAsciiLetterOrDigit(c) || c is '_' or '-' ? c : '_';
            }
        });
    }

    private static string Escape(string description)
        => description.Replace("\\", "\\\\").Replace("\"", "\\\"");
}
```

中间件现在先创建特性供下游使用。`OnStarting` 执行时，已收集的度量都在特性里，可以一并写入响应头：

```csharp
using System.Diagnostics;

public sealed class ServerTimingMiddleware(RequestDelegate next)
{
    public async Task InvokeAsync(HttpContext context)
    {
        var feature = new ServerTimingFeature();
        context.Features.Set<IServerTimingFeature>(feature);

        var startTimestamp = Stopwatch.GetTimestamp();

        context.Response.OnStarting(() =>
        {
            feature.AddMetric("total", Stopwatch.GetElapsedTime(startTimestamp), "Total");

            var header = ServerTimingHeader.Format(feature.Metrics);
            if (header.Length > 0)
            {
                context.Response.Headers.Append("Server-Timing", header);
            }

            return Task.CompletedTask;
        });

        await next(context);
    }
}
```

直接调用 `AddMetric` 可行，但每个需要测量的地方都要重复计时代码。原文作者更喜欢在被测操作外面套一个 `using` 块，块结束时自动记录时长：

```csharp
using System.Diagnostics;

public static class ServerTimingExtensions
{
    public static IDisposable Measure(this HttpContext context, string name, string? description = null)
    {
        var feature = context.Features.Get<IServerTimingFeature>();
        return feature is null
            ? NullScope.Instance
            : new TimingScope(feature, name, description);
    }

    private sealed class TimingScope(IServerTimingFeature feature, string name, string? description)
        : IDisposable
    {
        private readonly long _startTimestamp = Stopwatch.GetTimestamp();

        public void Dispose()
            => feature.AddMetric(name, Stopwatch.GetElapsedTime(_startTimestamp), description);
    }

    private sealed class NullScope : IDisposable
    {
        public static readonly NullScope Instance = new();
        public void Dispose() { }
    }
}
```

特性不存在时，`Measure()` 返回一个什么也不做的作用域，所以中间件被关闭后，端点里的测量代码可以原样保留。下面的端点把数据库查询和定价服务调用分开计时：

```csharp
app.MapGet("/api/products", async (HttpContext context, ProductRepository repository, PricingClient pricing) =>
{
    List<Product> products;

    using (context.Measure("db", "Database query"))
    {
        products = await repository.GetAllAsync();
    }

    using (context.Measure("pricing", "Pricing service"))
    {
        await pricing.EnrichAsync(products);
    }

    return Results.Ok(products);
});
```

处理同一请求的服务类可以通过 `IHttpContextAccessor` 取得上下文。请求之外 `accessor.HttpContext` 可能为 `null`，调用 `Measure()` 之前要先检查。空作用域只覆盖特性缺失的情况，不覆盖上下文缺失。

验证方式：访问这个端点后，在 DevTools 的 Network 里选中 `/api/products`，Timing 标签页的 Server Timing 区域应出现 `Database query`、`Pricing service` 和 `Total` 三行。

## 复用 OpenTelemetry 已有的数据

接入 OpenTelemetry 的项目里，一部分工作可能已经用 `Activity` 做过埋点，有两种办法复用。第一种适用于代码手里已有耗时：把它存进一个双方约定前缀的标签。

关键在于，标签必须落在 ASP.NET Core 为传入请求创建的那个请求 activity 上。数据访问代码里的 `Activity.Current` 往往是子 span（比如 EF Core 或 SqlClient 创建的），中间件看不到子 span 上的标签。`IHttpActivityFeature` 能直接给出请求 activity：

```csharp
using Microsoft.AspNetCore.Http.Features;

// Somewhere in code that has access to the HttpContext
context.Features.Get<IHttpActivityFeature>()?.Activity
    .SetTag("timing.db", elapsed.TotalMilliseconds);
```

然后把同一个 activity 上所有 `timing.*` 前缀的标签复制出来：

```csharp
private static void CopyActivityTags(HttpContext context, IServerTimingFeature feature)
{
    var activity = context.Features.Get<IHttpActivityFeature>()?.Activity;
    if (activity is null)
    {
        return;
    }

    foreach (var tag in activity.TagObjects)
    {
        if (!tag.Key.StartsWith("timing.", StringComparison.Ordinal))
        {
            continue;
        }

        if (tag.Value is double durationMs)
        {
            feature.AddMetric(tag.Key["timing.".Length..], durationMs);
        }
    }
}
```

`CopyActivityTags()` 应放在中间件的 `OnStarting` 回调里，在格式化响应头之前调用。`timing.*` 只是这个示例的约定，OpenTelemetry 不会自动添加。要看的耗时若已经在子 span 上，下面的办法更合适。

第二种办法是 `ActivityListener`。它能记录自己 `ActivitySource` 中已结束 activity 的时长，不需要额外标签：

```csharp
builder.Services.AddHttpContextAccessor();
var app = builder.Build();

var accessor = app.Services.GetRequiredService<IHttpContextAccessor>();
ActivitySource.AddActivityListener(new ActivityListener
{
    ShouldListenTo = source => source.Name.StartsWith("MyApp.", StringComparison.Ordinal),
    Sample = (ref ActivityCreationOptions<ActivityContext> _) => ActivitySamplingResult.AllData,
    ActivityStopped = activity =>
    {
        accessor.HttpContext?
            .Features.Get<IServerTimingFeature>()?
            .AddMetric(activity.OperationName, activity.Duration, activity.DisplayName);
    }
});
```

要有选择地把 activity 变成响应头条目。为结果集里的每一行都记一条，响应头会变得很大，一长串几乎相同的度量在 DevTools 里也没有用处。

## 限制谁能看到这些数字

精确的内部耗时属于信息泄露。探测接口的人可以由此知道哪些操作开销大、某次查找是否命中缓存。样本足够多时，甚至能推断某个用户是否存在，或需要多大负载才能压垮数据库。MDN 也提醒，该响应头可能暴露敏感的应用和基础设施信息，要根据用途决定发送哪些指标、何时发送、给谁看，例如只对已认证用户显示。

原文用选项对象上的谓词控制开关，这样中间件里不必写死环境或授权策略：

```csharp
public sealed class ServerTimingOptions
{
    public Func<HttpContext, bool> ShouldEmit { get; set; } = static _ => false;
}
```

中间件接收 `IOptions<ServerTimingOptions>`，先检查 `ShouldEmit`。返回 `false` 时直接交给下一个中间件，不安装特性，也不启动计时器：

```csharp
using System.Diagnostics;
using Microsoft.Extensions.Options;

public sealed class ServerTimingMiddleware(RequestDelegate next, IOptions<ServerTimingOptions> options)
{
    private readonly ServerTimingOptions _options = options.Value;

    public async Task InvokeAsync(HttpContext context)
    {
        if (!_options.ShouldEmit(context))
        {
            await next(context);
            return;
        }

        var feature = new ServerTimingFeature();
        context.Features.Set<IServerTimingFeature>(feature);

        // ... the rest is unchanged
    }
}
```

谓词在启动时配置：

```csharp
builder.Services.Configure<ServerTimingOptions>(options =>
{
    options.ShouldEmit = context =>
        context.RequestServices.GetRequiredService<IHostEnvironment>().IsDevelopment()
        || context.User.IsInRole("Diagnostics");
});
```

这个策略在开发环境发出响应头，其他环境只对属于 `Diagnostics` 角色的已认证用户发出。反向代理或 CDN 也可以把它剥掉作为额外防线，但只靠这一层，代理配置一变保护就失效。

这里有一个副作用：谓词读取 `context.User`，它在认证执行之后才有值，所以中间件要往管道后面移：

```csharp
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();
app.UseServerTiming();
app.MapControllers();
```

这样 `total` 从认证之后才开始计时，不再覆盖整个请求。想测整个请求的话，就改用不依赖已认证用户的条件（比如环境或某个请求头），让中间件留在管道前部。

## 在 JavaScript 里读取

这些度量也能通过 Performance Timeline API 在 JavaScript 里读取：navigation 和 resource 条目都带有 `serverTiming` 集合。下面的例子观察 resource 条目：

```javascript
new PerformanceObserver(list => {
  for (const entry of list.getEntries()) {
    for (const timing of entry.serverTiming ?? []) {
      console.log(
        `${entry.name}: ${timing.name} = ${timing.duration}ms (${timing.description})`
      );
    }
  }
}).observe({ type: "resource", buffered: true });
```

跨域请求有一处容易踩坑：前端在 `app.example.com`，调用 `api.example.com` 时，除非响应还带有允许调用方来源的 `Timing-Allow-Origin` 头，浏览器会向 JavaScript 隐藏 `serverTiming` 条目。DevTools 仍然能显示它们，所以排查时会让人困惑。

这样，前端上报可以把服务端度量和浏览器观察到的时长放在一起。两者描述请求的不同部分：数据库查询很快，不代表响应很快到达了用户。

## 为中间件写测试

测试响应头的格式和中间件行为，不必启动完整应用。测试需要触发 `OnStarting` 回调，可以借助一个自定义的响应特性：

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Http.Features;

internal sealed class TestResponseFeature : HttpResponseFeature
{
    private readonly List<(Func<object, Task> Callback, object State)> _callbacks = [];

    public override bool HasStarted => false;

    public override void OnStarting(Func<object, Task> callback, object state)
        => _callbacks.Add((callback, state));

    public async Task FireOnStartingAsync()
    {
        foreach (var (callback, state) in _callbacks)
        {
            await callback(state);
        }
    }
}
```

测试本身：

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.Extensions.Options;
using Xunit;

[Fact]
public async Task Writes_metrics_added_by_downstream_code()
{
    var responseFeature = new TestResponseFeature();
    var context = new DefaultHttpContext();
    context.Features.Set<IHttpResponseFeature>(responseFeature);

    var options = Options.Create(new ServerTimingOptions { ShouldEmit = _ => true });
    var middleware = new ServerTimingMiddleware(
        next: ctx =>
        {
            ctx.Features.Get<IServerTimingFeature>()!.AddMetric("db", 23.5, "Database query");
            return Task.CompletedTask;
        },
        options);

    await middleware.InvokeAsync(context);
    await responseFeature.FireOnStartingAsync();

    var header = context.Response.Headers["Server-Timing"].ToString();
    Assert.Contains("db;dur=23.5;desc=\"Database query\"", header);
    Assert.Contains("total;dur=", header);
}
```

要覆盖真实的中间件管道，`WebApplicationFactory<T>` 更合适。它还能按应用实际配置的策略，验证哪些响应带有这个响应头。

## 上线前的取舍

跨多个服务排查问题时，OpenTelemetry 仍是首选。只想回答“这一个请求为什么慢”，Network 面板的一次点击就够了。不想维护这段代码，可以直接用 Lib.AspNetCore.ServerTiming。无论选哪一种，上线前先把 `ShouldEmit` 的条件定下来，确认生产环境的普通用户收不到这些数据。

## 参考

- [Server-Timing Headers in ASP.NET Core: Backend Metrics in Browser DevTools](https://blog.maartenballiauw.be/posts/2026-10-22-server-timing-headers-in-aspnet-core/)
- [MDN：Server-Timing header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Server-Timing)
- [MDN：Timing-Allow-Origin header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Timing-Allow-Origin)
- [MDN：PerformanceServerTiming](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceServerTiming)
- [Lib.AspNetCore.ServerTiming（GitHub）](https://github.com/tpeczek/dotnet-server-timing)
