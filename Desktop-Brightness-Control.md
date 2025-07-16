## Info

In this configuration, you can change your brightness also. If you run the [Installation](https://github.com/shell-ninja/hyprconf-install) script, it will automatically set the environment for you. <br>
If you Copy only the dotfiles, you need to follow some steps to achieve this feature.

## packages

You'll require **_ddcutil_** package for it. Just install this package using your package manager.
- For Arch and Arch based distros:
```bash
sudo pacman -S ddcutil
```
- For Fedora and Fedora based distros:
```bash
sudo dnf install ddcutil
```

## Setup

- Now run these commands one by one:
```bash
sudo modprobe i2c-dev
echo i2c-dev | sudo tee /etc/modules-load.d/i2c.conf
sudo usermod -aG i2c $USER
```

- Now run this command. If you see your monitor info, then it was configured successfully.
```bash
ddcutil detect
```

## Script

Now update the hyprconf dotfiles in your system. Press **Super + CTRL + U** and continue the process. <br>
If you have made any changes to the dotfiles and don't want to perform a full update, just copy [this](https://github.com/shell-ninja/hyprconf/blob/main/config/hypr/scripts/brightness.sh) into your _~/.config/hypr/scripts/brightness.sh_ script.