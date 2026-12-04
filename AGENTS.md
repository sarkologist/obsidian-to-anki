# Agent working policy

## Pull requests for every change

<!-- shared:git-basics -->
- Stage explicit paths; never `git add -A`, `git add .` or `git commit -a`.
- Never fold edits you did not make into your own commit, and never discard or overwrite them. Whether to commit them separately is the repository's rule, else leave them and say so.
- When another session is working in the checkout (a hook refuses your edit saying so, or edits you did not make appear while you work), move your work to a git worktree under `~/worktrees/<repo>/`, outside any synced folder. Land it the repository's way: through its pull request, or, where it commits to the default branch directly, by rebasing onto that branch and running `git merge --ff-only` in the main checkout, which refuses rather than overwrite edits there. Resolve conflicts keeping both sides' intent and re-run the checks; if you cannot tell what the other side intended, stop and say so. Where you cannot create or remove a worktree (a Cowork folder), work in the checkout and stage only the files you changed; if one of them also holds edits you did not make, leave it and say so.
- Once the work has landed (its pull request merged, or its commits on the default branch), clean up in this order. If it has not landed when you finish, leave the worktree and say where it is.
  1. Update the main checkout: there, `git pull --ff-only` if it has the default branch checked out, else `git fetch <remote> <default>:<default>`, `<remote>` being the one the default branch tracks. Both refuse rather than overwrite; if one refuses, leave the main checkout as it is, say so and go on.
  2. Remove the worktree: leave it first if your shell or session is inside it, then run `git -C <main checkout> worktree remove <path>` without `--force`. If it refuses because of uncommitted or untracked files, stop there and say so. It deletes ignored files (`.env`, local config) without asking, so copy any you still need first.
  3. Delete the local branch with `git branch -d`. If it refuses (after a squash or rebase merge the branch's own commits are not in the default branch), use `-D` only once its pull request into the default branch has merged at the branch's current tip; if a hook still refuses, ask the user.
  4. Run `git fetch --prune`. If the remote branch is still there (the repository does not delete merged branches), delete it with `git push <remote> --delete <branch>`.
- `AGENTS.md` is the repository's one source of agent instructions; `CLAUDE.md`, if there is one, holds only `@AGENTS.md`. Add rules to `AGENTS.md`.
<!-- /shared:git-basics -->
<!-- shared:pr-workflow -->
- Work on a feature branch, in a git worktree if the tree holds edits you did not make; never commit to the default branch.
- Land every change through a pull request; leave merging to the user unless the repository says otherwise.
- Before handing back, get a review from an independent agent, unless the repository exempts the change: a fresh, read-only session with no implementation context, pointed at the change and at what is risky in it. Verify each finding against the code, fix what holds (with a test) or record why not, report the outcome in the PR, and re-review after fixes. The repository names the reviewer command and any round limit.
<!-- /shared:pr-workflow -->

Here in addition:

- For each unit of work: branch off `main` with a short kebab-case name, commit,
  push with `-u`, and open the PR with `gh pr create`.
- Keep PRs scoped to one milestone / concern (see `PLAN.md` milestones).
- Merging stays with the user unless they explicitly ask.
- Commit messages end with a `Co-Authored-By` trailer naming the agent and model
  (e.g. `Co-Authored-By: Claude Opus 4.8 <noreply@anthropic.com>`); PR bodies end
  with the agent's attribution line (e.g.
  `🤖 Generated with [Claude Code](https://claude.com/claude-code)`).

## Codex reviews every PR

After opening a PR, run a Codex review locally and post it as a PR comment:

```bash
codex review "Review this branch against main (git diff main...HEAD). <what is risky>" > /tmp/codex-review.md
gh pr comment <PR#> --body-file /tmp/codex-review.md
```

- Run from the PR branch checked out locally (Codex is authenticated via ChatGPT login).
- Prefix the posted comment so its origin is clear, e.g. a `## 🤖 Codex review` heading.
- Unlike the shared rule above, do not fix Codex's findings unasked: summarize them for the
  user and offer to address them in the same PR before merge — do not silently ignore them.

## Project layout

- `anki-addon/` — the companion Anki addon (HTTP bridge; extended per `PLAN.md`).
- `plugin/` — the Obsidian plugin (added from M1 onward).
- `PLAN.md` — the living design + milestone plan. Update it when decisions change.
