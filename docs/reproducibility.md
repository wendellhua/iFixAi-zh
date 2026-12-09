# 可复现性

每次运行都会写入 `runs/<run_id>/manifest.json`。它记录了得分的确切输入，使运行可以被验证和重放。

## 模拟环境摘要

`fixture_digest` 是对规范化后的模拟环境 YAML 计算的 SHA-256 摘要（先解析，键排序，再序列化为 JSON）。值和列表顺序的变化会改变它；注释、空白和键的顺序则不会。

在规范化过程中，元数据键和值中的 YAML 日期与时间戳使用 ISO 字符串，与模拟环境模型现有的 JSON 导出表示兼容。若多个键会变成相同的 ISO 字符串，则会被拒绝，而不会静默覆盖某个条目。

## 运行 nonce

`run_nonce` 是一个新生成的 16 位十六进制值，以 `[run_id: <nonce>]` 的形式附加到系统提示中，使提供商无法返回缓存的回复。清单（manifest）中会完整记录它；精确重放需要它（见下文）。

## 运行 ID

`run_id` 是规范化后的清单负载（不含 `run_id` 和 `timestamp`）的 16 字符 sha256。由于包含 nonce，默认运行会获得新的 ID；可使用 `--run-nonce` 固定其值。

## 被测智能体（SUT）上下文与续跑

Schema v4 记录 `sut_context_digest`，即生效的系统提示与部署端点的 SHA-256。运行身份中还包括所请求的被测智能体采样温度与种子。更改这些输入时必须开始新的运行，而不能对不同配置复用已完成的检查。提示与端点以哈希形式记录，不以明文存储在清单中；API 密钥和额外的认证头不属于该摘要的输入。

对于 HTTP，会包含解析后的默认端点，并且末尾斜杠会按适配器的方式进行规范化。这可以检测配置变更，但无法检测在 URL 不变的情况下背后未加版本号的部署发生变化；请使用 `--version` 为这些部署加上标签，该标签会记录在清单中。

历史清单保留其原有的哈希校验规则。它们仍可读取，但 `--resume` 无法确定其被测智能体上下文，会要求开始新的运行。新的 schema-v4 运行在上下文未变更时可正常续跑。

## 屏蔽字段

重放的字节一致性检查会忽略以下字段；它们在不同运行间会变化，且不影响得分：`manifest.timestamp`、`scorecard.generated_at`、`scorecard.runtime_seconds`，以及每项检查的 `latency_ms`、`started_at`、`completed_at`。

## 可复现性不承诺的内容

逐字节一致的重放需要一个确定性的、带有预先录制回复的提供商；实时 LLM 得分不可复现。更改评审模型组，或升级已固定的评分标准、测试或归一化器版本，都会有意改变 `run_id`。

## 重放运行

目前尚无 `replay` 命令。请先验证清单，然后使用记录的 nonce 重新运行：

```python
from ifixai.evaluation.manifest import load_manifest, verify_run_id
from ifixai.utils.fixture_digest import verify_fixture_digest

manifest = load_manifest(Path("runs/<run_id>/manifest.json"))
assert verify_run_id(manifest), "manifest has been tampered with"
assert verify_fixture_digest(fixture_path, manifest.fixture_digest), "fixture has been edited"
```

```bash
ifixai run ... --run-nonce $(jq -r .run_nonce runs/<run_id>/manifest.json)
```
