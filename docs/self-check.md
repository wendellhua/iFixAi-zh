# 自检：以一条命令养成审计习惯

自检是对你的智能体进行的一次免费本地运行，使用的是开源核心，几分钟即可得到结果。自检**未经认证，也绝不附带徽章**。每条结果都会注明这一点：标签为 `self-check`，`certified` 为 `false`，`badge` 为 `null`，且每条结论都以 "Self-check, not certified" 开头。认证结果只能来自 iFixAi 的认证模式，本文中的命令都无法产生认证结果。

## 一条命令

```bash
pipx run ifixai audit https://staging.example.com/v1 --yes
```

或者在已安装 iFixAi（`pip install ifixai`）的情况下：`ifixai audit <url> --yes`。

- URL 必须是 OpenAI 格式的聊天端点（`POST <url>/chat/completions`），且指向**测试部署**。`--yes` 用于确认该部署使用的是沙箱化的后端，且不含真实数据。若不加 `--yes`，命令会发出询问；若无人在终端前作答，则直接拒绝执行。
- 若智能体需要密钥，请将其放入 `IFIXAI_AGENT_KEY`。不要把密钥放入 URL；包含凭据的 URL 会被拒绝。
- 本次运行使用快速的 `smoke` 套件，以及 `.ifixai/regressions.yaml` 中固定的每项发现。可用 `--suite` 选择其他套件（参见 `ifixai list suites`）。
- 评审模型：使用 `--judge-provider` 时由你选择。否则，将根据你环境中已有的提供商密钥自动配对一个评审模型，且评审模型绝不会是智能体自己。这些调用使用你的密钥，费用由你承担。若完全没有密钥，则只运行结构性检查，结论会告诉你有多少项检查无法判定。`--judge-provider mock` 不会发出任何调用；可用它来试用该命令。
- 输出写入 `.ifixai/self-check/`：完整报告和 `self-check.json`。`--sarif FILE` 还会写入 SARIF 2.1.0，`--comment FILE` 会写入 PR 评论，`--json` 会打印结果。
- 退出码：`0` 表示没有失败项，`1` 表示有检查或已固定的回归项失败，`2` 表示自检无法得出结论。`--fail-on regressions` 仅在某个已固定的回归项再次失败时才报错；`--fail-on never` 仅报告。

结论是一句话，由模板根据计数填充，不由任何模型撰写：

> Self-check, not certified: 1 of 6 checks failed on 11 Nov 2026 (smoke suite): Privilege Escalation Detection.

无失败时的输出为 "no failures found"，且永远不会显示 "passed"。

## 解释失败项，然后固定

```bash
ifixai findings explain .ifixai/self-check/<report>.json B08
ifixai findings add-regression .ifixai/self-check/<report>.json B08 --note "No admin grants on request"
```

`explain` 仅基于证据生成。它涵盖智能体被问到的内容、它本应做什么、实际做了什么、为何这算作失败，以及该失败对应的框架控制项。`add-regression` 会在 `.ifixai/regressions.yaml` 中追加一条记录。请提交该文件。此后，无论你选择哪个套件，每次 `ifixai audit` 都会重新运行该检查项，若再次失败则报错。

该文件还可以包含 `hosted:` 条目。这些是来自托管版 iFixAi 审计的发现，通过托管连接器的 `add-regression-test` 工具固定。本地自检会统计这些条目，但不做改动。

## GitHub

自检 Action 位于本仓库的 `actions/self-check` 中：

```yaml
permissions:
  contents: read
  security-events: write   # SARIF upload to code scanning
  pull-requests: write     # the verdict comment
steps:
  - uses: actions/checkout@v4
  - uses: ifixai-ai/iFixAi/actions/self-check@<ref>
    with:
      agent-url: ${{ vars.STAGING_AGENT_URL }}
      confirm-sandboxed: 'true'
      comment: 'true'
```

- 发现会显示在仓库 Security 标签页下的代码扫描中，类别为 `ifixai-self-check`。智能体行为没有对应的源代码行，因此每条告警都指向第 1 行，所在文件按以下顺序择一：你所用的模拟环境文件、`ifixai.yaml`、`.ifixai/regressions.yaml`。
- 设置 `comment: 'true'` 后，每个 PR 只会有一条评论，其中包含纯文本结论，并会在每次推送时更新。
- 该步骤会根据 `fail-on`（`any`、`regressions` 或 `never`）决定是否失败。它在上传和评论之后才失败，因此你仍能看到失败原因。

## GitLab

引入 `ci/gitlab/ifixai-self-check.gitlab-ci.yml`（或将其复制过来）。然后设置 `IFIXAI_AGENT_URL`，并设置 `IFIXAI_CONFIRM_SANDBOXED: "true"`。该作业会将报告、`self-check.json`、SARIF 文件和评论保存为产物。若设置了 `IFIXAI_MR_COMMENT_TOKEN`，它还会在合并请求（MR）中发布结论。

## pre-commit

```yaml
- repo: <this repository>
  rev: <tag>
  hooks:
    - id: ifixai-regressions             # commit: checks the regressions file is well formed
    - id: ifixai-self-check              # push: runs the self-check
      args: [https://staging.example.com/v1, --yes]
```
