# Rootmap

MOOV RootMap：记录公司各系统、各类数据之间的问题，按根因归类，后续再推导解决方案。
MOOV RootMap records problems between company systems and data, groups them by root cause, and later leads to solutions.

## 在线使用 / Live app

日常录入和查看请用 Claude Artifact 链接（需要登录 Claude）：
Use the Claude Artifact for day-to-day work (Claude sign-in required):

https://claude.ai/artifact/NxA9Th38TjXg1QbhWtstE4

保存数据、AI 润色与归类、多人实时同步都依赖 Claude 的运行环境。直接打开本仓库里的 `rootmap.html` 只会进入"预览模式"：可以看界面，但不会保存数据，也没有 AI。
Saving, AI structuring and live sync rely on the Claude runtime. Opening `rootmap.html` from this repository directly runs in preview mode: no saving, no AI.

## 仓库内容 / Contents

| 路径 Path | 说明 Description |
|---|---|
| `rootmap.html` | 网页全部代码（单文件） / The whole app in one file |
| `moov-logo.png` | 左上角 logo / Top-left logo |
| `backup/issues/` | 问题记录，每条一个 JSON / Issue records, one JSON per issue |
| `backup/history/` | 修改历史 / Change history |
| `backup/config/` | 根因类别、数据清单、编号计数器 / Root-cause categories, data items, issue counter |

备份是某一时刻从线上数据库导出的快照，不会自动更新。需要时请再次导出并提交。
The backup is a snapshot exported from the live database and does not update by itself. Export and commit again to refresh it.

## 数据结构要点 / Data notes

- `num` / `code`：问题编号固定，删除后不复用 / Issue numbers are permanent and never reused.
- `rootCause`：根因类别 id 数组，可多选 / Array of root-cause category ids.
- `systems`：涉及的数据项 id（字段名沿用旧称）/ Data item ids (legacy field name).
- `customers`：涉及客户 id，如 `lidl`、`pepco` / Customer ids.
- 文本字段为 `{zh, en}` 双语 / Text fields are bilingual `{zh, en}`.
- `createdBy` / `updatedBy` 是 Claude 内部的匿名用户 id / Opaque Claude user ids.
