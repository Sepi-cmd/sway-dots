# Sway Dots

My personal SwayFX desktop setup: a minimal, keyboard-driven Wayland configuration with a Waybar status bar, Wofi launcher, and a bundled `.oh-my-zsh` installation.

> **Note:** These dotfiles are maintained for my own machine (`/home/sepi`). Some paths are hardcoded — adjust them to match your username and hardware before using. Use at your own risk.

## Contents

```
dots/
├── sway/
│   ├── config                 # Main Sway/SwayFX config (theme, bindings, inputs)
│   ├── config.d/
│   │   ├── autostart_applications
│   │   ├── application_defaults
│   │   ├── input
│   │   ├── output
│   │   ├── default
│   │   └── theme
│   ├── keyboard.conf
│   ├── scripts/screenshot.sh
│   └── wall.png
├── waybar/
│   ├── config                 # Bar layout and modules
│   ├── style.css / st.css     # Bar themes
│   └── custom_modules/
│       ├── cpugovernor.sh
│       └── custom-gpu.sh
├── wofi/
│   ├── config
│   ├── style.css
│   └── conf1 / sst.css
└── .oh-my-zsh/                # Bundled Oh My Zsh
```

## Features

- **SwayFX** with blur, shadows, rounded corners, and 2px gaps
- **Waybar** with workspaces, clock, CPU, temperature, audio, Bluetooth, network, tray, idle inhibitor, media, and language indicator
- **Wofi** application launcher
- Keybindings based on `$mod = Mod4` (Super/Windows key), with Vim-style `h/j/k/l` navigation
- Multi-layout keyboard support (`us,ru,ua`, toggle with `Alt+Shift`)
- Screenshot script (`grim` + `wl-copy`)
- Autostart entries for `mako`, `swayidle`, `nm-applet`, `autotiling`, `cliphist`, `waypaper`, and more

## Requirements

**Core:** `sway` / `swayfx`, `waybar`, `wofi`, `kitty`, `swaybg`, `grim`, `wl-clipboard`, `zsh`, `git`, `curl`

**Autostart / extras (optional, remove from `sway/config.d/autostart_applications` if unused):**
`polkit-gnome`, `swayidle`, `gtklock`, `mako`, `foot`, `autotiling`, `cliphist`, `nm-applet`, `firewall-applet`, `eos-welcome`, `nwg-drawer`, `waypaper`

**Waybar custom modules:** `bc`, `glxinfo` (mesa-utils), `htop`

## Installation

1. Clone the repository:

   ```bash
   git clone git@github.com:Sepi-cmd/sway-dots.git
   cd sway-dots
   ```

2. Back up any existing configs, then copy the dotfiles into place:

   ```bash
   cp -r dots/sway    ~/.config/sway
   cp -r dots/waybar  ~/.config/waybar
   cp -r dots/wofi    ~/.config/wofi
   cp -r dots/.oh-my-zsh ~/.oh-my-zsh
   ```

3. Make scripts executable:

   ```bash
   chmod +x ~/.config/sway/scripts/*.sh ~/.config/waybar/custom_modules/*.sh
   ```

4. Update the hardcoded paths to match your system:
   - `~/.config/sway/config` — wallpaper path, monitor name/resolution (`eDP-1`), and display layout
   - `~/.config/waybar/custom_modules/custom-gpu.sh` — GPU sysfs paths

5. Log in to Sway (from a TTY run `sway`, or select it in your display manager).

## Keybindings

`$mod` is the Super/Windows key.

### Applications & Session

| Binding | Action |
| --- | --- |
| `$mod + Return` | Open terminal (`kitty`) |
| `$mod + d` | Open launcher (`wofi`) |
| `$mod + q` | Close focused window |
| `$mod + Shift + c` | Reload Sway config |
| `$mod + Shift + Z` | Reload Sway (`swaymsg reload`) |
| `$mod + Shift + e` | Exit Sway (`exit_sway.sh`) |
| `Print` | Screenshot to `~/Pictures` |
| `$mod + Print` | Screenshot via `screenshot.sh` |

### Focus & Movement

| Binding | Action |
| --- | --- |
| `$mod + h/j/k/l` or arrows | Focus left/down/up/right |
| `$mod + Shift + h/j/k/l` or arrows | Move window left/down/up/right |
| `$mod + Shift + v` | Toggle floating |
| `$mod + space` | Toggle focus between tiling/floating |
| `$mod + a` | Focus parent container |
| `$mod + r` | Enter resize mode (`h/j/k/l`, `Esc`/`Return` to exit) |

### Workspaces

| Binding | Action |
| --- | --- |
| `$mod + 1…0` | Switch to workspace 1–10 |
| `$mod + Shift + 1…0` | Move window to workspace 1–10 |

### Layout

| Binding | Action |
| --- | --- |
| `$mod + b` | Split horizontally |
| `$mod + v` | Split vertically |
| `$mod + s` | Stacking layout |
| `$mod + w` | Tabbed layout |
| `$mod + e` | Toggle split layout |
| `$mod + f` | Fullscreen |

## Credits

This setup is pieced together from various sources; I don't claim ownership of all of it:

- Base Sway config — [MubinMuhammad/MinimalSwayFX](https://github.com/MubinMuhammad/MinimalSwayFX) (it's dead lol) 
- Waybar config — [Pipshag/dotfiles_nord](https://github.com/Pipshag/dotfiles_nord)
- [Oh My Zsh](https://github.com/ohmyzsh/ohmyzsh)

## License

Released under the [Unlicense](UNLICENSE) — public domain. Individual components retain their original licenses (e.g. Oh My Zsh under MIT).
