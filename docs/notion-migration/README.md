# Pawn Manage Notion 文档迁移

本目录用于承载从 Notion 迁移到 GitHub 的开发文档与 Todo。

## 来源

- Notion GDD 页面：`GDD`
- Notion Todo 页面：`todo list`
- Notion 开发文档：
  - `开发任务拆解 - Pawn Manage 10天原型`
  - `Jira 任务导入清单 - Pawn Manage 0.1`
  - `看板配置方案 - Pawn Manage 0.1`
  - `后端系统设计 - Pawn Manage 0.1`

## 迁移说明

当前 ChatGPT GitHub 连接器可以创建仓库文件和 Issues，但没有可用的 GitHub Projects v2 创建/配置接口。因此本次迁移采取以下方式：

1. 将 Notion 开发文档迁移为仓库 Markdown 文档。
2. 将 Notion Todo 中的关键未完成项迁移为 GitHub Issues。
3. Issues 可在 GitHub UI 中加入名为 `pawn_manage project` 的 Project。

## 推荐目录结构

```text
/docs
  /gdd
  /development
  /project-management
  /notion-migration
```

## 推荐 GitHub Project 设置

Project 名称：`pawn_manage project`

字段：

- Status: Backlog / Ready / In Progress / Review / Test / Done / Blocked
- Priority: P0 / P1 / P2
- Sprint: Sprint 1 - Sprint 5
- Epic: PM-A ~ PM-I
- Area: gameplay / ui / narrative / backend / qa / release

