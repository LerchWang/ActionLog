# ActionLog

低痛感行动记录系统。

这是一套通用教程，不是某个人的私人 Obsidian Vault。它的目标是把任务提醒、行动记录、Agent 自动整理和 Obsidian 沉淀连接起来，让人少整理、多执行。

## 系统分工

```text
滴答清单 = 任务入口、提醒、完成状态、手机快速记录
Agent = 读取、总结、分流、写入、创建后续任务
Obsidian = 上下文、执行日志、复盘、沉淀、AI 记忆
```

推荐 Agent：Codex。  
兼容 Agent：Claude Code、ZCode、Work Buddy，以及支持文件读写、MCP、CLI 或 API 的常见 Agent。

## Agent 工作形态

推荐使用“项目 + 自动化协作”：

- 在 Obsidian 里建立一个长期项目，保存规则、运行日志、决策、异常和沉淀。
- 在 Agent 或自动化系统里建立每日/每周触发任务。
- 自动化每次运行时先读取项目手册和 AI_Memory，再处理滴答清单和 Obsidian。
- 人只处理待确认入口，不需要每天手动整理。

## 适合谁

- 想用滴答清单管理任务，但不想把 Obsidian 变成任务调度中心。
- 想在手机上快速记录“我做了什么、遇到什么、结果是什么”。
- 想让 Agent 自动把记录整理成执行日志、复盘和沉淀文档。
- 想把日常行动数据化，方便以后做内容、复盘和项目沉淀。

## 电脑准备

人工先完成：

1. 安装并登录滴答清单。
2. 安装 Obsidian，并准备一个 Vault。
3. 准备 Agent 环境，推荐 Codex，也可用 Claude Code、ZCode、Work Buddy。
4. 配置滴答清单 MCP、CLI 或 Open API 授权。
5. 如需远程写入 Obsidian，配置 Obsidian 同步或 REST/MCP 服务。
6. 将密钥放进环境变量或 Agent 私有配置，不要写入文档。

参考环境变量见 [.env.example](.env.example)。

## 交给 Agent 静默执行

可以静默执行：

- 创建 Obsidian 缺失目录、模板和说明文档。
- 创建滴答清单清单、标签和普通任务。
- 追加行动记录、执行日志、Daily 摘要、复盘草稿。
- 更新低风险索引和 Dashboard。
- 生成沉淀候选。

必须人工确认：

- 删除文件。
- 覆盖正式说明文档。
- 归档项目。
- 正式写入 AI_Memory。
- 公开发布或推送 GitHub。
- 修改、迁移或暴露 token、secret、服务器地址。

## 推荐 Obsidian 结构

```text
00_入口
01_Inbox
02_Daily
03_Projects
04_Resources
05_Reviews
06_Dashboards
07_AI_Memory
08_Templates
09_Archive
```

如果已有 Vault，不要求强制完全一致。Agent 应先读取现有结构，再决定新建、迁移或归档。

## 手机记录方式

安卓端默认只使用滴答清单。

输入模板：

```text
记录：正在做什么；遇到什么；结果是什么；下一步是什么；是否值得沉淀。
```

手机端不要分类、不要选项目、不要整理格式。

## Agent 使用方式

把 [agent/AGENT_RUNBOOK.md](agent/AGENT_RUNBOOK.md) 交给 Agent，并告诉它：

```text
请按这份 runbook 检查我的滴答清单、Obsidian Vault 和 Agent 写入规则。
先 dry-run 输出将要创建、修改、写入的内容。
低风险新增和追加可以静默执行，高风险动作先确认。
```

## 验收标准

- 手机端只用滴答清单也能记录行动。
- Agent 能生成当天行动记录和 Daily 摘要。
- Agent 能把内容分流到项目执行日志、复盘和沉淀候选。
- Dashboard 展示日志、复盘、沉淀，而不是管理全量任务。
- 仓库和文档中没有私人路径、token、secret、服务器地址。
