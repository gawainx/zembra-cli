# Schema 0.6.1 升级设计文档

日期：2026.08.30

需求澄清文档：`docs/request-clarify/database/rb004-schema-061-upgrade.md`

`vendor/zembra-schema` 是唯一共享契约来源。`database.core` 从迁移目录依序执行 SQLite 001 至 006 脚本，使新的本地数据库获得完整的 workspace、层级标签和同步元数据表。现有 repository 已使用 workspace 范围字段，无需额外改动。
