# Notes: lab 05a Python helpers (`m365_teams_lab.py`, `setup_search.py` and deployment scripts)

**Exercise:** [Instructions/Exercises/05a-m365-teams-integration.md](../../../Instructions/Exercises/05a-m365-teams-integration.md), *Deploy agents to Microsoft Teams and Copilot*

**How the exercise uses this folder:** the exercise is **portal-only**. It builds an agent grounded on the files in [`sample_documents/`](sample_documents) and publishes it to Teams and Microsoft 365 Copilot from the Foundry portal. **None of the `.py` files are referenced by the instructions.** They're optional helpers for doing the same with scripts.

**Code changes on this branch** (`m365_teams_lab.py`, bug fixes only):
- added the missing `import time` (the deployment-steps walkthrough crashed with a `NameError`);
- the two demo functions called `self.openai_client.agents.create_version(...)`, but agents live on the **project** client, so they now use `self.project_client.agents...`;
- `delete_version(version=...)` → `delete_version(agent_version=...)`, and `extra_body={"agent": ...}` → `extra_body={"agent_reference": ...}`;
- the response parser looked for content type `"text"`; Responses output text has type `"output_text"`.

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

## Scripts and their SDK calls

| Script | What it does | Key calls |
|---|---|---|
| `check_prerequisites.py` | Checks Python, `az`, `azd` and the packages | `subprocess.run(["az", ...])` |
| `setup_search.py` | Creates an Azure AI Search service and a `company-knowledge` index, uploads `sample_documents/`, and runs a test query | `az search service create` (CLI); `SearchIndexClient.create_or_update_index(SearchIndex(fields=[...]))`; `SearchClient.upload_documents(documents=[...])`; `SearchClient.search(...)` |
| `m365_teams_lab.py` | A menu-driven walkthrough: creates a demo knowledge agent, asks sample questions, explains Teams/Copilot publishing | `AIProjectClient(...)` → `agents.create_version(agent_name, definition={"kind": "prompt", "model", "instructions"})` → `conversations.create(items=[...])` → `responses.create(conversation, extra_body={"agent_reference": {"type", "name", "version"}})` → `agents.delete_version(...)` |
| `deploy_helper.py` / `validate_deployment.py` / `cleanup_all.py` | `azd` init/deploy, check resources, tear everything down | `azd` and `az` via `subprocess` |
| `agent.yaml` | A declarative agent definition (model, instructions, tools) | — |

**REST equivalents:** create an index with `PUT {search}/indexes/company-knowledge?api-version=2024-07-01`; upload with `POST {search}/indexes/{idx}/docs/index`; create the agent with `POST {project}/agents/{name}/versions`; run it with `POST {project}/openai/v1/responses`.

⚠️ The demo agent is created **without a search tool** (`agent.yaml` notes that the tool is "added after setup_search.py runs"), so its answers to the sample questions aren't grounded. To ground it, add an `AzureAISearchTool` (project connection plus index name) or a Foundry IQ `MCPTool` to the definition (see lab 04 / Lab B).

## Publishing: portal vs code

| | Portal (what the exercise does) | Programmatic alternative |
|---|---|---|
| Teams | **Publish → Microsoft Teams** creates the bot registration and app package | Microsoft 365 Agents SDK or a Bot Framework app that calls the agent with `responses.create(... agent_reference ...)` |
| Microsoft 365 Copilot | **Publish → Microsoft 365 Copilot**, with an org or individual scope, then admin approval | Same, plus a Copilot declarative-agent manifest |

🎯 *Plan and manage → "Choose appropriate **deployment options**"* · *"Configure model and **agent deployments**"* · *"Integrate Foundry projects with **CI/CD** pipelines"* (`azd` scripts)
🎯 *Information extraction → "**Ingest and index content**…"* (`setup_search.py`)
🎯 *Build generative applications → "Implement RAG in an application"* (once the search tool is attached)
🎯 *Responsible AI → "Govern agent behavior with oversight modes…"* (publish scope and admin approval control who can use the agent)

## References

- [Publish agents to Microsoft 365 and Teams](https://learn.microsoft.com/azure/foundry/agents/how-to/publish-copilot)
- [Azure AI Search tool for agents](https://learn.microsoft.com/azure/foundry/agents/how-to/tools/ai-search)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)
