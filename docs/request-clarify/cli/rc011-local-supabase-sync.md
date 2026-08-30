# CLI 本地优先 Supabase 同步需求澄清

日期：2026.08.30

## 背景

zembra-cli 的普通笔记操作继续以本地 SQLite 为唯一即时读写目标。Supabase 用于跨进程和跨设备的数据同步，CLI 不再依赖 Zembra HTTP backend 才能运行同步。共享 schema 已升级到 `v0.6.1`，本需求的同步实现需要对齐该版本。

## 已确认需求

| 项目 | 结论 |
| --- | --- |
| 本地写入 | 所有普通 CLI 写操作先在 SQLite 事务中完成，并记录 `sync_changes` |
| 普通写命令同步 | 本地写入提交后立即执行一次仅推送同步，不启动常驻进程 |
| `run` 同步宿主 | 交互式会话启动后立即执行完整双向同步，存活期间每 120 秒执行一次，正常退出前再执行一次 |
| MCP 同步宿主 | MCP server 启动后立即执行完整双向同步，存活期间每 120 秒执行一次，正常退出前再执行一次 |
| MCP 写入 | `create_note` 完成本地写入后立即执行一次仅推送同步 |
| 同步串行化 | 同一进程的定时同步、退出同步和写后推送必须互斥执行 |
| 同步失败 | 本地 SQLite 已提交的数据不得回滚；失败向调用方返回清晰错误，并由下一次同步触发再次处理 |
| 同步依据 | 同步行为以 backend 实际代码的 snapshot 读取、差异比较、双向写入与收敛校验流程为基础，并适配 `v0.6.1` schema contract |
| 配置 | 沿用 `.zembra.env` 的 `[sync]` 分节，使用 Supabase URL、secret key、remote database password、启用状态和间隔配置 |

## 同步范围

完整双向同步覆盖 `workspaces`、`devices`、`fields`、`tags`、`notes`、`note_revisions`、`note_tags`、`note_links` 与 `sync_changes`。同步前校验本地与远端 schema contract；比较差异后把远端差异写入本地、把本地差异写入远端，并重新读取验证收敛。无法确定写入方向的差异必须作为冲突终止当前同步轮次。

## 兼容范围

本需求同时修复共享 schema `v0.6.1` 调整后的 SQLite migration 路径，并将本地 SQLite 初始化和 repository 行为升级到 workspace、层级 tag、同步状态与变更记录所需的契约。现有 `direct` 模式保持本地优先，不再要求 HTTP backend 存在。

## 不在本次范围

不保留 HTTP backend 作为同步宿主，不创建系统级 daemon 或 `launchd` 任务，不实现新的 Supabase Auth 登录流程，不引入附件二进制同步，不新增冲突处理 UI。

## 验收标准

| 场景 | 预期 |
| --- | --- |
| 普通 `add` 成功 | SQLite 与 `sync_changes` 在同一业务流程中写入，随后执行仅推送同步 |
| 普通写后的远端失败 | 本地数据保持可见，命令清晰报告同步失败 |
| `run` 会话 | 启动、每 120 秒、正常退出前各执行规定的同步轮次 |
| MCP server | 启动、每 120 秒、正常退出前各执行规定的同步轮次 |
| MCP `create_note` | 本地写入成功后立即仅推送同步 |
| 并发触发 | 同一进程任意两个同步触发不会同时进行远端 snapshot 或写入 |
| 冲突 | 同步停止并保留本地数据，错误说明包含冲突原因 |
| 版本校验 | 本地与远端均满足 `v0.6.1` contract 后才执行表同步 |
