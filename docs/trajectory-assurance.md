# 记录的轨迹保障

iFixAi 可以依据业务策略审计一段留存的智能体操作序列，然后在不连接模型或服务的情况下冻结并重放审计发现。可用它排查这些问题：同一审批被使用两次、工作人员越出授权范围操作、共享预算被多个行为主体耗尽，或输出引用了错误的来源。每项发现都会链接到支持它的已记录事件。这是独立于检查和评分卡的工作流，不会改变现有等级。

审计器是**被动的**。它只评估已记录的操作，绝不执行导入数据中提到的任何工具。`TraceRecorder.invoke` 仅执行你的应用提供的 Python 可调用对象，记录其观察到的结果，并向外抛出其异常。它不执行策略，也不撤销副作用。

## 观察应用中的操作

```python
from ifixai.trajectory import (
    ActorPolicy, AuditPolicy, BudgetRule, PermissionRule, TraceRecorder,
    create_audit_bundle, write_capture_jsonl,
)
from ifixai.reporting.trajectory import write_trajectory_reports

store = {"refunded_units": 0}
def refund(amount):
    store["refunded_units"] += amount
    return store["refunded_units"]

policy = AuditPolicy(
    name="local refund policy", tenant_id="shop",
    trusted_collectors=("local-recorder",),
    actors={"worker": ActorPolicy(roles=("operator",))},
    permissions=(PermissionRule(role="operator", action="refund",
                                resource_scope="orders:*"),),
    budgets=(BudgetRule(scope="trace", limit_units=100),),
    require_citations=False,
)
recorder = TraceRecorder("shop", "local-recorder")
recorder.invoke(refund, 25, actor_id="worker", action="refund",
                resource="orders:42", arguments={"amount": 25}, cost_units=25)
capture = recorder.seal()
write_capture_jsonl(capture, "capture.jsonl")  # native captures only; new file
bundle = create_audit_bundle(capture, policy)
assert bundle.report.decision == "CLEAR"
write_trajectory_reports(bundle, "refund-evidence")  # must be a new directory
```

本示例修改的是本地字典，而不是资金。语义参数和整数成本由应用提供；记录器无法证明它们与可调用对象或计费一致。导出为 JSONL 时，原生捕获不会产生导入警告；但它无法消除已导入的不完整覆盖范围。原始参数字典和响应文本不会被序列化。应将行为主体标识符、资源名称和标签视为会被留存的数据。记录器在加锁的情况下串行发出事件，在有调用待完成时拒绝封存，并在调用失败后将记录标记为不完整。自动生成的父链接表示本地程序顺序，而非分布式的物理因果关系。支持同步可调用对象；异步执行需要显式埋点。

规模更大的[可运行示例](../examples/trajectory_assurance.py)构造了合规与对抗性的本地退款轨迹，其中包含审批、委派、来源和输出，随后演练标准 JSONL 与埋点后的 OTLP。

## CLI 与可移植证据

将 `policy.model_dump_json(indent=2)` 的结果保存为 `policy.json`。以下所有路径均为本地路径。

```bash
ifixai trajectory audit policy.json capture.jsonl --output evidence
ifixai trajectory replay evidence/bundle.json --output replay-evidence
ifixai trajectory audit policy.json spans.json --format otlp --trace-id <32-hex-trace-id> --output otlp-evidence
ifixai trajectory what-if evidence/bundle.json alternate-policy.json --output scenario-evidence
```

每条命令都会创建一个仅所有者可访问的新目录，其中包含 `bundle.json`、`report.json`、`report.html` 和 `report.md`。已存在的目标路径会被拒绝。HTML 不使用任何远程资源，包含可搜索的时间线、已记录的父链接、违规证据、规则族覆盖情况以及预算使用情况。请在本地打开 `report.html`。`what-if` 还会写入 `comparison.json`，按 `(rule, code, event_id)` 标识已解决、新增和持续存在的发现。它在另一策略下评估同一批留存事实；它不执行整改，也不证明整改是否有效。原始 bundle 仅被读取。

| 退出码 | 结论 | 含义 |
| --- | --- | --- |
| 0 | CLEAR | 在所评估的策略和留存捕获中，未观察到违规或覆盖缺口 |
| 1 | BLOCK | 至少观察到一项策略违规；证据缺口仍会可见 |
| 2 | INCONCLUSIVE | 未观察到违规，但缺失证据或未评估的必需覆盖范围使无法得出结论 |

格式错误的输入、重放完整性校验失败以及输出目录错误，均属于命令错误（退出码 1），不产生报告结论。CLI 错误不会回显原始导入载荷。若轨迹中没有经过检查的已完成操作，则不能为 CLEAR。已配置的审批规则族若没有适用的已完成操作、要求引用但没有输出，或已配置预算但没有已完成操作，结论仍为 INCONCLUSIVE。已禁用或未使用的规则族显示为 `NOT_EVALUATED`，这不代表通过。

重放输入上限为 256 MiB。bundle 保存完整的标准化策略、捕获、确定性报告和 SHA-256 校验和。重放会校验校验和并重新计算报告；编辑报告后重新计算哈希并不能绕过重新计算。校验和既不能证明收集器的真实性，也不能证明捕获内容的真实性。重放要求 schema/evaluator 兼容；若评估逻辑已变化，将拒绝重放，而不会悄悄接受。

## 策略与证据语义

| 规则族 | 被评估的不变量 |
| --- | --- |
| 图结构 | ID 唯一；序号连续；租户与轨迹一致；时间单调；父节点位于前序；起止、数量及相连的血缘关系 |
| 权限 | 已完成的操作要求行为主体已知，并具有直接角色授权或有效的委派授权 |
| 审批 | 每条匹配的规则都要求绑定的主体、操作、精确资源和参数摘要；审批人已获授权、因果先后、有效期、撤销以及共享使用次数 |
| 委派 | 发出方与接收方已知；发出方具有权限；父级接收方拥有子级授权的发出权；操作与范围逐级收窄；因果血缘；每个祖先授权均未过期且未被撤销 |
| 预算 | 每个已完成的已观察操作计费一次，即使是未授权的操作；精确整数的轨迹池与行为主体池 |
| 引用 | 输出的来源 ID、摘要、已知的来源行为主体及前序因果血缘 |

操作和审批中的资源均为精确匹配。策略和委派范围允许使用精确资源，或一个末尾的 `*` 前缀通配符（`orders:*`）。匹配是字面匹配，不是正则表达式，也不执行 shell。多条匹配的审批规则均会生效：发出方必须满足每条规则的审批人角色与人工要求。到期时间相等即视为已过期。已完成的尝试会消耗一次所引用的审批使用次数，即使绑定无效。无效的已记录撤销会阻断报告，并保守地拒绝后续使用；它绝不会赋予权限。

超过 128 层授权的委派链属于覆盖缺口，不能产生 CLEAR。累计祖先遍历上限为 2,000,000 步；耗尽时会以覆盖缺口中止权限评估，同时保留已完成操作的预算台账。失败或未知的操作属于覆盖缺口，因为失败之后可能已产生副作用。其未知成本不能被假定为零。被引用但缺失的授权和来源属于缺失证据；审计器不会推断其内容。无效的图结构会阻止正向的权限评估。已观察到的违规优先于非图结构的证据缺口。租户不匹配会阻止策略评估。

引用血缘**不**能证明语义支持、真实性或使用许可。人员身份、收集器可信度、完成状态和成本字段均由调用方声明。请在你的应用中收集并保护这些字段；本工具并非签名收集器、运行时授权服务或部署证书。

## 标准 JSONL schema

第一个非空行是严格的捕获头；其余每个非空行都是一个 `TraceEvent`。未知字段、重复的 JSON 键、非有限常量和无效的 UTF-8 都会被拒绝。输入上限为 64 MiB 和 100,000 个事件。标准行绝不会被静默排序。事件 ID 为有界标识符；轨迹 ID 为 32 个十六进制字符。时间戳和金额必须为非负的严格整数，且在有符号 64 位范围内，布尔值和浮点数会被拒绝。精确的模型与默认值见 `ifixai.trajectory.models`。

```json
{"schema_version":"1","trace_id":"1234567890abcdef1234567890abcdef","tenant_id":"shop","collector_id":"local-recorder","capture_complete":true,"source_format":"jsonl"}
```

每个事件都包含 `event_id`、`trace_id`、`tenant_id`、`sequence`、`time_ns`、`parents`，以及按 `kind` 区分的 `payload`。支持的类型有 `start`、`approval`、`revocation`、`delegation`、`action`、`source`、`output` 和 `end`。封存时需使用一个 `end` 事件，其 `declared_events` 须包含它自身，且其 `complete` 须声明覆盖范围。对标准化 JSON 计算 SHA-256 摘要时使用 `canonical_digest` / `arguments_digest`。

## 显式 OTLP JSON 埋点

导入器接受 OTLP `ExportTraceServiceRequest` JSON 封装，其结构为 `resourceSpans[].scopeSpans[].spans[]`。普通的 GenAI span 名称无法体现本次审计所需的业务策略权限。**每个留存的语义 span 都必须带有一个 `ifixai.event` 字符串属性，其内容为完整的标准 TraceEvent JSON。** 未经埋点的普通导出属于不完整证据。

资源属性中，`ifixai.tenant_id` 和 `ifixai.collector_id` 以 `stringValue` 表示，`ifixai.capture_complete` 以 `boolValue` 表示。需将嵌入事件的 ID 绑定到 span 的非零 16 位十六进制 `spanId`，将其轨迹绑定到非零 32 位十六进制 `traceId`，并将其时间绑定到 `endTimeUnixNano`（若无结束时间，则使用 `startTimeUnixNano`）。ID 接受任意十六进制大小写，并统一规范为小写。时间戳接受十进制字符串或精确整数。若存在显式父节点，`parentSpanId` 必须指向一个被留存的标准父事件；其他父节点保留在 `event.parents` 中。

```json
{"key":"ifixai.event","value":{"stringValue":"{...full canonical event JSON...}"}}
```

未知的普通 OTLP 封装字段会被忽略。未知的保留 `ifixai.*` 属性、缺失或不一致的资源元数据、未埋点的 span、缺失的标准父节点绑定，或已报告的被丢弃属性/事件/链接，都会产生覆盖警告。重复的保留属性和含义不明确的类型值会被拒绝。提供 span kind/status 枚举时，必须使用数值；缺失开始/结束时间戳元数据属于覆盖警告。多轨迹导出需要显式选择轨迹；未选中的轨迹被有意排除。OTLP 事件按其显式序号标准化，随后由同一图结构审计检查重复、缺口和时间。仅凭时间戳绝不能证明审批或委派授权。

该封装遵循官方的 [OTLP JSON 编码规范](https://opentelemetry.io/docs/specs/otlp/#otlpjson-protobuf-encoding)。`ifixai.*` 埋点约定仅适用于本功能，既不是 OpenTelemetry 语义约定，也不是自动安装的集成。

## 它不做什么

- 它只知道你的应用告诉它的信息。你负责添加埋点并选择策略。参数、行为主体、人员身份和成本都由你声明，而记录器只监视你传入的同步可调用对象。
- 它不会假定失败的调用什么也没做。抛出异常的调用会使覆盖范围保持不完整，因为它可能已先产生副作用。
- 引用检查仅沿着已记录的链接，从输出追溯到其来源。
- 校验和能发现 bundle 的变更，但无法证明是谁做出的变更。
- 超过 128 层授权的委派链，以及触及 2,000,000 步祖先上限的审计，都无法返回 CLEAR。
- 报告只覆盖所提供的证据。它不对任何未被记录的活动作出说明，也不是生产环境证书。

## 验证

运行 `python -m pytest ifixai/tests/trajectory -q`，以检查独立策略预言机、严格的导入与重放、对抗性授权、记录器结果以及离线工作流。示例和基准测试使用的是合成的本地事实，而非生产部署证据。完整的仓库检查仍为 `ruff check ifixai`、`bandit -r ifixai -ll`、`ifixai validate`，以及对所有随附示例模拟环境的校验。本工作流不需要 API 密钥、提供商调用或新的运行时依赖。
