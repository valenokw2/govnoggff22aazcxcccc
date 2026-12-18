# Local Git Synchronization Design

**Status:** Proposed. No Git sync service is implemented.

## 1. Requirement interpretation

A browser tab cannot safely manage the user's local Git worktree by itself. The game dashboard is therefore a UI client; synchronization is performed by a small local development agent running beside the repository.

The intended workflow is: the developer pushes to the configured remote branch; the local agent detects the new remote head; it checks local safety conditions; it validates the candidate commit in an isolated worktree; then it applies a fast-forward update to the active development checkout so Vite can HMR compatible changes or request a controlled reload.

## 2. Components

- **Local agent:** Node.js/TypeScript process, started explicitly by the developer.
- **Git CLI:** Uses the existing local Git installation and credential helper; the app does not collect GitHub tokens.
- **Isolated validation worktree:** Temporary worktree for candidate checkout/build/test.
- **Vite dev server:** Observes applied source changes and performs HMR where supported.
- **Developer Dashboard:** Read-only status view plus explicit pause/resume and policy controls.
- **GitHub Actions:** Remote CI for pushes and pull requests; not a replacement for local validation.

## 3. Sync state machine

```mermaid
stateDiagram-v2
  [*] --> Idle
  Idle --> Polling: interval / manual check
  Polling --> UpToDate: remote head unchanged
  Polling --> Inspecting: remote head advanced
  Inspecting --> PausedDirty: local tracked/untracked changes
  Inspecting --> Diverged: not a fast-forward
  Inspecting --> Validating: clean + allowed branch + fast-forward candidate
  Validating --> Rejected: build/test failed
  Validating --> AwaitingApproval: policy requires approval
  Validating --> Applying: validation passed + auto-apply enabled
  AwaitingApproval --> Applying: developer approves
  Applying --> Applied: fast-forward succeeds
  Applying --> Diverged: branch moved unexpectedly
  Applied --> Idle
  PausedDirty --> Idle: developer resolves changes
  Diverged --> Idle: developer resolves branch
  Rejected --> Idle: new candidate / manual retry
```

## 4. Safety invariants

1. Never run `reset --hard`, `clean -fd`, force-push, or destructive checkout against the user's active worktree.
2. Never overwrite tracked, untracked, or ignored local work.
3. If the worktree is dirty, stop and report exactly which paths are affected; do not auto-stash and reapply.
4. If the local branch has diverged or remote history is not a fast-forward, stop for human resolution.
5. Only poll an explicitly configured remote and branch.
6. Validate a candidate commit in a disposable detached worktree before applying it.
7. Only execute build/test scripts for a repository and branch the user has explicitly trusted.
8. Apply with a fast-forward-only operation and re-check the current local HEAD immediately before application.
9. Keep the previous known-good commit/build metadata so the developer can recover without silently rewriting local history.
10. Record every poll, validation, rejection, and apply result.

## 5. Candidate validation and apply

Proposed sequence:
1. Read branch and HEAD; inspect `git status --porcelain`.
2. Fetch from the configured remote without touching the active worktree.
3. Resolve the remote branch head and test whether it is a descendant of local HEAD.
4. Create a disposable detached worktree for that exact remote SHA.
5. Install dependencies using the lockfile and run config validation, TypeScript typecheck, Rust fmt/clippy/tests, WASM build, browser/unit tests, and production build as appropriate.
6. Remove the candidate worktree after capturing logs and results.
7. Re-check active branch, HEAD, and clean status to detect concurrent local changes.
8. Apply with fast-forward-only semantics. If the check fails at any point, stop without modifying the active tree.
9. Notify the dashboard; Vite handles compatible HMR, otherwise request a controlled page reload.

The first version may require approval before the final apply even when validation succeeds. Automatic apply can be enabled per trusted branch after the safety suite passes.

## 6. Local agent security

- Bind only to `127.0.0.1` / loopback.
- Use a random session token not stored in source control.
- Validate `Origin` and restrict CORS to the expected local development origin.
- Do not accept arbitrary command strings from the browser. Expose a small typed API.
- Never expose credential helper contents, tokens, private keys, or environment variables.
- Show all executed Git/build actions in the console.
- Do not auto-execute scripts from untrusted branches or pull requests.
- Keep the dashboard unavailable in production.

## 7. Dashboard fields

- Configured repository, remote, branch.
- Local HEAD and remote HEAD.
- Last applied SHA.
- Dirty/clean status and changed paths.
- Poll status, timestamp, and next poll interval.
- Candidate validation phase, duration, and logs.
- Apply outcome, HMR/reload result, and rollback availability.
- Explicit reason for every paused/rejected state.

## 8. GitHub Actions role

CI should run on pull requests and pushes:
- Install Node dependencies from lockfile.
- Run lint and TypeScript typecheck.
- Run Rust format check, clippy, and tests.
- Build WASM.
- Run unit/integration tests.
- Build production assets.
- Upload diagnostics/artifacts on failure where useful.

CI results inform the dashboard, but a passing remote workflow does not override a dirty local worktree or a non-fast-forward branch.

## 9. Acceptance tests

Test at minimum:
- Remote unchanged.
- Clean worktree, remote fast-forward, validation passes.
- Dirty tracked file.
- Untracked file.
- Ignored local data.
- Local and remote diverge.
- Candidate build fails.
- Candidate test fails.
- Branch moves between validation and apply.
- Agent is stopped during validation.
- Network disconnects during fetch.
- Commit arrives on an unconfigured branch.
- Malicious/unsafe script branch is not auto-executed.

No auto-sync should be enabled by default until these tests pass.
