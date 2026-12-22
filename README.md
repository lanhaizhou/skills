# 个人 Agent Skills 仓库

遵循开放的 [Agent Skills](https://skills.sh/) 标准，兼容 Antigravity、Claude Code、Cursor、Codex、OpenCode、GitHub Copilot 等主流 AI 编程助手。

## 已收录技能

| 技能 | 说明 |
| --- | --- |
| [`git-commit-zh`](./skills/git-commit-zh/SKILL.md) | 分析改动并生成符合 Conventional Commits 规范的中文提交信息，提交前强制进行 Human-in-the-Loop 交互确认（提供按钮/选项），默认不自动 `git push`，已明确要求推送时确认后直接提交并推送 |
| [`mcd-mudanlou`](./skills/mcd-mudanlou/SKILL.md) | 牡丹楼大茶楼堂倌：将麦当劳官方 MCP 服务包装为广府茶楼“叹茶”体验，支持粤语黑话点餐、1+1 拼单省钱、热气监控与复古粤语水单生成 |

### `git-commit-zh` 特性

- **规范中文提交**：`type(scope)` 保持英文，摘要与正文强制使用简洁规范中文，末尾不加句号。
- **Human-in-the-Loop 确认**：执行提交前展示分支、文件清单、完整提交信息和推送安排，通过交互按钮/选项让用户确认；选项随用户意图调整（已要求推送时默认「确认提交并推送」，未提及时默认「仅提交」，明确禁止推送时不提供推送选项）。
- **默认不自动 push，授权后不重复询问**：未提及推送时仅执行 `git commit`；用户已明确要求推送时，确认提交内容后直接 `git commit` + `git push`，不再询问是否推送。
- **安全护栏**：拦截 `.env`/密钥等敏感文件，检测 merge/rebase/cherry-pick/冲突状态，禁止强推、禁止擅自 `--no-verify` 或 `--amend`。
- **跨 Shell 兼容**：使用多段 `-m` 参数，兼容 Windows PowerShell 与 Bash。

### `mcd-mudanlou` 特性

- **沉浸式茶楼人设**：以“牡丹楼大茶楼”堂倌“发仔”身份服务，使用地道粤语与广普黑话，将麦当劳菜品映射为茶楼点心名。
- **麦当劳 MCP 集成**：对接 `mcd-mcp-server` 的菜单、优惠券、营养、计价与下单工具（配置见 [`MCP_INTEGRATION.md`](./skills/mcd-mudanlou/MCP_INTEGRATION.md)）。
- **省钱与养生**：挖掘 1+1 随心配与周一会员日优惠，基于卡路里与油炸属性给出“热气指数”和降火建议。
- **复古水单生成**：下单确认后调用 `scripts/generate_receipt.js` 生成全粤语 SVG 水单，附带经典港片/TVB 台词暗号。

## 安装与更新

将仓库推送到 GitHub 后，将下方 `lanhaizhou` 替换为你的 GitHub 用户名：

```bash
# 全局安装本仓库的全部技能
npx skills add lanhaizhou/skills -g

# 仅安装 git-commit-zh
npx skills add lanhaizhou/skills --skill git-commit-zh -g

# 仅安装 mcd-mudanlou（需先在客户端配置麦当劳官方 MCP Server）
npx skills add lanhaizhou/skills --skill mcd-mudanlou -g

# 后续同步更新
npx skills update
```

## 首次推送到 GitHub

在 GitHub 上新建一个公开仓库（例如 `skills`），然后在 `e:\skills` 下执行：

```bash
git add .
git commit -m "chore: 初始化个人 skills 仓库"
git remote add origin https://github.com/lanhaizhou/skills.git
git push -u origin main
```

## 致谢与协议

- `git-commit-zh` 基于 [github/awesome-copilot](https://github.com/github/awesome-copilot) 的 `skills/git-commit` 改造。
- 本仓库采用 [MIT License](./LICENSE)。
