# Saving and changing boards

Only on the user's request, and only for the user's personal boards. Team boards are saved in
BoardRepo or BoardRepo for KiCad, not through this connection. Writes need "Read and save my boards": if the connection lacks it, the
listed tool asks the user to approve when called. Never infer write authority from read access. Call
only tools the connection lists.

## Storing a project

| You are | Do this |
|---|---|
| a chat with no view of the user's files | new board: `import_github_board` for a repository under their linked GitHub account, otherwise `create_upload_link`; new version of a personal board: `create_upload_link` with the board |
| an agent that can read the folder, on a connection that lists `prepare_board_upload` | the ZIP flow below |
| an agent that can read the folder, on a connection that does not list it | as the chat row |

The ZIP tools are not offered on every connection. The ChatGPT app, Codex through it included,
never lists them.

`import_github_board` only creates boards: on a repository already on BoardRepo it returns the
existing board and saves nothing. For a new version without the ZIP flow, pass the board's
`handle/slug` to `create_upload_link` and tell the user to finish the upload.

A board that follows a GitHub repository updates from that repository's pushes. For "update it
from GitHub", ask the user to push there, or use a GitHub sync action if the connection offers
one. Warn before any upload or ZIP save to such a board: saving files by hand turns off its
automatic updates.

`create_upload_link` returns a link that works once, for 15 minutes, only for the account that
connected you. Show it to the user; do not open it yourself.

An empty `list_my_boards` on a connection that can store returns `nextSteps` in the order to
offer them.

## The ZIP flow

1. `get_board_upload_requirements`, with no board for a new one or the user's `handle/slug` for
   a new version. Follow its exclusions and limits. Include schematics, PCB, project settings,
   local libraries and models; leave out backups and autosaves unless asked.
2. ZIP the complete project folder.
3. `prepare_board_upload`. It returns a signed PUT URL valid for 5 minutes. Keep it secret: never
   show or log it.
4. PUT the exact ZIP with the returned method and headers, no BoardRepo token.
5. `commit_board_upload` with the same metadata and `operationId`.

After a timeout or lost response, call `get_board_operation` with the same `operationId` and
retry the same commit. Never invent a new operation. `pending` means accepted and still running.
`head_moved` means someone saved meanwhile: read the newer version and reconcile first.

New boards are unlisted (anyone with the link). Updates keep the board's visibility, so an
update to a public board is public. Saved is not rendered, and rendered is not reviewed: report
each state as the result gives it.

## BOM sheet edits

On the user's own boards only. Call `get_bom` first and name each line by its `part`; pass the
`sheetVersionId` it returned. `update_bom_cells` changes MPN, manufacturer, supplier code, link,
datasheet, alternate, notes and custom columns. Value, footprint, references and quantity come
from the design and cannot change here. Write only values you verified, then read them back.
Ask before `add_bom_column` or `remove_bom_column`.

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

## Manufacturing

Manufacturing package and order tools appear only on some connections. Use them as their
descriptions say, only on request. Never pay, place an order or accept terms as part of a
review or a release.
