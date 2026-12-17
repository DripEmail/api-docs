# MCP Server

> Drip MCP server (Streamable HTTP):

```text
https://api.getdrip.com/mcp
```

Drip runs a remote [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server, so AI
assistants and agents can work in your Drip account: look up and update subscribers, apply tags,
record events, read workflows and email metrics, build broadcasts, and more.

The server URL is `https://api.getdrip.com/mcp`, using the Streamable HTTP transport.

The server uses OAuth. The first time your client connects, it opens a browser window where you
sign in to Drip and approve the connection. You don't need an API key, and Drip supports dynamic
client registration, so you don't need to register an OAuth application or supply a client ID.

When you approve the connection, you choose:

- **Which accounts it can access:** All accounts, or a single account.
- **Read**, **Write**, or both. Write covers creating, updating and deleting. A connection
  without Write access doesn't see the write tools.

## Claude Code

> Add Drip for all of your projects:

```bash
claude mcp add --transport http --scope user drip https://api.getdrip.com/mcp
```

Run the command, then run `/mcp` in Claude Code and follow the steps in your browser to sign in.
Leave out `--scope user` to add Drip to the current project only. See
[Claude Code's MCP docs](https://code.claude.com/docs/en/mcp).

## Claude and Claude Desktop

Add Drip as a custom connector. Once added, it works in every Claude client, including Claude on
the web, Claude Desktop and the mobile apps.

1. Open Claude's connectors page, at [claude.ai/customize/connectors](https://claude.ai/customize/connectors).
2. Click **+ Add**, then **Add custom connector**.
3. Enter `https://api.getdrip.com/mcp` as the remote MCP server URL and click **Continue**.
4. Check the name Claude filled in, and change it to `Drip` if you like.
5. Under **Sign-in method**, choose **OAuth**, then **Automatic registration (DCR)**. You don't
   need your own OAuth client or any extra headers.
6. Click **Add**, then sign in to Drip and approve the connection.

On Team and Enterprise plans, an Owner adds the connector under **Organization settings >
Connectors** (click **Add**, then **Custom** > **Web**). Each member then finds it on their
connectors page and clicks **Connect**. See
[Get started with custom connectors using remote MCP](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).

## Cursor and Grok Build

> Add to `~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json` (one project):

```json
{
  "mcpServers": {
    "drip": {
      "url": "https://api.getdrip.com/mcp"
    }
  }
}
```

Cursor is now Grok Build. Add the configuration to `~/.cursor/mcp.json` for all of your
projects, or to `.cursor/mcp.json` in one project; the Grok Build editor and terminal app both
read it. Grok Build signs in with OAuth the first time it connects. See
[Grok Build's MCP docs](https://docs.grok.com/build/agents-window/mcp).

## VS Code

> Add to `~/.copilot/mcp-config.json`:

```json
{
  "mcpServers": {
    "drip": {
      "type": "http",
      "url": "https://api.getdrip.com/mcp",
      "tools": ["*"]
    }
  }
}
```

Add the configuration to `~/.copilot/mcp-config.json`, or run **MCP: Add Server** from the
Command Palette, enter `https://api.getdrip.com/mcp`, and choose **Copilot Global**. When VS Code
asks you to, sign in to Drip and approve the connection. See
[VS Code's MCP configuration reference](https://code.visualstudio.com/docs/copilot/reference/mcp-configuration).

## Using the Tools

Call `list_accounts` first. It returns the Drip accounts the connection can access, and every
account-level tool takes one of their ids as its `account_id` argument.

Drip flags tools that can't be undone, or that affect many records, as needing confirmation, and
your client should ask you before running them.

The tools are built on the REST API in this reference, and they follow the same account access
rules as the REST API. Your client lists the full set, which
depends on the access you approved and on the features enabled for your accounts. The families,
with a few tools from each:

- **Accounts and users**: `list_accounts`, `get_account`, `whoami`
- **Subscribers**: `list_subscribers`, `get_subscriber`, `create_or_update_subscriber`, `delete_subscriber`
- **Tags and custom fields**: `list_tags`, `apply_tag`, `remove_tag`, `list_custom_fields`
- **Events**: `record_event`, `list_event_actions`, `batch_record_events`
- **Orders**: `create_order`, `batch_create_orders`, `create_refund`
- **Broadcasts**: `list_broadcasts`, `get_broadcast`, `get_broadcast_audience`, `create_broadcast`
- **Email series campaigns**: `list_campaigns`, `get_campaign`, `activate_campaign`, `pause_campaign`
- **Workflows**: `list_workflows`, `get_workflow`, `activate_workflow`, `pause_workflow`
- **Forms and segments**: `list_forms`, `get_form`, `list_segments`, `get_segment`
- **Email metrics**: `get_email_metrics`, `get_email_link_metrics`, `get_email_link_subscribers`
- **Images (beta)**: `list_images`, `get_image`, `import_image`, `update_image`. These need the
  Images beta enabled on the account.
- **Webhooks**: `list_webhooks`, `get_webhook`, `create_webhook`, `delete_webhook`
