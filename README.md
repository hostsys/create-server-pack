# Create Server Pack

Minecraft **1.20.1** · Fabric **0.18.5** · Java **17+**

[Downloads](https://github.com/hostsys/create-server-pack/releases/tag/pack-2026-12-21-client-performance) · [Setup page](https://hostsys.github.io/create-server-pack/)

## Existing players

Keep your Prism instance.
Already using the updater? Close Minecraft and launch normally. Your existing
updater URL continues to work; no files or settings need changing.

1. Close Minecraft. In Prism → Edit Instance → Version, select **Fabric Loader** → **Change version** → **0.18.5**. Keep Minecraft at 1.20.1.
2. Download [the updater ZIP](https://github.com/hostsys/create-server-pack/releases/download/pack-2026-12-21-client-performance/existing-instance-updater.zip).
3. Copy `pack-guard.jar`, `packwiz-installer-bootstrap.jar`, `packwiz-installer.jar`, and `toolchain.json` into your instance's Minecraft folder.
4. In Prism → Edit Instance → Settings → Custom Commands, enable the override and paste the command from `PRELAUNCH.txt` into **Pre-launch**.

Launch normally. Updates run automatically before Minecraft starts. If you already
have a pre-launch command or see a version conflict, ask the server admin.
The loader change is one-time; the updater manages mod JARs, not Prism components.

Maps, waypoints, keybinds, settings, and saves are preserved.

## New players

Import [the Prism pack ZIP](https://github.com/hostsys/create-server-pack/releases/download/pack-2026-12-21-client-performance/create-server-pack-prism.zip), then get the server address from the admin.

## Rollback

Close Minecraft and disable the pre-launch command. From the Minecraft folder:

```text
java -jar pack-guard.jar . --rollback
```

Mod backups are in `.pack-update/backups/`. World saves require separate backups.
