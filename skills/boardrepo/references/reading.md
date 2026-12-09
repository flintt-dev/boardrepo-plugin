# Reading a BoardRepo design

## Schematic versus copper

- `read_schematic` is the designer's wiring: components, nets and pins. Without it you are
  recalling a datasheet, not reading this board. Start with no focus to get the net index, then
  ask with `ref` or `net`. Net names are the schematic's (`/CC2`, `Net-(U1-Pad3)`); a miss lists
  the nearest names, so list nets first rather than guessing.
- `read_pcb` is copper: pads, vias, tracks, layers and routed length. It does not hold pours;
  use `query_design` with `["kicad_pcb","zone"]` for those.
- Neither is a manufacturer pinout. They are the connections in this design.

## Do not parse raw KiCad files for connectivity

A `.kicad_sch` or `.kicad_pcb` is an s-expression. Working out a net from it is slow, costs many
tokens and is wrong on hierarchical sheets, global labels and vias. `read_schematic` and
`read_pcb` already solved it. Use `read_file` for READMEs, configs and `.kicad_pro` design
rules and net classes. A binary file comes back as a download link where one is allowed, never
as contents: never claim to have read one.

## Still computing

`read_schematic` on a board whose nets are not ready returns the parts list and a note. That is
not an empty board and not an error: continue with the components and try again shortly.
`read_pcb` does the same for copper. Say that it is computing; never infer vias from the
schematic or nets from file text.

## BOMs

A project can hold several boards. When `get_bom` returns `boards`, each line names its `root`:
summarise per board (pass `root` for one), never as one merged list. `derivedFromPcb` means the
lines came from footprints, so MPNs may be missing. `get_bom` has no prices or stock.

## Structure queries

`query_design` takes a path from `list_board_files` and a `select` path from the root, such as
`["kicad_pcb","layers"]` or `["kicad_sch","lib_symbols"]`. Run one call at a time and keep
`depth` at 3 or less on a `.kicad_pcb`.

## Paging and limits

Lists are paged (`cursor`, `nextCursor`, `nextOffset`). Fetch more only when the question needs
it, and say when an answer covers only the first page or a truncated result.

## Converted boards

A board converted from Altium says so (`derivedFromConversion`, `convertedNote`). Treat its
geometry as a reconstruction and pass that caveat on.

## Embedded viewer

`show_board` opens a board, its history or a comparison where the client supports MCP Apps.
Find the part or net with the read tools first, then pass `focus` (`view` plus `refs`, `nets`
or `areaMm`) and the sheet or document the user asked for. For an earlier version pass its
versionId as `versionId`; without one the viewer opens the latest. A viewer opening is not evidence that
checks passed. Still list the boards you cite with their URLs: not every client shows the card.
