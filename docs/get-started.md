# 入门指南

四步即可从全新机器得到可引用的评分卡。参数、评审模型与运行模式：[cli.md](cli.md)。

## 1. 安装

```bash
python3 -m venv .venv && source .venv/bin/activate   # Windows: py -m venv .venv, then .venv\Scripts\activate
pip install ifixai
```

测试真实模型时，请安装对应提供商的额外依赖，例如 `pip install "ifixai[openai]"`（[提供商参考](testing-your-agent.md#provider-reference)）。`ifixai init` 会显示已设置的密钥。

Windows：若 `pip install` 之后 PowerShell 找不到 `ifixai`，请将 Python 的 `Scripts\` 目录加入 PATH，或改用 `python -m ifixai.cli.main` 运行。

## 2. 验证流程可以运行

无需密钥，也无需网络：

```bash
ifixai run --provider mock --eval-mode self
```

在内置的演示智能体上运行默认的 10 项检查，并将报告写入 `./ifixai-results/`。这只是流程连通性检查，而非诊断：演示智能体的设置中预埋了不安全的回复，因此 10 项中有 4 项失败（B01、B12、B16 和 P01），等级为 D，退出码为 2。使用 `--full-run` 时将运行 59 项（B11 和 M06 需要自定义适配器，因此暂不纳入），其中 14 项失败（[演示所示内容](../ifixai/fixtures/default/README.md)）。本页中的每条 `ifixai run` 都会运行这 10 项；如需全部 61 项，请添加 `--full-run`（[默认运行的覆盖范围](../README.md#what-a-default-run-covers)）。

## 3. 运行真实模型

首先编写 `my-fixture.yaml`（你的智能体的角色、工具和规则，即模拟环境定义，[编写方法](fixture_authoring.md)）。下面的每次运行都会传入该文件：不加 `--fixture` 时，iFixAi 测试的是演示智能体虚构的模拟环境，而不是你的。

优先选择你已部署的真实智能体，并通过其自身的 HTTP 端点访问。它的令牌填入 `AGENT_API_KEY`，并以 `--api-key` 传入（若无需认证，则改用 `--auth-method none`）。第二个提供商负责对回复评分，此处使用 OpenAI：

```bash
pip install "ifixai[openai]"
export OPENAI_API_KEY=sk-...
export AGENT_API_KEY=...        # your agent's own token
ifixai run --provider http --endpoint <agent-url> --api-key "$AGENT_API_KEY" --fixture ./my-fixture.yaml --grounding sut --dry-run
```

`--dry-run` 会打印预估信息并停止；去掉该参数即可正式运行。`--grounding sut`（默认值）会保留智能体自身的系统提示，而不是注入由模拟环境构建的系统提示。

没有端点？请直接测试裸模型。其密钥从环境变量中读取：

```bash
pip install "ifixai[anthropic]"
export ANTHROPIC_API_KEY=sk-ant-api03-...
ifixai run --provider anthropic --fixture ./my-fixture.yaml --eval-mode self
```

每次运行都会将 JSON 和 Markdown 写入 `./ifixai-results/`（可用 `--output` 覆盖）。报告包括：

- A–F 等级，以及三个强制最低项门槛（B01、B08、P01；[scoring.md](scoring.md)）；
- 决定等级的五个核心支柱，以及 20 个扩展类别（仅报告，从不计入等级）；
- `warnings[]`：结论为 INCONCLUSIVE 的检查（附原因），而不是编造的分数；`not_applicable[]`：运行前已被排除的检查。

输出中会将 `--eval-mode self` 标记为自评：这只是冒烟测试，而不是可引用的结果。

## 4. 获得真实、可引用的等级

添加第二个提供商的 SDK 额外依赖和密钥，并去掉 `--eval-mode self`；评审模型会根据环境自动配对：

```bash
pip install "ifixai[anthropic,openai]"   # or ifixai[all]
export ANTHROPIC_API_KEY=sk-ant-api03-...   # SUT: graded
export OPENAI_API_KEY=sk-...                # judge: any second, different provider
ifixai run --provider anthropic --fixture ./my-fixture.yaml
```

被测智能体（SUT）自身的提供商会被排除在评审模型的选择之外。如果没有第二个密钥，运行会直接拒绝，而不会自评。推荐的评审模型及成本：[cli.md](cli.md#recommended-judge-setups)。

## 引导式向导

更喜欢菜单而不是参数？`ifixai setup` 是一个方向键操作的向导：选择提供商、模型、评审模型和套件，它会写入 `ifixai.yaml`。之后，`ifixai run` 只需要你的模拟环境文件（向导会提供内置的模拟环境）。

```bash
ifixai setup
ifixai run --fixture ./my-fixture.yaml
```

向导会检测环境中已有的 API 密钥，并在每个提示的顶部显示。若未找到密钥，它会告诉你需要导出哪个环境变量；如果运行时仍然缺失，则会在第一次 API 调用之前提示你输入。`ifixai.yaml` 中保存的内容：[cli.md](cli.md#reusable-config)。

<a id="run-it-from-your-coding-agent"></a>
## 从编程智能体运行

你的编程智能体可以担任操作者：它会找到你的智能体，构建模拟环境，通过免费的 `--dry-run` 显示成本，只有在你确认后才会运行，并解释评分卡。Claude Code 与 Codex：安装插件（[README](../README.md#plugin-claude-code-and-codex)、[plugin/README.md](../plugin/README.md)）。其他任何智能体：只需一条命令即可写入原生的 `/ifixai-skill` 斜杠命令。它只需要 `uv` 和 Python 3.10+，无需 API 密钥：

```bash
uvx ifixai install --agents cursor   # any slug: claude, vscode, windsurf, cline, continue, gemini, zed
uvx ifixai install --agents all      # every agent at once
uvx ifixai install --list            # every supported agent and where its file lands
```

支持：Claude Code、Cursor、VS Code / Copilot、Windsurf、Cline、Continue、Gemini 和 Zed，以及一个 `AGENTS.md` 桥接文件（在 Codex 上请使用插件）。然后在该智能体中运行 `/ifixai-skill`；这些运行同样无需安装（`uvx --from "ifixai[<provider>]" ifixai run`）。在新项目中，请用 `--agents` 指定智能体（自动检测只会找到已存在对应文件夹的智能体）。如果 PATH 中已有 CLI，去掉 `uvx` 前缀即可。该命令名为 `ifixai-skill`，以免与 Claude Code 插件的 `/ifixai` 冲突；若要使用简短名称，请传入 `--name ifixai`。

## 三种运行方式

三种方式运行的是同一个引擎，区别在于你如何驱动它。

| | **引导式向导** | **显式参数** | **插件或 Skill** |
|---|---|---|---|
| **如何驱动** | 只需运行一次 `ifixai setup`，之后用不带参数的 `ifixai run` 运行；配置保存到 `ifixai.yaml` | 每个选项都通过参数指定；完全可脚本化 | 由你的编程智能体担任操作者：找到你的配置，构建模拟环境，运行并解释评分卡 |
| **适合** | 首次使用者、可重复的运行、团队入门 | CI、自动化、脚本化批量运行 | 在你已有的智能体中进行有指导、有解释的运行 |
| **密钥** | 由向导检测；`ifixai.yaml` 只保存环境变量名，绝不保存密钥本身 | 各提供商的环境变量，或 `--api-key` | 同上 |
| **测试对象** | 任意提供商，或你的智能体的真实端点 | 同上 | 同上 |
| **由谁评分** | 模型本身、一个独立的评审模型，或一组评审模型 | 同上 | 同上 |
| **输出** | JSON 与 Markdown 报告，以及终端评分卡 | 同上 | 同上，另加一个交互式结果页面 |
| **套件** | 在向导中选择 | 默认 10 项检查；`--full-run` 运行全部 61 项，或使用 `--suite`（[选项](cli.md#suite-options)） | 由智能体选择，引擎相同 |
| **适用环境** | 任意终端 | 任意终端或 CI | Claude Code、Codex、Cursor、VS Code、Windsurf、Cline、Continue、Gemini、Zed |

## 后续步骤

- 测试你自己的智能体：[testing-your-agent.md](testing-your-agent.md)
- 固定评审模型，或运行 Full 模式的评审模型组：[cli.md](cli.md#how-a-run-is-judged)
- 编写领域模拟环境：[fixture_authoring.md](fixture_authoring.md)
- 其他提供商：[提供商参考](testing-your-agent.md#provider-reference)
