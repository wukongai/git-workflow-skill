---
name: git-workflow
description: 安全执行 Git 开工检查、初始化、差异审查、分批暂存与提交、GitHub 或 Gitee 同步、分支与 worktree 协作、误改恢复和冲突诊断。当用户要求检查仓库、开始或结束工作、commit、pull、push、同步、恢复文件，或让 AI Agent 管理 Git 时使用。
---

# Git Workflow

## 目标

让 Git 操作可解释、可审查、可恢复。先判断状态，再执行最小动作；把本地存档、远程写入和数据丢弃分成不同授权。

## 开工规则

1. 读取并遵守仓库中的 `AGENTS.md`、`CLAUDE.md` 或同类规则。
2. 确认当前工作目录、仓库根目录、当前分支、工作区、暂存区、远程和 upstream。
3. 发现用户、其他 Agent 或来源不明的现有修改时，报告并保留；不要自动 stash、commit、restore 或 reset。
4. 不读取、显示、复制、暂存或提交 token、cookie、私钥、`.env*` 和明确的凭据文件。
5. 每条终端命令用简明语言解释用途、关键参数、影响和风险。

按需执行只读基线：

```bash
pwd
git rev-parse --show-toplevel
git status --short --branch
git branch --show-current
git remote -v
git log --oneline --decorate -5
```

若远程 URL 意外包含凭据，不要复述完整 URL；停止并建议用户轮换凭据。

## 授权分级

### 可直接做的只读动作

- 查看版本、路径、状态、分支、log、diff、remote 和 reflog。
- 在不输出凭据的前提下检查忽略规则、文件规模和同步关系。

### 修改文件前确认任务边界

列出准备修改的文件、验收标准和验证方式。只处理用户授权的范围，保留其他改动。

### commit 前必须审查

1. 展示任务相关文件清单、`git diff --stat` 和关键差异。
2. 检查意外删除、凭据、大文件、生成物、调试残留和冲突标记。
3. 按语义建议 commit 拆分。
4. 只用显式文件路径或 `git add -p` 暂存，不默认 `git add .`，不使用 `git add -f` 绕过忽略规则。
5. 运行 `git diff --staged --check` 并审查 staged diff。
6. 运行与改动成比例的测试、构建、预览或文档检查；没有运行就明确说未验证。
7. 获得 commit 授权后创建提交，报告 commit ID 和剩余未提交修改。

### push 前单独确认

先 fetch，再把状态分类为：已同步、仅本地领先、仅远程领先、双向分叉。

- 已同步：不做动作。
- 仅远程领先且可快进：建议 `git pull --ff-only`，执行前说明会更新本地文件。
- 仅本地领先：报告 remote、本地分支、远程分支和待推 commit；获得明确授权后普通 push。
- 双向分叉：展示两边 commit，停止并让用户选择 merge 或 rebase；不要自动 force push。

创建公开仓库、改可见性、创建或合并 PR、删除远程分支、改权限都需要独立授权，不能从「同意 push」推断。

### 数据丢弃和历史改写前双重门禁

执行下列动作前必须：展示预计影响，说明保留和丢弃什么，创建备份或可恢复保护点，并获得明确确认。

- `git restore` 或 `git checkout -- <path>` 丢弃未提交修改；
- `git clean -f`、`git clean -fd`；
- `git reset --hard`；
- `git branch -D`；
- amend 或 rebase 已发布历史；
- `git push --force` 或 `git push --force-with-lease`；
- 删除 tag、远程分支或远程仓库。

不得用「让仓库干净」作为丢弃不明修改的理由。

## 五类工作流

### 初始化普通文件夹

1. 确认绝对路径和目录边界。
2. 用 `git rev-parse --show-toplevel` 判断是否已处于父级仓库。
3. 检查嵌套仓库、符号链接、凭据、缓存、依赖、生成物和大文件。
4. 根据技术栈起草 `.gitignore`，展示规则摘要和将被追踪的范围。
5. 只有用户授权后才执行 `git init -b main`。
6. 先暂存 `.gitignore` 和明确基线文件，展示 staged diff，再创建首个 commit。
7. 不因初始化本地仓库就自动创建 GitHub/Gitee 仓库或 push。

### 每日开工

1. 执行只读基线。
2. 工作区不干净时先判断修改归属。
3. 有远程时先 fetch。
4. 仅远程领先且可快进时才使用 `pull --ff-only`。
5. 大改动或实验建立专用分支；多 Agent 并行优先一任务一 worktree。

### 收工提交

按「commit 前必须审查」流程执行。commit 后再次检查 status，不自动 push。

### GitHub/Gitee 同步

确认真相源、remote 和主分支，不根据名称猜测。双远程时分别报告同步结果；Git 提交可以推送到两处，但 Issue、PR、权限和 CI 不会因此自动镜像。

### 恢复误改

1. 默认只诊断，收集 status、工作区 diff、staged diff、相关 log 和 reflog。
2. 区分未追踪、未暂存、已暂存、未推送 commit、已推送 commit 和丢失指针的 commit。
3. 给出 1—3 个最小影响方案，逐个说明保留、丢弃和是否改写历史。
4. 优先按文件、按 commit 恢复，不用全库 reset 解决局部问题。
5. 已推送错误默认评估 `git revert`，不重写共享历史。
6. reflog 找到候选 commit 后，先建立 `rescue/...` 分支保住指针，再恢复内容。
7. 冲突意图不明时让用户选择，不默认全选 current 或 incoming。

## 结束报告

报告：仓库路径、当前分支、实际动作、commit ID 与说明、验证结果、远程与 push 结果、剩余修改、冲突、风险和下一步。未执行的动作明确写「未执行」。
