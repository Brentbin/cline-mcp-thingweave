# Install ThingWeave in Cline

This guide accompanies integration version `0.11.0`. In the Cline panel, open **MCP Servers → Configure → Configure MCP Servers**. Add the `thingweave` entry to the existing `mcpServers` object in `cline_mcp_settings.json`. Keep the user's other server entries.

## Quick remote-server copy block

- Server name `thingweave`
- Transport `streamableHttp`
- Workspace URL `https://thingweave.com/mcp`
- Public read-only URL `https://thingweave.com/mcp/public`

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

Save the file. If the server needs authentication, select **Authenticate** in Cline and have the user complete the Google sign-in and OAuth 2.1 consent in their browser (`read`, `project:write`, `attachment:write`, `export`, `compute:write`, and optional `offline_access`). Cline manages its OAuth tokens; ThingWeave never collects, stores, or proxies Google Colab OAuth tokens. If prompted to verify the connection, check that Cline shows the tools allowed by the granted scopes. With `read`, expect `compute_tasks_list` and `compute_task_get`; seeing all five compute tools also requires `compute:write`, which adds `compute_task_submit`, `compute_task_update`, and `experiment_result_submit`. Ask the user before any project write. A read-only test is to list the projects available to the client.

For other MCP clients, use the same endpoint with Streamable HTTP and the client's native OAuth support. To access only the public hardware guides without signing in, use `https://thingweave.com/mcp/public`. Formal quoting, parts procurement, manufacturing, payment, and engineering sign-off are explicitly out of scope.

[ThingWeave docs](https://thingweave.com/docs) · [Privacy policy](https://thingweave.com/privacy)
