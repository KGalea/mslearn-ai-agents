# Notes: lab 09 A2A agents (`title_agent/`, `outline_agent/`, `routing_agent/`, `client.py`, `run_all.py`)

**Exercise:** [Instructions/Exercises/09-multi-remote-agents-with-a2a.md](../../../Instructions/Exercises/09-multi-remote-agents-with-a2a.md), *Connect to remote agents with the A2A protocol* (blog-writing assistant)

**Code change on this branch:** the placeholders in `title_agent/agent.py`, `title_agent/server.py`, `title_agent/agent_executor.py` and `routing_agent/agent.py` are filled with the exercise code. `outline_agent/` (the worked example), `client.py` and `run_all.py` were already complete.

**Approach used in this lab:** **agent-to-agent (A2A).** The *title* and *outline* agents each run as their own **A2A server** that publishes an **agent card**. A *routing* agent discovers them and delegates tasks over HTTP. Each agent is backed by a Foundry agent through `azure-ai-agents` (classic threads and runs).

**The other approach:**
- **MCP:** expose `generate_title` and `generate_outline` as **tools** on an MCP server. The caller stays in charge and the tools are stateless functions. A2A peers are agents with their own reasoning and task lifecycle.
- **In-process orchestration:** Agent Framework `SequentialBuilder` (lab 08), or a **Foundry workflow** (lab 06), when the agents don't need to be separately deployed services.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same architecture, explained in more depth, is in Lab C's [NOTES.md](../../C-build-multi-agent-solutions-with-agent-framework/Python/NOTES.md) (C3).

---

## Title agent: Foundry agent (`title_agent/agent.py`)

| Call | Purpose | REST equivalent |
|---|---|---|
| `AgentsClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential(exclude_environment_credential=True, exclude_managed_identity_credential=True))` | Classic Agent Service client | Bearer token |
| `client.create_agent(model, name="title-agent", instructions=...)` | Create the agent | `POST {project}/assistants` |
| `client.threads.create()` → `messages.create(thread_id, role=MessageRole.USER, content)` | A new thread for each request | `POST .../threads`, `POST .../threads/{id}/messages` |
| `client.runs.create_and_process(thread_id, agent_id)` | Run and **poll** until done; check `run.status == "failed"` and `run.last_error` | `POST .../threads/{id}/runs` + `GET .../runs/{rid}` |
| `client.messages.list(thread_id, order=ListSortOrder.DESCENDING)` → the latest `MessageRole.AGENT` text | Read the reply | `GET .../threads/{id}/messages` |

The newer Foundry equivalent is `AIProjectClient.agents.create_version(...)` plus `responses.create(... agent_reference ...)` with a Conversation (labs 01–04).

## A2A server (`title_agent/server.py`, `title_agent/agent_executor.py`)

| Call | Purpose |
|---|---|
| `AgentSkill(id, name, description, tags, examples)` | Describes what the agent can do |
| `AgentCard(name, description, url, version, default_input_modes, default_output_modes, capabilities, skills)` | The **discovery document** served at the well-known path |
| `create_foundry_agent_executor(agent_card)` → `AgentExecutor.execute(context, event_queue)` | `TaskUpdater(event_queue, task_id, context_id)`, then `submit()` and `start_work()`. `_process_request` calls `update_status(TaskState.working, message=...)`, runs the Foundry agent, posts each response, then calls `complete(...)` (or `failed(...)` on error). |
| `DefaultRequestHandler(agent_executor, task_store=InMemoryTaskStore())` | JSON-RPC request handling plus task state |
| `A2AStarletteApplication(agent_card, http_handler)` → mounted in Starlette → `uvicorn.run` | The HTTP server |

## Routing agent (`routing_agent/agent.py`)

| Call | Purpose |
|---|---|
| `A2ACardResolver(httpx_client, address).get_agent_card()` | **Discover** each remote agent from its card |
| `A2AClient(httpx_client, agent_card, url)` | One client per remote agent (`remote_agent_connections[name]`) |
| `send_message(agent_name, task)`: payload `{"message": {"role": "user", "parts": [{"kind": "text", "text": task}], "messageId": ...}}` → `SendMessageRequest(id, params=MessageSendParams.model_validate(payload))` → `await client.send_message(message_request=...)` | Delegate a task. The remote agent's reply comes back as task or message parts. |
| `AgentsClient.create_agent(..., tools=FunctionTool({self.send_message}).definitions)` | The **router is itself an LLM agent** whose only tool is `send_message`, so it decides which remote agent gets which sub-task. |

**Protocol (REST) equivalent:** `GET http://<agent>/.well-known/…` for the agent card, then `POST http://<agent>/` with `{"jsonrpc": "2.0", "id": ..., "method": "message/send", "params": {"message": {...}}}`.

🎯 *Build agents → "**Implement orchestrated multi-agent solutions**"*
🎯 *Plan and manage → "Design Azure infrastructure for AI apps and **agent-based solutions**"* (independently deployable agent services)
🎯 *Build agents → "Integrate agent tools, including APIs… and custom functions"* (`send_message` as a function tool)
🎯 *Build agents → "Integrate monitoring into deployed agents, evaluate agent behavior, and perform **error analysis**"* (A2A task states, `run.last_error`)

## References

- [A2A protocol](https://a2a-protocol.org/)
- [Foundry Agent Service (classic) threads and runs](https://learn.microsoft.com/azure/foundry-classic/agents/overview)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
