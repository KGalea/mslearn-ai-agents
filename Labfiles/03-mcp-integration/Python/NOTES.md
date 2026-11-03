# Notes: `agent.py`, `server.py` and `client.py`

**Exercise:** [Instructions/Exercises/03-mcp-integration.md](../../../Instructions/Exercises/03-mcp-integration.md), *Connect AI agents to tools using Model Context Protocol (MCP)*

**Code change on this branch:** all three files' placeholders are filled with the exercise code, including the `@mcp.tool()` decorators in `server.py`.

This lab shows **both MCP patterns** side by side:

| | `agent.py`: **remote** MCP, run by Foundry | `server.py` + `client.py`: **local** MCP, run by your app |
|---|---|---|
| Server | Microsoft Learn MCP (`https://learn.microsoft.com/api/mcp`) | Your `FastMCP("Inventory")` over **stdio** |
| Who calls the server | **Foundry Agent Service** | **Your client process** (`mcp` SDK `ClientSession`) |
| What the agent sees | An `MCPTool` | Plain **`FunctionTool`s** (one per MCP tool) |
| Approvals | `require_approval="always"` → `mcp_approval_request` items | n/a (your code decides) |

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). More depth is in Lab A's [NOTES.md](../../A-build-and-extend-ai-agents/Python/NOTES.md) (A2 and A5).

---

## `agent.py`: remote MCP server

| Call | Purpose and key parameters | REST equivalent |
|---|---|---|
| `MCPTool(server_label="api-specs", server_url="https://learn.microsoft.com/api/mcp", require_approval="always")` | Attach a remote MCP server. Also available: `allowed_tools=[...]` (allowlist) and `project_connection_id` (auth headers stored in Foundry). | `{"type": "mcp", "server_label": ..., "server_url": ..., "require_approval": "always"}` |
| `agents.create_version(agent_name="MyAgent", definition=PromptAgentDefinition(model, instructions, tools=[mcp_tool]))` | Agent with the MCP tool | `POST .../agents/MyAgent/versions` |
| `conversations.create()`, then `responses.create(conversation, input=..., extra_body={"agent_reference": ...})` | First turn. Output contains `mcp_list_tools`, then **`mcp_approval_request`** items. | `POST .../responses` |
| `McpApprovalResponse(type="mcp_approval_response", approve=True, approval_request_id=item.id)`, then `responses.create(input=[...], previous_response_id=response.id, ...)` | Approve (here automatically, but **only** for `server_label == "api-specs"`). It loops because each tool call can need its own approval. | `{"type": "mcp_approval_response", ...}` in `input` |
| `agents.delete_version(...)` | Clean up | `DELETE ...` |

**Direct alternative:** no agent. Query the Learn search API yourself, or open your own MCP client session to the Learn server, as `client.py` does for the local server.

🎯 *Build agents → "Build autonomous or semiautonomous workflows with safeguards and **approval flow controls**"*
🎯 *Responsible AI → "Govern agent behavior with **oversight modes**, constraints, and **tool-access controls**"*

## `server.py`: build an MCP server

| Call | Purpose |
|---|---|
| `FastMCP(name="Inventory")` | MCP server instance (the standalone `fastmcp` package) |
| `@mcp.tool()` on `get_inventory_levels()` / `get_weekly_sales()` | Register functions as MCP tools. The name, docstring and type hints become the tool schema. |
| `mcp.run(show_banner=False)` | Serve over **stdio** (the default). `mcp.run(transport="http", ...)` would serve **streamable HTTP**, which is what a Foundry `MCPTool` needs. |

## `client.py`: MCP client that bridges tools into an agent

| Call | Purpose |
|---|---|
| `StdioServerParameters(command="python", args=["server.py"])` → `stdio_client(...)` → `ClientSession(stdio, write)` → `session.initialize()` | Launch the server as a subprocess and open an MCP session |
| `session.list_tools()` | Discover the tools (`name`, `description`, `inputSchema`) |
| `make_tool_func(name)` → `session.call_tool(name, kwargs)` | A Python wrapper per tool |
| `FunctionTool(name=tool.name, description=tool.description, parameters={...}, strict=True)` | Expose each MCP tool to the agent as a function. (Here the parameters are empty because neither tool takes arguments; in general, pass `tool.inputSchema`.) |
| `agents.create_version("inventory-agent", ...)`, then the `function_call` → `call_tool` → `FunctionCallOutput` loop | Standard function calling (see lab 02) |

🎯 *Build agents → "Integrate agent tools, including **APIs**… and custom functions"*
🎯 *Plan and manage → "Choose appropriate memory, **tool**, and knowledge integration services for agent solutions"* (remote MCPTool vs local bridge vs function tools)

## References

- [Connect agents to MCP servers](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/model-context-protocol)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
