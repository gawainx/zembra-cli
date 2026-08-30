# Schema 0.6.1 升级开发计划

日期：2026.08.30

需求澄清文档：`docs/request-clarify/database/rb004-schema-061-upgrade.md`

技术设计文档：`docs/design-docs/database/rb004-schema-061-upgrade.md`

| Task | 状态 | 验证 |
| --- | --- | --- |
| 更新 submodule 并加载 SQLite 迁移链 | 已完成 | 新库包含完整核心表 |
| 运行测试和静态检查 | 已完成 | `uv run pytest` 通过 167 项，`uv run ruff check .` 通过 |
| 提交并推送 | 已完成 | 提交 `9f2f115` 和交付记录已推送当前分支 |
