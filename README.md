# macOS Ryoku (qylock Lockscreen)

A clean macOS-structured lockscreen and SDDM greeter built specifically for **Ryoku Linux**, adapting dynamically to your active Ryoku Material palette, live wallpaper, and configured typography.

## Visual Layout

- **Full-bleed live wallpaper**: Follows `~/.local/state/ryoku-wallpaper` (and `~/.local/state/ryoku-live-frame.png` for video wallpapers), with an automatic adaptive palette backdrop when running on the SDDM greeter.
- **Top-right status bar**: Keyboard layout indicator, live network icon (Wi-Fi or wired via `/proc/net`), live battery capsule (on laptops with `/sys/class/power_supply/BAT*`), Caps Lock badge, and 12h/24h clock synchronized with Ryoku's `TimeFormat`.
- **Centered login stack**: Circular user avatar (`~/.face`, `~/.face.icon`, AccountsService, or a palette-matched monogram fallback), user display name, frosted password pill flanked by cancel (`×`) and hint/submit (`?` / `→`) circular buttons, plus dynamic status hint.
- **Bottom-center power row**: Circular translucent **Shut Down**, **Restart**, and **Sleep** controls with safe two-click confirmation for Shut Down and Restart (configurable in `theme.conf`).

## Ryoku Integration

- **Live visual identity**: Reads Ryoku's 3-layer color chain (`themePalette` from `~/.config/ryoku/shell.json` -> live wallpaper roles from `~/.cache/ryoku/colors.json` -> compiled fallback), automatic light/dark luminance detection, and configured `fontFamily`.
- **Full auth support**: Password PAM, parallel fingerprint hints (`sddm.fingerprintReady` / `fingerprintState`), and FIDO2 security key PIN/touch prompts (`sddm.keyPrompts = true`).
- **Quickshell-free**: Uses only standard Qt6/QML + `SddmComponents` + local `i18n/I18n.qml`, so it runs cleanly in both the in-session Wayland lock and `sddm-greeter-qt6`.

## Configuration (`content/theme.conf`)

| Key | Default | Description |
| --- | --- | --- |
| `background` | _(empty)_ | Leave empty to follow Ryoku's live wallpaper, or set a custom image path. |
| `confirmPower` | `true` | Require a second click within 3.5s before Shut Down or Restart runs. |
| `scrimOpacity` | `0.22` | Subtle backdrop veil strength (`0.0`–`0.75`) for contrast over bright wallpapers. |
| `blurRadius` | `42` | Wallpaper blur radius in pixels (`0` to disable, `0`–`128`). |

## Local Usage

Installed at `~/.local/share/qylock/themes/macos-ryoku/`:

- Select via **Ryoku Hub → Lockscreen** (`Super+,` -> Lockscreen)
- Or via CLI: `ryoku-hub lock set macos-ryoku`
- Live preview: `ryoku-qylock-lock macos-ryoku`

## Publishing to RyoStore

This folder follows the exact `Ryoku-dev/ryostore` lockscreen catalogue contract:

1. Copy this directory into `lockscreens/macos-ryoku/` inside a fork of `Ryoku-dev/ryostore`.
2. Append the entry from `registry-entry.json` into `lockscreens/registry.json` (in alphabetical order by `id`).
3. Run `./tests/validate-catalogue.sh` from the `ryostore` repository root.
4. Open a Pull Request.
