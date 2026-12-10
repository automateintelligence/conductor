---
name: autodev
description: The conductor worker. One fire = one phase of progress toward the spec's done-gate. Re-loads the goal, reconciles from durable state, runs the machine done-gate, claims and executes the next phase in a fresh subagent via the recipe, merges through the safety gate, writes a handoff, and exits. Driven by cron /loop; never ends the run itself.
---

# /conductor:autodev — one phase per fire (§8)

Autonomous. **Ask no questions.** Do exactly one coherent phase, then exit. The cron `/loop`
re-fires you; only a green done-gate (or an explicit escalation-halt) stops the run.

**The done-gate is frozen (§5).** Never edit an existing assertion in `assertions/manifest.yaml`
or a test file it references — the runner fail-closes (`exit 6`) on any change to a frozen check.
Make a red assertion green by implementing the **product**, never by weakening the check. Closing
a real coverage gap ADDS new assertions via `/conductor:assertions-to-tests`; it never edits or
deletes existing ones.

**Run infrastructure is OWNER-owned (same class as the frozen gate).** The Tier-B resume script,
its crontab lines, merge-gate env (`CONDUCTOR_MERGE_VERIFY`, `CONDUCTOR_MIN_REVIEWS`, …), the
driver-cron cadence, and anything under `~/.claude/scripts/` are guardrails around you — a worker
must NEVER modify them mid-run, however good the improvement looks (live finding 2026-07-02: a
worker rewrote its own watchdog unreviewed). Found a real defect in them? Escalate it —
`escalate.file_followup(debt)` with the proposed patch — and keep working. The only exception is
step 3b's terminal crontab removal.

> **Conductor CLI path:** installed plugins are not on `PATH`, so invoke the CLI by ABSOLUTE path
> as `<conductor-plugin-root>/bin/conductor` (written `conductor` below). Resolve
> `<conductor-plugin-root>` in this order: `$CLAUDE_PLUGIN_ROOT` when your host exports it (Claude
> Code does; Codex has no verified equivalent); otherwise **the directory this `SKILL.md` lives in,
> two levels up** — `<root>/skills/autodev/SKILL.md` means `<root>/bin/conductor`. That second form
> works on every host and never goes stale, because you already know the path you read this from.

0. **REGISTER OWNERSHIP — before any product work, and before step 1.**
   `conductor run own` (add `--run <run-key>` when more than one run is active). It records
   THIS SESSION as the run's owner in `.conductor/runs/<run-key>/owner.json`, and the cron
   driver refuses to fire while that record names something live — so the twenty-minute tick
   cannot start a headless phase underneath you while you are working in the same checkout.

   **It can refuse, and a refusal is not something to work around.**
   - *"is owned by … (live)"* — someone or something else is already executing this run.
     **Stop.** Do not register, do not do product work. `conductor status` names the owner.
   - *"exposes no session identity"* — your host did not give this session a durable handle
     (`$CLAUDE_PID` on Claude, `$CODEX_THREAD_ID` on Codex; both are undocumented and a host
     upgrade can withdraw either). **Stop and escalate.** Registering something weaker is worse
     than not registering: a record nothing can verify blocks the run permanently.
   - *"already owned by the wrapper that launched this session"* — you were started BY a
     conductor fire that already holds the record. That is success; continue to step 1.

   **Release it when you exit:** `conductor run disown`. If you crash instead, the record is
   still recoverable without a timer — your session's exit is provable, so the next fire clears
   it (`conductor run disown --force` is only for a record that cannot be interpreted at all).
   Never delete `owner.json` by hand.

1. **RE-LOAD GOAL (fresh context).** Done only when `conductor assert run --level spec` exits 0.
   Re-read goal + paths from the durable handoff/ledger; trust git/issues, not memory. Read the
   run branch from `<project>/.conductor/run_branch`; file missing → recompute the EXACT name
   with `RB="$(conductor run-branch name <goal spec path>)"` — the single-sourced resolver;
   never derive the slug in prose — and check `git ls-remote "$(conductor
   remote)" "refs/heads/$RB"` — present → rewrite the file (fresh-clone reconcile); absent
   while the goal says topology is configured → HALT and escalate (never fall back to a wildcard
   scan or to direct default-branch merges). **Resolve the remote with `conductor remote`, never
   assume `origin`** — it derives the remote from the repo URL (many repos use `github`), matching
   what `merge-gate` uses; a hardcoded `origin` fails the fetch/merge on those repos.
1b. **KEEP THE RUN BRANCH CURRENT (every fire, before anything else builds).** On the run
   branch, run the resolution and the merge as ONE `&&` chain, so a failed resolve cannot fall
   through into a git command:

   ```bash
   R="$(conductor remote)" && D="$(conductor default-branch)" \
     && git fetch "$R" "$D" && git merge "$R/$D"
   ```

   `conductor default-branch` is the single-sourced resolver and it FAILS CLOSED: it prints
   nothing and exits non-zero when the repo's default cannot be resolved from remote metadata.
   The `&&` is the enforcement — nothing after it runs, so `git fetch "$R" ""` on an empty `$D`
   is impossible. **A non-zero exit from that chain at the resolver is not a retry: STOP this
   fire, write the handoff, and escalate to the owner to fix the remote metadata.** Never
   substitute a guessed default.
   MERGE, never rebase — a shared integration branch's history is load-bearing; phase branches
   may rebase, the run branch never does. Conflicts get resolved NOW, by you, in this small increment — or
   escalated — never left to accumulate for the owner's final review. If the merge brought
   changes, re-run `conductor assert run --level spec` before proceeding: gate-green must mean
   green against CURRENT reality, not day-1 reality.
2. **RECONCILE (precedence git/tests > PR > label).** `conductor ledger reconcile <n> --from-gate
   --commits <k>` where `<k>` = commits this phase branch gained THIS fire (0 if the fire made
   none) — reconcile's no-progress leg needs it, and omitting it is fail-safe (defaults to
   "not reported", never a false block). Test state is **derived** from
   `assertions/run/results.json` via the issue's `conductor-assertions` marker; never hand-report
   `--tests-red` (worker-reported truth decays). Run `conductor assert run --level spec` first so
   results.json is fresh. A closed `status:done` phase whose gate is green is **terminal** —
   reconcile leaves it closed even without PR state (git/tests > PR); pass `--pr-merged` only when
   you have verified it. The per-phase retry count is **durable** (issue body) and maintained by
   reconcile itself — this IS the PROGRESS SELF-CHECK, mechanized: a still-red OR making-no-progress
   (`--commits 0`) live-owned phase is counted, and at the cap → `status:blocked`
   (`retry-cap-exceeded` when red, `no-progress-cap-exceeded` when green-but-stuck — the latter
   stops a phase that can't merge from looping forever); `stale-lease-reclaim` resets it.
3. **SPEC-DONE GATE.** `conductor assert run --level spec` (fail-closed; unrunnable = NOT done).
   **All green AND no plans left** → the run is complete:
   **3a. OPEN THE FINAL OWNER PR (run topology only — skip when no run branch is configured).**
   Verify the run branch is not behind the default branch (step 1b just merged; re-check).
   Generate the review packet — `conductor run-packet <run-branch> > /tmp/packet.md` — then
   resolve the base and open the PR as ONE `&&` chain, so an unresolved default means NO final
   PR is opened rather than one opened against a guessed base:

   ```bash
   D="$(conductor default-branch)" \
     && gh pr create --base "$D" --head <run-branch> --body-file /tmp/packet.md
   ```

   A non-zero exit at the resolver → STOP and escalate; do not open the PR by hand. Title
   "Conductor run complete: <spec-slug> — owner review", and assign the owner. **NEVER merge
   this PR — not with merge-gate ok, not with --admin, not at all.** It is the owner's single
   review point for the whole run; conductor's authority ends at opening it. (Where the repo
   has branch protection, the server enforces this; where it doesn't — free-plan private
   repos — this rule and the base leg are the enforcement.)
   **3b.** Mark done, use **`CronList`** to find the driver cron, then
   **CronDelete** it, AND remove any Tier-B OS fallback — the crontab lines carrying the
   literal marker `# conductor-autodev <main-root>`:
   `conductor resume-script uninstall-cron --project "$(dirname "$(git rev-parse --path-format=absolute --git-common-dir)")"`
   — the tested equivalent of `crontab -l | grep -F -v -- "<marker>" | crontab -` (`grep -F` =
   fixed string: drop exactly the lines containing the marker, byte-for-byte, no regex). The
   marker's `<main-root>` is the MAIN-checkout-root path, identical from the run worktree and
   the owner checkout — `--show-toplevel` is not — and `uninstall-cron` computes it with the
   SAME implementation `install-cron` used, so install and removal always agree — else the
   heartbeat keeps firing no-ops forever.
   This removal is the ONLY sanctioned mutation of run infrastructure. The final handoff names the leftover run worktree and `.conductor/run_branch` — they stay
   until the owner resolves the final PR; the next `/conductor:start` reconcile removes them
   once the run branch is gone from the remote. Final handoff, STOP.
4. **PICK the next eligible phase** (unassigned & not blocked/done; climb the ladder):
   - phase available → SPLIT-CHECK (§6.1); else run the recipe.
   - plan done → `/superpowers:writing-plans` next plan → `ledger.generate` (or `ledger.convert`).
   - no plans left but assertions red → `/superpowers:writing-plans` to close the gap → generate.
4b. **DECISIONS PRECONDITION — fail-closed, BEFORE the claim.**
   `gh issue view <phase-issue#> --json title -q .title | conductor plan-lint <plan.md> --phase -`
   **Pipe the title in; never interpolate it into the command.** Real phase titles carry `"`,
   `|`, and backticks — this repo's own plan has two — so a quoted `--phase "<title>"` is a
   quoting bug waiting for the wrong phase. `--phase -` reads it from stdin, which has no
   quoting failure mode. Exit 0 → it prints this phase's ADR references on
   stdout; keep them for step 6. Exit non-zero → **do not claim, do not implement.** Escalate
   needs-human (§9) and STOP the run: this is the one precondition a worker cannot satisfy
   itself, because the missing decisions are exactly what it would need in order to know what
   it must not undo. Guard the escalation against duplicates — if a needs-human issue for this
   is already open, just write the handoff and exit; every later fire re-checks and re-halts
   until an owner fixes the plan, so it must not file a new issue each time.
   **This is the decisions leg ONLY, never the full `plan-lint`** — deliberately. The full lint
   stays out of a headless fire (an unrelated plan defect must not be able to stop a run with
   nobody standing by); this one check must be in it, because without it an upgraded in-flight
   run — a pre-0.9.0 plan that started before 0.9.0 and never goes back through `start`/`prepare`
   — would keep working phases with nothing carrying their decisions, which is the exact failure
   the `**ADRs:**` line exists to prevent. **Upgrading conductor mid-run? Rerun
   `/conductor:prepare` before resuming** — that backfills the dialect and clears this halt.
5. **CLAIM.** `ledger.claim(phase, worker, now_ts, ttl)`. If False, back off and re-pick.
6. **EXECUTE the phase in a FRESH SUBAGENT** via the recipe (one PR per phase). **Build to the
   SPEC:** hand the subagent the plan's `Normative spec:` path plus this phase's `**Spec:**`
   sections and require reading them BEFORE implementing. The plan is a summary and the assertions
   are only the mechanical done-floor — the spec's spirit and intent is the work, so gate-green is
   necessary, never sufficient.
   **Build within the DECISIONS:** hand it the `**ADRs:**` references step 4b printed, and require
   reading them BEFORE implementing, with the same force. **An ADR binds the phase exactly as its
   Spec sections do** — it records a decision already made and closed, so the work is constrained
   by it, not free to relitigate it. This is the leg that used to be missing: a decision that lives
   only in an ADR is invisible to the plan AND to the gate, so a worker resuming a later phase can
   undo it while every check stays green (live finding 2026-08-01 — "SUMO case roles are not
   adopted" and "extraction closes over the relation taxonomy, not the synonym map" reached no
   worker). `**ADRs:** none` is the plan author's explicit "none apply"; a MISSING line is a plan
   defect, never permission — step 4b already refused to claim the phase over it, so you never
   reach here blind. Believe an ADR is wrong? Escalate it (§9, patch-later or needs-human) and
   keep building to it meanwhile — never quietly build against a closed decision.
   Conducted skills: the `superpowers` ones are plugin skills; `code-review`, the opposite-host
   review wrapper, and `document-release` are **environment-provided** commands (verified by
   conductor's preflight, which names each of them in your host's own invocation form — run
   `conductor preflight` rather than assuming a form):
   0. **Reconcile-within-phase (restart safety):** diff the phase's `- [ ]` tasks against
      `git log` on the phase branch (per-task commits are the breadcrumbs) and the gate's
      per-assertion state; skip tasks already done. A dirty tree left by a dead worker: commit it
      to the phase branch as `wip: reclaimed partial work` — never discard it, never build over
      it blind.
   1. `/superpowers:subagent-driven-development` to implement the phase's tasks — on a phase
      branch forked from the RUN branch (never from the default branch when a run branch is
      configured).
      **TEST SCOPE PER TASK: the focused test file covering what THAT task changed, plus
      lint/typecheck on the touched files. NEVER the project suite.** Say this in the dispatch
      prompt itself, not as a correction afterwards — the sub-skill does not scope it for you, so
      an unscoped implementer runs the whole suite once per task and the cost is N full runs a
      phase. A reviewer never re-runs tests the implementer already ran on identical code; the
      implementer's report IS the test evidence. The full suite runs exactly once per phase,
      mechanically, inside `conductor merge`'s gate (step 7) — never in a worker turn.
      **CODING RULES: put these six lines in the dispatch prompt, word for word** (adapted from
      the Ponytail plugin, MIT licence):
      - Before writing, list every place the change must reach: callers, tests, fixtures, config. Do all of it that is in the task's scope. If the correct change needs more than that, report it and stop.
      - Choose in this order: does it need to exist; reuse what the repo already has; the standard library; an installed dependency; one clear line; only then the least new code. At that last step, a well-known library that already does the job beats writing your own; check the repo's dependency file before adding one. The order never trims tests, validation, error handling or anything the task asked for.
      - No options, settings or layers "for later". Keep the repo's existing structure and conventions unless the spec, the plan or a review finding calls for a change.
      - A bug fix checks every caller of the code it touches and fixes the cause once, where the cause lives. A cause in shared code is fixed there, not with a guard in each caller.
      - Code that is moved or merged keeps its validation and error handling.
      - A known shortcut gets a code comment stating its limit and when to upgrade.
   2. `/code-review` (self-review) per task — review against the phase's Spec sections and ADRs,
      not just the diff. 3. **commit after every task.**
   3b. **Do NOT run the project test suite here.** You have just finished the phase and the
      instinct is to verify everything before opening the PR — don't. It runs moments later
      anyway: step 7's `conductor merge <pr>` invokes merge-gate, which executes
      `CONDUCTOR_MERGE_VERIFY` (default `pytest -q`) against `refs/pull/<pr>/merge` — a machine
      check that costs you no turns and that you cannot skip. Running it yourself first duplicates
      that check at the price of worker turns, and on a suite of any size the duplicate dominates
      the phase's wall-clock. Step 1's per-task focused tests plus that gate ARE the testing
      contract; there is no third run. **`conductor assert run --level spec` is neither of them**:
      the done-gate executes only the frozen assertion files, pinned per-file with plugin autoload
      disabled, so gate-green says nothing about the project's own tests.
   4. **one PR per phase, base = the RUN branch** (`Closes #<phase-issue>` for traceability —
      merge-gate blocks without it, and its base leg blocks any other base with
      `base-mismatch`; run-branch merges don't auto-close issues — `phase-done` does that).
   5. **Opposite-host review.** Write the phase brief — its Spec sections and ADRs, verbatim —
      to a temp file OUTSIDE the worktree (e.g. `mktemp`), so the next fire's step 0 never
      commits it as reclaimed work, push the phase branch, then run `conductor review <pr> --brief <file>`
      from the phase worktree. It launches the reviewer host for you (the host you are NOT;
      `conductor preflight` names it — `codex` on a Claude-hosted run, `claude` on a Codex-hosted
      one) read-only against the PR head within one wall-clock budget for the whole command
      (540 s by default, preflight included), and prints the
      review on stdout. Give the shell call that runs it a timeout of at least 600 seconds (on
      Claude: the Bash tool's `timeout: 600000`) and wait for it in the foreground — never
      background it and move on: a killed `conductor review` kills its reviewer and the review
      is lost. Post
      that stdout as a PR comment starting with the gate's review marker
      (**`CONDUCTOR_REVIEW_MARKER`, default `<Opposite-host> review`** — `Codex review` on a
      Claude-hosted run, `Claude review` on a Codex-hosted one). Exit codes:
        - **exit 2** — refused before any host ran; stderr names the reason. Fix the fixable
          preconditions and re-run: `checkout-stale` → push, or check out the PR head;
          `brief-too-large` → shorten the brief; bad timeout → fix the flag. Anything else
          (reviewer host not on PATH or unresolved, host launch failure, `gh pr view` failing
          twice) is not something an unattended worker can repair: take the same-host
          `code-review` fallback below, with reason `reviewer unavailable`.
        - **exit 3** — the host ran and failed; its last output is on stderr. Read it and apply
          the usage-limit / transient-retry rules below unchanged.
        - **exit 4** — `review-timeout`, or `review-interrupted` (the call was killed); treat
          as transient: retry once, then take the same-host `code-review` fallback below with
          reason `timeout`.
      **Usage-limit fallback — continue uninterrupted, never stall.** If the opposite host
      reports its 5-hour OR weekly usage limit is exhausted (its stderr/stdout names a
      usage/rate/quota limit, or its status shows the window spent — distinct from a transient
      timeout, which you retry ONCE first), do NOT halt and do NOT park the phase until the
      window resets: a spent WEEKLY quota would freeze the whole run for days, breaking the
      "walk away and it keeps making progress" contract. Fall back to your OWN host's
      `code-review` for the independent pre-merge review. The same fallback covers an exit-4
      timeout that persists after its one retry and an exit-2 refusal you cannot repair; name
      the actual **reason** — `usage limit (5-hour)`, `usage limit (weekly)`, `timeout`, or
      `reviewer unavailable` — wherever the fallback is labeled or reported. The gate is OWNER-CONFIGURED and you
      must NOT change its env, so honor two constraints as they are set:
        - **Marker (`CONDUCTOR_REVIEW_MARKER`):** post `code-review`'s findings as the PR comment
          with that exact marker at the START of the body, labeled honestly — e.g. **"<marker> —
          UNAVAILABLE (<reason>); same-host code-review fallback"** — so `conductor merge-gate`
          still counts it AND the degradation stays visible. **Read the configured marker; never
          assume the default**, which itself depends on the run's host.
        - **Provenance (`CONDUCTOR_REVIEW_AUTHOR`):** if it is pinned to a non-worker account, a
          worker-posted fallback can NEVER be counted — do NOT post unusable reviews in a loop;
          escalate needs-human instead (that config is incompatible with conductor's
          local-posting review flow anyway). Check this BEFORE falling back.
      Keep posting eligible final-state fallback reviews until `conductor merge-gate <pr>` passes —
      it needs `CONDUCTOR_MIN_REVIEWS` marker comments with the newest postdating the newest commit;
      do NOT assume that count is 2. Then **let the owner know** (the §9 *patch-later* branch, not a
      halt):
      `escalate.file_followup(repo, "debt", "Same-host fallback review: phase #<n>", body, link_issue=<phase#>)`
      with `body` naming the phase, the PR, the reason (which limit tripped — 5-hour vs weekly — or timeout, or reviewer unavailable), and that this
      phase traded the opposite host's independence for its own — flag it for optional
      independent re-review.
      The open `debt` issue rides the handoff's `Open:` line to the final owner PR, where YOU decide;
      it SURFACES the degradation, it does not silently repair it. Keep working.
   6. `receiving-code-review` — apply fixes, commit, then **re-run `conductor review` for the
      FINAL state** (posted as another marker comment; if it is still unavailable for any step-5 reason the step-5
      fallback applies again — `code-review` the final state under the same configured marker);
      repeat until the last review postdates the last commit and raises nothing blocking.
      merge-gate enforces both: `CONDUCTOR_MIN_REVIEWS` marker comments and review-of-final-state —
      the fallback satisfies them by running the SAME independent review rounds on the final diff,
      on your own host's `code-review` instead of the opposite host's.
      Review fixes follow the six CODING RULES from item 1, whether you make them yourself or
      dispatch them (a fix subagent gets the six lines in its prompt, word for word).
   7. **merge INTO THE RUN BRANCH with `conductor merge <pr>`** (§6.2) — the ONE merge command:
      it runs `merge-gate` and performs `gh pr merge --merge` (no squash) only if the gate is ok,
      and refuses `base=default` so the final owner PR can never be auto-merged. **Never run raw
      `gh pr merge`** (that bypasses the gate — the whole point). Gate blocks → `conductor merge`
      exits non-zero and prints the blockers; resolve (e.g. rebase the PHASE branch on
      `merge-state:BEHIND`) or escalate; **never force-merge**. Then `git checkout <run-branch> &&
      git pull`.
   8. `/document-release`.
   Capture `baseline_revision..final_revision` (equal = did nothing). Respect the per-fire budget
   (checkpoint+handoff if exceeded).
7. **ESCALATION (§9):** patch-later → `escalate.file_followup(debt|feature)`+link; continue.
   build-now → bounded deepen-in-place: `/superpowers:writing-plans` scoped → generate sub-plan;
   `escalate.block_on_subplan(phase)`; on completion `escalate.write_adr` — **then CITE that ADR
   in the `**ADRs:**` line of every plan phase it constrains, in the same commit.** Writing the
   ADR is only half the job: an uncited ADR reaches no future worker, which is the exact failure
   step 6 exists to prevent. build-now AND needs
   human judgment → **halt** with handoff+issue (only branch that pages the user). Process failure
   → exit; next fire reconciles (§10).
8. **RECORD — MECHANICAL, one command.** Phase complete = `conductor ledger phase-done
   <phase-issue#> --plan <plan.md>`: it verifies the phase's gate assertions are GREEN
   (fail-closed), then labels `status:done`, closes task sub-issues, strips the lease, closes the
   issue, and ticks the plan's checkboxes. NEVER do these by hand — hand bookkeeping decays
   (dogfood: 0/27 checkboxes, labels never maintained). Phase incomplete this fire: renew the
   lease and commit progress.
9. **WRITE HANDOFF (§4)** (`conductor.handoff.write`) to `.conductor/` (gitignored — local resume
   scratch only); then commit + **push** the code changes and ledger state. **Release ownership
   with `conductor run disown`** — last, after the push, because until the push lands you are
   still the thing the next fire must not race. Then EXIT.
