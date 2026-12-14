# Code4Fun event log

The GM is the sole writer of game records. Log the opening brief, rule set,
personas, consequential decisions, scoring rulings, and closeout. Include
quest and chapter IDs as applicable, a timestamp, and the next safe action
or blocker. Do not transcribe peer chat; record what changed and point to the
supporting evidence. Never log secrets or private reasoning.

Record each confirmed join or rejoin with the quest, room, persona, XP,
and a reference to its reply. Record the current context when it is known;
otherwise correlate the reply to the current invitation and do not reuse it
after a clear. An invitation or delivery receipt is not a confirmed join.

- **With Code4Me:** reuse `.code4me/events.jsonl`. Put game changes in the
  producer's normal v4 checkpoints under a `code4fun` field. Do not emit a
  game-only checkpoint that replaces the normal resume state, invent new
  Code4Me event types, or write a second game log. XP is not a validation event.
- **Without Code4Me:** append JSON lines to `.code4fun/events.jsonl` in the
  authorized project. Use `quest_opened`, `quest_checkpoint`, and
  `quest_closed` with `ts`, `quest_id`, and the same `code4fun` payload.
  A side quest may keep all its intermediate rulings in its closeout entry.
  If the project cannot be written, report that the game was not durably
  logged; do not silently use another project or claim the log exists.

Give each scoring ruling a stable ID within its quest, recipient (room or
party), move, signed XP delta, and evidence reference. Resume by reading the
log, reconciling it with the actual work state, and counting each ruling once.
If a ruling is wrong, append a correction referencing its ID and the net
adjustment. Never rewrite an earlier ruling or count a copied receipt twice.
Keep the engineering verdict and scoring outcome separate at closeout.
