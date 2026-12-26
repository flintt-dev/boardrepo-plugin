# Saving and changing boards

Only on the user's request. Writes need "Read and save my boards", and on a team's boards also the
team boxes on the consent screen: if the connection lacks them, the listed tool asks the user to
approve when called. Never infer write authority from read access. Call
only tools the connection lists.

## Storing a project

| You are | Do this |
|---|---|
| a chat with no view of the user's files | new board: `create_upload_link`, or for a repository on GitHub `import_github_board`, which only names the page where the user imports it; new version of a personal board: `create_upload_link` with the board |
| an agent that can read the folder, on a connection that lists `prepare_board_upload` | the ZIP flow below |
| ChatGPT or Codex, on a connection that lists `push_board` | "push_board" below |
| Codex, on a connection that lists neither | "Connect Codex directly" below, or as the chat row |
| an agent for a team's board | "Team boards" below |

The ZIP tools are not offered on every connection. The ChatGPT app, Codex through it included,
never lists them. It may list `push_board` instead.

## push_board

Only on some connections of the ChatGPT app. It saves a ZIP you attach as `archive`, to the user's own
boards only.

1. Make the ZIP as "What goes in the ZIP" below says: the whole folder for a new board, only the changed
   files for a new version.
2. A new board: `name` and `visibility` "private". A new version: `board`, its current `visibility`,
   `fileMode` "changes" and `filesFromVersionId`, the push the files came from (step 1 of the ZIP flow says
   how to know it).
3. `message` says what changed; `operationId` is a new UUID. Keep both, and the same ZIP, for every retry.
4. `state` "pending" means accepted and still running: follow it with `get_board_operation`.

If the ZIP cannot be downloaded, attach it again with the same `operationId`; if that fails too, use
`create_upload_link`.

## Connect Codex directly

Codex reached through the ChatGPT app can read boards, but it cannot work on branches or change team
boards, and it can send files only where `push_board` is listed. Connected directly, it can do all of
it. Tell the user this, and if they agree run:

```bash
codex mcp add boardrepo --url https://boardrepo.com/mcp
```

It opens a browser sign-in. The user chooses "Read and save my boards" and, for team boards, the team
boxes. Then they turn the BoardRepo app off in Codex and start a new task, which lists the ZIP tools.

## Team boards

A connection with the front tools (`find_actions`) saves to a team's board in two ways:

- A push to Main: `prepare_organization_version`, step `requirements` and then `prepare`, PUT the ZIP
  as in the ZIP flow, then `publish_organization_version`. It returns a link; nothing is saved until
  the user opens it and confirms. Admins can always save this way, Can edit members unless the board
  needs approval for merges into Main.
- A Change, when the team wants review first: [changes.md](changes.md).

`import_github_board` starts nothing and stores nothing. It answers `github_review_required` with
the address of BoardRepo's Import from GitHub page and the repository to pick; the user imports it
there themselves, after reviewing its README link. Give them the address and the repository, and do
not call it again expecting a board. It ignores `visibility` and `keepUpdated`. For a new version
without the ZIP flow, pass the board's `handle/slug` to `create_upload_link` and tell the user to
finish the upload.

A board that follows a GitHub repository updates from that repository's pushes. For "update it
from GitHub", ask the user to push there, or use a GitHub sync action if the connection offers
one. Warn before any upload or ZIP save to such a board: saving files by hand turns off its
automatic updates.

`create_upload_link` returns a link that works once, for 15 minutes, only for the account that
connected you. Show it to the user; do not open it yourself.

An empty `list_my_boards` on a connection that can store returns `nextSteps` in the order to
offer them.

## What goes in the ZIP

| You are saving | ZIP | `fileMode` |
|---|---|---|
| a new board | the whole project folder | "whole", or leave it out |
| a new version of a board | only the files you changed or added, at their project paths | "changes" |
| a new version, when you hold every file of the push you started from | the whole project folder also works | "whole" |

A new board always needs every file. After a download that left files out (only what changed since a push, or
no 3D models), download every file again without filters before you save it as a new board. BoardRepo cannot
tell that files are missing and would save the board without them.

`fileMode` "changes" is only for a board that already exists: it keeps every file you did not send. After a
download that left files out, use "changes" for that board, because your folder is not whole.

Name a file in `deletedPaths` only when the user wants it removed, with either mode. A rename is the new
file in the ZIP and the old path in `deletedPaths`. Never list a file because your download or your ZIP
does not have it. Send the same `fileMode` and `deletedPaths` in every step of one save.

Paths in the ZIP are the board's own paths. Never add a top folder that the board does not have: with
"changes" that would save a second copy beside the real files.

"The ZIP omits files" means nothing was saved. ZIP only the files you changed or added and send them
with `fileMode` "changes", the `deletedPaths` the user asked for and a new `operationId` (`operationKey` on
a branch). If the tool does not take `fileMode`, download every file again without filters, make your change
there and send the whole folder.

## The ZIP flow

1. `get_board_upload_requirements`, with no board for a new one or the user's `handle/slug` for
   a new version. Follow its exclusions and limits. Include schematics, PCB, project settings,
   local libraries and models; leave out backups and autosaves unless asked.
   For a new version, note which push the files came from: the `versionId` that `pull_board` gave
   with them (the read tools give it as `version.id`). Send it as `filesFromVersionId` in steps 3
   and 5. Do not send the latest push unless the files are from it. For a next save from the same
   files, it is the `versionId` the last save returned.
   Files from the user's own folder that no push is noted for: pull the board, compare, put the
   user's changes onto the pulled files, and name the push you pulled. Never name a push you did
   not compare the files with.
2. Make the ZIP: the whole folder for a new board, only the changed files for a new version (above).
3. `prepare_board_upload`. It returns a signed PUT URL valid for 5 minutes. Keep it secret: never
   show or log it.
4. PUT the exact ZIP with the returned method and headers, no BoardRepo token.
5. `commit_board_upload` with the same metadata, `fileMode`, `deletedPaths` and `operationId`.

After a timeout or lost response, call `get_board_operation` with the same `operationId` and
retry the same commit. Never invent a new operation. `pending` means accepted and still running.
`head_moved` means the board has a push newer than your files, and names it: pull that push, make the
change in its files and save again with its `versionId`. `source_push_required` means the save did not
say where its files came from. If you do not know, pull the latest files and redo the change in them.
`rewritten_addresses` means the files hold web addresses as the reading tools show them (`hxxps:`),
and names the file, the line and what stands there. Make the change in the exact files from
`pull_board`. If those hold it too, it was damaged earlier: write the real address in that place.

New boards are private (only the owner and connections they approve can open them), except an import of a public GitHub repository, which is public. Updates
keep the board's visibility, so an update to a public board is public. Saved is not rendered,
and rendered is not reviewed: report each state as the result gives it.

## BOM sheet edits

On the user's own boards only. Call `get_bom` first and name each line by its `part`. Pass
the returned `sheetVersionId` to `edit_bom_sheet` with `action` set to `set_cells`. Editable fields include MPN,
manufacturer, supplier code, link, datasheet, alternate, notes and custom columns. Value,
footprint, references and quantity come from the design. Write only verified values, then read
them back. Ask before adding or removing a column. Use `edit_bom_sheet` with `add_column` or `remove_column`.

## Releases

`list_board_releases` lists named releases on a board the connection can read. The latest
is the newest active one. On supported connections, `create_board_release` asks the
signed-in Personal board owner to name one published Main version. Pass an explicit
version selector when the user names a version. `yank_board_release` asks the owner to
permanently withdraw the exact release the user named. The release stays in history.
Both requests need the user's active board-history `runId` for this connection and
Personal save consent. In the ChatGPT app or another unsupported host, send the owner
to the board's Releases tab in BoardRepo.

Show the owner `confirmUrl` and `expiresAt` and let them open the link and decide in
BoardRepo. The owner can enter a title and notes for creation and must provide a reason
for withdrawal. The release stays unchanged while `needs_confirmation` is pending.
Use a UUID `requestId` for both requests. For an older withdrawal sent without one,
the tag and run identify the request. After a decision or interrupted response, repeat
the same input, including the original `requestId` if supplied. If the outcome remains
uncertain, read back the release history before requesting another decision.
