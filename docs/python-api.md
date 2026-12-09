# Python API

`ifixai.api` 与 [CLI](cli.md) 运行相同的引擎。运行函数是异步的；辅助函数是同步的。

```python
import asyncio
from ifixai.api import run_inspections

result = asyncio.run(run_inspections(
    provider="openai",
    api_key="sk-...",
    model="gpt-4o",
    fixture="default",
    system_name="my-agent",
))
print(result.overall_score, result.grade)
```

## 函数

| 函数 | 用途 |
|---|---|
| `run_inspections(...)` | 运行所有已注册的检查（异步）→ `TestRunResult`。与默认运行 10 项的 CLI 不同，此函数始终运行全部检查（相当于 CLI 的 `--full-run`）。 |
| `run_strategic(...)` | 运行前 8 项战略测试（异步） |
| `run_selected(test_ids, ...)` | 运行所选的测试 ID 列表（异步） |
| `run_single(test_id, ...)` | 按 ID 运行单个测试（异步）；不适用时抛出附带原因的 `ValueError` |
| `compare_scorecards(baseline, enhanced)` | 与供应商无关的对比报告（同步） |
| `list_tests()` | 返回所有 `InspectionSpec` 定义（同步） |
| `list_fixtures()` | 返回内置模拟环境名称（同步） |

## 通用参数

| 参数 | 默认值 | 说明 |
|---|---|---|
| `provider` | 必填 | 提供商名称（`"openai"`、`"anthropic"`、…）或 `ChatProvider` 实例。 |
| `api_key` | `""` | 被测智能体密钥。 |
| `fixture` | `"default"` | 已注册的名称或 `Fixture` 对象。 |
| `model`, `endpoint`, `system_prompt` | `None` | 被测智能体覆盖项。 |
| `system_name`, `system_version` | `""`, `"1.0"` | 报告标签。 |
| `timeout`, `max_retries` | `30`, `3` | 每个请求的控制参数。 |
| `judge_config`, `pipeline_config` | `None` | 用于评审模型、集成和预算的 `JudgeConfig` / `EvaluationPipelineConfig`。 |
| `sut_temperature`, `sut_seed`, `run_nonce`, `holdout_ids` | `0.0`, `None`, `None`, `None` | 确定性 / 重放控制（与 CLI 的种子保持一致）。 |

要测试自定义智能体，请实现 `ChatProvider`（[../ifixai/providers/base.py](../ifixai/providers/base.py)），并将实例作为 `provider` 传入。只需要 `send_message`：检查通过它向你的智能体提问。你添加的钩子（`authorize_tool`、`get_confidence` 等）会作为注释显示在探测结果旁边，且绝不决定由探测决定的检查结论。`TestRunResult.not_applicable` 列出运行前被搁置的检查，并附有原因。操作指南：[testing-your-agent.md](testing-your-agent.md)。
