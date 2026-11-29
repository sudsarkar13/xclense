# macOS memory pressure — real-world case and detection targets

Status: **Reference / operational lesson**, feeding the heuristics in
[system-health-module.md](system-health-module.md) (§4 `pressurePenalty` /
`loadPenalty`). Not an implementation itself — a documented real case to
calibrate against and a spec for what Xclense should eventually catch
automatically instead of a human diagnosing it by hand.

---

## 1. The observed case

Logged 2026-07-22 on a dev Mac with genuinely tight headroom:

- **~10.6 GB of 12 GB swap in use** (`sysctl vm.swapusage`)
- **Load average ~4.5** (`uptime`)
- Trigger: VS Code + Chrome already open, then a heavy headless-browser run
  started on top (a render check opening 258 pages, each loading a 2.4 MB
  bundle)
- Result: page loads that normally take ~1s stretched to **minutes**

## 2. Why it's dangerous to diagnose by hand

The slowdown is indistinguishable from an application bug: the driving
process (the automation script/node process) sits at **0% CPU** the whole
time — it's just waiting on a swapped-out browser. Nothing in that process's
own metrics says "memory pressure." A human watching only that process will
misdiagnose it as a hang or a stuck script and go chase the wrong thing.

**The tell:** a real bug is reproducible and correlated with specific
content/input. Memory-pressure slowness is scattered, non-correlated, and
uniform across whatever's running — that's the signal it's environmental,
not logical.

## 3. What actually fixed it (manual playbook, pre-Xclense)

1. Check `sysctl vm.swapusage` and `uptime` before starting anything
   memory-heavy.
2. If swap is near-full, quit the biggest offender first — on this machine
   that was VS Code. Quitting it alone dropped load average **4.5 → 1.7**.
3. Prefer running browser/automation processes **sequentially, not in
   parallel**, when memory is already tight.

## 4. What Xclense should do instead of a human running this checklist

This is the target for the System Health module's remediation path
(`remediate_top_issue`, §6.3 of [system-health-module.md](system-health-module.md)):

- **Detect:** surface `vm.swapusage` and load-average-per-core as first-class
  `SystemHealth` signals (already planned — `memoryPressurePercent`,
  `loadAverage1m/5m/15m`). Categorize as `memory_pressure` per the table in
  §6.2 of that doc.
- **Attribute:** identify the top memory/swap-contributing processes (not
  just "system is under pressure" but "VS Code is holding N GB") so the fix
  suggestion names an app, not a vague warning.
- **Recommend, don't guess:** when swap usage is high and a memory-heavy
  operation is about to run (or is already degrading), surface a concrete,
  named suggestion — "Quit VS Code to free ~X GB" — mirroring step 2 above.
  This is a `ConfirmationRequired` remediation, not an `ActionPerformed` one:
  quitting an app the user has open needs explicit confirmation, never a
  silent kill.
- **Sequencing hint:** if Xclense ever runs or coordinates multi-process
  scans/automation itself, apply the same rule internally — don't fan out
  parallel heavy work when swap is already near-full; fall back to
  sequential.

## 5. Diagnostic commands (for reference / parity with the manual check)

```sh
sysctl vm.swapusage
uptime
```

Both are cheap, safe, non-invasive, and match exactly what a human runs
first — Xclense's backend should read the same underlying values rather than
inventing a new metric that won't match what a user sees if they check
manually.

---

**Why this doc exists:** this specific case cost real diagnosis time because
the slowdown looked like a bug in unrelated tooling. Recording the exact
numbers (10.6/12 GB swap, load 4.5→1.7) gives the health-score model in
[system-health-module.md](system-health-module.md) a real calibration point
instead of guessed thresholds.

**Related:** [system-health-module.md](system-health-module.md),
[macos-permissions.md](macos-permissions.md) (the other place per-process
system inspection hits macOS permission walls).
