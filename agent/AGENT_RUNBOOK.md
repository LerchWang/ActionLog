# Agent Runbook

本文件给 Codex、Claude Code、ZCode、Work Buddy 等 Agent 使用。推荐 Codex，但规则不绑定具体产品。

## 目标

建立一个低痛感行动记录系统：

```text
滴答清单负责任务和手机记录
Agent 负责自动整理
Obsidian 负责日志、复盘和沉淀
```

推荐形态是项目和自动化协作：项目保存规则和证据，自动化负责触发每日/每周处理。不要把所有规则写死在自动化任务里，也不要要求用户每天手动启动 Agent。

## 执行前检查

Agent 必须先做 dry-run，不要直接改动：

- 检查 Obsidian Vault 路径是否存在。
- 检查 Vault 顶层结构。
- 检查是否已有入口、Daily、Projects、Resources、Reviews、AI_Memory、Templates。
- 检查滴答清单授权是否可用。
- 检查需要创建的清单、标签、模板和文档。
- 检查是否存在私人路径、token、secret、服务器地址。

## 滴答清单配置

创建或确认以下清单：

- `Inbox｜收集箱`
- `Today｜今日执行`
- `ActionLog｜行动记录`
- `Agent待确认`

创建或确认以下标签：

- `log`
- `voice`
- `agent`
- `review`
- `seed`
- `blocked`
- `computer`
- `obsidian`

## Obsidian 推荐结构

```text
00_入口
01_Inbox/行动记录
02_Daily
03_Projects
04_Resources
05_Reviews
06_Dashboards
07_AI_Memory
08_Templates
09_Archive
```

如果用户已有结构，不要强行删除。先输出迁移建议，再执行低风险新增和追加。

## 每日轻处理

输入：

- 滴答清单当天完成任务。
- `ActionLog｜行动记录` 清单。
- 带 `log`、`voice`、`agent`、`review`、`seed` 标签的任务和评论。

输出：

- `01_Inbox/行动记录/YYYY-MM-DD.md`
- `02_Daily/YYYY-MM-DD.md`
- 项目执行日志。
- 复盘或沉淀候选。
- 滴答清单后续任务。
- 待确认事项。

## 每周沉淀

输入：

- 一周 Daily。
- 一周行动记录。
- 项目执行日志。
- 滴答清单完成、延期、阻塞记录。

输出：

- 周复盘。
- 项目沉淀候选。
- AI_Memory 候选。
- 下周第一步。

## 分流规则

| 内容 | 去向 |
| --- | --- |
| 需要提醒、到期、重复、勾选 | 滴答清单 |
| 原始行动记录 | `01_Inbox/行动记录` |
| 项目执行事实 | 项目执行日志 |
| 关键决策 | 项目决策记录 |
| 复盘经验 | Reviews |
| SOP、流程、原则 | Resources 或项目沉淀 |
| 未来 Agent 默认应知道 | AI_Memory 候选 |
| 不确定归属 | 待确认入口 |

## 可静默执行

- 创建缺失目录、模板和说明文档。
- 追加行动记录、执行日志、Daily 摘要和复盘草稿。
- 创建滴答清单普通任务、清单和标签。
- 更新低风险索引和 Dashboard。

## 必须确认

- 删除文件。
- 覆盖正式说明文档。
- 归档项目。
- 正式写入 AI_Memory。
- 推送 GitHub。
- 修改或暴露 token、secret、服务器地址。

## 运行结束输出

```text
本次输入：
本次写入：
创建的滴答任务：
待确认：
下次建议：
```
