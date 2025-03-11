# How the files are arranged.

## Overall

All configuration files are stored inside the `~/.config/` directory. Below is a breakdown of the key directories and their purposes:

- `dunst/` - Notification daemon settings for Dunst.
- `fish/` - Configurations for the Fish shell, including aliases and functions.
- `hypr/` - Configuration files for Hyprland, including window management, keybindings, and appearance settings.
- `kitty/` - Configurations for the Kitty terminal emulator.
- `rofi/` - Configurations for Rofi, a customizable application launcher.
- `waybar/` - Configuration files for Waybar, a customizable status bar.
- `yazi/` - Configurations for Yazi, a modern file manager.

These directories collectively define the look, feel, and functionality of your Hyprland setup, ensuring a cohesive and efficient workflow.

## Dunst

Inside the `~/.config/dunst/` directory, there is a file **_dunstrc_** which is the config file for dunst. Also there is a **_/icons_** directory, stored icons for the brightness control and volume.

## Fish

The **_/fish_** directory stores all the config, aliases, functions and starship prompts for the **Fish** shell.

## Hypr

The **_/hypr_** directory contains mainly the **Hyprland** config files, custom **Scripts** for the entire setup, some **Icons** and the **Wallpapers**.

## Kitty

This directory mainly has the kitty.conf and color-kitty.conf files which are the config files for Kitty terminal.

## Rofi

Rofi is the app launcher for the configuration. Inside **_/rofi_** directory, there are the **assets** directory containing the menu preview png images, **menu** directory contains the Menu themes, **power_option** directory has 2 Power Menu theme files, **themes** dir mainly contains all the other rofi launchers files, such as the clipboard manager, emoji selector, wallpaper selector, waybar layout selector and etc.

## Waybar

Inside the **_/waybar_** directory, I have added 3 directories. One for storing all the layout configs, one for storing the modules, and one for the style (css) files. The selected layout and the style file is linked as the config and style.css inside the **_/waybar_** directory.

## Yazi

The **_/yazi_** directory has keymaps.toml, theme.toml and yazi.toml itself.