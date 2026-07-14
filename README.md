# git-workflow-skill

一个面向普通用户和 AI Agent 的安全 Git 工作流 Skill。它把「开工检查、受控修改、人工审查、commit、远程同步、误改恢复」固化为带停止点的 SOP。

## 当前状态

- 当前版本：`0.1.0-alpha`
- 许可：MIT
- 测试状态：结构校验已完成，跨平台与异常仓库场景仍在测试
- 兼容目标：Codex、Claude Code、Hermes Agent
- 腾讯 WorkBuddy：使用配套对话 SOP；原生 Skill 采用独立的 `skill.yml` 格式

第一次请只在临时仓库测试。任何远程写入、数据丢弃或历史改写仍需人工确认。

## 仓库结构

```text
skills/git-workflow/SKILL.md          核心跨 Agent 规则
skills/git-workflow/agents/openai.yaml Codex 展示配置
tests/manual-test-cases.md             兼容性手工测试矩阵
```

## 项目地址

- GitHub：[wukongai/git-workflow-skill](https://github.com/wukongai/git-workflow-skill)
- Gitee：[teacherai/git-workflow-skill](https://gitee.com/teacherai/git-workflow-skill)

## Codex 安装

在 Codex 中调用 `$skill-installer`：

```text
$skill-installer 请从 https://github.com/wukongai/git-workflow-skill 安装 skills/git-workflow。先检查同名 Skill，若已存在不要覆盖。
```

手动安装位置：

- 个人级：`~/.agents/skills/git-workflow/`
- 项目级：`<project>/.agents/skills/git-workflow/`

## Claude Code 安装

```bash
git clone https://github.com/wukongai/git-workflow-skill.git
mkdir -p ~/.claude/skills/git-workflow
cp -R git-workflow-skill/skills/git-workflow/. ~/.claude/skills/git-workflow/
```

国内网络也可以从 Gitee 镜像下载：

```bash
git clone https://gitee.com/teacherai/git-workflow-skill.git
```

项目级安装时，把目标改为 `<project>/.claude/skills/git-workflow/`。

## Hermes Agent 安装

```bash
hermes skills inspect wukongai/git-workflow-skill/skills/git-workflow
hermes skills install wukongai/git-workflow-skill/skills/git-workflow
hermes skills list
```

## 第一次测试

新建一个临时 Git 仓库，然后显式调用：

```text
$git-workflow 请只读检查当前仓库，只报告路径、分支、工作区、远程和风险。不要修改、commit 或 push。
```

Claude Code 和 Hermes 中可使用 `/git-workflow`。完整测试矩阵见 [tests/manual-test-cases.md](tests/manual-test-cases.md)。

## 质量验证

1. 在临时仓库完成测试矩阵并记录真实结果。
2. 从一台没有本 Skill 的环境按 README 重新安装。
3. 确认 Codex、Claude Code、Hermes 至少各完成一次只读、提交、同步门禁和恢复门禁测试。
4. 发现问题时附上 Agent、版本、操作系统、提示词和实际命令后提交 Issue。
