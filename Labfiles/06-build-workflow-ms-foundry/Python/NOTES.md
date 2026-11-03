# Notes: `workflow.py`

**Exercise:** [Instructions/Exercises/06-build-workflow-ms-foundry.md](../../../Instructions/Exercises/06-build-workflow-ms-foundry.md), *Build a workflow in Microsoft Foundry* (ContosoPay support triage)

**Code change on this branch:** the placeholders are filled with the exercise code.

**Approach used in this lab:** the multi-agent **workflow** (classify ticket → route by category or confidence → draft a reply) is **designed in the Foundry portal** and **runs in Foundry**. Python only starts a run and streams the result. To the client, a workflow looks just like an agent, using the same `agent_reference`.

**The other approach:** orchestrate **in code** with the Microsoft Agent Framework (`SequentialBuilder`, structured output plus `if`/`else` routing). See labs 07/08 and Lab C, C2/C4: the same classify-then-route idea in `ticket_triage.py`.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

| Call | Purpose and key parameters | REST equivalent |
|---|---|---|
| `with (DefaultAzureCredential() as credential, AIProjectClient(endpoint, credential) as project_client, project_client.get_openai_client() as openai_client):` | Keyless clients | Bearer `https://ai.azure.com/.default` |
| `workflow = {"name": "ContosoPay-Customer-Support-Triage"}` | The workflow's name in the project | — |
| `openai_client.conversations.create()` | The conversation the workflow's agents share | `POST .../conversations` |
| `openai_client.responses.create(conversation, extra_body={"agent_reference": {"name": workflow["name"], "type": "agent_reference"}}, input="Start", stream=True)` | **Run the workflow.** `stream=True` returns server-sent events as each node runs. | `POST .../openai/v1/responses` with `"stream": true` (SSE) |
| `for event in stream: if event.type == "response.completed": openai_client.responses.retrieve(event.response.id)` | Wait for completion, then fetch the full response (`output_text` contains each ticket's JSON classification and drafted reply, which `print_workflow_output` parses) | `GET .../responses/{id}` |
| `openai_client.conversations.delete(conversation_id=...)` | Clean up | `DELETE .../conversations/{id}` |

**Portal workflow vs code orchestration**

| | Foundry workflow (this lab) | Agent Framework in code (labs 07/08, Lab C) |
|---|---|---|
| Where the logic lives | Versioned in Foundry (visual designer or YAML) | Your Python |
| Branching | Condition nodes on variables (category, confidence) | `if`/`else` on parsed output |
| Observability | Built-in run history and traces | Your tracing (see Lab D) |
| Changing it | Edit and publish a new version; clients don't change | Redeploy the code |

🎯 *Build generative applications → "Design **workflows**, tool-augmented flows, and **multistep reasoning pipelines**"*
🎯 *Build agents → "Implement **orchestrated multi-agent solutions**"*
🎯 *Optimize → "Orchestrate multiple models, flows, or **hybrid LLM and rules engines**"* (LLM classification plus rule-based routing nodes)
🎯 *Optimize → "Set up observability… **latency breakdowns**"* (streaming events per node)

## References

- [Foundry workflows](https://learn.microsoft.com/azure/foundry/agents/concepts/workflow)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
