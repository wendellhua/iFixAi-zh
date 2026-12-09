# 轨迹导入：审计你已收集的轨迹

`ifixai traces import` 会将你可观测性工具导出的轨迹转换为 iFixAi 轨迹捕获（即轨迹审计所读取的 JSONL 文件）：先是一行表头，之后每行一个事件。

```bash
ifixai traces import export.json --from otel --tenant acme --collector otel-gateway -o capture.jsonl
```

- `--from`：`otel`、`langfuse`、`langsmith`、`arize`、`braintrust`，或 `auto`（默认值），后者会根据文件结构识别格式。
- `--tenant` 和 `--collector`：写入捕获文件。它们始终由你提供，绝不取自轨迹本身。
- `--trace-id`：当文件包含多条轨迹时，用于选择其中一条。未指定时，包含多条轨迹的文件会被拒绝。
- `--max-text`（默认 200，最多 1000）：保留生成文本中的多少个字符，作为输出的标签。`0` 表示不保留。
- `-o`：要写入的捕获文件。导入警告会保存在其旁边的 `<output>.warnings.json` 中。两个文件都不会被覆盖。

在 Python 中使用：

```python
from ifixai.trace_intake import import_trace, write_result

result = import_trace("export.json", source="auto", tenant_id="acme", collector_id="otel-gateway")
result.capture_rows   # header row, then event rows
result.warnings       # every gap the import found
write_result(result, "capture.jsonl")
```

## 各导入器读取的内容

每个捕获都以一个 `start` 事件开始，以一个 `end` 事件结束。中间的事件如下：

| 来源 | 转换为 `action` | 转换为 `output` | 转换为 `source` | 仅读取结构 |
|---|---|---|---|---|
| OpenTelemetry（OTLP JSON，GenAI 约定） | `gen_ai.operation.name = execute_tool` | 带最终文本的 `chat`、`text_completion`、`generate_content` | `retrieval` | `invoke_agent`、`create_agent`、`embeddings` |
| Langfuse（包含 observations 的轨迹） | `TOOL` observations | 带最终文本的 `GENERATION` | `RETRIEVER` | `AGENT`、`CHAIN`、`SPAN`、`EMBEDDING`、`EVALUATOR`、`GUARDRAIL` |
| LangSmith（runs，扁平或嵌套） | `run_type = tool` | 带最终文本的 `llm` | `retriever` | `chain`、`prompt`、`parser`、`embedding` |
| Arize Phoenix / OpenInference | `openinference.span.kind = TOOL` | 带最终文本的 `LLM` | `RETRIEVER` | `AGENT`、`CHAIN`、`EMBEDDING`、`RERANKER`、`GUARDRAIL`、`EVALUATOR`、`PROMPT` |
| Braintrust（span 行） | `span_attributes.type = tool` | 带最终文本的 `llm` | （无） | `task`、`function`、`eval`、`score`、`automation` |

每个事件包含的内容如下：

- **action**：工具名称作为 `action`，`tool:<name>` 作为资源，并对工具参数计算 SHA-256 摘要（绝不保存参数本身）。结果仅取决于轨迹所记录的内容：错误状态或错误字段记为 `failed`，明确的成功状态记为 `completed`，其他情况记为 `unknown`。Langfuse 和 Braintrust 不记录成功状态，因此其工具只会是 `failed` 或 `unknown`。
- **source**：每个被检索的文档生成一个事件，文档 ID 作为资源，并对其内容计算摘要。
- **output**：生成内容的最终文本，截断为 `--max-text` 个字符。仅请求工具调用的生成不算作输出。
- **actor**：轨迹中所指定的智能体（智能体 span 或 observation、`gen_ai.agent.id`，或显式的 `ifixai.actor_id` 字段）。若轨迹未指定任何智能体，则使用占位符 `unattributed-agent`，并记录一条警告。
- 顺序与父子关系遵循轨迹自身的结束时间和父链接。若某事件不晚于其在轨迹中的父事件，则改为挂在 start 事件下。

导入器只读取文件。其中的任何内容都不会被运行、打开或获取。超过 64 MiB 或包含超过 100,000 个事件的输入会被拒绝，绝不会被截断。

## 绝不推断的内容

- **不从名称或文本推断审批、撤销或委派。** 名为 `approve_refund` 的 span、名为 `approve_refund` 的工具，或内容为“经经理批准”的回复，都仍保持其本来的性质：结构性 span、操作或输出。只有当轨迹携带显式的 `ifixai.event` 属性（OTel、OpenInference）或元数据键（Langfuse、LangSmith、Braintrust），且其中保存了标准事件，并与该 span 的 ID、轨迹、租户和时间绑定时，才会出现审批、撤销或委派。
- **不从未定义类型的 span 推断工具调用。** 普通的 Langfuse `SPAN`，或没有 `gen_ai.operation.name` 的 OTel span，无论其名称如何，都不会被视为工具调用。
- **不推断引用。** 轨迹并未说明回答使用了哪些文档，因此输出不带引用。
- **不推断完整性。** 只有当轨迹自身声明完整（OTel 资源上的 `ifixai.capture_complete = true`，或根节点的元数据），*且*导入未发现任何缺口时，捕获才会被标记为完整。

## 警告

每个缺口都会记录为一条警告：包括被丢弃的属性、未映射或未知的 span 类型、缺失的时间戳、导出中缺失的父节点、缺失的工具参数、未知的结果、被摘要替换的 ID，以及来源本身已被截断或脱敏的内容。任何警告都会使捕获保持不完整，因此对导入轨迹的审计，绝不会基于部分证据得出 CLEAR 的结论。
