<!-- MIRROR of the tandem-ops skill (source of truth). The owner wiki edits win: the loop diffs and merges them back into the skill. -->

# Process changelog

# Tandem process changelog

## 2026-11-01 09:45 UTC — build pass (#162 shipped)

- Shipped #162 (DISPATCH CLAIM LAW + GUARD-SETTLE LAW): #166 merged, release train #167 → v2.60.10, prod bumped + verified (docker ps healthy, POST /rpc/meta/version = 2.60.10, public 200).
- Process improvement (signal-warranted): hit the post-merge stale-fetch flavor of the clone quirk — plain `git fetch origin` served the pre-merge dev ref right after `gh pr merge`, PR-create failed 'No commits between main and release'; remedy (gh api verify + `git fetch origin +dev:refs/remotes/origin/dev --force`) added to ship-chain Runbooks.

## 2026-10-30 11:15 UTC — cron-critic pass

Signal: duplicate-evidence spam (anti-noise violation). Tandem-triage, while still scheduled through peak hours (runs 03:48–08:03 UTC), posted 5 comments on issue #62 (04:53–08:07 UTC) all restating `dangling_total=1`, plus one on #61 — zero new facts. Peak schedule was already corrected to `0 10-23,0 * * *` before this pass; the prompt lacked the concrete example.

Changes:
1. **tandem-triage prompt**: anti-noise rule sharpened — re-verification with same numbers is explicitly NOT a new fact; cites the #62 five-comment example; nothing-new passes must deliver 'nothing actionable'.
2. **tandem-prod-watch prompt**: added the missing DEDUPE rule (comment only NEW facts, one comment per distinct state; labels comments 'Watchdog pass', never 'Triage pass') and a METRICS rule — acting passes (investigate/comment/heal) now append `{job:'watchdog'}` outcome lines to passes.jsonl (probe script already logs green lines; skill law: every cron appends).
3. **scripts/tandem-prod-probe.sh**: overlap-check window no longer hardcodes `'2026-10-30 02:55+00'` — reads marker file `output/tandem/overlap-since` (fallback = old date). Next overlap fix: `date -u '+%F %H:%M+00' > .../overlap-since`. Verified: `bash -n` OK, full probe run green/silent (exit 0), marker seeded.

Not changed: schedules (all within skill; peak probe-only holds), weekly-review (first run pending Mon 2026-11-02), critic itself.

## 2026-10-30T23:07:08Z — cron-critic pass (23:00 UTC run)
- tandem-prod-watch: REMOVED peak-window/watch-only gating (01:00-10:00 UTC watch-only + off-peak heals) → 24/7 auto-heal. Signal: human-time gating in prompt (law 6); it had deferred safe heals all night.
- tandem-triage: (1) added step 0 (gh issue list every pass; open actionable issue = hard no-idle) after 11 consecutive idle passes 12:01-22:07 UTC with 4 open P2/P3 issues (#67-#70) — never-idle law was in prompt but ignored; (2) added ANTI-NOISE hard rule with the #62 example (3 consecutive 'dangling_total=1, no drift' comments) — the spam source was triage, not watchdog; (3) honest metrics: green_pass=false on any pass that neither ships nor files+implements, `generated` field now mandatory (11 fake-green rows corrupted the critic dataset).
- tandem-critic (self): prompt pointed at nonexistent cronjob_manage → jobs.json atomic-edit mechanism (backup + flock + tmp/rename). Skill cron-critic section updated to match; 'triage (off-peak hourly)' → 'hourly, 24/7' in skill anti-noise law.
- Backup: jobs-backup-20261030T230644Z.json. Verified on disk post-write.

## 2026-10-31T11:20Z — cron-critic pass (11:00 UTC run)
Signal: watchdog self-noise. 4 probe anomaly lines on 10-31 (01:35/02:30/04:41/07:49 UTC), every one a single tick inside a tag→bump deploy window — the release train tags BEFORE the prod bump, so `prod!=latest` is expected for the bump's duration and the probe's version check false-fired 4× to the thread in one day.

Changes:
1. **scripts/tandem-prod-probe.sh**: version-mismatch anomaly now requires newest tag age >20 min (= genuinely stalled bump); in-window mismatches are suppressed from stdout and logged to output/tandem/deploy-window.log instead. Verified: bash -n clean, live run green/silent (rc=0, prod=2.56.2), tag-age resolution checked both ways — real tag resolves (v2.56.2 → 1231s), missing tag fails CLOSED to alerting.
2. **tandem-ops references/watchlist.md**: deploy-window suppression entry added (check + how to read old single-tick `version:` anomalies).

Not changed: no cron prompt/schedule edits — triage shipped on all 8 passes today (never-idle holds), zero duplicate evidence comments (one ship-note per issue), SPEC.md diffs present on every behavior PR (#89/#93/#95/#97/#98), all jobs last_status=ok, weekly-review first run pending Mon 11-02 as scheduled.
2026-10-31T14:52Z incident: release-train fix raced the 14:00 build pass (both fixed releaseRules; cron's #109 won, my #116 closed superseded). 2nd incident: stale local git fetch manufactured a phantom dev-rewind - cost ~20min of debugging. LESSON for critic: (1) interactive vs cron parallel-ship dedupe, (2) verify refs via gh api not local fetch when confused
supply-chain pass 2026-10-31T14:45Z: #112 shipped v2.56.5 — PR118(green) -> dev, PR119(green) -> main, Release success, docker job success, CT102 bump 2.56.5 healthy, /rpc/meta/version=2.56.5, public 200. Gate: scripts/check-supply-chain.sh + CI job; 10 actions SHA-pinned; per-job permissions; Dockerfile digest pins; 9 unit asserts. e2e flake tasks-awaiting rerun-once green. No schema migration.
2026-10-31T15:40Z build pass (#111 feature flags): PR120(green, squash) -> dev, PR121(green) -> main, Release success, tag v2.57.0, CT102 bump healthy, /rpc/meta/version=2.57.0, public 200, rollback compose-backup-tandem-2.56.5.yaml. SPEC diff first commit; unit 100% coverage; e2e 47/47; manual browser pass OFF/ON vision-verified. Process: skill+wiki gain jobId-parse law (deploy POST {"jobId":...}) + e2e SQL-seed law (app-side $default; 1 message per run turn).
2026-10-31T16:15Z build pass (#110 cross-model review): probe went red 3x on a creep-tripwire false positive (skill law line 'no weekly cycle' undetectable as negation) — fixed both sides (law line reworded to detectable negation, probe regex no.?weekly/no.?peak), probe green re-verified. Then #110 implemented: tandem-critic cron pinned model=auto/gemini (serves gemini-3-flash-preview; live-tested 3/3 with forced tool-calls 1.6-5.7s) vs build/triage coding combo (glm-5.3-flash) — decorrelated family per CrossAudit rationale. GPT-5.6 lanes auth-dead (codex 401), claude lanes dead (500/401), minimax-m3 pre-dispatch-skipped 187h cooldown — gemini was the only live decorrelated combo. Backup jobs.json.bak-critic-model-20261031; rollback = model:null. First pinned critic run 23:00Z; watch failure_streak next pass. Wiki+skill synced.
2026-10-31T17:30Z build pass (#113 game-day drill): PR122 -> dev (SPEC.md "Ops drills" contract first commit; scripts/restore-drill.sh + guard unit test; fmt/lint/coverage 42f-345t/typecheck/e2e 47/47 green). First live game-day on TEST stack: 3/3 green (redis-stop 0.4/0.7s, bad-tag-deploy 1.0/1.1s, settings-corrupt 0.4/0.5s), backup evidence + report in cron output. Gap #123 filed (settings-corrupt: no live detector). Laws: pgrep ancestor-argv self-match -> bracketed busy-check pattern; bash fn names carry no dashes -> dispatch maps + whitelist. Skill+wiki synced.

2026-10-31T18:40Z build pass (#123 live settings detector): PR125(SPEC first commit, green) -> dev, PR126(green) -> main, Release success + docker success, tag v2.59.0, CT102 bump healthy (jobId parse + docker ps assert), /rpc/meta/version=2.59.0, public 200, backup compose-backup-tandem-2.58.0.yaml. Detector: shared-parse law (reader + auditor share parseFlagsMap / registry decrypt+schema — no divergent copies); corrupt→503+boot ERROR verified live on built server; drill settings-corrupt re-run 1/1 with gap line flipped. Unit 388t 100% cov; e2e 47/0 failed (1 flaky rerun-once).

2026-10-31T19:55Z build pass (#127 OIDC linking takeover): audit fan-out (3 read-only auditors: security/perf/tech-debt) -> #127 P1 filed+shipped same pass; #128/#129/#130 queued. Root: auth.service blanket `trustedProviders` grant for every configured OIDC provider let better-auth 1.7.14 link on UNVERIFIED IdP email claims into any verified local user (boot admin emailVerified:true) — silent ADMIN takeover. Fix: single `accountLinkingPolicy()` seam, no provider ids trusted; SPEC "Auth" contract first commit (f2bf596); unit pins no-trustedProviders for any provider set. Gates: ts/lint/fmt/unit 383t/build/e2e 48/48. PR131 green -> dev, train PR132 green -> main, Release+docker success, tag v2.59.1, CT102 bump healthy, /rpc/meta/version=2.59.1 (POST — GET lies 'Not found'), backup compose-backup-tandem-2.59.0.yaml. Laws added: FANOUT-CLOBBER (audit subagents' git fetch overwrites FETCH_HEAD — re-fetch dev + verify SHA before checkout -B, else branch cuts from the main-side chore(release) commit); IMAGE-PUBLISH ORACLE (anon ghcr tags/manifests unreliable on this private package — Release `docker` job conclusion is the publish check).

## 2026-11-01 — v2.60.0 → v2.60.5

- **v2.60.x perf train (#130 slices, #139/#141/#143):** dispatcher 5s tick bounded (scan WHERE pushdown, one GROUP BY cap count, transcript-free reaper, hot-path indexes); transcripts on demand (`tasks.runTranscript`, snapshots carry live output only); description off the wire (`tasks.getDescription`).
- **v2.60.5 fix (#145/#146):** edit-modal save with an unresolved/failed on-open description prefetch no longer wipes the stored body — SPEC NO-SILENT-WIPE GUARD; e2e pins prefill-survival + failed-fetch-survival.
- **TRAIN MERGE-METHOD LAW (verified):** trains merge via MERGE COMMIT only (`--merge`, never `--squash`/`--delete-branch`). `.releaserc.json` releaseRules maps only revert→patch → a squash train's sole `chore:` commit silently skips the tag (workflow green, docker skipped). The merge commit carries the fix/feat-typed commit into main's reachability — why v2.60.4 tagged from a chore-titled train.
- Audit fan-out 2026-11-01 (4 lanes): security clean; filed #147 (stuck-RUNNING reaper silent + unwatched, P2), #148 (runTranscript e2e gaps), #149 (SPEC contract rot x4), #150 (attachment byte orphans).

## 2026-11-01 — v2.60.6 train (#147)

- **fix(dispatcher) #147:** reaper liveness — failed sweeps log rate-limited (1/5min) instead of silent `catch { return 0 }`; boot dispatcher start now retries on a fixed 30s machine interval (`ensureDispatcherRunning`) instead of a bare await that a redis blip turned into "serving with no dispatcher and no reaper". SPEC REAPER LIVENESS LAW (spec-first commit aa2beb8), 6 unit tests, gates 431/431 unit + 50/50 e2e, released + bumped (prod verified 2.60.6 healthy) + probed.
- **Probe check replaced (#147):** fixed-40min `stale` count → settings-aware `ghostset` (run_timeout_ms + 5min margin; prod=2h, old shape false-alarmed long runs), 2-consecutive rule + run-id fingerprint dedupe; stale "Peak-aware" header comment purged (24/7 law relic). Validated read-only vs prod before enabling.
- Release branch recreate law exercised again: `origin/release` absent (v2.60.1 --delete-branch burn) — recreated from dev tip bea2485 + force-push, train merged --merge (never squash), release+docker jobs green.
- Issue-close behavior reconfirmed: train merge to main auto-closed #147; ship note went out as a plain comment (close-with-comment on a closed issue posts nothing).
- 2026-11-01 (v2.61.0): #172 boot-seed credential law shipped (SPEC Boot seed law; ADMIN_PASSWORD required, default refused, forced first-login rotation; e2e harness migrated to pinned seed + rotation-aware login). Prefill-wipe + oRPC curl-probe laws added to Runbooks. No change warranted otherwise — single-issue pass, clean gates.

- 2026-11-01 (#173 pass): REST body law added to ship-chain reference — h3 readRawBody is the only bun-preset-safe body consumption; early responses on body-carrying POSTs must drain first (client-side reset). e2e anon-context storageState law. 1 shipped (#173, v2.61.1), spec updated (route table + attachments flow), 52/52 e2e.

- 2026-11-01 (#177 pass, v2.61.5): task-page contextual workflow verbs shipped (desktop aside + mobile sheet, one click, no drawer round-trip). En-route finds, all fixed in the same train: abandon 400'd in work states (dead drawer verb), submit keyed off the seeded doing id (refused custom working statuses), and per-agent workers never synced on employee create (runtime-minted agents wedged RUNNING forever — WORKER-ROSTER LAW). 2 new e2e-authoring laws + out-of-band server law. Unit 536, e2e 57/57, prod verified 2.61.5.
- 2026-11-02T01:55Z #205 pass: probe-edit anchor law added (partial-anchor patch mangled the probe; caught pre-ship). Shipped: obligation-lifecycle teardown (category-resolved) + probe check #8 phantomob; prod 2.62.4. No other change warranted (existing validation law caught the class).
