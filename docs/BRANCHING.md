# Branching Strategy

This project uses three long-lived branches and short-lived feature branches.

| Branch | Purpose |
|--------|---------|
| `dev` | Where work lands while a sprint is in progress. Still being developed, may be unfinished. |
| `next` | Release candidate. After a sprint, `dev` is merged here and **testing happens**. |
| `main` | Stable, tested code. This is what users get. Later it should auto-deploy. |

## The flow

```mermaid
gitGraph
   commit id: "start"
   branch next
   branch dev
   checkout dev
   branch feature/add-expense
   commit id: "work"
   commit id: "more work"
   checkout dev
   merge feature/add-expense id: "PR into dev"
   checkout next
   merge dev id: "sprint done -> test"
   checkout main
   merge next id: "tested -> release"
```

In plain words:

1. Create a feature branch **from `dev`**.
2. Do the work, open a pull request (PR) **into `dev`**.
3. Repeat during the sprint. `dev` collects everything.
4. When the sprint ends and we are sure everything is ready, merge `dev` into `next` (PR).
5. Test on `next`. Bugs found here are fixed with a small branch from `dev` (or `next` for urgent fixes), and `dev` and `next` are kept in sync.
6. When testing passes, merge `next` into `main` (PR).

Code only ever moves in one direction: `feature -> dev -> next -> main`. Never merge `main` or `next` backwards into a feature branch by hand; if they get ahead of `dev`, merge them back into `dev` so nothing is lost.

## Sprints

We plan sprints together with Claude so each sprint has a clear focus (for example "only the expense list and categories"). Only work in the sprint's scope goes into `dev` during that sprint.

## Naming feature branches

Use a prefix, a slash and a short kebab-case name:

- `feature/add-expense-form`
- `fix/wrong-monthly-total`
- `docs/update-readme`
- `chore/upgrade-dependencies`

Keep names short and about one thing. One branch = one small, focused change.

## Pull requests

- Feature branches: base branch is **`dev`**.
- `dev` into `next`: done once per sprint, when we are sure.
- `next` into `main`: done after testing passes.
- Never commit directly to `dev`, `next` or `main`; always use a PR.
- Write a short description of what changed and why.
- Review: for now the project owner (Vladimir) reviews and merges PRs. Claude can help review before that.

## Later (not set up yet)

These are intentionally postponed until coding starts:

- **CODEOWNERS**: automatically request review from the owner.
- **Branch protection**: require PRs and passing checks before merging into `dev`, `next` and `main`.
- **CI pipelines**: run tests and linting on every PR.
- **Auto-deploy**: automatically redeploy when `main` changes (to be discussed).
