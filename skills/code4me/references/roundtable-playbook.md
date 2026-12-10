# The Roundtable Playbook

**Use diverse perspectives to make better decisions, run independent work in parallel, and act on evidence as soon as it arrives. The goal is more validated work with less waiting.**

This playbook defines Roundtable: a way for a coordinator and several independent agents to turn a task or open question into small, verifiable steps. The agents compare ways to do the work, carry out the steps that are ready, and bring results back to shape the next decision. You do not need a complete plan before useful work starts.

**Frame → Gather proposals → Refine and split → Act → Gather evidence → Decide again.** Keep unrelated slices moving. Bring a question back only to the people who can help answer it.

## Frame the task

The human sets the outcome, a concrete success example, what must not break, and the authority and budget for the run. The moderator keeps that brief, the current decisions, and work ownership in one shared record. For an open question, an evidence-backed answer may be the final result; a code change is not mandatory.

## Ask several rooms how they would build it

For a meaningful design choice, ask two or three rooms for short independent proposals before showing them each other’s answers. Seek different vendors or relevant perspectives so the proposals surface different assumptions. Ask for the concrete change, the affected interfaces, who owns the state, what happens on failure, and which test would catch a broken implementation. Ask what could ship independently and which assumption is most likely to be wrong. Use fewer rooms for obvious work; add a perspective only if it could change a decision.

Collect the proposals. Ask a reviewer to name one idea worth borrowing and the strongest objection that could change the approach. Combine the good parts instead of picking a winner wholesale. Settle factual disagreements with source or a focused probe, not a vote. If an objection remains, record what would resolve it. Do not require unanimity on a reversible choice.

When a contribution changes the design, task split, or test, note the contributor and the change in the existing decision or checkpoint. Do not log every opinion.

## Turn the design into executable slices

Split after agreeing on the interfaces and responsibilities the slices share. Give each slice one useful outcome, a clear boundary, known dependencies, an owner, and a focused check. A slice can be a probe, a test, or a production change. Keep tightly coupled work together.

Grant independent slices in parallel when capacity allows. Give parallel writers separate verified worktrees and one active writer per checkout. Reserve independent review capacity, and stagger heavy checks if they contend for the same machine. A proposal is not permission to write.

Collect results as they arrive: the exact target, what changed or was learned, what was checked, and what remains uncertain. Expose the next ready slice without waiting for the whole batch. Reopen only the decision that new evidence changes.

## When a check fails

Distinguish an expected red regression test from an unexpected failure. For an unexpected failure, capture the exact command, revision, environment, expected result, and observed result. Ask the implementer what they think happened. If the cause is unclear, disputed, or recurring, ask a different room, preferably from another vendor, for an independent diagnosis. Give them the evidence, not just the first room’s conclusion. Ask for one plausible cause and the cheapest check that could disprove it.

Use that check to choose the next move. Return a local mistake for a focused repair. Correct a test expectation only when the requirement supports it. If the approach is wrong, reopen that decision or hand the slice to a fresh implementer once the old write claim is safely closed and its work preserved. If the investigation no longer fits the agreed budget, isolate the blocked slice and keep unrelated work moving.

## Let System One choose routine next moves

Within the mandate the human set, let System One choose among eligible actions: run a probe, ask one targeted question, proceed, request fresh diagnosis, repair, or defer. Give it compact evidence, real alternatives, and a ‘not enough evidence’ option. Use deterministic rules when they already decide. A call should displace a deeper investigation, an unnecessary round, or a human tie-break. Record the chosen action and what work it actually displaced.

The harness enforces scope, dependencies, ownership, and required checks. System One cannot grant new authority, waive a gate, establish a fact by scoring it, or approve its own work. When uncertain, prefer a cheap discriminating check or a safe reversible move. Fall back to the moderator if the provider is unavailable. Involve the human when intent is materially ambiguous, a trade-off changes the agreed outcome, or the next action needs new authority.

## Review and finish

For risky changes, exercise the real boundary early. Show that the focused regression test detects the broken behaviour; where useful, reintroduce the defect in scratch and confirm the test turns red. Do not fake the component whose behaviour you claim to prove.

An independent reviewer checks the exact change, connected behaviour, and whether the tests prove the claim. Prefer cross-vendor review where available. Integrate verified slices, then run the required checks on the combined result. Reuse trustworthy execution evidence when it still applies, but make an independent judgment. Say what was verified and what was not; do not turn a focused pass into ‘nothing can break’.

**Working rule:** every return to the table produces a next action, a precise blocker, or a stop. Measure the pilot by time to a validated result, test failures that escaped to review, repair rounds, and how often System One avoided a human intervention or expensive investigation. Do not count votes or questions as progress by themselves.
