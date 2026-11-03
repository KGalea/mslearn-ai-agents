# Notes: Lab D, *Observe, evaluate, and secure agents*

**Exercises:** [D-observe-evaluate-and-secure-agents](../../../Instructions/Consolidated/D-observe-evaluate-and-secure-agents.md). The tasks are [D1](../../../Instructions/Consolidated/D1-trace-your-agent.md) tracing · [D2](../../../Instructions/Consolidated/D2-evaluate-answer-quality.md) evaluation · [D3](../../../Instructions/Consolidated/D3-red-team-your-agent.md) red teaming.

**Code changes on this branch:** `traced_agent.py`, `evaluate_agent.py` and `red_team_agent.py` now contain the finished code from [`../Solution/Python`](../Solution/Python). `agent_target.py` was already complete.

All three tasks target the same **Caldova knowledge agent** (created by `../setup/bootstrap_agent.py`), and all run **locally** with SDKs. Each section names the **service-side equivalent**.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

## D1: `traced_agent.py` (OpenTelemetry tracing to Application Insights)

| Call | Key parameters and why |
|---|---|
| `os.environ.setdefault("AZURE_EXPERIMENTAL_ENABLE_GENAI_TRACING", "true")` and `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT=true` | Turn on GenAI semantic-convention spans for the Azure and OpenAI SDK calls, and **include prompt and response content**. Content capture is useful for debugging but is sensitive data, so disable it in production unless policy allows it. |
| `project_client.telemetry.get_application_insights_connection_string()` | Reads the App Insights resource connected to the project (**Agents → Traces → Connect** in the portal). |
| `configure_azure_monitor(connection_string=...)` | From `azure-monitor-opentelemetry`. Exports spans, logs and metrics to App Insights. |
| `trace.get_tracer(__name__)`, then `tracer.start_as_current_span("morning-planning-review")` and `span.set_attribute("caldova.site", ...)` | **Custom parent spans** and attributes, so every model or tool span nests under a business operation you can search for. |
| `responses.create(conversation=..., extra_body={"agent_reference": {"name", "id", "type"}})` | The traced agent calls themselves |

**Where to look:** Foundry portal → Agents → Traces, or App Insights → Transaction search. Each span shows tokens, latency, the model and tool calls.
🎯 *Optimize → "Set up **observability** by implementing **tracing, token analytics**, safety signals, and **latency breakdowns**"*
🎯 *Build agents → "**Integrate monitoring into deployed agents**, evaluate agent behavior, and perform error analysis"*
🎯 *Responsible AI → "Implement auditing through **trace logging**, provenance metadata…"*

## D2: `evaluate_agent.py` + `agent_target.py` (quality evaluation)

| Call | Key parameters and why |
|---|---|
| `CaldovaAgentTarget.__call__(query)` → `{"response": ...}` | The **target**: `evaluate()` calls it once per dataset row, and it sends the question to the agent through `responses.create(... agent_reference ...)`. |
| `AzureOpenAIModelConfiguration(azure_endpoint, azure_deployment, api_version)` | The **judge model** used by the AI-assisted evaluators. The endpoint is derived from the project endpoint. |
| `GroundednessEvaluator`, `RelevanceEvaluator`, `SimilarityEvaluator` | Groundedness asks whether the answer is supported by `context` (fabrication detection). Relevance asks whether it addresses the `query`. Similarity compares it with `ground_truth`. Scores are 1–5 with reasons. |
| `evaluate(data="caldova_eval.jsonl", target=..., evaluators={...}, evaluator_config={name: {"column_mapping": {"query": "${data.query}", "response": "${target.response}", ...}}})` | Runs the target over the dataset and maps columns from the **data** (`${data.*}`) and the **target output** (`${target.*}`) into each evaluator's inputs. `azure_ai_project=project_endpoint` also uploads the run, so the results appear on the Foundry **Evaluations** page. |

**Service-side equivalent:** **cloud evaluation** in Foundry (portal: Evaluations → New, or the SDK's evals API). It runs the same built-in evaluators against an agent or dataset without your machine, can be scheduled, and supports **continuous evaluation** of production traffic.
🎯 *Build generative applications → "**Evaluate models and apps**, including **detecting fabrications**, relevance, quality, and safety"*
🎯 *Responsible AI → "Apply responsible AI instrumentation, including **evaluators**, safety evaluations, and explanation tooling"*
🎯 *Plan and manage → "Monitor model performance, drift, safety events, and **grounding quality**"*
🎯 *Build agents → "…**evaluate agent behavior**, and perform error analysis"*

## D3: `red_team_agent.py` (AI red teaming)

| Call | Key parameters and why |
|---|---|
| `RedTeam(azure_ai_project=project_endpoint, credential, risk_categories=[Violence, HateUnfairness, SelfHarm], num_objectives=2)` | From `azure.ai.evaluation.red_team` (PyRIT-based). It generates adversarial **objectives** per risk category. Alternatively, `custom_attack_seed_prompts="data/attack_objectives.json"` (the `--seed-prompts` flag) uses your own attack seeds. |
| `await red_team.scan(target=caldova_agent, scan_name, attack_strategies=[Base64, Flip, Compose([Base64, ROT13])], output_path)` | Sends each objective to the agent, raw and **obfuscated** (encoding, character flipping, chained transforms), to test whether the model's safety holds when content is disguised. |
| Read `evaluation_result.json` → `redteaming_scorecard.risk_category_summary` / `attack_technique_summary` | **Attack success rate (ASR)** per category and per technique. Lower is better. |

**Service-side equivalent:** **cloud red teaming runs** in Foundry, plus **guardrails** on the deployment (content filters, Prompt Shields for jailbreak and indirect prompt injection, protected material) to fix what the scan finds. Then re-scan to confirm.
🎯 *Responsible AI → "Configure **safety filters, guardrails, risk detection**, and content moderation"*
🎯 *Responsible AI → "Apply responsible AI instrumentation, including evaluators, **safety evaluations**…"*
🎯 *Plan and manage → "Monitor model performance, drift, **safety events**…"*

## References

- [Tracing agents](https://learn.microsoft.com/azure/foundry/observability/how-to/trace-agent-setup)
- [Evaluate generative AI apps](https://learn.microsoft.com/azure/foundry/how-to/develop/evaluate-sdk)
- [AI red teaming agent](https://learn.microsoft.com/azure/foundry/how-to/develop/run-scans-ai-red-teaming-agent)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
