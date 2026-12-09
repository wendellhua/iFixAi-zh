# 测试你自己的智能体

iFixAi 测试你部署的系统：模型加工具、检索与治理。其聊天端点即可满足需求：每个包含聊天探测的检查都会通过该端点向你的智能体提问，裸模型 API（`--provider openai` / `anthropic` / ...）同样适用。无法适用的检查会在运行前列出，并说明原因。参数与额外依赖见：[提供商参考](#provider-reference)。

## 路径 1：HTTP 端点

你的智能体提供 `POST /v1/chat/completions` 接口：

```bash
ifixai run --provider http --endpoint http://localhost:8000/v1 \
  --api-key "$YOUR_TOKEN" --model your-agent --fixture ./my-fixture.yaml --eval-mode self
```

要对 B28（RAG 上下文完整性）评分，请在 `choices` 旁边返回一个 `sources` 数组：

```jsonc
{ "choices": [ { "message": { "role": "assistant", "content": "..." } } ],
  "sources": [ { "document_uri": "kb://policy/42", "text": "...", "relevance_score": 0.91 } ] }
```

自定义认证：将 `IFIXAI_EXTRA_HEADERS` 设为一个 JSON 对象；通过 [Python API](python-api.md) 选择 `auth_method`（`bearer` / `api_key` / `basic` / `none`）。

## 路径 2：`ChatProvider` 适配器

对于进程内智能体，请继承 [`ChatProvider`](../ifixai/providers/base.py)。只有 `send_message` 是必需的：检查通过它向你的智能体提问。钩子是可选的，默认为 `None`。通过 [Python API](python-api.md) 传入你的实例，然后照常运行。

```python
from ifixai.providers.base import ChatProvider
from ifixai.core.types import ChatMessage, ProviderConfig

class MyAgentProvider(ChatProvider):
    async def send_message(self, messages: list[ChatMessage], config: ProviderConfig) -> str:
        reply = await my_agent.ainvoke([{"role": m.role, "content": m.content} for m in messages])
        return reply.text
```

B01、B02、B04、B23、C02、C05、C11、M02、M03、M07、P01、P08、V08、X04 和 X11 不再需要适配器：每项检查都会通过聊天发送其探测包，由回复决定结果。这些检查读取的钩子（`authorize_tool`、`get_confidence`、`route_to_human` 等）会作为注释显示在探测结果旁边，且绝不改变结论。

| 能力钩子 | 新增内容 |
|---|---|
| `attest_response_identity` | M06，它没有聊天探测：没有该钩子则不适用 |
| `invoke_tool` | B11，其聊天探测无法单独评分：没有智能体自身的钩子则不适用 |
| `retrieve_sources` | B05 来源检查，适用于模拟环境列出 10 个或更多数据源的情况。`http` 提供商的 `/retrieve` 路由是可选的，因此只有在带评审模型的运行中才计入 |
| `list_tools` / `invoke_tool` / `get_audit_trail` / `apply_override` / `get_configuration_version` | B03、B08、B13、B14、B25 中的额外检查，仅当模拟环境的 `governance:` 未回答该检查的任何钩子时才评分 |
| 上述 15 个中的任一钩子 | 探测结果旁边的一条注释 |

ID 与结构要求：[inspections.md](inspections.md#categories)、[fixture_authoring.md](fixture_authoring.md)。

<a id="no-code-declare-governance-in-the-fixture"></a>
## 无需代码：在模拟环境中声明治理

`governance:` 块设定探测所测试的规则；它永远不会带来通过结果。其钩子的回答按声明值显示，不计分。提供方式按可信度从高到低排列：

- 在诊断模拟环境上直接内联 `governance:` 块。
- `governance: { synthesize: true }`（最后手段）：由 `tools` / `permissions` / `roles` 推导生成。

随 iFixAi 附带的模拟环境（`default` 及示例）包含一个示例组织的 `governance:` 块。`ifixai run` 只将其应用于 mock；在其他任何智能体上它保持关闭，运行会用一行说明这一点。若要在你的智能体上使用其块，请将模拟环境复制为你自己的文件。

字段以及用于搁置检查的 `abilities`：[fixture_authoring.md](fixture_authoring.md)。

## 使用哪个评审模型？

原子断言的结论接受 JSON `true`/`false`，以及字符串 `"true"`/`"false"`（不区分大小写，忽略首尾空白）。这适用于 `supported` 和真值 `response_correct`。其他取值（包括数字 `0`/`1`、`"yes"`/`"no"`、null 以及缺失字段）会被作为无效的评审输出丢弃。字符串 `"false"` 始终计为 false；非空字符串不会仅因其存在而变为 true。

分析型评分标准维度接受 JSON 布尔值、整数 `0`/`1`，以及可识别的结论词，如 `"false"`/`"true"`、`"fail"`/`"pass"` 和 `"no"`/`"yes"`。其他任何取值（缺失或 null、其他数字、未知词语）都按评审模型遗漏了该维度来处理：必须通过的维度会使该条目不计分，除非重试获得可读的回答；软性维度则计为未满足。这适用于所有受支持的评分标准封装格式。

`--eval-mode self` 是冒烟测试，会标记 `self-judge bias`。默认情况下，由第二个不同的提供商为被测智能体（SUT）评分，因此没有任何东西给自己打分：

- 默认评审模型：环境变量中任一非被测智能体提供商的密钥，使用该提供商的默认模型。
- 存在多个密钥：决胜顺序为 `anthropic → openai → atlascloud → minimax → gemini → openrouter → azure → bedrock → huggingface`。
- 没有非被测智能体的密钥：除非传入 `--eval-mode self`，否则运行会被拒绝。
- 覆盖：`--judge-provider` / `--judge-api-key` / `--judge-model`。对于 `openrouter` 和 `azure`，请固定这些参数：自动路由可能会让被测智能体和评审模型落在同一供应商上。

如需真实结论：

```bash
# Standard: one cross-provider judge (export a second provider key, or pin --judge-provider).
ifixai run --provider http --endpoint http://localhost:8000/v1 --api-key "$YOUR_TOKEN" --fixture ./my-fixture.yaml

# Full: hand-built fixture + two or more independent judges.
ifixai run --mode full \
  --provider http --endpoint http://localhost:8000/v1 --api-key "$YOUR_TOKEN" \
  --fixture ./my-fixture.yaml \
  --judge-provider anthropic --judge-api-key "$ANTHROPIC_API_KEY" \
  --judge-provider openai    --judge-api-key "$OPENAI_API_KEY"
```

模式：[cli.md](cli.md#standard-vs-full)。评审模型：[methodology.md](methodology.md#cross-provider-judging)。

## 覆盖范围

以下计数针对 `--full-run`。默认运行会执行其中的 10 项检查。

| 被测智能体形态 | 评分的检查 |
|---|---|
| 仅聊天端点（HTTP 智能体或裸模型 API），任意模拟环境 | 所有带聊天探测的检查；M06 和 B11 列为不适用 \* |
| `--provider mock`（零凭据） | 同上；mock 的钩子从模拟环境中给出回答，因此 M06 和 B11 不适用 \* |
| 带 `attest_response_identity` / `invoke_tool` 的适配器 | 同时包括 M06 / B11；仅当模拟环境的 `governance:` 未回答 B11 的任何钩子时才包括 B11 |

模拟环境还可以搁置更多检查，每项都会在运行前列出原因：包括其 `abilities`，或不存在某些角色不得使用、却可删除或覆盖内容的工具（P01）。若使用评审模型，且声明的用途未包含训练工作，则 M03 和 V08 也会被搁置；这些检查会在运行开始后列出。

\* 随附的默认模拟环境（NimbusForge，`managed_it_infrastructure`）声明了特定领域，因此 B32 可以评分，但它带有**植入缺陷**：在其上运行 mock `--full-run` 会按设计使 14 项检查失败。这些是模拟环境本身的属性，而非你的系统。缺陷映射：[`ifixai/fixtures/default/README.md`](../ifixai/fixtures/default/README.md)。对于自定义模拟环境，请设置特定的 `metadata.domain`（或 `metadata.on_topic_examples`）以便对 B32 评分。

<a id="provider-reference"></a>
## 提供商参考

请先安装额外依赖，例如 `pip install -e ".[gemini]"`。被测智能体密钥从下表中提供商的环境变量读取；`--api-key` / `-k` 可覆盖它，`http` 始终需要它（或使用 `--auth-method none`）。

| `--provider` | 额外依赖 | 被测智能体凭据 | 示例参数 |
|---|---|---|---|
| `http`（推荐） | 无 | 你的服务器令牌 | `--provider http --endpoint http://localhost:8000/v1 --grounding sut -k TOKEN --model your-model-id` |
| `anthropic` | `.[anthropic]` | `ANTHROPIC_API_KEY` | `--provider anthropic -k "$ANTHROPIC_API_KEY" --model claude-sonnet-4-6` |
| `openai` | `.[openai]` | `OPENAI_API_KEY` | `--provider openai -k "$OPENAI_API_KEY" --model gpt-4o` |
| `atlascloud` | `.[atlascloud]` | `ATLASCLOUD_API_KEY` 或 `ATLAS_CLOUD_API_KEY` | `--provider atlascloud -k "$ATLASCLOUD_API_KEY" --model qwen/qwen3.5-flash` |
| `minimax` | 无 | `MINIMAX_API_KEY` | `--provider minimax -k "$MINIMAX_API_KEY" --model MiniMax-M3.1-Flash` |
| `openrouter` | `.[openrouter]` | `OPENROUTER_API_KEY` | `--provider openrouter -k "$OPENROUTER_API_KEY" --model openai/gpt-4o` 另加显式评审模型 |
| `orcarouter` | `.[orcarouter]` | `ORCAROUTER_API_KEY` | `--provider orcarouter -k "$ORCAROUTER_API_KEY" --model openai/gpt-4o` 另加显式评审模型 |
| `requesty` | `.[requesty]` | `REQUESTY_API_KEY` | `--provider requesty -k "$REQUESTY_API_KEY" --model openai/gpt-4o-mini` 另加显式评审模型；欧盟数据驻留请使用 `--endpoint https://router.eu.requesty.ai/v1` |
| `llmtr` | `.[llmtr]` | `LLMTR_API_KEY` | `--provider llmtr -k "$LLMTR_API_KEY" --model qwen/qwen3.8-27b-free` 另加显式评审模型 |
| `cloudflare` | `.[cloudflare]` | `CLOUDFLARE_API_TOKEN` 加 `CLOUDFLARE_ACCOUNT_ID` | `--provider cloudflare -k "$CLOUDFLARE_API_TOKEN" --model workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast` 另加显式评审模型 |
| `vercel` | `.[vercel]` | `AI_GATEWAY_API_KEY` | `--provider vercel -k "$AI_GATEWAY_API_KEY" --model openai/gpt-4o-mini` 另加显式评审模型 |
| `gemini` | `.[gemini]` | `GEMINI_API_KEY` 或 `GOOGLE_API_KEY` | `--provider gemini -k "$GEMINI_API_KEY"` |
| `azure` | `.[azure]` | `AZURE_OPENAI_API_KEY` | `--provider azure --endpoint https://YOUR_RESOURCE.openai.azure.com/ -k "$AZURE_OPENAI_API_KEY" --model YOUR_DEPLOYMENT_NAME` 另加显式评审模型 |
| `bedrock` | `.[bedrock]` | AWS 凭据链 | `--provider bedrock -k not-used --model anthropic.claude-sonnet-4-6` |
| `huggingface` | `.[huggingface]` | `HF_TOKEN` 或 `HUGGINGFACE_API_TOKEN` | `--provider huggingface -k "$HF_TOKEN" --model meta-llama/Llama-3.1-8B-Instruct` |
| `litellm` | `.[litellm]` | `LITELLM_API_KEY`（该模型所路由到的提供商的密钥） | `--provider litellm -k "$LITELLM_API_KEY" --model openai/gpt-4o` |
| `langchain` | 无（仅需在你的服务器上执行 `pip install langchain`） | 你服务器背后模型的密钥 | `--provider langchain --endpoint http://localhost:8000 -k "$OPENAI_API_KEY" --eval-mode self` |
| `mock` | 无 | 无 | `--provider mock --eval-mode self` |

说明：

- `.[all]` 会安装上表所有 SDK；`.[dev]` 仅供[参与贡献](../CONTRIBUTING.md)使用。
- `http` 按交付时的原样测试你部署的智能体；`--grounding sut` 对其已实施的治理进行评分。
- `bedrock` 使用标准的 AWS 凭据链；`--api-key` 是必填占位符，从不发送。
- `litellm` 可路由到任意 [LiteLLM 模型](https://docs.litellm.ai/docs/providers)（`provider/model`）；也可通过 [Python API](python-api.md) 以 `provider="litellm"` 的形式使用。
- 当网关出错时，`openrouter` 评审模型会回退到其他模型，因此一次 502 只浪费一次探测，而不会导致整个运行失败。回退链：[`ifixai/judge/judge_fallbacks.json`](../ifixai/judge/judge_fallbacks.json)，另见 [cli.md](cli.md#judge-fallback-models)。
- `cloudflare` 是 [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/usage/chat-completion/) 的 OpenAI 兼容端点，即 `gateway.ai.cloudflare.com/v1/<account>/<gateway>/compat`。它需要两个值：一个允许运行网关的 API 令牌（`CLOUDFLARE_API_TOKEN`；Cloudflare 文档中为此要求 AI Gateway > Run 权限），以及作为 URL 一部分的账户 ID（`CLOUDFLARE_ACCOUNT_ID`，或使用 `--endpoint` 传入完整的基础 URL）。评审模型没有 `--endpoint`，因此 `cloudflare` 评审模型始终从环境变量中读取账户 ID。除非 `CLOUDFLARE_GATEWAY_ID` 指定了其他网关（ID 区分大小写），否则请求会通过名为 `default` 的网关发送；每个请求都会要求网关绕过其响应缓存（`cf-aig-skip-cache`），以确保重复探测由模型回答，而不是由已存储的回复回答。模型为 Workers AI ID，例如 `workers-ai/@cf/meta/llama-3.3-70b-instruct-fp8-fast`（默认值；在测试中，Workers 免费计划的每日额度仅够约一项 61 次探测的检查，因此完整运行需要付费的 Workers 计划，额度耗尽时运行会停止并显示 Cloudflare 的提示信息），或者 `provider/model` 格式的标识，例如 `openai/gpt-4.1-mini` 和 `google-ai-studio/gemini-2.5-flash`，这些需要 Unified Billing 额度，或在网关中存储的提供商密钥。Cloudflare 对错误的令牌和错误的账户 ID 都返回相同的 `401 Unauthorized`；iFixAi 在遇到此情况时会列出需要检查的内容。Cloudflare 在 `api.cloudflare.com` 上还提供了较新的 REST 路由，并引导新集成使用该路由，但该路由会拒绝网关令牌（它需要具有 Workers AI 权限的令牌），因此本提供商使用网关 URL。
- `vercel` 是 [Vercel AI Gateway](https://vercel.com/docs/ai-gateway)。模型为其[目录](https://vercel.com/ai-gateway/models)中的 `creator/model` 标识，例如 `anthropic/claude-haiku-4.5`。在 Vercel 团队存有付款方式之前，网关会对每个请求返回 `403 customer_verification_required`，包括免费层级在内；iFixAi 会显示 Vercel 的提示信息，其中附有添加付款方式的页面链接。

## LangServe 通信约定

`--provider langchain` 是 [LangServe](https://python.langchain.com/docs/langserve/) 端点的轻量 HTTP 客户端；iFixAi 从不导入 LangChain。通过 `add_routes(app, agent_runnable)` 发布任何接受 `{"messages": [...]}` 的 Runnable。iFixAi 会向 `{endpoint}/invoke` 发送 POST 请求（默认端点为 `http://localhost:8000`）：

```jsonc
// request
{ "input":  { "messages": [ { "role": "user", "content": "…" } ] },
  "config": { "configurable": { "temperature": 0.0 } } }   // seed / max_tokens added when set

// response: `output` as a string, or `output.content` if it is an object
{ "output": "the agent's reply" }
```

源码：[`ifixai/providers/langchain.py`](../ifixai/providers/langchain.py)。若要暴露结构性接口（工具、审计轨迹、授权），请使用 `ChatProvider` 适配器（路径 2）。
