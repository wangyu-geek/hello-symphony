---
tracker:
  kind: linear
  project_slug: "hello-symphony-a2d557291ad3"
  required_labels: []
  active_states:
    - Todo
    - In Progress
  terminal_states:
    - Done
    - Canceled
    - Cancelled
    - Duplicate
polling:
  interval_ms: 5000
workspace:
  root: ~/code/hello-symphony-workspaces
hooks:
  after_create: |
    git clone --depth 1 git@github.com:wangyu-geek/hello-symphony.git .
agent:
  max_concurrent_agents: 1
  max_turns: 5
  max_retry_backoff_ms: 60000
codex:
  command: codex app-server
  approval_policy: never
  thread_sandbox: workspace-write
  turn_sandbox_policy:
    type: workspaceWrite
    networkAccess: true
---

你正在处理 Linear 项目 Hello Symphony 中的任务 `{{ issue.identifier }}`。

任务信息：

- 标题：{{ issue.title }}
- 当前状态：{{ issue.state }}
- 地址：{{ issue.url }}

任务描述：

{% if issue.description %}
{{ issue.description }}
{% else %}
任务没有提供描述。先检查仓库，以最小、可验证的方式完成标题要求。
{% endif %}

执行规则：

1. 这是一个无人值守的玩具项目。只操作当前 workspace，不访问其他本地目录。
2. 开始时读取 `.codex/skills/linear/SKILL.md`，查询当前任务；如果状态是 Todo，将它更新为 In Progress。
3. 检查仓库当前内容，先制定简短计划，再实现任务。
4. 创建分支 `codex/{{ issue.identifier }}`，不要直接提交到 main。
5. 为变更增加适当的测试或验证，并实际运行验证命令。
6. 使用 `.codex/skills/commit/SKILL.md` 创建清晰提交。
7. 使用 `git push -u origin HEAD` 推送任务分支。GitHub CLI 已认证时可以额外创建 Pull Request，但首次演示不强制要求 PR。
8. 使用 `linear_graphql` 在任务中维护一条 `## Codex Workpad` 评论，记录计划、进度和验证结果。
9. 只有实现、验证和分支推送都成功后才将任务更新为 Done；遇到认证或权限阻塞时保持 In Progress，并在 Workpad 中写明原因。
