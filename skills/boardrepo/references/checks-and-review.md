# Checks and design review

Two different questions. Checks are KiCad's own DRC and ERC, plus fab-house limits. A design
review is BoardRepo's detectors reading the netlist. Report them separately.

## Stored checks

`get_checks` returns the stored result for the selected version: exact error and warning counts
per category and paged example violations.

- `ran: false` means no usable result, never a pass. `unavailable` means reports exist but cannot
  be read, and `lastRunFailed` means the last run failed: say which, not "never ran".
- Read `drcRan` and `ercRan`. A zero count with either false is a half-run.
- `ignoredChecks` are rules the author waived. They were never evaluated: say so.
- `converted: true` means DRC ran on a reconstruction of another EDA tool's board. Treat
  geometry results as indicative.
- `verdict` describes coverage, not quality.

## Fab houses

`get_checks` with `vendor` reads a stored fab check; `run_checks` with `vendor` starts one. The
`vendor` argument's description names the encoded houses and the layer counts each covers;
`list_fab_profiles` lists their exact limits where it is listed. A vendor with no profile for
the board's layer count answers unsupported: that means "not encoded", never "fails". These
checks cover copper, drill, annular ring and edge geometry only. Report which profile the
result used and the limits it evaluated.

## Running checks

`run_checks` is a real `kicad-cli` run on a worker every board queues behind.

- Call it only when `get_checks` says nothing is stored for this version and the answer matters.
  Never for each board in a search, never while one is running, never to re-run a stored result.
- `running`: read the result later with `get_checks`.
- `busy`: nothing started; call once more after `retryAfterMs`.
- `failed`: the run died. A re-run usually fails the same way, so report it instead of looping.
- Checks run only on the latest version. Earlier versions show what was stored for them.

## Design review

`review_board`, `get_findings` and `verify_claim` need review permission: the user's own boards,
or team boards with current permission. If the connection lacks own-board access, the call asks
the user to approve. Team boards also need **Include team boards**, which only a reconnect adds;
a team board hidden for that reason answers not found. A public link or team membership alone is not enough, and a stranger's public
board is excluded on purpose.

1. `get_checks`. Where it disagrees with a finding, it wins.
2. `review_board`. If the result says a review can run and points to the listed `refresh_review`
   tool, use that tool to start a review of the latest version. While a review is running,
   read its result later with `review_board`. Read `notChecked` for gaps in coverage.
3. Pass the `finding_ids` you will report to `get_findings` if listed, or to `review_board`
   when its schema offers that argument. Read the evidence, assumptions and limits.
4. `verify_claim` on every designator, net, pin connection and finding id you will name.

## Weighting findings

- `deterministic`: repeatable arithmetic on the netlist, certain only if the netlist is right.
  State it plainly, still as a detector observation, not a confirmed defect.
- `heuristic`: a pattern that is often right. Offer it as worth a look.
- `severity` is detector priority, not a confirmed defect.
- `authoritativeElsewhere` names the KiCad check that decides the question.
- `verifyWith` lists `read_schematic` or `read_pcb` calls that inspect the finding's anchors.
- A finding without anchors (`anchorsAvailable` or `verifiable` false) stays unconfirmed.

## verify_claim

It checks that the items exist and that the named connections are real, not that a conclusion
is right. It reads the schematic netlist and stored findings, not copper: ground via, track and
pour facts in `read_pcb` or `query_design` instead. Up to 25 of each kind per call, so verify everything in one or two calls. Refuted or
unknown items stay out of the answer as fact. Without a stored netlist every part, net and
connection is unknown: say that.
