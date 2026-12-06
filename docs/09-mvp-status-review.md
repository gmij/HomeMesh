# HomeMesh MVP 完成情况与差距审查

审查日期：2026-12-06。基线：`main`，提交 `b635f9b`。

## 1. 结论与审查边界

**核心管理功能已有实现，但尚不能宣告 v0.1 Server MVP 验收完成。** 网络创建、Easy Setup、配置同步、成员同步及授权、管理台和业务审计已形成主要代码路径；仍存在成员删除不下发 Provider、网络属性更新缺失、匿名接入缺乏身份校验、输入校验不足等影响实际交付的问题。

本次完成需求、后端、前端、部署及测试源码核对，并尝试执行后端测试和前端生产构建。本机依赖下载受阻，未获得本地构建或测试通过结果；后续补查确认当前提交的远端 CI 显示成功，详见第 6 节。本机没有 Docker，也未进行真实 ZeroTier 设备验收。下文“已有实现”主要代表代码证据，不能替代运行验收。不提供缺少统一验收分母的完成百分比。

已确认实际 Git 根目录为本仓库。已读取软件工厂项目元数据；历史对话目录没有文件，经验改进 backlog 为空，未发现可用于解释范围调整的历史决定。本次只新增本报告，不修改业务实现，不执行部署或发布。

## 2. MVP 范围存在冲突

| 事项 | 早期要求 | 后期清单 | 本次处理 |
|---|---|---|---|
| Enrollment 设备邀请 | 需求必须项、任务拆解 P0，要求 Token、有效期、指定网络和设备 enroll API | 列为下一阶段建议 | 记为真实功能缺口、待范围裁定；已有下载二维码不等于设备邀请授权 |
| 数据库 Migration | 任务 T2.13 为 P0 | 列为 v0.1 暂不包含 | 新库创建已有；已有库升级未实现，不把 EnsureCreated 当迁移完成 |
| Gateway / ACL | 网关配置为 P1，ACL 仅模型和 UI 预留、不强执行 | 不在主要演示闭环内 | 网关配置未完成；ACL 页面为占位，不将完整执行计入基础 MVP |
| 正式前端工程 | 清单仍列未完成并建议 React | 实际已有 Vue/Vite 构建与发布集成 | 属文档滞后，不再列为待开发功能 |

依据：[第一阶段需求](</E:/workspace/HomeMesh/docs/01-phase-1-requirements.md#L26>)、[任务拆解](</E:/workspace/HomeMesh/docs/05-task-breakdown.md#L37>)、[现有 MVP 清单](</E:/workspace/HomeMesh/docs/07-mvp-checklist.md#L108>)、[前端发布集成](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/HomeMesh.WebApi.csproj#L21>)。

建议以“单管理员、ZeroTier、网络与成员配置闭环、Docker 部署”为基础验收口径，同时将邀请与迁移标为待负责人裁定。此建议不构成已批准的需求删减；若继续使用早期需求范围，邀请与迁移仍必须补齐。无论邀请是否延期，公开 Join 的安全和状态一致性问题都需要处理。

## 3. 已有实现与验收状态

| 模块 | 当前实现 | 状态与边界 |
|---|---|---|
| 后端与存储 | .NET 10、分层项目、SQLite/EF Core、初始化建库、健康接口 | 静态确认；未完成本次构建、启动及升级验证 |
| 管理员认证 | 初始化、BCrypt、登录/退出、HttpOnly Cookie、业务 API 会话检查 | 已有实现；Session 为进程内，登录审计不完整 |
| Provider | 协议抽象、ZeroTier Local API、Demo、健康状态/连接测试、配置页面 | 已有实现；配置持久化及应用方式有缺口，真实连接未验收 |
| 网络 | 创建/列表/详情/删除、Provider 绑定 | 已有实现；创建后独立改名和 Private 更新缺失 |
| 网络配置 | Easy Setup、路由/IP 池增删、DNS 保存、配置同步及同步状态 | 已有实现；服务端输入校验不足 |
| 成员 | 列表/详情/同步、授权/撤销、名称、固定 IP、桥接、角色和标签相关更新字段 | 已有实现；删除只删本地，公开 Join 可改写授权状态；真实客户端效果待验收 |
| 管理台 | Vue 3、TypeScript、Vite、Ant Design Vue、路由、国际化 | 主要 API 路径对齐；构建未验证，部分指标口径不准确 |
| 接入材料 | planet/moon 下载、带时效的公开下载链接和二维码 | 有下载实现；不能据此宣称 Enrollment 已完成 |
| 审计与观测 | 业务操作审计、同步状态、近期日志查询、Serilog | 部分实现；缺登录成功/失败等持久审计，查询未形成完整分页筛选 |
| 交付 | Dockerfile、Compose、CI/发布工作流配置、前端 publish 钩子 | 当前提交远端 CI 成功；本次未执行 Docker，未确认同提交镜像发布和真实部署 |

主要证据：[启动与接口映射](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L47>)、[认证服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Auth/AuthService.cs#L8>)、[网络服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L71>)、[成员服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L166>)、[管理台组合逻辑](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L487>)、[接入页面](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/AccessSection.vue#L20>)、[CI](</E:/workspace/HomeMesh/.github/workflows/ci.yml#L39>)。

## 4. 距离可验收 MVP 的关键差距

优先级定义：P0 为建议阻断真实交付的问题；P1 为本轮完善或范围裁定项。负责人列为建议负责角色，尚未指派具体人员。以下为代码静态确认，未声称已进行运行复现。

| 编号/优先级 | 缺口与影响 | 建议负责角色 | 验收条件 |
|---|---|---|---|
| G01 / P0 | 公开 Join 不验证邀请凭证；空 fingerprint 可复用设备；开启 AutoApprove 时可重新将人工撤销的成员设为授权 | 后端、安全评审、测试 | 根据选定范围关闭公开写入口或实现可验证的接入凭证；无效/过期凭证被拒绝；空标识不错误关联设备；人工撤销不能经 Join 绕过 |
| G02 / P0 | 删除成员只移除 SQLite 记录，ZeroTier 端成员仍可能保留并在同步后重现 | 后端、Provider、测试 | Provider 抽象及 ZeroTier 实现支持删除；删除后 Provider 和本地一致；重同步不恢复被删记录；Provider 失败不得返回已成功删除 |
| G03 / P0 | 网络创建后无独立属性更新入口；缺改名、Private 开关；V4 只能通过 Easy Setup 间接修改 | 后端、前端、测试 | 提供明确更新合同；页面可修改名称/Private/V4；刷新本地与 Provider 均保留新值；更新失败返回清晰错误 |
| G04 / P0 | 路由 CIDR 只检查斜杠，via 不验证；IP 池缺地址格式、顺序及 CIDR 包含验证；DNS server 缺 IP 验证；Easy Setup 同样不足 | 后端、前端、测试 | 非法 CIDR/前缀/via/DNS、倒置和越界地址池由服务端拒绝且不写库；前端显示具体错误；固定 IP 同步前采用一致地址规则。地址池重叠作为建议补充项，原需求仅预留 |
| G05 / P0（部署） | Provider 配置页面写应用目录 JSON，Compose 环境变量可覆盖；该文件不属于持久数据卷 | 后端、运维、前端 | 明确唯一生效配置来源；页面改动能按说明应用，容器重启/重建后保留；诊断与实际 Provider 使用相同配置，不出现“保存成功但无效” |
| G06 / P0（验收） | 完整 Demo 闭环、Docker/Linux、真实 ZeroTier 客户端流程缺本次运行证据 | 测试、运维 | 在可用环境通过构建测试；实测创建网络→配置同步→客户端入网→授权/撤销→固定 IP→路由/DNS→删除与重同步；重启验证持久化与日志 |
| G07 / P1，原需求 P0 | 登录成功/失败未持久写入 AuditLog；部分 Provider 状态/连接异常仅返回或写控制台 | 后端、测试 | 登录成功/失败和连接异常可在审计 API/页面查询；包含操作结果、时间及适当主体，且不记录凭据；补关键行为测试 |
| G08 / P1，按交付要求裁定 | 根目录镜像部署默认 Production，不启用 Swagger；本地构建示例为 Development，需区分环境判断验收 | 后端、运维、产品 | 明确交付环境的 OpenAPI 访问方式及权限；以对应部署实测，不以 HTML fallback 的 HTTP 200 作为 Swagger 成功 |
| G09 / P1 | Dashboard 的网关数取当前网络，策略数映射路由数；成员数被称作设备数，缺独立待授权数 | 前端、后端、测试 | 指标名称与数据口径一致；全局指标不随选网改变；待授权成员数明确显示；未实现策略不展示为已实现数量 |
| G10 / P1 | 需求/清单/API/部署说明与实现不同步 | 项目管理、设计、开发 | 形成一版明确 MVP 范围、当前 API 示例与部署路径；每项有实现/验收证据；移除“初始化自动登录”等不符说明 |

### 关键证据定位

- G01：[会话豁免](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L160>)、[公开 Join 端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/MemberEndpoints.cs#L30>)、[设备关联与授权写入](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L28>)。公开下载链接另有 Token 校验，不能将其与 Join 的缺凭证问题混同。
- G02：[本地删除实现](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberService.cs#L227>)、[Provider 契约缺成员删除](</E:/workspace/HomeMesh/src/HomeMesh.Abstractions/Providers/ISdwanControllerProvider.cs#L19>)。删除与撤销授权是两种操作，不能混作完成。
- G03：[网络服务现有方法](</E:/workspace/HomeMesh/src/HomeMesh.Application/Networks/NetworkService.cs#L11>)、[网络端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/NetworkEndpoints.cs#L111>)、[Easy Setup 修改范围](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/EasySetupService.cs#L29>)。
- G04：[路由校验](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/RouteService.cs#L27>)、[IP 池校验](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/IpPoolService.cs#L27>)、[DNS 清洗](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/DnsConfigService.cs#L25>)、[Easy Setup 校验](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/EasySetupService.cs#L19>)。
- G05：[配置保存](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/ProviderEndpoints.cs#L81>)、[生产环境变量与卷](</E:/workspace/HomeMesh/docker-compose.yml#L12>)。
- G07：[登录服务](</E:/workspace/HomeMesh/src/HomeMesh.Application/Auth/AuthService.cs#L12>)、[登录失败控制台日志](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/NetworkEndpoints.cs#L44>)、[Provider 健康端点](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/ProviderEndpoints.cs#L14>)。业务同步失败已有审计，不据此断言全部异常都无审计。
- G08：[Swagger 环境条件](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L89>)、[根目录部署默认 Production](</E:/workspace/HomeMesh/docker-compose.yml#L15>)、[本地构建示例默认 Development](</E:/workspace/HomeMesh/deploy/docker/docker-compose.yml#L22>)。本地示例默认暴露 8081，根目录镜像部署默认暴露 8080，安装说明需与选用配置一致。
- G09：[前端指标映射](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/composables/useAdminConsole.ts#L159>)、[后端统计字段](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Endpoints/NetworkEndpoints.cs#L88>)。
- G10：[仍称前端未工程化的清单](</E:/workspace/HomeMesh/docs/07-mvp-checklist.md#L117>)、[实际前端依赖](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/package.json#L6>)、[旧部署拓扑说明](</E:/workspace/HomeMesh/README.md#L86>)。实际镜像已包含 ZeroTier 启动逻辑，应由运维实测后统一安装说明。

## 5. 尚未完成但须区分范围的能力

1. **Enrollment：**只有实体及入网/下载相关基础代码，没有完整的邀请签发、有效期验证、指定网络、撤销、设备 enroll 闭环。是否纳入 v0.1 待裁定；若纳入，建议后端先定义凭证及设备关联合同，前端再对接，测试覆盖过期/撤销/错误网络/重复提交。
2. **Migration：**目前是新库自动创建，未发现 Migration 文件。若需要已有安装版本升级，应增加迁移、备份恢复与升级验收；若 v0.1 仅支持新装，必须明确限制及升级处理方法。
3. **Gateway：**已有模型/角色相关基础，但 LAN 子网、出口节点配置没有完整管理闭环，页面为占位。ACL 也仅预留，不能宣称已有可执行策略。
4. **已明确后续范围：**持久 Session/Refresh Token、多用户多租户、WireGuard/Headscale、自研 QUIC、客户端 Agent、完整 ACL Enforcement、HTTPS 证书自动配置。这些不应全部加到基础 MVP 阻塞项里。当前内存 Session 和 Demo 重启丢 Provider 状态应作为使用限制记录。

依据：[范围排除项](</E:/workspace/HomeMesh/docs/07-mvp-checklist.md#L108>)、[Gateway/ACL 占位](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/features/admin-console/components/sections/NetworkSection.vue#L364>)、[启动建库方式](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L63>)。

## 6. 本次真实验证结果

环境：Windows；已安装 .NET SDK 11.0.100 与 .NET/ASP.NET Core 10 运行时，Node 24.22.3。未安装 Docker。未验证与 CI 所用 .NET 10 SDK、Node 22 的完全一致性。

| 验证 | 实际操作 | 实际结果 |
|---|---|---|
| 后端构建测试 | `dotnet test HomeMesh.sln --logger "trx;LogFileName=mvp-audit.trx" --results-directory .software-factory/validation/mvp-audit` | NuGet 多个包下载每次超时 60 秒，部分项目还原成功，整体持续重试后主动停止；未进入完成的构建/测试阶段，无通过结果，也不是断言失败 |
| 前端类型与生产构建 | 前端目录执行 `npm.cmd ci --no-audit --no-fund`，成功后才执行 `npm.cmd run build` | 安装因 `ECONNRESET` 退出 1，附带清理目录 EPERM 警告；build 未执行。使用 npm.cmd 是为避开 PowerShell npm.ps1 执行策略限制，未修改系统策略 |
| Docker 构建和部署 | 检查工具可用性并阅读交付配置 | Docker 命令不存在；未执行容器验收 |
| 真实 ZeroTier | 检查 Provider 与调用代码 | 未操作实际 Controller/客户端，无真实组网通过证据 |
| 远端 CI | 后续只读查询当前提交的工作流与 job 结果 | 提交 `b635f9b` 的 CI 第 114 次运行及 Build and test job 均为 success；job steps 返回空，未读取完整日志，不报告具体测试通过数量 |
| 同提交镜像发布 | 后续按当前 head SHA 查询 Docker Release 运行 | 返回 0 条匹配运行；不能据此确认同提交镜像发布或 Docker 部署完成，也不据此推断历史从未发布 |

补充证据：[当前提交 CI 第 114 次运行](https://github.com/gmij/HomeMesh/actions/runs/26549219161)、[Build and test job](https://github.com/gmij/HomeMesh/actions/runs/26549219161/job/78207621968)、[同提交 Docker Release 查询](https://api.github.com/repos/gmij/HomeMesh/actions/workflows/docker-release.yml/runs?head_sha=b635f9be22a3680c038857675a6d87550d1ad974&per_page=1)。这是对本机验证受阻记录的补充，不等同于真实组网通过。

仓库内静态发现 17 个 `[Fact]`，包含一个骨架真值测试；这不是本次执行的通过数量。现有测试主要覆盖健康接口、未登录拒绝、错误登录、部分成员同步及地址池重复/删除、Provider 禁用状态和响应解析。缺少登录后完整管理流程、公开 Join/邀请、Provider 成员删除、网络更新、地址边界校验、生产文档入口及真实组网验收。根页面测试仅断言 HTML，缺少前端构建时的提示页也可能满足条件。

测试证据：[API 冒烟](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/WebApiSmokeTests.cs#L17>)、[成员回归](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/MemberWorkflowTests.cs#L16>)、[地址池测试](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/NetworkConfigWorkflowTests.cs#L12>)、[未构建前端的 HTML fallback](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/Program.cs#L148>)。

## 7. 里程碑、依赖与角色交接

| 里程碑 | 负责人/下一角色 | 依赖 | 退出条件 |
|---|---|---|---|
| M0 统一验收范围 | 项目负责人/需求；项目管理维护记录 | 本报告 | 确认邀请、Migration、Gateway/Swagger 的 v0.1 要求，并同步需求与清单；不改变已确认的安全修复优先级 |
| M1 修复交付阻塞 | 后端主责，Provider/前端/测试协作 | G01/G02/G04/G05 可先并行，G03 需前后端合同交接 | G01—G05 的行为与对应回归通过；G07/G08 有明确交付方案 |
| M2 完成选定范围 | 邀请：后端→前端→测试；迁移：数据层→运维→测试；指标/文档：前端与项目管理 | M0；邀请依赖 G01 的身份策略 | 范围内功能具备页面、API、持久化和验收证据；明确延期项有记录 |
| M3 MVP 交付验收 | 测试主责，运维搭建环境，开发修复 | M1、M2；依赖下载及 Docker/Linux/ZeroTier 环境可用 | 同一提交的构建/测试、Demo 浏览器闭环、Docker 新装/重启与真实客户端闭环均通过，保留日志及失败复验结果 |

下一角色获得的明确输入：需求角色先解决范围冲突；开发按 G01—G05 拆任务，先交 API 字段、状态码和失败语义再对接 UI；测试按本报告逐项建立用例，不只复用当前 smoke；运维提供可下载依赖的构建环境和隔离的 Docker/Linux/ZeroTier 验收环境。未分配实际人员、未承诺工期，也未将建议项记为已开发完成。

**本次审查交付已完成；MVP 开发与发布验收仍未完成。** 建议下一轮从匿名接入、Provider 成员删除、服务端校验开始，再闭合网络更新与部署配置，最后进行真实组网验收。
