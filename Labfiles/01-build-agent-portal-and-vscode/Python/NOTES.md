# Notes: `agent_with_functions.py`

**Exercise:** [Instructions/Exercises/01-build-agent-portal-and-vscode.md](../../../Instructions/Exercises/01-build-agent-portal-and-vscode.md), *Build AI agents with portal and VS Code*

**Code change on this branch:** the file shipped **empty**, because the exercise gives the whole program in one block. It now contains that code.

**Approach used in this lab:** build the `it-support-agent` in the **Foundry portal** (instructions, **File Search** over `IT_Policy.txt`, **Code Interpreter** over `system_performance.csv`), then call it **by name** from Python. That's an agent with **built-in tools**.

**The other approach:** do it all in code with no portal agent. Upload the file to a vector store and call `responses.create(model=..., tools=[{"type": "file_search", ...}, {"type": "code_interpreter", ...}])` directly, as in mslearn-ai-studio's tools lab. Or define the same agent in code with `create_version(PromptAgentDefinition(tools=[FileSearchTool(...), CodeInterpreterTool()]))`.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same client pattern, explained in more depth, is in Lab A's [NOTES.md](../../A-build-and-extend-ai-agents/Python/NOTES.md) (A1/A3).

---

| Call | Purpose and key parameters | REST equivalent |
|---|---|---|
| `AIProjectClient(credential=DefaultAzureCredential(), endpoint=PROJECT_ENDPOINT)` | Project client, keyless | Bearer token (`https://ai.azure.com/.default`) |
| `project_client.get_openai_client()` | OpenAI client on `{project}/openai/v1` | — |
| `project_client.agents.get(agent_name=AGENT_NAME)` | Load the portal agent | `GET {project}/agents/{name}` |
| `openai_client.conversations.create(items=[])` | Server-side conversation (memory across turns) | `POST .../openai/v1/conversations` |
| `openai_client.conversations.items.create(conversation_id, items=[{"type": "message", "role": "user", "content": ...}])` | Add the user's turn | `POST .../conversations/{id}/items` |
| `openai_client.responses.create(conversation=..., extra_body={"agent_reference": {"name": agent.name, "type": "agent_reference"}}, input="")` | Run the agent over the conversation. `input=""` because the turn is already an item. | `POST .../openai/v1/responses` |
| Parse `response.output`: `message` → `output_text` + **`container_file_citation`** annotations; `image` items | The text answer, plus files and charts that Code Interpreter created in its sandbox **container** | — |
| `openai_client.containers.files.content.retrieve(file_id, container_id)` | Download a generated file and save it to `agent_outputs/` | `GET .../containers/{cid}/files/{fid}/content` |

🎯 *Plan and manage → "Configure an application to connect to a Foundry project"* · *"…**keyless credentials**…"*
🎯 *Build agents → "Define agent roles, goals, **conversation-tracking approach**, and tool schemas"*
🎯 *Build generative applications → "Implement **RAG** in an application"* (File Search)
🎯 *Build agents → "Integrate agent tools, including… knowledge stores… and custom functions"* (Code Interpreter)
🎯 *Responsible AI → "…**provenance metadata**…"* (file citations)

**Agent + MCP angle:** the agent's knowledge could come from an **MCP** knowledge base (Foundry IQ, lab 04) instead of File Search, and the data analysis from a remote MCP tool instead of Code Interpreter. The client code above wouldn't change, because tools live in the agent definition.

## References

- [File search tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/file-search)
- [Code interpreter tool](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/code-interpreter)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
