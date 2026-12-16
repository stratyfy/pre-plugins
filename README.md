# Stratyfy plugins for Claude

One plugin for now: **PRE by Stratyfy**, in `stratyfy-pre/`. It predicts which cases in a table will cancel,
convert, buy or default, and says why for each case. See its README for what it does and what data it sends.

## Add it in Claude.ai or Claude Desktop

1. Open **Customize**, then **Plugins**.
2. Click **Add**, then **Add marketplace**. Type `stratyfy/pre-plugins`.
3. Add **PRE by Stratyfy**.
4. Open the plugin's page. Under **Connectors**, connect PRE and sign in.

Anyone can sign up with an email address. PRE emails you a code to sign in.

## Add it in Claude Code

```bash
claude plugin marketplace add stratyfy/pre-plugins
claude plugin install stratyfy-pre@stratyfy
```

## License

Apache-2.0. See `LICENSE`. The plugin holds a skill and the connector's address. PRE itself runs only on Stratyfy's servers.
