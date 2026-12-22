# BoardRepo plugin

This is BoardRepo's plugin for AI agents and assistants. It works in ChatGPT, Codex, Claude Code, and Claude Cowork,
and in Cursor and Grok Build. It is not the KiCad plugin: to push and pull KiCad projects from inside KiCad, install
[BoardRepo for KiCad](https://boardrepo.com/sync), which needs KiCad 9.0.1 or newer for the PCB Editor and KiCad 10
or newer for the Schematic Editor.

BoardRepo is a team workspace for professional KiCad work. The plugin connects your assistant to BoardRepo's hosted
MCP server and adds one workflow skill that teaches it which tool answers which question.

## What you can ask

- Find a public board that uses a part, and explain how its power circuit is wired from the schematic.
- Read a board's BOM, PCB copper, files and saved versions, and say what changed between two versions.
- Read KiCad DRC and ERC results and check geometry against an available fabrication profile.
- Review your own board, verify every part and net it cites, and say what was not checked.
- Save a KiCad project to your own or your team's boards, or work on a branch for review, only when you ask and have
  granted save access.

## Connect

Every assistant uses the same server, `https://boardrepo.com/mcp`, and you sign in with BoardRepo in the browser.

| Assistant | How |
|---|---|
| Claude | Add BoardRepo from Claude's connector directory |
| Claude Code | `claude mcp add --scope user --transport http boardrepo https://boardrepo.com/mcp`, then `/mcp` |
| Codex | `codex mcp add boardrepo --url https://boardrepo.com/mcp` |
| Cursor | Install this plugin, or add the server address to `~/.cursor/mcp.json` |
| ChatGPT | Add the BoardRepo app |

**Codex:** connect it directly, with the command above or with this plugin. Reached through the ChatGPT app, Codex can
read boards but cannot push files, work on branches or change team boards. If both are set up, turn the BoardRepo app
off in Codex and start a new task.

## Access and data

You sign in with BoardRepo OAuth when you connect. The consent screen preselects reading your own boards and
public boards. For eligible accounts, it also preselects **Include team boards**. You can choose public boards
only. Saving needs explicit **Read and save my boards** consent, which the screen describes as: "Create and edit your
boards, libraries and profile, and push work to your boards including directly to Main. Publishing a release, merging
and approving still need you in the browser." When a request needs more access than you granted, BoardRepo asks you
to approve it first.

The plugin runs no local code. Your assistant sends tool calls only to `https://boardrepo.com/mcp`. When you ask an
agent with file access to save a project, it uploads the ZIP to a short-lived signed storage URL that BoardRepo
returns. The package holds no access token, account, user data or analytics.

## How the guidance is split

The server's `initialize` instructions are the authority for safety and review-reporting rules, and each tool's
description is the authority on its arguments. The skill supplies the workflow: how to find a board, pick the right
tool, run expensive checks carefully, verify findings and save only on request. When wording differs, the live server
wins.

## Package contents

- `.claude-plugin/plugin.json`: Claude Code and Cowork manifest, with the hosted MCP connection.
- `.codex-plugin/plugin.json`: Codex manifest.
- `.cursor-plugin/plugin.json`: Cursor and Grok Build manifest.
- `mcp.json`: the hosted MCP connection Codex, Cursor and Grok Build use.
- `skills/boardrepo/`: the shared skill, `SKILL.md` with detail in `references/`.
- `assets/`: light and dark icons.

## Validate

From the package root:

```bash
claude plugin validate --strict .
```

To load it in Claude Code for one session:

```bash
claude --plugin-dir .
```

## Something missing or wrong?

Ask your assistant to report it: `send_feedback` sends the BoardRepo team a short report, and only when you agree.

## Links

- Documentation: <https://boardrepo.com/connect>
- Glama: <https://glama.ai/mcp/connectors/com.boardrepo/boardrepo>
- Privacy: <https://boardrepo.com/privacy>
- Terms: <https://boardrepo.com/terms>
- Support: <mailto:support@boardrepo.com>
