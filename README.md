# Dotfiles

Linux workstation configuration for openSUSE and Debian. GNU Stow links the files into the home directory. Dash runs system scripts. Kitty opens Zsh as a login shell without changing the user's account shell.

## Install

```sh
git clone https://github.com/diogogithub/dotfiles.git ~/.dotfiles
cd ~/.dotfiles
./bootstrap --profile i3-xfce --install --dry-run
./bootstrap --profile i3-xfce --install
```

Choose the `i3-xfce` profile for a native X11 i3 session with Xfce services. The separate `kde` profile does not combine Plasma with i3. The `common` and `minimal` profiles install fewer desktop files. No profile changes the display manager or logs out the current session.

`bootstrap` installs Dash when necessary, then runs `apply`. After installation, run `./apply` and `./revert` directly. Run `./apply --profile i3-xfce --list-packages` to inspect the package lists.

## Profiles and packages

Profiles list Stow directories in `config/stow-profiles/`. Distribution-specific package lists live in `config/packages/`. The install script treats `*.required` packages as mandatory and attempts `*.optional` packages separately.

The `i3-xfce` profile uses i3, Xfce settings and power management, Picom, NetworkManager's applet, Rofi and i3blocks. Host-specific monitor commands belong in `~/.config/i3/config.d/90-host.conf`.

The `i3-xfce` profile starts the normal `xfsettingsd`, which applies Xfce mouse preferences and GTK settings. Xfce application shortcuts can conflict with i3. To disable them for the user account, first back up the `xfce4-keyboard-shortcuts` channel and then clear the custom shortcuts and override the defaults:

```sh
backup="$HOME/.local/state/dotfiles/xfce-shortcuts-$(date +%Y%m%d-%H%M%S)"
mkdir -p "$backup"
xfconf-query -c xfce4-keyboard-shortcuts -lv > "$backup/shortcuts.txt"
source_file="$HOME/.config/xfce4/xfconf/xfce-perchannel-xml/xfce4-keyboard-shortcuts.xml"
[ ! -f "$source_file" ] || cp -p "$source_file" "$backup/"
for group in commands xfwm4; do
    xfconf-query -c xfce4-keyboard-shortcuts -p "/$group/custom" -R -r || :
    xfconf-query -c xfce4-keyboard-shortcuts -p "/$group/custom/override" -n -t bool -s true
done
```

This is a one-time account-wide change. It also disables shortcuts in the standalone Xfce session. Restart the graphical session afterwards. Mouse, touchpad and GTK settings remain unchanged. Numix can be selected in Xfce Appearance settings, and the i3bar still uses its own theme.

On openSUSE, install Numix GTK packages from the distribution and the icon themes from their official sources:

```sh
sudo zypper install gtk2-metatheme-numix gtk3-metatheme-numix parcellite
./scripts/install-numix-icons
```

The i3bar shows XEmbed tray applications. Parcellite starts automatically, and Nextcloud uses the user's XDG autostart entry. Applications that publish only StatusNotifierItem icons need `snixembed`, which the profile starts if installed. It is not part of the default Tumbleweed package list. The `i3blocks` clock updates every second.

A named login entry can be installed locally. Host-specific migration scripts are intentionally not tracked.

## Restored i3 application preferences

The 2023 configuration used **PCManFM** for `Super+Shift+T`, with explicit workspace routing and floating rules for configuration dialogs, calculators, multimedia apps and Telegram. The maintained rules live in `packages/i3/.config/i3/config.d/10-legacy-windows.conf`. Obsolete distribution-specific applications and fixed monitor/DPI overrides were deliberately not restored. `Super+Ctrl+E` opens the same preferred file-manager helper.

Both `pcmanfm` and `engrampa` are optional packages in the `i3-xfce` profile. On Tumbleweed:

```sh
sudo zypper install pcmanfm engrampa
./scripts/set-desktop-defaults --dry-run
./scripts/set-desktop-defaults --apply
i3 -C -c ~/.config/i3/config
i3-msg reload
```

The defaults script is **opt-in**: it sets the XDG folder handler to PCManFM and common archive formats to Engrampa, backing up `mimeapps.list` first. It never removes Thunar or changes the application-specific settings. It requires the applications' `.desktop` files to exist. Verify with `xdg-mime query default inode/directory` and `xdg-mime query default application/zip`. Do not start PCManFM with `--desktop`: the wallpaper is managed by Spotlight.

## File-manager archive and F4 integration

The XDG defaults in `set-desktop-defaults` control which application opens a file, **not** the PCManFM/Thunar `Compress` and `Extract` actions. Install `thunar-archive-plugin` (which includes an Engrampa adapter on Tumbleweed), `exo-tools`, Kitty and Engrampa. LibFM requires `terminal=kitty` and `archiver=engrampa` under `[config]` in `~/.config/libfm/libfm.conf`. Thunar uses its Xfce terminal helper and its own F4 accelerator.

First exit the running file managers to prevent them from overwriting settings when they close. Then apply the opt-in migrator:

```sh
sudo zypper install thunar thunar-archive-plugin exo-tools pcmanfm engrampa kitty
pcmanfm --quit || :
thunar -q || :
./scripts/configure-file-manager-integrations --dry-run
./scripts/configure-file-manager-integrations --apply
```

The migrator creates dated backups of any existing LibFM, Xfce helper, Thunar action and accelerator files, preserving unrelated preferences. It configures the PCManFM archive integration and F4 terminal, selects Kitty for the Xfce terminal helper, and binds the Thunar "Open Terminal Here" action to F4 (or creates the action if missing). Both file managers should now launch Kitty in the selected directory. The Thunar archive plugin uses the preferred archive MIME associations (as configured by `./scripts/set-desktop-defaults --apply`) when choosing an archiver backend.

If Thunar still uses another archive manager, verify that `engrampa.desktop` is your default for the archive MIME type in question, and that `thunar-archive-plugin` provides an Engrampa `.tap` adapter; the plugin may ask you to choose a backend when several are available.

## i3 colors and wallpaper

Window borders use the **original i3 greys** (`#444444` focused, `#2f343f` inactive), not i3's default blue or a bright Numix accent. The focused workspace is also grey. GTK themes do not automatically set i3 window colors.

The `wallpaper` profile package adds a systemd user timer and wallpaper helper. The timer refreshes Microsoft Spotlight images roughly every six hours. The helper reads the current X11 resolution from `xrandr` (for instance, 3440×1440), asks Spotlight for those dimensions, and uses `feh --bg-fill` for aspect-correct cropping. Spotlight may still return 16:9 images. Failed downloads leave the previous cached wallpaper untouched.

Once the `i3-xfce` profile has been applied:

```sh
sudo zypper install feh python3
./apply --profile i3-xfce
./scripts/install-spotlight-wallpaper
```

To update an existing Spotlight checkout after a downloader fix, re-run `./scripts/install-spotlight-wallpaper`. This performs a fast-forward update and re-triggers the service. The Spotlight v3 service can return no eligible images; if both Placement and Cache return no image, the last valid wallpaper is retained and the reason is written to the journal. The service does not silently switch to Bing.

`Super+Shift+F5` requests an immediate refresh. Check failures with `journalctl --user -u dotfiles-spotlight.service -n 30`. To avoid cropping, set `DOTFILES_WALLPAPER_FIT=max` in the user environment; this may add borders.

FreshSplash is a separate self-hosted community wallpaper source. It is not enabled without an actual FreshSplash server URL. The Spotlight client checkout and any user-specific server settings remain outside this repository.

## Backups and rollback

`apply` backs up conflicting files below `~/.local/state/dotfiles/backups/` before linking replacements. It writes a manifest for `revert`. Check proposed changes first:

```sh
./apply --profile i3-xfce --dry-run
./apply --profile i3-xfce --install
```

To switch profiles, run `./revert --dry-run` and `./revert`, then apply the new profile. Keep a separate backup before migrating a configured machine. The Stow backup covers linked paths, not the whole home directory.

## Bitwarden SSH agent

Enable the SSH agent in the Bitwarden desktop application. Select it for shell sessions with:

```sh
./private-apply --agent bitwarden
```

The shell uses the native Linux socket at `~/.bitwarden-ssh-agent.sock`, or the Flatpak socket if Bitwarden is installed as a Flatpak. The socket only works while Bitwarden is running and its SSH agent is enabled.

The i3 profile starts Bitwarden directly through its launcher. The launcher checks standard executable and AppImage locations. If an AppImage has a different location, use a stable symlink at `~/Applications/Bitwarden.AppImage`. Do not use a path under `/tmp/.mount_*`.

## Local files and private data

The `private/` directory supports files for an individual host. `./private-apply --dry-run` lists its planned changes. `./private-apply --agent none` applies them without configuring an SSH agent.

Personal Git identity and signing options belong in `~/.config/git/local.conf`. Host-specific configuration stays outside the tracked Stow files. Do not commit credentials.

## System maintenance

System changes are opt-in:

```sh
./system-setup --upgrades full --dry-run
./system-setup --keyd on --dry-run
./system-setup --backups on --dry-run
```

On Tumbleweed, full updates use `zypper dup`. Backup setup uses Restic and needs credentials configured under `/etc/dotfiles-private/`. Keyboard remapping is in `system/keyd/default.conf`.

## Validation

GitHub Actions checks shell syntax, ShellCheck, Lua files, i3 configuration and apply/revert round trips on Debian and openSUSE. Run `tests/roundtrip.sh` under Dash to test Stow locally.

License: MIT.
