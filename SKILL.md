---
name: issue-to-pr
description: 用于 issue 驱动开发中的 PR 处理闭环：当用户要求“根据 issue 做 PR”“处理 issue 编号列表”“issue 驱动开发”“分析父子 issue/关联 issue/近期 PR 后产出 PR”时触发。执行输入归一化、关系分析、意图审计、用户对齐、实现验证与 PR 组装。多 issue 默认逐个独立处理，一个 PR 默认只关闭一个 issue，PR 正文最后一行必须是 Closes #<issue_number>。
---

# Issue-to-PR Workflow

将 issue 需求转化为可审查、可合并、可回归验证的 PR 交付闭环。
先理解真实意图，再实现与验证，最后生成规范 PR 文案并正确关闭对应 issue。

## Core Rules (Non-negotiable)

1. 过时引导识别：issue 中出现具体实现建议时，默认视为可疑线索，必须基于当前代码和近期 PR 重新验证。
2. 关系优先：先分析父子 issue、关联 issue、近期 PR，再决定实现策略，避免重复或冲突改动。
3. 单 PR 单关闭：默认一个 issue 对应一个 PR；除非用户明确授权合并处理。
4. 证据化 PR：PR 中必须包含测试命令与结果摘要，不可仅写“已测试”。
5. 尾行关闭：PR 正文最后一行必须是 `Closes #<当前issue编号>`，且仅保留这一条关闭语句。

## Default Scope and Strategy

- 用户输入多个 issue 编号时，默认逐个独立处理。
- 如果发现 issue 强耦合，先说明耦合原因，再向用户确认是否允许合并处理。
- 若未获授权，不合并 PR。

## Workflow (Follow in Order)

### Step 1. Normalize Input

1. 解析用户提供的 issue 编号列表，去重并标准化为 `#N`。
2. 识别每个 issue 的状态（open/closed）、优先级、标签。
3. 通过依赖关系和优先级排序，生成处理队列。
4. 明确当前轮只处理队列首个 issue，其他 issue 作为待处理项保留。

建议命令（按需）：

```bash
OWNER=$(gh repo view --json owner --jq '.owner.login')
REPO=$(gh repo view --json name --jq '.name')
gh issue view <ISSUE_NUMBER> --repo "$OWNER/$REPO"
gh issue list --state open --repo "$OWNER/$REPO" --limit 200 --json number,title,labels
```

### Step 2. Gather Context

针对当前 issue 收集以下信息：

1. Issue 详情：标题、描述、验收标准、最近评论。
2. 关系信息：父 issue、子 issue、关联 issue、阻塞关系。
3. 近期/相关 PR：最近合并与进行中的 PR，重点关注是否覆盖相同模块或目标。
4. 本地状态：当前分支、未提交改动、与 issue 相关文件的当前行为。

建议命令（按需）：

```bash
gh issue view <ISSUE_NUMBER> --repo "$OWNER/$REPO" \
  --json number,title,body,state,labels,assignees,comments,projectItems
gh issue view <ISSUE_NUMBER> --repo "$OWNER/$REPO" --comments
gh pr list --repo "$OWNER/$REPO" --state all --limit 50 \
  --json number,title,state,mergedAt,closedAt,headRefName,baseRefName
git status --short
git log --oneline -20
```

### Step 3. Run Intent Audit

按 [issue-intent-audit.md](references/issue-intent-audit.md) 输出审计结果，至少包含：

1. 需求目标：用户真正要达成的结果。
2. 现状事实：从代码与 issue 证据确认的当前状态。
3. 过时引导：issue 中可能过时或次优的实现提示。
4. 风险点：技术风险、回归风险、依赖风险。
5. 待确认决策：高影响且无法从上下文推断的取舍。

### Step 4. Align with User

1. 仅对高影响分歧提问，不重复询问可从代码或上下文得到的事实。
2. 优先给出 2-4 个有明确权衡的选项，并给推荐项。
3. 锁定范围边界与验收标准后再开始实现。
4. 如果用户未回复且存在默认策略，采用推荐策略并明确记录假设。

### Step 5. Implement and Verify

1. 按已对齐范围完成实现，保持改动最小必要。
2. 执行并记录关键验证命令结果摘要：
   - `pnpm lint`
   - `pnpm test`
   - `pnpm exec tsc --noEmit`
3. 若某项无法执行，明确说明原因与影响范围。

### Step 6. Assemble PR

使用 [pr-body-template.md](references/pr-body-template.md) 组装 PR 内容，必须包含：

1. 变更摘要（聚焦问题与结果，不堆实现细节）。
2. 测试证据（命令 + 结果摘要）。
3. 风险与回滚思路（如有）。
4. 关联关系说明（Related to #N）。

### Step 7. Enforce Closing Line

1. PR 正文最后一行必须是：`Closes #<当前issue编号>`。
2. 关闭语句仅保留一个，且仅对应当前 issue。
3. 若当前 issue 不应关闭，停止并向用户确认，不要提交错误关闭语句。

## Output Checklist

- [ ] 已完成 issue 关系分析（父子/关联/近期 PR）。
- [ ] 已完成意图审计并处理过时引导。
- [ ] 已与用户对齐高影响决策。
- [ ] 已给出测试证据摘要。
- [ ] PR 正文最后一行为唯一 `Closes #<当前issue编号>`。

## References

- [Issue Intent Audit](references/issue-intent-audit.md)
- [PR Body Template](references/pr-body-template.md)
