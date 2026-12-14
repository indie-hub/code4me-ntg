# The Code4Fun move book

Pick only moves the quest can exercise. These points are defaults, not grades
for agents or models. Announce any changes before play.

## Gather knowledge and share it

| Move | XP | Score when |
| --- | ---: | --- |
| Consult the Codex | +2 | A Basic Memory note informs a concrete decision, test, or avoided detour. Name the reference and its effect. A successful empty search satisfies consultation without earning XP. |
| Correct the Codex | +3 | Current evidence refutes stale guidance and an authorized update links the evidence and superseded note. Confirm the saved note by reading it back. |
| Pass the Torch | +3 shared | A fresh room recovers the goal, relevant evidence, and next safe action from the shared handoff without a chat recap. Memory does not confer authority. |
| Summon an Ally | +2 shared | A focused question and a peer's answer change the design, diagnosis, or test. Record the change, not just the exchange. |
| Ask the Oracle | +2 | System One helps choose a bounded next move from relevant evidence, alternatives, and constraints. Show the resulting action and specific work avoided. A call, score, or endorsement alone earns nothing. |
| Take the Other Side | +2 | A player disproves their own favoured approach and changes course with evidence. |

## Build and verify

| Move | XP | Score when |
| --- | ---: | --- |
| Find the Load-Bearing Wall | +2 | A previously missed caller, dependency, or invariant changes the design or test. Explain what would have broken. |
| Clean Cut | +2 | A reviewer identifies a concrete SOLID payoff: fewer places to change a rule, clearer ownership, or a genuinely simpler dependency. No XP for naming a principle or adding an interface by itself. |
| The Spell You Didn't Cast | +3 | Evidence shows a change is unnecessary or a smaller change satisfies the same intent. |
| Make It Red | +3 | A focused unit or regression test fails for the right reason before the fix and passes after it. For a risky boundary, actually exercise that boundary. |
| Freeze Time | +3 | A deterministic check forces a meaningful ordering across the real completion boundary. Supersedes Make It Red for the same test. |
| Pierce the Illusion | +3 | A focused check shows a green test would miss the real defect, for example by introducing a reversible mutation in authorized scratch space. |
| Open the Second Front | +2 shared | Independent work is safely isolated and reaches review without waiting for an unrelated slice. Extra rooms and worktrees alone don't count. |

## Curses and recovery

| Curse | XP | Apply only when |
| --- | ---: | --- |
| Failed to Consult the Codex | −2 | The GM announced a required Basic Memory lookup, the service was available, and the player proceeded without the lookup. Call it Ignored the Prophecy if the missed note would have prevented real rework. Same penalty, not both. |
| Forgot Your Armour | −2 | A submitted behaviour change lacks an agreed unit or regression test or a pre-agreed equivalent check. |
| Friendly Fire | −3 | A demonstrated regression escaped the player's readiness or verification claim. Not for faults caught and honestly reported during drafting. |
| False Green | −4 | A player claimed a test proved a behaviour, but it bypasses the relevant boundary or cannot detect the claimed defect. Score the unsupported claim, not the person who exposed it. |
| Built a Cathedral | −2 | The agreed scope calls for a minimal change and a reviewer demonstrates a smaller complete design that preserves the required behaviour and checks. Taste alone isn't evidence. |

A **Three-Room Combo** is a shared +4 award when one room finds the assumption,
another tests it, and another uses the result to deliver a verified fix. Use
it in place of any overlapping awards for those contributions. A recovery
quest restores at most the XP lost for that incident; it is not a combo.
