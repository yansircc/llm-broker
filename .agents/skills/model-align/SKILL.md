---
name: model-align
description: 核对并更新本 broker 的 Codex 与 Claude 模型目录、账号通道支持、请求参数、计费估算和退役计划。用于“对齐模型”“更新模型适配”“退役旧模型”或排查 model not supported；按用户范围执行审计、实现和上线验收，不用于安装本地模型或单纯切换个人客户端默认模型。
---

# 模型对齐

适用于本仓库的 ChatGPT 登录 Codex 通道与 Claude 订阅/OAuth 通道。
先区分“模型已公开”“该通道支持”“该账号有权限”“中转已适配”“部署后实调通过”，不要把它们合成一个支持结论。

## 确定本次范围与本地基线

- “先看看”只审计；要求更新才修改。提交、推送、部署按当前会话已给的授权执行，不重复索取已给的授权，也不把一次历史发布当成本次授权。
- 先执行 `date`，核对 Git 状态、分支与当前部署记录。历史型号、日期、成功回执都只是线索；这次重新核对相关事实。
- 读取根目录 `AGENTS.md`、[模型生命周期约定](../../../docs/operations/model-lifecycle.md)；涉及发布时读取 [deploy Skill](../deploy/SKILL.md)。沿用本次工作区，不覆盖其他未提交内容。
- 模型变化轴在 provider 驱动；稳定的是 relay/pool 执行语义。目录、模型规范化、协议与价格先在驱动内解决；别为一个型号把 provider 判断扩散到 core，或新建一套影子可用性状态。

本地定位入口（从仓库根运行）：

```sh
rg -n 'ModelEntries|SupportedModels|ReplacedBy|RetiresAt|normalize.*Model|CanServe' internal/driver
rg -n 'Models\(\)|compatOpenAIModel|handleListModels' internal/server
rg -n 'retire|context|pricing|Probe|BuildRequest' internal/driver/model_retirement_test.go internal/driver/*test.go
```

重点文件：`internal/driver/codex_models.go`、`claude_models.go`、各 provider 的 `BuildRequest` / `Interpret` / `Probe`，以及 `internal/server/compat_openai_claude.go`。检查现有测试和 `docs/deployments/`，不要重建已有抽象。

## 核验支持事实

1. 对照当前官方通道文档、模型页、迁移与退役通知。Codex 从 https://learn.chatgpt.com/docs/models 开始；Claude 从 https://code.claude.com/docs/en/model-config 与 https://platform.claude.com/docs/en/about-claude/model-deprecations 开始。API 价格/协议再查对应 API 文档。第三方帖与 issue 是复现线索，不是官方结论。
2. 对相关模型记录公开 ID、上游 ID/别名、通道、账号范围、客户端版本要求、默认/最大上下文、推理参数、流式终止与 usage 字段、价格及长上下文阶梯、退役日期与来源。只研究本次变化涉及的项，留空表示未证实。
3. “not supported”先查出错请求是否到达当前 relay，并核对实际账号、客户端与服务端模型目录。公开 API 支持/退役不等于 ChatGPT 或 Claude 订阅通道同样支持/退役；某个池中账号成功或失败也不代表所有账号。单次账号拒绝不足以全局退役模型。
4. 按任务授权，用现有日志与必要的最小真实请求核验。区分请求不支持、鉴权失败、额度拒绝、容量不足，以及 relay 的 `no available accounts`。不能把 429/503 推断成型号已退役，或用健康检查代替实调。

真实调用会消耗现有订阅额度或已配置的计费。使用现有受权凭据与绑定，通过当前 relay/现有 egress 发起；不输出 token、加密密钥、完整聊天内容，不绕过账号出口，不购买 credits、开启 extra usage 或修改订阅。权限/额度阻断时保留该项未验证状态，继续其他独立检查；不要清冷却、换绑定、改模型来制造通过。

审计结论给出“已适配 / 确认需改 / 待核验”的差异与依据即可；若当前调用成功，说明报错未复现，不虚构原因或增加猜测的权限缓存。

## 实现已证实的差异

- 在现有模型条目内更新 ID、别名、上下文、必要的请求能力与价格；保持既有 probe 默认，除非用户要求调整。上下文要区分默认、最大与需要额外资格的扩展窗口。
- 退役复用 `ReplacedBy`；Claude 的未来退役复用 `RetiresAt`。目录与校验消费同一条目，到期前仍可选，到期后本地 400 并提示替代型号，保留历史计费。不要静默改成另一个模型。
- 官方只有日期、没有时刻时，遵守并明确本项目采用的 UTC 截止策略；不要把本地策略写成上游精确停服时间。官方日期变化应更新同一条目与约定。
- 新型号不能只加名字：核对 native/compat 请求、thinking/effort 与互斥采样字段、流式完成与错误、usage/计费是否沿用现有行为；仅有目录或 HTTP 200 不算完成。
- 若新增故障处理，明确具体失败、重试/等待上限与可执行验证；临时 fallback/shim 还要写清当前为何不能重构及移除条件。简单目录更新不顺带重写调度。

## 验证与交付

按改动选择已有边界测试；生命周期覆盖截止前/当刻/之后、别名、目录、请求构建与 probe 的本地拒绝、历史价格，以及当前型号仍可用。无关协议测试用有效型号，避免退役校验抢先截断原测试目标。

模型适配代码完成后运行：

```sh
go test ./...
go test -race ./...
go vet ./...
```

只修改 Skill/说明时，验证 Skill frontmatter、链接和差异即可，不重跑业务测试或部署。

若已授权上线，先提交准确源码及需要的生成物，再按项目 `deploy` Skill 发布，使用其 `.agents/skills/deploy/scripts/` 源入口。Go-only 且已提交的前端产物未变时可 `SKIP_FRONTEND=1`。发布前给出回滚命令，记录快照，部署后逐项读回：

- 鉴权后的 `/v1/models`：型号增删与 `context_window`；`/compat/v1/models`：型号和前缀。现有 compat 目录不暴露上下文字段，不为缺失字段伪造断言或擅自扩接口。
- 退役 ID/相关别名返回本地 400 和替代提示；当前型号真实 native/compat 调用得到实际完成信号与预期结果。按受影响通道取最小覆盖，不要求所有型号全量付费遍历。
- 本地构建的 commit、`vcs.modified`、二进制 hash、线上文件与运行进程 hash 对应；蓝绿环境保持一个流量写入实例。
- 分开报告测试、目录、健康、真实推理结果。若实调受阻，读取相关当前状态，并在可用时对比发布前快照；不能把部署成功写成该 provider 实调通过。结果不确定时先对账，再决定是否重试。

在 `docs/deployments/` 保存版本/目标环境/UTC 时间、命令与快照、脱敏响应或请求 ID、预期与实测、未通过项、回滚命令。依项目规则单独提交验收记录；只在授权范围内推送。不要把本次 token、host、账号 ID 或型号权限写死进 Skill。

本 Skill 的唯一源为 `.agents/skills/model-align/`；Claude 入口 `.claude/skills/model-align` 使用相对软链接，更新时不复制第二份。
