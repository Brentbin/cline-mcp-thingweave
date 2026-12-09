# ThingWeave for Cline

Use ThingWeave from Cline to look up hardware guidance, organize requirements and research, and draft build plans for your own hardware projects.

## Quick copy (Streamable HTTP)

Paste into `cline_mcp_settings.json` (**MCP Servers → Configure → Configure MCP Servers**):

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

For read-only public hardware guides without signing in, replace the URL with `https://thingweave.com/mcp/public`.

## Connect Cline (manual UI fallback)

1. In the Cline panel, open **MCP Servers → Remote Servers**.
2. Enter `thingweave` as the server name and `https://thingweave.com/mcp` as the URL. Select **Streamable HTTP** and click **Add Server**.
3. When Cline asks you to authenticate, open the browser sign-in. Sign in to ThingWeave with Google and review the OAuth 2.1 permissions before approving. Return to Cline and check that the server is connected and its tools are visible.

To configure the same server in JSON, use **MCP Servers → Configure → Configure MCP Servers** and follow the [installation guide](llms-install.md). MCP clients with a different configuration format can use the same URL, Streamable HTTP transport, and built-in OAuth flow.

## Try a read-only request

Ask Cline to list the ThingWeave projects your client can access. An empty list is normal for a new account. Choose a project and authorize the client for that project before asking Cline to read or update its requirements, research, or plans. The permissions you approve control what the client can do. ThingWeave does not place orders, take payments, or manufacture hardware.

The separate public endpoint at `https://thingweave.com/mcp/public` offers four read-only tools without sign-in. These are `search_guides`, `get_guide`, `certification_path`, and `hardware_stage_checklist`.

[ThingWeave docs](https://thingweave.com/docs) · [Privacy policy](https://thingweave.com/privacy) · [Manage client access](https://thingweave.com/oauth/grants)
