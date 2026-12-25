# lc-facts-reconcile — deployment

> **State since 24 Dec 2026.** The scheduled job is cancelled and stays off; this agent is run by hand when a task needs it. Everything below records how the scheduled deployment worked and is kept as history. Do not reinstall the schedule.

**Status (2026-05-31).** Iterate-2 shipped (cross-surface matcher). Deployed to **Mac launchd** 2026-05-31, replacing an earlier broken plist (see below).

Launchd test-fire on 2026-05-31: 71 series scanned, 1784 products, **75 R0-live disagreements** surfaced (catalogue-wide `series.metaobject.location` drift between live Shopify metaobjects and the R2 research files), report written, ~$0 (no LLM loop). The `op run` Shopify auth path worked headlessly under launchd.

---

## Execution context

Read-only diff engine. **No agent loop, no Anthropic key.** It needs `SHOPIFY_CLIENT_ID` / `SHOPIFY_CLIENT_SECRET` (to mint a Shopify Admin token via OAuth `client_credentials`), and `LINEAR_API_KEY` only for `--linear-comment`. All three are 1Password `op://` references resolved at runtime by `op run --env-file`.

The binding dependency is therefore the **1Password CLI (`op`)** plus the service-account token. `op` exists on the Mac, not in the Cowork sandbox. See `~/Claude/cowork/agents/notes/2026-05-31_sdk-plumbing-pattern.md` ("Execution contexts") for the three-environment model.

---

## Canonical deployment — Mac launchd

### Wrapper script

`~/.claude/scripts/lc-facts-reconcile-scheduled.sh` (chmod 755). launchd does not source `~/.zprofile`, so the wrapper:

- sets `PATH` (Python 3.13 framework bin + homebrew + system) and `HOME`
- loads a READ-ONLY 1Password service-account token with `cat` (so `op run` auths without Touch ID), and refuses to run without it; there is no read-write fallback
- `cd`s to the repo and runs `op run --env-file=<per-job env template> -- lc-facts-reconcile`. The template sits beside the wrapper, outside this public repo, and holds only 1Password references for `SHOPIFY_STORE`, `SHOPIFY_CLIENT_ID` and `SHOPIFY_CLIENT_SECRET`
- **(LOS7-1520, 2026-07-18)** after the run, auto-commits the dated report: `git -C ~/Claude/cowork/brand-voice add -- facts-library/_reconciliation/<year>` then commits, scoped ONLY to that directory (never `git add -A`), so brand-voice stops re-accumulating uncommitted reconciliation dailies (the load-bearing category behind LOS7-1208 and LOS7-1519). Commit-only, no push — the next interactive session pushes it along with whatever else it's working on; that's fine, the Done-when bar is a clean working tree, not a pushed one. If the report is unchanged from the previous run (no-op re-fire), `git status --porcelain` is empty and the commit step is skipped.

Note: the wrapper no longer `exec`s into the CLI (it needs to run the commit step afterward), so it now captures and re-exits with the CLI's original status code explicitly.

### plist

`~/Library/LaunchAgents/com.lostcollective.facts-reconcile.plist`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>Label</key>
    <string>com.lostcollective.facts-reconcile</string>
    <key>ProgramArguments</key>
    <array>
        <string>/bin/bash</string>
        <string>/Users/brettpatman/.claude/scripts/lc-facts-reconcile-scheduled.sh</string>
    </array>
    <key>StartCalendarInterval</key>
    <dict>
        <key>Hour</key><integer>6</integer>
        <key>Minute</key><integer>43</integer>
    </dict>
    <key>StandardOutPath</key>
    <string>/Users/brettpatman/Claude/cowork/agents/logs/lc-facts-reconcile.out</string>
    <key>StandardErrorPath</key>
    <string>/Users/brettpatman/Claude/cowork/agents/logs/lc-facts-reconcile.err</string>
    <key>EnvironmentVariables</key>
    <dict>
        <key>PATH</key>
        <string>/Library/Frameworks/Python.framework/Versions/3.13/bin:/opt/homebrew/bin:/opt/homebrew/sbin:/usr/local/bin:/usr/bin:/bin:/usr/sbin:/sbin</string>
        <key>HOME</key>
        <string>/Users/brettpatman</string>
    </dict>
    <key>RunAtLoad</key>
    <false/>
    <key>WorkingDirectory</key>
    <string>/Users/brettpatman/Claude/code-projects/agents/lc-facts-reconcile</string>
</dict>
</plist>
```

Schedule: **daily 06:43 local**, offset 30 minutes after Agent 4's 06:13 (Wave 2 synthesis recommendation). `RunAtLoad=false`.

### Install

```bash
launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.lostcollective.facts-reconcile.plist
launchctl enable gui/$(id -u)/com.lostcollective.facts-reconcile
```

(Reinstall after a plist edit: `launchctl bootout gui/$(id -u)/com.lostcollective.facts-reconcile` first.)

### Test-fire now

```bash
launchctl kickstart -k gui/$(id -u)/com.lostcollective.facts-reconcile
```

Expected: ~3 min wall time, ~$0. A fresh `_reconciliation/<year>/reconciliation-report-<date>.md` is written.

### Exit codes (read before treating a non-zero exit as a failure)

| exit | meaning |
|---|---|
| 0 | ran successfully, no R0-live findings |
| 1 | ran successfully, R0-live findings exist (CI-style signal) |
| 2 | argparse usage error |
| 3 | **the run FAILED — its numbers are meaningless** (LOS7-1585) |

The catalogue routinely carries R0-live drift, so a **daily exit code of 1 in `launchctl list` is EXPECTED** and means the report was written with findings — not a crash. There is no `KeepAlive` on this job, so a non-zero exit never triggers a respawn.

**Exit 3 is the one that matters.** It fires when the live plane failed on more than 20% of handles, or when the run logged errors and scanned 0 products. Before this existed the reconciler failed OPEN: on 2026-07-08 all 125 Shopify reads died on a latin-1 header encode, so it scanned 0 products, produced 0 disagreements, wrote a report that read as clean, and **exited 0**. Because `diff.py` gates the R0-live branch on `sho_val is not None`, a wholesale live-plane failure makes R0-live unreachable by construction — so the only day the exit status looked clean was the day the reconciler was entirely broken. It went unnoticed for 12 days.

**Never treat a report from an exit-3 run as a measurement.** A run that read no live data is not a finding of "no disagreements". The reliability sweep (`~/Claude/scheduled/facts-library-reliability-sweep/`) independently rejects any report with 0 products scanned or non-zero scan errors, so such a run is excluded from the R0-live trend rather than scored as zero.

---

## Manual CLI — pre-flight for any tov-batch / journal sprint

Before a sprint rewrites a series, run the reconciler scoped to that handle to surface drift **before** you rewrite it in:

```bash
op run --env-file=<env template: SHOPIFY_STORE, SHOPIFY_CLIENT_ID, SHOPIFY_CLIENT_SECRET> -- \
  lc-facts-reconcile --only <handle1,handle2,...>
```

Other flags: `--since=YYYY-MM-DD`, `--severity=R0-live`, `--delta=YYYY-MM-DD` (diff against a prior report), `--planes=library,shopify`, `--linear-comment --linear-issue=LOS7-XXX` (post the R0-live summary to a Linear issue). From an interactive terminal `op` and the SA token are already in the environment, so the wrapper is not needed for ad-hoc runs.

---

## Why not Cowork scheduled-tasks?

The Cowork (claude.ai) scheduled-tasks runner executes in a Linux sandbox **without the 1Password CLI**. This agent mints its Shopify Admin token from `SHOPIFY_CLIENT_ID` / `SHOPIFY_CLIENT_SECRET`, which are `op://` references resolved by `op run`. With no `op` in the sandbox, the Shopify plane cannot authenticate and the reconciliation produces no live findings (the pre-iterate-2 Wave 1 Session D "artificially-empty" failure mode). Same execution-context mismatch as Agent 4 — the missing dependency is `op` rather than the keychain + SDK.

**A prior Mac launchd plist for this agent existed but was broken** and is now replaced: it invoked `lc-facts-reconcile --linear-comment` **without** the required `--linear-issue` (argparse error, exit 2), and it did **not** source the service-account token (so `op run` would hit a headless biometric wall). It was scheduled Monday 09:01. Replaced 2026-05-31 with the wrapper-based daily 06:43 deployment above (bare `lc-facts-reconcile`, report-only; add `--linear-comment --linear-issue=...` manually when a specific issue should receive the summary).

---

## Report path

`~/Claude/cowork/brand-voice/facts-library/_reconciliation/<year>/reconciliation-report-<YYYY-MM-DD>.md`

The report is overwritten on a same-day re-run (the filename is date-keyed).

---

## Troubleshooting

- **Logs:** `~/Claude/cowork/agents/logs/lc-facts-reconcile.out` and `.err`.
- **launchd state:** `launchctl print gui/$(id -u)/com.lostcollective.facts-reconcile` or `launchctl list | grep lostcollective`.
- **Re-fire manually:** `launchctl kickstart -k gui/$(id -u)/com.lostcollective.facts-reconcile`.
- **Empty report / Shopify reads fail?** Check the `.err` log for `op` auth errors or `Shopify GQL HTTP` failures. Verify the wrapper's service-account token file is readable and its env template exists. The `gql()` error guard (iterate-1) surfaces GraphQL drift loudly rather than silently.
- **`read_metaobjects` access denied (discovered 2026-06-23):** If all 75 series return `Access denied for metaobjectByHandle field`, the Shopify custom app the agent authenticates as is missing the `read_metaobjects` access scope. (Historical: in June that was the old `Lost Collective — Shopify` app, uninstalled 2026-07-07; the agent now mints its token by client credentials from App A "LC Dashboard Data", whose grant includes `read_metaobjects`.) Fix: Shopify Partner Dashboard → Apps → Lost Collective → Configuration → Admin API scopes → add `read_metaobjects` → Deploy. Brett-action required; cannot be done by CC. The agent ran successfully 2026-06-01/06-06 with this scope, so a scope change or credential rotation removed it. Tracked separately.
- **`lc-facts-reconcile` package missing (discovered 2026-06-23):** If `.err` shows `ModuleNotFoundError: No module named 'lc_facts_reconcile'`, the editable install has a stale path (e.g. from a deleted worktree). Fix: `cd ~/Claude/code-projects/agents/lc-facts-reconcile && /Library/Frameworks/Python.framework/Versions/3.13/bin/pip3 install -e .`
- **Plist gone from ~/Library/LaunchAgents/ (recurring risk, 2026-06-23):** Plists exist only in `~/Library/LaunchAgents/`, not git-tracked. The 2026-06-06 to 2026-06-23 gap (17 days silent) was caused by plist removal during a hygiene pass. Recreate from the plist XML above and bootstrap as documented in Install. Restoration sprint: `~/Claude/cowork/agents/verifications/2026-06-23_launchd-restore-agents-4-5.md`.

---

## Spec + repo

- Spec: `~/Claude/cowork/brand-voice/agents-spec-staging/05-facts-library-reconciler.md`
- README (usage, severity grades, tests): `README.md` at the repo root.
- Repo: `github.com/lostc0llective/lc-facts-reconcile` (private).
- KG node: `LCFactsReconcileAgent` (status: active).
