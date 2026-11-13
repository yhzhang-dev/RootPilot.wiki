# RootPilot

本地优先的 Android Root 控制台（课程作业项目）。一个 `MainActivity`，Compose + Material 3，四个底部标签（总览 / 应用 / 历史 / Agent），设置从顶栏进入。

> 本 wiki 整理自源码仓库 [yhzhang-dev/RootPilot](https://github.com/yhzhang-dev/RootPilot) 的 `main` 分支文档。

## 能力概览

| 模块 | 说明 |
|---|---|
| 总览 | 设备 / Root / 电池 / 内存存储 / Agent / 最近操作、快照采集 |
| 应用 | 494 个应用、搜索 / 筛选、详情、权限、冻结 / 解冻 / 强制停止 |
| 历史 | Room 审计（快照 / 操作 / API）、JSON / CSV 导出（SAF） |
| Agent | 前台服务 + 回环 HTTP API + Token 鉴权 + 应用内自检 |
| 桌面 | CLI 脚本、MCP Server、观察—动作—观察闭环 |

## 导航

| 页面 | 内容 |
|---|---|
| [快速开始](快速开始) | 构建、安装、连接 Agent |
| [架构与数据](架构与数据) | 分层、线程、Room 表 |
| [接口说明](接口说明) | 回环 HTTP API 与 MCP |
| [安全边界](安全边界) | Root 命令、Provider、Token、本地优先 |
| [开发日志](开发日志) | 里程碑、决策与验证 |

## 相关链接

- 源码仓库：<https://github.com/yhzhang-dev/RootPilot>
- 验证记录：仓库 `docs/VERIFICATION.md`
- 决策记录：仓库 `docs/DECISIONS.md`
