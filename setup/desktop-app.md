# Set up GitHub Copilot desktop app

Target: <https://dev.azure.com/sbodhankar0209/AgileProject>.
These steps are for the GitHub Copilot desktop app, not the Microsoft 365 Copilot
app and not GitHub's cloud coding agent.

## 1. Open the demo folder

In the desktop app, start a local-folder session for `C:\Projects\ABI`.
Do not publish this folder or create a GitHub repository just for this demo.
Accept folder trust only after reviewing the included files.

This folder is not currently a Git repository. The app supports local-folder
sessions, but automatic repository customization discovery can vary by version.
Use the explicit file-loading prompt below if discovery does not occur.

## 2. Load instructions and skill

For a repository registered in the app, Settings > Repositories > selected
repository > Instructions is the documented repository-instruction entry point.
Use the contents of [copilot-instructions.md](../.github/copilot-instructions.md).
Do not replace unrelated existing instructions.

For this local folder, first check Customize > Skills for
`requirement-refinement`. The project skill is in
[the skill folder](../.github/skills/requirement-refinement/SKILL.md).
Use the app's add/manage skill controls if available. If project discovery or
local-folder instruction settings are unavailable, start the session with:

```text
For this session, read .github/copilot-instructions.md, then read
.github/skills/requirement-refinement/SKILL.md and its two referenced files.
Follow them for this fictional requirements demo. Do not read demo/ files.
Do not build an application and do not write to Azure DevOps yet.
Confirm the workflow, the fictional-policy disclaimer, and the write gate.
```

Reading the skill explicitly provides the workflow even if it is not registered
as an auto-loadable skill. Do not claim automatic skill discovery until it appears
in Customize > Skills and a new session can find it.

Avoid global App instructions for this demo; those affect unrelated sessions.
There is deliberately no automatically installed global customization.

## 3. Add Azure DevOps MCP, read-only first

Prerequisites: GitHub/Copilot access, tenant policy allowing MCP, an Entra-backed
Azure DevOps Services organization, and project access for the signed-in user.
Membership alone does not grant every write operation.

1. Open Customize > MCP > add a custom server. UI labels can differ by app version.
2. Name: `abi-ado-demo`.
3. Transport/type: HTTP (Streamable HTTP), not local/STDIO.
4. URL: `https://mcp.dev.azure.com/sbodhankar0209`
5. HTTP headers:

   ```json
   {
     "X-MCP-Tools": "core_list_projects,core_list_project_teams,wit_work_item,wit_query,work",
     "X-MCP-Readonly": "true"
   }
   ```

6. If a Tools selector is present, enable only the five named read tools.
7. Save, then authenticate through the app/browser when prompted. Select the
   account that can access this ADO organization. Complete sign-in/consent
   yourself; never paste credentials into chat or these files.

If the app offers JSON import/editing, use the
[read-only configuration](../.github/mcp.json). It uses the app/CLI
`mcpServers` shape, not VS Code's `servers` shape. If the editor requests just
one server definition, use the object inside `mcpServers.abi-ado-demo`.

The app documentation says repository/CLI MCP configurations are available in
the app. However, the documented CLI repository walk expects a Git repository:
do not assume this local non-Git folder auto-loads the file. Verify it in
Customize > MCP > Installed; use the manual custom-server entry if necessary.
Avoid adding a second duplicate connection if it already appears.

Keep broad auto-approval/allow-all off. During the demo, do not permit another
ADO connection or shell/REST tool to bypass this connection's read-only mode.
Tool filtering is not project-level authorization: the endpoint is organization
scoped, and permissions still come from OAuth plus the signed-in user's access.

## 4. Verify the desktop app connection

Run this in the desktop app, not in this assistant session:

```text
Use only the abi-ado-demo MCP connection, with read operations only.
Confirm AgileProject exists in organization sbodhankar0209 and show its project
URL and ID. Read User Story type metadata, then AgileProject Team settings.
Confirm Description and Acceptance Criteria fields exist, and report the
default area, root backlog iteration, and default iteration. Do not read
unrelated work items, create or update anything, or change configuration.
```

Expected project ID: `74723002-77d2-4152-a707-b9dd8e0e8be3`.
Expected default area: `AgileProject`. The default iteration is Sprint 1; the
root backlog is `AgileProject`. The demo should target the root, not Sprint 1.
Expected fields include `System.Description` and
`Microsoft.VSTS.Common.AcceptanceCriteria`.

If the server is absent, recheck installation and folder/session selection.
If authentication fails, check organization membership, Entra tenant/account,
and admin consent/policy. If the organization is not Entra-backed, stop and
resolve supported authentication before proceeding; do not insert a PAT into
the JSON as a workaround. A network failure may require HTTPS access to
`mcp.dev.azure.com` and the interactive sign-in endpoints.

## 5. Rehearse, then deliberately enable a write

Use the [presenter script](../demo/presenter-script.md). Drafting and review
require no write tools. Finish both role reviews and inspect the write preview.

Only if you want to proceed with a real demo work item:

1. Manually edit the same MCP entry using the
   [write-enabled example](mcp-write-enabled.example.json).
2. Remove `X-MCP-Readonly`, and add `wit_work_item_write` to both the
   `X-MCP-Tools` header and the client's allowed tools. Keep all other tools
   excluded. If required, reconnect and complete consent yourself.
3. In the app, ask it to refresh metadata and duplicate checks and redisplay the
   full write preview. Reconfirm version-bound reviews if content changed.
4. Type the exact approval phrase for that displayed version, then review and
   approve the individual tool call if the app requests permission.
5. Read back the created item and open its returned web link. If the operation
   times out, reconcile by demo ID before any retry.
6. Restore the read-only configuration when the show-and-tell is complete.
   Do not automatically delete the item; deletion needs a separate decision.

The write tool can perform more than this demo needs. Exposing it does not
enforce approval, restrict changes to a project, or prove reviewer identity.
This is why the live demo needs a facilitator and per-call review.

## Official references

- [GitHub Copilot app customization](https://docs.github.com/en/copilot/how-tos/github-copilot-app/customize-github-copilot-app)
- [Agent skills and locations](https://docs.github.com/en/copilot/concepts/customizations/agent-skills)
- [App/CLI MCP configuration](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-mcp-servers)
- [Azure DevOps remote MCP, authentication, and filtering](https://learn.microsoft.com/en-us/azure/devops/mcp-server/remote-mcp-server?view=azure-devops)

Prepared against documentation checked on 2026-12-03. No dependencies or local
MCP server installation are required for this hosted HTTP approach.
