# 面试题：Fix-Loop Agent（30 分钟，AI 工具不限）

## 背景
`sample_project/` 是一个 Android 工程的几个界面文件（layout XML，相当于网页的 HTML）。
`report.json` 是无障碍扫描器的检测报告，列出了 10 个问题，例如图片缺少读屏说明、按钮太小、字号单位不对。
每条问题包含：`id / file / line / rule / message / snippet`（snippet 是出问题位置的原文片段）。

请构建一个**自动修复 Agent**：读取检测报告，定位源码，生成修复方案，审核后落盘。
**Harness 和模型自选**（例如 Claude Code 插件 / subagent、Codex、Cursor、OpenAI Agents SDK、LangGraph、自己写的 agent loop 等），开发过程中也可以使用任何 AI 工具。

## 必须项（P0）
1. 修复方案由模型生成，不能把修法写死成规则
2. 提供 4 个入口：`run`、`status`、`resume`、`replay <issue_id>`（CLI 命令或 harness 里的命令均可）
3. 每个问题按状态机流转：`PENDING → PLANNED → PATCHED → REVIEWED → APPLIED`，异常进入 `REJECTED` / `FAILED`；非法状态变更要被拦截
4. 所有状态变化写入磁盘上的只追加事件日志；"下一步做什么"由确定性逻辑从日志推导，不依赖模型的上下文或记忆
5. 进程被 `kill -9` 后，`resume` 能继续，已完成的步骤不重复执行
6. 文件改动统一由一个确定性的 Patch Applier 写盘（模型只产出 patch，不直接改源文件）；patch 按锚点（代码片段）定位，不按行号

## 加分项（P1）
- Plan / Repair / Review 拆成独立的 Worker（subagent 或独立调用），上下文按问题隔离：编排层只传问题 ID 和轮次，Worker 自己从磁盘读取所需上下文
- Review 不通过时退回重新规划，轮次有上限
- 源文件被他人修改、行号变化后仍能定位；找不到就标记 FAILED，且不能把文件改坏
- 输出 `summary.md`：成功率和失败原因分布
- 测试至少覆盖：非法状态转移被拦截、中断续跑不重复执行、文件变动后重新定位（测试里可以 mock 模型）

## 修复规则参考（给模型的背景知识，不要写死在代码里）
| rule | 一般怎么修 |
|---|---|
| missing_content_description | 给该元素加 `android:contentDescription="@string/..."` |
| touch_target_too_small | 给该元素加 `android:minWidth="48dp"` 和 `android:minHeight="48dp"` |
| text_size_dp | 把 `android:textSize="NNdp"` 改成 `NNsp` |
| 其他 | 由 Agent 自行判断 |

## 要求
- 使用你自己的模型账号 / API Key
- 全程共享屏幕
- 开始写代码前，先给面试官看你的 spec / plan
- 最后 5 分钟演示，并说明你怎么证明它是对的
