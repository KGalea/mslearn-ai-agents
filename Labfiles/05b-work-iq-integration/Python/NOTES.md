# Notes: `workiq_lab.py`

**Exercise:** [Instructions/Exercises/05b-work-iq-integration.md](../../../Instructions/Exercises/05b-work-iq-integration.md), *Integrate Work IQ with AI agents*

**Code change on this branch:** none. The file ships complete; the exercise asks you to run it and explore its scenarios.

**Approach used in this lab:** a **client-side MCP bridge.** The script launches the **Work IQ MCP server** locally over stdio (it reads *your* Microsoft 365 email, meetings, Teams and files, with your permissions), lists its tools, and registers each one with a Foundry prompt agent as a **function tool**. When the model calls one, the script forwards the call to the MCP session.

**The other approach:** the built-in **Work IQ tool** in Foundry, `WorkIQPreviewTool(project_connection_id=...)` in `azure-ai-projects`. It runs server-side through a project connection: no local CLI, no stdio session, and no function-call loop in your code.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same script appears, rebranded for Caldova, in Lab B, and its [NOTES.md](../../B-integrate-agents-with-enterprise-knowledge-and-m365/Python/NOTES.md) (B4) covers it as well.

---

| Step | Calls | REST/protocol equivalent |
|---|---|---|
| Validate | `subprocess.run(["workiq", "--version"])` | — |
| Connect | `AIProjectClient(endpoint, DefaultAzureCredential())` → `get_openai_client()`; `StdioServerParameters(...)` for the Work IQ MCP server | Bearer token |
| Discover tools | `ClientSession.initialize()` → `list_tools()` (each with `name`, `description`, `inputSchema`) | MCP `tools/list` (JSON-RPC over stdio) |
| Register tools | `FunctionTool(name=tool.name, description=tool.description, parameters=tool.inputSchema)` | `{"type": "function", ...}` |
| Create the agent | `agents.create_version(agent_name=..., definition=PromptAgentDefinition(model, instructions=<cite sources, respect privacy…>, tools=workiq_tools))` | `POST {project}/agents/{name}/versions` |
| Run a query | `responses.create(..., extra_body={"agent_reference": ...})` → for each `function_call`: `session.call_tool(name, args)` → `FunctionCallOutput(call_id, output)` → `responses.create(...)` | `POST .../responses` ×2; MCP `tools/call` |
| Scenarios | 1 meeting prep · 2 project status · 3 action items · 4 **Work IQ + Foundry IQ combined** (workplace signals plus the knowledge base) | — |

**Asynchronous detail:** the MCP SDK is async, while the Foundry calls here are sync, so `_get_workiq_tools` and `_call_workiq_tool` wrap each MCP operation in `asyncio.run(...)`.

🎯 *Build agents → "Integrate agent tools, including APIs, **knowledge stores**, search…"*
🎯 *Plan and manage → "Choose appropriate memory, tool, and **knowledge integration services** for agent solutions"* (Work IQ for workplace data vs Foundry IQ for documents; bridge vs built-in tool)
🎯 *Responsible AI → "Govern agent behavior with… **tool-access controls**"* (Microsoft 365 data is scoped to the signed-in user, and the instructions require citations and privacy)
🎯 *Build agents → "Build agents that integrate retrieval, **function-calling**, and conversation memory"*

## References

- [Work IQ tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/work-iq)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
