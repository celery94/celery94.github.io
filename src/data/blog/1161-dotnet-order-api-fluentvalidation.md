---
pubDatetime: 2026-12-07T12:20:24+08:00
title: "FluentValidation｜一次返回下单错误"
description: "订单邮箱、收货地址和商品数量同时填错时，客户端应该一次拿全错误。用 FluentValidation 给 ASP.NET Core Minimal API 写集合规则，返回带字段路径的 400，再发一笔有效订单验证。"
tags: ["dotnet", "ASP.NET Core", "FluentValidation", "dotnet-order-api"]
slug: "dotnet-order-api-fluentvalidation"
ogImage: "../../assets/1161/01-cover.jpg"
source: "https://docs.fluentvalidation.net/en/latest/aspnet.html"
---

邮箱少了 `@`，收货地址是空字符串，第一件商品的数量填了 `0`。如果下单接口只回第一条错误，用户得改一次、提交一次。用 FluentValidation 给请求和商品明细各写一个校验器，在 Minimal API 的入口调用 `ValidateAsync`，就能把这些错误放进同一份 `400` 响应。

这是 .NET 订单 API 系列的第 1 篇。练习只需要 .NET 10 SDK，订单暂存在进程内存。用下面的请求先看校验结果，修正请求后再检验正常的下单路径。 [本篇可运行源码](https://github.com/celery94/celery94.github.io/raw/refs/tags/dotnet-order-api-01/src/assets/1161/order-api.zip)

Git 标签为 `dotnet-order-api-01`。

## 先约定客户端要收到的字段路径

`POST /orders` 接受邮箱、地址和一个商品明细数组。每条明细有商品编码 `sku` 和购买数量 `quantity`。这次故意提交三处错误：

```json
{
  "email": "bad",
  "shippingAddress": "",
  "items": [{ "sku": "BOOK-01", "quantity": 0 }]
}
```

客户端需要从 `errors` 取到 `Email`、`ShippingAddress` 和 `Items[0].Quantity`。最后一个键除了字段名还带下标，表单可以直接定位第一条明细。示例沿用 FluentValidation 的 C# 属性路径。如果现有客户端只认 camelCase，先定义错误字段的映射规则，再把它作为公开接口约定。

## 给订单和明细分别写规则

示例用 `RuleFor` 处理单个属性，用 `RuleForEach` 逐项调用明细校验器。在解压目录执行 `dotnet list Orders.Api package` 可以看到本篇锁定的 FluentValidation 版本。

```csharp
public sealed class CreateOrderLineValidator : AbstractValidator<CreateOrderLine>
{
    public CreateOrderLineValidator()
    {
        RuleFor(line => line.Sku)
            .Cascade(CascadeMode.Stop)
            .NotEmpty().WithMessage("请填写商品编码。")
            .MaximumLength(32).WithMessage("商品编码不能超过 32 个字符。");

        RuleFor(line => line.Quantity)
            .InclusiveBetween(1, 99).WithMessage("购买数量必须在 1 到 99 之间。");
    }
}
```

空数组的错误挂在集合字段 `Items` 上。数组里有元素时，逐项检查会把问题定位到下标。例如第二个元素是 `null` 时，`NotNull()` 会把错误挂在 `Items[1]`。

```csharp
RuleFor(order => order.Items)
    .Cascade(CascadeMode.Stop)
    .NotEmpty().WithMessage("订单至少需要一条明细。")
    .Must(items => items!.Count <= 20).WithMessage("订单最多包含 20 条明细。");

RuleForEach(order => order.Items!)
    .NotNull().WithMessage("商品明细不能为空。")
    .SetValidator(new CreateOrderLineValidator());
```

`CascadeMode.Stop` 在这一条链上遇到错误就停下来，所以集合为空时不会再读它的 `Count`。邮箱也可以用同样的写法，先检查必填，再检查长度和格式。其他属性的规则仍会执行，最后得到同一份错误字典。

## 把 400 留在接口入口

在服务注册处加入 `AddScoped<IValidator<CreateOrderRequest>, CreateOrderValidator>()`，处理函数就能直接接收校验器。把校验放在创建订单之前，取消请求时也能把 `CancellationToken` 传给异步规则。下面是端点中负责校验的三行：

```csharp
var validation = await validator.ValidateAsync(request, cancellationToken);
if (!validation.IsValid)
    return Results.ValidationProblem(validation.ToDictionary());
```

`Results.ValidationProblem` 把字典写进 Problem Details 响应。请求若能解析成 DTO，字段错误就在这里归集。JSON 自身无法解析时，例如把对象写成不完整的 JSON，请求会在模型绑定阶段失败，此时端点还没拿到 DTO。

## 用两次请求验收

解压示例，在项目根目录启动服务。下列命令以 PowerShell 执行：

```powershell
dotnet run --project Orders.Api --no-launch-profile -- --urls http://127.0.0.1:5080
```

新开一个终端，留在同一目录：

```powershell
curl.exe -i -H "Content-Type: application/json" --data-binary "@requests/invalid-order.json" http://127.0.0.1:5080/orders
curl.exe -i -H "Content-Type: application/json" --data-binary "@requests/valid-order.json" http://127.0.0.1:5080/orders
```

第一条应返回 `400`，`errors` 同时包含三个字段。第二条应返回 `201`，沿响应的 `Location` 再发一次 GET，可以读回刚才创建的订单。遇到只有一条错误的响应，先检查是否把整个校验器设成了遇错即停，再核对 `RuleForEach` 接到的是哪一层数组。

必填、字段长度和单条购买数量属于请求约束。库存能否扣减以及订单状态能否推进，要在写入时按数据库当前状态决定。下一篇会把订单写入 PostgreSQL，再用 Dapper 做可翻页的订单列表。

## 参考

- [FluentValidation 在 ASP.NET Core 与 Minimal API 中的用法](https://docs.fluentvalidation.net/en/latest/aspnet.html)
- [FluentValidation 集合校验](https://docs.fluentvalidation.net/en/latest/collections.html)
- [FluentValidation 规则级联](https://docs.fluentvalidation.net/en/latest/cascade.html)
