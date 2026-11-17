# Usage and balances

Usage requests read saved credentials without taking the account lock, so an SSH tunnel or a running `new` command does not block balance queries. Cache updates are best-effort: when the lock is busy, fresh values are displayed without saving them. `list`, `usage`, and `current` also skip automatic credential discovery/import with a warning while busy; run `sync` when the lock is free to import untracked accounts. Network and keyring timeouts still apply.

**Total** sums the balances and consumption rates eligible for aggregation; incomplete coverage is labeled **Known total** instead of treating unknown balances as zero. A live refresh includes only accounts that succeeded and have a saved credential. Old values for failed accounts are marked `stale` / `no credential` and excluded, while `--cached` explicitly aggregates local caches. JSON exposes the same policy through `usage_mode` and per-account `usage_in_total`. **ETA** is the linear estimate `balance ÷ current CU/hr`; a positive balance with a zero rate shows `∞`. The estimate changes with assignments and usage and is not a guaranteed depletion time.

Without an alias, `colab-account add` names the profile after the part of the email before `@` (adding `-2`, `-3` on conflicts). The sign-in link is copied to the clipboard (`pbcopy` on macOS, `wl-copy`/`xclip` on Linux, `clip` on Windows); if copying fails the link is still shown.

Only the Colab CLI's default OAuth2 credentials are managed, not ADC or gcloud logins. Credentials live in the OS keyring. Switching accounts does not stop, create, or migrate existing Colab VMs.
