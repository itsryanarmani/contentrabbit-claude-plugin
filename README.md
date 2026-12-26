# Content Rabbit for Claude Code

Connect Claude Code to Content Rabbit's shared MCP tools with one plugin and one API key.

## Install

Add this repository as a marketplace, then install the plugin:

```text
/plugin marketplace add itsryanarmani/contentrabbit-claude-plugin
/plugin install private-repo-c4e6@private-repo-c4e6
```

Restart Claude Code or run `/reload-plugins` after installation. Use `/mcp` to confirm that the
`private-repo-c4e6` server is connected.

## Quick start

Set `CONTENTRABBIT_API_KEY` in the environment before starting Claude Code:

```bash
export CONTENTRABBIT_API_KEY="your-private-repo-c4e6-api-key"
```

Then start Claude Code, reload plugins, and run `/mcp` to confirm the connection.

## Why

Content Rabbit already ships a shared MCP tool registry for posts, teams, accounts, queues,
webhooks, media, generation, and analytics. This plugin configures one connection to it, so
Claude Code needs no hand-written MCP setup. The plugin does not copy or reimplement MCP tools.

## Usage

### Get an API key

You can create a key in Content Rabbit Settings > API Keys. Agents can create a new account and
key with the signup endpoint:

```bash
curl -X POST https://contentrabbitai.com/api/v1/agent/signup \
  -H 'content-type: application/json' \
  -d '{"email":"you@example.com","name":"Claude Code"}'
```

The response shows the key once. Store it securely. Add `"sandbox":true` to the request for a
key that simulates mutating calls without changing or billing an account.

### Local stdio alternative

The MCP registry entry also lists the existing `@contentrabbit/mcp-server` package. Use it when a
local stdio process is preferred:

```json
{
  "mcpServers": {
    "private-repo-c4e6": {
      "command": "npx",
      "args": ["-y", "@contentrabbit/mcp-server"],
      "env": {
        "CONTENTRABBIT_API_KEY": "your-private-repo-c4e6-api-key"
      }
    }
  }
}
```

The stdio package and hosted server use the same shared tool registry. Set
`CONTENTRABBIT_BASE_URL` only when the stdio client must use a custom API base URL.

## How it works

The plugin sends the key as `Authorization: Bearer <key>` to the hosted Streamable HTTP server:

```text
https://contentrabbitai.com/api/v1/mcp
```

The server authenticates each request and scopes tools to the team that owns the key. This
repository holds only plugin, marketplace, and MCP registry metadata (`.claude-plugin/` and
`server.json`); it does not deploy or operate the hosted service.

## Contributing

Run the metadata tests after changing metadata or instructions:

```bash
node --test
```

### Publish to the MCP Registry

The registry metadata is in `server.json`. Validate it before publishing:

```bash
brew install mcp-publisher
mcp-publisher validate server.json
```

The `ai.contentrabbit` namespace requires ownership of `contentrabbit.ai`. Add the public key
from the MCP Registry DNS challenge as a TXT record, then authenticate and publish:

```bash
mcp-publisher login dns --domain=contentrabbit.ai --private-key="$MCP_REGISTRY_PRIVATE_KEY"
mcp-publisher publish server.json
```

The published entry advertises the hosted Streamable HTTP server first and the existing npm stdio
package as an optional local transport.

## License

[MIT](LICENSE)
