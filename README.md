# Firestone on Linux
Lutris installer and helper scripts for running Firestone Standalone on Linux.

## Install
1. **Get the installer.** Join the [Firestone Discord](https://discord.com/invite/mZQvUU4), get the beta tester role in #get-roles, and download the setup exe linked in the first message of #app-status. Rename it to `Firestone Standalone.exe` (drop the version).
2. **Install in Lutris.** Click **+** → *Install from a local install script*, pick `firestone_lutris.yaml`, and select the renamed exe when asked. In the Firestone installer:
   - choose **Anyone who uses this computer (all users)**
   - uncheck **Run Firestone Standalone** before clicking Finish
3. **Register the link handler.** At the end, say yes to registering Firestone as the `firestoneapp://` handler so login links open Firestone directly.
4. **Log in.** Start Firestone from Lutris, then go to https://www.firestoneapp.com/login (also available from the systray menu). If it doesn't redirect to Firestone, use the [auth link parser](#auth-link-parser).

The examples below assume the prefix is `~/Games/firestone`. To find yours, in Lutris right click Firestone → Configure → Game options → Wine prefix.

## Updating
Close Firestone and run:
```bash
~/Games/firestone/update-firestone.sh
```
It downloads the latest installer and keeps the previous install as a backup. In the installer choose all users and uncheck *Run Firestone Standalone*, as when first installing.

## Helper scripts
These are written into the prefix by the installer:

| Script | Purpose |
| --- | --- |
| `update-firestone.sh` | Update Firestone |
| `register-firestoneapp-handler.sh` | Register the `firestoneapp://` handler (rerun if you move the prefix) |
| `run-in-prefix.sh PROGRAM [ARGS...]` | Run any Windows program in the prefix with Lutris' Wine settings |

Installed with an older version of the yaml? Reinstall, or copy the missing scripts out of `firestone_lutris.yaml` into the prefix and `chmod +x` them (also replace `firestoneapp-handler.sh`, which now needs `run-in-prefix.sh`).

To check the handler: `xdg-mime query default x-scheme-handler/firestoneapp` should print `firestoneapp-handler.desktop`. To remove it, delete `~/.local/share/applications/firestoneapp-handler.desktop` and the `x-scheme-handler/firestoneapp` line in `~/.config/mimeapps.list`.

Start Firestone from Lutris before clicking login links: the handler can start it, but without the full Lutris launch environment.

## Troubleshooting
- **Log in button does nothing:** open https://www.firestoneapp.com/login manually.
- (LEGACY - use updater script) **Installer says Firestone is running when it isn't:** name the installer `Firestone Standalone.exe` (NSIS skips the check when names match) and run it via Lutris → *Run EXE inside Wine prefix*. If that fails, rename `drive_c/Program Files/Firestone Standalone` in the prefix and install fresh; your login is kept.
- **Systray icon missing on Wayland:** install and start `xembed-sni-proxy`.

## Auth link parser (LEGACY)
After logging in copy the `firestoneapp://` link from the login success page ("click here to open firestone") and run `parse-firestone.sh`. It writes `user.firestone-standalone.json` into the prefix.

```bash
# With Nix (flakes)
nix run github:borisbabic/firestone-linux                      # interactive
nix run github:borisbabic/firestone-linux -- \
  --url "firestoneapp://auth?token=..." --prefix ~/Games/firestone

# Without Nix (needs bash, jq, python3, GNU grep)
./parse-firestone.sh -i
```

Options: `-u/--url`, `-p/--prefix`, `-f/--file` (JSON path inside the prefix, default `drive_c/users/steamuser/AppData/Roaming/Firestone Standalone/data/user.firestone-standalone.json`), `-i/--interactive`, `-h/--help`.
