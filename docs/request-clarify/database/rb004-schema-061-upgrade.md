# Schema 0.6.1 升级需求澄清

日期：2026.08.30

将 zembra-cli 使用的共享 schema 升级到 `v0.6.1` 并提交推送。本次只更新 submodule 和本地 SQLite 初始化迁移链，复用已有 workspace-scoped repository 实现，不增加远端同步或在线迁移。

验收条件：新建 SQLite 数据库按 001 至 006 migration 创建完整 `v0.6.1` 本地结构，测试和静态检查通过，变更推送到当前分支。
