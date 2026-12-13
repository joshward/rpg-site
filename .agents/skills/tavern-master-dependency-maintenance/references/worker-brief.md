# Single-PR Orca worker brief

Fill in the bracketed fields and use this as the Task spec. Use the installed orchestration guide for dispatch, reporting, and cleanup commands; do not copy runtime handles between batches.

---

Review **joshward/rpg-site PR #[number]**, [title], as the only PR in this workspace. Read `AGENTS.md` and `.agents/skills/tavern-master-dependency-maintenance/SKILL.md`. Do not dispatch other workers or edit the coordinator checkout.

- Authorization: [review only / merge allowed; minor-fix permission; whether local evidence may substitute for unavailable hosted checks].
- Latest known base: [SHA; fetch and recheck]. Prior merged changes to preserve: [list]. Held or coupled changes: [list].

Review the full diff, peers and compatibility, release/advisory notes, and current CI/protection. Choose the low-risk verified-CI lane only if expected jobs actually succeeded on the exact current head/base candidate and coverage fits the change. Otherwise run the skill's local and risk-specific checks on the final candidate. Record initial failures and coverage gaps, including any hosted-only behavior you cannot verify. Do not weaken checks or treat missing CI as green.

Validation must be secret-free by default. No Vercel deploy commands, production DB access, migration commands, 1Password, notifications, or live Discord/cron probes. If a human preview or verified local migration is needed, hold and report it; this Task does not authorize a preview. Ordinary merges into `main` trigger Vercel's migration-before-build deployment, so check schema compatibility explicitly when affected.

Before an authorized merge, recheck exact head/base, refresh stale evidence, record results as permitted, and use a normal exact-head-guarded merge. Verify actual merged SHA and candidate tree; never bypass required checks or approvals. If blocked, preserve useful work and report instead of merging or moving on to another PR yourself.

Finish with `worker_done`:

- Disposition: `reviewed`, `merged`, `held`, `superseded`, or `immediate-stop`; include the recommendation or smallest next step.
- PR, head/base/candidate SHAs; actual merge SHA and tree verification if merged.
- Risk rationale, check links or commands/results, first failures, remaining validation gaps, and advisory or compatibility implications.
- Fixes or retained commits, follow-up links if authorized, and any expected deployment trigger. Do not claim deploy success or a human smoke test without evidence.
- Exact owned resources and cleanup evidence, tracked/untracked status, retained work, and anything preventing safe workspace removal. Do not remove your own active workspace; the coordinator owns release and removal.
