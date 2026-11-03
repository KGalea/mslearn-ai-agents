# Notes: `agents.py`

**Exercise:** [Instructions/Exercises/08-agent-framework-multi-agents.md](../../../Instructions/Exercises/08-agent-framework-multi-agents.md), *Develop a multi-agent solution with the Microsoft Agent Framework* (customer feedback)

**Code change on this branch:** the placeholders are filled with the exercise code.

**Approach used in this lab:** **sequential orchestration in code.** Three Agent Framework agents (summarizer → classifier → action) are chained with `SequentialBuilder`, each seeing the conversation so far.

**The other approach:** a **Foundry workflow** with the same three agent nodes, designed and run in Foundry and invoked by name through `responses.create(extra_body={"agent_reference": ...})` (lab 06). Or a single agent asked to do all three steps, which is cheaper but less controllable.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)). The same program, explained in more depth, is in Lab C's [NOTES.md](../../C-build-multi-agent-solutions-with-agent-framework/Python/NOTES.md) (C2).

---

| Call | Purpose and key parameters |
|---|---|
| `FoundryChatClient(credential=AzureCliCredential(), project_endpoint=AZURE_AI_PROJECT_ENDPOINT, model=AZURE_AI_MODEL_DEPLOYMENT_NAME)` | One model client shared by all agents |
| `chat_client.as_agent(name="summarizer" / "classifier" / "action", instructions=...)` | Three narrow agents. The instructions include **few-shot style examples** of the expected one-line output. |
| `SequentialBuilder(participants=[summarizer, classifier, action], output_from="all").build()` | A pipeline in fixed order. `output_from="all"` keeps every agent's messages, not just the last. |
| `await workflow.run(f"Customer feedback: {feedback}")` → `result.get_outputs()` | Run it and collect the outputs |
| `msg.author_name`, `msg.role`, `msg.text` (cast to `list[Message]`) | Print who said what |

**REST equivalent:** there's no single call. Each agent step is one `POST /openai/v1/responses` with that agent's instructions, and the previous outputs are appended to `input`. The builder does that bookkeeping for you.

**Other patterns** in `agent_framework.orchestrations`: concurrent (fan-out/fan-in), handoff, group chat and Magentic (manager-led).

🎯 *Build agents → "Implement **orchestrated multi-agent solutions**"*
🎯 *Build generative applications → "Design workflows, tool-augmented flows, and **multistep reasoning pipelines**"*
🎯 *Optimize → "Tune generation behavior, such as **prompt engineering**…"* (few-shot examples in the instructions)
🎯 *Optimize → "Orchestrate multiple models, flows, or hybrid LLM and rules engines"*

## References

- [Agent Framework orchestrations](https://learn.microsoft.com/agent-framework/user-guide/workflows/orchestrations/overview)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
