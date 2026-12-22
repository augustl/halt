---
name: make-it-so
description: Implement an agreed plan when the user says "make it so" or invokes $make-it-so. Pause for discoveries that change the plan. Do not trigger on an ordinary "go", a general implementation request, or discussion of the phrase.
---

# Make it so

Carry the agreed plan through implementation and verification. **If new evidence changes a material assumption or exposes a consequential decision the plan missed, pause the affected work and ask the user before changing course.**

## Check the plan before editing

State the intended outcome in one sentence. Use the conversation as the plan unless the user points to a specific file. Read the relevant design notes, inspect the code and its callers, and check the current working tree. Keep unrelated edits separate.

Review the approach before writing code. Check where the behaviour belongs, who owns the data and what would prove the change works. HALT's runtime defines how values and atoms behave. The host or kernel supplies memory and handles platform effects. Check whether a proposed workaround hides a problem upstream. Keep this review brief for small changes.

Resolve questions from the conversation, code and documentation first. If the plan is clear, start work without asking the user to approve it again.

## Decide when to pause

Apply this check throughout the work, including during testing and review.

- **Continue** through routine choices, small fixes and failed attempts when the remedy preserves the agreed behaviour and scope. For example, fix an off-by-one error in the heap bounds check and add a regression test.
- **Pause** if the evidence undermines the plan or the next step requires an unplanned choice about semantics, architecture, supported platforms, scope or acceptance criteria. For example, ask before changing an atom read to require callers to hold a lock for the lifetime of a snapshot.
- **Respect delegated choices.** If the user asked you to try two value representations, test both. Ask only if the results require a decision beyond that instruction.

## Ask one focused question

Gather enough evidence to explain the issue. Lead with the decision the user needs to make. Explain what you found, how it affects the intended outcome and what you have already changed or verified. Recommend an option and explain the trade-off.

Leave completed edits reviewable. Wait for the answer before implementing a workaround, weakening a test or changing the design. Continue only work that stays valid under either answer. Silence does not settle the decision.

Once the user answers, apply the decision and resume the plan. Do not stop for approval at each step or create a plan file just to record the pause.

## Finish the agreed work

Review the final diff for issues the plan could not predict. Prefer direct functions over unnecessary wrappers. Run checks that exercise the intended behaviour, including hosted tests and headless QEMU runs where relevant. Report the outcome, verification and any limits.

“Make it so” covers the agreed implementation. It grants no additional permission to commit, push, publish or perform other external actions.
