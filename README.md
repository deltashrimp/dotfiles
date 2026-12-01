# dotfiles
My dotfiles for Arch Linux systems

---

## Requirements
| Package  | Version |
| -------- | ------- |
| Niri     | Last    |
| Noctalia | v5      |
| Ghostty  | Last    |
| -------- | ------- |

## Features
- Niri + Noctalia visual settings
- Ergonomic shortcuts
- Custom wallpaper
- MD3 Expressive style animations (3 presets)

> [!warning]- Important
> Script installs following keyboard layouts: US (US English), RU (Russian) and CZ (Czech)
> To switch between them use `Win + Space` shortcut
> To edit layouts and shortcut, edit lines 11-12 in file `niri/cfg/input.kdl` according to [niriwm wiki](https://niri-wm.github.io/niri/Configuration%3A-Input.html#keyboard)

## Command to install everything and apply all configs (bash script)

```bash
git clone https://github.com/deltashrimp/dotfiles.git && cd dotfiles && ./install.sh
```
