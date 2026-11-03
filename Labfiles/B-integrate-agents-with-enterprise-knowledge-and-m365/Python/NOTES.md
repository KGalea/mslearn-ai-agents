# Notes: Lab B, *Integrate agents with enterprise knowledge and Microsoft 365*

**Exercises:** [B-integrate-agents-with-enterprise-knowledge-and-m365](../../../Instructions/Consolidated/B-integrate-agents-with-enterprise-knowledge-and-m365.md). The tasks are [B1](../../../Instructions/Consolidated/B1-create-a-foundry-iq-knowledge-agent.md) Foundry IQ knowledge agent · [B2](../../../Instructions/Consolidated/B2-publish-to-microsoft-teams.md) Teams · [B3](../../../Instructions/Consolidated/B3-publish-to-microsoft-365-copilot.md) Microsoft 365 Copilot · [B4](../../../Instructions/Consolidated/B4-work-iq-workplace-intelligence.md) Work IQ.

**Code changes on this branch:** `knowledge_agent.py` now contains the finished code from [`../Solution/Python`](../Solution/Python). `knowledge_chat_app.py`, `workiq_lab.py` and `caldova_ui.py` were already complete. B2 and B3 are portal publishing tasks with no Python.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

## B1: `knowledge_agent.py` / `knowledge_chat_app.py` (Foundry IQ knowledge agent)

The agent is built in the portal. Its knowledge tool is a **Foundry IQ knowledge base** (Azure AI Search agentic retrieval over the Caldova docs in `data/`), exposed to the agent as an **MCP tool**. The client only invokes it.

| Call | Purpose | REST equivalent |
|---|---|---|
| `AIProjectClient(endpoint, credential=DefaultAzureCredential(...))` → `get_openai_client()` | Project and Responses clients (keyless) | Bearer token, scope `https://ai.azure.com/.default` |
| `project_client.agents.get(agent_name=...)` | Load the portal agent | `GET {project}/agents/{name}` |
| `openai_client.conversations.create(items=[])` / `conversations.items.create(...)` | Server-side memory and the user turn | `POST .../conversations`, `POST .../conversations/{id}/items` |
| `openai_client.responses.create(conversation=..., extra_body={"agent_reference": {...}}, input="")` | Run the agent on the conversation. `input=""` because the message was already added as an item. | `POST {project}/openai/v1/responses` |
| Approval loop on `mcp_approval_request` | Show `server_label`, `name` and `arguments`, ask yes/no, then post `{"type": "mcp_approval_response", "approval_request_id": ..., "approve": bool}` as a conversation item and call `responses.create` again. `knowledge_chat_app.py` auto-approves. | — |

**Agent + MCP (this lab) vs direct retrieval:** the direct equivalent is your own RAG chain. Call `SearchClient.search(search_text, vector_queries=[VectorizedQuery(...)], query_type="semantic")` (REST `POST {search}/indexes/{idx}/docs/search`), put the hits in a prompt, and call `responses.create(model=..., instructions=..., input=...)`. Foundry IQ adds **agentic retrieval**: the knowledge base plans sub-queries, runs them in parallel, re-ranks, and returns grounded content with references.

The agent can also be defined in code:
```python
from azure.ai.projects.models import PromptAgentDefinition, MCPTool
kb_tool = MCPTool(server_label="knowledge-base",
                  server_url=f"{search_endpoint}/knowledgebases/{kb_name}/mcp?api-version=2025-11-01-preview",
                  allowed_tools=["knowledge_base_retrieve"], require_approval="never",
                  project_connection_id=connection_name)
agent = project_client.agents.create_version(agent_name="caldova-knowledge-agent",
    definition=PromptAgentDefinition(model=model, instructions=instructions, tools=[kb_tool]))
```

🎯 *Build generative applications → "Implement **retrieval-augmented generation (RAG)** in an application"*
🎯 *Information extraction → "Configure semantic search, **hybrid search**, and vector search for grounding"* · *"Connect retrieval pipelines directly to workflows and **agent tools**"*
🎯 *Plan and manage → "Choose an appropriate **method for retrieval and indexing**"* · *"Choose appropriate memory, tool, and **knowledge integration services** for agent solutions"*
🎯 *Build agents → "…workflows with safeguards and **approval flow controls**"* · *Responsible AI → "…tool-access controls"*
🎯 *Responsible AI → "Implement auditing through trace logging, **provenance metadata**…"* (knowledge-base references in the answer)

## B2/B3: publish to Teams and Microsoft 365 Copilot (portal only)

The B1 agent is published as a **Microsoft 365 / Teams app** from the Foundry portal: it gets a bot registration and an app package, and the admin approves it. No code is involved. The programmatic alternative is to host the agent behind the **Microsoft 365 Agents SDK** or a Teams bot that calls `responses.create(... agent_reference ...)`.
🎯 *Plan and manage → "Choose appropriate **deployment options**"* · *"Configure model and **agent deployments**"*

## B4: `workiq_lab.py` (Work IQ, Microsoft 365 data)

| Call | Purpose |
|---|---|
| `subprocess.run(["workiq", "--version"])` | Checks that the **Work IQ CLI / MCP server** is installed. |
| `StdioServerParameters(...)` → `stdio_client` → `ClientSession.list_tools()` / `call_tool()` | Connects **locally** to Work IQ's MCP server over stdio (signed in as you, so Microsoft 365 permissions apply). |
| `FunctionTool(name=tool.name, description=tool.description, parameters=tool.inputSchema)` | Each Work IQ MCP tool becomes a Foundry **function tool**, so the model's calls come back to this script, which forwards them to the MCP session. |
| `project_client.agents.create_version("caldova-workplace-agent", PromptAgentDefinition(...))` | The workplace agent, with instructions about citations and privacy |
| `responses.create` → run each `function_call` through MCP → `FunctionCallOutput` → `responses.create` | The standard function-calling loop (see Lab A, A4) |

**Client-side MCP bridge (this lab) vs built-in tool:** Foundry also has a **Work IQ tool** (`WorkIQPreviewTool(project_connection_id=...)` in `azure-ai-projects`). It runs server-side under a project connection, so there's no local CLI, no stdio session and no function-call loop. The bridge pattern here works for **any** stdio MCP server.

🎯 *Build agents → "Integrate agent tools, including APIs, **knowledge stores**…"*
🎯 *Responsible AI → "Govern agent behavior with… **tool-access controls**"* (Work IQ respects the signed-in user's Microsoft 365 permissions; the instructions enforce privacy)
🎯 *Plan and manage → "Choose appropriate memory, tool, and knowledge integration services for agent solutions"*

## References

- [Connect a Foundry IQ knowledge base to an agent](https://learn.microsoft.com/azure/foundry/agents/how-to/foundry-iq-connect)
- [Work IQ tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/work-iq)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
