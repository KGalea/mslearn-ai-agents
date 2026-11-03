# Notes: Lab C, *Build multi-agent solutions with the Agent Framework*

**Exercises:** [C-build-multi-agent-solutions-with-agent-framework](../../../Instructions/Consolidated/C-build-multi-agent-solutions-with-agent-framework.md). The tasks are [C1](../../../Instructions/Consolidated/C1-create-an-agent-with-a-tool.md) agent with a tool · [C2](../../../Instructions/Consolidated/C2-orchestrate-multiple-agents.md) sequential orchestration · [C3](../../../Instructions/Consolidated/C3-connect-remote-agents-with-a2a.md) A2A remote agents · [C4](../../../Instructions/Consolidated/C4-classify-and-route-a-ticket.md) classify and route.

**Code changes on this branch:** `expense_agent.py`, `feedback_agents.py`, `ticket_triage.py`, `routing_agent/agent.py` and the three `title_agent/*.py` files now contain the finished code from [`../Solution/Python`](../Solution/Python). `requirements.txt` was left as is (`agent-framework-foundry==1.10.3`). The solution folder pins the `agent-framework==1.12.1` meta-package instead; both provide the imports used here.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

**Big picture:** these agents run **in your process** with the **Microsoft Agent Framework**. `FoundryChatClient` calls a model deployment in your Foundry project, but the agent, its tools and the orchestration live in Python, so there's no server-side agent unless you create one. The **other approach** is server-side Foundry prompt agents (Lab A) and **Foundry workflows** (lab 06), where orchestration is declared in Foundry and run there.

---

## C1: `expense_agent.py` (agent with a custom tool)

| Call | Key parameters and why |
|---|---|
| `FoundryChatClient(project_endpoint, model, credential=AzureCliCredential())` | Chat client for a Foundry model deployment (keyless through your `az login`). |
| `@tool(approval_mode="never_require")` on `submit_claim(to: Annotated[str, Field(description=...)], ...)` | The schema comes from the type hints and `Field` descriptions. `approval_mode="always_require"` would pause for human approval before the tool runs. |
| `Agent(client=client, name="ExpenseClaimAgent", instructions=..., tools=[submit_claim])` | Defines the agent locally |
| `session = agent.create_session()`; `await agent.run(prompt, session=session)` | `run()` does the whole loop: model → tool call → your function → model → final text. The **session** holds the conversation. |

**Foundry SDK equivalent:** `FunctionTool(...)` plus `create_version(PromptAgentDefinition(...))` and a manual `function_call` → `FunctionCallOutput` loop (see Lab A, A4). The REST equivalent is two `POST /openai/v1/responses` calls.
🎯 *Build agents → "Build agents that integrate retrieval, **function-calling**, and conversation memory"* · *"…tool schemas"*
🎯 *Build agents → "Build autonomous or semiautonomous workflows with safeguards and **approval flow controls**"* (`approval_mode`)

## C2: `feedback_agents.py` (sequential multi-agent orchestration)

| Call | Purpose |
|---|---|
| `chat_client.as_agent(name="summarizer" / "classifier" / "action", instructions=...)` | Three single-purpose agents on the same model |
| `SequentialBuilder(participants=[...], output_from="all").build()` | Pipeline: each agent receives the conversation so far and adds its output. `output_from="all"` returns every agent's messages. |
| `await workflow.run(text)` → `result.get_outputs()` → `msg.author_name`, `msg.text` | Run the pipeline and print each step |

Other orchestration patterns in `agent_framework.orchestrations` include concurrent, handoff, group chat and Magentic.
**Server-side equivalent:** a **Foundry workflow** (sequential agent nodes, designed in the portal or YAML) invoked with `responses.create(extra_body={"agent_reference": {"name": "<workflow>"}})`, as in lab 06.
🎯 *Build agents → "Implement **orchestrated multi-agent solutions**"*
🎯 *Build generative applications → "Design workflows, tool-augmented flows, and **multistep reasoning pipelines**"*
🎯 *Optimize → "Orchestrate multiple models, flows, or hybrid LLM and rules engines"*

## C3: `title_agent/`, `outline_agent/`, `routing_agent/`, `client.py`, `run_all.py` (A2A remote agents)

| Component | Calls |
|---|---|
| `title_agent/agent.py` | `AgentsClient(endpoint, credential)` (`azure-ai-agents`, classic threads/runs API) → `create_agent(model, name, instructions)` → `threads.create()` → `messages.create(thread_id, role=USER, content)` → `runs.create_and_process(thread_id, agent_id)` → `messages.list(order=DESCENDING)` |
| `title_agent/agent_executor.py` | An A2A `AgentExecutor`. `execute()` creates a `TaskUpdater`, then `submit()`, `start_work()`, `update_status(TaskState.working, message=...)` and `complete(...)`; it calls `failed(...)` on errors. |
| `title_agent/server.py` | `AgentSkill(...)`, then `AgentCard(name, description, url, skills, capabilities=AgentCapabilities())` (served from the server's well-known agent-card path, which `A2ACardResolver` fetches for **discovery**), then `DefaultRequestHandler(agent_executor, task_store=InMemoryTaskStore())`, then `A2AStarletteApplication(agent_card, http_handler)` and `uvicorn.run`. |
| `routing_agent/agent.py` | `A2ACardResolver(httpx_client, address).get_agent_card()` discovers the remote agents. `send_message(agent_name, task)` builds a `SendMessageRequest(params=MessageSendParams(message={role, parts:[{kind:"text", text}], messageId}))` and calls `A2AClient.send_message`. The router is an `AgentsClient` agent whose **function tool** is `send_message`, so the LLM decides which remote agent to call. |
| `run_all.py` / `client.py` | Start the three servers, then chat with the router over HTTP. |

**A2A vs MCP:** MCP connects an agent to **tools and data**, and the caller stays in control. A2A connects an agent to **other agents**, which are opaque peers with their own reasoning, tasks and streaming status. A remote A2A agent could itself use MCP tools.
**REST/protocol equivalent:** A2A is JSON-RPC over HTTP. `GET` the agent card from the server's `/.well-known/` path, then `POST /` with `{"jsonrpc": "2.0", "method": "message/send", "params": {"message": {...}}}`.
🎯 *Build agents → "**Implement orchestrated multi-agent solutions**"*
🎯 *Plan and manage → "Design Azure infrastructure for AI apps and **agent-based solutions**"*
🎯 *Build agents → "Integrate **monitoring** into deployed agents, evaluate agent behavior, and perform **error analysis**"* (task states make failures visible)

## C4: `ticket_triage.py` (structured output → code-based routing)

| Step | Detail |
|---|---|
| Instructions | Demand **strict JSON** `{"reported_issue", "category": "Billing|Equipment|General", "confidence": 0..1}` with explicit category rules |
| `agent.run(ticket, session=agent.create_session())` | A fresh session per ticket, so tickets don't leak context into each other |
| `parse_classification()` | Strips stray markdown fences, `json.loads`, and validates the result |
| Routing (`route_ticket`) | `confidence < CONFIDENCE_THRESHOLD (0.6)` → ask the requester for more detail. Billing → escalate to procurement. Equipment → automatic troubleshooting plus a maintenance job. General → help-center reply. Unknown category → manual review. |

**More robust option:** enforce the schema rather than prompting for it. Agent Framework supports `response_format=<Pydantic model>`; the Responses API supports `text={"format": {"type": "json_schema", "schema": ..., "strict": True}}`.
🎯 *Text analysis → "Implement solutions to extract entities, topics, summaries, and **structured JSON outputs**…"*
🎯 *Optimize → "Orchestrate multiple models, flows, or **hybrid LLM and rules engines**"* (LLM classification plus a code threshold)
🎯 *Responsible AI → "…**approval workflows**"* (low-confidence and unrecognized tickets are held back from automatic handling)

## References

- [Microsoft Agent Framework overview](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
- [Agent Framework orchestrations](https://learn.microsoft.com/agent-framework/user-guide/workflows/orchestrations/overview)
- [A2A protocol](https://a2a-protocol.org/)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
