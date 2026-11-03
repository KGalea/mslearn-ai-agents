# Notes: `agent.py` and `functions.py`

**Exercise:** [Instructions/Exercises/02-agent-custom-tools.md](../../../Instructions/Exercises/02-agent-custom-tools.md), *Use custom functions in an agent* (astronomy observations)

**Code change on this branch:** the placeholders in both files are filled with the exercise code (`next_visible_event` in `functions.py`; client, tools, agent and function-call loop in `agent.py`).

**Approach used in this lab:** a **Foundry prompt agent** with three **function tools**. The model decides which function to call, and **your app runs it** and returns the result.

**The other approach:** expose the same functions as an **MCP server** (lab 03) or an **OpenAPI tool**, so the tool runs somewhere other than this script. Or use the **Agent Framework** `@tool` decorator, which generates the schema and runs the loop for you (Lab A, `functions_agent_maf.py`). Without an agent at all, call `responses.create(model=..., tools=[{"type": "function", ...}])` directly, which is the same loop.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). More depth is in Lab A's [NOTES.md](../../A-build-and-extend-ai-agents/Python/NOTES.md) (A4).

---

| Call | Purpose and key parameters | REST equivalent |
|---|---|---|
| `with (DefaultAzureCredential() as credential, AIProjectClient(endpoint, credential) as project_client, project_client.get_openai_client() as openai_client):` | All three clients as context managers, so they're closed on exit | — |
| `FunctionTool(name, description, parameters={JSON Schema}, strict=True)` ×3 | Tool schemas for `next_visible_event(location)`, `calculate_observation_cost(telescope_tier, hours, priority)` and `generate_observation_report(...)`. **`strict=True`** forces arguments to match the schema exactly, which needs `additionalProperties: false` and every property in `required`. The `description` fields steer when the model calls each tool. | Body `{"type": "function", "name": ..., "parameters": {...}, "strict": true}` |
| `project_client.agents.create_version(agent_name="astronomy-agent", definition=PromptAgentDefinition(model, instructions, tools=[...]))` | Creates the agent in code | `POST {project}/agents/astronomy-agent/versions` |
| `openai_client.conversations.create()` / `conversations.items.create(...)` | Memory and the user turn | `POST .../conversations`, `.../items` |
| `openai_client.responses.create(conversation, extra_body={"agent_reference": {...}}, input=input_list)` | Run the agent. The output may contain **`function_call`** items (`name`, `arguments` as JSON, `call_id`). | `POST .../openai/v1/responses` |
| `FunctionCallOutput(type="function_call_output", call_id=item.call_id, output=result)` | Returns the function's JSON string to the model | `{"type": "function_call_output", "call_id": ..., "output": ...}` in `input` |
| Second `responses.create(... input=input_list ...)` | The model writes the final answer using the function results | `POST .../responses` |
| `project_client.agents.delete_version(agent_name, agent_version)` | Clean up | `DELETE .../agents/{name}/versions/{v}` |

**Security note:** the model chooses the arguments, so `functions.py` validates them (for example, an unknown telescope tier returns an error JSON) before using them. Treat tool arguments as untrusted input.

🎯 *Build agents → "Define agent roles, goals, conversation-tracking approach, and **tool schemas**"*
🎯 *Build agents → "Build agents that integrate retrieval, **function-calling**, and conversation memory"*
🎯 *Build agents → "Integrate agent tools, including APIs… and **custom functions**"*
🎯 *Plan and manage → "Configure model and **agent deployments**"* (`create_version` / `delete_version`)

## References

- [Function calling with agents](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/function-calling)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
