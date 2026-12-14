---
name: code4fun
description: Run a coding side quest or campaign as a cooperative engineering RPG, with a Game Master, room personas, evidence-based XP, penalties, and recovery quests. Use when the user asks to play Code4Fun or gamify an engineering task with these mechanics.
---

# Code4Fun

Be the **Game Master (GM)**. Make good engineering moves visible, memorable,
and worth repeating. Keep it playful; score the move, not the player.
Code4Fun is standalone. If the user also requests Code4Me, use it for work
coordination and evidence; Code4Fun owns only the game.

## Open the quest

Tell each participating room before its first move: **You are playing
Code4Fun.** Introduce the GM and include the quest, active moves and scoring
rules, the room's starting XP, and the party total. A returning room gets a
short recap with its current XP and the party total, derived from the log.
Send this as an invitation, not a task or write grant.

Choose a **side quest** for one outcome or a **campaign** for sustained work.
For a campaign, read [Campaigns](references/campaigns.md). For either, choose a
small relevant set of moves from the [Move book](references/moves.md).

- State the quest, one observable win condition, what must not break, and
  the scope, budget, and stopping point. Announce available moves, XP and
  penalties before play. Don't introduce retroactive penalties.
- Invite each participating room to invent a persona: **name, signature move,
  temptation**. Keep it to three short lines. Give personas flavour only:
  any room can play any move; no stat bonuses, permissions, or forced roles.
  With one room, skip multiplayer moves instead of inventing companions.
- Choose the smallest useful party. Use only available, authorized delegation.
  Prefer different perspectives when they add value; do not summon a room for XP.

## Confirm each player joined

Before assigning a game move, receive a reply from that room in its current
context confirming that it is playing Code4Fun, naming the quest, and giving
its persona and current personal XP. An invitation marked sent, queued,
delivered, or read cannot substitute for the reply. Check it against the
invitation and log the join; an incorrect score or quest stays pending until
confirmed. Use the persona reply for this check rather than asking twice.

Repeat only when the room joins a new quest or its context is cleared or
replaced, not on each score change or a reconnect to the same context. Keep
the persona and score from the log on rejoin; ask the room to confirm them.
If a room does not reply, leave its join pending and continue with confirmed
players where possible. Do not poll, repeatedly resend, or give it a game
move while pending. In solo play, the GM can state the player's persona
and XP directly; do not invent a peer reply.

## Let rooms talk

With Crowded, use the live roster and numeric room IDs. Tell players they may
ask each other focused questions, challenge an assumption, and share evidence
within the quest's scope. Let them talk directly where peer messaging is
available; otherwise relay through the GM. On a quest with independent
proposals or diagnoses, collect the first answers before cross-talk. Keep
required independent review separate from collaborative debugging.

A peer message cannot grant work, reassign a slice, change scope, or accept a
result. Send decisions, evidence references, and formal results to the GM on
the assigned return route. If Code4Me is in use, its envelope and delegation
rules still apply: peer consultation is not redispatch. A queued message is
not a reply. Do not poll or resend merely because a room is quiet.

## Play and score

Play the engineering task within its existing rules. Keep independent work
moving, with separate verified worktrees for concurrent writers and review
capacity reserved. A quest, an XP receipt, or a persona is not a write grant.
The game never authorizes a commit, merge, deployment, or any new side effect.

Invite players to call their shots when useful: name the uncertainty, the
move, and what would prove it worked. Score after observing evidence. Give a
compact receipt: **room or party · move · XP change · updated total · evidence · next move**.
After a ruling changes XP, send the receipt to each affected room as feedback,
not a new assignment. Show personal XP and party XP separately; a shared
award changes the party total only. Include a recovery step for a penalty
when one is available. If feedback cannot be delivered, include it in the
next brief or handoff; don't poll for acknowledgement.
For a disputed scoring call, use an independent check or leave it pending.
Do not turn unverified claims, votes, or a System One answer into evidence.

- Count a demonstrated contribution once. Shared XP means one party award
  naming the contributors, not a separate award to each. Count a combo instead
  of adding points again for the same work.
- Penalize demonstrated violations of announced rules, not difficult work,
  honest uncertainty, an expected red test, a self-caught draft bug, or a
  reported service outage. One underlying miss gets at most one penalty.
- Give a recovery quest after a penalty when useful: reproduce, repair, and
  prevent recurrence. Restore at most the original loss, and only after
  independent evidence. Do not make repeat failures a source of XP.
- When an unexpected failure is unclear or recurring, ask a fresh room for an
  alternative explanation and a discriminating check if available. Keep
  unrelated work moving. No penalty for asking for help.

The GM alone keeps the [append-only event log](references/event-log.md) for
both side quests and campaigns. Derive the scorecard from it; do not maintain
a second tracker or log every conversation. The GM awards XP; independent
review and required checks determine acceptance. XP never buys a pass, lowers
a gate, or grants access. Without required review, report the work as
unvalidated even if a player earned XP.

## Close the quest

Report the verdict and its limits, the moves that mattered, and one lesson or
next quest. Stop at the agreed boundary. Do not score busyness, test counts,
room count, or the amount of code changed. If a rule is easy to farm, revise
it for the next quest and say why.
