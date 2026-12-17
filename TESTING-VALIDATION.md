# Historical record: testing r2

For the current release, see [Release checks](VALIDATION.md).

Checked 2026-12-14 for the immutable prerelease
[`testing-2026-12-14-r2`](https://github.com/hostsys/create-server-pack/releases/tag/testing-2026-12-14-r2).

The earlier `testing-2026-12-14-r2-metadata1` revision corrected the
client/server classification of Show Me What You Got, Create: Oxidized, and
TabTPS. Their installed client entrypoints must not be omitted by a Prism
server-only download hint. All runtime versions, hashes, and immutable r2
asset URLs are unchanged. The corrected split is 140 client/common plus seven
server-only files. Clean installation, migration, adoption, and rollback were
rerun against this exact public metadata revision.

Revisions `metadata2` and `metadata3` also recognize the official Better
Advancements Fabric 1.20.1 0.4.2.25 and Colorwheel Fabric 1.20.1 1.3.0 JARs for
automatic backup and replacement. Official download hashes and Fabric identities
were verified. Real-JAR fixtures using the unchanged released updater passed
migration, repeat launch, and rollback; all eleven personal-file sentinels were
unchanged. All mod pins remain unchanged.

Revision `metadata4` approves official older/alternate Entity Culling, Fabric API,
JamLib, and Lithium builds. Official hashes and Fabric identities were verified.
A complete 136-JAR prior-install fixture passed automatic migration to all 140
client/common pins with live artifact downloads, backups, unchanged extra mods,
no-op repeat launch, exact rollback, and eleven unchanged personal files. No runtime
pin, updater binary, or immutable release asset changed.

Revision `metadata5` recognizes exported baseline builds of Create, Distant
Horizons, Colorwheel, Colorwheel Patcher, and Sticky Glue. Both a complete 126-JAR
baseline and the 136-JAR later-install fixture passed migration to 140 client/common
pins, backups, no-op launch, exact rollback, and 13 unchanged personal/cache files.
All runtime pins remain unchanged. Existing instances must select Fabric Loader
0.18.5 in Prism once; the updater does not change launcher components.

Revision `metadata6` (2026-12-15) recognizes 44 verified older Sticky Glue runtime
builds from the owned release archive, including 1.9.1. The shipped updater passed
the 1.9.1 migration, backup, repeat launch, rollback, and eleven unchanged personal
file checks. A modified same-name/version JAR remained blocked and preserved.
All runtime pins, updater binaries, and previous approvals remain unchanged.

## Passed

- All 18 public release assets downloaded without GitHub authentication and matched
  their local SHA-256 checksums, including both updater ZIPs and all four runtime JARs.
- The real public Pages manifest and all 149 packwiz metadata files passed the
  released Java updater's strict schema, content, and hash checks.
- A clean disposable Prism-style instance installed all 140 client/common mods
  from the corrected public channel. All server-only source downloads were also
  fetched and hash-verified, completing download coverage of all 147 exact pins.
- A client installed from the original metadata automatically received the three
  previously omitted common mods. Their versions and hashes did not change.
- Offline publisher regression checks cover all 147 installed metadata entries
  and prevent a Prism server-only hint suppressing a common mod's client entrypoint.
- A second public-channel launch took the already-current/no-op path.
- The public existing-instance bundle successfully adopted a disposable existing
  Prism instance, preserving its other settings and component file and backing up
  its previous instance configuration.
- An existing-instance public update replaced the known old 0.15.0 gun and 1.17.0
  Sticky Glue filenames with the current pair, without duplicate internal mod IDs.
  All other seeded JAR hashes, including server-only/unmanaged-on-client files,
  stayed unchanged.
- Rollback restored the exact old pair and names. All 147 seeded mod hashes were
  verified after both update and rollback.
- Eleven seeded personal files stayed byte-for-byte unchanged through fresh
  installation, adoption, update, and rollback: options/keybinds, Zoomify and
  personal configuration, current and legacy Xaero maps/waypoints, a save,
  server list, schematic, and screenshot.
- The publication path/credential audit admitted only approved metadata and
  source/release material. No real maps, settings, worlds, logs, private server
  address, login credentials, or greetings were published.
- The stable manifest returns HTTP 404; no stable channel was created or promoted.

These public-channel checks ran on Linux with the released Java 17-compatible
updater and its pinned packwiz toolchain. They supplement the release's gameplay,
client-linkage, interruption/recovery, conflict-detection, and privacy fixture tests.
They are not a claim of native Windows or Steam Deck launcher acceptance.

## Still required before stable/server rollout

1. On one Windows PC and one Steam Deck, adopt a backed-up existing Prism test
   instance using the four files and Pre-launch command in the instructions.
   Confirm launch, a second no-op launch, conflict reporting, and rollback.
2. Verify real existing maps, waypoints, keybinds, and personal settings remain
   unchanged. Keep the same server address/world identifiers.
3. Test the paired gameplay builds with real players, including shader hood
   rendering, styled boards, combat, event boundaries/supplies/returns, dailies,
   and Automaton progression. Profile actual multiplayer events/boards.
4. After operator acceptance, coordinate the exact server/client pair and publish
   stable metadata. Keep the tested prerelease and rollback artifacts available.

Publication did not activate an updater on the operator's real instance, modify
the live server, change any pinned third-party version, or replace the reviewed
sounds or compatibility patches. The retained runtime JARs are unchanged.
