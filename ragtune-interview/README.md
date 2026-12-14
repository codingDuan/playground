# 面试题：RAG-Tune Agent（30 分钟，AI 工具不限）

## 背景
- `corpus/`：一个小型知识库，12 篇 Markdown 文档，内容是一家虚构公司的员工手册
- `qa_dev.jsonl`：30 条问题，用来调参
- `qa_holdout.jsonl`：15 条问题，用来验收

每条问题包含 `id / question / gold_doc / gold_span`。`gold_span` 是答案在原文里的片段；为 `null` 表示知识库里没有答案。

现在有一个基线检索配置，Hit@K 偏低：

```json
{"chunk_size": 300, "overlap": 0, "top_k": 3, "rewrite": false}
```

请构建一个**调参 Agent**：自动评测、分析 BadCase、提出配置修改、验证效果，循环迭代。
**Harness 和模型自选**（例如 Claude Code 插件 / subagent、Codex、LangChain4j、LangGraph、AgentScope、自己写的 agent loop 等），开发过程中也可以使用任何 AI 工具。语言不限。

## 必须项（P0）
1. **确定性评测器**：`eval --config x.json [--split dev|holdout]` 输出 Hit@K 和 MRR
   - 分块：每篇文档按字符切成长度 `chunk_size`、相邻重叠 `overlap` 的片段
   - 检索：BM25 即可，不需要向量库（中文可以用 jieba 分词，或者直接按相邻两个字切分）
   - 命中：前 `top_k` 个片段中，任意一个来自 `gold_doc` 且包含完整的 `gold_span`
2. **调参环节，模型只负责两件事**：给 BadCase 归因（例如答案被分块切断、用词不匹配、排序靠后），以及提出下一组配置
   - 配置必须是结构化 JSON，经过 schema 校验：只允许上面 4 个参数，取值范围自定；不合法的直接拒绝
3. **约束**：送进生成环节的上下文总长度 `top_k × chunk_size` 不超过 900 字符
4. **验收规则是确定性的**：dev 集提升且 holdout 不下降才接受新配置。holdout 集的问题和明细不能出现在**调参 Agent**（归因、提议）的上下文里。查询改写属于被测的检索流程，dev 和 holdout 都要经过它
5. **实验记录**：每次实验写入只追加的日志。进程被 `kill -9` 后能续跑，已经评测过的配置不重复跑
6. **输出报告**：最优配置、每轮指标变化、BadCase 归因分布
7. **提供 3 个入口**（CLI 命令或 harness 里的命令均可）：
   - `run`：开始调参；进程中断后再次执行即续跑
   - `status`：列出已做过的实验和当前最优配置
   - `report`：生成第 6 条的报告

## 加分项（P1）
- `rewrite=true` 时用模型改写查询（改写本身是一次模型调用）。加入改写后，评测结果仍需可复现
- 预算控制：最多迭代 N 轮，或者设置 token 上限
- 测试：评测器的正确性、schema 校验、续跑不重复执行（测试里可以 mock 模型）

## 要求
- 使用你自己的模型账号 / API Key
- 全程共享屏幕
- 开始写代码前，先给面试官看你的 spec / plan
- 最后 5 分钟演示，并说明你怎么证明它是对的
