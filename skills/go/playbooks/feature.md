### Feature

**You own the design and the code.** Build it in this chat. Hand a piece to a subagent only when it meets the bar in **Subagents**. The tests are the exception, and **Tests** below says who writes them.

1. Trace the affected subsystem.
2. Settle the shape. Run `architect` when the design has real alternatives and is costly to undo (a public interface, stored data, ownership between modules). Otherwise sketch the types and signatures yourself.
3. Pick the test path and write the test spec, per **Tests**. On the independent path, post the spec to the user, then start the test agent, before you write any logic. On any path, if the feature is large or a point you decided is a product call, ask the user first.
4. If the work splits into independent pieces, write the split down before you start one. Name what must finish first, which pieces touch disjoint files, services, or layers, and any state they share. Split shared state by default (the **separate-before-serializing-shared-state** principle skill), and serialize only for real invariants. Skip this step when one pass is enough.
5. Implement. Choose the data shape and its organizing structure per **principle-model-the-domain** before you write logic: a state machine over scattered booleans, a table or registry over branching, a typed model over repeated shape assumptions. A piece you hand to a subagent runs on your configured feature model, and its brief names the file paths, the data shape, and the success criteria. Comments per **Comments**. Surgical edits, re-ground against the source for upstream-derived files. Port shared-primitive improvements to all consumers and verify each. Commit liberally.
6. Run the tests and settle each failure, per **When a test fails**.
7. Verify on the matching surface. "Inconclusive" or wrong-surface is not a pass. Flag it. Passing tests don't replace this step.
8. Rebase into small, ordered commits. Stack follow-ups.
   Use the **sequence-verifiable-units** principle skill, building, verifying, and committing each small unit before the next.
9. If the design is contested, `interrogate` before shipping.
10. Run **Opening a PR**.

#### Tests

**The spec.** Before any logic, write down what the tests will check:

- each behavior the user asked for, as something a user of the code can observe
- the edge cases, and what happens on each failure
- what must not change, and which existing tests the request makes wrong
- the names, inputs, outputs, and errors that the code and the tests share

Take these from the user's request, not from the code you plan to write. Mark each point that you decided yourself. On the independent path, post the spec in a message to the user before you write code or start the test agent. On the small path, keep it to a few lines, and give it in your final reply instead: what you tested, and each point you decided. On any path, if the feature is large or a point you decided is a product call, post those points and wait for the user's answer before you write code. Under a full-autonomy grant, or when the user has stepped away, go on and report those points at the end. If another agent gave you this feature, send the spec and your questions to that agent instead of the user.

**The path.** Pick one and say which:

- **Independent.** The whole feature has several behaviors, even if you split it into small units, or a mistake is costly, as with payments, permissions, or stored data. A test agent writes the tests while you build.
- **Small.** Anything less, such as one field or one button. Write the tests yourself from the spec.
- **No practical test path.** The project has no test setup that reaches this code. Don't build one for this. Turn the spec into checks for the verify step, and say in the reply that no tests were added.

If the design isn't settled, prototype first, because tests for an interface that changes are wasted. A chat whose user asked for no subagents takes the small path. So does an agent that can't spawn them or whose brief doesn't allow it, and it says so in its report. When you hand a feature to an agent to own, allow the test agent and the judge in its brief.

**The independent path.** Its value is that the tests come from the requirements and not from your code, so keep the two apart.

1. Commit the types and signatures, with stubs, so that the tests can import and call them. Create a worktree at that commit for the test agent.
2. Spawn one new `helper` on your configured feature model. Give it the worktree path, the user's request in their words, the spec, how to run the tests, and the path of the **principle-test-behavior-not-implementation** skill. Leave out how you plan to build it. A helper doesn't read this playbook, so put these rules in the brief too:
   - Work only inside this worktree, with absolute paths. Don't read the main checkout or any other branch, because the feature is being built there.
   - Write tests only, in the project's existing test setup. Change a stub only when you are sent a new signature. Update the existing tests that the spec lists as wrong.
   - Report any part of the spec that is unclear instead of guessing.
   - Run each test against the stubs. A test for new behavior must fail because the behavior is missing, not because of an import or setup error. A test for something that must not change must pass.
   - Commit the tests in the worktree, and report the commit and each test's result.
3. Build the feature. Don't read the tests until your code is ready to run against them, then bring only the test files from its commit into your branch. Settle each unclear point that the test agent reports from the user's request, or ask the user if it is a product call. Then update the spec, and have the test agent write the missing test.
4. You may change names and signatures while you build. Only the user, or a judge's verdict, changes a behavior in the spec. Update the spec first, post the changed lines to the user, then send the test agent the new spec and signatures. It updates the stubs in its own worktree, so it never needs your branch. If it has finished, give the change and the same worktree to a new one.

**The small path.** Write a test for each behavior in the spec. Then break the code briefly to see each important test fail, and restore it.

#### When a test fails

Compare the failure with the spec.

- **The code is wrong.** Fix the code.
- **The test can't run as written,** such as a wrong import, a misspelled name, or missing setup. Fix that without changing what the test expects.
- **You think that what the test expects is wrong.** On the independent path, get a judge. Never change, loosen, skip, or delete an expectation on your own authority. On the small path, correct a test, yours or an existing one, only when the spec's words contradict it.

**The judge.** Spawn a new `helper` on your `judgment and prose` model, one that wrote neither side. Give it the user's request in their words, the spec, the test, the code, and the failure output. Don't say who wrote what or which side you think is wrong. It edits nothing, and returns one verdict with the words from the request or the spec that support it:

- **Code.** Fix the code.
- **Test.** Correct the test to what those words require.
- **Unclear.** The request and the spec don't settle it. Ask the user, then update the spec. Under a full-autonomy grant, or when the user has stepped away, apply a default and report it. A judge never picks a product behavior.

One judge can take every dispute from a run. If a second judge hasn't settled the same test, stop and ask the user. Under a full-autonomy grant, or when the user has stepped away, leave the test failing, and report it.

Code-coupled work (one feature, one migration) has one owner, this chat. Fan-out is for slices that produce independent artifacts, such as audits, cross-subsystem investigations, and competing experiments.

**Reply:** what you built, what you chose and why, the test path, what the tests cover, each point of the spec that you decided yourself, each judge's verdict, open decisions. Tables for design alternatives.
