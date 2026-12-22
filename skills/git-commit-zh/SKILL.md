---
name: git-commit-zh
description: >-
  分析 Git 改动并生成符合 Conventional Commits 规范的中文提交信息，在提交前通过交互式按钮/选项进行人工确认（Human-in-the-Loop）。
  仅在用户明确确认后执行 `git commit`；默认不 `git push`，若用户已明确要求推送，则确认后直接提交并推送，不再重复询问是否推送。
  当用户说"提交代码"、"提交"、"commit"、"/commit"、"生成提交信息"、"拆分提交"、"提交并推送"或要求按规范提交改动时使用。
license: MIT
compatibility: 'Requires Git.'
---

# 中文规范 Git 提交（Human-in-the-Loop）

基于 Conventional Commits 1.0.0 规范分析代码改动，生成简洁准确的中文提交信息，并在执行任何写操作前交由用户确认。**未提及推送时默认只做 `git commit`；若用户已明确要求推送（如“提交并推送”），推送意图已获授权，确认提交内容后直接 `git commit` + `git push`，不再追问是否推送。**

> Adapted from [github/awesome-copilot](https://github.com/github/awesome-copilot) `skills/git-commit`.

## 提交信息规范

```text
<type>(<scope>): <中文摘要>

<可选中文正文>

<可选 Footer>
```

- `<scope>`、正文、Footer 均为可选；无 scope 时写为 `<type>: <中文摘要>`。
- `<type>` 使用小写英文；`<scope>` 为模块/功能/目录名（如 `auth`、`api`、`ui`）。
- `<中文摘要>` **强制使用简洁、规范的中文**：
  - 动词开头（如“新增”“修复”“优化”“重构”“移除”“支持”）。
  - 专有名词保留英文（如 JWT、API、Git、SQL）。
  - 首行不超过 72 个字符，**末尾不加句号**（`.` 或 `。`）。
- `<可选中文正文>`：复杂改动简要说明“改了什么、为什么改”，简单改动可省略。
- `<可选 Footer>`：每条写作 `Token: value` 或 `Token #value`（如 `Refs: #456`、`Closes #123`）。破坏性变更在冒号前加 `!`，或添加 `BREAKING CHANGE: <中文说明>`。

### 常用 Type

| Type       | 用途                               |
| ---------- | ---------------------------------- |
| `feat`     | 新增功能                           |
| `fix`      | 修复 Bug                           |
| `docs`     | 仅修改文档                         |
| `style`    | 仅格式/样式调整，不影响代码逻辑    |
| `refactor` | 重构（既非新功能也非修复 Bug）     |
| `perf`     | 性能优化                           |
| `test`     | 新增或修改测试                     |
| `build`    | 构建系统或依赖变更                 |
| `ci`       | CI 配置与脚本变更                  |
| `chore`    | 其他维护性改动                     |
| `revert`   | 回滚历史提交                       |

### 示例

简单提交：

```text
feat(auth): 支持手机号验证码登录
```

带正文与 Footer：

```text
fix(parser): 修复空输入导致的解析崩溃

遇到空文件时提前返回空结果，避免后续切片越界。

Closes: #123
```

破坏性变更：

```text
feat(api)!: 移除 v1 接口端点

BREAKING CHANGE: 客户端需迁移至 v2 接口端点。
```

## 执行流程

### 1. 读取仓库规则

先查看项目是否已有提交规范（只读）：

- `commitlint.config.*`、`.commitlintrc*`
- `CONTRIBUTING.md`
- 最近提交记录：`git log --oneline -10`

若仓库有特定规范（如自定义 type、要求关联单号），优先遵守；摘要与正文仍保持中文（除非仓库明确要求英文）。

### 2. 检查当前改动（只读）

```bash
git branch --show-current
git status --porcelain
git diff --staged
git diff
```

若工作区与暂存区均无改动，先执行第 3 步的进行中操作检查；若无 `MERGE_HEAD`，展示 `git status --long` 并停止，**绝不创建空提交**。

### 3. 检查进行中的 Git 操作与安全扫描（只读）

逐条执行以下命令（不要用 `&&` 串联）：

```bash
git rev-parse -q --verify --symbolic-full-name MERGE_HEAD
git rev-parse -q --verify --symbolic-full-name CHERRY_PICK_HEAD
git rev-parse -q --verify --symbolic-full-name REVERT_HEAD
git diff --name-only --diff-filter=U --no-relative
git status --long
```

- **若存在进行中的操作或未合并冲突**：
  - 绝不取消暂存、绝不拆分提交。
  - 若 `git status --long` 提示处于 `rebase`、`am`、`cherry-pick` 或 `revert` 进行中，或存在无法自动处理的未合并文件，停止并告知用户。
- **若无进行中操作**：
  - 若用户已手动暂存（staged）部分文件，默认仅以已暂存文件作为拟提交范围，并简要提示工作区中尚有未暂存改动。
  - 若暂存区为空，则分析工作区改动；若包含多个独立逻辑改动，可提议拆分为多条原子提交。
  - **敏感信息拦截**：检查拟提交文件列表，若发现 `.env`、`.env.*`、私钥、`credentials.json`、密钥或明显硬编码凭证，必须将其排除并明确警告用户。
  - 禁止使用交互式 `git add -p` 或 `git add -i`。
  - 若遇到含非 ASCII/中文且被 Git 引号转义的路径，确认时提醒用户或单独核对路径。

### 4. 生成规范中文提交信息

结合代码 diff 与当前对话上下文，按上方规范生成 `type`、`scope`、中文摘要以及必要的正文/Footer。

### 5. 人工确认（Human-in-the-Loop，强制步骤，严禁跳过）

先判断用户本轮请求是否已明确表达推送意图，例如：

- **已要求推送**：“提交并推送”“commit and push”“提交后推到远端”“push 一下”等。
- **明确不推送**：“只提交，不要推送”“commit only”等。
- **未提及推送**：仅说“提交代码”“提交”“/commit”等。

在执行任何 `git add`（若尚未暂存）、`git commit` 或 `git push` **之前**，必须先向用户清晰展示：

- **当前分支名**
- **拟提交的文件清单**（若建议拆分为多组，按组列出）
- **生成的完整中文 commit message**（用代码块展示）
- **推送安排**（按上述意图说明：已要求推送 → 确认后直接提交并推送，不再询问；未提及 → 默认仅提交；明确不推送 → 仅提交）

然后**必须提供可交互的确认按钮/选项**（若环境无交互式提问/选择工具，如 `ask_question`、`AskUserQuestion`，则以编号列表文本询问并立即停止等待回复）：

- **用户已明确要求推送**：推送已获授权，**不得再询问“要不要推送”**；确认界面只确认提交内容，推荐选项直接提交并推送：
  1. `(Recommended) 确认提交并推送（git commit + git push）`
  2. `仅提交（不推送）`
  3. `修改提交信息`
  4. `取消`
- **用户未提及推送**：
  1. `(Recommended) 确认提交（仅 git commit，不推送）`
  2. `提交并推送（git commit + git push）`
  3. `修改提交信息`
  4. `取消`
- **用户明确禁止推送**：不提供推送选项，仅确认提交：
  1. `(Recommended) 确认提交（仅 git commit，不推送）`
  2. `修改提交信息`
  3. `取消`

根据用户选择处理：

- **确认提交 / 仅提交**：继续第 6 步，**仅执行 `git commit`，不执行 `git push`**。
- **确认提交并推送 / 提交并推送**：继续第 6 步，提交成功后直接执行 `git push`，不再二次询问是否推送。
- **修改提交信息**：根据用户反馈调整 message 或文件范围，重新展示并再次确认。
- **取消**：不做任何写操作，直接结束。

### 6. 执行提交（仅在确认后执行）

1. 若拟提交文件尚未暂存，按确认的清单逐项执行（通配符需加引号）：

   ```bash
   git add -- path/to/file1 path/to/file2
   ```

2. 若第 3 步检测到 `MERGE_HEAD`、`CHERRY_PICK_HEAD` 或 `REVERT_HEAD`，执行 `git commit --no-edit`（不加 `-m` 和 `--cleanup`）。
3. 其他情况，使用多段 `-m` 参数提交（兼容 Bash 与 PowerShell，Git 会在段落间自动插入空行）：

   ```bash
   git commit -m "feat(auth): 支持手机号验证码登录"
   git commit -m "fix(parser): 修复空输入导致的解析崩溃" -m "遇到空文件时提前返回空结果。" -m "Closes: #123"
   ```

   若正文较长，写入临时文件后使用 `git commit -F <file>` 提交，提交完成后删除临时文件。

4. **推送规则**：未提及推送时默认**不执行 `git push`**。仅当用户本轮已明确要求推送，或在第 5 步选择了“确认提交并推送 / 提交并推送”时，才在提交成功后直接推送，不再二次确认：
   - 已有上游分支：`git push`
   - 尚未关联上游分支：`git push -u origin <当前分支>`
   - 若用户在确认环节改选“仅提交”或明确禁止推送，则不执行 `git push`。

### 7. 验证结果

```bash
git log -1 --stat --first-parent
git status --porcelain
```

简洁向用户汇报提交哈希、提交信息、是否已推送以及当前工作区状态。

## 安全红线

- **绝不未经确认就执行 `git commit`**；不自动推送：用户已明确要求推送时，确认提交内容后直接 `git commit` + `git push`，不再二次询问；未提及推送时默认仅提交。
- 严禁使用 `--force` / `--force-with-lease` 强推，尤其是默认/保护分支（`main` / `master`）。
- 严禁使用 `--no-verify` 跳过 Git Hooks（除非用户明确要求）。
- 若 `pre-commit` / `commit-msg` hook 失败，修复问题后重新暂存并执行 `git commit`，**严禁擅自使用 `--amend`**。
- 不修改 Git 全局或仓库配置；不执行 `git reset --hard`、`git rebase` 等改写历史的操作。
- 严禁提交 `.env`、私钥、凭证等敏感文件。
