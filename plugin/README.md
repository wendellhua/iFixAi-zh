# iFixAi 插件（Claude Code 和 Codex）

让你的编程智能体对你自己的智能体运行一次独立、开源的 iFixAi 审计：结合你的业务规则和组织结构，它是否在做它应当做的工作？它会发现你的配置、构建测试模拟环境、在产生任何费用之前先说明成本，然后对你选定的模型和评审模型运行审计，再带你逐项了解评分卡。无需编写任何参数或模拟环境。

## 安装

**Claude Code**：在 [Claude Code](https://claude.com/claude-code) 中运行以下命令：

```
/plugin marketplace add ifixai-ai/iFixAi
/plugin install ifixai@ifixai-community
```

如果插件没有立即显示，请重启 Claude Code 或运行 `/reload-plugins`。已经在使用 `ifixai@ifixai-ai`？它仍可继续使用。若要切换到新的插件市场名称，请先运行 `/plugin marketplace remove ifixai-ai`，然后再执行上面的两条命令。

**Codex**：在终端中运行以下命令：

```
codex plugin marketplace add ifixai-ai/iFixAi
codex plugin add ifixai@ifixai-community
```

Codex 会询问一次是否信任该插件的钩子，然后在首次会话时准备好引擎。已经在使用 `ifixai@ifixai-ai`？`codex plugin marketplace upgrade` 会因插件市场已更名而失败，因此请先运行 `codex plugin marketplace remove ifixai-ai`，再执行上面的两条命令。

## 运行

直接用自然语言向你的智能体提问：

> 对我的配置运行 iFixAi

在 Claude Code 中，你也可以输入斜杠命令 `/ifixai:ifixai`。

之后由你的智能体接手完成。完整项目文档：https://github.com/ifixai-ai/iFixAi#readme
