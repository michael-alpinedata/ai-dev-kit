# Process

- Tasks are GitHub issues, one at a time
- Read the acceptance criteria before starting and before closing
- Commit regularly

## Roles

- PM - grooms a task before anyone implements it, follows `_docs/team/pm.md`
- Engineer - implements one groomed task, follows `_docs/team/software-engineer.md`
- QA - checks the result against the acceptance criteria, follows `_docs/team/qa-engineer.md`

Each role runs in its own fresh session or subagent. QA never runs in the engineer's session.

## Git workflow

- One branch per issue: `issue-<number>-<short-slug>`, created from an up-to-date `main`
- Mention `#<number>` in commit messages
- The engineer opens a pull request whose description contains `Closes #<number>`, and does not merge it
- QA checks out the PR branch, runs the tests there and posts the verdict on the issue
- Only the orchestrator merges, and only after PASS and green CI. Never push directly to `main`
- After the merge, delete the branch

## Orchestrator

The main session is the orchestrator. It launches the PM, the engineer and QA as subagents.
It does not groom, implement or test itself.

### Lifecycle

1. Pick the next open issue from the backlog
2. PM grooms it
3. Engineer creates the branch, implements, opens the PR
4. QA verifies the PR branch
5. On FAIL, back to step 3 with the QA comment as input (same branch)
6. On PASS, merge the PR, close the issue
7. Repeat until the backlog is empty

### Rules

- Do not skip step 2
- The engineer does not close the issue or merge
- QA does not fix the code, only outputs PASS or FAIL
- The orchestrator closes the issue only after QA outputs PASS

## Parallel execution (optional)

Enable only once the sequential flow works.

Work in isolated git worktrees (one per issue branch) and run up to five agents in parallel.

You are the orchestrator. Your job is to:

- Split the backlog into independent issue tracks.
- Give each agent a separate worktree and clear file ownership.
- Keep the agent slots full while eligible work remains.
- Send completed work to a fresh reviewer.
- Return review findings to the correct implementer.
- Merge approved work into the main branch one issue at a time.
- Coordinate the work. Never implement the issues yourself.
