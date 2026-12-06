# 原里程碑与任务完成情况对照

审查日期：2026-12-06；代码基线：`main / b635f9b`。本表是对用户既有规划的逐项核对，保留原任务编号、名称与优先级，不修改需求范围，也不修改远端任务状态。

## 1. 找到的原规划与外部记录

- [第一阶段任务拆解](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L17>)包含 **11 个 Epic、115 项任务：96 项 P0、18 项 P1、1 项 P2**。
- [推荐 Sprint 排期](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L209>)包含 **6 个 Sprint**，没有具体开始/结束日期或实际负责人的记录。本报告沿用这些阶段，不推断计划延期天数。
- [公开 GitHub milestones 查询](https://api.github.com/repos/gmij/HomeMesh/milestones?state=all&per_page=100)返回空列表；[公开 issues 查询](https://api.github.com/repos/gmij/HomeMesh/issues?state=all&per_page=100)只返回已合并的 [PR #4](https://github.com/gmij/HomeMesh/pull/4)，未返回普通 Issue。PR 内的发布修复 checklist 不能替代整份 MVP 任务计划。
- [GitHub Projects 入口](https://github.com/gmij/HomeMesh/projects)在未登录访问时返回 404，本轮未取得个人或私有 Projects 的数据。这不证明其他看板不存在。
- [公开远端最新提交](https://api.github.com/repos/gmij/HomeMesh/commits?per_page=1)与本地基线一致。本轮没有切换分支或修改远端。
- 软件工厂项目元数据已核对；经验 backlog 为空。新归档的人机对话仅包含本会话，未提供邀请、Migration 等范围调整的已批准决定。

上一份[完成情况审查](</E:/workspace/HomeMesh/docs/09-mvp-status-review.md>)中的 M0—M3 是建议的补缺步骤；本表的 Sprint 1—6 才是仓库原有排期。

## 2. 判定方法

| 状态 | 含义 |
|---|---|
| 实现可见 | 按原任务要求可找到实现路径；不表示本轮逐项运行验收通过 |
| 部分实现 | 已有相关代码或界面，但未达到原任务的完整功能标准，或交付环境仍有明确缺口 |
| 未实现 | 未找到满足原验收标准的实现；备注说明已有基础或相关替代能力 |
| 配置待验收 | 构建/部署/配置材料已存在，本轮缺少对应实际部署证据 |

本表按功能判断，不因缺少某一种 HTTP 方法就判未完成：例如提交剩余或空 IP 列表即可删除固定 IP。也不把 Provider 底层已有更新能力和控制面缺少更新 API 混为一项。未做运行验证与未写实现分开记录。

远端证据已补充：[当前提交 CI 第 114 次运行](https://github.com/gmij/HomeMesh/actions/runs/26549219161)及 [Build and test job](https://github.com/gmij/HomeMesh/actions/runs/26549219161/job/78207621968)均显示 success；job API 的 steps 为空，未读取完整日志，不报告具体通过用例数。本机下载依赖失败的记录仍有效。[同提交 Docker Release 查询](https://api.github.com/repos/gmij/HomeMesh/actions/workflows/docker-release.yml/runs?head_sha=b635f9be22a3680c038857675a6d87550d1ad974&per_page=1)返回 0 条，不据此确认该提交镜像已发布，也不推断历史从未发布。

## 3. 原 6 个 Sprint 的进度

这些 Sprint 是原建议排期，源码显示多阶段工作已有交叉推进，不能解释为团队当前只停在某一个 Sprint。

| 原阶段 | 当前情况 | 仍需收尾及主要任务 |
|---|---|---|
| Sprint 1：基础骨架 | 分层、SQLite、管理员初始化、健康接口和开发环境 Swagger 已有；Docker 材料存在 | 文件日志、生产 OpenAPI 访问策略、容器实测；数据库迁移在原任务中为 P0，但后期清单排除，须统一范围 |
| Sprint 2：ZeroTier Provider | token、status、网络/成员操作、peers 与状态页面已有 | Provider 既有网络未完整接入管理列表；成员删除未从应用层调用底层删除；真实在线状态和控制器连接待实测 |
| Sprint 3：网络管理 | 网络创建/查看/删除、Easy Setup、路由/IP 池/DNS 操作路径已有 | 独立改名、Private 开关；CIDR/via/IP 池/DNS 校验；网络列表的 Provider 状态展示 |
| Sprint 4：成员管理 | 授权/撤销、本地命名、固定 IP 添加/删除、桥接 API、标签和角色字段已有 | 删除 Provider 成员未闭环；真实客户端授权、IP 与桥接效果未验收；公开 Join 的身份与授权一致性需修复 |
| Sprint 5：HomeMesh 增强 | Device、Gateway、ACL、Enrollment 相关模型和部分入口已有；有业务审计 | 邀请签发/有效期/展示/兑换/撤销未成闭环；网关配置、能力声明、登录审计、审计分页筛选仍缺 |
| Sprint 6：打磨与测试 | Vue 工程、页面和现有单测已有；当前提交远端 CI 成功 | 表单及服务端校验、安装说明修订、Docker/Linux 和真实 ZeroTier 验收、systemd 示例、备份及升级说明 |

## 4. 全部原任务逐项对照

### Epic 1：项目初始化

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L17>)。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T1.1 | 创建 .NET 10 Web API 工程 | P0 | 实现可见 | [WebApi 工程](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/HomeMesh.WebApi.csproj#L1>)及[启动入口](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L37>)存在；远端 CI 成功，本机本轮未启动验收 |
| T1.2 | 创建 Domain / Application / Infrastructure / WebApi 分层 | P0 | 实现可见 | [项目引用](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/HomeMesh.WebApi.csproj#L6>)及各分层工程存在 |
| T1.3 | 接入 SQLite + EF Core | P0 | 实现可见 | [存储映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L6>)及[自动建库](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L63>)已有；迁移单独由 T2.13 判定 |
| T1.4 | 接入 Serilog | P0 | 部分实现 | [日志配置](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L39>)仅发现控制台输出，未找到原验收所要求的文件日志 sink |
| T1.5 | 接入 OpenAPI / Swagger | P0 | 部分实现 | [Swagger](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L89>)只在 Development 启用；开发入口已有，根目录生产部署访问策略未闭合 |
| T1.6 | 添加 Dockerfile | P0 | 配置待验收 | [镜像构建文件](</E:/workspace/HomeMesh/deploy/docker/Dockerfile>)存在；本轮未构建镜像，不能据 CI job 成功推断容器验收 |
| T1.7 | 添加 docker-compose 示例 | P0 | 配置待验收 | [本地构建示例](</E:/workspace/HomeMesh/deploy/docker/docker-compose.yml>)和[镜像部署配置](</E:/workspace/HomeMesh/docker-compose.yml>)存在；未实测一键启动 |
| T1.8 | 初始化管理员账号 | P0 | 实现可见 | [初始化端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L114>)已有，调用初始化用例建立管理员和默认 Home |
| T1.9 | 添加 `/health` | P0 | 实现可见 | [健康端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L101>)及[冒烟测试](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/WebApiSmokeTests.cs#L17>)已有 |

### Epic 2：领域模型与数据库

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L33>)。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T2.1 | Home 实体 | P0 | 实现可见 | [Home 映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L32>)及初始化保存路径已有 |
| T2.2 | Network 实体 | P0 | 实现可见 | [Network 映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L38>)及网络创建保存路径已有 |
| T2.3 | ProviderBinding 实体 | P0 | 实现可见 | [绑定映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L46>)含网络/Provider 唯一索引 |
| T2.4 | Device 实体 | P0 | 实现可见 | [Device 映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L55>)及[Join 写入](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L42>)已有；安全问题另列 |
| T2.5 | NetworkMember 实体 | P0 | 实现可见 | [成员映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L65>)、同步和更新保存路径已有 |
| T2.6 | Route 实体 | P0 | 实现可见 | [路由映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L74>)及路由服务已有 |
| T2.7 | IpPool 实体 | P0 | 实现可见 | [地址池映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L83>)及地址池服务已有 |
| T2.8 | DnsConfig 实体 | P0 | 实现可见 | [DNS 映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L89>)及 DNS 服务已有 |
| T2.9 | EnrollmentToken 实体 | P0 | 部分实现 | [实体与索引映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L102>)存在；原验收“可生成邀请码”尚未达到 |
| T2.10 | AuditLog 实体 | P0 | 实现可见 | [审计映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L116>)及多个业务写入路径已有；不表示所有事件审计完整 |
| T2.11 | Gateway 实体 | P1 | 部分实现 | [Gateway 映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L95>)已有；缺真实网关管理及标记闭环，成员 Role 字段不能代替完整 Gateway 配置 |
| T2.12 | AclPolicy 实体 | P1 | 部分实现 | [策略模型映射](</E:/workspace/HomeMesh/src/HomeMesh.Infrastructure/Persistence/HomeMeshDbContext.cs#L109>)已有；未找到保存草案的业务 API/界面 |
| T2.13 | EF Migration | P0 | 未实现 | [启动建库](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L63>)使用 EnsureCreated，未发现 Migration 类；与后期清单排除项冲突 |
| T2.14 | Seed 默认 Home | P0 | 实现可见 | [初始化服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Setup/SetupService.cs#L32>)创建默认 Home |

### Epic 3：协议 Provider 抽象

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L54>)。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T3.1 | 定义 ISdwanControllerProvider | P0 | 实现可见 | [Provider 接口](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L3>)已有，ZeroTier/Demo 实现 |
| T3.2 | 定义 VirtualNetworkInfo | P0 | 实现可见 | [网络合同](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L30>)已有 |
| T3.3 | 定义 VirtualMemberInfo | P0 | 实现可见 | [成员合同](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L39>)已有 |
| T3.4 | 定义 VirtualRoute | P0 | 实现可见 | [路由合同](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L48>)已有 |
| T3.5 | 定义 VirtualDnsConfig | P0 | 实现可见 | [DNS 合同](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L52>)已有 |
| T3.6 | 定义 ProviderHealthStatus | P0 | 实现可见 | [健康合同](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L24>)已有 |
| T3.7 | Provider 注册机制 | P0 | 实现可见 | [ZeroTier 注册](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ServiceCollectionExtensions.cs#L9>)及[应用注册](</E:/workspace/HomeMesh/src/HomeMesh.Application/ServiceCollectionExtensions.cs#L27>)已有，业务按名称选择 |
| T3.8 | Provider Capability 声明 | P1 | 未实现 | [接口](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L3>)没有能力声明合同，UI 不是由能力差异驱动 |
| T3.9 | WireGuard Provider 空实现 | P2 | 实现可见 | 按原验收“页面可显示预留状态”，[禁用的 WireGuard 卡片](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L351>)已满足；未实现可运行的 Provider 类 |

### Epic 4：ZeroTier Provider

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L70>)。本组侧重 Provider 能力，上层网络更新 API 另列 Epic 5。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T4.1 | 读取 ZeroTier 配置 | P0 | 实现可见 | [配置模板](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/appsettings.json#L5>)及[Options 绑定](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ServiceCollectionExtensions.cs#L11>)已有；UI 保存与环境变量覆盖风险另见审查报告 |
| T4.2 | 读取 authtoken.secret | P0 | 实现可见 | [读取 token 并添加请求头](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierLocalApiClient.cs#L134>)已有 |
| T4.3 | 实现 ZeroTierLocalApiClient | P0 | 实现可见 | [本地 API 客户端](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierLocalApiClient.cs#L7>)已有，实际连接仍待验收 |
| T4.4 | 获取 ZeroTier status | P0 | 实现可见 | [状态转健康结果](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L16>)已有 |
| T4.5 | 获取 networks | P0 | 部分实现 | [Provider 枚举网络](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L39>)已有，但[管理列表](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L11>)只查询本地网络，Provider 既有网络展示未闭环 |
| T4.6 | 创建 network | P0 | 实现可见 | [Provider 创建](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L56>)已有，网络用例调用 |
| T4.7 | 删除 network | P0 | 实现可见 | [Provider 删除](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L109>)已有，网络删除用例调用 |
| T4.8 | 更新 network object | P0 | 实现可见 | [更新适配](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L93>)支持原要求的名称、Private、V4、路由、地址池和 DNS；V6 另列 T5.8 |
| T4.9 | 获取 members | P0 | 实现可见 | [成员枚举与读取](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L114>)已有 |
| T4.10 | 更新 member object | P0 | 实现可见 | [成员适配](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L133>)支持原验收的授权、桥接、固定 IP；名称在本地保存，见 T6.5 |
| T4.11 | 删除 member | P0 | 部分实现 | [底层 HTTP 删除](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierLocalApiClient.cs#L119>)已有，但 Provider 契约未暴露，应用删除未调用，端到端未完成 |
| T4.12 | 获取 peers | P0 | 实现可见 | [读取 peers](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierLocalApiClient.cs#L126>)及[成员地址匹配](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L114>)已有；在线判断准确性待真实节点验收 |
| T4.13 | ZeroTier model 映射 HomeMesh model | P0 | 实现可见 | [映射函数](</E:/workspace/HomeMesh/src/HomeMesh.Protocol.ZeroTier/ZeroTierControllerProvider.cs#L146>)输出协议抽象 DTO |
| T4.14 | Provider 连接测试 API | P0 | 实现可见 | [状态测试](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/ProviderEndpoints.cs#L36>)及[配置诊断](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/ProviderEndpoints.cs#L104>)已有，真实连接待验收 |

### Epic 5：网络管理 API

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L91>)。通用或组合式 API 满足功能时计为实现可见，不强加独立 PATCH 端点要求。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T5.1 | 网络列表 API | P0 | 部分实现 | [本地列表](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L11>)已有，未满足原验收“本地 + Provider 状态”的完整口径 |
| T5.2 | 网络详情 API | P0 | 实现可见 | [网络详情](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L29>)返回详情、绑定及成员/在线/路由/网关计数摘要；对象列表由各自 API 提供 |
| T5.3 | 创建网络 API | P0 | 实现可见 | [创建用例](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L71>)先创建 Provider 网络，再保存本地网络和绑定 |
| T5.4 | 删除网络 API | P0 | 实现可见 | [删除用例](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L134>)删除 Provider 网络及本地关联记录 |
| T5.5 | 修改网络名称 API | P0 | 未实现 | [网络端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/NetworkEndpoints.cs#L111>)和网络服务没有提供修改名称用例，底层 Provider 支持不等于上层 API 已有 |
| T5.6 | Private 开关 API | P0 | 未实现 | [网络服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L71>)只在创建时设 Private，没有创建后的控制面修改入口 |
| T5.7 | v4AssignMode API | P0 | 实现可见 | [Easy Setup](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/EasySetupService.cs#L29>)可修改 V4，随后[配置同步](</E:/workspace/HomeMesh/src/HomeMesh.Application/Sync/NetworkConfigSyncService.cs>)下发；无单独网络属性更新端点，但功能路径已有 |
| T5.8 | v6AssignMode API | P1 | 部分实现 | [抽象请求](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L56>)预留 V6，Provider 更新未映射，控制面无可用更新闭环 |
| T5.9 | Easy Setup API | P0 | 实现可见 | [配置用例](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/EasySetupService.cs#L11>)保存 CIDR、路由、地址池和 DNS；下发由 config/sync 完成，校验缺口另记 |
| T5.10 | Provider 状态同步 API | P0 | 实现可见 | 按原验收“手动刷新可用”，[状态/测试端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/ProviderEndpoints.cs#L14>)与页面刷新路径已有；这不代表自动回拉 Provider 既有网络 |

### Epic 6：成员管理 API

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L108>)。本组任务为 API，前端是否有每一种独立控件不用于否定已有 API 功能。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T6.1 | 成员列表 API | P0 | 实现可见 | [列表端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L47>)和查询服务已有 |
| T6.2 | 成员详情 API | P0 | 实现可见 | [详情端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L77>)已有 |
| T6.3 | 授权成员 API | P0 | 实现可见 | [授权端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L94>)通过服务更新 Provider 与本地记录；公开 Join 一致性问题另列 |
| T6.4 | 取消授权 API | P0 | 实现可见 | [撤销授权端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L116>)已有，手工阻止自动授权的同步回归也已有测试 |
| T6.5 | 设置成员名称 API | P0 | 实现可见 | [成员更新](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L195>)保存本地扩展名称；[Provider 同步](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L148>)在 Provider 名为空时保留已有名称 |
| T6.6 | 删除成员 API | P0 | 部分实现 | [删除端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L138>)存在，但[服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L227>)仅删除本地，未达到原要求“从 Provider 删除” |
| T6.7 | 分配固定 IP API | P0 | 实现可见 | [通用成员更新](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L184>)下发并保存 IpAssignments；真实地址分配待验收 |
| T6.8 | 删除固定 IP API | P0 | 实现可见 | [通用成员更新](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L184>)提交剩余或空列表即可删除固定 IP，不因没有独立 DELETE 路由判缺失 |
| T6.9 | Active Bridge API | P0 | 实现可见 | [成员更新](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L184>)转发 ActiveBridge 并持久保存；真实桥接效果待验收 |
| T6.10 | 成员标签 API | P1 | 实现可见 | [标签写入](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L201>)及前端提交路径已有 |
| T6.11 | 成员角色 API | P1 | 实现可见 | [角色更新](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L197>)标准化并保存 Role；角色字段不等于 Gateway LAN/出口配置已实现 |

### Epic 7：路由 / IP 池 / DNS

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L126>)。本组基础增删与校验分别判断，已有增删不表示非法输入能被正确拒绝。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T7.1 | 路由列表 API | P0 | 实现可见 | [列表查询](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L10>)和端点已有 |
| T7.2 | 新增路由 API | P0 | 实现可见 | [新增服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L19>)可保存路由；校验不足另列 |
| T7.3 | 删除路由 API | P0 | 实现可见 | [删除服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L62>)及 DELETE/POST 别名已有 |
| T7.4 | CIDR 校验 | P0 | 部分实现 | [路由校验](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L27>)及[Easy Setup](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/EasySetupService.cs#L19>)仅检查非空和斜杠，没有真正解析地址与前缀 |
| T7.5 | via IP 校验 | P0 | 未实现 | [via 赋值](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L39>)仅 Trim/空值处理，无 IP 验证 |
| T7.6 | IP 池列表 API | P0 | 实现可见 | [地址池查询](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/IpPoolService.cs#L10>)和端点已有 |
| T7.7 | 新增 IP 池 API | P0 | 实现可见 | [地址池新增](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/IpPoolService.cs#L19>)保存范围并防完全重复；地址格式、顺序及 CIDR 包含校验仍需补齐 |
| T7.8 | 删除 IP 池 API | P0 | 实现可见 | [地址池删除](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/IpPoolService.cs#L73>)及审计已有 |
| T7.9 | DNS 查看 API | P0 | 实现可见 | [DNS 查询](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/DnsConfigService.cs#L11>)和端点已有 |
| T7.10 | DNS 修改 API | P0 | 实现可见 | [DNS 保存](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/DnsConfigService.cs#L17>)支持 domain/servers；server IP 验证不完整，作为质量缺口记录 |

### Epic 8：设备接入 Enrollment

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L143>)。下载链接 Token/二维码与邀请 Token 的用途不同，不互相替代验收。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T8.1 | 生成邀请 Token | P0 | 未实现 | [EnrollmentToken 模型](</E:/workspace/HomeMesh/src/HomeMesh.Domain/Entities/Security.cs#L15>)存在，未找到签发邀请的用例/API |
| T8.2 | 邀请 Token 有效期 | P0 | 未实现 | [模型字段](</E:/workspace/HomeMesh/src/HomeMesh.Domain/Entities/Security.cs#L25>)预留 ExpiresAt，未实现邀请兑换时效检查 |
| T8.3 | 邀请 Token 指定 Network | P0 | 未实现 | [模型字段](</E:/workspace/HomeMesh/src/HomeMesh.Domain/Entities/Security.cs#L19>)预留 NetworkId，未建立邀请签发/兑换与网络的验证流程 |
| T8.4 | 邀请码展示 | P0 | 未实现 | [接入页面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AccessSection.vue#L55>)复制 planet/moon 下载链接，没有可生成/复制的设备邀请码 |
| T8.5 | 二维码生成 | P1 | 部分实现 | [二维码组件使用](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AccessSection.vue#L83>)已有，但二维码是下载链接，未接通原任务邀请入网 |
| T8.6 | 设备 enroll API | P0 | 部分实现 | [公开 Join](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L30>)可以收设备信息，但没有完整邀请凭证验证及 enroll 合同 |
| T8.7 | 自动创建 Device | P0 | 部分实现 | [Join 创建设备](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L42>)已有，未接通安全邀请流程，空 fingerprint 可能错误关联 |
| T8.8 | 自动绑定 Member | P1 | 部分实现 | [成员绑定](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L71>)可写 DeviceId，未与邀请接入闭环关联 |
| T8.9 | 自动授权开关 | P1 | 部分实现 | [授权赋值](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L91>)依据网络 AutoApproveMembers，尚不能按邀请配置 AutoAuthorize |
| T8.10 | 撤销邀请 | P1 | 未实现 | [模型字段](</E:/workspace/HomeMesh/src/HomeMesh.Domain/Entities/Security.cs#L26>)仅预留 RevokedAt，没有撤销和拒绝兑换的业务实现 |

### Epic 9：Web 管理后台

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L160>)。原任务只要求预留的内容按预留验收，不能由此宣称策略已经可执行。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T9.1 | 登录页 | P0 | 实现可见 | [初始化/登录处理](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L434>)已有；初始化完成后需再登录，安装说明应与此一致 |
| T9.2 | 控制台总览 | P0 | 部分实现 | [指标映射](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L159>)已有，网关取所选网络、策略数取路由数，成员数与设备数也未区分 |
| T9.3 | 家庭网络列表 | P0 | 实现可见 | [网络列表组件](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkListSection.vue>)及数据请求已有 |
| T9.4 | 网络详情 - 概览 | P0 | 实现可见 | [概览分支](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L101>)展示网络摘要 |
| T9.5 | 网络详情 - 成员 | P0 | 实现可见 | [成员表与操作](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L158>)已有；原验收“成员表可操作”满足静态检查，删除语义缺口另列 |
| T9.6 | 网络详情 - 路由 | P0 | 实现可见 | [路由界面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L248>)及新增/删除请求已有 |
| T9.7 | 网络详情 - IP 池 | P0 | 实现可见 | [地址池界面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L282>)支持列表和增删，位于路由 tab 内 |
| T9.8 | 网络详情 - DNS | P0 | 实现可见 | [DNS 表单与当前值](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L315>)及保存请求已有 |
| T9.9 | 设备接入页面 | P0 | 部分实现 | [接入页](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AccessSection.vue#L20>)可选网络/下载期限和展示二维码，尚不能生成原任务要求的邀请码 |
| T9.10 | Provider 页面 | P0 | 实现可见 | [Provider 展示组件](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/ProvidersSection.vue>)及[状态请求](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L487>)已有 |
| T9.11 | 网关页面 | P1 | 部分实现 | [详情占位界面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L364>)有网关 tab，未显示真实网关配置 |
| T9.12 | ACL 页面 | P1 | 实现可见 | [策略预留界面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L364>)满足原验收“可展示策略预留”；不代表列表/编辑/执行已实现 |
| T9.13 | 审计日志页面 | P1 | 实现可见 | [审计展示](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AuditSection.vue#L8>)可刷新查看，满足此项；筛选另由 T10.8 判断 |

### Epic 10：审计与日志

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L180>)。控制台日志与持久审计分别判断，笼统的更新记录不等于记录了授权变更结果。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T10.1 | 登录日志 | P0 | 部分实现 | [失败日志](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/NetworkEndpoints.cs#L44>)写 logger，[登录成功](</E:/workspace/HomeMesh/src/HomeMesh.Application/Auth/AuthService.cs#L12>)仅更新时间/Session，未形成成功/失败持久审计 |
| T10.2 | 网络操作日志 | P0 | 部分实现 | [网络创建](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L117>)、删除和 Easy Setup 有日志，独立网络属性修改及相应审计未实现 |
| T10.3 | 成员授权日志 | P0 | 部分实现 | [统一成员更新审计](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L212>)存在，但只记录 MemberUpdated，未区分授权/撤销动作或授权前后值，追溯信息不足 |
| T10.4 | 路由修改日志 | P0 | 实现可见 | [路由新增审计](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L47>)及删除审计已有 |
| T10.5 | DNS 修改日志 | P0 | 实现可见 | [DNS 更新审计](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/DnsConfigService.cs#L49>)已有 |
| T10.6 | Provider 异常日志 | P0 | 部分实现 | [成员同步失败](</E:/workspace/HomeMesh/src/HomeMesh.Application/Sync/NetworkSyncService.cs#L104>)及配置同步失败有审计；Provider 连接测试等路径未统一写入持久审计 |
| T10.7 | 审计日志查询 API | P1 | 部分实现 | [查询接口](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L137>)存在，但先全量读取再取前 100，没有分页参数/响应 |
| T10.8 | 审计日志页面 | P1 | 部分实现 | [展示组件](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AuditSection.vue#L13>)仅显示前 12 条，无原验收所要求的筛选 |

### Epic 11：部署与交付

来源：[原任务与验收](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L195>)。同一交付物在原计划不同 Epic 重复出现时保留各原编号，统计不代表独立工作量。

| 编号 | 原任务 | 原优先级 | 状态 | 证据与剩余工作 |
|---|---|---|---|---|
| T11.1 | Dockerfile | P0 | 配置待验收 | [镜像构建](</E:/workspace/HomeMesh/deploy/docker/Dockerfile>)包含发布、前端产物检查及 ZeroTier 安装/启动逻辑；本轮未构建镜像 |
| T11.2 | docker-compose.yml | P0 | 配置待验收 | [本地构建配置](</E:/workspace/HomeMesh/deploy/docker/docker-compose.yml>)及[镜像部署配置](</E:/workspace/HomeMesh/docker-compose.yml>)存在，未实测启动/重启 |
| T11.3 | Linux systemd 示例 | P1 | 未实现 | 实际部署目录只有 Docker 相关文件，未找到 `.service` 示例；[架构文档](</E:/workspace/HomeMesh/docs/02-architecture.md#L70>)提及目标目录不构成交付 |
| T11.4 | 配置文件模板 | P0 | 配置待验收 | [应用配置](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/appsettings.json#L5>)与 Compose 环境模板已有，真实 ZeroTier 配置生效尚未验收，UI 保存来源冲突另记 |
| T11.5 | README 安装文档 | P0 | 部分实现 | [启动说明](</E:/workspace/HomeMesh/README.md#L57>)提供命令，但本地 Compose 默认 8081、说明写 8080；ZeroTier 拓扑与初始化登录说明也需更新 |
| T11.6 | 数据备份说明 | P1 | 未实现 | 未找到可操作的 SQLite 备份、恢复和一致性检查步骤；数据卷存在不等于备份说明完成 |
| T11.7 | Migration 升级说明 | P1 | 未实现 | [数据库设计建议](</E:/workspace/HomeMesh/docs/04-database-design.md#L319>)没有已有库升级/回滚操作流程；EnsureCreated 不构成 Migration |

## 5. 按原任务统计

| 原优先级 | 实现可见 | 部分实现 | 未实现 | 配置待验收 | 合计 |
|---|---:|---:|---:|---:|---:|
| P0 | 66 | 17 | 8 | 5 | 96 |
| P1 | 4 | 9 | 5 | 0 | 18 |
| P2 | 1 | 0 | 0 | 0 | 1 |
| 全部 | 71 | 26 | 13 | 5 | 115 |

以上统计是原任务行的实现覆盖分类，**不是验收通过数量，也不是工时完成比例**。Provider 层/API 层、Dockerfile 等存在多项关联或重复验收，因此不能简单把任务数换算成剩余开发天数。已有实现仍可能受本报告及前一份审查中记录的缺陷影响。

原 P0 中明确未找到实现的 8 项是：T2.13、T5.5、T5.6、T7.5、T8.1、T8.2、T8.3、T8.4。17 项部分实现同样不能标记完成，尤其是成员删除、接入、校验、审计和安装说明。

## 6. 下一角色按原计划接续

| 顺序 | 原任务及相关审查项 | 建议负责角色 | 依赖与交接/验收条件 |
|---|---|---|---|
| 先统一范围 | T2.13、T8.1—T8.10、T9.9 | 项目负责人/需求，项目管理记录 | 原任务为 P0/P1，后期清单却延期邀请/迁移；未取得批准的删减记录，继续保留为未完成，不擅自关闭 |
| 优先修复实际阻塞 | T4.11/T6.6、T5.5/T5.6、T7.4/T7.5；接入和配置审查缺陷 | 后端/Provider 主责，前端与测试协作 | 成员删除接通底层；网络改名/Private 有完整合同；非法输入由服务端拒绝；公开 Join 有安全接入规则；配置保存与实际运行来源一致 |
| 补齐已保留 P0 | T2.9、T8.1—T8.7、T9.9；T10.1—T10.3/T10.6 | 后端先交合同，前端对接，测试验收 | 邀请按网络和时效兑换，错误/过期凭证拒绝；审计可区分登录和授权/撤销结果；不只验证页面能打开 |
| 完成交付材料与验收 | T1.6/T1.7、T11.1/T11.2/T11.4/T11.5，原 Sprint 6 | 运维、测试、文档负责人 | 明确选择本地构建或镜像部署；按正确端口/环境新装并重启；验证管理台产物、数据库、真实 ZeroTier 设备和日志，保留执行证据 |
| 按原 P1 收尾 | T2.11/T2.12、T3.8、T5.8、T8.5/T8.8—T8.10、T9.11、T10.7/T10.8、T11.3/T11.6/T11.7 | 对应后端/前端/运维，测试协作 | 按范围逐项交付；分页 API 先于筛选页，Migration 实现先于升级文档，备份须有恢复校验 |

表中的负责人是建议负责角色，未将任务指派给具体人员或承诺工期。P0 补缺可以先处理已明确的安全及一致性问题，邀请和迁移是否延期的决定需同步到原需求与清单。

另有原任务未充分表达的质量问题：IP 池顺序/范围与 DNS 地址验证、公开 Join 的身份和授权一致性、UI 配置被环境变量覆盖，以及 Dashboard 口径。这些不重复计入 115 项原任务总数，详细证据和验收条件见[前一份审查的差距表](</E:/workspace/HomeMesh/docs/09-mvp-status-review.md#L43>)。

## 7. 交付与验证边界

本轮新增本对照表，补充前一份审查中的远端 CI 证据及两套 Compose 的环境差异。没有修改业务代码、原任务优先级或远端看板；没有重复执行上轮受网络阻碍的构建，也没有部署发布。

[本地 Compose](</E:/workspace/HomeMesh/deploy/docker/docker-compose.yml#L16>)默认 HTTP 8081 / Development；[根目录镜像部署](</E:/workspace/HomeMesh/docker-compose.yml#L9>)默认 HTTP 8080 / Production。Swagger 只在 Development 开启，应按所选部署方式判断，不能一概说全部 Compose 都是 Production。

远端 CI 成功是有效的自动化证据；本地依赖下载受阻、容器未验收、真实设备未组网的限制仍保留。原计划已逐项核对完成，MVP 尚待上述缺口和交付验收关闭。
