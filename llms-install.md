# Install ThingWeave in Cline

## Quick remote-server copy block

- **Server name**: `thingweave`
- **Transport**: `streamableHttp` (Streamable HTTP)
- **URL (full workspace, Google OAuth 2.1)**: `https://thingweave.com/mcp`
- **URL (public guides only, no sign-in)**: `https://thingweave.com/mcp/public`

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

## Manual JSON configuration (fallback)

In the Cline panel, open **MCP Servers → Configure → Configure MCP Servers**. Add the `thingweave` entry above to the existing `mcpServers` object in `cline_mcp_settings.json`. Keep the user's other server entries.

Save the file. If the server needs authentication, select **Authenticate** in Cline and have the user complete the Google sign-in and OAuth 2.1 consent in their browser. Cline manages its OAuth tokens. If prompted to verify the connection, check that Cline shows the server's tools and ask the user before any project write. A read-only test is to list the projects available to the client.

For other MCP clients, use the same endpoint with Streamable HTTP and the client's native OAuth support. To access only the public hardware guides without signing in, use `https://thingweave.com/mcp/public`.

[ThingWeave docs](https://thingweave.com/docs) · [Privacy policy](https://thingweave.com/privacy)
