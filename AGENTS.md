# kindle-sync-fix

A MobileSubstrate tweak, armv7 iOS 6.0+, that fixes the Kindle app's "Sync to Furthest Page" by dropping an empty
`Expect:` header. Read `README.md` and `CHANGELOG.md` before changing behaviour or packaging metadata.

## Build and check

- `REVENANT_PATH` names a revenant checkout (needed in a worktree). Build and package:
  `"$REVENANT_PATH/xmakew" build -P . -y`, then `"$REVENANT_PATH/xmakew" deb -P . -y`. The `.deb` lands in `build/`.
- `REVENANT_PREBUILT=kern0x1b/revenant` with `REVENANT_PREBUILT_ONLY=llvm,swift,ld64,swift-runtime,libcxx` takes the
  toolchain from released prebuilts instead of compiling it.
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
