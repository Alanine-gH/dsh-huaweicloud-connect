# docs 索引

| 文档名称 | 用途说明 | 存储路径 | 最近修改时间 |
|---|---|---|---|
| agents_index.md | 本索引，任务执行前查阅 | docs/agents_index.md | 2026-12-14 |
| issue-1-uint8array-stream.md | GitHub issue #1 排查与修复记录 | docs/issue-1-uint8array-stream.md | 2026-11-06 |
| npm-account-suspension-2026-12-14.md | npm 账号临时挂起：诊断、缓解与恢复步骤 | docs/npm-account-suspension-2026-12-14.md | 2026-12-14 |

## 说明

本仓库原有的发布说明沿用了根目录 `RELEASE_NOTES_v*.md` 约定（已列入 `.gitignore`）。
此 `docs/` 目录按全局协作规则补充，用于存放可检索的排查记录与索引。

## 发布相关的常见问题

- **装不上 / 提示与 DSH 版本不兼容**：看 `package.json` 的 `engines.dsh`，
  变更依据与内核导出面对比见 `RELEASE_NOTES_v0.9.0.md`。
- **npm 发布被拒（403 account suspended）**：看 `docs/npm-account-suspension-2026-12-14.md`。

