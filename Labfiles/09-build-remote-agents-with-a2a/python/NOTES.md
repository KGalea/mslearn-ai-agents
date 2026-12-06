# Notes: lab 09 A2A agents (`agent_definitions.py`, `agent_executor.py`, `a2a_server.py`, `routing_client.py`, `run_all.py`)

**Exercise:** [Instructions/Exercises/09-multi-remote-agents-with-a2a.md](../../../Instructions/Exercises/09-multi-remote-agents-with-a2a.md), *Connect to remote agents with A2A protocol* (blog-writing assistant)

**Code change on this branch:** the placeholders in `agent_definitions.py` (title agent, its skill and agent card), `a2a_server.py` (agent card and JSON-RPC routes), `agent_executor.py` (convert, run, complete) and `routing_client.py` (discover, connect, add as tool) are filled with the exercise code. The outline agent, `run_all.py` and `requirements.txt` ship complete.

> Microsoft rewrote this lab on 11 Nov 2026 (upstream `df5b56b`, *Update A2A lab*). The previous version (separate `title_agent/`, `outline_agent/`, `routing_agent/` packages on classic `azure-ai-agents` threads and runs) and its completed code are kept on the `backup/pre-rebase-2026-12-06` branch.

**Approach used in this lab:** **agent-to-agent (A2A)** on the **Microsoft Agent Framework**. The *title* and *outline* agents are Agent Framework `Agent`s backed by a `FoundryChatClient`. Each one runs as its own **A2A server** (`a2a_server.py --agent-type title|outline`) that publishes an **agent card**. The *routing* agent discovers them from their cards, wraps each remote agent as a **tool**, and lets the model decide which one to call.

**The other approach:**
- **MCP:** expose `generate_title` and `generate_outline` as **tools** on an MCP server. The caller stays in charge and the tools are stateless functions. A2A peers are agents with their own reasoning and task lifecycle.
- **In-process orchestration:** Agent Framework `SequentialBuilder` (lab 08), or a **Foundry workflow** (lab 06), when the agents don't need to be separately deployed services.
- **Hand-rolled router (the old version of this lab):** a classic Foundry agent whose only function tool is `send_message(agent_name, task)`, which builds a `SendMessageRequest` and calls `A2AClient.send_message` itself. `A2AAgent.as_tool()` now does that wiring for you.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same architecture, explained in more depth, is in Lab C's [NOTES.md](../../C-build-multi-agent-solutions-with-agent-framework/Python/NOTES.md) (C3).

---

## Agents and agent cards (`agent_definitions.py`)

| Call | Purpose |
|---|---|
| `FoundryChatClient(project_endpoint, model, credential=AzureCliCredential())` | Chat client for the model deployment in the Foundry project (created in `a2a_server.py`) |
| `Agent(client=client, name="TitleAgent", instructions=TITLE_INSTRUCTIONS)` | Model + instructions = an Agent Framework agent. No server-side agent resource is created. |
| `AgentSkill(id, name, description, tags, examples)` | Describes one thing the agent can do |
| `AgentCard(name, description, version, default_input_modes, default_output_modes, capabilities, supported_interfaces=[AgentInterface(url, protocol_binding="JSONRPC", protocol_version="1.0")], skills)` | The **discovery document**. The URL and protocol now live in `supported_interfaces` rather than a top-level `url`. |
| `AGENT_FACTORIES` / `AGENT_CARD_FACTORIES` | Lets one server script host either agent by `--agent-type` |

## A2A server (`a2a_server.py`)

| Call | Purpose |
|---|---|
| `DefaultRequestHandler(agent_executor=AgentFrameworkExecutor(AgentState(agent)), task_store=InMemoryTaskStore(), agent_card)` | JSON-RPC request handling plus task state |
| `*create_agent_card_routes(agent_card)` | Serves the card at `/.well-known/agent-card.json` |
| `*create_jsonrpc_routes(request_handler, "/")` | Receives A2A messages at `/` |
| `Starlette(routes=[...])` → `uvicorn.run(app, host, port)` | The HTTP server (plus a `/health` route that `run_all.py` polls) |

## Executor (`agent_executor.py`)

| Call | Purpose |
|---|---|
| `new_task_from_user_message(...)` → `TaskUpdater(event_queue, task.id, context_id)` → `submit()`, `start_work()` | Registers the A2A task and reports progress |
| `a2a_to_run(context.message, stream=True)` | Converts the A2A message into Agent Framework `messages` and `options` |
| `self.state.get_or_create_session(f"a2a:{tenant}:{context_id}")` | One Agent Framework session per A2A context, so follow-ups keep history |
| `agent.run(run["messages"], session=session, options=run["options"], stream=True)` | Runs the agent as a stream |
| `a2a_from_run(update)` → `updater.add_artifact(parts, artifact_id, append=...)` | Streams each update back as A2A **artifact** chunks |
| `updater.complete()` / `update_status(TASK_STATE_CANCELED or TASK_STATE_FAILED, ...)` | Final task state |

## Routing client (`routing_client.py`)

| Call | Purpose |
|---|---|
| `A2ACardResolver(httpx_client=http_client, base_url=url).get_agent_card()` | **Discover** each remote agent from its card |
| `stack.enter_async_context(A2AAgent(name, description, agent_card, url))` | A client for the remote agent that behaves like a local agent |
| `remote.as_tool()` → `Agent(..., tools=tools)` | The **router is itself an LLM agent** whose tools are the remote agents. The tool name and description come from the card, which is how the model picks one. |
| `routing_agent.create_session()` → `routing_agent.run(user_input, session=session)` | Multi-turn chat loop |

**Protocol (REST) equivalent:** `GET http://<agent>/.well-known/agent-card.json`, then `POST http://<agent>/` with a JSON-RPC 2.0 request whose method sends (or streams) a message.

🎯 *Build agents → "**Implement orchestrated multi-agent solutions**"*
🎯 *Plan and manage → "Design Azure infrastructure for AI apps and **agent-based solutions**"* (independently deployable agent services)
🎯 *Build agents → "Integrate agent tools, including APIs… and custom functions"* (remote agents as tools)
🎯 *Build agents → "Integrate monitoring into deployed agents, evaluate agent behavior, and perform **error analysis**"* (A2A task states, failed-task messages)

## References

- [A2A protocol](https://a2a-protocol.org/)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)