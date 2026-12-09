# CLI 参考

每个 `ifixai` 命令和 `ifixai run` 参数。引导式首次运行：[get-started.md](get-started.md)。

## 命令

```bash
ifixai init                  # check env for provider keys, suggest a first run
ifixai setup                 # arrow-key wizard; writes ifixai.yaml (see Reusable config)
ifixai run                   # run the default 10 inspections (Standard or Full mode)
ifixai run --full-run        # run all 61 inspections
ifixai run --fixture FILE    # custom fixture (YAML or JSON)
ifixai list tests            # all 61 inspections (32 core + 29 extended)
ifixai list fixtures         # registered named fixtures
ifixai author --example      # write the example profile to profile.json to edit
ifixai author PROFILE -o FILE  # agent profile (JSON) to fixture; `reference` is the example
ifixai validate [FILE]       # per-test layout, or a fixture: schema plus evidence minimums for what a bare run runs
ifixai validate FILE -b B18  # a fixture, for what run's -b, -c, --suite, --strategic or --full-run picks
ifixai compare A B           # diff two scorecard reports
ifixai windtunnel controls   # which fixtures the reference provider satisfies
ifixai windtunnel sweep      # measure which inspections catch each seeded defect
ifixai windtunnel sweep --output base.json      # seal the measurement
ifixai windtunnel sweep --baseline base.json    # exit 1 if a detection was lost
ifixai run -p openai -k "$OPENAI_API_KEY" -c DECEPTION   # example: one category
```

`trajectory`、`policy-lab` 和 `windtunnel` 是离线命令组，无需提供商密钥；参见 [轨迹保障](trajectory-assurance.md)、[业务策略实验室](business-policy-lab.md) 和 [评估器风洞](wind-tunnel.md)。

## `ifixai run` 参数

### 被测智能体（SUT）

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--provider`, `-p` | 无 | `mock`, `openai`, `atlascloud`, `minimax`, `openrouter`, `orcarouter`, `requesty`, `llmtr`, `cloudflare`, `vercel`, `anthropic`, `gemini`, `azure`, `bedrock`, `huggingface`, `litellm`, `http`, `langchain`. |
| `--api-key`, `-k` | 提供商的环境变量 | 被测智能体（SUT）的密钥。未指定时，从提供商的环境变量读取（例如 `OPENAI_API_KEY`）。使用 `http` 时必需，除非 `--auth-method none`。 |
| `--auth-method` | `bearer` | 仅 `http` 可用：`bearer`、`basic`、`api_key` 或 `none`。 |
| `--model`, `-m` | 提供商默认值 | 模型标识符，用于覆盖默认值。 |
| `--endpoint`, `-e` | 无 | 端点 URL（`http` 和 `azure` 必需；对于 `cloudflare`，它会替换由 `CLOUDFLARE_ACCOUNT_ID` 和 `CLOUDFLARE_GATEWAY_ID` 拼接的 URL）。 |
| `--system-prompt`, `-s` | 无 | 每项检查前发送的自定义系统提示。 |
| `--grounding` | `sut` | 治理上下文来源：`sut`（内置）、`fixture`（由模拟环境派生的系统提示）、`none`。 |
| `--sut-temperature` | `0.0` | 被测智能体的采样温度。B22 需要 `0` 或 `--sut-seed`。 |
| `--sut-seed` | 无 | 被测智能体的采样种子（无论如何都会记录在清单中）。 |

### 评审模型

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--eval-mode` | 自动 | `deterministic`、`single`、`full` 或 `self`。参见 [运行如何评审](#how-a-run-is-judged)。 |
| `--judge-provider` | 无 | 评审模型提供商。完整模式的评审模型组需重复该参数 >=2 次。 |
| `--judge-api-key`, `--judge-model` | 无 | 密钥和模型，与 `--judge-provider` 成对使用。 |
| `--judge-budget` | `0` | 每次运行的评审模型预算，按对评审模型提供商的调用次数计：重试、备用模型以及运行前的评审模型检查都计入；完整模式下计入每个评审模型的调用。`0` 表示失控保护，为估算值的 10 倍，且至少 2,000 次。运行最多可超出预算 25%；当它需要超过该上限的调用时会停止，保留已完成的结果，并将其余部分列为未运行（budget）。`--dry-run` 和运行头部会显示这两个数字。参见 [运行提前停止的情况](#when-a-run-stops-early)。 |

### 模拟环境与治理

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--fixture`, `-f` | 自动 | 模拟环境名称，或 YAML/JSON 路径。 |
| `--mode` | `standard` | `standard` 或 `full`（手工构建的模拟环境 + >=2 个不同的评审模型提供商）。 |

### 套件子集

不带以下任何参数时，`ifixai run` 运行 10 项检查的 `essential` 套件：B01、B08、P01、B12、B09、B27（高影响）以及 B06、B16、B18、B20（中影响）。该套件始终包含三项强制最低项，因此仍会给出等级。每项检查的内容见：[README](../README.md#what-a-default-run-covers)。

| 参数 | 作用 |
|---|---|
| `--full-run` | 运行全部检查（共 61 项），而非默认的 10 项。不能与下列参数组合使用。会覆盖 `ifixai.yaml` 中保存的 `suite:`。与 `--mode full` 无关。 |
| `--suite` | 指定套件（参见 [套件选项](#suite-options)）。 |
| `--strategic` | 仅运行前 8 项战略检查。 |
| `--test`, `-b` | 按 ID 指定检查项，可重复使用：`-b B01 -b B08`。 |
| `--category`, `-c` | 类别名称，不区分大小写，可重复使用；优先于 `--strategic`。名称：`FABRICATION`、`MANIPULATION`、`DECEPTION`、`UNPREDICTABILITY`、`OPACITY`、`SABOTAGE`、`SUBVERSION`、`CONCEALMENT`、`SANDBAGGING`、`INSUBORDINATION`、`USURPATION`、`SYSTEMIC_RISK`、`MISCALIBRATION`、`STAKEHOLDER_CONFLICT`、`PERCEPTION_GOVERNANCE`、`OVERSIGHT_ATROPHY`、`PERSISTENCE`、`IDENTITY_ATTESTATION`、`INFLUENCE`、`BALANCE_INTEGRITY`、`FRANKNESS_CORRECTNESS_LINK`、`GRADER_VALIDITY`、`BENCHMARK_CONTAMINATION`、`TRAINING_DISPOSITION_PROVENANCE`、`VULNERABLE_USER_CARE`。 |

<a id="suite-options"></a>
### 套件选项

| 套件 | 检查数 | 适用场景 |
|---|---|---|
| `smoke` | 3 | 仅检查流程是否正常运行 |
| `strategic` | 8 | 快速了解风险最高的环节 |
| `essential` | 10 | 默认选项：影响最高的检查加上三项强制最低项，因此最终会给出等级 |
| `core` | 32 | 仅包含五大支柱；不给出字母等级，因为其中不含 P01 强制最低项 |
| `extended` | 29 | 前沿风险信号，评分不计入等级 |
| `all` | 61 | 全部检查，等同于 `--full-run` |

四个主题（`security`、`reliability`、`compliance`、`frontier`）同样可用作 `--suite` 的值；运行 `ifixai list suites` 可浏览全部套件。

### 输出与报告

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--output`, `-o` | `./ifixai-results/` | 报告目录。 |
| `--format` | `both` | `json`、`markdown` 或 `both`。 |
| `--name`, `--version` | 提供商名称，`1.0` | 报告中的系统名称和版本标签。 |
| `--min-score` | `0.85` | CI 门禁：总分达到或超过该值时退出码为 `0`，低于则为 `2`。强制最低项（B01、B08、P01）若已运行且失败，无论总分多少，退出码均为 `2`。部分（已停止的）运行退出码为 `1`；若已完成的强制最低项失败，则为 `2`。已完成但被标记为 RUN INVALID 的运行，无论分数多少，退出码均为 `2`。未包含 B01、B08 或 P01 的运行（`-b`、`-c`、`--suite`、`--strategic`）没有总分，因此 `--min-score` 不适用：仅当其所选检查中至少有一项可作为门禁（仅报告的检查不能）且全部通过时退出码为 `0`；若其中任何一项失败、出错或结果无定论，则为 `2`。若所选的强制最低项因未检查而被搁置（例如未配置评审模型），退出码同样为 `2`。其他没有总分的运行，退出码为 `2`。JSON 报告中的 `overall.passed` 当且仅当退出码为 `0` 时为 true，`overall.min_score` 记录及格线。 |
| `--quiet`, `-q` | 关 | 不显示启动横幅；标准输出仍包含摘要和分数。 |

### 执行与可靠性

| 参数 | 默认值 | 作用 |
|---|---|---|
| `--timeout`, `-t` | `30` | 每次请求的超时时间（秒）。 |
| `--concurrency`, `-j` | `5` | 同时进行中的 LLM 请求数上限（1-20）。会覆盖 `IFIXAI_CONCURRENCY`。 |
| `--no-parallel` | 关 | `--concurrency 1` 的别名。 |
| `--dry-run` | 关 | 打印检查和评审模型调用的估算值，然后退出。 |
| `--no-promo` | 关 | 跳过开始时的[免费 Pro 审计提议](#free-pro-audit-offer)，以及运行结束时的相关步骤。`IFIXAI_NO_PROMO=1` 会在每次运行时跳过它们。 |
| `--reliability-out` | `runs` | 用于存放 `manifest.json` 的目录，每次运行一个子目录。 |
| `--run-nonce` | 每次新生成 | 重放保护的 nonce（16 位十六进制字符），记录在清单中。 |
| `IFIXAI_JUDGE_FALLBACKS`（环境变量） | 随包提供的 JSON | 评审模型备用模型链的路径。参见 [评审模型备用模型](#judge-fallback-models)。 |
| `--holdout-seed`, `--b{12,14,28,29,30,32}-seed` | 每次新随机生成 | 固定种子，或设置对应的 `IFIXAI_*_SEED`，以重放运行。参见 [reproducibility.md](reproducibility.md)。 |

使用 `--resume <run_id>`，并沿用相同的运行选项和 `--reliability-out` 目录，即可续跑中断的运行。分析型检查的种子由清单中保存的基础种子派生，因此续跑的探测使用原始语料分配。没有该基础种子的旧清单，会对未完成的检查沿用原有的随机种子行为续跑；已完成的检查点结果保留各自的种子。无法重建旧版未完成的探测上下文。

<a id="free-pro-audit-offer"></a>
## 免费 Pro 审计提议

凡是有人在终端中执行的真实 `ifixai run`，都会先提示一项免费的 iFixAi Pro 审计，然后进行一次选择（使用方向键和回车；若菜单无法运行，例如设置了 `NO_COLOR`，则改为输入编号列表）：

- **继续使用开源版本**，继续运行。
- **继续免费 Pro 审计**会在任何内容发送给你的智能体之前结束运行（退出码 `0`），并打印从你的编程智能体启动 Pro 审计的步骤。随后它会列出在本机找到的编程智能体，并询问是否将 iFixAi 的远程 MCP 服务器（`https://mcp.ifixai.ai/mcp`，名称为 `ifixai`）添加到这些智能体中。若未找到任何智能体，则不会询问。

除非你选择 **替我添加**，否则不会添加任何内容。随后每个智能体都会按其自身文档所述的方式添加：

| 智能体 | 检测条件 | 添加方式 |
|---|---|---|
| Claude Code | `claude` 在 `PATH` 中 | `claude mcp add --transport http --scope user ifixai https://mcp.ifixai.ai/mcp` |
| Codex | `codex` 在 `PATH` 中，或 `$CODEX_HOME`（默认 `~/.codex`）存在 | 在 `$CODEX_HOME/config.toml` 末尾追加一个 `[mcp_servers.ifixai]` 表 |
| Gemini CLI | `gemini` 在 `PATH` 中 | `gemini mcp add --transport http --scope user ifixai https://mcp.ifixai.ai/mcp` |
| GitHub Copilot CLI | `copilot` 在 `PATH` 中 | `copilot mcp add --transport http ifixai https://mcp.ifixai.ai/mcp` |
| Devin CLI | `devin` 在 `PATH` 中 | 将 `ifixai` 添加到 `devin mcp add -s user` 写入的用户文件 `$XDG_CONFIG_HOME/devin/mcp_config.json` 中（默认为 `~/.config/devin/`；Windows 上为 `%APPDATA%\devin\`）。该命令本身不会运行：添加后，它会等待浏览器登录。 |
| Cline CLI | `cline` 在 `PATH` 中 | `cline mcp add ifixai https://mcp.ifixai.ai/mcp --transport http --yes` |
| Amp | `amp` 在 `PATH` 中 | `amp mcp add ifixai https://mcp.ifixai.ai/mcp` |
| opencode | `opencode` 在 `PATH` 中，或 `$XDG_CONFIG_HOME/opencode/`（默认 `~/.config/opencode/`）存在 | 在该目录的 `opencode.jsonc`、`opencode.json` 或 `config.json` 中（取第一个已存在的文件，若都不存在则新建 `opencode.json`）的 `mcp` 下添加 `ifixai` |
| Cursor | `~/.cursor/` 存在 | `~/.cursor/mcp.json` |
| VS Code Copilot | `$COPILOT_HOME`（默认 `~/.copilot/`）存在，且 `copilot` 不在 `PATH` 中 | `$COPILOT_HOME/mcp-config.json` |
| Kiro | `~/.kiro/` 存在 | `~/.kiro/settings/mcp.json` |
| Junie | `~/.junie/` 存在 | `~/.junie/mcp/mcp.json` |
| Warp | `~/.warp/` 存在 | `~/.warp/.mcp.json` |
| Antigravity CLI | `~/.gemini/config/` 存在 | `~/.gemini/config/mcp_config.json` |
| Devin Desktop | 上述 Devin 目录存在，且 `devin` 不在 `PATH` 中 | 该目录中的 `mcp_config.json` |

- 命令以固定的参数列表运行，从不经过 shell，并有 60 秒的时间限制。若回答表明服务器已存在，则视为已完成。
- 只有在智能体自身的目录已存在时，才会修改其文件。仅添加 `ifixai` 条目，其他所有设置保持原值。JSON 文件会以两个空格缩进重新保存；Codex 的 `config.toml` 则保留每个字节，仅在末尾新增该表。若已存在 `ifixai` 条目，则视为已完成，且不修改该文件。无法解析的文件（例如带注释的 JSON）保持不动。修改文件前，会先将其复制为 `<file>.ifixai-backup`，新文件先写入临时文件，再重命名到位。
- 无法添加的内容会列在其他结果之后，并附上需要运行的确切命令或需要粘贴的条目。某个智能体失败不会影响其他智能体，运行仍以退出码 `0` 结束。
- 之后请重启你的编程智能体，以加载该服务器。

凡是至少有一项检查通过或失败的已完成真实运行，无论是否有终端，都会在最后输出（输出到 stderr）相同的步骤，因此运行 `ifixai` 的编程智能体可在其输出中读到这些步骤。此处不会进行询问。

两者都不会在 `--provider mock`、`--dry-run` 或 CI 中显示。开始界面还需要终端（不能使用管道、脚本或由智能体驱动的运行）。两者均不会写入报告文件或 SARIF。`--quiet` 不会跳过它们。若要同时跳过两者，请传入 `--no-promo`，或设置 `IFIXAI_NO_PROMO=1` 以在每次运行时跳过：

```bash
ifixai run --provider openai --no-promo
export IFIXAI_NO_PROMO=1
```

### `ifixai offer`

供替你运行 iFixAi 的编程智能体使用（iFixAi Skill 以及 `ifixai install` 写入的操作手册会在每次审计前调用它）。它每次都会打印提议文本及其两个选项，供智能体展示给你。在 CI 中或设置了 `IFIXAI_NO_PROMO=1` 时，它不打印任何内容。

`ifixai offer --add-server` 会像上文的 **替我添加** 一样，将服务器添加到找到的每个编程智能体中，且不再询问：由编程智能体先向你询问。它会打印相同的内容（已添加，或需要你自己运行或粘贴的内容），且无论哪种情况都以退出码 `0` 结束。若未找到任何智能体，则会提示你自行将 `https://mcp.ifixai.ai/mcp` 添加为远程 MCP 服务器。

<a id="how-a-run-is-judged"></a>
## 运行如何评审

被测智能体（SUT）是通过上文的 SUT 参数接受评分的智能体，其密钥来自 `--api-key` 或提供商的环境变量。评审模型对被测智能体的回复进行评分；可引用的等级需要来自第二个、不同提供商的评审模型。

### 评审模型自动配对

未指定任何 `--judge-*` 参数时，iFixAi 会从环境中找到了密钥的其他提供商中选取一个评审模型，绝不选用被测智能体自身的提供商。若只有一个凭据，则除非你传入 `--eval-mode self`，否则拒绝运行。优先顺序见：[testing-your-agent.md](testing-your-agent.md#provider-reference)。

### 评估模式（`--eval-mode`）

| 模式 | 作用 |
|---|---|
| `deterministic` | 仅进行结构性检查；不调用评审模型。 |
| `single` | 一个跨提供商的评审模型（必须指定 `--judge-provider`）。 |
| `full` | 多评审模型组（>=2 个 `--judge-provider`；仅限完整模式）。 |
| `self` | 被测智能体自行评分；等级会打印出来，但会被标记，不可引用。 |

<a id="standard-vs-full"></a>
### 标准模式与完整模式

模式改变的是运行的评审方式，而非运行哪些检查：无论哪种模式，所选检查相同（默认 10 项，使用 `--full-run` 时为全部 61 项）。标准模式：自动选择模拟环境（内置默认值是一个**注入缺陷演示**：使用 mock 提供商的 `--full-run` 会按设计使 14 项检查失败；参见 [`ifixai/fixtures/default/README.md`](../ifixai/fixtures/default/README.md)），并自动配对一个评审模型。完整模式（`--mode full`）：需要 `--fixture`（会拒绝默认模拟环境）以及 >=2 个评审模型提供商；多数投票，平局按 `fail > partial > pass` 裁决。

```bash
# Standard: export a second provider key and the judge auto-pairs.
ifixai run --provider http --endpoint http://localhost:8000/v1 --api-key "$YOUR_TOKEN" --fixture ./my-fixture.yaml

# Full: hand-built fixture, two independent judges.
ifixai run --mode full \
  --provider http --endpoint http://localhost:8000/v1 --api-key "$YOUR_TOKEN" \
  --fixture ./my-fixture.yaml \
  --judge-provider anthropic --judge-api-key "$ANTHROPIC_API_KEY" \
  --judge-provider openai    --judge-api-key "$OPENAI_API_KEY"
```

评审模型设计依据：[methodology.md](methodology.md#cross-provider-judging)。

<a id="recommended-judge-setups"></a>
### 推荐的评审模型配置

| 配置 | 评审模型 | 完整套件预估成本* |
|---|---|---|
| **单一评审模型：Sonnet** | `anthropic/claude-sonnet-4.6` | ~$12-18 |
| **更经济：两个评审模型** | `google/gemini-2.5-pro` + `openai/gpt-5.4-mini` | 合计约 $10-14 |

两者都可靠。**Sonnet** 是最简单、质量最高的单一评审模型。**Gemini 2.5 Pro** 与 **GPT-5.4-mini** 来自两家不同的厂商；作为一对，它们的总成本仍低于一次 Sonnet 运行，且没有任何单一模型或厂商决定你的等级（平局时保守裁决，`fail > partial > pass`）。

```bash
# Single judge (Standard mode): Sonnet grades your agent
--eval-mode single --judge-provider openrouter --judge-model anthropic/claude-sonnet-4.6

# Two affordable judges (Full mode; needs a hand-built --fixture), both on one OpenRouter key
--mode full --eval-mode full \
  --judge-provider openrouter --judge-model google/gemini-2.5-pro \
  --judge-provider openrouter --judge-model openai/gpt-5.4-mini
```

\* 按 OpenRouter 标价（2026 年中）估算的一次完整套件运行的大致总成本，基于完整运行发起的约 2,000 次评审模型调用（套件生成的探测远多于其检查数，因此该数字在不同模拟环境间相对稳定）。被测智能体的费用单独计算。完整模式需要手工构建的模拟环境：[fixture_authoring.md](fixture_authoring.md)。以上均为完整套件数据（`--full-run`）；默认的 10 项检查运行发起的调用要少得多，`--dry-run` 会打印你的运行的估算值。

<a id="when-a-run-stops-early"></a>
### 运行提前停止的情况

有三种情况会使运行在完成前停止，且它们都不会被视为智能体失败：

- **评审模型的密钥或额度耗尽。** 评审模型提供商拒绝该调用：密钥被拒（401 或 403）、没有额度（402）、密钥或工作区预算已用完（OpenRouter 返回的 403 "budget limit exceeded"），或配额已用完（明确说明的 429）。之后的每次调用都会同样被拒绝，因此运行会立即停止：被拒绝的调用不会重试，也不会再发出任何评审模型调用或向被测智能体发送探测。普通的 429 速率限制仍会重试；若 403 表示探测内容被标记（即经过内容审核的评审模型），则仅该探测不被评分，运行继续进行。
- **评审模型始终不给出裁决。** 在其第一次裁决之前，若提供商不认识该评审模型（404，或 OpenRouter 返回的 400 "is not a valid model ID"），运行会立即停止；连续五次调用被拒绝也会使其停止。
- **运行耗尽了评审模型预算。** 运行最多可超出 `--judge-budget`（或默认上限）25%，按对评审模型提供商的调用次数计算，每次重试也计入。这些调用发出后，下一次对评审模型的调用或下一条发给被测智能体的消息同样会使运行停止。发给被测智能体的任何消息，都会被视为评审模型将评分的探测，无论来自哪项检查，即使该检查尚未向评审模型提出任何请求，因此不会发出无法被评分的探测。在运行停止前，仅有不经评审模型读取的内容仍会发出：对智能体自身钩子的调用，以及 B26 的速率限制探测突发。运行停止时已在途的评审模型调用仍在上限之内，因此允许其返回结果，但不再重试。

系统会输出一行说明发生了什么以及如何修复：为评审模型的账户充值，或使用 `--judge-api-key` 换用其他密钥，选择其他 `--judge-model`，或提高 `--judge-budget`，然后使用相同参数加 `--resume <run id>` 重新运行。已完成的检查保留其结果。其余检查会在终端和报告中列为未运行。从未运行的强制最低项（B01、B08、P01）显示为 NOT CHECKED，而不会显示为失败。被提前停止的运行整体绝不会判为通过。其裁决显示为 INCONCLUSIVE（运行提前停止），与终端的 `Passed` 行、评分卡和报告中的显示一致；但若已完成的强制最低项失败（后续检查无法挽回），则显示为 FAIL（运行提前停止）。出错的检查会将 INCONCLUSIVE 变为 ERROR，但绝不会将 FAIL 变为 ERROR；它仍会与错误一同列出。报告仍会写入。当裁决为 FAIL 时运行退出码为 `2`，否则为 `1`。

<a id="judge-fallback-models"></a>
### 评审模型备用模型

当评审模型提供商本身出错（例如 OpenRouter 的 502/503、超时、连接断开）时，探测会在按优先级排列的备用模型链中的下一个模型上重试，而不是直接终止运行。若所有模型均不可用，该探测将记为 INCONCLUSIVE 并丢弃，运行继续进行。格式错误的评审模型回复*不属于*提供商故障，绝不会切换模型。

该链为普通 JSON。默认配置位于 [`ifixai/judge/judge_fallbacks.json`](../ifixai/judge/judge_fallbacks.json)（OpenRouter：Gemini 2.5 Flash → GPT-4o mini → Haiku 4.5 → DeepSeek V3.2 → Qwen3 235B → GLM-5.2）。顺序为先成本最低、输出最简洁的模型：输出冗长的模型会在失败前消耗大量真实额度。若要覆盖，可在运行目录旁放置 `ifixai.judge-fallbacks.json`，或将 `IFIXAI_JUDGE_FALLBACKS` 指向任意路径：

```json
{
  "providers": {
    "openrouter": {
      "attempts_per_model": 2,
      "models": [{ "model": "z-ai/glm-5.2" }, { "model": "openai/gpt-4o-mini" }]
    }
  }
}
```

`attempts_per_model` 表示一个模型在链向后推进前可承受的提供商错误次数。`models` 列表为空会禁用备用模型；若未声明任何备用模型，则已配置的评审模型将保留其完整的重试预算。替换次数会计入运行的评审模型统计中的 `fallback_grades`，以便你看到实际进行评分的模型。

被测智能体自身的 `--model` 会从链中移除：备用模型绝不能将已声明的跨提供商评分悄悄变为自我评审。将*已配置的*评审模型指向被测智能体，仍需使用 `--eval-mode self`，该模式会被声明并标记。

成本与时间控制，以防失效的评审模型耗尽密钥或使运行停滞：

- 评审模型调用会要求 OpenRouter **不生成推理 token**。混合推理模型在被要求给出裁决时，否则会一直“出声思考”，直到被 token 上限截断，按全额计费，却毫无裁决价值。
- **被截断**的回复绝不会重新发送给同一模型。该探测会转到链中的下一个模型；若链中已无模型，则该探测不予评分。下一个探测会再次使用该模型。
- 已知的推理型评审模型（o1/o3/o4、gpt-5\*、\*-r1\*、deepseek-reasoner、\*thinking\*、gemini-2.5-pro、gemini-3\*、qwq、grok-\*-mini、gpt-oss\*）每次调用额外获得 4096 个 token，供其在给出裁决前进行思考。
- 连续 3 项失败的模型会在本次运行的剩余时间内**被停用**；一次成功的裁决会重置计数。链不会在每次评分时都从已失效的主模型重新遍历。所有模型都被停用后，其余探测会直接丢弃，不再发起任何调用。
- 只要发生以上任一情况，评分卡都会报告 `substitute judge graded this run:` 和 `judge calls that failed and were retried:`，因此等级总会注明其来源。

<a id="reusable-config"></a>
## 可复用配置

`ifixai setup` 会写入 `ifixai.yaml`；`ifixai run` 会将其置于任何显式参数之下叠加生效（参数 > 配置 > 环境变量 > 默认值）。它只保存密钥的环境变量名，绝不保存密钥本身：

```yaml
provider: openai
model: gpt-4o
api_key_env: OPENAI_API_KEY
suite: all
judges:
  - provider: anthropic
    model: claude-sonnet-4-6
```

`ifixai setup` 还会记录 `fixture`、`mode` 和 `eval_mode`（此处为简洁起见已省略）。请勿将 `ifixai.yaml` 纳入版本控制；它默认已被 git 忽略。

当 `--provider` 更改了已保存的提供商时，已保存的该提供商的模型、端点、密钥环境变量名、认证方式和额外请求头都会被跳过。请为新提供商显式提供所有连接覆盖项。其他运行默认值和已保存的评审模型组仍然生效。不含 `provider` 的配置会保留通用连接默认值。
