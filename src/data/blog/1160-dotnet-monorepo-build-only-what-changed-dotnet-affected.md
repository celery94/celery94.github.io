---
pubDatetime: 2026-12-07T09:40:00+08:00
title: ".NET 单仓按变更构建：dotnet-affected 方案"
description: ".NET 单仓改一行代码就触发全量构建？利用 dotnet-affected 解析 MSBuild 项目图，结合构建历史 API 与 always-build.txt 清单，在 CI 中跳过未受影响的流水线且不漏部署。"
tags: ["dotnet", "CI/CD", "Azure Pipelines", "Monorepo", "DevOps"]
slug: "dotnet-monorepo-build-only-what-changed-dotnet-affected"
ogImage: "../../assets/1160/01-cover.png"
source: "https://stenbrinke.nl/blog/build-only-what-changed-in-your-dotnet-monorepo/"
---

你在 .NET 单仓（monorepo）里改了一行 Web 前端代码，推送到主分支后，仓库里的订单 API、账单 API、搜索服务和桌面端流水线全部亮起排队。Sander ten Brinke 在客户项目中统计过一周的数据：主分支推送一共触发了 41 次流水线运行，其中 36 次构建并部署了根本没有改动的应用，消耗的 480 分钟构建代理时长里，大约 400 分钟都花在了无效构建上。

要在不手工维护依赖清单的前提下跳掉这些无效运行，可以直接在每条应用流水线最前面加一个轻量判定阶段，用 `dotnet-affected` 读取 MSBuild 项目图来判断当前应用是否受改动影响。拉取请求（PR）对比合并提交的第一个父提交 `HEAD^1`，分支部署则通过 Azure DevOps Builds REST API 对比上一次成功构建的提交，再配一份 `always-build.txt` 兜底项目图之外的全局文件。这套做法适合每个应用独立配流水线的 .NET 单仓；仓库里如果包含与 `.csproj` 无关的前端或脚本目录，需要补充 MSBuild 项声明或接入其他变更检测工具。

## 路径过滤为什么拦不住共享依赖

给 `src/Orders/` 配一条路径过滤（path filters），是做按需触发时最直接的想法。

只要代码开始共享，路径过滤就会失效。假设 `Orders.Api` 引用了 `src/Shared/Pricing`，修改定价库同样必须重新构建并部署订单服务。把 `src/Shared/Pricing` 手动补进 YAML 后，你实际上在构建系统之外维护了第二份项目依赖表。下一次有人往 `Orders.Api` 新增一个共享库引用却忘了改 YAML，流水线就会安静地漏掉一次必须执行的构建。

NuGet 包版本升级、公共 `*.props` 文件调整、嵌入式资源变动也会让纯路径规则顾此失彼。路径过滤更适合反过来做「排除」：把 `docs/*` 这类任何构建都不会读取的文件排除在触发器外，其余代码变更交给构建系统自己判断。

## dotnet-affected 如何用 MSBuild 项目图算影响面

.NET 解决方案里的 `.csproj` 和引用关系已经完整记录了谁依赖谁，MSBuild 会据此生成项目图（project graph）。开源工具 `dotnet-affected` 直接消费这张图，不需要你在 YAML 里重复声明依赖。

你给它指定一个基准提交，它会把两个提交之间的 `git diff` 映射到具体项目，再沿项目图向上遍历所有直接和间接依赖方；`.csproj` 变更和 NuGet 包版本变化也在检测范围内。Sander ten Brinke 在自己的单仓上回放了数月的提交历史，每一次受影响项目都被准确找了出来。

![dotnet-affected 从 git diff 推导出受影响项目的流程](../../assets/1160/02-dotnet-affected-pipeline.png)

先把 `dotnet-affected` 固定为仓库本地工具，避免 CI 代理环境版本漂移：

```bash
dotnet new tool-manifest # 如果仓库里还没有 .config/dotnet-tools.json
dotnet tool install dotnet-affected
```

本地试跑一次，验证它能正确解析你的解决方案：

```bash
dotnet affected --from 4f2a91c --uncommitted none --format text
```

这条命令会对比提交 `4f2a91c` 与当前 `HEAD`，把所有受影响项目的完整路径写入 `affected.txt`。参数 `--uncommitted none` 用来跳过工作区未提交变更的检查，CI 代理里通常不需要这项检查。

退出码是脚本集成的关键信号：`0` 表示至少有一个项目受影响，`166` 表示没有任何项目受影响，其余非零值代表工具执行失败。

## 在 Azure Pipelines 里加一层前置判定

这套做法要求每条应用流水线先跑一个轻量作业，再由它的输出决定是否执行 `Build` 和部署阶段。接入前需确保仓库和代理满足以下条件：

- 仓库根目录有 `global.json` 与 `.config/dotnet-tools.json`，且已固定 `dotnet-affected`。
- 前置作业运行在带 `bash`、`curl` 和 `jq` 的 Linux 代理（例如 `ubuntu-latest`）。
- 代码检出显式设置 `fetchDepth: 0`，避免浅克隆导致找不到历史基准提交。
- 作业允许通过环境变量读取 `$(System.AccessToken)`，用来查询同分支的构建历史。

下面以 `Orders.Api` 为例，在原有 `Build` 阶段之前新增 `CheckAffected` 阶段。`Build` 阶段及其下游部署阶段只有在 `Check.decide.Affected` 输出为 `true` 时才会继续执行：

```yaml
# Orders API 的应用流水线
stages:
  - stage: CheckAffected
    jobs:
      - job: Check
        pool:
          # 脚本依赖 bash，因此使用 Linux 代理
          vmImage: ubuntu-latest
        steps:
          - checkout: self
            fetchDepth: 0 # 必须保留完整历史，才能查到基准提交
          - task: UseDotNet@2
            inputs:
              useGlobalJson: true
          - script: dotnet tool restore # 从本地工具清单还原 dotnet-affected

          # 判断当前项目是否受自上次基准提交以来的改动影响
          - script: bash is-affected.sh src/Orders/Orders.Api.csproj
            name: decide
            env:
              SYSTEM_ACCESSTOKEN: $(System.AccessToken)

  - stage: Build
    dependsOn: CheckAffected
    condition: and(succeeded(), eq(dependencies.CheckAffected.outputs['Check.decide.Affected'], 'true'))
    jobs:
      # 原有的构建、测试与发布作业
# 依赖 Build 的部署阶段会随 Build 一起跳过
```

具体的判定逻辑放在仓库中的 `is-affected.sh` 里。它不硬编码任何项目依赖，后续新增共享库时不需要修改脚本：

```bash
#!/usr/bin/env bash
set -euo pipefail

# Part of Sander ten Brinke's blog post about building only what changed in your .NET monorepo:
# https://stenbrinke.nl/blog/build-only-what-changed-in-your-dotnet-monorepo/

project="$1"

decide() {
  echo "##vso[task.setvariable variable=Affected;isOutput=true]$1"
  echo "Affected=$1: $2"
  if [ "$1" = false ]; then
    echo "##vso[task.logissue type=warning]Skipping the build: $2"
  fi
}

# 找不到目标项目文件时直接报错中止，防止路径拼写错误导致静默跳过
[ -f "$project" ] || { echo "##vso[task.logissue type=error]No such project: $project"; exit 1; }

# 手动触发的流水线默认放行
if [ "$BUILD_REASON" = "Manual" ]; then decide true "manual run"; exit 0; fi

# PR 对比目标分支：Azure Pipelines 构造的合并提交的第一个父提交
if [ "$BUILD_REASON" = "PullRequest" ]; then
  # Bitbucket Cloud 在 Azure Pipelines 下不生成合并提交，需检查是否存在第二个父提交
  # 如果不使用 Bitbucket Cloud，可直接设置 from=$(git rev-parse HEAD^1)
  if git rev-parse -q --verify HEAD^2 >/dev/null; then
    from=$(git rev-parse HEAD^1)
  else
    decide true "Merge commit not found. We build to ensure we don't skip necessary builds."; exit 0
  fi
else
  # 分支构建：查询该流水线在当前分支上一次成功运行的提交
  api_version="7.1"
  url="${SYSTEM_COLLECTIONURI}${SYSTEM_TEAMPROJECT}/_apis/build/builds"
  url+="?definitions=${SYSTEM_DEFINITIONID}&branchName=${BUILD_SOURCEBRANCH}"
  url+="&resultFilter=succeeded&statusFilter=completed"
  url+="&queryOrder=finishTimeDescending&\$top=1&api-version=${api_version}"
  from=$(curl -fsS --max-time 30 -H "Authorization: Bearer $SYSTEM_ACCESSTOKEN" "$url" \
    | jq -r '.value[0].sourceVersion // empty') || from=""
fi

# 查不到有效的历史成功提交时，保守触发构建
if [ -z "$from" ] || ! git cat-file -e "$from^{commit}" 2>/dev/null; then
  decide true "no earlier successful run to compare with"; exit 0
fi

# 检查 MSBuild 项目图看不见的全局文件
mapfile -t paths < <(grep -Ev '^\s*(#|$)' always-build.txt)
if [ ${#paths[@]} -gt 0 ] && [ -n "$(git diff --name-only "$from" HEAD -- "${paths[@]}")" ]; then
  decide true "a file on the always-build list changed"; exit 0
fi

rc=0
dotnet affected --from "$from" --uncommitted none --format text \
  --output-dir "$AGENT_TEMPDIRECTORY" --output-name affected || rc=$?

case $rc in
  0)
    if grep -qxF "$BUILD_SOURCESDIRECTORY/$project" "$AGENT_TEMPDIRECTORY/affected.txt"; then
      decide true "$project is affected"
    else
      decide false "$project is not affected"
    fi ;;
  166) decide false "nothing is affected" ;;
  *) echo "dotnet-affected failed with exit code $rc"; exit $rc ;;
esac
```

手动触发（`BUILD_REASON=Manual`）会被脚本直接判为 `true`。人手工点下运行按钮时，通常有明确的重建或重部署意图，不应该被自动逻辑拦住。

## PR 用 HEAD^1，分支部署为什么必须查构建历史 API

在 `is-affected.sh` 里，PR 构建直接取 `HEAD^1`，分支部署却要额外调一次 Azure DevOps REST API。两者的区别来自它们回答的问题不同。

PR 流水线只做代码验证，不负责部署，问题很单一：这个 PR 相对目标分支改了什么。Azure Pipelines 在运行 PR 验证时，默认会构造一个临时合并提交，其中 `HEAD^1` 指向目标分支，`HEAD^2` 指向 PR 分支。拿 `HEAD^1` 和 `HEAD` 做对比，就能精确拿到整个 PR 的改动范围。

唯一的例外是 Bitbucket Cloud：它不会向 Azure Pipelines 暴露合并提交，代理检出的是 PR 的最后一个提交，`HEAD^2` 不存在。脚本因此先检查 `HEAD^2`，查不到就退回全量构建，避免漏测；使用 Azure Repos 或 GitHub 的团队可以删掉这个分支，直接取 `HEAD^1`。

合入主分支后的部署流水线面对的是另一个问题：**自线上（或测试环境）当前已部署版本以来，发生了什么变化？**

只用 `HEAD^1` 在分支部署里会踩三个坑：

1. **受合并策略限制**：普通合并（merge commit）或半线性合并下，`HEAD^1` 指向合并前的主分支；如果团队采用 Rebase and fast-forward，PR 里的多个提交会直接接在主分支上，`HEAD^1` 只能看到最后一个提交，漏掉前面的改动。
2. **失败构建会被后续绿灯掩盖**：假设一次合并改了 `Orders.Api`，但流水线因为偶发不稳定测试（flaky test）失败了，新代码没部署出去。下一次合并只改了 `Customers.Api`，如果 `Orders.Api` 流水线只对比 `HEAD^1`，它会判定自己未受影响并直接变绿——看板全绿，生产或测试环境跑的却是旧版本。
3. **取消构建会静默丢变更**：开发人员经常手动取消一次排队中的运行，指望下一次提交触发的构建把改动一起带上去。只看 `HEAD^1` 时，新运行看不到被取消那次的变更，而且连失败告警都不会触发。

Git 历史只记录代码，不记录哪一次流水线真正成功部署过。向 Azure DevOps Builds REST API（`7.1`）查询当前流水线在该分支上最近一次 `statusFilter=completed` 且 `resultFilter=succeeded` 的 `sourceVersion`，把对比基准拉回到「上次真正成功的提交」，才能同时兼容各种合并策略，并在上次失败或取消后自动把积压改动补上。

## 用 always-build.txt 兜住项目图看不见的文件

MSBuild 项目图只认识纳入编译系统的文件。流水线 YAML、`global.json`、`nuget.config` 都会改变整个仓库的构建方式，但它们不属于任何 `.csproj`，改完后 `dotnet-affected` 会返回 `166`。

`always-build.txt` 用来补齐这块盲区，清单里的任意路径发生变更时，所有应用流水线都会强制执行：

```text
# 每行一个 git pathspec，'*' 也会匹配 '/'
# 命中任意文件时触发全部应用流水线，保持清单精简
pipelines/*
global.json
nuget.config

# 当使用中央包管理（CPM）且开启 CentralPackageTransitivePinningEnabled=true 时需要保留此项
# 对应问题：https://github.com/leonardochaia/dotnet-affected/issues/202
# 该 issue 修复后可移除这一行；在此之前，任何包版本更新都会触发全部流水线
Directory.Packages.props
```

清单末尾专门加上 `Directory.Packages.props`，是因为 `dotnet-affected` 目前存在一个已知问题（Issue #202）：如果仓库启用了中央包管理（Central Package Management）并把 `<CentralPackageTransitivePinningEnabled>` 设为 `true`，你在 `Directory.Packages.props` 里升级一个仅作为传递依赖固定下来的 NuGet 包时，由于没有任何 `.csproj` 直接通过 `<PackageReference>` 引用该包，`dotnet-affected` 会判定 0 个项目受影响。在官方修复前，把它放进 `always-build.txt` 是最稳妥的折中——代价是每次改包版本会触发全量构建，但至少不会漏发安全补丁。

如果你的单仓里混有前端代码，只要它们位于 `.NET` 项目的 `wwwroot` 目录下，或者在 `.csproj` 里通过 `<None Include="FrontendCode/**" />` 声明了归属，`dotnet-affected` 依然能感知到改动。完全游离在 `.csproj` 之外的前端工程，则需要在脚本里并行接入其他变更检测工具。

## 验证方式与常见排错

挑一条非核心应用的流水线先试点，跑通下面四类提交后再铺开到整个仓库：

| 验证场景     | 操作方式                                   | 预期输出                                                                  |
| ------------ | ------------------------------------------ | ------------------------------------------------------------------------- |
| 改动无关应用 | 修改另一个独立应用的代码并提 PR            | 日志出现 `Affected=false`，带 warning 提示，下游 `Build` 阶段显示 Skipped |
| 改动共享库   | 修改该应用间接引用的共享类库               | `dotnet-affected` 返回 `0`，`Affected=true`，完整跑完构建与测试           |
| 改动全局配置 | 修改 `always-build.txt` 中的 `global.json` | 命中 `a file on the always-build list changed`，所有试点流水线均触发      |
| 手动触发     | 在 Azure DevOps 界面手工运行流水线         | 直接输出 `Affected=true: manual run`，不跳过构建                          |

如果上线后发现每次推送仍然全量构建，先看日志里有没有 `no earlier successful run to compare with`。最常见的两个原因是 `checkout` 漏了 `fetchDepth: 0`（浅克隆让 `git cat-file` 校验失败），或者 `SYSTEM_ACCESSTOKEN` 缺少读取 Builds API 的权限导致 `curl` 请求失败、变量 `from` 回退为空。

脚本直接以退出码 `1` 报错时，核对传给 `is-affected.sh` 的 `.csproj` 路径是否相对仓库根目录，以及是否与 `$BUILD_SOURCESDIRECTORY/$project` 拼接结果一致。如果你的仓库采用单条统一 PR 流水线（按应用拆流水线的架构之外的另一种常见形态），脚本无需接收单个项目路径，改成检查 `dotnet affected` 退出码是否为 `0` 即可判断是否需要执行构建。

使用 GitHub Actions 或 GitLab CI 时，思路和 `dotnet-affected` 调用方式完全一致，只需把脚本里的三处平台绑定替换掉：输出变量指令换成 `$GITHUB_OUTPUT` 或 GitLab dotenv 产物，触发原因判断换成对应平台的事件变量，再把 Builds REST API 换成对应平台查询最近一次成功运行的接口。

## 两个月回放数据与方案边界

Sander ten Brinke 用这套脚本回放了主分支过去两个月的全部提交记录：超过 50% 的历史构建本来就可以跳过；在开发集中在单一模块的某些周里，可跳过的比例超过 80%。新增的 `CheckAffected` 阶段总耗时不到一分钟，其中 `dotnet-affected` 本身只需几秒，大部分时间花在检出代码和执行 `dotnet tool restore`。

在选型上，Nx、Turborepo 和针对 .NET 的 Incrementalist 也提供受影响项目检测，但原作者对比测试后发现，它们的依赖推导结果有时与 `dotnet-affected` 不一致，容易出现多余构建或误跳过必要构建。对以 MSBuild 为中心的 `.NET` 仓库，直接消费 MSBuild 项目图的误差最小。

需要看清这套方案的边界：跳过未受影响的流水线能缩短排队时间、省下代理时长，但**真正需要跑的那一条流水线并不会变快**——原本跑一小时的构建，触发后依然要跑一小时。要压缩单次构建耗时，还得配合 NuGet 与构建产物缓存、独立作业并行化，或者进一步利用 `dotnet-affected` 生成的解决方案过滤器（`.slnf`），把 `dotnet test` 也收窄到受影响项目范围内。

如果你正在维护多应用 `.NET` 单仓，先从一天里排队最久的那条流水线开始接入 `CheckAffected`，跑通两周的 PR 与主分支部署记录后，再决定是否把单仓收敛到统一流水线或接入 `.slnf` 增量测试。

## 参考

- [Build only what changed in your .NET monorepo with dotnet-affected — Sander ten Brinke](https://stenbrinke.nl/blog/build-only-what-changed-in-your-dotnet-monorepo/)
- [dotnet-affected GitHub 仓库](https://github.com/leonardochaia/dotnet-affected)
- [dotnet-affected 工作原理文档](https://github.com/leonardochaia/dotnet-affected/blob/main/docs/src/content/docs/getting-started/how-it-works.md)
- [dotnet-affected Issue #202：CentralPackageTransitivePinningEnabled 下传递包升级未命中受影响项目](https://github.com/leonardochaia/dotnet-affected/issues/202)
- [Azure Pipelines 路径触发器文档](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/azure-repos-git#paths)
- [Azure Pipelines Bitbucket Cloud PR 触发说明](https://learn.microsoft.com/en-us/azure/devops/pipelines/repos/bitbucket#pr-triggers)
