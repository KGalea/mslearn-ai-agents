# Notes: `agent_client.py`

**Exercise:** [Instructions/Exercises/04-integrate-agent-with-foundry-iq.md](../../../Instructions/Exercises/04-integrate-agent-with-foundry-iq.md), *Integrate an AI agent with Foundry IQ* (Contoso outdoor products)

**Code change on this branch:** both TODO sections are filled with the exercise code: connect, get the agent, create a conversation, then send messages with the MCP approval loop.

**Approach used in this lab:** **agent + MCP.** In the portal you create a **Foundry IQ knowledge base** over the product PDFs in [`../data`](../data) (Azure AI Search agentic retrieval) and attach it to an agent. Foundry IQ is exposed to the agent as an **MCP tool** (`knowledge_base_retrieve`). The Python client invokes the agent and handles tool approvals.

**The other approach:** **direct RAG.** Query Azure AI Search yourself (`SearchClient.search` with hybrid or semantic options; REST `POST {search}/indexes/{idx}/docs/search`) or call the knowledge base's retrieve API, then pass the results to `responses.create(model=..., instructions=..., input=...)`. See mslearn-ai-information-extraction lab 05 for a hand-built version.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same pattern, explained in more depth, is in Lab B's [NOTES.md](../../B-integrate-agents-with-enterprise-knowledge-and-m365/Python/NOTES.md) (B1).

---

| Call | Purpose and key parameters | REST equivalent |
|---|---|---|
| `DefaultAzureCredential(exclude_environment_credential=True, exclude_managed_identity_credential=True)` | Skip those credential sources so the lab uses your `az login` (avoids stale environment variables or a managed-identity timeout on lab VMs) | — |
| `AIProjectClient(credential, endpoint)` → `get_openai_client()` | Project and Responses clients | Bearer `https://ai.azure.com/.default` |
| `project_client.agents.get(agent_name=...)` | Load the portal agent | `GET {project}/agents/{name}` |
| `openai_client.conversations.create(items=[])` | Service-side conversation | `POST .../conversations` |
| `conversations.items.create(conversation_id, items=[{"type": "message", "role": "user", ...}])` | Add the user's turn. (The script also keeps a local `conversation_history` list for its `history` command; the model itself uses the server-side conversation.) | `POST .../conversations/{id}/items` |
| `responses.create(conversation, extra_body={"agent_reference": ...}, input="")` | Run the agent | `POST .../openai/v1/responses` |
| Loop while `response.output` has **`mcp_approval_request`** items | Show `server_label`, the tool `name` and its `arguments`; ask yes/no; post `{"type": "mcp_approval_response", "approval_request_id": ..., "approve": bool}` as conversation items; call `responses.create` again. Handles zero, one or many requests per turn. | — |

🎯 *Build generative applications → "Implement **retrieval-augmented generation (RAG)** in an application"*
🎯 *Information extraction → "Connect retrieval pipelines directly to workflows and **agent tools**"* · *"Configure semantic search, hybrid search, and vector search for grounding"*
🎯 *Plan and manage → "Choose an appropriate **method for retrieval and indexing**"* · *"Choose appropriate… **knowledge integration services** for agent solutions"*
🎯 *Build agents → "…workflows with safeguards and **approval flow controls**"* · *Responsible AI → "…tool-access controls"*
🎯 *Responsible AI → "…**provenance metadata**…"* (knowledge-base references and citations in answers)

## References

- [Connect a Foundry IQ knowledge base to an agent](https://learn.microsoft.com/azure/foundry/agents/how-to/foundry-iq-connect)
- [Agentic retrieval in Azure AI Search](https://learn.microsoft.com/azure/search/agentic-retrieval-overview)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
