# Meridian package for Pi

Official [Pi](https://pi.dev) package for [Meridian](https://www.meridian4pm.com), the PMBOK-aligned
project management office platform. Pi packages cannot bundle an MCP server, so you add the Meridian
server once (Pi has MCP built in from version 0.99) and install this package to teach Pi how to use it.

Maintained by Meridian (WireApps Ltd). Version 1.3.0.

## Install

1. Add the Meridian server to `~/.pi/agent/mcp.json`:

   ```json
   {
     "mcpServers": {
       "meridian": { "url": "https://www.meridian4pm.com/api/mcp" }
     }
   }
   ```

2. Sign in: `pi mcp login meridian` (or `/mcp login meridian` inside a session).

3. Install the package:

   ```
   pi install git:github.com/meridian4pm/meridian-pi-package
   ```

## What's included

| Component | Path | Purpose |
| --- | --- | --- |
| Manifest | `package.json` (`pi` key) | Pi package metadata |
| Skill | `skills/meridian/SKILL.md` | Which tool fits which question, how to write safely, and how to connect the server if it is missing |

## Requirements

- A Meridian organization on a paid plan (Professional, Business or Enterprise).
- An organization admin has turned on **MCP connections** in Settings, Integrations.
- To log time, update work items or save status reports, the admin has also turned on **write
  access** for MCP connections. Your role decides which writes you can make.
- Your role is not Guest.

## Signing in

On first use your app opens your browser to sign in to Meridian (OAuth 2.1 with PKCE; Meridian
registers the app automatically, so there is no client ID or key to copy). An Allow page lists what
the connection can do; the write permissions are ticked by default and you can untick them. You can
see and disconnect every connected app in Meridian under Settings, Integrations, Connected apps.

If your app cannot sign in with OAuth, create a personal access token in Meridian (Settings,
Integrations, MCP Server) and send it as a header: `Authorization: Bearer <your token>`. Treat it
like a password.

## What the skill does

`skills/meridian/SKILL.md` tells the agent which of Meridian's 98 tools fits which question, and the
rules for writing safely: preview with `dryRun`, confirm with you, use a fresh `idempotencyKey`, and
re-read instead of overwriting a change someone else made. No tool deletes a saved record or a work
item. The full tool list is on [the setup page](https://www.meridian4pm.com/mcp-server).

Every tool is limited to your own organization and your role's permissions in Meridian. Calls are
recorded in your organization's audit log.

## Security

The package ships no secrets, no hooks, no scripts and no dependencies. All traffic goes to one
host, `www.meridian4pm.com`, over HTTPS. Tokens are bound to `https://www.meridian4pm.com/api/mcp` and are revoked when you
disconnect the app in Meridian or change your password.

## Other AI apps

Setup steps for Claude, ChatGPT, Grok Build (formerly Cursor), Codex, Gemini CLI, VS Code, Pi,
Hermes Agent and more: https://www.meridian4pm.com/mcp-server

## Support

Email [info@meridian4pm.com](mailto:info@meridian4pm.com) or open an issue in this repository.

## License

[MIT](LICENSE)
