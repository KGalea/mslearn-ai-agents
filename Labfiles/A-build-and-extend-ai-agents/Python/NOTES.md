# Notes: Lab A, *Build and extend AI agents* (Caldova supply chain assistant)

**Exercises:** [A-build-and-extend-ai-agents](../../../Instructions/Consolidated/A-build-and-extend-ai-agents.md). The tasks are [A1](../../../Instructions/Consolidated/A1-create-and-ground-an-agent.md) portal agent · [A2](../../../Instructions/Consolidated/A2-connect-a-remote-mcp-server.md) remote MCP · [A3](../../../Instructions/Consolidated/A3-call-your-agent-from-a-client-app.md) client app · [A4](../../../Instructions/Consolidated/A4-add-custom-function-tools.md) function tools · [A5](../../../Instructions/Consolidated/A5-capstone-build-your-own-mcp-server.md) your own MCP server · [A6](../../../Instructions/Consolidated/A6-promote-your-assistant-to-a-hosted-agent.md) hosted agent.

**Code changes on this branch:** the starter files that learners complete (`remote_mcp_agent.py`, `functions_agent.py`, `server.py`, `client.py` and `hosted_agent/main.py`) now contain the finished code from [`../Solution/Python`](../Solution/Python). The other files were already complete.

This lab shows **both sides of every comparison** in one scenario:

| Capability | Foundry SDK, server-side agent (`azure-ai-projects`) | Microsoft Agent Framework, client-side (`agent-framework`) |
|---|---|---|
| Function tools | `functions_agent.py` (hand-written `FunctionTool` JSON schema, manual call loop) | `functions_agent_maf.py` (`@tool` decorator, `agent.run()` loops for you) |
| Local MCP server | `client.py` (hand-wired `mcp` stdio session → `FunctionTool`s) | `client_maf.py` (`MCPStdioTool` does the wiring) |
| Remote MCP server | `remote_mcp_agent.py` (`MCPTool` run by Foundry, with approvals) | — |
| Hosting | Prompt agent (`PromptAgentDefinition`) | Hosted agent: your container (`hosted_agent/main.py`) |

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

## Common calls (every Foundry SDK file)

| Call | Purpose | REST equivalent |
|---|---|---|
| `AIProjectClient(endpoint=PROJECT_ENDPOINT, credential=DefaultAzureCredential())` | Connect to the **project** (`https://<res>.services.ai.azure.com/api/projects/<proj>`) with keyless Entra ID. Needs the **Foundry User** role. | `Authorization: Bearer` (scope `https://ai.azure.com/.default`) |
| `project_client.get_openai_client()` | An `OpenAI` client bound to `{project}/openai/v1`, for Responses, Conversations, Files and so on | — |
| `project_client.agents.get(agent_name=...)` | Load an agent defined in the portal (A1/A3) | `GET {project}/agents/{name}` |
| `project_client.agents.create_version(agent_name, definition=PromptAgentDefinition(model, instructions, tools))` | Create or version an agent **in code**. A new version is added each time. | `POST {project}/agents/{name}/versions` |
| `openai_client.conversations.create(items=[])` | Server-side, durable conversation memory | `POST {project}/openai/v1/conversations` |
| `openai_client.conversations.items.create(conversation_id, items=[{"type":"message","role":"user","content":...}])` | Append the user turn to the conversation | `POST .../conversations/{id}/items` |
| `openai_client.responses.create(conversation=..., input=..., extra_body={"agent_reference": {"name":..., "type":"agent_reference"}})` | **Run the agent**: model, instructions and tools come from the agent definition | `POST {project}/openai/v1/responses` |
| `project_client.agents.delete_version(agent_name, agent_version)` | Clean up | `DELETE .../agents/{name}/versions/{v}` |

🎯 *Plan and manage → "**Configure an application to connect to a Foundry project**"* · *"Configure model and **agent deployments**"*
🎯 *Manage, monitor, and secure → "…managed identity… **keyless credentials**, and role policies"*
🎯 *Build agents → "Define agent roles, goals, **conversation-tracking approach**, and tool schemas"* (Conversations versus `previous_response_id`)

---

## A1/A3: `agent_with_functions.py` (client for the portal agent)

The portal agent has **File Search** (`Supply_Chain_Policy.txt`) and **Code Interpreter** (`weekly_output.csv`). The client:
- reads `response.output` items, including `message` items whose `output_text` carries **`container_file_citation`** annotations;
- downloads generated files with `openai_client.containers.files.content.retrieve(file_id, container_id)` (REST `GET .../containers/{cid}/files/{fid}/content`) and replaces citations with local paths;
- saves `image` items (charts) from base64.

🎯 *Build generative applications → "Implement RAG in an application"* (File Search) · *Build agents → "Integrate agent tools, including… knowledge stores…"*
🎯 *Responsible AI → "Implement auditing through trace logging, **provenance metadata**…"* (citations)

## A2: `remote_mcp_agent.py` (remote MCP server, Foundry runs the tool)

| Call | Key parameters |
|---|---|
| `MCPTool(server_label="api-specs", server_url="https://learn.microsoft.com/api/mcp", require_approval="always")` | Foundry calls the **remote** Microsoft Learn MCP server. Also available: `allowed_tools=[...]`, `project_connection_id` (auth headers kept in Foundry), and `require_approval` as `"never"`, `{"never": [...]}` or `{"always": [...]}`. |
| Approval loop | For each `item.type == "mcp_approval_request"`, reply with `McpApprovalResponse(type="mcp_approval_response", approve=True, approval_request_id=item.id)` in a follow-up `responses.create(input=[...], previous_response_id=response.id, ...)`. It loops because one turn can need several approvals. |

**Direct alternative:** call the Learn search REST API yourself, or open your own MCP client session (as in `client.py`).
🎯 *Build agents → "Build autonomous or semiautonomous workflows with safeguards and **approval flow controls**"*
🎯 *Responsible AI → "Govern agent behavior with **oversight modes**, constraints, and **tool-access controls**"*

## A4: `functions_agent.py` vs `functions_agent_maf.py` (custom function tools)

| | `functions_agent.py` (Foundry SDK) | `functions_agent_maf.py` (Agent Framework) |
|---|---|---|
| Tool schema | `FunctionTool(name, description, parameters={JSON Schema}, strict=True)`, hand-written. `strict=True` requires `additionalProperties: false` and every property listed in `required`. | `@tool(approval_mode="never_require")` with `Annotated[str, Field(description=...)]`, so the schema is generated from the signature |
| Who runs the function | **Your app.** Loop over `response.output`; for `item.type == "function_call"`, run `functions.<name>(**json.loads(item.arguments))` and send back `FunctionCallOutput(type="function_call_output", call_id=item.call_id, output=result)` in a second `responses.create`. | Your app, but `agent.run()` does the whole loop |
| Agent location | Server-side prompt agent (versioned, visible in the portal) | In-process `Agent(client=FoundryChatClient(...))` that calls the model |

**REST equivalent of the tool loop:** `POST /responses` (gets back `function_call` items) → `POST /responses` with `input=[{"type": "function_call_output", "call_id": ..., "output": ...}]`.
🎯 *Build agents → "Build agents that integrate retrieval, **function-calling**, and conversation memory"* · *"…tool schemas"* · *"Integrate agent tools, including… **custom functions**"*

## A5: `server.py` + `client.py` / `client_maf.py` (build your own MCP server)

| File | Calls |
|---|---|
| `server.py` | `FastMCP(name="Inventory")`, then `@mcp.tool()` on `get_inventory_levels` and `get_weekly_sales` (the docstring becomes the tool description), then `mcp.run()` (**stdio** transport) |
| `client.py` | `StdioServerParameters(command="python", args=["server.py"])` → `stdio_client(...)` → `ClientSession(...).initialize()` → `session.list_tools()`. Each MCP tool is wrapped as a `FunctionTool` alongside the A4 tools, and a `function_call` is routed to `session.call_tool(name, args)`. |
| `client_maf.py` | `MCPStdioTool(name="Inventory", command="python", args=["server.py"])` passed to `agent.run(..., tools=mcp_tool)`. That's the same thing in a few lines. |

**Local stdio MCP (this task) vs remote MCP (A2):** with stdio, **your process** runs and calls the server, so Foundry never sees it, and the agent only sees `FunctionTool`s. To let Foundry call it directly as an `MCPTool`, host the server over **streamable HTTP** (for example, on Azure Functions or Container Apps) and point `server_url` at it.
🎯 *Build agents → "Integrate agent tools, including **APIs**…"* · *Plan and manage → "Choose appropriate memory, **tool**, and knowledge integration services"*

## A6: `hosted_agent/main.py` (hosted agent)

| Call | Purpose |
|---|---|
| `ResponsesAgentServerHost(options=ResponsesServerOptions(default_fetch_history_count=20))` | From `azure-ai-agentserver-responses`. It provides the HTTP server that speaks the **Responses protocol**, plus health checks and **conversation history**, so you only write the handler. |
| Handler: `context.get_input_text()`, `context.get_history()` | The user's turn and the earlier turns |
| `AIProjectClient(...).get_openai_client().responses.create(model, instructions=_SYSTEM_PROMPT, input=input_items, store=False)` | Forward the turn to a model deployment. `store=False` because the host keeps the history. |
| `TextResponse(context, request, text=...)` | Return the reply |
| `azd ai agent run` / `azd deploy` | Run it locally, then deploy the container to Foundry Agent Service |

**Prompt agent vs hosted agent:** a prompt agent is declarative (model, instructions and tools in Foundry, with no code to host). A hosted agent is **your code in a Foundry-managed container**, for custom logic, any framework (Agent Framework, LangGraph…) or custom tools, while still being invoked through the same `agent_reference` Responses call.
🎯 *Plan and manage → "Design Azure infrastructure for AI apps and agent-based solutions"* · *"Choose appropriate **deployment options**"* · *"Integrate Foundry projects with **CI/CD** pipelines"* (`azd`)

## References

- [Foundry Agent Service: tools overview](https://learn.microsoft.com/azure/foundry/agents/concepts/tool-catalog)
- [Connect agents to MCP servers](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
