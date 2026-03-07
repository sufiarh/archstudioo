# ArchStudio

Custom Hyprland rice + automated setup script for creators (designers, developers, content creators)

## 🎯 What is This?

A complete Arch Linux desktop environment configuration optimized for creative workflows. ArchStudio combines community configurations with personal refinements to create a cohesive, productive setup.

Instead of manually configuring Hyprland for hours, install ArchStudio in minutes.

## ✨ Features

- **One-liner Installation**: `bash <(curl -s https://raw.githubusercontent.com/sufiarh/archstudio/main/remote-install.sh)`
- **Hyprland Configuration**: Optimized keybinds, animations & workspace management
- **Preconfigured Creative Apps**: Curated stack for design, development, content creation
- **Modular Dotfiles**: Pick & choose what you need
- **Automated Setup**: Installs from both pacman & AUR repositories
- **Community-Driven**: Built on battle-tested configs from the Hyprland community

## 🚀 Quick Start

### Automated Installation

```bash
bash <(curl -s https://raw.githubusercontent.com/sufiarh/archstudio/main/remote-install.sh)
```

### Manual Installation

```bash
git clone https://github.com/sufiarh/archstudio
cd archstudio
bash install.sh
```

## 📦 What's Included

- **Hyprland** - Modern tiling Wayland compositor
- **System Tools** (pacman.txt) - Essential utilities & development tools
- **Creative Apps** (aur.txt) - Design, media, & development applications
- **Dotfiles** (.config/) - Pre-configured settings for multiple applications
- **Install Scripts** - Automated setup for fresh Arch installations

### App Categories

**Development & Terminals:**
- Kitty (terminal emulator)
- Neovim / VS Code (editors)
- Git & development tools

**Design & Media:**
- GIMP, Krita (image editing)
- Blender (3D)
- Audacity (audio)

**Productivity:**
- File managers
- Note-taking apps
- Utilities & system tools

## 📋 Requirements

- **Arch Linux** (fresh install recommended)
- Internet connection
- Sudo access
- ~2GB free disk space

## 🛠️ Installation Breakdown

The install script:
1. Updates system packages
2. Installs Hyprland & dependencies
3. Installs pacman packages (from `pacman.txt`)
4. Installs AUR packages (from `aur.txt`)
5. Copies dotfiles to `~/.config/`

## 🎨 Customization

All configuration files are in `.config/`. Modify as needed:

```
~/.config/
├── hypr/          # Hyprland configuration
├── kitty/         # Terminal settings
├── nvim/          # Neovim config
└── [app-name]/    # Other application configs
```

**Common customizations:**
- Hyprland keybinds: `.config/hypr/hyprlandrc`
- Monitor setup: `.config/hypr/monitors.conf`
- Application defaults: Edit `.config/[app]/config`

## 📚 Credits & Attribution

This project is built on configurations and best practices from the Hyprland community. Special thanks to:

- **Hyprland** - Official Wayland compositor
- **Community Rices** - Various Hyprland configurations that inspired this setup
- **AUR Maintainers** - For packaging creative tools
- **Open Source Contributors** - All the apps included in this setup

This is **not a single person's creation**, but rather a **curated collection** of community configurations adapted for creative workflows. If you recognize your config or notice attribution missing, please open an issue.

## 🤝 Contributing

Found improvements? Have suggestions?

- **Issues**: Report bugs or suggest features
- **Pull Requests**: Submit improvements or new configs
- **Discussions**: Share your workflow optimizations

## 📝 License

MIT License - See LICENSE file for details

## ⚠️ Disclaimer

- This setup is tested on fresh Arch Linux installations
- Backup your existing configs before running the install script
- Some configurations may conflict with existing setups
- Use at your own risk

## 🔗 Resources

- [Hyprland Documentation](https://wiki.hyprland.org)
- [Arch Linux Wiki](https://wiki.archlinux.org)
- [AUR Package Search](https://aur.archlinux.org)

## 📧 Questions?

Open an issue on GitHub for questions or support.

---

**Last Updated:** 2026
**Maintainer:** sufiarh
