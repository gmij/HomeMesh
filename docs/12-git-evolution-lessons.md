# HomeMesh Git 演进复盘与可复用经验

审查日期：2026-12-06。基线：`main / b635f9b`。本轮读取提交日志、关键 diff、当前实现和相关测试，产物为项目知识与改进交接，不是一次新功能开发或运行验收。

## 1. 历史说明了什么

当前 HEAD 可达 165 个提交，其中 163 个非合并提交、2 个合并提交；作者日期为 2026-05-16 至 2026-05-28。5 月 17—18 日有 131 个非合并提交，集中建立骨架和基础流程。提交数量只用于定位演进阶段，不表示工作量或质量评分。

本轮先浏览当前分支日志，再抽查下面问题链的实际 diff；没有逐行审查所有历史代码，也未将提交标题当作验收证据。历史变更中的设计做法需结合当前使用条件采用，不能由“曾经修过”推断“所有入口均已安全或完整”。

| 阶段 | 代码实际演进 | 代表提交与意义 |
|---|---|---|
| 设计与骨架 | 需求、任务、领域模型、Provider 契约、分层工程先建立 | [c00a5e1 原任务拆解](https://github.com/gmij/HomeMesh/commit/c00a5e1)、[05483d7 Provider 契约](https://github.com/gmij/HomeMesh/commit/05483d7) |
| 从占位到可操作 | ZeroTier 从 stub 改为 Local API，随后加入同步、登录、Easy Setup、Demo、自助 Join | [eabcf32 真实 Provider](https://github.com/gmij/HomeMesh/commit/eabcf32)、[360cccc 同步自动授权](https://github.com/gmij/HomeMesh/commit/360cccc)、[f15af9d 公开 Join](https://github.com/gmij/HomeMesh/commit/f15af9d) |
| 前端独立 | 从内嵌页面演进为 Vue 应用、页面组件、API 层和组合逻辑，发布方式随之改变 | [f34f417 前端工程重构](https://github.com/gmij/HomeMesh/commit/f34f417) |
| 交付修正 | 前端入口缺失、发布 target 时序、输出复制、缓存与构建输入检查连续调整 | [bc11d0e 镜像内发布](https://github.com/gmij/HomeMesh/commit/bc11d0e)、[9dd391e 恢复硬性检查](https://github.com/gmij/HomeMesh/commit/9dd391e)、[fd17151 复制前端产物](https://github.com/gmij/HomeMesh/commit/fd17151) |
| 使用边界打磨 | API 响应兼容、端口/外部地址、角色数据、人工撤销、地址池重复、错误展示和国际化陆续修正 | [40cd72d 响应兼容](https://github.com/gmij/HomeMesh/commit/40cd72d)、[951aa6f 地址与端口](https://github.com/gmij/HomeMesh/commit/951aa6f)、[61e5c2a 成员状态](https://github.com/gmij/HomeMesh/commit/61e5c2a)、[b635f9b 错误边界](https://github.com/gmij/HomeMesh/commit/b635f9b) |

可沉淀的主线是：让原型流程逐步具备明确的状态规则、依赖合同、发布产物和回归证据。后续应保留这些约定，同时补齐仍然缺失的入口与验收。

## 2. 值得保留的工程经验

### L01：前后端发布由同一个标准入口拥有，最终产物必须检查

**历史证据：**[bc11d0e](https://github.com/gmij/HomeMesh/commit/bc11d0e)转为镜像内部多阶段 publish；[c6e055f](https://github.com/gmij/HomeMesh/commit/c6e055f)调整前端构建的 MSBuild 触发时机并修正锁文件下载源；[fd17151](https://github.com/gmij/HomeMesh/commit/fd17151)又补上发布后复制。说明“前端能 build”与“后端发布目录含前端”是不同条件。

[86a3baa](https://github.com/gmij/HomeMesh/commit/86a3baa)加入镜像烟测后，[8db9f6d](https://github.com/gmij/HomeMesh/commit/8db9f6d)一度因 HTML fallback 而放宽入口检查，[9dd391e](https://github.com/gmij/HomeMesh/commit/9dd391e)重新将缺少 index 设为构建和烟测失败，并对 publish 阶段禁用缓存。这是一条有实际 diff 支撑的反复，不只来自提交说明。

**沉淀规则：**本地、CI、Docker 复用标准 publish 入口；构建成功后同时检查后端 DLL、真实前端入口与资源，兜底提示页不能替代应用。缓存应服务于可复现交付，不能掩盖前端变更。

**当前依据：**[发布 target](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/HomeMesh.WebApi.csproj#L21>)、[构建产物检查](</E:/workspace/HomeMesh/deploy/docker/Dockerfile#L24>)、[镜像烟测](</E:/workspace/HomeMesh/.github/workflows/docker-release.yml#L60>)。现有镜像烟测检查文件和可执行权限，尚未启动应用验证 HTTP/JS 资源；这是后续补强点，不能描述成已有浏览器验收。

### L02：部署可复现要覆盖源码、外部下载、工具版本和配置

**历史证据：**[20aab1f](https://github.com/gmij/HomeMesh/commit/20aab1f)补子模块同步和输入验证；[bc11d0e](https://github.com/gmij/HomeMesh/commit/bc11d0e)调整 Docker 输入与构建路径；[c6e055f](https://github.com/gmij/HomeMesh/commit/c6e055f)规范 npm 锁文件 URL。问题范围已超出应用源码本身。

**沉淀规则：**干净 checkout 应能按标准步骤取得所有构建输入；明确每个文件是必需、可选还是由下载生成；锁文件、子模块与外部补丁需可追溯，工具版本也应记录。

**当前边界：**[镜像构建](</E:/workspace/HomeMesh/deploy/docker/Dockerfile#L3>)仍使用 SDK `latest`，并从第三方 `master` 下载生成工具源码；后续应固定版本或校验摘要。[输入检查](</E:/workspace/HomeMesh/.github/workflows/docker-release.yml#L34>)中的一个 `mkworld.cpp` 检查带 `|| true`，但构建随后会下载并覆盖该文件，不能仅据此宣称最终缺少必需源码也能发布。改进应说明文件来源和失败条件，而不是机械删除容错。

### L03：自动同步应尊重人工意图，并覆盖所有写入口

**历史证据：**[360cccc](https://github.com/gmij/HomeMesh/commit/360cccc)加入同步时自动授权；[61e5c2a](https://github.com/gmij/HomeMesh/commit/61e5c2a)增加人工阻止授权的状态及回归测试。自动授权从“只看网络开关”演进为“还要尊重人工撤销”。

**沉淀规则：**Provider 的观察状态与管理员的决定分开保存，自动过程不能无条件覆盖人工意图；同一状态规则必须用于同步、Join、导入等全部入口。扩展功能时先列出状态的写入路径，再确定合并优先级。

**当前依据：**[人工授权状态封装](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberProviderState.cs#L25>)、[同步保护](</E:/workspace/HomeMesh/src/HomeMesh.Application/Sync/NetworkSyncService.cs#L59>)及[相关回归测试](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/MemberWorkflowTests.cs#L39>)。该测试直接预置阻止标记，并非完整执行“撤销→同步”。公开 Join 仍按网络 AutoApprove 直接赋值，未复用这条保护；关闭自动批准时撤销、再开启的预期也需明确。历史修复不能据此算作全入口问题已解决，继续对应 R1-A。

### L04：兼容脏数据、前置条件和重复请求，应落在业务边界

**历史证据：**[61e5c2a](https://github.com/gmij/HomeMesh/commit/61e5c2a)把空值、`unknown`、`unknow` 角色归一到 Device，并将新网络 V4 自动分配默认为关闭；[3984bfa](https://github.com/gmij/HomeMesh/commit/3984bfa)补同一网络地址池范围的重复检查及回归。它们分别处理历史数据、配置先后顺序和重复提交。

**沉淀规则：**兼容规则统一放在读取/写入的业务边界，前端提示用于改善体验，服务端负责最终校验；功能开关依赖资源时，先满足前置配置再启用。重复请求需要定义幂等返回或明确冲突，不能只依赖按钮禁用。

**当前依据：**[角色归一化](</E:/workspace/HomeMesh/src/HomeMesh.Application/Members/MemberProviderState.cs#L11>)、[地址池重复判断](</E:/workspace/HomeMesh/src/HomeMesh.Application/NetworkConfig/IpPoolService.cs#L35>)、[配置回归测试](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/NetworkConfigWorkflowTests.cs#L12>)。角色归一并不是角色白名单；完全相等范围检查也不是 IP 格式、范围包含、重叠或并发唯一性校验，这些仍需单独验收。

### L05：用真实协议响应形状定义适配合同，保留可复用的回归夹具

**历史证据：**[eabcf32](https://github.com/gmij/HomeMesh/commit/eabcf32)让 Provider 从 stub 转为真实调用；[40cd72d](https://github.com/gmij/HomeMesh/commit/40cd72d)把成员 ID 列表从直接反序列化字符串数组，改为同时兼容数组和对象键，并加入 `{}` 与数组的测试。

**沉淀规则：**Provider 将外部协议差异吸收在适配层；每种被支持的响应形状用最小样本固定下来。假 Provider 适合复现业务决策，真实协议响应样本适合验证映射，二者互补；Demo 成功不能替代真实设备验收。

**可复用成果：**[ZeroTier 响应测试夹具](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/ZeroTierLocalApiClientTests.cs#L12>)，以及[成员流程测试中的 FakeProvider 和内存 SQLite](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/MemberWorkflowTests.cs#L108>)。现有用例不覆盖全部网络/成员更新合同，后续可沿用夹具补齐，而不必为每条业务规则准备真实控制器。

### L06：内部端口、对外端口和公开 URL 是一份跨层合同

**历史证据：**[951aa6f](https://github.com/gmij/HomeMesh/commit/951aa6f)同时调整两套 Compose 的监听/映射/Provider 端口，entrypoint 识别端口变化，并新增公开基础 URL 解析与 3 个测试。它不是只修改一个默认数字。

**沉淀规则：**分别命名进程监听端口、宿主映射端口、对外公布端口；明确推导关系及哪些变化需要重建下载材料。下载 URL 优先采用明确配置，回退行为按代理场景验证，不把容器内地址发给外部设备。

**当前依据：**[Compose 关联配置](</E:/workspace/HomeMesh/docker-compose.yml#L8>)、[端口与材料更新](</E:/workspace/HomeMesh/deploy/docker/entrypoint.sh#L67>)、[解析器](</E:/workspace/HomeMesh/src/HomeMesh.WebApi/PublicBaseUrlResolver.cs#L13>)及[单测](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/PublicBaseUrlResolverTests.cs#L10>)。当前解析器取 origin，会丢弃配置中的 path；单测也固定此行为。因此“反向代理挂在子路径”不能推断为已支持，仍需明确约束或另行实现。

### L07：用户提示与故障诊断分层，保留错误结果的合同

**历史证据：**[08ad284](https://github.com/gmij/HomeMesh/commit/08ad284)补后端日志、同步异常上下文及前端错误处理；[b635f9b](https://github.com/gmij/HomeMesh/commit/b635f9b)又收敛部分 API 的 detail 和页面冗余错误展示。方向从“补足排障信息”演进为“按接收者选择信息”。

**沉淀规则：**接口返回稳定、可理解的错误和状态码，内部日志保留定位上下文；不同入口共用错误读取规则。敏感配置和完整异常不进入普通页面提示，诊断信息也应有明确访问及脱敏边界。

**当前依据：**[前端错误读取](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/api/client.ts#L59>)、[异常元数据序列化](</E:/workspace/HomeMesh/src/HomeMesh.Application/Diagnostics/ExceptionMetadataSerializer.cs#L12>)及[错误登录响应测试](</E:/workspace/HomeMesh/tests/HomeMesh.Tests/WebApiSmokeTests.cs#L49>)。前端仍会将收到的 detail 写浏览器日志，部分同步响应/审计仍保存异常细节；不能将最新提交概括为“所有接口均已脱敏”。

### L08：CSP 与国际化兼容应在构建期解决，并检查升级后的行为

**历史证据：**[669ac65](https://github.com/gmij/HomeMesh/commit/669ac65)限定依赖路径，将两个依赖中的动态 Function 构造替换为 globalThis，并加入 i18n 编译；[3843b4a](https://github.com/gmij/HomeMesh/commit/3843b4a)调整预编译消息加载、运行时选项和翻译错误回退。

**沉淀规则：**遇到依赖与 CSP 不兼容，优先定位依赖并做有范围的构建兼容，不为单个问题整体放宽策略；预编译和运行时模式必须配套。依赖升级时验证补丁仍匹配、翻译插值和语言切换仍正确。

**当前依据：**[限定路径的构建转换](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/vite.config.ts#L12>)、[消息预编译设置](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/vite.config.ts#L38>)及[翻译回退](</E:/workspace/HomeMesh/src/HomeMesh.AdminConsole/src/i18n.ts#L33>)。精确字符串替换可能在依赖升级后不再命中；显示翻译 key 只能降级提示，不能算翻译正确。本轮没有浏览器/CSP 执行证据。

### L09：用小闭环交付，文档随行为变更一起更新

**历史证据：**早期[1b045e0](https://github.com/gmij/HomeMesh/commit/1b045e0)补明确 IResult 返回类型，[09afc0b](https://github.com/gmij/HomeMesh/commit/09afc0b)、[7e952fb](https://github.com/gmij/HomeMesh/commit/7e952fb)删除重复 DI 扩展，[dc13ed7](https://github.com/gmij/HomeMesh/commit/dc13ed7)补 SQLite 目录创建。说明骨架“文件齐全”之后，还需要组合、构建和新环境启动验证。

与此同时，[开发指南初稿](https://github.com/gmij/HomeMesh/commit/97dee29)之后 Provider、前端和发布方式已多次改变，当前[开发指南](</E:/workspace/HomeMesh/docs/06-development-guide.md#L60>)仍描述 Provider 为占位。不能因文档标题写“当前”就忽略更晚的代码证据。

**沉淀规则：**一个交付切片尽量同时完成合同、实现、注册、测试、启动材料和文档更新。代码重构或部署拓扑改变时，同步审查说明与原验收，不把过期建议当作事实。数据库目录自动创建是首次启动准备，不代表已有库迁移已实现。

另一个具体合同变化是：[61e5c2a](https://github.com/gmij/HomeMesh/commit/61e5c2a)曾为成员更新增加 POST 并保留 PATCH，[3984bfa](https://github.com/gmij/HomeMesh/commit/3984bfa)随后移除成员 PATCH，并为若干删除操作增加 POST 别名。应按实际路径同步文档和调用方；这些 diff 不能证明修改动机一定是网关或代理兼容，复盘不虚构原因。

## 3. 可直接复用的资产与待验证规则

| 资产/约定 | 当前可复用内容 | 使用边界 |
|---|---|---|
| 统一 publish 入口及镜像文件检查 | 前后端共同发布、强制关键文件存在 | 还需启动应用和加载资源验证 |
| FakeProvider + 内存 SQLite | 成员状态和应用决策的回归夹具 | 不替代 ZeroTier 协议或连通性验证 |
| 协议 JSON 响应样本 | 空对象和数组兼容样本 | 新响应形状需明确加入合同和测试 |
| PublicBaseUrlResolver 及其测试 | 显式配置优先、origin 回退规则 | 不等于子路径代理或真实代理链已验收 |
| 人工授权保护和角色归一化 | 保存本地意图、兼容已知旧值 | Join 等其他写入口和未知角色仍需明确规则 |
| 统一错误读取与异常上下文 | 用户提示和内部排障分层 | 浏览器日志、同步响应和审计的访问/脱敏边界需复核 |

以上“可复用”指当前源码存在；未声称本轮重新运行通过。仓库当前提交的远端 CI 成功记录已在[任务对照表](</E:/workspace/HomeMesh/docs/10-original-plan-comparison.md#L27>)说明，不能据此替代每条经验的独立验收。

## 4. 将经验接回里程碑

下表是建议落实的改进交接，不是已指派、已实现或已验证的任务。原任务编号和优先级不变，避免重复计算工作量。

| 改进编号 | 下一步 | 建议负责角色 | 关联路线 | 验收方式 |
|---|---|---|---|---|
| H01 | 将人工撤销规则用于全部接入/同步写入口，补缺失路径回归 | 后端、测试 | R1-A；L03 | 自动批准开启后，人工撤销不能经 Join/重同步绕过；空设备标识不错误关联 |
| H02 | 补地址池/路由/DNS 的真实输入与重复并发规则 | 后端、前端、测试 | R1-D；L04 | 非法地址/越界/倒置被拒绝；定义并测试重复请求及并发结果；不能只用非标准地址测试“重复” |
| H03 | 为非默认端口、公开 origin 和材料重生成补集成验收 | 运维、后端、测试 | R1-D/R4；L06 | 端口变更、重启及代理后下载链接和 planet/moon 指向可达地址；子路径支持范围明确 |
| H04 | 固定关键构建输入并补启动级镜像烟测 | 运维、测试 | R3/R4；L01/L02 | 干净 checkout 可复现；缺关键产物构建失败；运行镜像可初始化并加载真实 JS/CSS；绑定提交及镜像摘要 |
| H05 | 将协议样本和 FakeProvider 夹具用于删除、网络更新、失败结果的回归 | 后端、Provider、测试 | R1/R4；L05 | 应用用例确实调用 Provider，失败不伪报成功；外部响应形状经已知样本验证 |
| H06 | 统一对外错误合同与诊断访问边界，更新示例 | 后端、前端、测试 | R3-A；L07 | 网络/登录/同步失败均有清晰状态和提示；可操作业务错误保留语义，普通响应不包含不应暴露的详情，诊断仍可定位 |
| H07 | 给 CSP 转换和 i18n 预编译增加升级后验收 | 前端、测试 | R3/R4；L08 | 严格 CSP 下真实 bundle 可运行；目标依赖替换命中可证明；中英文、插值及缺 key 行为符合约定 |
| H08 | 将实现、发布行为变化与文档更新纳入同一交付切片 | 项目管理、开发、文档 | R3-C；L09 | Provider/路由/端口/初始化说明与同提交实际行为一致，完成项附测试/产物证据 |

## 5. 本轮完成与限制

本轮沉淀的是提交和当前实现可证明的演进经验，以及需要继续验证的改进项。没有重放历史环境、执行构建测试、下载依赖、部署或发布，也没有修改业务代码。已保留原有未提交的审查文档和路线图。

下一轮实施时，可先复用 L03/L05 的状态规则与测试夹具推进 R1；交付时复用 L01/L02/L06 的产物和配置合同。每完成一项 H 改进，再记录实际提交和验收结果，不能仅凭本复盘将其标记为已落实。
