# Desktop environment

The goal is to reach a fully working GNOME environment with graphical apps configured.

## ![Workstation](uploads/2f70c08e91e38e043ea322b164e9d77b/Workstation.PNG) Install X.org (Workstation)

```shell
yay –S mesa                                     #should already be installed by nvidia
yay -S xorg-server xorg-xinit xterm
```

- Chose all standard non-nvidia packages when queried

```shell
sudo curl -L https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/20-nvidia.conf >> /etc/X11/xorg.conf.d/20-nvidia.conf
```

- Test it with `startx` : it should start X, and bring you to an old fashion style desktop environment, with a terminal window
- If it works, exit X by typing `exit` in the terminal

## ![Laptop](uploads/d044b9ce9f693f4c7b985186207bf479/Latptop.PNG) Install X.org (Laptop)

```shell
yay -S xorg-server xorg-xinit xterm
```

## Install Alsa

```shell
sudo pacman -S alsa-utils
```

## Install GNOME

### Install GNOME and graphical apps packages

```shell
yay -S nautilus baobab eog evince file-roller gdm gedit gnome-backgrounds gnome-boxes gnome-calculator gnome-characters gnome-clocks gnome-color-manager gnome-control-center gnome-disk-utility gnome-font-viewer gnome-logs gnome-menus gnome-screenshot gnome-session gnome-settings-daemon gnome-shell gnome-shell-extensions gnome-system-monitor gnome-video-effects gvfs gvfs-google gvfs-smb mutter nautilus sushi dconf-editor

sudo vim /etc/gdm/custom.conf
```

- Uncomment the line `WaylandEnable=false`

```shell
sudo systemctl enable gdm.service       #ensures gdm will start and provide a graphical login after the boot
```

### Configure Keyboard as US intl with Dead keys in GNOME

#### Reference

[https://askubuntu.com/a/1033461]

#### Using gsettings to configure xkb

```shell
gsettings set org.gnome.desktop.input-sources sources "[('xkb', 'us+intl')]"
```

### Activate numlock on startup via GDM

#### Reference

[https://wiki.archlinux.org/index.php/Activating_Numlock_on_Bootup]

#### Install numlockx

```shell
yay -S numlockx
vim ~/.xprofile
```

- Edit the file as follows :

```shell
if [ -x /usr/bin/numlockx ]; then
        /usr/bin/numlockx on
Fi
```

#### Reboot

```shell
sudo reboot
```

- after the reboot you should get the graphical login provided by GDM

## Install Chrome

```shell
yay -S google-chrome-beta
```

- Log in Chrome
- Activate the extensions

## GNOME add-ons

```shell
yay -S chrome-gnome-shell gnome-tweaks
```

### Arc Menu and Dash to panel

- Go to https://extensions.gnome.org/
- Install the Chrome extension
- Browse the catalog and install :
  - Arc Menu
  - Dash to Panel

### Configure Adwaita theme and font antialiasing

#### Reference

[Antialiasing and font rendering on linux](https://pandasauce.org/post/linux-fonts/)

#### Configure theme and antialiasing

- Launch Tweaks app
- Appearance > Themes > Applications > `Adwaita-Dark`
- Fonts > Antialiasing > `Subpixel`

### Wallpaper

#### Reference

[Thinkpad exploded wallpaper howto](https://imgur.com/a/i1ASd)

#### Set the wallpaper

- Download wallpaper from Google Drive : `/Documents/_IT/PCs/03 - T480s/wallpaper` (go on reddit/r/thinkpad to find cool Thinkpad wallpapers)
- Move the wallpaper to `~/`
- Right click on the wallpaper > Change background… > Background > Pictures > pick the wallpaper

## Install fonts

### Install windows 10 fonts

Due to copyright issue, you will have to build your own Windows 10 font package.

#### Reference

[AUR ttf-ms-win10 package PKGBUILD (provides a howto)](https://aur.archlinux.org/cgit/aur.git/tree/PKGBUILD?h=ttf-ms-win10)

#### Install

**Note** : I cannot legally provide the set of Windows 10 fonts. If you have a valid Windows 10 installation, you can retrieve the fonts in `c:\Windows\Fonts`. I have simply taken the PKGBUILD from the `ttf-ms-win10` and modified it to match the checksum of some of my files (notably the license which didn't match). You can do the same, by gathering the windows fonts and the PKGBUILD on the same place.

- Download the package containing the fonts (On my Google drive : /Documents/\_IT/PCs/Apps/Linux/ttf-ms-win10-fonts.tar.bz2)

```shell
tar -xjvf ttf-ms-win10-fonts.tar.bz2
cd fonts
curl -L https://gitlab.com/Jubijub/linux-config-files/raw/master/ttf-ms-win10/PKGBUILD -O
makepkg
sudo pacman -U ttf-ms-win10-10.0.18362.116-2-any.pkg.tar.xz
sudo pacman -U ttf-ms-win10-other-10.0.18362.116-2-any.pkg.tar.xz
sudo pacman -U ttf-ms-win10-japanese-10.0.18362.116-2-any.pkg.tar.xz
sudo pacman -U ttf-ms-win10-zh_cn-10.0.18362.116-2-any.pkg.tar.xz
```

### Install other ttf fonts

```shell
yay -S ttf-dejavu noto-fonts
```

### Install Nerd fonts (for console and coding)

Nerd fonts are mostly well known monospace coding & terminal fonts (JetBrains Mono, FiraCode, Inconsolatas, Droid Mono, etc...) patched with extra glyphs. See [Nerd fonts Github](https://github.com/ryanoasis/nerd-fonts). Installing these fonts is the last thing required to have a fully functional Powerlevel9k Zsh prompt.

**Note** : Make sure you use version 2.1 as it fixes a bug with monotype fonts

Fonts are packaged individually, and can be found searching [aur.archlinux.org](https://aur.archlinux.org/packages/?O=0&SeB=nd&K=nerd-fonts&outdated=&SB=n&SO=a&PP=50&do_Search=Go).

```shell
yay -S nerd-fonts-jetbrains-mono
yay -S nerd-fonts-fira-code
```

## Install kitty

### Install

```shell
yay -S kitty
yay -R xterm      # Unless you use raw X.org, you probably won't need this :)
```

### Reference

- [Terminal colors description](https://jonasjacek.github.io/colors/)
- [List of Kitty themes](https://github.com/dexpota/kitty-themes)
  - Afterglow

### Configure

```shell
mkdir -p ~.config/kitty
curl -L https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/kitty.conf > ~/.config/kitty/kitty.conf
```

## Install apps

### Reference

https://wiki.archlinux.org/index.php/List_of_applications

### List of apps

(apps with a \* have been installed already along GNOME)

#### File management

| Usage                | App                                 | package name                            |
| :------------------- | :---------------------------------- | :-------------------------------------- |
| Archive manager      | File-roller\*                       | `file-roller`                           |
| File finder          | GNOME Search Tool                   | `gnome-search-tool`                     |
| OneDrive client sync | https://skilion.github.io/onedrive/ |                                         |
| Google Drive Sync    | https://github.com/vitalif/grive2   | `grive`                                 |
| Bittorrent           | Fragment <br> Transmission          | `fragments-git` <br> `transmission-gtk` |

#### Viewers

| Usage          | App            | package name     |
| :------------- | :------------- | :--------------- |
| Podcast player | GNOME Podcast  | `gnome-podcasts` |
| Video player   | GNOME MPV      | `gnome-mpv`      |
| Image viewer   | Eye of Gnome\* | `eog`            |
| PDF viewer     | Evince\*       | `evince`         |

#### Editors

| Usage          | App                  | package name           |
| :------------- | :------------------- | :--------------------- |
| Image editor   | Gimp                 | `gimp`                 |
| Screenshots    | GNOME Screenshots\*  | `gnome-screenshot`     |
| Sound recorder | GNOME Sound recorder | `gnome-sound-recorder` |

#### System admin

| Usage           | App                         | package name           |
| :-------------- | :-------------------------- | :--------------------- |
| Archive manager | GNOME Disk Usage analyzer\* | `baobab`               |
| System monitor  | GNOME System Monitor\*      | `gnome-system-monitor` |
| Log viewer      | GNOME logs\*                | `gnome-logs`           |
| System Info     | screenfetch                 | `screenfetch`          |
| Wifi scanner    | LinSSID                     | `linssid`              |

# Ergodox EZ Keyboard flasher

Reference : [Wally Linux install](https://github.com/zsa/wally/wiki/Linux-install)

```shell
yay -S gtk3 webkit2gtk libusb
```

## Configure udev rules

```shell
sudo vim /etc/udev/rules.d/50-wally.rules
```

```shell
# Teensy rules for the Ergodox EZ Original / Shine / Glow
ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789B]?", ENV{ID_MM_DEVICE_IGNORE}="1"
ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789A]?", ENV{MTP_NO_PROBE}="1"
SUBSYSTEMS=="usb", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789ABCD]?", MODE:="0666"
KERNEL=="ttyACM*", ATTRS{idVendor}=="16c0", ATTRS{idProduct}=="04[789B]?", MODE:="0666"

# STM32 rules for the Planck EZ Standard / Glow
SUBSYSTEMS=="usb", ATTRS{idVendor}=="0483", ATTRS{idProduct}=="df11", \
    MODE:="0666", \
    SYMLINK+="stm32_dfu"
```

## Install Wally (the keyboard flasher)

Download the latest version [here](https://configure.ergodox-ez.com/wally/linux), and make it executable `chmod +x`

# i3-wm [Exploration, nothing finished]

## Nice themes

https://www.reddit.com/r/unixporn/comments/ddjfct/i3_happy_spooktober/

https://www.reddit.com/r/unixporn/comments/dcnqw8/bspwm_plain_and_simple/

https://www.reddit.com/r/unixporn/comments/dcdjxw/bspwm_molokai/

https://bbs.archlinux.org/viewtopic.php?pid=1660988#p1660988
https://github.com/Neilana/myConfigs_laptop

- nice status bar
- nice automn colour scheme

https://www.reddit.com/r/unixporn/comments/5l930l/i3_my_second_arch_rice/

- desk icon + nice status bar

Greenleaf theme
https://github.com/Neilana/dotfiles_desktop_green

## Tutorials

- detailed i3 setup with explanations and source : https://confluence.jaytaala.com/display/TKB/My+Manjaro+i3+setup

## Modules

### App launcher / window switcher

- rofi : https://github.com/davatorium/rofi

### Status bars

- py3status
- Polybar
- i3blocks

#### Sound in status bar

- PNMixer : https://github.com/nicklan/pnmixer
- volumicon : https://github.com/Maato/volumeicon
- i3-volume : https://github.com/hastinbe/i3-volume

#### Wifi in status bar

- nm-applet : http://manpages.ubuntu.com/manpages/trusty/man1/nm-applet.1.html
- nm-tui (curses based)

### Notifications

- Dunst : https://github.com/dunst-project/dunst

### Monitoring

- Conky : https://github.com/brndnmtthws/conky

### Lock screen

- i3 lock (bundles with i3)

### Power management

- use systemd : https://www.freedesktop.org/software/systemd/man/logind.conf.html
