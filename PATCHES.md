# Fork patches

This fork is [realiti4/claude-swap](https://github.com/realiti4/claude-swap)
`main` with one commit for each patch on top. `git log upstream/main..main`
lists them. Each upstream update rebases the series onto the new upstream
`main`. The fork never merges upstream.

The patches are in series order. Patches that can go upstream come first, so
that each one can be sent from a branch cut from upstream `main`.

## 1. fix(keychain): keep the secret out of a timeout traceback

- **Why:** a payload too long for `security -i` goes on the command line. When
  that call timed out, the chained `TimeoutExpired` quoted the command, so a
  logged traceback held the hex-encoded credential. Found by the security
  review of this series on 2026-12-03.
- **Upstream:** not proposed yet.
- **Plan:** send it upstream. Drop it when upstream has the fix.

## 2. feat(settings): hardening options in settings.json

- **Why:** patches 3 and 4 must hold for every invocation: any shell, an
  agent, a LaunchAgent. This patch adds a `hardening` section
  (`keychainOnly`, `noActiveRefresh`) that `cswap config` lists and sets, with
  a `CLAUDE_SWAP_*` override for each. `settings.local.json` is read over
  `settings.json`, key by key. A file or value that cannot be read turns an
  option on, because each option is the stricter behavior.
- **Upstream:** fork only. The maintainer prefers to mirror Claude Code and
  avoid user options (#64, #66), and upstream reads a bad setting as its
  default. Failing closed contradicts that.
- **Plan:** shrinks or goes away as patches 3 and 4 go upstream.

## 3. feat(usage): hardening.noActiveRefresh leaves the active token to Claude Code

- **Why:** Claude Code's refresh tokens rotate, so each one works once. When
  cswap refreshes the active account's token during a usage pass, every
  running Claude Code session keeps the old refresh token. Their next refresh
  fails with `invalid_grant`, and they log out. A security review of upstream
  on 2026-09-18 found the risk. Upstream reports that match it: #433, #443.
  Upstream's refresh gate now leaves a grant that the live login holds (#597),
  but a usage pass still refreshes the active account.
- **Upstream:** not proposed. The maintainer built active refresh on purpose
  (#70, #167).
- **Plan:** propose the option as a setting that is off by default.

## 4. feat(credentials): hardening.keychainOnly keeps every credential write in the Keychain

- **Why:** on macOS, a switch, backup or refresh writes a credential to the
  Keychain or fails. No `~/.claude/.credentials.json`, no `.enc` backups, no
  unclaimed stash, no `primaryApiKey` fallback. A write that `security` reports
  as failed counts as done when a read-back returns the secret. An OAuth switch
  under a custom `CLAUDE_CONFIG_DIR` is refused, and so is `cswap run`, which
  seeds a plaintext `.credentials.json` in the session profile, and a swap or
  move between two slots with the same email, which stages plaintext copies.
  That refusal comes before the swap adopts or stages anything. A usage pass
  under a custom `CLAUDE_CONFIG_DIR` does not refresh the live token, because
  the successor cannot be written. A config backup drops `primaryApiKey`.
- **Upstream:** fork only. Upstream mirrors Claude Code's file fallback on
  purpose: #66 added the automatic fallback, and #21, #64, #280 and #326 were
  closed.
- **Plan:** the read-back check can go upstream as a robustness fix (related:
  #254, #441). The rest stays in the fork.

## 5. docs(fork): list the fork's patches

This file. It never goes upstream.

## Candidates

Changes a review found that are not patches yet. Each one can go upstream as
it stands.

- **Lock the account index on every write.** `cswap threshold`, `alias` and
  `disable` rewrite `sequence.json` without the switch lock. If one runs while
  an auto-switch writes the index, the index can point at the previous slot.
  No credential moves. Found by the security review of upstream `9ea59b2` on
  2026-10-19.
- **Run the menubar bundle's interpreter with `-P`.** `app_bundle.py` starts
  the bundled interpreter with `-c "import claude_swap"` and re-executes with
  `-m claude_swap`. Both put the current directory first on `sys.path`, so
  `cswap menubar` started in a directory that holds a `claude_swap` package
  runs that code. The `cswap` console script never had the current directory
  on `sys.path`. The LaunchAgent starts in `/`, so only an interactive start
  is exposed. Found by the security review of upstream `6877cf6` on
  2026-10-20.

Found by the security review of this patch series on 2026-12-03, and not fixed:

- **`cswap export` ignores `keychainOnly`.** It writes tokens to the file that
  you name.
- **`cswap login` can leave a plaintext file.** Claude Code runs in a scratch
  profile and can write `.credentials.json` if its Keychain write fails (not
  confirmed). cswap removes the profile, so the file stays only after a kill
  or a failed removal.
- **A switch during a refresh of the target slot can activate a spent token**
  (not confirmed).
- **`_live_login_holds` reads only the process's own store.** A login that is
  live under another custom `CLAUDE_CONFIG_DIR` is not protected.
- **A `CLAUDE_SWAP_*` variable with a false word turns an option off** while
  `cswap config` shows the file value. A dangling settings link reads as a
  missing file, and a misspelled key is off.
- **A refreshed token that cannot be saved is lost**, because `keychainOnly`
  has no stash. A Keychain failure, a lock timeout or a concurrent change can
  cause it. The slot needs a new login.
- **`_retain_previous_backup` asks `_use_keychain()` twice.** A change between
  the calls can write `.enc.prev` (not confirmed).
- **Turning `keychainOnly` on removes no older plaintext files.**
- **A copy of an unreadable `~/.claude.json` is not filtered.** It keeps a
  `primaryApiKey` that the file holds.
- **A switch can restore an old `primaryApiKey`.** If `~/.claude.json` is
  missing or unreadable, the switch writes the target's whole config backup.
  A backup from before the filter can hold the key.
- **`cswap switch --force` discards the replaced login without a copy**,
  because the stash always fails under `keychainOnly`.
- **A long credential goes on the `security` command line** (upstream), where
  `ps` can show it while the call runs.
- **API-key activation under a custom `CLAUDE_CONFIG_DIR` writes the default
  profile's Keychain item** (upstream, not confirmed).
- **A Keychain-only backup write does not drop the backup read cache**, so a
  list can show old data for up to a minute.

## Adding a patch

1. Write it as an upstream change: the smallest change, upstream's
   conventions, a test that fails without it, and no dependency on a
   fork-only patch where that is possible.
2. Make it one commit. The test suite must pass at every commit of the series.
3. Put it in the series: after the patches that can go upstream if it can
   too, otherwise after the fork-only patches and before this file.
4. Add a section here: why it exists, its upstream status, and the plan.
5. If upstream can want it, open an issue, then a PR from a branch cut from
   upstream `main` with the same commit. When upstream merges the PR, the
   next rebase drops the commit from the series.
