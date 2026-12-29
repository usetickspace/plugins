# Tickspace

Work with your [Tickspace](https://usetick.space) issues, projects, cycles, inbox and documents from Claude or Grok Build.

## Set up

In Grok Build's terminal app, you can also add the server alone:

```
grok mcp add --transport http tickspace https://app.usetick.space/api/mcp
```

Then open `/mcps`, pick tickspace and press `i` to sign in.

In Claude Code:

```
/plugin marketplace add usetickspace/plugins
/plugin install tickspace@tickspace
```

Then sign in with your Tickspace account when asked. There is no API key to copy. You choose what to allow on Tickspace's own page, and can disconnect any time under Settings, API keys and MCP.

## What's in it

- The Tickspace MCP server (`https://app.usetick.space/api/mcp`).
- Two skills: using Tickspace well, and working from an issue to a pull request.
- Commands: `start`, `triage`, `standup`, `plan`.

## Privacy and support

[Privacy policy](https://usetick.space/privacy) · [Terms](https://usetick.space/terms) · support@usetick.space
