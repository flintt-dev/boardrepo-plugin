# Changelog

All notable changes to the BoardRepo plugin package are recorded here.

## [1.3.2] - 2026-12-26

- `SKILL.md` and `references/saving.md` say that a new board always needs every file, and that `fileMode`
  "changes" is only for a board that already exists. They called "changes" the only right choice after a
  download that left files out, which is refused for a new board.

## [1.3.1] - 2026-12-26

- `SKILL.md` and `references/saving.md` say when ChatGPT, or Codex through the ChatGPT app, pushes with
  `push_board`: only where the connection lists it.
- `SKILL.md`, `references/saving.md` and `references/changes.md` say what goes in the ZIP: the whole folder
  for a new board, only the changed files with `fileMode` "changes" for a board or branch that exists. They
  said to ZIP the whole folder every time, which is refused after a download that left files out. They also
  say what to do when the server answers that the ZIP omits files.

## [1.3.0] - 2026-12-23

- Codex connects to BoardRepo itself (`mcp.json`) instead of through the ChatGPT app. Through the app it
  could not push files, work on branches or change team boards. The app mapping `.app.json` is gone.
- The README has a Connect table for every assistant.
- `SKILL.md` and `references/saving.md` say how to save to a team's board
  (`prepare_organization_version`, `publish_organization_version`, or a Change). They said a team board
  could not be saved through this connection.
- They also say what Codex does when it is connected through the ChatGPT app, and when to offer
  `send_feedback`.

- `references/saving.md` and `references/changes.md` say that every ZIP save names the push its files were
  made from (`filesFromVersionId`, or `filesFromRevision` on a branch), and what to do when the server
  answers that a newer push exists. They also say what to name for files from the user's own folder.
- `references/changes.md` says that a plain Update from Main by the user and a review request leave the
  Change open to the assistant's pushes, that each push needs its own review request, and what
  `sharedCause` and `session_ended` mean. It said a review request ended the right to push.
- `references/saving.md` says what `rewritten_addresses` means and how to clear it.
- `SKILL.md` and `references/saving.md` say what `import_github_board` does now: it starts nothing and
  stores nothing, and names the Import from GitHub page where the user imports the repository.
  They said it creates boards and returns the existing board for a repository already imported.
- `references/saving.md` says new boards are private. They were unlisted (anyone with the link)
  until Unlisted stopped being offered.
- Added the Change workflow: `list_changes`, `get_change`, `compare_change`, `start_change`,
  `push_change`, `propose_change_update` and `request_change_review`, in
  `references/changes.md`. It says what an assistant may never do (approve, merge, push to a
  shared Change) and what each refusal means.
- The guidance names only the tools the server lists now: `review_board` with `finding_ids`,
  `refresh_review` and `edit_bom_sheet`. The "if listed" branches for `get_findings`,
  `list_fab_profiles`, `update_bom_cells`, `add_bom_column` and `remove_bom_column` are gone.

## [1.2.0] - 2026-12-08

- Rewrote the skill against the current server: a short `SKILL.md` that routes each question to one
  tool, with detail in `references/reading.md`, `references/checks-and-review.md` and
  `references/saving.md`. It adds verifying before stating facts, version comparison and saving only
  on request, and names only tools callable on both current tool sets.
- Added the Cursor and Grok Build manifest and `mcp.json` to this package, so the public mirror has one
  source. The Cursor manifest now loads the skill (`skills` was empty).
- One description and keyword set across the Claude, Codex and Cursor manifests. The README is
  user-facing and says what the plugin sends where; maintainer notes moved to `integrations/mcp/submissions/`.
- The skill follows the server's step-up rule: a listed tool that needs more access is called on
  request and asks the user to approve, instead of the agent sending them to reconnect.
- Copper facts are grounded in `read_pcb`, not `verify_claim`; the viewer is pinned with `versionId`;
  team boards need **Include team boards** on reconnect; a new version without the ZIP flow goes
  through `create_upload_link`, since `import_github_board` only creates boards. Saving covers
  personal boards only, and a manual save to a board that follows GitHub turns off its updates.
- The ChatGPT app, Codex through it included, stores boards through `import_github_board` or
  `create_upload_link`; the ZIP path is used only when the connection lists it.
- Correction to 1.0.0, which said "all 15 MCP tools": the default tool set defines 42 today, rollouts
  add more, and a connection's `tools/list` is the set that applies to it.

## [1.1.1] - 2026-10-20

- Added a portable OpenAI submission ZIP builder with the hosted MCP endpoint and OAuth discovery.
- Added embedded board views, BOM updates and named-release guidance, conditional on live tool availability.
- Updated reviewer fixtures for release retries and disabled manufacturing quotes.

## [1.1.0] - 2026-10-02

- Documented `import_github_board` and `create_upload_link`, the two ways an assistant without file
  access stores the user's board, and the `nextSteps` an empty `list_my_boards` returns.
- Added both tools to the OpenAI and Claude submission manifests.
- Documented `compare_board_versions` and the `version` argument every read tool takes.

## [1.0.0] - 2026-08-24

- Added one shared BoardRepo workflow skill for ChatGPT, Codex, Claude Code, and Claude Cowork.
- Added the OpenAI manifest and registered MCP app mapping for the universal ChatGPT and Codex
  Plugins Directory.
- Added the Claude manifest with an inline connection to BoardRepo's hosted MCP server.
- Added the approved BoardRepo light and dark icons.
- Documented OAuth access boundaries and the observational behavior of all 15 MCP tools.
