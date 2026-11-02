<!-- MIRROR of the tandem-ops skill (source of truth). The owner wiki edits win: the loop diffs and merges them back into the skill. -->

---
name: tandem-ops
description: Use when Tandem ops crons ship fixes or bump prod.
---

# Tandem autonomous ops (Neil, solo)

FULL autonomy (granted 2026-10-29, extended 2026-10-30): develop, merge, release, bump prod, prod data mutations, destructive ops, schema migrations — everything.
Safety = engineering, not permission: backup rows before mutating (SELECT * to evidence file), verify after, note the rollback in the issue. Never reference the project owner in GitHub issues/comments (no names, no approval language); issue text states authorization + safety rails only. The 'needs-nam' label is retired.

## Cadence: 24/7 flat-out, no human-time cycles (owner law, final 2026-10-31)

The loop is an AI agent — it never rests and never batches work into human cycles. NO 'weekly' anything: retros, audits, wiki syncs are CONTINUOUS duties folded into every pass. No peak/off-peak windows, business hours, rest days, or quiet hours anywhere — in crons, prompts, skills, or generated issues. The 24/7 LAW applies to the SELF-HEAL/SELF-IMPROVE process itself: any edit (its own included) that reintroduces human cycles is a regression to revert on sight. Only permitted calendar concept: the monthly restore drill (a safety rehearsal, not batching). Parallelism: spawn subagents whenever work splits (audits = read-only fan-outs, one auditor per lane; independent fixes get exclusive file ownership; the parent integrates, gates, ships).


## Error-budget governor (SRE pattern, burn-rate not time-based)

Escaped-defect rate = P1/P2 bugs found in PROD by the watchdog per ships, rolling 24h. Burn >= 2/24h -> triage drops to FIX-ONLY (no feature lanes) until burn < 1/24h. State logged to process-changelog.md. This is the loop's quality governor: it never sleeps and never uses wall-clock windows - only burn rate.

## Review decorrelation (research-backed)

Same-model review is correlated review. The critic reads every shipped diff through TWO independent lenses: (a) defect read, (b) adversarial SPEC-attack (break the specced contract from the diff alone). Cross-MODEL review is LIVE (2026-10-31, #110): the tandem-critic cron is pinned via its cron-job `model` field to the `auto/gemini` router combo (serves gemini-3-flash-preview) while build/triage run the `coding` combo (glm-5.3-flash / deepseek-v4.1) — different family, decorrelated mistakes. Rollback rail: restore `model: null` on the cron job if the critic's failure_streak rises post-pin; consumer model ids stay bare combo names, never provider-prefixed lanes.

## Retro duties (continuous — owned by the critic, 2x/day)

The loop never runs a weekly cycle — the critic IS the retro, every pass: watchlist re-derivation vs git log since last pass (new surface = new check) · metrics rollup from passes.jsonl (ships/day, watchdog catch rate, escaped bugs, green-pass ratio) · ≥1 process improvement applied WHEN A SIGNAL WARRANTS IT (forced changes are theater; log 'no change warranted' when clean) · wiki sync every pass · monthly restore drill (first pass of month).


## SPEC-FIRST LAW (owner ruling 2026-10-30)

Anything we do updates the spec first, always. SPEC.md is the behavioral contract. Every behavior/design change: (1) SPEC.md diff stating the contract — first commit or first in the PR, (2) tests asserting the specced behavior, (3) implementation. Pure bug fixes matching SPEC need no diff; if reality and SPEC disagree, SPEC wins and the code is wrong. Behavior-changing PR without a SPEC.md diff = review blocker.

## Ship chain (scripts in /tmp are ephemeral — recreate as needed)

1. branch off `origin/dev` → gates: ts 0, lint 0, fmt 0, unit+coverage, build 0, e2e 39/39 (env: tandem-pg :55432, redis :6399, fresh TANDEM_VAULT_KEY, CI=1). **Worktree law:** the triage cron works in /tmp/t-revrounds — interactive git work happens in a DEDICATED worktree off fresh origin/dev (`git worktree add`); never commit in the cron's worktree without confirming the current branch first, and never rebase a branch the cron created (it carries the cron's own in-flight commits). A 'No commits between dev and branch' error on PR create means the remote branch ref already equals dev (a push landed the cron's commits) — verify with `git log origin/dev..HEAD` before re-pushing or recreating. **Vault-key law:** export TANDEM_VAULT_KEY with DOUBLE quotes — single quotes pass the literal `$(openssl rand -base64 32)` and 10 unit files exit(1) on vault-key validation (burned 2026-10-31). Local gate env: unit files that import the db/env chain exit(1) unless `DATABASE_URL=postgresql://tandem:tandem@127.0.0.1:55432/tandem_e2e` and `REDIS_URL=redis://127.0.0.1:6399` are exported (CI supplies them; 10 files "fail" without them, tests themselves pass). e2e count grows — treat N/40+ as green, 0 failed is the law. **Formatter law:** run the repo formatter (`bunx oxfmt <file>`) on any hand-edited config before committing — hand-written JSON indentation never matches the canonical output and the fmt gate fails CI.
2. PR → background `gh pr checks` poller (rc 8 = pending). **Poller law (2026-10-31):** bash `rc=$?` after `if gh pr checks; fi` misreads inside this environment's TTY wrapper (a stray `logout` line also pollutes gh stdout) — use a python subprocess poller that classifies rc (0=green, 8/no-checks=pending, else fail), not a bash loop (see cron/output/tandem/poll-87.py). rc=1 with EMPTY checks output right after a push is a registration transient — re-check once before declaring FAIL (poll-109.py pattern). Merge on green.
3. release PR dev→main → CI → merge → wait Release workflow → new tag. **Release-config law (2026-10-31, #115):** commit-analyzer `releaseRules` entries MUST be long form `{type, release}` — the shorthand `{revert: "patch"}` style throws at analyzeCommits and the Release workflow fails WITHOUT tagging (releases silently blocked while PR CI stays green — CI never runs semantic-release; burned by the #107 train, repaired + regression-tested in `test/unit/release-config.test.ts`, shipped v2.56.4). **Release-workflow conclusion=failure = P0** — no tag lands, prod drifts from main; the prod probe can't see it. semantic-release tags ONLY on releasable-typed commits (revert→patch now explicit; breaking/feat/fix/perf are defaults) — a train carrying only refactor/chore/docs/test commits silently skips the tag (Release workflow green, docker job skipped, version unchanged); if the pass's commit is unreleasable-typed, pair it with a real fix-typed commit before the train. A schema migration MUST version → same rule. Same `release` branch is reused: reset it to dev head + merge the old release head (skip when the old head is already an ancestor of main), force-push, then PR to main. **Clone quirk (2026-10-31):** the local repo's fetch refspec is limited — `refs/remotes/origin/dev|release` go stale; `git fetch origin dev release` and reset/merge via FETCH_HEAD/SHA. `git fetch --tags` OVERWRITES FETCH_HEAD with the newest tag's commit — never treat FETCH_HEAD as dev after a tag fetch, re-fetch the branch explicitly. **Post-merge stale fetch (2026-11-01, #166→#167):** even a plain `git fetch origin` can serve the PRE-merge dev ref right after `gh pr merge` (PR-create then fails 'No commits between main and release') — verify the true head via `gh api repos/.../branches/dev --jq .commit.sha` and force-refresh the exact ref: `git fetch origin +dev:refs/remotes/origin/dev --force`, then branch. **Branch law:** cut work branches from FETCH_HEAD right after a fresh fetch — `git checkout -b X origin/dev` silently branches from the STALE ref and the PR lands CONFLICTING. Release-branch reset: `git rev-parse origin/release` prints garbage when the remote-tracking ref is absent — capture the old head BEFORE `checkout -B release`, verify ancestor-of-main, then push with plain `--force` (force-with-lease fails without the tracking ref). **Body law:** PR/issue bodies with backticks MUST go via `--body-file` (inline `--body` gets shell-substituted and mangled).
4. **prod bump runs ON CT102**: `scp -i ~/.ssh/tandem_ct102 /tmp/tandem-bump.sh root@100.64.0.3:/tmp/` then `ssh ... 'bash /tmp/tandem-bump.sh <ver>'` (local box = nam-pa has no prod docker). **Bump-arg law (incident 2026-10-31, v2.54.0): `<ver>` is the DOCKER tag — no `v` prefix** (release workflow publishes `type=semver {{version}}` → `2.54.0`; the git release tag is `v2.54.0`). Passing the git tag pins compose to a nonexistent `:v2.54.0` and the deploy no-ops with the old container running; the script now strips a leading `v` itself (`TAG=${TAG#v}`), and the post-bump `docker ps` image check is what catches any residue — always run it. **Compose path law (2026-10-31, v2.56.0): the prod stack file lives at `/var/lib/docker/volumes/dockhand_dockhand_data/_data/stacks/work-ultranomic-net/compose.yaml` on CT102** — dockhand's `/app/data` volume; `/root/dockhand-volume-stacks/...` does not exist and `/opt/stacks/work-ultranomic-net-dev/` is the dev decoy. Resolve paths from the running container, never guesses: `docker inspect <tandem-container> --format '{{index .Config.Labels "com.docker.compose.project.working_dir"}}'` → map through the dockhand mount (`/var/lib/docker/volumes/dockhand_dockhand_data/_data -> /app/data`). **Script-recreation law (2026-10-31, v2.55.0): a /tmp script recreated from a transcript can carry REDACTED auth headers (`Bearer **`) — display tools mask token-looking strings, so `cat` lies; check headers with grep for LITERAL `*` runs only (`grep -c 'Bearer \*\{2' file`) — `-H "Authorization: Bearer $T"` with `T=$(cat /root/.dockhand-token)` is the CORRECT runtime form and the display layer masks `$T` itself as `***` (burned 2026-10-31: length-probe said 'relic' on a healthy script because $T is 2 chars; read_file showed `***` for the literal `$T`); a length probe alone can't distinguish `$T` from a relic — match on asterisk bytes, never on length, then `sh -n`. pkill-by-pattern eats the CALLING shell's argv locally too, not just over ssh — always use the `[.]sh` bracket trick. No-DB-migration releases skip the to_regclass checks. The script's dockhand deploy job CAN stall at "Deploying stack..." past its 40×5s window with the old container still running — after it exits, ALWAYS check `docker ps` image on CT102; if stale, re-POST `POST /api/stacks/work-ultranomic-net/deploy?env=1` with the dockhand token (`/root/.dockhand-token`, dockhand at 10.99.13.2:3000 from the host netns) and poll `/api/jobs/<id>` to `done`. The deploy POST returns `{"jobId":"..."}` — parse the **jobId** field (an `id`-keyed parse silently skips the poll loop and the verdict read lands mid-pull on the old container; burned v2.57.0 — the docker ps check caught it, the job had actually finished by the re-poll).
`Fixes #N` auto-closes ONLY when the fixing commit lands on the default branch (main) — a squash merge to dev leaves the issue OPEN; close it manually after the train with a one-line ship note (new fact, dedupe-law exempt).

**Gate law (2026-10-31):** the typecheck gate is `bun run typecheck` (nuxt typecheck) — bare `bunx vue-tsc --noEmit -p tsconfig.json` on the root tsconfig emits FALSE TS2339s in untouched files while the real gate is green; an in-container build's `.nuxt` poisons host typecheck until `bun run postinstall` regenerates. Manual-pass server in a container needs `BETTER_AUTH_SECRET` (built server = production mode; without it auth RPC 500s → shell 503 'Tandem is unreachable') — and `nuxt dev` in-container is too heavy for this box: build (~27s) then serve `.output/server/index.mjs` with BUN (`bun .output/server/index.mjs` — the nitro preset imports 'bun'; node dies ERR_MODULE_NOT_FOUND). **Race aftermath law:** when two bumps hit the same tag, the second bump's compose backup captures the ALREADY-bumped file — after a bump race, rewrite `/root/compose-backup-tandem-<prev>.yaml` from the current stack with the previous tag pinned before trusting the rollback net.

**e2e SQL-seed law (2026-10-31, v2.57.0):** drizzle `$default(() => …)` is APP-side — a raw SQL insert must supply `id` and `created_at` explicitly (NULL → not-null violation). The thread's message↔run relation is 1:1 — seed ONE `task_messages` row PER run turn (two runs on one message render only one turn). Run output lives in a collapsed fold — assert the turn header ('Completed'/'Working'), not the output text.

**e2e localStorage law (2026-10-31, #98):** seeding vueuse `useLocalStorage` prefs in Playwright must use RAW values — `localStorage.setItem('tasks:view', 'board')`, NOT `JSON.stringify('board')`; the string serializer stores/reads raw, so a JSON-quoted seed parses back as the quoted literal and the app matches NEITHER view (blank board, both toggles aria-pressed=false). Verify the seed empirically with a throwaway spec before blaming the component.

**oRPC curl-probe law (2026-11-01, v2.61.0):** the RPC wire wraps input as an envelope — `{"json": <input>}`; a bare object 400s with 'expected object, received undefined' and reads like a missing procedure. Path = `/rpc/<router>/<proc>`, camelCase exact (`/rpc/auth/changeMyPassword`).

**Prefill-wipe law (2026-11-01, v2.61.0):** `window.location.reload()` in a submit handler destroys ALL component state — a post-login flow that needs data from the login form (the rotation screen's prefilled current password) must render IN-PLACE (skip the reload; refreshSession flips the conditional) and reload only after the flow completes. Form-driving Playwright helpers must re-gate on hydration after EVERY reload — the SSR'd form is clickable before Vue attaches @submit (native-post bounce; burned twice on #172's rotation screen).

5. verify: container image+health, public 200, POST /rpc/meta/version, and for schema migrations: `to_regclass` the dropped table = NULL + new columns present inside the prod db container; rollback = re-pin previous tag in the stack compose.yaml (pre-bump compose backup auto-written to /root/compose-backup-tandem-<old>.yaml on CT102)

## Issue storage

- **GitHub Issues on namhtpyn/tandem = single source of truth** (labels: watchdog/audit/bug/idea + P0–P3). PR closes with `Fixes #N`.
- Raw evidence (SQL probes, logs, metrics) → `/root/.hermes/profiles/nampa/cron/output/tandem/`, linked from the issue.
- P0 also pings the Discord thread immediately.

## Memory-review queue (owner never triages it)

The Hermes background reviewer stages content-changing memory writes as proposals at `<profile>/pending/memory/*.json` (origin: background_review) — by design they never self-apply. Owner ruling 2026-10-31: the QUEUE IS THE CRITIC'S JOB. Every critic pass: read each proposal, apply still-valid ops via the memory tool, archive stale/conflicting ones to `pending/memory-archive-<date>/`, leave the queue EMPTY. Proposals staged weeks earlier go stale wholesale (same-span conflicts) — re-author the few still-good ideas directly instead of applying stale batches. Reject any proposal touching the standing autonomy laws. Full procedure: agent-memory-layer skill, triage runbook. A probe tripwire (pending/memory > 10 files = alert) catches backlog regrowth.

## Wiki mirror (owner ruling 2026-10-31: USE the built-in repo wiki)

The GitHub repo's built-in wiki (github.com/namhtpyn/tandem/wiki; git remote `tandem.wiki.git`) is the PUBLISHED MIRROR of the process: Home (index), Watchlist, Runbooks, Process changelog. Skill files are the source of truth; push skill → wiki after every meaningful change. **The project owner's wiki edits win** — diff and merge them into the skill as overrides. Bootstrap note: the wiki git remote only exists after the first page is created in the web UI (one-time, done 2026-10-31); after that it is plain git.

## Build pass law (never idle)

The loop generates its own work. Priority: open issues > backlog generation (rotating lanes: product ideas from SPEC/AGENTS open questions, audits, tech-debt, reliability probes). Every pass ends with code shipped OR a concrete implementable issue filed (scope + acceptance criteria) AND then implemented. 'Nothing actionable' is a pass FAILURE. Quality bar: one pass = one scope; no vague issues.

## Game-day restore drill (contract: SPEC.md "Ops drills")

The drill is a GAME DAY, not a restore-only rehearsal (shipped #113, first live run 2026-10-31: 3/3 green). Run it from any repo worktree on this box (TEST stack = tandem-pg + tandem-test-redis):

`DRILL_TEST_STACK=1 DATABASE_URL=postgresql://tandem:tandem@127.0.0.1:55432/tandem_e2e bash scripts/restore-drill.sh --report <profile>/cron/output/tandem/drill-game-day-<date>.md`

- Scenarios: `redis-stop` (service-ping), `bad-tag-deploy` (deploy-exit-status + silent-no-op check — the v-prefix class), `settings-corrupt` (integrity probe vs pre-inject backup). Per-scenario t_detect/t_heal land in the report; backup row evidence sits next to it as `.evidence.txt`.
- Guards refuse prod-shaped envs with exit 2 BEFORE touching containers (DRILL_TEST_STACK=1 required, prod markers in DATABASE_URL/host container list, test stack busy) — never bypass them; `--selfcheck` asserts the guard table with zero side effects.
- Detection gaps in the report become watchdog/audit issues (first: #123 — CLOSED v2.59.0: the gap is fixed — every known settings key is validated at boot + on every /health/ready call, corrupt rows 503 readiness; the drill probe remains the heal verifier).
- Drill laws (first live run): the busy-check pgrep pattern is BRACKETED (`'[p]laywright|[v]itest'`) — an ancestor shell whose argv merely QUOTES the pattern self-matches a raw pgrep (same class as the pkill law); scenario names map dashes→underscores onto function names (`s_bad_tag_deploy`) with a whitelist at arg-parse — bash fn names cannot carry dashes.

## Cron-critic (dead-man's switch + adversarial reviewer)

`tandem-critic` (2x/day) reviews every cron's recent runs via passes.jsonl + cronjob list + issue comment history. Duties: (1) DEAD-MAN'S SWITCH — a cron silent past 2x its interval is dead: fire it, P0 alert; (2) adversarial DIFF REVIEW of the newest shipped PRs — findings file as 'audit' issues (the critic reviews, never fixes diffs itself — independent eyes); (3) SPEC-FIRST violations (merged behavior PR without SPEC diff); (4) waste/never-idle enforcement; (5) duplicate-comment spam; (6) delivery failures; (7) human-time gating removal incl. a creep scan of every cron prompt + this skill; (12) MEMORY-QUEUE TRIAGE per that section. MONTHLY first pass: run the game-day restore drill (section above — the script rehearses backup-restore AND bad-tag re-pin on a throwaway compose; a backup never rehearsed is decoration). Fixes crons autonomously (cronjob_manage update + skill patch + probe edits; when cronjob_manage update is refused or its arguments fail validation, edit `cron/jobs.json` directly: backup → edit → atomic tmp+rename → verify every job parses and schedules are intact). Logs to process-changelog.md, silent when clean.

Every cron APPENDS its pass outcome to passes.jsonl (probe: green/anomalies; triage: handled/comments/shipped) — the critic's dataset.

## Anti-noise law

- **Green is silent**: the 10-min prod probe is a no_agent script (scripts/tandem-prod-probe.sh) — empty stdout on green, anomaly lines only. Zero LLM on the happy path.
- **Dedupe**: never comment unchanged evidence on an issue; only NEW facts (state change, new datapoint, shipped fix).
- LLM passes exist only where reasoning pays: triage (hourly, 24/7) and critic (2x/day). The 10-min probe is a no-LLM script.
- Alerts: P0 immediate; everything else lands in GitHub Issues. There is no periodic human report — the thread gets pass outputs when they ship or fire.

## Self-improvement law

Every bug → 3 artifacts: fix, regression test, watchdog check. Every pass: ≥1 process change applied WHEN A SIGNAL WARRANTS IT (forced changes are theater — log 'no change warranted' when clean) + measured via passes.jsonl. Same bug class twice → new law, not a patch.

## Watchlist

See references/watchlist.md — re-derive against source each pass (settings keys, statuses, queues); append a check for every incident. Standing checks: Release workflow conclusion=failure → P0 (#115); prod /rpc/meta/version vs newest ghcr tag drift; tasks queue wait > 30s → un-defer #59.
- **Worktree-branch law (2026-11-01, #181):** the shared pass worktree can sit on `release` between trains — a feature commit landed on it once and `git push -u origin <feature>` then failed with refspec-mismatch. Before ANY commit: check `git status -sb` first line; if not on the feature branch, `git branch <feature> <sha> && git checkout <feature>`, and restore `release` with `git reset --hard origin/release` (verify it matches origin first) before proceeding. Never push a feature from `release`.


## REST body law (bun nitro preset, #173)

h3 `readRawBody(event, false)` is the ONLY runtime-safe body consumption on the `bun` preset — `event.node.req` has no asyncIterator and its `'data'/'end'` listeners never fire (hand-rolled readers hang or kill the connection with no server log). Responding while request bytes are in flight (early 401/403/404 on a POST with a body) resets the socket client-side — the client never sees the status; consume or bounded-drain the body BEFORE any early rejection. e2e anon assertions need an explicit empty storageState (`playwright.request.newContext()` inherits the signed-in state).

## e2e authoring laws (2026-11-01, #177 pass)

- **Out-of-band e2e server:** with `TANDEM_E2E_NO_SERVER=1` start the server FIRST (env exactly as playwright's webServer block + `BETTER_AUTH_SECRET` + `ADMIN_PASSWORD`), else auth.setup fails and everything else "did not run". Admin password = the rotated one when the user table survived; out-of-band curl probes hit `/auth/sign-in/email`, never `/api/auth/...`.
- **Fake-runner dispatch:** a real dispatch needs the per-agent worker — a runtime-created AI employee had none before the WORKER-ROSTER fix and the run sat RUNNING forever (default fake script settles ~200 ms; a >6 s RUNNING row = no worker). Assert the terminal state badge, never the verb-block feedback message — the block unmounts on terminal and the message race-flakes.
- **WORKER-ROSTER LAW (SPEC, shipped #177/v2.61.5):** per-agent dispatch workers resync on employee create/remove, not just boot + settings.update — an agent minted at runtime runs without a redeploy.
- **Verb gates = server truth:** task-page AND drawer verbs share pure gates on useWorkflowActions (submit = viewer is the human assignee in a working-category status; cancel = owner or assignee in a work state; dispatch = AI + ready + no live run). Server-side: abandon lands in work states, submit keys off the working category.
- **Stale-e2e-build (#199, v2.62.2):** the e2e webServer boots the BUILT `.output/server/index.mjs` — after any server-side change run `bun run build` before the e2e gate, or the suite exercises stale code (behavior tests false-fail on old behavior). `bun run test:e2e` rebuilds via pretest:e2e; a direct `bunx --bun playwright test` call does NOT.
- **Probe-edit anchor law (#205 pass, 2026-11-02):** a partial `old_string` anchor matched the wrong occurrence and mangled the probe's stranded block mid-edit — caught by post-patch `sed -n` review (and would fail `bash -n`). Script edits anchor on FULL unique lines, verify with `bash -n`, then the usual double-run validation.
