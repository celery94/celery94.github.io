---
pubDatetime: 2026-11-30T08:20:00+08:00
title: ".NET 11 Runtime Async 改变了什么"
description: ".NET 11 的 Runtime Async 把 async 方法的挂起与恢复交给运行时。对照 IL、实时堆栈和调试体验，看清开启方式、能得到的变化，以及预览阶段需要自己验证的边界。"
tags: [".NET", "C#", "Async"]
slug: "dotnet-11-runtime-async-runtime-takes-over-await"
ogImage: "../../assets/1156/01-cover.jpg"
source: "https://www.meziantou.net/dotnet-11-runtime-async-the-runtime-takes-over-await.htm"
---

同一个 `SumPageSizesAsync` 方法，用传统方式编译，会得到一个实现 `IAsyncStateMachine` 的嵌套结构体，其中 `MoveNext` 就有 477 字节 IL。在 .NET 11 开启 Runtime Async 后，整个方法只剩 82 字节 IL，里面还是你写的循环和局部变量，`await` 变成了对 `AsyncHelpers` 的调用。

变化的根源是分工：过去由 C# 编译器把 async 方法改写成状态机，.NET 11 开始由运行时负责挂起和恢复。直接收益体现在三个地方：生成的 IL 更短，实时堆栈少了一串构建器帧，调试器里停下的就是你写的那个方法。这项功能目前仍是预览，需要在项目里显式开启，下面按 Meziantou 的示例逐项对照。

## 一行属性开启 Runtime Async

在以 `net11.0` 为目标的项目里，往 `csproj` 加一段：

```xml
<PropertyGroup>
  <Features>$(Features);runtime-async=on</Features>
</PropertyGroup>
```

原文的示例把同一份源码编译了两次，一次带这个属性，一次设置 `<UseRuntimeAsync>false</UseRuntimeAsync>`，方便直接比较两种产物。微软 .NET 11 运行时新功能页面给出的开启方式与此一致，并补充说明 `net11.0` 项目使用它时不再需要 `<EnablePreviewFeatures>true</EnablePreviewFeatures>`。

早期预览版用过 `DOTNET_RuntimeAsync` 和 `UNSUPPORTED_RuntimeAsync` 两个环境变量，现在都已移除，只认项目属性。想对某个项目关闭，就把 `UseRuntimeAsync` 设为 `false`。

还有一点会影响你对结果的预期：.NET 11 自带的运行时库已经按这种方式编译。你的代码即使没有开启，`await` 进入 `System.Threading.Tasks` 的那部分调用，也已经走在运行时路径上。

## IL 里只剩下你写的方法

原文用的被测方法如下：

```csharp
public static async Task<int> SumPageSizesAsync(string[] pages)
{
    var total = 0;
    foreach (var page in pages)
    {
        var content = await LoadAsync(page);
        total += content.Length;
    }
    await Task.Yield();
    return total;
}
```

传统编译会生成 `<SumPageSizesAsync>d__0` 状态机，带提升后的字段，`MoveNext` 有 477 字节。开启 Runtime Async 后，反编译出的方法体大致如下（中间省略部分指令）：

```text
.method public hidebysig static
    class [System.Runtime]System.Threading.Tasks.Task`1<int32> SumPageSizesAsync (
        string[] pages
    ) cil managed flags(2000)
{
    // Code size: 82 (0x52)
    .locals init (
        [0] int32,
        [1] string[],
        [2] int32,
        [3] string,
        [4] valuetype YieldAwaitable/YieldAwaiter,
        [5] valuetype YieldAwaitable
    )
    IL_000b: call class Task`1<string> PageLoader::LoadAsync(string)
    IL_0010: call !!0 AsyncHelpers::Await<string>(class Task`1<!!0>)
    ...
    IL_003b: call instance bool YieldAwaitable/YieldAwaiter::get_IsCompleted()
    IL_0040: brtrue.s IL_0049
    IL_0042: ldloc.s 4
    IL_0044: call void AsyncHelpers::UnsafeAwaitAwaiter<YieldAwaiter>(!!0)
    IL_0049: ldloca.s 4
    IL_004b: call instance void YieldAwaitable/YieldAwaiter::GetResult()
    IL_0050: ldloc.0
    IL_0051: ret
}
```

这段 IL 有四处值得对照：

- 方法签名上的 `flags(2000)` 对应 `MethodImplOptions.Async`。这是新增的全部元数据，意思是告诉运行时：这个方法可能挂起。
- 方法体保留了原始结构。循环、累加器和普通局部变量都在，没有 `<>1__state`，没有 `switch`，也没有 `MoveNext`。`total` 是真正的局部变量 `[0]`，运行时在挂起时保存整个栈帧，编译器不必把它提升成字段。
- 对 `Task<T>`，编译器只发出一次 `AsyncHelpers.Await` 调用，取代了保存状态、注册续体的整套流程。遇到任意 awaiter 时，仍然先检查 `IsCompleted`，只有确实需要挂起才调用 `AsyncHelpers.UnsafeAwaitAwaiter`，所以同步完成的快速路径还在。
- 体积上，82 字节对 477 字节，还没算状态机类型和启动它的存根方法。原文统计整个程序集，14 个类型减到了 3 个。

## 实时堆栈里不再有构建器帧

最容易看到的变化出现在实时堆栈上。示例让三层 async 方法互相调用，再打印当前堆栈。

未开启 Runtime Async 时：

```text
   at RuntimeAsyncSample.PageLoader.InnerAsync()
   at System.Runtime.CompilerServices.AsyncMethodBuilderCore.Start[TStateMachine](TStateMachine& stateMachine)
   at RuntimeAsyncSample.PageLoader.InnerAsync()
   at RuntimeAsyncSample.PageLoader.MiddleAsync()
   at System.Runtime.CompilerServices.AsyncMethodBuilderCore.Start[TStateMachine](TStateMachine& stateMachine)
   at RuntimeAsyncSample.PageLoader.MiddleAsync()
   at RuntimeAsyncSample.PageLoader.OuterAsync()
   at System.Runtime.CompilerServices.AsyncMethodBuilderCore.Start[TStateMachine](TStateMachine& stateMachine)
   at RuntimeAsyncSample.PageLoader.OuterAsync()
   at RuntimeAsyncSample.PageLoader.PrintLiveStackTraceAsync()
   ...
```

开启后：

```text
   at RuntimeAsyncSample.PageLoader.InnerAsync()
   at RuntimeAsyncSample.PageLoader.MiddleAsync()
   at RuntimeAsyncSample.PageLoader.OuterAsync()
   at RuntimeAsyncSample.PageLoader.PrintLiveStackTraceAsync()
   at Program.<Main>$(String[] args)
```

每个方法只出现一次，顺序就是调用顺序。`AsyncMethodBuilderCore.Start` 帧和重复的方法名都消失了，因为不再有构建器去启动状态机，方法本身直接在栈上。性能分析器、调试器的调用堆栈窗口，以及在日志里抓取堆栈的诊断代码，读到的都是这份更短的结果。微软文档里的同类示例给出了相同方向的数字：关闭时 13 帧，开启后 5 帧。

### 恢复之后的堆栈

上面的堆栈抓在任何挂起发生之前，每个 `await` 都同步完成，调用链还完整地留在栈上。示例另外在最内层方法里 `await Task.Delay(1)`，等它在线程池线程上恢复后再打印一次。

未开启时，恢复的方法和完成任务的计时器之间隔着六个状态机与 `ExecutionContext` 帧：

```text
   at RuntimeAsyncSample.PageLoader.InnerSuspendedAsync()
   at System.Runtime.CompilerServices.AsyncTaskMethodBuilder`1.AsyncStateMachineBox`1.ExecutionContextCallback(Object s)
   at System.Threading.ExecutionContext.RunInternal(ExecutionContext executionContext, ContextCallback callback, Object state)
   at System.Runtime.CompilerServices.AsyncTaskMethodBuilder`1.AsyncStateMachineBox`1.MoveNext(Thread threadPoolThread, Flags flags)
   at System.Runtime.CompilerServices.AsyncTaskMethodBuilder`1.AsyncStateMachineBox`1.MoveNext(Thread threadPoolThread)
   at System.Runtime.CompilerServices.AsyncTaskMethodBuilder`1.AsyncStateMachineBox`1.MoveNext()
   at System.Threading.Tasks.AwaitTaskContinuation.RunOrScheduleAction(IAsyncStateMachineBox box, Boolean allowInlining)
   at System.Threading.Tasks.Task.RunContinuations(Object continuationObject)
   at System.Threading.Tasks.Task.TrySetResult()
   at System.Threading.Tasks.Task.DelayPromise.CompleteTimedOut()
   at System.Threading.TimerQueueTimer.Fire(Boolean isThreadPool)
   ...
```

开启后只剩：

```text
   at RuntimeAsyncSample.PageLoader.InnerSuspendedAsync()
   at System.Threading.Tasks.Task.RunContinuations(Object continuationObject)
   at System.Threading.Tasks.Task.TrySetResult()
   at System.Threading.Tasks.Task.DelayPromise.CompleteTimedOut()
   at System.Threading.TimerQueueTimer.Fire(Boolean isThreadPool)
   ...
```

两份输出里都没有 `MiddleSuspendedAsync` 和 `OuterSuspendedAsync`。这条线程上没有谁调用过 `InnerSuspendedAsync`：计时器完成了任务，运行时恢复了这个方法，它的调用者早就返回了。Runtime Async 改变的是恢复的方式，调用者已经返回这件事没有变。要知道谁在等这个恢复后的方法，仍然需要能顺着续体链追踪的工具，比如调试器的 Parallel Stacks 窗口。

## 调试器里停下的就是你写的方法

单步调试也随之简化。你步进的是自己写的方法，不再是顶部带 `switch` 的 `MoveNext`。断点能直接绑定在 Runtime Async 方法里，步过 `await` 时不会落进生成的基础设施代码。局部变量也是普通局部变量，不必在状态机里找名为 `<total>5__2` 的字段。

这个改善有范围。原文特别说明，异常的堆栈跟踪本来就看起来正常，因为 `ExceptionDispatchInfo` 会清理它们，开启前后包括挂起之后都完全相同。变化发生在程序运行过程中，也就是你给一个卡住的进程附加调试器时看到的那一屏。

## 挂起交给运行时之后

Runtime Async 的规范对具体机制有意写得宽松：编译器声明方法在哪里可能挂起，运行时决定怎么挂起。两种形态的分工如下：

- .NET 10 的编译器改写：生成状态机类型，局部变量变成字段，方法体变成 `MoveNext` 里的 `switch`，由构建器装箱并调度。
- .NET 11 的 Runtime Async：编译器给方法打上 `Async` 标记，方法体保持原样，`await` 变成 `AsyncHelpers.Await`，运行时保存栈帧并负责恢复。

运行时掌控挂起之后，能做编译器做不到的事：在多次调用之间复用续体对象，跳过没有变化的局部变量的保存，让 JIT 内联那些所有 `await` 都同步完成的 async 方法。原文把这些优化的实测留给了系列的下一篇，这里没有数字可引用。微软文档也提到运行时会更积极地复用续体对象，并且支持 NativeAOT 和 ReadyToRun。

## 用到自己项目之前

这项功能适合先在测试项目或分支里开启，对比三件事：栈信息是否更好读，调试步进是否顺畅，吞吐和程序集体积有没有变化。微软运行时团队也在征集这类报告，正反两面的反馈都欢迎。

开启前先确认边界：

- 它仍是预览功能，原文也提醒以你实际使用的 SDK 为准，升级 SDK 后需要重新验证。
- 恢复后的堆栈里仍然看不到已经返回的调用者，排查“谁在等我”依然要靠 Parallel Stacks 之类的工具。
- 异常堆栈本来就整洁，开启后异常信息不会有额外变化。
- 整个应用只依赖库代码时更容易整体迁移，因为 .NET 运行时库已经全部采用这种编译方式。

原文所在系列的下一篇会用同一组基准测试对比 .NET 10 与 .NET 11（开启和关闭 Runtime Async）。想判断它值不值得在生产里启用，等到有了那组数据再决定更稳妥。

## 参考

- [.NET 11 runtime async: the runtime takes over await](https://www.meziantou.net/dotnet-11-runtime-async-the-runtime-takes-over-await.htm)
- [What's new in the .NET 11 runtime](https://learn.microsoft.com/en-us/dotnet/core/whats-new/dotnet-11/runtime)
- [Runtime async design specification](https://github.com/dotnet/runtime/blob/main/docs/design/specs/runtime-async.md)
