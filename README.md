# Koushik Reddy Vayalpati

I build backend systems for AI applications. My recent projects cover asynchronous evaluation, model routing, and read-only tools with human approval.

## Featured projects

### [AgentCode](https://github.com/koushikreddyvayalpati/AgentCode) · AI interview practice and evaluation

An interview practice app for applied AI engineers. I built the submission queue, streaming feedback, and interview persistence. The queue can recover interrupted work, and PostgreSQL leases keep an expired interview request from overwriting a newer turn.

[Architecture and local checks](https://github.com/koushikreddyvayalpati/AgentCode#how-an-evaluation-gets-back-to-the-browser) · [Submission integration tests](https://github.com/koushikreddyvayalpati/AgentCode/blob/main/backend/internal/submissions/e2e_test.go)

### [TokenPilot Router](https://github.com/koushikreddyvayalpati/tokenpilot-router) · Confidence-based model routing

A model router that tries deterministic or local answers first and escalates to a larger model when confidence is low. It includes response caching and an evaluation harness for testing routing decisions.

### [LangGraph SQL Analyst](https://github.com/koushikreddyvayalpati/langgraph-sql-analyst) · Read-only data assistant

A natural-language data assistant that validates generated SQL and runs it through a read-only connection. Riskier read queries pause for human approval, and interrupted requests can resume on the same thread.

### [SAP FI-CA MCP](https://github.com/koushikreddyvayalpati/FICA_AGENT_AND_MCP) · Authorized access to SAP account data

A read-only MCP integration for SAP contract-account data. The repository includes a local demo with synthetic records that exercises tool calls, JWT verification, and account authorization without SAP credentials.

## Earlier work

### TruStudSel · Student marketplace app and API

I built a student marketplace with a React Native client and an API for listings, image uploads, and wishlists. [Mobile app](https://github.com/koushikreddyvayalpati/TruStudSel) · [Backend](https://github.com/koushikreddyvayalpati/TruStudSelBackend)

## Contact

[Email](mailto:koushikreddyvayalpati@gmail.com)
