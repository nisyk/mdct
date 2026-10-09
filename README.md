# mdct
A Textual-TUI-based Media Control with integration of MPRIS, used in terminals such as Kitty and KDE Konsole.

![Demo](assets/screenshot1.png)

![Demo Full Screen](assets/screenshot2.png)

![Demo Wide Screen](assets/screenshot3.png)

## Overview
mdct is based on Python with the Textual TUI API to synchronize song metadata from music players (such as YouTube Music, Spotify, VLC, etc.) with MPRIS dbus integration in Linux.

## Features
- Runs on terminal: Can run anywhere, as long as it has a terminal (e.g., Visual Studio Code, PyCharm, Zed, Dolphin, etc.)
- Real-time sync: Sync metadata such as artist, song title, album art, and progress bar.
- Album art: Gives rendered album art with PIL and TGP/Sixel protocols. (Requires a terminal that supports one of the two protocols, such as Kitty or Konsole.)
- Lightweight: Uses fewer resources than Electron UI.
- Interactive buttons: Play, seek, skip, and previous buttons to give commands to the music player.

## Requirements
- Linux distro with dbus & MPRIS support (a mainstream desktop distro should work).
- Python 3.10 or later.
- [pipx](https://pipx.pypa.io/) for installation.
- `python3-dbus` installed from your distro's package manager (see below).
- Terminal with mouse click support.
- Terminal with TGP/Sixel protocol if you want the `--full` or `--wide` interface with album art.

## Installation

### 1. Install system dependencies

`dbus-python` has no prebuilt wheel on PyPI, so it must come from your distro.

| Distro                | Command                                          |
| --------------------- | ------------------------------------------------ |
| Debian / Ubuntu       | `sudo apt install python3-dbus pipx`             |
| Fedora / RHEL         | `sudo dnf install python3-dbus pipx`             |
| Arch / Manjaro / CachyOS | `sudo pacman -S python-dbus python-pipx`      |

### 2. Install mdct

```bash
pipx install --system-site-packages git+https://github.com/nisyk/mdct
```

The `--system-site-packages` flag is required so mdct can see the `dbus` module installed in step 1.

After the installation completes, run this command:

```bash
mdct -v
```

### Install from source

```bash
git clone https://github.com/nisyk/mdct
cd mdct
pipx install --system-site-packages .
```

### Update

```bash
pipx upgrade mdct
```

### Uninstall

```bash
pipx uninstall mdct
```

Your theme settings are kept in `~/.config/mdct/`. Delete that folder too if you want a clean removal.

### Troubleshooting

**`ModuleNotFoundError: No module named 'dbus'`**

pipx is probably using a Python that is different from the system Python (e.g. pyenv, conda, or a newer version than your distro's `python3-dbus` was built for). Reinstall with the system Python:

```bash
pipx uninstall mdct
pipx install --system-site-packages --python /usr/bin/python3 git+https://github.com/nisyk/mdct
```

You can check that the system Python can see dbus with:

```bash
/usr/bin/python3 -c "import dbus; print(dbus.__file__)"
```

## Usage

Run this command:

```bash
mdct
```

### Flags
| Flags |           | Order                                              |
| ----- | --------- | -------------------------------------------------- |
| -f    | --full    | show full-screen vertical layout with album art    |
| -w    | --wide    | show side-by-side horizontal layout with album art |
| -v    | --version | output version information                         |
| -h    | --help    | display this help and exit                         |

<<<<<<< HEAD
> Note: You need a terminal with TGP (Terminal Graphics Protocol) for Kitty/Sixel protocol support to make album art visible, Kitty TGP protocol is recommended (kitty). For more information, please check https://github.com/lnqs/textual-image and [Terminal Support](docs/terminal_support.md)
=======
> Note: You need a terminal with TGP (Terminal Graphics Protocol) for Kitty/Sixel protocol support to make album art visible, TGP protocol is recommended (kitty, Konsole). For more information, please check https://github.com/lnqs/textual-image.
>>>>>>> 8464187 (change to pipx)

## Keybindings

| Key     | Function          |
| ------- | ----------------- |
| SPACE   | Play/pause toggle |
| n       | Next song         |
| b       | Previous song     |
| h       | Seek prev 10 secs |
| l       | Seek next 10 secs |
| m       | Mute toggle       |
| q       | Quit application  |
| SHIFT+p | Textual menu      |

<<<<<<< HEAD
=======
Scrolling the mouse wheel over the volume indicator changes the volume by 5%.

>>>>>>> 8464187 (change to pipx)
--- 
Made by curious by **NISY**
