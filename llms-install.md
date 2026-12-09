# Install ThingWeave in Cline

In the Cline panel, open **MCP Servers → Configure → Configure MCP Servers**. Add the `thingweave` entry to the existing `mcpServers` object in `cline_mcp_settings.json`. Keep the user's other server entries.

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

Save the file. If the server needs authentication, select **Authenticate** in Cline and have the user complete the Google sign-in and OAuth 2.1 consent in their browser. Cline manages its OAuth tokens. If prompted to verify the connection, check that Cline shows the server's tools and ask the user before any project write. A read-only test is to list the projects available to the client.

For other MCP clients, use the same endpoint with Streamable HTTP and the client's native OAuth support. To access only the public hardware guides without signing in, use `https://thingweave.com/mcp/public`.

## Documentation & Agent Discovery

- [llms.txt](https://thingweave.com/llms.txt) — English site index of public pages, hardware guides, and official repositories.
- [Agent Setup Guide (Markdown)](https://thingweave.com/agent-setup.md) — English bootstrap instructions for `/mcp/public` (no sign-in) and `/mcp` (OAuth 2.1).
- [Agent Setup Page](https://thingweave.com/agent-setup) — Web setup overview and client repository links.
- [Agent Skill (SKILL.md)](https://thingweave.com/SKILL.md) — Full ThingWeave client skill, waypath workflow, and boundaries.
- [Public Read-Only MCP Endpoint](https://thingweave.com/mcp/public) — Unauthenticated JSON-RPC endpoint for four read-only hardware guide tools without signing in.

[ThingWeave](https://thingweave.com) · [Agent Setup (English)](https://thingweave.com/agent-setup.md) · [llms.txt](https://thingweave.com/llms.txt) · [Docs (Simplified Chinese default)](https://thingweave.com/docs) · [Privacy policy](https://thingweave.com/privacy)
