# Hi, I’m Sushma 👋

**I build agents and write the evals that tell me when they break.**

I’m an AI engineer working on tool-calling agents, retrieval, and evaluation with Python, LangGraph, and MCP. I’m especially interested in failures that look like successes at first: a valid-looking query plan that can’t run, or a retry that wastes time without changing the answer.

[Portfolio](https://sush06.github.io/) · [LinkedIn](https://www.linkedin.com/in/sushr06/) · [Medium](https://medium.com/@sushr06)

## Featured projects

### [PolyQuery](https://github.com/sush06/PolyQuery) · Query planning and execution

Turns plain-English questions into validated plans for SQL, graph traversal, or Python statistics. Fine-tuning a 4B model improved strict planning accuracy from **45% to 66.25%** on an 80-question evaluation, but only **14 of 80** cases returned the correct executed answer after fine-tuning. That gap is where the work gets interesting.

[Read the fine-tuning write-up](https://medium.com/@sushr06/building-polyquery-part-2-what-fine-tuning-a-4b-query-planner-actually-improved-1a5a00c40696) · [See the backend routing experiment](https://github.com/sush06/PolyQuery/blob/main/docs/physical-routing.md)

### [AgentEval](https://github.com/sush06/AgentEval) · Agent evaluation and regression debugging

Replays the same tasks across agent configurations and traces regressions to individual runs. In a synthetic PolyQuery replay, invalid plans were mislabeled as retryable provider errors. Fixing that removed **11 unnecessary retry attempts** without changing the outcomes.

[Watch the demo](https://github.com/sush06/AgentEval/blob/main/demo/agenteval-fixture-demo.webm) · [Read the case study](https://github.com/sush06/AgentEval/blob/main/docs/polyquery/findings.md)

### [vault-mcp](https://github.com/sush06/vault-mcp) · Local hybrid search

An MCP server that searches Markdown notes by exact terms or meaning. On **29 hand-labeled queries**, hybrid retrieval reached **100% Recall@3**, compared with **94.8%** for keyword search and **93.1%** for vector search.

[See the benchmark and how to run it](https://github.com/sush06/vault-mcp#vault-mcp)
