# ThingWeave for Cline

Use this ThingWeave integration (version `0.10.0`) from Cline to check electrical compatibility and compare BOM sourcing by destination, budget and lead time. Keep plans, sources and decisions in an authorized project.

## Quick copy (Streamable HTTP)

Add the `thingweave` entry to `mcpServers` in `cline_mcp_settings.json`.

```json
{
  "mcpServers": {
    "thingweave": {
      "type": "streamableHttp",
      "url": "https://thingweave.com/mcp"
    }
  }
}
```

Use `https://thingweave.com/mcp/public` for nine public read-only tools, including board and sensor sourcing estimates without signing in.

## Connect Cline

1. In the Cline panel, open **MCP Servers → Remote Servers**.
2. Enter `thingweave` as the server name and `https://thingweave.com/mcp` as the URL. Select **Streamable HTTP** and click **Add Server**.
3. When Cline asks you to authenticate, open the browser sign-in. Sign in to ThingWeave with Google (`openid email profile` only) and review the per-scope OAuth 2.1 permissions before approving:

   - `read` *(required)* — read connected projects, requirements, research, build plans, compute tasks (`compute_tasks_list`, `compute_task_get`), and approved attachments.
   - `project:write` *(optional)* — create/bind projects (`project_create`, `project_bind`), submit requirements, checkpoints, research, build plans, decisions, and cases.
   - `attachment:write` *(optional)* — prepare and upload UTF-8 `.txt` attachments (`<= 5 MiB`, each requiring per-file SHA-256 web approval).
   - `export` *(optional)* — export owner-only UTF-8 project packages (`asset_export`).
   - `compute:write` *(optional)* — submit and update Topology 1 external compute/simulation/calibration tasks (`compute_task_submit`, `compute_task_update`) and structured experiment results (`experiment_result_submit`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.
   - `offline_access` *(when requested)* — 5-minute access tokens, 30-day idle sliding refresh expiry, 90-day absolute maximum lifetime.

4. Return to Cline and check that the server is connected and its tools are visible.

To configure the same server in JSON, use **MCP Servers → Configure → Configure MCP Servers** and follow the [installation guide](llms-install.md). MCP clients with a different configuration format can use the same URL, Streamable HTTP transport, and built-in OAuth flow.

## Tools & explicit boundaries

- **Project & Topology 1 compute tools (`https://thingweave.com/mcp`)**: includes `projects_list`, `project_create`, `project_bind`, requirements/research/build-plan tools, and all five Topology 1 compute tools (`compute_tasks_list`, `compute_task_get`, `compute_task_submit`, `compute_task_update`, `experiment_result_submit`) plus nine public read-only tools for guides, XIAO boards, DFRobot sensors, and IoT telemetry stacks.
- **Public read-only endpoint (`https://thingweave.com/mcp/public`)**: serves `search_guides`, `get_guide`, `certification_path`, `hardware_stage_checklist`, `search_dev_boards`, `get_dev_board_spec`, `search_compatible_sensors`, `recommend_iot_cloud_stack`, `localize_hardware_bom` without sign-in.
- **Try a read-only request**: ask Cline to list the ThingWeave projects your client can access. An empty list is normal for a new account. Choose a project and authorize the client for that project before asking Cline to read or update its requirements, research, or plans. The permissions you approve control what the client can do.
- **Explicit exclusions**: Formal quoting, parts procurement, manufacturing, payment, and engineering sign-off are explicitly out of scope (`payment.can_charge` is `false`). ThingWeave never collects, stores, or proxies Google Colab OAuth tokens.

[ThingWeave docs (English)](https://thingweave.com/docs) · [ThingWeave workspace](https://thingweave.com/account) · [Privacy policy](https://thingweave.com/privacy) · [Manage client access](https://thingweave.com/oauth/grants)

[Agent setup](https://thingweave.com/agent-setup) · [Agent setup guide (Markdown)](https://thingweave.com/agent-setup.md) · [Site and guide index](https://thingweave.com/llms.txt) · [ThingWeave skill](https://thingweave.com/SKILL.md)
