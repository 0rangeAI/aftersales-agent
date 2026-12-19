# 电商售后智能服务 Agent

基于 **RAG 政策问答 + 多工具调用** 的对话式售后 Agent：用户用自然语言提出售后诉求，系统自动查订单、看物流、判断退货资格、计算退款金额，经用户确认后生成售后单；材料不足时追问，无政策依据时拒答并转人工。

> 状态：**项目进行中**（学习/个人实战项目）。订单、物流与政策数据均为合成数据，用于演示与评测，不涉及真实业务系统。

## 功能规划

- [ ] 政策 / FAQ 知识库 RAG 问答：父子分块 + 多轮指代改写 + BM25 与向量混合检索 + Rerank + 引用溯源
- [ ] 6 个售后工具：查订单、查物流、判退货资格、算退款金额、建售后单、转人工
- [ ] 规则引擎：退货资格判定、优惠分摊与运费承担计算（不让 LLM 算账）
- [ ] LangGraph 状态机：意图路由 → RAG / 工具调用 → 规则校验 → 生成 → 引用校验 → 高风险二次确认 → 执行 / 转人工
- [ ] 多轮记忆：Redis 槽位 + 会话摘要
- [ ] 180 条评测集与自动回放脚本（单轮 / 多轮 / 拒答 / 规则边界）
- [ ] Langfuse 接入：调用链与 Token 成本追踪
- [ ] Streamlit 演示界面与 3 分钟 Demo 视频

## 架构（规划）

```
用户 (Streamlit)
   │ SSE 流式
   ▼
FastAPI 服务 ── 会话记忆 (Redis)
   │
   ▼
LangGraph 状态机
  guard → router(意图 + 槽位)
        → retrieve (RAG) / tool_agent (Function Calling)
        → validate(规则校验) → compose → verify(引用校验)
        → confirm(高风险动作) → execute → reply / transfer_to_human
```

- **RAG**：BGE-M3 向量 + BM25 双路召回，RRF 融合，bge-reranker 重排，Top5 片段生成并强制标注引用条款。
- **工具层**：Pydantic 参数校验、订单归属校验、幂等键；工具失败重试后降级转人工。
- **规则引擎**：签收时间、品类例外、质量问题举证、优惠按比例分摊、运费承担均由确定性规则计算。

## 技术栈

Python · FastAPI · LangGraph · LangChain · BGE-M3 · Milvus / Chroma · BM25 + bge-reranker · Redis · SQLite / MySQL · Streamlit · Langfuse · Docker

## 快速开始

待项目代码提交后补充：环境依赖、环境变量（模型 API Key）、初始化合成数据与启动命令。

## 评测结果

待 `eval/run_eval.py` 实测后填写，对照方案：

| 版本       | 说明                            |
| -------- | ----------------------------- |
| Baseline | 固定分块 + 纯向量检索 + 单 Agent 自由调用工具 |
| Final    | 父子分块 + 混合检索 + 重排 + 状态机 + 规则引擎 |

| 指标        | Baseline | Final |
| --------- | -------- | ----- |
| 意图准确率     | 待测       | 待测    |
| Top-3 命中率 | 待测       | 待测    |
| 引用支持率     | 待测       | 待测    |
| 工具参数正确率   | 待测       | 待测    |
| 端到端解决率    | 待测       | 待测    |
| 转人工率      | 待测       | 待测    |
| P95 延迟    | 待测       | 待测    |

## 目录结构（规划）

```
aftersales-agent/
├── app/            # FastAPI 服务与 LangGraph 状态机
├── rag/            # 文档解析、分块、检索、重排
├── tools/          # 6 个售后工具与规则引擎
├── data/           # 合成政策文档与模拟订单库
├── eval/           # 评测集与回放脚本
├── ui/             # Streamlit 演示界面
└── README.md
```

## 说明

- 本项目为个人作品集项目，所有业务数据为自拟合成数据。
- 评测数字均来自 `eval/run_eval.py` 的真实输出。
