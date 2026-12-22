# Working on HALT

Read the [project overview](README.md) and [research plan](docs/plan.md). HALT explores what an operating system could look like if all values were immutable. Choose a small experiment that teaches us something about that question. Production readiness is outside the goal of this project.

When the user says “make it so” to start an agreed plan, use the [make-it-so skill](.agents/skills/make-it-so/SKILL.md). Handle routine decisions yourself. If new evidence changes the plan, pause the affected work and ask the user before changing course.

## Lead with the result

Use the inverted pyramid for documentation, commit messages, review notes and status updates. Give the reader the outcome or decision first. Explain why it matters next. Put supporting detail and alternatives last. A reader who stops after the first paragraph should still know the main point.

- Give each page and section a clear purpose. Use headings that help readers find an answer.
- Use plain technical English. Prefer active verbs, short sentences and one term for each concept. Use exact technical terms when they help. Treat Simplified Technical English as guidance and let the text sound natural.
- Say who does what. For example, “The collector keeps the snapshot alive while a reader holds it” tells the reader more than “Snapshot safety is guaranteed.”
- Distinguish working features, design decisions and ideas to try. Explain a constraint where it affects the reader.
- In a procedure, state the goal and prerequisites first. Keep the actual steps in the order the reader performs them.

Use the [commit skill](.agents/skills/commit/SKILL.md) for commit messages and requested commits. Check local Markdown links when editing documentation.

## Keep the runtime portable

Use the same runtime for hosted processes and the standalone kernel. Keep boot code, device access and host OS calls outside it. Start with a caller-supplied memory arena. Run fast tests on the host and check the same deterministic cases under QEMU as the test harnesses become available.

## Preserve the value model

- Model state as a succession of immutable snapshots. Follow Clojure's distinction between an atom and its current value. Publish a complete value in one step. Readers can keep their previous snapshot.
- Keep private construction and memory management inside the runtime. The intended Lisp-like system language exposes values and controlled operations on atoms. Keep raw addresses, pointer arithmetic and shared mutable buffers out of that interface.
- Treat garbage collection as part of the model. Account for references held by readers as well as values reachable from atoms.
- Distinguish permission to read a value from permission to change an atom. Authorized processes can share immutable data without defensive copies. Test the cost of fork and the safety of relocation before claiming either benefit.
