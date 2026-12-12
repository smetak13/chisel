# Quick task

A short path for a small change (a typo, a style tweak, a config value, a layout fix): no grilling, no plan gate, no test gate, no pull request. One `impl` gate, one commit, and the task is finished. The doc paths are in `chisel status`.

## 1. Pick the work

- With a description: that is the task.
- Without one: the next task in IMPLEMENTATION with `Type: quick` that is not done. With none, tell the user and stop. Never take a task of another type, so a planned task with tests keeps its test gate.
- While another chisel task is active, `chisel begin` refuses a quick task. Tell the user to finish that task, or to add the change to it as a single-gate slice instead.

If the description is unclear, ask at most a couple of short questions. Don't run the grilling rounds.

## 2. Begin

- On the default branch (`main` or `master`): choose the branch as in [plan](plan.md) (the repository's convention, or `<type>/<kebab-case-name>`), then `chisel begin --quick --task "<task title>" --branch <branch>`. It creates the branch and switches to it.
- On any other branch: `chisel begin --quick --task "<task title>"`. The task commits on the current branch.

The quick task starts with slice `1` in progress, as a single-gate slice.

## 3. Docs

Write the IMPLEMENTATION entry in the format below, or use the existing one when the task came from IMPLEMENTATION. Write a SPEC entry only when the change alters behaviour the user sees.

```markdown
## <Task title>

- Type: quick
- Branch: `<branch>`
- Status: in progress

<One or two sentences: what changes.>

| id | slice | tests | status |
|---|---|---|---|
| 1 | <the change> | — (quick) | todo |
```

## 4. Implement

1. Make the change.
2. When it turns out bigger (more than ~100 changed lines, or new behaviour that needs a test), stop and suggest running it as a normal task.
3. Run the tests and the project's checks, as in [slice](slice.md). Done when all are green.
4. Set the slice's status and the task's status to `done` in IMPLEMENTATION, so the doc update goes into the same commit.
5. Dispatch the `chisel:impl-reviewer` agent and judge its findings, as for a single-gate slice in [slice](slice.md).
6. `chisel request impl`, present the gate report of a single-gate slice from [slice](slice.md), and stop.

## 5. Commit

After the user approves `impl`: `chisel commit --message "<subject>"`, with the subject as in [slice](slice.md). It makes one commit and finishes the task; the session is not locked. Tell the user the change is committed on its branch and that pushing or opening a pull request is up to them.
