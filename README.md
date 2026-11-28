<div align="center">

# WLChanger

**Change wallpapers on Wayland with animated transitions and a rofi-powered picker.**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org)
[![Bun](https://img.shields.io/badge/Bun-F9F1E1?logo=bun&logoColor=black)](https://bun.sh)
[![Release](https://img.shields.io/github/v/release/subarash-ii/wlchanger)](https://github.com/subarash-ii/wlchanger/releases/latest)
[![Code size](https://img.shields.io/github/languages/code-size/subarash-ii/wlchanger)](https://github.com/subarash-ii/wlchanger)
[![Platform](https://img.shields.io/badge/platform-Wayland%20·%20Linux-4C1D3D?logo=linux&logoColor=white)](https://wayland.freedesktop.org)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](./LICENCE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-blueviolet)](#-contributing)

[Installation](#-installation) · [Usage](#-usage) · [Configuration](#-configuration) · [Troubleshooting](#-troubleshooting)

</div>

---

## About

WLChanger is a small CLI utility that lists your wallpapers in a `rofi` menu and smoothly switches to the one you pick via the `swww` daemon. Written in TypeScript and compiled to a single static Linux x64 binary.

## Features

- 🖼️ **Rofi wallpaper picker** — every image from your wallpaper folder in one menu
- ✨ **Animated transitions** — 11 effects: fade, wipe, grow, wave and more
- ⚙️ **Simple configuration** — one INI file, everything else works out of the box
- 🚀 **Ready-made binary** — no runtime needed, just download and run
- 🧠 **Environment checks** — keeps track of missing dependencies and whether `swww-daemon` is running

## Requirements

- A Wayland compositor
- [`swww`](https://github.com/Horus645/swww) — wallpaper daemon running in the background (`swww-daemon`)
- [`rofi`](https://github.com/davatorium/rofi) — for the picker menu
- Images in your wallpaper directory

### Installing dependencies

```bash
# Arch Linux
sudo pacman -S rofi swww
```

```bash
# Debian/Ubuntu
sudo apt update && sudo apt install rofi
# Build swww from the instructions at: https://github.com/Horus645/swww
```

```bash
# Fedora
sudo dnf install rofi swww
```

## 📦 Installation

### Method 1 — pre-built binary

1. Download `wlchanger-linux-x64` from the [releases page](https://github.com/subarash-ii/wlchanger/releases)
2. Make it executable and run:

```bash
chmod +x wlchanger-linux-x64
./wlchanger-linux-x64
```

> [!NOTE]
> Make sure the `swww-daemon` is already running, otherwise the utility will report an error.

### Method 2 — build from source

Only [Bun](https://bun.sh) is required:

```bash
git clone https://github.com/subarash-ii/wlchanger.git
cd wlchanger
bun install
bun compile
./bin/wlchanger-linux-x64
```

### Method 3 — build with Docker

```bash
git clone https://github.com/subarash-ii/wlchanger.git
cd wlchanger
bun install
bun docker:build
./bin/wlchanger-linux-x64
```

The build runs inside an `oven/bun` container, and the resulting binary is copied to `./bin`.

## 🚀 Usage

```bash
wlchanger
```

Once launched, a `rofi` menu opens with your wallpapers — pick one, and it smoothly replaces the current wallpaper.

> [!TIP]
> If the command is not found, restart your terminal or add the binary directory to your `PATH`.

## ⚙️ Configuration

Config file: `~/.config/wlchanger/wlchanger.conf` (optional — defaults are used if it doesn't exist).

| Option | Default | Description |
|--------|---------|-------------|
| `animation` | `fade` | Animation type for wallpaper transitions |
| `wallpapersDir` | `~/Pictures/Wallpapers` | Directory containing wallpaper images |
| `steps` | `30` | Number of animation steps |
| `fps` | `30` | Animation frames per second |

<details>
<summary><strong>All available animations</strong></summary>

| Animation | Effect |
|-----------|--------|
| `simple` | No animation, instant change |
| `fade` | Fade transition between wallpapers |
| `left` / `right` | Slide in from left / right |
| `top` / `bottom` | Slide in from top / bottom |
| `wipe` | Wipe transition effect |
| `grow` | Grows over the previous wallpaper |
| `center` | From the center outward |
| `outer` | From the edges inward |
| `wave` | Wave transition effect |
| `random` | Random animation on each run |

</details>

### Example configuration

```ini
animation=fade
wallpapersDir=~/Pictures/Wallpapers
steps=30
fps=30
```

## 🔧 Troubleshooting

- **Command not found** — restart your terminal or add the binary to your `PATH`
- **No wallpapers shown** — make sure the `wallpapersDir` exists and contains image files
- **Animation not working** — check that the daemon is running: `pgrep swww-daemon`

## 🤝 Contributing

Issues and pull requests are welcome — fork the repo, make your changes and open a PR.

## License

Distributed under the [MIT](./LICENCE) license.
