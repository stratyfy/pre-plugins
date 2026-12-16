# Stratyfy plugins for Claude

One plugin for now: **Probable by Stratyfy**, in `stratyfy-pre/`. It predicts which cases in a table will cancel,
convert, buy or default, and says why for each case. See its README for what it does and what data it sends.

## Add it in Claude.ai or Claude Desktop

1. Open **Customize**, then **Plugins**.
2. Click **Add**, then **Add marketplace**. Type `stratyfy/pre-plugins`.
3. Add **Probable by Stratyfy**.
4. Open the plugin's page. Under **Connectors**, connect Probable and sign in.
5. Start a new chat and say "Let's go Probable".

Probable is in beta. Anyone can sign up with an email address.

## Add it in Claude Code

```bash
claude plugin marketplace add stratyfy/pre-plugins
claude plugin install stratyfy-pre@stratyfy
```

The plugin's id stays `stratyfy-pre`, so these commands work as before.

## License

Apache-2.0. See `LICENSE`. The plugin holds a skill and the connector's address. Probable runs on PRE, Stratyfy's
Probabilistic Rules Engine, which runs only on Stratyfy's servers.
