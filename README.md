# Sushma Ganapuram

**I build AI agents, then try to break them.**

I’m an AI engineer who builds production agents with Python and LangGraph. I like debugging the parts that look fine in a demo: a tool call that fails for one customer, a query plan that looks right but can’t run, or a memory lookup that slows down every turn.

[Portfolio](https://sush06.github.io/) · [LinkedIn](https://www.linkedin.com/in/sushr06/) · [Medium](https://medium.com/@sushr06)

## Start here: AgentEval

I built [AgentEval](https://github.com/sush06/AgentEval) to replay agent tasks and see exactly where behavior changes. In a synthetic PolyQuery replay, invalid plans were being retried as if the model server had failed. Fixing that distinction removed **11 unnecessary attempts without changing which tasks passed**.

[Watch the demo](https://github.com/sush06/AgentEval/blob/main/demo/agenteval-fixture-demo.webm) · [Read the case study](https://github.com/sush06/AgentEval/blob/main/docs/polyquery/findings.md)

## Other projects

**[PolyQuery](https://github.com/sush06/PolyQuery)** turns plain-English questions into validated plans for SQL, graphs, or Python statistics. Fine-tuning improved how the model wired steps together. Getting the plan right and getting the final answer right still turned out to be different problems. [Read what broke](https://medium.com/@sushr06/building-polyquery-part-2-what-fine-tuning-a-4b-query-planner-actually-improved-1a5a00c40696) · [See the backend routing experiment](https://github.com/sush06/PolyQuery/blob/main/docs/physical-routing.md)

**[vault-mcp](https://github.com/sush06/vault-mcp)** lets an MCP client search my notes by exact terms or meaning. My first eval was too easy: every search method scored perfectly. On a harder set of **29 hand-labeled queries**, hybrid search reached **100% Recall@3**, vs. **94.8%** for keyword search and **93.1%** for vector search.
