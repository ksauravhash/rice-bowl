# 🍚 rice-bowl

My personal Linux dotfiles — the secret recipe behind my setup.  
This repository contains configurations for my daily environment, including window manager, terminal, shell, theming, and wallpapers.

---

## ✨ Features
- Minimal and clean **Wayland** setup  
- Dracula-inspired theming across GTK, Kvantum, and apps  
- Works with **SwayFX** (extra effects) or plain **Sway** (just remove `swayfx.conf`)  
- App launcher powered by **fuzzel**  
- Integrated screenshot workflow with **Print Screen** (grim + slurp → swappy)  
- Easy to manage with symlinks via [GNU Stow](https://www.gnu.org/software/stow/)  
- Includes wallpapers and themes for a consistent look  

---

## 📂 Repository Structure
```

rice-bowl/
├── .config/      # Config files (swayfx, waybar, starship, fuzzel, etc.)
├── .themes/      # GTK themes (Dracula)
├── wallpaper/    # Wallpaper collection

````

---

## 🛠 Installation

1. **Install dependencies** (see below for the full list) before copying configs.  

2. **Clone the repository** and copy configuration files and themes:

```bash
git clone https://github.com/ksauravhash/rice-bowl.git
cd ~/rice-bowl
cp -r ./.config ~/
cp -r ./.themes ~/
cp -r ./wallpaper ~/Pictures/
````

---

## 📦 Dependencies

### Core

* **WM**: swayfx (works with sway if `swayfx.conf` is removed)
* **Bar**: waybar
* **Icon Theme**: [Papirus Dark](https://github.com/PapirusDevelopmentTeam/papirus-icon-theme)
* **Terminal**: alacritty, foot (server mode)
* **Shell**: bash + [starship](https://starship.rs) prompt
* **Fonts**: [Lexend](https://fonts.google.com/specimen/Lexend), [IosevkaTerm Nerd Font](https://github.com/ryanoasis/nerd-fonts)

### Desktop & UX

* **GTK theme**: Dracula GTK (included in `.themes/`)
* **Kvantum theme**: Dracula Kvantum
* **Icons**: Papirus Dark (not included)
* **fuzzel** → app launcher (Wayland native, themable)
* **mako** → desktop notifications
* **autotiling** → automatic tiling script for sway
* **cliphist** → clipboard history manager
* **gammastep** → screen color temperature adjustment
* **fcitx5** → input method framework
* **safeeyes** → break reminder

### Applets & Background Services

* **polkit-gnome** → authentication agent
* **nm-applet** → network manager tray applet
* **firewall-applet** → firewall tray applet

### System

* **swayidle** → idle management
* **dbus** → environment/session handling
* **swaybg** → sets wallpaper
* **grim + slurp** → screenshot tool
* **swappy** → screenshot editor/annotator

---

## 📸 Preview

<!-- Add your desktop screenshot here -->

![screenshot](./screenshots/desktop-normal.png)

---

## 🎨 Theming Setup

To get a consistent Dracula look across all apps:

**GTK**:
Install Dracula GTK and apply via `lxappearance` or manually:

```bash
gsettings set org.gnome.desktop.interface gtk-theme "Dracula"
gsettings set org.gnome.desktop.interface icon-theme "Papirus-Dark"
```

**Kvantum (Qt apps)**:
Open `kvantummanager`, choose **Dracula**, and apply.

**fuzzel**:
Config lives in `~/.config/fuzzel/fuzzel.ini` — Dracula colors are pre-configured.

**Wallpaper**:
Current wallpaper from [Wallhaven](https://wallhaven.cc/w/1q83qg), managed via `swaybg` and included in `wallpaper/`.

---

## ⌨️ Keybindings (Sway)

* `Print Screen` → take a screenshot (grim + slurp → swappy)
* `$mod + D` → launch **fuzzel**
* `$mod + Enter` → launch terminal (alacritty)
* `$mod + Q` → close focused window
* `$mod + Shift + E` → exit sway

---

## 🔒 Notes

* Designed for **Arch Linux**, but adaptable to other distros.

---

## 📜 License

[GPL-3.0](https://www.gnu.org/licenses/gpl-3.0.en.html) – Free to use and modify.


