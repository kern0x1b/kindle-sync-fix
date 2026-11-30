# kindle-sync-fix

A MobileSubstrate tweak, armv7 iOS 6.0+, that fixes the Kindle app's "Sync to Furthest Page" by dropping an empty
`Expect:` header. Read `README.md` and `CHANGELOG.md` before changing behaviour or packaging metadata.

## Build and check

- `REVENANT_PATH` names a revenant checkout (needed in a worktree) at the commit `xmake-requires.lock` pins. Build and package:
  `"$REVENANT_PATH/xmakew" build -P . -y`, then `"$REVENANT_PATH/xmakew" deb -P . -y`. The `.deb` lands in `build/`.
- The build checks every import against an iOS 6 `dyld_shared_cache_armv7` under the revenant checkout's
  `.cache/dyld/`; a missing cache shows up as an import-check failure.
- There are no tests. Install on a device: `"$REVENANT_PATH/xmakew" device -P . install`, after claiming it
  (revenant's `.agents/skills/device-session/SKILL.md`). It reads a `device.env` in this directory.

## Where things go

- `src/kindlesyncfix.m`: the whole tweak. `assets/`: the icon.
- `packaging/control`: every control field except the version; `packaging/kindlesyncfix.plist`: the Substrate filter,
  `com.amazon.Lassen` only.
- The version is only in `set_version()` in `xmake.lua`; `CHANGELOG.md` (Keep a Changelog) follows it.
- A renamed package lists the old identifier in `Replaces`, `Conflicts` and `Provides`.
- Publishing is from the `cydia` repository (its `publish-tweak` skill). Add no CI publish path unless asked.

## Conventions

- Tracked files and identifiers name the author only as `kern0x1b`, never a real name.
- A commit subject is a plain imperative line, no type prefix; the body says why.

## Rules

- The tweak is built on revenant. What it needs from revenant is an issue in revenant; a new revenant comes in by
  moving this repository's pin in `xmake-requires.lock`.
- The app is never patched on disk; the tweak hooks it at run time. The cause is fixed where it is: no stubs,
  hard-coded answers or special cases for one test, no silenced error or loosened check.
- Before writing a tool, look for an open-source implementation (MIT, BSD, Apache-2.0, zlib or public domain, licence
  kept with it); GPL, LGPL and leaked code is read, never copied. Every upstream is pinned to an exact version.
- No rebase, amend, reset, stash or force push. Commit messages are in English. The repository is public: nothing
  personal or secret is committed (phone numbers, device identifiers, Wi-Fi names, account data, keys).
- Stop only processes you started, by pid. Volumes, partitions, quotas and system settings (`diskutil`, `mdutil`,
  `tmutil` and the like) change only after the owner's explicit yes; nothing temporary is left at the system level.
- Scratch and builds of a task live in its worktree and go with it; never delete a cache a build will use again.
- Tracked files hold no path of this machine and no link to a file outside the repository; an upstream is named by
  its version or commit. Describing where a tool keeps its cache (`~/.revenant`, `~/.xmake`) is fine.
- Never print the Wi-Fi password or the login number; never touch the owner's personal data, photos, files or accounts.
  Remove a test app or probe and its data, and any screenshot, when its check is done; the owner's apps stay installed.
