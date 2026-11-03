# Notes: `agent-framework.py`

**Exercise:** [Instructions/Exercises/07-agent-framework.md](../../../Instructions/Exercises/07-agent-framework.md), *Develop an Azure AI agent with the Microsoft Agent Framework SDK* (expense claims)

**Code change on this branch:** the placeholders are filled with the exercise code.

**Approach used in this lab:** the **Microsoft Agent Framework**. The agent and its tool are defined **in Python**, and `FoundryChatClient` calls a model deployment in your Foundry project. `agent.run()` runs the whole tool-calling loop.

**The other approach:** a **server-side Foundry prompt agent** with a hand-written `FunctionTool` and a manual `function_call` → `FunctionCallOutput` loop (lab 02), or an **MCP server** that exposes `submit_claim` to any agent (lab 03).

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same program, explained in more depth, is in Lab C's [NOTES.md](../../C-build-multi-agent-solutions-with-agent-framework/Python/NOTES.md) (C1).

---

| Call | Purpose and key parameters | REST/Foundry SDK equivalent |
|---|---|---|
| `FoundryChatClient(project_endpoint=..., model=MODEL_DEPLOYMENT_NAME, credential=AzureCliCredential())` | Model client for a Foundry deployment (keyless through `az login`) | `POST {project}/openai/v1/responses` with `model` |
| `@tool(approval_mode="never_require")` on `submit_claim(to: Annotated[str, Field(description=...)], subject, body)` | Generates the tool schema from the signature and descriptions. `"always_require"` would ask a human before each call. | Hand-written `FunctionTool(name, parameters={...})` |
| `async with Agent(client, name="ExpenseClaimAgent", instructions=..., tools=[submit_claim]) as agent:` | A local agent definition. The instructions require it to e-mail `expenses@contoso.com` with itemised expenses and a total. | `agents.create_version(PromptAgentDefinition(...))` |
| `await agent.run(prompt_messages)` | Model → `submit_claim` call → your function prints the "email" → model confirms | Two `responses.create` calls plus a `FunctionCallOutput` |

**In-process vs server-side agent:** Agent Framework agents aren't stored in Foundry. They're cheap to iterate on and easy to unit-test, but they don't appear in the portal's agent list. Foundry prompt agents are versioned, shareable and callable by name from any client.

🎯 *Build agents → "Build agents that integrate retrieval, **function-calling**, and conversation memory"* · *"…tool schemas"*
🎯 *Build agents → "Build autonomous or semiautonomous workflows with safeguards and **approval flow controls**"* (`approval_mode`)
🎯 *Build generative applications → "Integrate generative workflows into applications by using **Foundry SDKs** and connectors"*

## References

- [Microsoft Agent Framework](https://learn.microsoft.com/agent-framework/overview/agent-framework-overview)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
