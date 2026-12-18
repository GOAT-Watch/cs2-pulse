# CS2 Pulse

Bring your Counter-Strike 2 match history, playbook and warm-ups into Claude or Gemini CLI. The plugin gives your assistant two skills, match review and practice planning, plus a remote MCP connection to [CS2 Pulse](https://cs2.goatwatch.media/). No game or Steam credentials belong in this repository.

## Connect

1. Open CS2 Pulse, sign in with Steam, open Settings → AI Assistants and review the data before syncing. Sync sends up to 60 recent matches, your playbook and tasks to CS2 Pulse.
2. In Claude, add a custom connector with the [MCP URL](https://cs2.goatwatch.media/mcp), or load this folder as a local plugin with `claude --plugin-dir ./cs2-pulse` after cloning. For Gemini CLI use `gemini extensions install https://github.com/GOAT-Watch/cs2-pulse`, restart and run `/mcp auth cs2-pulse` if prompted.
3. Review the client and requested permissions. Authorize in your browser and sign into Steam on steamcommunity.com using the same account. Never paste passwords, cookies or codes into chat.
4. Start with read access. Write access permits account changes, including changes to shared team information under your existing roles. Check the destination before confirming a tool call. Revoke access in Settings → AI Assistants. Copies in your assistant history are controlled by that provider.

## Try it

- “Review my last five games. Separate draws from losses and suggest one measurable goal.”
- “Show me two Mirage CT support routes and tell me when to use the first grenade.”
- “Turn my most recent replay into a private draft. Cite round numbers. Do not save it yet.”

Match history alone cannot reconstruct positions. Use a parsed demo for event-level review. The plugin does not use a local executable or connect to a running game.

[Connection guide](https://cs2.goatwatch.media/connect) · [Support](https://cs2.goatwatch.media/support) · [Privacy](https://cs2.goatwatch.media/privacy) · [Terms](https://cs2.goatwatch.media/terms)

Published by Opinionated Limited. CS2 Pulse is independent of Valve and FACEIT.
