# DSPy 从 0 到精通（中文 Jupyter 教程）

一份可直接运行的中文 DSPy 教程，基于 **DSPy 3.x**（按 `dspy==3.5.0` 核对 API），以虚构电商「云帆商城」客服 AI 为贯穿案例。

📓 教程文件：[`dspy_tutorial_zh.ipynb`](dspy_tutorial_zh.ipynb)

## 内容

| 阶段 | 章节 |
|---|---|
| 🌱 入门 | 0 DSPy 思想 · 1 安装与配置 LM · 2 Signature · 3 内置 Module |
| 🌿 进阶 | 4 自定义 Module · 5 RAG · 6 工具调用与 ReAct |
| 🌳 核心 | 7 数据 Example · 8 评估 Metric · 9 优化器（LabeledFewShot / BootstrapFewShot / MIPROv2 / GEPA） |
| 🚀 精通 | 10 保存加载 · 11 Adapter / 多轮 / 多模态 / Refine / 批处理 / 异步 / 流式 / 用量追踪 · 12 生产实践 · 13 方法论总结 |
| 🏆 实战 | 14 可优化的客服智能体（分类 + RAG + 工具 + GEPA） |

## 快速开始

```bash
pip install -U "dspy[optuna]" numpy pandas jupyter
jupyter notebook dspy_tutorial_zh.ipynb
```

设置以下任一环境变量即可自动选择模型：`OPENAI_API_KEY`、`DEEPSEEK_API_KEY`、`ANTHROPIC_API_KEY`、`DASHSCOPE_API_KEY`；
都没有时会使用本地 Ollama（可用 `OLLAMA_MODEL` 指定模型，默认 `qwen2.5:7b`）。

> 第 9、14 章的优化器会产生较多 LLM 调用，建议先用便宜模型或本地模型试跑。
