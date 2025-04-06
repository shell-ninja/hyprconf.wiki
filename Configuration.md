Before editing/configuring the config files, have a look at the [File Structures](https://github.com/shell-ninja/hyprconf/wiki/File-Structure). It will be easier to find your preferred file to edit. Although I will now discuss on this topic.

## Hyprland

### Configs
All the config files for **Hyprland** stored inside the `~/.config/hypr/configs/` directory. Visit here to play with the config files. <br>
Well it is easy to change **Hyprland** settings like _Border Size_, _Rounding_, _Blur_, _Shadow_, _Opacity_. Just press `Super + S` and a popup will appear which will ask you to choose settings to change. Here is the image
![screenshot_250312_204117](https://github.com/user-attachments/assets/aece626f-9668-42fc-bdcb-3ed5b67ea3dd) <br>
From here, you will be able to change settings automatically. <br> If you want to manually config, then visit to the mentioned directory.

### Scripts
Script files are in the `~/.config/hypr/scripts` directory. Just visit here to configure the scripts.

### Wallpapers
Add your favorite wallpapers inside the `~/.config/hypr/Wallpaper/` directory.
<br>

## Kitty

It is simple to configure kitty. You need to configure only 1 file and it's in `~/.config/kitty/` directory.

## Rofi

To configure rofi, you have to visit `~/.config/rofi` directory. Here you'll find 2 files and some directories. for now, forget about these 2 rasi files. Just focus on the directories. <br>
- Well the first directory stores the menu theme .png images. No need to mess with this one.
- Next one has Menu themes in it. From here you can play with the menu themes.
- In number-3, it's power_option directory. It has only 2 files (power menu themes).
- Finally the themes directory. It has all the other rofi launcher files, such as for clipboard manager, emoji selector, wallpaper selector, other theme selector etc. Configure here to change your preferred one.

## Waybar

For waybar, visit `~/.config/waybar` directory. Here you will find 3 directories.
- One for storing the waybar layouts (themes). Play with your favorite theme.
- One for storing the modules. Custom, default and other modules.
- One for storing the style files. You can play with these files if you know css.
When you select one layout, the config file is linked as config and its css file is linked as style.css file. Do not mess with these 2 files.

## Yazi

Inside `~/.config/yazi` directory, there are 3 files. Play with these to configure yazi file manager.