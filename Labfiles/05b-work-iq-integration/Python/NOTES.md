# Notes: lab 05b Work IQ (portal only)

**Exercise:** [Instructions/Exercises/05b-work-iq-integration.md](../../../Instructions/Exercises/05b-work-iq-integration.md), *Work IQ - Workplace intelligence for AI agents* (optional)

**Code change on this branch:** none. Microsoft rewrote this lab on 4 Nov 2026 (upstream `4d6a326`, *Work IQ lab update*) as a **Foundry portal** exercise and deleted `workiq_lab.py`, `.env.example` and `requirements.txt`. The old script is still on the `backup/pre-rebase-2026-12-06` branch.

**Approach used in this lab:** a **remote MCP tool from the Foundry tool catalog.** The **Work IQ MCP** server (`https://workiq.svc.cloud.microsoft/mcp`) is connected to the project with **OAuth delegated auth** through your own Entra app registration. You then add it to a prompt agent in the portal. Calls run server-side as the signed-in user and honor that user's Microsoft 365 permissions. Application-only auth isn't supported.

**The other approach (the old version of this lab):** a **client-side MCP bridge.** A Python script launched the Work IQ MCP server locally over stdio, listed its tools, registered each as a `FunctionTool` on a Foundry prompt agent, and forwarded each `function_call` to `session.call_tool(...)`. The same script, rebranded for Caldova, is still in Lab B ([NOTES.md](../../B-integrate-agents-with-enterprise-knowledge-and-m365/Python/NOTES.md), B4).

> 🎯 marks an item that maps to the **AI-103** skills outline ([study guide, skills measured as of April 16, 2026](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)).

---

| Step | Where | What it does |
|---|---|---|
| Provision the Work IQ service principal | Entra / `az ad sp create --id fdcc1f02-fc51-4226-8753-f668596af7f7` | One-time per tenant. Needed before the API appears in app permissions. |
| App registration | Entra → App registrations | Single-tenant app with the delegated **`WorkIQAgent.Ask`** permission plus **admin consent** |
| Client secret | App → Certificates & secrets | Used by the Foundry connection. Keep it in Key Vault; never commit it. |
| Create the tool | Foundry → Tools → Connect a tool → Catalog → **Work IQ MCP** | OAuth fields: authorize/token/refresh URLs on `login.microsoftonline.com/{tenant}`; scopes `offline_access fdcc1f02-…/WorkIQAgent.Ask` |
| Redirect URI | App → Authentication → Web | Paste the **OAuth redirect URL** that Foundry generates for the connection |
| Agent | Foundry → Agents → `workplace-intelligence-agent` | Read-only instructions (cite sources, don't invent data, report tool failures) + the Work IQ MCP tool |
| Run | Playground | **Authorize** the connection (user sign-in), then **approve** each tool call after checking its name and arguments |

**Three separate gates:** *admin consent* approves the app's delegated permission for the tenant, *authorization* connects one user's account, and *tool-call approval* lets you review an individual MCP request before it runs.

🎯 *Build agents → "Integrate agent tools, including APIs, **knowledge stores**, search…"*
🎯 *Plan and manage → "Choose appropriate memory, tool, and **knowledge integration services** for agent solutions"* (Work IQ for workplace data vs Foundry IQ for documents; catalog MCP tool vs a client-side bridge)
🎯 *Responsible AI → "Govern agent behavior with… **tool-access controls**"* (delegated scopes, admin consent, per-call approval, read-only instructions)
🎯 *Plan and manage → secure connections and credentials* (OAuth client secret in a project connection, not in code)

## References

- [Connect a Microsoft Foundry project to Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/mcp/quickstart/foundry)
- [Enable your tenant for Work IQ](https://learn.microsoft.com/microsoft-365/copilot/extensibility/work-iq/enable-work-iq)
- [AI-103 study guide](https://learn.microsoft.com/credentials/certifications/resources/study-guides/ai-103)