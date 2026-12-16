# PRE by Stratyfy

PRE predicts a yes or no outcome for each case in a table: which accounts will cancel, which trials will
convert, which leads will buy. It also fits lending and fraud, such as which loans will default. Every score
comes with the rules that set it, in plain words, so your team can check each one and act on it.

This plugin adds the PRE connector, and a skill that tells the agent when and how to use it. Without the skill,
the agent often builds a model of its own instead of using PRE. The plugin works in Claude.ai, Claude Desktop,
Cowork, Claude Code and Codex.

## Use it

1. Add the plugin, then connect PRE. In Claude, open the plugin's page and connect PRE under **Connectors**.
   Codex asks you to connect when you install it.
2. Sign in with your email address and the code PRE sends you.
3. Start a new chat. Attach a table and ask your question, for example "Which of these accounts will cancel in
   the next 60 days?" You do not need to mention PRE.

The agent asks a few short questions about what you will do with each score. Then it gives you a link to upload
your file.

## Data

The plugin talks to one server, `https://api.stratyfy.ai/mcp`. It sends the calls the agent makes, and the files
you upload through the link, to your PRE workspace. Files go from your browser, not through the chat. Before PRE
stores a file, it drops emails, names, phone numbers, addresses and free text. A dataset is deleted 7 days after
its last use, or when you delete it. At the end of a run, the agent offers to delete your files. You can delete
your account and all its data at any time.

Questions: info@stratyfy.com.
