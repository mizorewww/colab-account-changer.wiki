# Resource pool

`list` waits at most 5 seconds (or a shorter `--lock-timeout`) for server inspection, since inspection may switch accounts. While busy, it still displays account balances and local pool registrations, marks server inspection as incomplete (also in `--json`), and exits 1 rather than presenting unqueried servers as empty. JSON includes `server_inspection.skipped_reason` even when no accounts are registered. `--cached` has the same inspection behavior but uses cached balances.

`stop-all` processes accounts independently, so one failure does not block other instances. It makes at most three passes to handle failures or newly discovered instances. Success is reported only after the server has no instances, every account can be inspected, and local pool registrations are empty; otherwise remaining endpoints/accounts are listed and the command exits nonzero. Background launchers can still create new instances; this command does not kill local processes.

The `list` instance table shows `pooled` (matched to a local registration), `orphan` (present on the server but unregistered), and `vanished` (a local registration no longer present on the server). Names and registration times are local; endpoints and online hardware come from server queries. The table title reports account coverage, and the command exits nonzero if any account cannot be inspected so a failed query is not mistaken for zero instances. JSON output exposes the same coverage and errors under `server_inspection`. Colab CLI can print "no sessions" and exit 0 after a failed login, so an empty listing is trusted only when the account's usage endpoint (ccu-info) also reports zero assignments. A failed usage request, a nonzero assignment count, or unparseable output counts as a failed inspection: `reconcile` lists it under `errors`, `stop-all` does not report success, and automatic cleanup keeps the registration.

The pool runs a **single-account policy**: `new` creates sessions only on the primary account. It switches to the account with the highest balance only when the primary's balance is **confirmed** below the threshold (5 CU by default); unknown usage or a failed refresh keeps the current primary. A primary change prints one line and is recorded under `events` in the registry. `--account` may only name the primary (it becomes the primary if none is set); another account is refused unless you pass `--allow-other-account`, which prints a warning and leaves the primary unchanged.

When the primary is full (Colab refuses the allocation for concurrency, quota, or capacity) or a limit below is reached, `new` fails with **exit code 69** and says how many sessions the account already has. Stop a session or retry later; **do not switch accounts**. An accelerator the account is not entitled to is reported as an ordinary error (exit code 1) suggesting another accelerator.

Disable an account you no longer want used: automatic selection never picks it and it cannot become the primary (disabling the current primary clears it, and the next `new` picks another by the rules above and says so). `new --account` (even with `--allow-other-account`), `adopt`, and `import` refuse it. `stop`, `reap`, `reconcile`, `list`, `stop-all`, and per-session commands for its registered sessions still cover it, so you can retrieve results and stop its VMs; `list` marks it `disabled` with the reason, and `list`/`reconcile` point out sessions still on disabled accounts. Disabling never deletes the credential.

```bash
colab-pool disable old-account --reason "quota exhausted"
colab-pool enable old-account
```

Set the primary account and threshold manually with:

```bash
colab-pool primary work --threshold 3
```

`new` enforces limits so a "retry on failure" loop cannot keep allocating VMs: by default at most 4 per account (what the primary can really open) and 8 across the pool (room for leftovers on other accounts while they drain). Registered sessions count; when the target account's server listing can be trusted, its unregistered VMs count too. Over the limit, creation is refused and the current sessions are listed. Show or change the limits with:

```bash
colab-pool limits
colab-pool limits --max-sessions 16 --max-per-account 6
```
