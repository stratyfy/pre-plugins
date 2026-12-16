# Stratyfy plugins for Claude and Codex

One plugin for now: **PRE by Stratyfy**, in `stratyfy-pre/`. It predicts which cases in a table will cancel,
convert, buy or default, and says why for each case. See its README for what it does and what data it sends.

For now, only Stratyfy staff can sign in. To try PRE sooner, write to info@stratyfy.com.

## Add it in Claude.ai or Claude Desktop

1. Open **Customize**, then **Plugins**.
2. Click **Add**, then **Add marketplace**. Type `stratyfy/pre-plugins`.
3. Add **PRE by Stratyfy**.
4. Open the plugin's page. Under **Connectors**, connect PRE and sign in.

## Add it in Claude Code

```bash
claude plugin marketplace add stratyfy/pre-plugins
claude plugin install stratyfy-pre@stratyfy
```

## Add it in Codex

In the Codex app, CLI or IDE extension:

```bash
codex plugin marketplace add stratyfy/pre-plugins
codex plugin add stratyfy-pre@stratyfy
```

Or type `/plugins` in Codex, add the marketplace `stratyfy/pre-plugins`, and install **PRE by Stratyfy**. Codex
asks you to sign in to PRE when you install it.

## ChatGPT

ChatGPT does not install plugins from this repository yet. On a Business, Enterprise or Edu plan, an admin can add
the PRE server as a custom MCP server: `https://api.stratyfy.ai/mcp`, with OAuth sign-in.

## License

Apache-2.0. See `LICENSE`. The plugin holds a skill and the connector's address. PRE itself runs only on Stratyfy's
servers.
