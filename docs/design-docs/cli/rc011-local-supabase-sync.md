# CLI 本地优先 Supabase 同步设计

日期：2026.08.30

需求澄清文档：`docs/request-clarify/cli/rc011-local-supabase-sync.md`

## 设计目标

将同步能力放入 zembra-cli，使 SQLite 保持全部普通操作的即时读写库，Supabase 成为由 CLI 主动协调的远端副本。同步算法、表范围、差异判定、收敛验证和失败语义与 backend 现有实现保持同一行为模型，并以共享 schema `v0.6.1` 为唯一数据契约。

## 模块边界

| 模块 | 职责 |
| --- | --- |
| `database` | 加载新版 SQLite migration、初始化 schema、提供同步所需的本地连接 |
| `repository` | 本地业务写入、`sync_changes` 记录、snapshot 读取与事务化 snapshot 应用 |
| `sync/supabase_client.py` | 使用 Supabase REST Data API 读取和 upsert 同步表，处理连接与响应错误 |
| `sync/diff.py` | 比较本地与远端 snapshot，生成写入本地、写入远端和冲突集合 |
| `sync/service.py` | schema contract gate、完整同步、仅推送、收敛校验和错误转换 |
| `sync/host.py` | 管理会话内的 120 秒同步循环、启动同步、退出同步与互斥锁 |
| `cli.py` | 为普通写命令调用仅推送，为 `run` 创建交互式同步宿主 |
| `mcp_server.py` | 为 MCP 生命周期创建同步宿主，并在写后调用仅推送 |
| `config.py` | 解析和校验 `[sync]` 配置 |

## 配置设计

`.zembra.env` 新增或扩展 `[sync]` 分节。启用同步时 URL、secret key 和 120 秒间隔必须有效。remote database password 仅用于远端 schema contract bootstrap 或升级，不参与日常 Data API 同步。secret key 只读取自本机用户配置，不写入日志、CLI 输出或 MCP 响应。

```toml
[sync]
enabled = true
interval_seconds = 120
supabase_url = "https://<project-ref>.supabase.co"
secret_key = "sb_secret_..."
remote_database_password = "..."
```

## 同步流程

完整同步先读取本地和远端 schema contract version。两侧都为 `0.6.1` 时，服务读取九张同步表的稳定 snapshot，按同步变更时间判定差异写入方向；存在不可判定差异时返回冲突且不进行表写入。无冲突时，在 SQLite 单一事务中应用远端差异，随后向 Supabase upsert 本地差异，最后重新读取两端 snapshot 验证没有剩余差异或冲突。

仅推送流程执行同样的 contract gate、snapshot 比较与冲突检测，只写入远端差异，随后验证远端方向没有剩余写入。普通写命令与 MCP 写后推送使用仅推送流程。

## 宿主生命周期

`run` 和 MCP server 分别创建一个 `SyncHost`。宿主启动立即调用完整同步；成功或失败后进入 120 秒循环；退出路径停止新任务、等待正在执行的同步结束，再调用一次完整同步。所有完整同步和仅推送通过同一个进程内异步锁串行化。普通 CLI 写命令只运行单次仅推送，不创建宿主。

## 本地写入与失败处理

业务 repository 在 SQLite 事务内写入业务表、revision、关联关系和 `sync_changes`。事务成功提交后才允许调用同步服务。仅推送失败、完整同步失败、schema mismatch 和冲突均不回滚已提交的 SQLite 数据。命令将同步失败作为可见失败返回；下一次普通写后的推送或宿主同步会再次读取完整 snapshot 并尝试收敛。

## `v0.6.1` 适配

新版 SQLite migration 路径改为 `vendor/zembra-schema/migrations/sqlite/`，初始化入口需要改为加载该目录下的当前 schema 和迁移链。repository、Pydantic models 和 CLI 协议需要包含 workspace、层级 tag、设备、revision、sync change、sync state 和 conflict 所需字段。Supabase 专属 migration 由共享 schema 提供；CLI 只调用其既有 SQL，不在本仓库新增 schema。

## 测试设计

| 测试 | 验证内容 |
| --- | --- |
| SQLite schema 初始化 | `v0.6.1` 的迁移路径、核心表与 contract version 可用 |
| 业务写入 outbox | note、field、tag、revision 和关联写入生成稳定的 `sync_changes` |
| snapshot diff | 单侧新增、较新变更、相同记录和不可判定冲突的方向判定 |
| Supabase client | 认证 header、分页读取、各表 upsert 与错误转换 |
| 完整同步 | 双向差异写入、收敛验证与 schema gate |
| 仅推送 | 普通写后只修改远端，冲突时不写远端 |
| `run` 宿主 | 启动同步、120 秒循环、退出同步和锁串行化 |
| MCP 宿主 | 启动同步、定时同步、写后推送、退出同步和锁串行化 |
| 回归 | 本地非同步命令、交互输入和 MCP 输出保持现有行为 |
