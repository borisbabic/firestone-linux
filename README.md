# Intro
A repo to help get Firestone standalone setup on linux. 

## TLDR Instructions
1. Download the setup exe as `Firestone Standalone.exe`
2. Install the firestone_linux.yaml in lutris
If you've registered the firestoneapp:// handler:
3. [Login](https://www.firestoneapp.com/login)
If you haven't:
3. [Login](https://www.firestoneapp.com/login) and copy the link on the success Screen
4. Run the script in this repo (see [below](#script-readme))

### Download setup exe
Join the [Firestone Discord](https://discord.com/invite/mZQvUU4) and see the get-roles channel to get the beta tester role.
See the first message in the #app-status channel in the firestone discord for the download link.
Rename it to `Firestone Standalone.exe`, removing the version from the file name

### Install the firestone_linux.yaml
Download the file or clone/download the repo, then in Lutris click the + and select `Install from a local install script`, select the file, and when asked select the renamed executable

#### IMPORTANT 
- When prompted select Anyone who uses this computer (all users)
- Uncheck Run Firestone Standalone before clicking finish

At the end the installer asks whether to register Firestone as the handler for `firestoneapp://` links. If you say yes, the login link opens Firestone directly and you can skip the script. If you choose to do it later see [Registering the firestoneapp:// link handler](#registering-the-firestoneapp-link-handler).

### Login and run script
Go to https://www.firestoneapp.com/login, you can also open this url by running firestone then right clicking in the systray.

If you haven't registered the link handler, you will also need to run the scrip after logging in if it doesn't redirect you

 Assuming it didn't redirect to firestone for you, then you need to copy the link `click here to open firestone`, it'll start with `firestoneapp://`, then run the script (see [below](#script-readme))

If you're not sure which prefix you installed it to then see `Wine prefix` in Lutris by right clicking Firestone -> Configure -> Game options

### Registering the firestoneapp:// link handler manually

If you chose to do it later, run (replace the path with your prefix):
```bash
~/Games/firestone/register-firestoneapp-handler.sh
```

Or do the same manually:
```bash
mkdir -p ~/.local/share/applications
cp ~/Games/firestone/firestoneapp-handler.desktop ~/.local/share/applications/
xdg-mime default firestoneapp-handler.desktop x-scheme-handler/firestoneapp
# optional, only some desktops need it
update-desktop-database ~/.local/share/applications
```

Check it worked with:
```bash
xdg-mime query default x-scheme-handler/firestoneapp   # should print firestoneapp-handler.desktop
xdg-open 'firestoneapp://test'                         # should start Firestone
```

To remove it, delete `~/.local/share/applications/firestoneapp-handler.desktop` and the `x-scheme-handler/firestoneapp` line in `~/.config/mimeapps.list`.

Notes:
- Start Firestone from Lutris before clicking the login link. The handler starts Firestone if it isn't running, but without the rest of the Lutris launch environment.
- If you move the prefix, run `register-firestoneapp-handler.sh` from the new location again, since the `.desktop` entry has the script's path in it.

## Updating
Close Firestone, then run `update-firestone.sh` from the prefix (right click Firestone -> Browse files) or if your game is installed to `~/Games/firestone` then 
```bash
~/Games/firestone/update-firestone.sh
```


When prompted install it for all users and uncheck Run Firestone Standalone, as when first installing

If you don't have update-firestone.sh because you used an older version of the installer you can copy it from `firestone_lutris.yaml` and then `chmod +x` it


### Running other programs in the prefix
```bash
~/Games/firestone/run-in-prefix.sh ~/Downloads/some-installer.exe
~/Games/firestone/run-in-prefix.sh 'C:\Program Files\Firestone Standalone\Firestone Standalone.exe'
```

If you installed with an older version of the yaml, these scripts are missing. Reinstall, or copy them out of `firestone_lutris.yaml` into the prefix (you can also replace `firestoneapp-handler.sh`, which now needs `run-in-prefix.sh`, and add `update-firestone.sh`).


## Troubleshooting
### Clicking log in doesn't do anything
You may need to manually open the link, it's https://www.firestoneapp.com/login
### Can't Update
Run `update-firestone.sh`, see [Updating](#updating).

If you're getting an issue with updating that the installer is detecting that firestone is running when it's not then download the new version manually, rename the exe to `Firestone Standalone.exe` then in Lutris click on the Firestone install and select `Run EXE inside Wine prefix` and install it for all users in the installer

![Screenshot showing the Run EXE option in the menu next to the wine icon](https://forums.lutris.net/uploads/default/original/2X/7/7e40460edeaa0aa3d39c9b7810bd2c763f83d48a.png)

Naming it `Firestone Standalone.exe` makes the installer skip the already running check, since NSIS skips it when the installer exe name is the same as the name of the executable that's being installed. If this doesn't work then remove/rename then the `Firestone Standalone` that is in the `drive_c/Program Files`  directory in your prefix and install Firestone from scratch (this won't affect your auth)

### Icon not in main systray in Wayland
If they're opening in another window or just missing try installing/starting the `xembed-sni-proxy`.

# Script README

## ⚡ Firestone Auth Link Parser

Quick script to capture the `firestoneapp://` deep-link auth URL and dump the formatted `user.firestone-standalone.json` right into your Wine/Proton prefix.

Useful if you're running Firestone Standalone on Linux via Wine, Proton, or Bottles and need a painless way to pass login sessions.

---

### 🚀 Quick Start (via Nix)

You don't need to clone or install anything if you have Nix enabled with flakes:

#### Interactive Mode
Just run it and follow the prompts:
```bash
nix run github:borisbabic/firestone-linux

```

#### CLI Mode

Pass everything via flags:

```bash
nix run github:your-username/your-repo -- \
  --url "firestoneapp://auth?token=..." \
  --prefix "~/.wine"

```

---

### 🛠️ Usage Options

```text
Usage: parse-firestone [OPTIONS]

Options:
  -u, --url URL           Firestone auth URL (firestoneapp://auth?...)
  -p, --prefix PATH       Path to your Wine prefix directory
  -f, --file PATH         Relative path inside prefix for JSON
                          (default: drive_c/users/steamuser/AppData/Roaming/Firestone Standalone/data/user.firestone-standalone.json)
  -i, --interactive       Run in interactive mode
  -h, --help              Show help message

```

---

### 📦 Running Without Nix

If you prefer cloning and running it directly:

#### Dependencies

Make sure you have these available in your `$PATH`:

* `bash`
* `jq`
* `python3`
* `grep` (GNU grep)

#### Run

```bash
chmod +x parse-firestone.sh
./parse-firestone.sh -i

```


