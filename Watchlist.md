# Watchlist (living — re-derive each pass, append per incident)

## Prod health (every pass)
- container `work-ultranomic-net-tandem-1` Up + healthy, image == latest release tag
- public 200, `/rpc/meta/version` == latest tag
- db/redis containers up; redis queue keys present
- `/health/ready` 503 now ALSO fires on settings corruption (v2.59.0, #123): ready-503 with db+migrations fine = a known settings key fails its write-shape validation (details in server logs: `readiness: corrupt settings — key (reason)`); a wrong TANDEM_VAULT_KEY presents the same way via the oidc_providers envelope check — by design, fix the env not the row

## Retention watchdog (v2.74.0, #266 — probe section 5e, every 10 min)
- `retention_last_attempt` stale >25h or absent >1h past the post-retention deploy = the daily retention leg is NOT RUNNING (tick not invoking it, or its settings read dies before the first write) → server logs 'retention leg failed (retrying after 15m)'
- attempts fresh but `retention_last_run` absent >1h or stale >25h = RUNS BUT NEVER COMPLETES (every pass failing) → the warn line names the error; leg work is idempotent+bounded so the fix is deploy-side
- the past-horizon retained-transcript COUNT (state file `retention-history`) is ops visibility, NEVER alert-keyed: a backlog larger than one day's 500-row batch legally drains over several days; inflow above the batch is a capacity decision (raise RETENTION_BATCH or shorten the 30d horizon)
- manual check: `select key,value from settings where key like 'retention%'` on CT102 db; a first-ever pass stamps both rows within 5s of boot

## Run hygiene (every pass, SQL on CT102 db)
- ghost RUNNING rows (#147, probe `ghostset`): RUNNING past the run_timeout_ms SETTING + 5 min margin — settings-aware (prod run_timeout_ms=7200000 = 2h, so cutoff is 2h05m; the retired fixed-40min `stale` check false-alarmed legitimate long runs against exactly this setting). Probe fires only on TWO consecutive positives and dedupes by run-id fingerprint set (unchanged set = silent; changed set = re-alert with new ids). ghost_running > 0 across 2 passes = the reaper is dead or its DB read fails — check the rate-limited 'stale-run reaper sweep failed' warns in server logs (REAPER LIVENESS LAW, #147), and remember one ghost row starves that agent's dispatch cap (tasks_per_agent=1)
- overlapping runs per employee (same employee, intersecting [started_at, finished_at]) → should be ZERO after cap fix; recurrence = cap regression
- queue wait: active vs wait depth per `bull:tandem-dispatch-<employeeId>`; wait > 30s → prioritize queued-state work
- runs FAILED with `[dispatch] acp session/prompt failed:` in output → count per day; spike = agent/provider incident (check OmniRoute combo: command-code 401 / deepseek reasoning_content 400 seen 2026-10-29)
- fail_streak >= 2 tasks (probe `tasks.fail_streak` column directly) → agent-side problem, check employee host logs (jay = basal CT101 `pct exec 101`, logs `/root/.hermes/logs/`)
- stranded-working (probe `stranded`, #88): working-category AI-assigned task with NO run RUNNING and newest run settled (or zero runs) > 25 min → the liveness sweep (v≥ sweep-since-version floor file) must have bounced it to to-do within 15 min; stranded_working > 0 = the sweep itself is broken (dispatcher logs). Shape origin: subtask auto-unblock restored a pre-block 'doing' (9515f3f8, 2026-10-27 → stranded 4 days, board lie); sweep heals the whole class (unblock relics, missed remaps, settle-path regressions)
- transport failures retry on the SAME run row (BullMQ DISPATCH_ATTEMPTS=4, 60s/5m/15m ladder; task_runs.attempts mirrors executions) — repeated output blocks in one row = retry, not prompt drift
- settle sweep + idempotent collect (v2.60.9, #160): the sandbox staging sweep runs on EVERY settle and EXCLUDES the settling run from the sibling-RUNNING check (its status flips only in writer.finish, after collect — a self-inclusive guard never fires); collect is idempotent per task (sha256, kind='output'). Pinned by test/unit/settle-sweep.test.ts

## Agent-side (jay CT101 via basal)
- ACP sessions with model calls long after their Tandem run finished → orphan turn → send session/cancel via next resume (auto) or flag
- errors.log: 502 auth expired (OmniRoute connection) → tell Nam to reconnect the provider dashboard

## Invariants pinned by tests (never regress)
- role tiers per procedure (test/unit/rbac.test.ts, #82): behavior matrix (anonymous/VIEWER/EMPLOYEE/ADMIN × protected/employee/admin) + router wiring scan — a router file wired with bare protectedProcedure on an admin-tier write fails unit; enforcement lives in the kernel (`requireRole`, 401-before-403)
- cap at claim time: `findEligible`/`dispatchIfEligible` skip agents at cap (atCap)
- prompt -32603 → session/cancel sent (acp client)
- resume → cancel-before-prompt ordering
- steering lookup reads runs table (never newest thread message)
- verdict rides the run bubble (one agent item per run)
- escalate = AI-only (no human router procedure)
- live streams re-auth per emit (#224, test/unit/live-reauth.test.ts): every live generator re-asserts its procedure tier with a fresh session in a 5s window; deleted/revoked -> UNAUTHORIZED, rotation-locked/demoted/agent-on-human-only -> FORBIDDEN, stream tears down. A new `live` proc that skips `liveGenerator`/`liveReauthorizer` is a review blocker.

## Probe invariants (SQL on CT102 db)
- parked-round re-arm ladder (#211, v≥2.62.6, probe `parkrearm`): BLOCKED + park_from_status NOT NULL + park_rearm_attempts >= 5 must be 0 every check — that shape = an infra-class review park whose 4-re-fire ladder (5m/30m/2h/6h) exhausted; the round is frozen awaiting a human and the machine gave up. Column-absent guard skips silently on pre-2.62.6 images (separate psql pass, never an arm of the main UNION — one bad arm kills every check). A DECISION park (attempts=0, rearm_after null) is NOT an anomaly — it holds a pending approval obligation and is owner-resolvable via the awaiting-decision queue
- attachment dup groups (#160 class, 2026-11-01): `SELECT count(*) FROM (SELECT task_id, sha256 FROM task_attachments WHERE kind='output' GROUP BY task_id, sha256 HAVING count(*) > 1) d` must be 0 every check (baseline 0 at v2.60.9) — recurrence = the collect idempotency/sweep regressed; silent symptom is deliverables vanishing once out/ crosses the 50MB collect cap
- runs link tasks via `task_runs.message_id → task_messages.task_id` — task_runs has NO task_id column (schema 2026-10-30: id, employee_id, environment_id, status, exit_code, output, started_at, finished_at, prompt, session_id, message_id, attempts; no created_at — bucket by started_at)
- run statuses = RUNNING/DONE/FAILED only (shared/enums/run-status.ts; #59 QUEUED deferred); task STATUS = 7 seeded uuidv7 ids in shared/status.ts
- settings keys in prod (2026-10-30): run_timeout_ms=7200000, tasks_per_agent UNSET→default 1 (zod 1..32), company_prompt, internal_llm + internal_decision = vault keySecretId refs, oidc_providers, disablePasswordLogin, companyName
- settings.list/update = allowlist, never expose oidc_providers (pinned by test/unit/oidc-registry.test.ts, #65)
- stale-RUNNING cutoff = settings key `run_timeout_ms` (prod 7200000 = 2h) + 2 min reaper grace
- queue keys = `bull:tandem-dispatch-<userId>`; employees Jay/Zed/Ash/Red, one queue each; full name = `${PREFIX}${TANDEM_QUEUE_NS ? '-<ns>' : ''}-${employeeId}` — ns segment is test-only (worker-setup.ts), prod = bare `tandem-dispatch-<employeeId>`; BullMQ forbids ':' in queue names
- redis depth triage: BullMQ DELETES `:wait`/`:active` list keys when empty — absent lists + present `:meta` = depth 0, NOT a missing queue (liveness = `:meta` exists); prod map: Ash=0f388c27, Jay=e05e0674, Red=e4edf7d5 (never dispatched — only meta/stalled-check, normal), Zed=1f0785d8; depth probes must DERIVE full queue ids from `redis-cli --scan --pattern 'bull:tandem-dispatch-*'` — hardcoded UUID tails went stale once (2026-10-30 05:49 pass probed wrong tails for Red/Zed → misleading 0/0/0)
- log triage: `[orpc] ERROR … UNAUTHORIZED` spam (statuses.list/tasks.listPaged/projects.list/tasks.inbox/employees.list) = logged-out client polling (expired browser session), NOT a server fault — ignore unless volume spikes
- overlaps: claim-time cap fix (#56) first shipped in v2.52.1, live on prod since 2026-10-30 02:57 UTC. Rolling-24h probes resurface PRE-FIX intersections (5 seen 10-29 11:11–12:01, expected) until ~10-30 12:01 UTC — flag as regression ONLY if BOTH runs started after 2026-10-30 02:57 UTC (persisted probe SQL carries a dedicated `post_fix_overlaps` count for this — one glance, no mental pairing). After the ~12:01Z pass the pre-fix pairs age out — expect overlap_pairs=0 from then on; any surviving pair is post-fix by definition → regression
- persist probe SQL alongside evidence (`watchdog-YYYYMMDD-HHMM.sql` in the output dir) — un-persisted SQL caused a false overlaps=0 in the 03:18 pass
- RBAC gate alive (2026-10-31, #82): unauthenticated POSTs to `/rpc/vault/secrets/create` and `/rpc/settings/update` must return `UNAUTHORIZED` — anything else = role gate gone (probe line 5 in scripts/tandem-prod-probe.sh). Wire-path trap: vault procedures are NESTED (`/rpc/vault/secrets/*`, `/rpc/vault/folders/*`) — the flat `/rpc/vault/create` in the secret.router.ts header comment is STALE and 404s; a 404 also greps 0 UNAUTHORIZED → probe counts a false rbac_gate_open if you use the flat path
- psql `ON_ERROR_STOP=1` halts the WHOLE probe script on the first error; a CTE name is single-statement scoped — reusing it in the next statement errors ('relation does not exist') and silently drops the remaining checks. Inline the CTE into each statement that needs it, or split part B (07:38 pass: part 1 halted at CTE reuse, remainder re-ran as `-0738b`)
- run→employee join = `task_runs.employee_id = "user".id` — task_runs.employee_id FKs user.id DIRECTLY (schema.ts:373), NOT ai_employees; get employee names via `LEFT JOIN "user" u ON u.id = r.employee_id` (verified 2026-10-30 07:38)
- deploy-window suppression (2026-10-31, critic): the release train tags BEFORE the CT102 bump, so `prod!=latest` during a bump is EXPECTED — the probe's version check only alerts when the newest tag is >20 min old (in-window mismatches go to output/tandem/deploy-window.log only). Trigger: 4 false anomaly lines on 10-31 (01:35/02:30/04:41/07:49 UTC), each inside a tag→bump window (v2.55.1 tagged 04:33:40 → anomaly 04:41:27, etc.). A mismatch persisting past 20 min = genuinely stalled bump and still alerts; missing/unresolvable tag fails CLOSED to alerting. When reading old anomalies: a single-tick `version:` line adjacent to a tag timestamp is a deploy artifact, not an incident
- `/rpc/meta/version` is POST-only (GET returns Not found)
- tasks.status has NO FK (deliberate — schema.ts:213-215: "deleting a status moves its tasks back to the first status"; a bare FK would break status-delete, FK must ship with same-tx move or deferrable constraint) → legacy semantic strings ('doing') can survive the uuid remap as dangling values; probe `dangling_total` (tasks LEFT JOIN task_statuses, s.id IS NULL) must be 0 every pass — a dangling status = task invisible to dispatch + board (both key off the category join). Incident 2026-10-30 → #62 (1 row: 9515f3f8, Zed, status='doing'). RE-ENTRY HOLES CLOSED (2026-10-31, #88/#89): setStatus membership guard shipped (SPEC 2026-10-30) + the subtask-unblock restore now resolves through resolveRestoreTarget (unknown/malformed id → todo, working-category → todo) — gating.service's direct db.update was the last unguarded tasks.status writer; the liveness sweep is the class backstop (bounces any stranded working task ≤ 15 min)
- dispatch/stuck checks key off CATEGORY enum values (shared/enums/category.ts, 8 values incl backlog), never uuid literals; seeded map: 'To do'=ready, 'Doing'=working, 'Blocked'=paused. Stuck = working-category task with no RUNNING run and no queued dispatch. Runs-gap is NOT a stall signal by itself: 0 runs in rolling 6h is benign when open tasks by category show nothing dispatchable (no ready/working/backlog) — probe `SELECT s.category, count(*) FROM tasks t JOIN task_statuses s ON t.status=s.id GROUP BY 1` before calling a stall (2026-10-30 05:35 pass: 3 done + 2 paused only, 0 runs = idle, correct)
- employee rows live in `ai_employees` (PK user_id → "user"); names/executable via join on "user" — there is no `employees` table, and `ai_employees` itself has NO name/title columns (assignee labels always come from the "user" join)
- task→employee join = `tasks.assignee_id = ai_employees.user_id` — tasks has NO employee_id column (probing with t.employee_id errors; verified \d tasks 2026-10-30)
- fail_streak is a COLUMN on tasks (int, default 0), not derived — probe `SELECT ... FROM tasks WHERE fail_streak >= 2` directly; deriving streaks from run history double-counts retries
- watchdog has no SSH key for employee hosts (keys live in Tandem vault — never extract); agent-side = DB proxies: dispatch-failure LIKE probe, fail_streak, reaper result

## Known-open
- deferred: QUEUED run state if queue wait ever > 30s (watchdog check above is the tripwire; tracked #59)

## Governance
- FULL AUTO on all lanes (owner ungated 'proposal' 2026-10-31): bugs, watchdog hits, audits, tech-debt, AND new-direction product features ship autonomously - the SPEC diff documents every decision
- bump script pre-flight aborts on non-idle prod (live runs or claimable work) - BUMP-ABORT exit 3 = retry next pass
- monthly restore drill (critic, first pass of month): rehearse row restore + tag re-pin on the TEST stack
- prod bump: run the dockhand-ops upgrade script ON eden (API `?env=1`), never the retired /tmp/tandem-bump.sh on CT102 — dockhand moved 2026-11-06; see ship-chain "prod bump"
- OIDC registry RESIDUAL (post-#61, 2026-10-30 11:12 UTC): prod row re-encrypted in place (v1 envelope, 397 B, decrypt roundtrip identical; verified via `POST /rpc/auth/config` unchanged + probe `oidc_plain`=0 + unit tests in #65). Backup row: cron/output/tandem/issue61-backup-20261030-1111.json (rollback = restore verbatim; plaintext read-fallback stays). Watchdog probe now alerts on `oidc_plaintext_row`. Pre-rewrite pg dumps still hold the plaintext secret — IdP-side rotation optional if retention requires.

## Dead-round wedge shape (#292 class, PROBED 2026-11-06 — probe 5f arm `wedge`)
- tasks in an in_review-CATEGORY status with review rows but ZERO PENDING rows, where the newest verdict (`max(coalesce(decided_at, created_at))`) landed AFTER `tasks.updated_at` — the round opened, every row left PENDING and the task never left in-review. The newest-flow-event-after-last-write invariant keeps legal manual re-opens (the move write is newest) and live rounds (PENDING rows exist) silent. Two-pass confirm then id-set dedupe (ghostset pattern).

## Waiting-answer strand shape (#314 class, PROBED 2026-11-06 — probe 5f arm `strand`)
- tasks in a waiting_answer-CATEGORY status with NO PENDING ANSWER obligation where the newest ANSWER resolution (`max(coalesce(resolved_at, created_at))`) landed AFTER `tasks.updated_at` = the strand #314 closed (cancel-before-CAS race, or any writer that leaves the flow without cancelling). Category-based (resolve task_statuses), never seeded ids. Manual parks (park write is newest) and live questions (PENDING row) stay silent. Same two-pass + dedupe.
- 5f validation (2026-11-06): seeded 2 illegal + 5 legal shapes on tandem_e2e → exactly the 2 illegal selected (controls excluded); live block 3x through a fake-CT harness → SILENT / ALERT(both arms) / SILENT(dedupe); prod double-run rc=0 silent; blind reviewer ZERO FINDINGS.

## Stalled-review turn shape (#397 class, PROBED 2026-11-10 — probe 5f arm `stallrv`, v≥2.78.13)
- tasks in an in_review-CATEGORY status holding a PENDING AI reviewer row in their CURRENT round (`round = max(round)`), older than 5 min, with NO RUNNING run on the task and no run started for that reviewer since the row was minted (`tr.started_at >= r.created_at`) — the crash window between the round-open transaction and the reviewer turn (#394 moved the dispatch after the commit). The dispatcher tick's `sweepStalledReviewTurns` re-fires it within seconds (60s grace), so a surviving shape past 5 min across two passes means the sweep itself is broken. Version-floored at 2.78.13; two-pass confirm + id-set dedupe (`stallrv.prev` / `stallrv.alerted`).

## Probe versioning (#331, every critic pass)
- Live probe must be byte-identical to `origin/dev:scripts/tandem-prod-probe.sh`; drift check command + rc table in Runbooks "Probe deploy".
- Probe feature floors are code constants (retention 2.74.0, sweep 2.55.2) — a fresh state dir cannot arm a pre-feature image.
- Inspection runs with a non-default `TANDEM_CT_ADDR` MUST set `TANDEM_PROBE_STATE` (the probe refuses to write the prod trail otherwise).
