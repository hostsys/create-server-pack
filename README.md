# Create Server Pack

Minecraft 1.20.1 / Fabric Loader 0.18.5. **Testing only; stable is not published.**

[Testing release and downloads](https://github.com/hostsys/create-server-pack/releases/tag/testing-2026-12-14-r2)
include Create: Gunsmithing 0.16.0, Sticky Glue 1.18.0, the unchanged patched
Minehop and Capsule Movement builds, sources, and checksums. No unrelated
dependency versions were updated. Native Windows/Steam Deck and multiplayer
acceptance are still needed before stable promotion.

[Public download/update/rollback validation](TESTING-VALIDATION.md) passed on
Linux with unchanged seeded maps, waypoints, keybinds, and personal settings.

## Existing Prism players

Keep your existing instance. Download `existing-instance-updater.zip` from the
testing release. Close Minecraft, open the instance's Minecraft folder in Prism,
and extract these four files directly into it:

- `pack-guard.jar`
- `packwiz-installer-bootstrap.jar`
- `packwiz-installer.jar`
- `toolchain.json`

In Prism, Edit Instance → Settings → Custom Commands, enable the instance override
and set Pre-launch to this exact command:

```text
"$INST_JAVA" -jar "$INST_MC_DIR/pack-guard.jar" "$INST_MC_DIR" https://hostsys.github.io/create-server-pack/channels/testing/manifest.json client
```

Do not overwrite an existing pre-launch command; ask the operator to combine it.
Use the instance's existing Java 17+ installation. Do not change your server
address or world identifiers. Launch the test instance and let the updater finish.
It stops on unknown conflicting mod versions instead of deleting them.

For a new player, import `create-server-pack-testing-prism.zip` in Prism instead.
The import does not include the private server address or personal configuration.
It is not a replacement folder for an existing player's instance.

## Safety and rollback

Only explicitly approved mod JARs are managed. Maps, waypoints, `options.txt`,
keybinds, personal configuration, saves, screenshots, schematics, server lists,
and resource/shader selections are never update targets. Do not copy an entire
Minecraft folder over an existing instance. Keep normal save backups separately.

Managed JAR backups are under `.pack-update/backups/`. To undo an update, first
disable the pre-launch command, close Minecraft, and run from its Minecraft folder:

```text
java -jar pack-guard.jar . --rollback
```

Prism's selected Java can also run this command if `java` is not on PATH. Rollback
refuses to overwrite manually changed files and does not reverse world-save changes.

## Publication policy

Custom gameplay releases retain their internal item/mod identities. External mods
are pinned to exact official downloads and hashes. Release assets are uploaded
before the corresponding active manifest is changed.

Do not put instance data, credentials, private configuration, logs, or server
greetings in this repository. Stable activation and server deployment are separate
operator-approved steps. Do not use the absent stable channel yet.
