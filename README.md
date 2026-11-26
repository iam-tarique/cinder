# cinder

A lightweight Arch Linux desktop setup built with Hyprland (Lua) and Quickshell.

Focused on the core shell—no desktop widgets, virtual pets, AI modules, or custom boot animations.

## What's included

- **Compositor:** Hyprland configured in Lua (`~/.config/hypr/`)
- **Shell:** Quickshell top bar, dynamic island, control centre, launcher, lock screen, and settings window
- **Dock:** Floating app dock with pinned/running apps and autohide
- **Panels:** Notes, task board, screen time, mini-games, camera effects, package manager, system stats, and screenshot/screen recorder
- **Theming:** Adaptive and static palettes synced to kitty, Neovim, yazi, btop, cava, GTK, and Qt
- **CLI:** `cinder` script (with zsh completions) to control timers, notes, tasks, media, themes, and panels from the terminal

## Install

Built for Arch Linux. Test in a VM first if you don't want to modify your main system.

```bash
git clone https://github.com/iam-tarique/cinder.git
cd cinder
./setup
```

## Keybinds

Press `Super + H` anytime to open the full keybind sheet.

| Keys | Action |
| --- | --- |
| `Super + Return` | Terminal (kitty) |
| `Super + Space` | Launcher |
| `Super + A` | Control centre |
| `Super + Tab` | Workspace overview |
| `Super + ,` | Settings |
| `Super + T` | Appearance & wallpapers |
| `Super + S` | Notes |
| `Super + K` | Task board |
| `Super + G` | Games |
| `Super + Y` | Screen time |
| `Super + I` | Packages |
| `Super + V` | Clipboard history |
| `Super + Shift + S` / `Print` | Screenshot & capture |
| `Super + Shift + R` | Record screen |
| `Super + L` | Lock screen |
| `Super + X` | Session menu |

## CLI

```bash
cinder status
cinder timer start 25m
cinder note add "Check dotfiles" --tint green
cinder capture screen
cinder help
```

## Attribution

Cinder is adapted from an existing open-source Hyprland and Quickshell configuration rather than built from scratch. Credit for the original foundation belongs to its author—this version strips out the extra modules to keep the desktop lighter and easier to maintain.