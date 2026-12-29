### Feature

**You own the design and the code.** Build it in this chat. Hand a piece to a subagent only when it meets the bar in **Subagents**.

1. Trace the affected subsystem.
2. Settle the shape. Run `architect` when the design has real alternatives and is costly to undo (a public interface, stored data, ownership between modules). Otherwise sketch the types and signatures yourself.
3. If the work splits into independent pieces, write the split down before you start one. Name what must finish first, which pieces touch disjoint files, services, or layers, and any state they share. Split shared state by default (the **separate-before-serializing-shared-state** principle skill), and serialize only for real invariants. Skip this step when one pass is enough.
4. Implement. Choose the data shape and its organizing structure per **principle-model-the-domain** before you write logic: a state machine over scattered booleans, a table or registry over branching, a typed model over repeated shape assumptions. A piece you hand to a subagent runs on your configured feature model, and its brief names the file paths, the data shape, and the success criteria. Comments per **Comments**. Surgical edits, re-ground against the source for upstream-derived files. Port shared-primitive improvements to all consumers and verify each. Commit liberally.
5. Verify on the matching surface. "Inconclusive" or wrong-surface is not a pass. Flag it.
6. Rebase into small, ordered commits. Stack follow-ups.
   Use the **sequence-verifiable-units** principle skill, building, verifying, and committing each small unit before the next.
7. If the design is contested, `interrogate` before shipping.
8. Run **Opening a PR**.

Code-coupled work (one feature, one migration) has one owner, this chat. Fan-out is for slices that produce independent artifacts, such as audits, cross-subsystem investigations, and competing experiments.

**Reply:** what you built, what you chose and why, open decisions. Tables for design alternatives.
