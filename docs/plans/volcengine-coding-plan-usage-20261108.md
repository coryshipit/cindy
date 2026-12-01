# 火山方舟 Coding Plan 用量显示：需求、调研与实机验证结论

> 状态：已完成纸面调研（2026-11-08）与实机只读验证（2026-11-30），**经评估决定暂缓开发、及时止损归档**（面向 Cindy 上游 PR 暂不推进），结论见 §6.1。本文不含实现代码或 UI 终稿。
> 核对日期：2026-11-08（纸面基线），2026-11-30（实机只读验证与止损评估）。Cindy 源码基线：`feadb203dee25ff5ca7ca4051642a413a832c234`。
> 文档所在分支：`feat/volcengine-coding-plan-usage`。
> 接手者须知：本文的「纸面定义」「实机已观测」与「仍待验证」分区必须分开读；后续重启前先核对 §6.1 触发条件是否已变化。

目标是在 Cindy 中展示火山方舟 Coding Plan 的订阅用量。本阶段只回答「能不能读、能读到什么」，
不预设读取通道、不预设展示位置、不锁定数据模型。

## 1. 需求

### 1.1 目标

用户使用火山方舟 Coding Plan 跑任务时，能在 Cindy 内看到该订阅的额度使用情况与窗口重置时刻，
不必切到火山控制台。价值主张是**提前看到窗口余量**，避免在工作途中撞上限流。

### 1.2 已拍板的边界

| 决定 | 结论 | 理由 |
| --- | --- | --- |
| 本期范围 | **只做调研，不定实现方式** | 读取通道尚未落实，不宜先写死方案 |
| 周期范围 | **只显示官方实际返回的窗口**，不硬凑固定三个 | 官方按套餐返回 `periods[]` 数组，数量不固定 |
| 数据模型 | **本期不定**，待实机验证字段后再定 | 避免按推测结构固化 schema |
| 展示位置 | **后议**（设置页用量卡 / 新任务输入区均未定） | 数据层未成立前讨论 UI 无意义 |
| 调研深度 | **纸面调研**：只读官方文档与 CLI 文档，不实际执行 | 不在本期引入实机依赖 |
| 身份归属表述 | **账号/订阅级共享用量，不归因当前任务或模型** | 官方不支持按模型明细，归因即编造 |

### 1.3 明确不做

- 不抓取火山控制台或官网后台网页。
- 不记录、不落盘、不向 renderer 传递任何令牌或密钥。
- 不做成独立插件，走 Cindy 原生 provider 用量管线。
- 不编造请求次数、金额或按模型明细；官方无此数据。

## 2. 现状基线（已核实）

### 2.1 provider 预置已存在，不需要新建

| 事实 | 出处 |
| --- | --- |
| `id: volcengine-coding-plan`，中文名「火山方舟 Coding Plan」，英文名「Volcengine Ark Coding Plan」 | `packages/model-providers/catalog/providers.json` |
| 模型 `ark-code-latest`；`regionHint: cn`；`docsUrl: https://www.volcengine.com/docs/82379/1925114` | 同上 |
| Claude Code runtime：`https://ark.cn-beijing.volces.com/api/coding`；Codex / Pi：`.../api/coding/v3`（openai-chat） | 同上 |
| `authKind: key`（API Key 连接，不是 OAuth 订阅） | `packages/model-compat/src/upstream-profiles.json` |
| 品牌映射到 `volcengine`；控制台入口 `https://console.volcengine.com/ark/` | `providerBranding.ts`、`providerSetupLinks.ts` |

结论：**不需要新建 provider**，工作量在用量读取与展示，不在目录接入。

### 2.2 用量读取已有 5 个来源，火山会成为第 6 个

`apps/desktop/src/shared/providerQuotaSource.ts` 的 `providerWeeklyQuotaSource()` 是唯一分发点，
当前返回 `'codex' | 'claude' | 'xai' | 'kimi' | 'opencode-go' | null`。

| 来源 | 读取方式 |
| --- | --- |
| `claude` | **内置 CLI** 的 `get_usage` 控制请求 |
| `codex` | 内部接口 / web usage |
| `xai` | HTTP `billing?format=credits` |
| `kimi` | HTTP 官方 `/coding/v1/usages` |
| `opencode-go` | HTTP |

结论：4/5 走 HTTP，只有 Claude 走 CLI。**火山若只能走 CLI，将是第一个「Coding Plan + 外部 CLI」的
来源**，与现有主流模式不同，需要在方案阶段单独评估。

### 2.3 已有可复用的标准快照形态

`apps/desktop/src/shared/kimiCodingUsage.ts` 给出了 Cindy 对 Coding Plan 用量的标准形态：

```ts
interface KimiCodingUsageSnapshot {
  kind: 'kimi-coding-quota';
  windows: Array<{ id: KimiUsageWindowId; usedPercent: number; resetsAt: number | null }>;
  fetchedAt: number;
}
```

其窗口集合 `['limit_5h', 'limit_7d', 'limit_month_total', 'limit_month_code']` 同时覆盖
5 小时、周、月，证明**三周期在 Cindy 里已有先例**，且官方缺失窗口时的处理原则是注释明写的：

> Missing windows are not unlimited or zero use.

即**缺窗口不等于无限或零使用**，不得用缺省值填充。这条原则应直接沿用。

### 2.4 账户用量管线已有 GLM 的 API Key 先例

除 §2.2 的 `providerWeeklyQuotaSource()` 外，Desktop 还有
`apps/desktop/src/main/maker-host/provider-account-usage.ts` 的账户用量管线：Kimi、OpenCode Go、
DeepSeek、智谱 GLM 均在 main 进程向钉死的官方端点发 HTTP 请求。智谱只认领官方 Coding Plan
接入路径（CN / Global），用 Cindy 已保存的 API Key（裸 key）请求同域的
`/api/monitor/usage/quota/limit`，无需另做 SSO。认领还要求官方 origin、匹配路径及
`apiKey` 鉴权；代理连接不复用 key。快照进入设置页的账户用量卡；此事实**不等于**火山已有
可用的 API Key 用量端点，也不预定火山最终的展示位置。

因此选实现管线时不能只看 §2.2：火山的账号/订阅级额度形态也值得评估账户用量管线。
但必须先确认火山是否有可用现有 API Key 查询的官方端点、该 key 的身份是否与套餐一致。

### 2.5 Claude 的 CLI 读取范式可直接借鉴

`apps/desktop/src/main/maker-host/claude-native-cli.ts` 与
`apps/desktop/src/main/usage/claudeSubscriptionUsageRefresh.ts` 已实现：

- CLI 用自己的登录查询，**Cindy 不接触凭证**；
- IPC 立即返回缓存快照，后台按节流刷新（默认 180s）；
- 失败指数退避（5min 起 ×2 封顶 30min），**保留已有缓存**；
- 身份维度是 CLI 登录账号指纹，换号即清旧快照；
- 无法识别的输出形状按「解析失败」处理并退避，**不当作「没有套餐」**。

这套骨架是 `arkcli` 方案的现成模板，若最终选 CLI 通道可直接复用。

## 3. 官方 CLI 的字段定义（一手材料）

来源：`volcengine/ark-cli` 公开仓库（Apache-2.0，主分支 `main`，仓库最近推送 2026-10-29），
读取日期 2026-11-08。用到的官方文件：

- `skills/arkcli-usage/SKILL.md`、`skills/arkcli-usage/references/arkcli-usage-plan.md`（命令与输出字段）
- `skills/arkcli-auth/SKILL.md`、`skills/arkcli-auth/references/auth-modes.md`（认证模型）
- `skills/arkcli-docs/SKILL.md`（公开 OpenAPI 契约目录）
- `skills/arkcli-api-explorer/SKILL.md`（本机 Action 与公开目录的分工）
- `README.md`（安装方式）

该仓库是**分发仓库**（含 README、skills、dsh-plugins），不含 CLI 源码，因此字段来自官方 skills 文档，
而非源码类型定义。

### 3.1 命令

```
arkcli usage plan --product coding-plan         # 个人版
arkcli usage plan --product coding-plan-team    # 团队版
arkcli usage plan                                # 默认探 4 个 SKU
arkcli usage plan --all                          # 4 桶全跑，不探订阅
```

默认探 `personal × 2 + team × 2`，**只有 `subscribed` 桶才下发 usage 请求**；`--product` 跳过探测单查。
与 `usage balance --type plan` 是同一份数据，`usage plan` 输出更完整（带 `subscribed` / `updated_at`）。

### 3.2 输出结构

顶层 `viewer` + `items[]`；`items[]` 以 `product` / `edition` / `tier` / `seat_id` 标识身份，
每项含 `periods[]`：

```json
{ "label": "weekly", "used": 12500, "total": 50000, "percent": 25, "reset_at": "2024-06-06T00:26:40+08:00" }
```

### 3.3 Coding Plan 与 Agent Plan 的字段差异

| 字段 | Agent Plan | Coding Plan |
| --- | --- | --- |
| `periods[].label` | `5h` / `weekly` / `monthly`（后端返的 `daily` 不展示） | **`session` / `weekly` / `monthly`**，按 canonical order 稳定排序 |
| `periods[].used` / `total` | 绝对值 | **缺失**：后端只返 `Percent`，`used`/`total` 通过 `omitempty` 不出现 |
| `periods[].percent` | 由 `used/total*100` 计算 | **直接透传后端 `Percent`**（0–100） |
| `periods[].reset_at` | RFC3339 北京时间（UTC+08:00） | 同左；是**额度窗口刷新时间**，不是订阅到期时间 |

官方同时明写：

- **Coding Plan / Coding Plan Team 当前不提供按模型套餐明细**；这类问题只能用
  `usage plan --product coding-plan` 给 quota 快照并说明能力边界。
- **禁止改跑 `usage stats` 后把 platform / Endpoint Token 统计冒充 Coding Plan 套餐明细。**
- 订阅属于账号/子用户，**不由 active profile 类型决定**；platform profile 不等于没有套餐。

### 3.4 鉴权前提与调用面

**arkcli 当前采用的用量接口**属于控制面，与模型调用的数据面使用不同凭证。以下结论
针对官方 CLI 已记录的调用面；不能据此排除尚未核实的其他官方用量端点。

| 平面 | 凭证 | 覆盖范围 |
| --- | --- | --- |
| 数据面 | **ARK API Key**（`Authorization: Bearer`） | `+chat` / `+gen` / `+understand` / embeddings 等模型调用 |
| **控制面（含 usage）** | **SSO 派生的 STS**（V4 自签 + `X-Security-Token`），或长效 AK/SK | 列模型、endpoint、API Key、`usage` 等查询 |

依据 `skills/arkcli-auth/references/auth-modes.md`，其中明确把 `usage` 列为控制面接口。由此：

- **现有 ARK API Key 不能直接调用下列 arkcli 控制面接口**；是否另有可用 API Key
  鉴权的官方用量接口，仍待核实（§5.2）。
- `auth login` 的 AK/SK 通道在 0.1.16 已**关闭**，SSO 是唯一登录入口；STS 过期需 refresh，
  refresh 失败要重登。
- `auth_method="sts"` 是合法登录态，可来自 `source=ve`（借用本机 `volcengine-cli` 登录态）、
  `init-volc`、云开发机或 CI 注入 `VOLC_INIT_*`。这是潜在的免交互路径，但有额外前置条件。
- `arkcli auth apikey` 只是「选一把 API Key 写入凭证存储」，属数据面准备动作，**不能把它
  当作已获得 usage 权限**。

调用面（见 `arkcli-usage-plan.md`「调用面对齐」）：

| 产品 | 接口 |
| --- | --- |
| Coding Plan 个人版 | `/open/GetCodingPlanUsage`（OpenAPI） |
| Coding Plan 团队版 | `/open/GetSeatInfoUsage`（OpenAPI） |
| Agent Plan 个人版 / 团队版 | `/open/GetAFPUsage` / `/open/GetSeatAFPUsage` |

arkcli 走公网 OpenTOP 入口。火山另有公开 OpenAPI 契约目录，可用 `arkcli docs apis list` /
`docs apis spec --id` 读取（见 `skills/arkcli-docs`）。实机读取官方 CLI 1.0.49 的
`ve.zh` 已发布目录（§5.4）后确认：该次目录不收录 `GetCodingPlanUsage` /
`GetSeatInfoUsage`，因此未取得二者 spec；这**不等于**实际控制面
接口不存在，也不证明火山没有另一个 API Key 用量端点。

## 4. 关键风险（方案阶段必须先回答）

### 4.1 是否需要额外 SSO，取决于火山可用的用量接口（最高优先级）

已确认的 `arkcli` 控制面用量接口需要 **SSO 派生的 STS 登录态**，与 Cindy 保存的 ARK
API Key 是两套凭证（§3.4）。但 §2.4 的智谱实现表明，其他供应商可以另设同域、可凭
现有 API Key 查询的用量接口；**尚无证据证明火山存在或不存在同类接口**。因此不能将
「采用 arkcli 需 SSO」提升为「火山用量显示必须 SSO」。

- 若火山存在且确认可用现有 ARK API Key 读取对应 Coding Plan 用量的官方端点，优先评估
  无额外授权的路径，并核实 key 绑定的账号/订阅身份与返回用量的对应关系。
- 若只可使用已知控制面接口，则用户还需 SSO 授权（或已有可复用的有效登录态），并处理
  STS refresh；SSO 身份可能与 Cindy 当前连接的 key 属于不同账号或订阅。

方案阶段先核实 API Key 通道（§5.2），再决定授权交互与身份一致性校验；身份无法确认时
如何降级或拒绝展示仍是产品决策点。

### 4.2 只有百分比，没有绝对量

Coding Plan 后端只给 `percent`。因此：

- 只能表达「已用 X%」与「重置时刻」，**不能表达「还剩多少次」**；
- 与 `provider-settings.md` §4 现有规则相反方向的换算是必须的：该规则要求**统一显示剩余百分比**
  （100 − 已用，限制在 0–100），而 arkcli 给的是已用百分比，展示层必须做这个转换。

### 4.3 候选通道及其成本

`arkcli` 在当前仓库**零引用**，Cindy 未内置。控制面方案需要 STS；API Key 方案能否成立
尚待证实（§5.2）：

| 通道 | 判定 | 成本与阻塞 |
| --- | --- | --- |
| **现有 API Key 直连官方用量端点** | ❓ 待核实 | 不能用 ARK API Key 直接请求已知控制面接口；须先证实火山有可用端点、鉴权方式及账号/订阅归属，不能照搬 GLM URL |
| **arkcli CLI**（npm 全局包） | ⚠️ 有条件可行 | 用户需装 `@volcengine/ark-cli` 并有有效 SSO/STS 登录态；STS refresh 由 arkcli 负责。Cindy 侧要处理命令发现、进程隔离、凭证不进 renderer |
| **Cindy 直连已知控制面 OpenAPI** | ⚠️ 尚缺公开契约、成本较高 | Cindy 需自实现 V4 签名 + STS 获取与刷新；已发布目录未收录 `GetCodingPlanUsage`（§5.4），不能据同类接口推断其完整契约 |

只有在排除可用的 API Key 通道后，才能把额外 SSO 作为选用已知控制面通道的前置条件。

## 5. 证据分级

### 5.1 纸面已确认（依据官方 skills 文档）

1. Coding Plan 的 `periods[].label` 为 `session` / `weekly` / `monthly`（§3.3）。
2. Coding Plan 只有 `percent`，无 `used` / `total`，另有 `updated_at`（§3.3）。
3. `reset_at` 为 RFC3339 北京时间，语义是窗口刷新而非订阅到期（§3.3）。
4. Coding Plan **通常没有 `tier` 字段**（§3.3）。
5. 未订阅形态为 `subscribed: false` 且 `periods` 为空（`arkcli-usage-plan.md`「错误处理」）。
6. 错误按 `items[].error` 分桶隔离，一桶失败不影响其它桶（同上）。
7. `arkcli` 已记录的用量调用面属控制面，需 SSO/STS；ARK API Key 不适用于这些接口（§3.4）；其他官方端点未知。
8. Coding Plan 个人版 / 团队版的调用面分别为 `/open/GetCodingPlanUsage` / `/open/GetSeatInfoUsage`（§3.4）。

### 5.2 仍需实机确认（2026-11-30 状态更新）

1. 当前账号实际返回哪几个 `periods`，三档是否总在 —— **已实机观测（见 §5.5）**：个人版返回 `session` / `weekly` / `monthly` 三档，未使用窗口缺省 `reset_at`。
2. `GetCodingPlanUsage` 是否收录在公开 OpenAPI 目录：已核验 CLI 1.0.49 的 `ve.zh` 发布目录，未收录（§5.4）；该接口自身的公开 spec 与鉴权细节仍未取得，需其他官方渠道确认。
3. `arkcli` 安装后的实际行为：包体积已确认（`1.0.73` darwin-x64 解压约 43.6 MB，§5.5）；postinstall 钩子与 Skills 注入开关未实测。
4. 登录态存放位置与生命周期，以及 Cindy 能否在不接触用户凭证的前提下复用 —— **已实机观测（见 §5.5）**。
5. 调用频率限制，以及未登录 / 无订阅 / 网络失败的实际返回 —— 未登录 / 网络失败 / 无团队席位已实机观测（§5.5）；频率限制未压测。
6. 火山是否提供可凭现有 ARK API Key 请求的**官方 Coding Plan 用量端点**：查询官方接口文档/契约，核验端点、鉴权、响应和账号/订阅归属；不得把 GLM 的存在当作火山已支持，也不以 arkcli 只选控制面接口推断其不存在。如无可核实端点，记录证据及仍未知的范围，不向不明 URL 发送 key。**仍未证实存在此类端点。**
7. 若只能走控制面，SSO 登录在 Cindy 内的可行交互形态（系统浏览器 / 设备码 `--no-browser`）—— 已确认 `1.0.73` 支持两段式 `--no-browser --code` 与浏览器 SSO，但授权 `scope` 为 `Console:All:All`（§5.5）。

### 5.3 API Key 通道追加纸面核验

- 官方 [`arkcli` 鉴权说明](https://github.com/volcengine/ark-cli/blob/main/skills/arkcli-auth/references/auth-modes.md)
  明确把模型调用归于数据面 Bearer API Key，把 `usage` 归于控制面 STS/AK-SK。
  这是**已知接口**的鉴权边界，不是对全部可能端点的穷举。
- 第三方 [CodexRouter 的接口核对](https://github.com/HernanJiang/CodexRouter/blob/main/docs/volcengine-ark-coding-plan-quota.md)
  与 [cc-switch 源码](https://github.com/farion1231/cc-switch/blob/main/src-tauri/src/services/coding_plan.rs)
  均使用 `GetCodingPlanUsage` 控制面签名；cc-switch 源码注释称用推理 Bearer Key
  请求该网关得到 `400 InvalidAuthorization`。这是**第三方报告**，本次未用真实 key 复验。
- [CodexBar 的火山说明](https://github.com/steipete/CodexBar/blob/main/docs/doubao.md)
  另有「API Key 读取用量」路径：实际是对
  [`/api/coding/v3/chat/completions` 发一次模型请求](https://github.com/steipete/CodexBar/blob/main/Sources/CodexBarCore/Providers/Doubao/DoubaoUsageFetcher.swift)
  并读取 `x-ratelimit-*` 请求数响应头；该方案会发起推理，不保证返回限额头，也没有证据
  证明其对应本需求的 `session` / `weekly` / `monthly` 套餐已用百分比。因此**不能把此
  探测当作 Coding Plan 额度快照 API**。

**目前没有查到可凭现有 ARK API Key 直接读取 Coding Plan `periods[]` 的官方端点；
这不是「证明不存在」。**官方已发布目录的核验见 §5.4；仍未取得目标接口契约、
未核验 API Key 通道，也未向火山官方确认，§5.2 第 6 项保持待验证。不要猜测同域 URL
后发送用户 key。

### 5.4 官方目录实机核验（已取得目录，未取得 Coding Plan 用量 spec）

在隔离的临时 `HOME` 中运行 npm 官方发布包 `@volcengine/ark-cli-darwin-x64@1.0.49`
的二进制（下载包 SHA-512 与 npm `dist.integrity` 一致）。未传入 Cindy 的 API Key，
也**未调用任何账户用量或模型接口**。`arkcli docs apis list --format json` 初次返回
`not configured`；无凭证初始化临时 profile 后返回 `not logged in`。经用户同意通过浏览器
SSO，选择用户指定的 `default` 项目，再经用户允许激活 `coding-plan` 消费模式：CLI 报告
本地创建 `coding-plan_cn-beijing_personal` 和 `platform_cn-beijing_default` 两个 profile。
本次只对 CLI **已发布接口目录**执行只读 `docs apis list/spec`，不推断账户权限。

`docs apis list --format json` 返回 `target: ve.zh`、
`source_commit: 3a823a73fcea186b02850d53087b2ef2b4dd380b`，共 **183** 个 `apis[]` 条目；逐条检查
`id` / `operation_id` / `path`，**没有** `GetCodingPlanUsage` 或 `GetSeatInfoUsage`，
`coding-plan` 分组仅列出 `ListArkCodingPlanModel`。对比核验：目录收录
`agent-plan-GetAFPUsage`，其 `docs apis spec --id agent-plan-GetAFPUsage` 的操作级
`security` 为 `VolcSignatureV4`；`coding-plan-ListArkCodingPlanModel` 与
`usage-GetInferenceUsage` 的操作级 `security` 也同为 `VolcSignatureV4`。
`GetInferenceUsage` 说明是按时间/接入点/模型统计 token 与请求数，**不等于**套餐窗口额度。
注意各 spec 的公共 `components.securitySchemes` 同时定义 `BearerAuth` 和
`VolcSignatureV4`，必须读操作级 `security`，不能因公共组件含 Bearer 就推断任一操作支持 API Key。

**结论范围**：该版本、`ve.zh` 目标的已发布目录不提供所需接口 spec；不证明接口
不存在、不能替代接口本身的鉴权核验，也不能排除未收录的其他官方 API Key 通道。
CLI 登录时的 SSO 要求只说明目录访问前置，不表示目录里所有接口均需 SSO。

### 5.5 实机只读用量验证（2026-11-30，已脱敏）

在隔离临时 `HOME` 中运行 npm 官方发布包 `@volcengine/ark-cli-darwin-x64@1.0.73`（SHA-512 与
npm `dist.integrity` 一致，解压体积约 43.6 MB），全程未读取 Cindy 已保存 API Key，未创建或
修改任何账号资源；验证完成后立即清理临时目录与登录态。

实测 `arkcli usage plan --product coding-plan --format json` 脱敏输出结构如下：

```json
{
  "viewer": {
    "auth_method": "sso",
    "is_root": true,
    "user_id": "<user_id>",
    "user_name": "<user_name>",
    "account_id": "<account_id>",
    "profile": "coding-plan_cn-beijing_personal",
    "tenant": "volc",
    "region": "cn-beijing",
    "project_name": "default"
  },
  "items": [
    {
      "product": "coding-plan",
      "edition": "personal",
      "subscribed": true,
      "periods": [
        { "label": "session", "percent": 0 },
        { "label": "weekly", "percent": 0, "reset_at": "<RFC3339+08:00>" },
        { "label": "monthly", "percent": 0, "reset_at": "<RFC3339+08:00>" }
      ],
      "updated_at": 1700000000
    }
  ]
}
```

实机观测到的 6 项关键工程事实（多处修正或补充了 §3 纸面文档）：

1. **`updated_at` 实为 10 位秒级时间戳（Epoch seconds），而非官方文档所称毫秒（ms）**。若后续实现解析器，必须做秒/毫秒归一化，否则时间换算会错成 1970 年。
2. **`session` 窗口未使用（`percent: 0`）时不返回 `reset_at`**。快照模型必须允许 `resetsAt: number | null`，UI 不能假设每个窗口都有重置时间。
3. **单桶网络失败时退出码仍为 `0`，且 `subscribed: false` 与非空 `error` 并存**。离线执行 `--product coding-plan` 时，CLI 返回 exit `0` 并在 `items[0]` 同时给出 `subscribed: false` 与请求错误（目标地址为 `https://ark.cn-beijing.volcengineapi.com/?Action=GetCodingPlanUsage&Version=2024-01-01`）。解析逻辑必须**先判 `item.error`**，不能将网络失败误判为「未订阅」而清空已有缓存。
4. **未配置 / 未登录 / 离线身份查询与本地存储布局**：
   - 未配置时 `usage plan --product coding-plan --format json` 返回 exit `1`，JSON 为 `{"ok":false,"error":{"type":"error","message":"not configured, ..."}}`；
   - 未登录时 `auth status --format json` 返回 exit `0`，JSON 为 `{"auth_method":"none","logged_in":false,...}`；
   - 已登录后 `auth whoami --format json` 可**纯本地离线**返回身份摘要（`account_id` / `user_id` / `trn` / `is_root` / `auth_method` 及脱敏默认 Key），适合做换号指纹检测；
   - 已登录后 `auth status --format json` 会联网校验（离线返回 exit `1` + `error.type = "network_unreachable"`），在线时包含 `control_plane_auth.sts_expires_at_ms` 与 `profiles_summary[].plan_tier`（`usage plan` 本身不返 `tier`）；
   - 本地凭据落盘在 `~/.arkcli/{config.yaml,.env,identities/volc-<account_id>/{token.json,metadata.json,apikey.json,sts.json,user_id.json}}`，默认 `--credential-store` 为 `encrypted-file`（不访问系统 keyring）。
5. **个人版与团队版探测差异**：无团队席位的个人账号显式传入 `--product coding-plan-team` 时返回 exit `0` + `subscribed: true` + `error: "no seat bound to caller..."`；不传 `--product` 的 `arkcli usage plan --format json` 会自动探测账号下已订阅产品，可兼容个人/团队版，但耗时明显高于单桶查询。
6. **SSO 授权权限面与交互门槛**：浏览器 SSO（`arkcli auth login volc-sso`）使用 `client_id=trn:signin:::devtools/same-device` 与 **`scope=Console:All:All`**（火山引擎控制台全量权限，而非最小化的 Coding Plan 权限）；`1.0.73` 虽新增非 TTY 两段式 `--no-browser --code`，但首登交互向导仍会依次询问项目与套餐类型。

## 6. 验收结论

**基于已知控制面接口，技术上已证实可读出真实用量；但面向 Cindy 上游 PR 综合评估后，决定暂缓开发、及时止损（见 §6.1）。**

| 通道 / 产品形态 | 判定 | 核心瓶颈 |
| --- | --- | --- |
| 现有 API Key 查询官方用量端点 | ❌ 未证实存在 | 纸面与实机均未找到可复用 ARK API Key 的官方配额接口；推理与配额仍属两套凭证 |
| 复用本机已装 `arkcli`（纯 CLI 方案） | ⚠️ 体验门槛过高 | 纯 API Key 用户本来无需装 `arkcli`，为查用量被迫装 CLI 并终端登录，体验不达标 |
| 按需托管 `arkcli` + 界面引导 SSO | ⚠️ 体验割裂且维护重 | 仍要求 API Key 用户做二次 SSO；需托管 ~43 MB 跨平台二进制并处理首登向导与单身份限制 |
| 升级为「火山账号一键登录」替代 API Key 接入（纯 HTTP 或套 `arkcli`） | ❌ 权限面与契约风险过高 | SSO 需申请 `scope=Console:All:All` 全控制台权限；且依赖未收录公开目录的 `GetCodingPlanUsage` 与 CLI 专用 `client_id`，同时还要处理双平面 API Key 同步 |

### 6.1 2026-11-30 止损结论与重启条件

本需求的目标是**回馈 Cindy 上游主仓 PR**。在实机验证并对照 Cindy 核心产品原则与安全边界后，确认根因在于**火山方舟后端将模型推理（ARK API Key）与套餐配额（控制面 STS / V4 签名）拆分为两套凭证，且缺乏最小权限的 Coding Plan OAuth scope**：

- 若保留 API Key 接入，任何客户端方案都无法做到 GPT / Claude / Kimi / GLM 那样的“接入即自动显示用量”；
- 若改为账号 SSO 接入，又必须承担 **`Console:All:All` 全控制台权限面**、非公开接口契约和双平面 Key 同步的长期安全与维护成本。

因此**本分支止步于调研与实机验证归档，不进入主仓代码实现**。后续仅在满足以下任一条件时值得重启：

1. **火山官方开放 API Key 可直查的 Coding Plan 配额 HTTP 端点**（可直接复用 Cindy `provider-account-usage.ts` 体系，对齐 Kimi / 智谱 GLM 体验）；
2. **火山官方提供最小权限的 Coding Plan OAuth 接入契约**（不再要求 `Console:All:All` 与借用 CLI `client_id`）；
3. 改由**可选的 Cindy 社区插件（`.cindy`）**形态承载跨厂商非标聚合看板，与 Core 安全边界隔离。

调研与实机验证阶段达成情况：

1. 确认 `periods[]` 字段结构、周期 label、缺省字段语义与 `reset_at` 语义 —— **已达成**（§3、§5.5）。
2. 区分「官方定义已确认」与「真实输出已观测」 —— **已达成**（§5.1–§5.5）。
3. 拿到实机真实 JSON 并发现 `updated_at` 单位、空 `reset_at`、网络错误退出码与 `Console:All:All` scope 等关键约束 —— **已达成**（§5.5）。
4. 给出面向 Cindy 上游 PR 的可行性与止损结论 —— **已达成**（本节）。

## 7. 历史待定事项（已随 §6.1 暂缓）

| 事项 | 状态 |
| --- | --- |
| 读取通道 | 已实机跑通 `arkcli`，但各路径均存在体验或安全硬伤，已暂缓（§6.1） |
| 数据模型（快照 schema 与窗口 id 命名） | 已明确实机字段约束（§5.5），暂不落地代码 |
| 展示位置（设置页 / 新任务输入区 / 两处） | 暂缓 |
| 端范围（Desktop / Mobile 跟随） | 暂缓 |
| API Key 端点可用性 / 最小权限 OAuth | 阻塞项，待火山官方能力演进后复核（§6.1） |
| UI 文案与术语（「火山方舟 Coding Plan」入 `i18n/GLOSSARY.md`） | 暂缓 |

## 8. 相关正本

- 供应商用量产品语义：[`provider-settings.md`](../product-rules/provider-settings.md) §4
- 用量缓存回显与隔离：[`model-selector-unified.md`](../product-rules/model-selector-unified.md)
- 用量历史图表：[`usage-history-charts.md`](../design-rules/usage-history-charts.md)
- provider 接口协议审计：[`provider-interface-audit.md`](../dev-rules/provider-interface-audit.md)
- 项目知识归属：[`development-workflow.md`](../dev-rules/development-workflow.md) §4
