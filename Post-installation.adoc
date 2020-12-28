# Post-installation

This part follows closely the [Arch wiki Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide), and covers the parts called _Post installation_ (i.e [General recommendations](https://wiki.archlinux.org/index.php/General_recommendations)) in the wiki.

The goal is to reach a working command line environment. Desktop environment installation will be covered in another page.

## ![Latptop](uploads/d044b9ce9f693f4c7b985186207bf479/Latptop.PNG) Connect to the wifi (command line)

```shell
ping -c 3 www.google.com                                #this should fail as the wifi is off
nmcli dev wifi connect <SSID> password “<password>”     #replace <SSID> and <password>
ping -c 3 www.google.com                                #this should succeed
```

## Install Zsh

I use Zsh as an alternative to Bash, due to its amazing completion capabilities, and the superb command line theme Powerlevel9k.

**note** : configuration is shown for information only. If you use my `.zshenv` and `.zshrc` files, all the plugins will be configured already.

### Install Zsh package and extensions

```shell
sudo pacman -S zsh zsh-completions zsh-theme-powerlevel9k zsh-fast-syntax-highlighting-git zsh-autosuggestions fzf
```

### Install LS_COLORS

#### Reference

[https://github.com/trapd00r/LS_COLORS]

#### Install LS_COLORS from Github

```shell
curl -L https://raw.githubusercontent.com/trapd00r/LS_COLORS/master/LS_COLORS > ~/.LS_COLORS
```

#### Install Docker completion

```shell
mkdir -p ~/.zsh/completion 
curl -L https://raw.githubusercontent.com/docker/cli/master/contrib/completion/zsh/_docker > ~/.zsh/completion/_docker  
```

### Configure Syntax highlighting

#### Reference
[https://github.com/zdharma/fast-syntax-highlighting]

```shell
source /usr/share/zsh/plugins/fast-syntax-highlighting/fast-syntax-highlighting.plugin.zsh
fast-theme free
```

### Configure Fish-like auto-suggestions

#### Reference
[https://github.com/zsh-users/zsh-autosuggestions]

```shell
source /usr/share/zsh/plugins/zsh-autosuggestions/zsh-autosuggestions.plugin.zsh 
```

### Configure fzf

#### Reference
[https://github.com/junegunn/fzf]

Add to `.zshrc`
```shell
#fzf
source /usr/share/fzf/key-bindings.zsh
source /usr/share/fzf/completion.zsh
```

Add to `.zshenv`
```shell
export FZF_DEFAULT_OPTS='--height 20% --border'
```

### Configure zsh

```shell
curl -L https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/.zshenv > ~/.zshenv
curl -L https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/.zshrc > ~/.zshrc
source ~/.zshenv
source ~/.zshrc
```

**FIXME** : the command line will look a bit strange, as the font is not patched with the right glyphs. I never fixed that as I don’t use the vconsole that often.
Fixing it requires finding a vconsole font with Nerd patches applied.

**FIXME** : investigate [exa](https://the.exa.website/) as an ls replacement

**FIXME** : investigate [bat](https://github.com/sharkdp/bat) as a cat replacement

## ![Workstation](uploads/2f70c08e91e38e043ea322b164e9d77b/Workstation.PNG) Install nvidia drivers

```shell
sudo pacman -S linux-headers
sudo pacman -S nvidia-dkms libglvnd nvidia-utils opencl-nvidia nvidia-settings
sudo vim /etc/mkinitcpio.conf
```

* Edit the MODULES line

```shell
MODULES=(nvidia nvidia_modeset nvidia_uvm nvidia_drm)
```

```shell
sudo vim /boot/loader/entries/arch.conf
```

* Add to options line

```shell
nvidia-drm.modeset=1
```

### Use my nvidia.hooks

```shell
cd /etc/pacman.d/hooks
sudo curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/hooks/nvidia.hook" -O
```

### Manual edit of the nvidia.hooks

```shell
sudo vim /etc/pacman.d/hooks/nvidia.hook
```

* Insert :

```shell
[Trigger]
Operation=Install
Operation=Upgrade
Operation=Remove
Type=Package
Target=nvidia-dkms

[Action]
Depends=mkinitcpio
When=PostTransaction
Exec=/usr/bin/mkinitcpio -P
```

```shell
sudo reboot
```

* After reboot, launch `nvidia-smi` to test if all cards are detected

### Enabling persistence daemon for CUDA

```shell
sudo systemctl enable nvidia-persistenced.service
```

## Configure Linux LTS

**Note** : only do this on a laptop if you have extended the size of Windows EFI partition. 2 kernels take ~116MiB, which won't fit on the standard 100MiB size.

The goal here is to have a backup kernel (using the LTS version) in case a kernel update creates any issues.

```shell
sudo pacman -S linux-lts linux-lts-headers
cd /boot/loader/entries
sudo cp arch.conf arch-lts.conf

sudo vim arch-lts.conf
```

* Modify the file as follows, paying attention to the "-lts" suffixes

```shell
title Archlinux LTS
linux vmlinuz-linux-lts
initrd /intel-ucode.img
initrd /initramfs-linux-lts.img
options root=PARTUUID=xxxxxxxxxxxx rw nvidia-drm.modeset=1    #this line is the same for both kernels. Don't modify the xxxxxxxx part
```

```shell
cd ..                       #(goes to /boot/loader)
sudo vim loader.conf        #this option will provide options at boottime
```

* Modify the file as follows :

```shell
timeout 3 (uncomment this line)
console-mode keep
#default xxxxxxxxxxxx       #comment this line
default arch
```

```shell
sudo bootctl update

```

## Optimize compilation speed

```shell
sudo pacman -S ccache
sudo vim /etc/makepkg.conf
```

* Search for MAKEFLAGS
  * Uncomment the line `MAKEFLAGS="-j8 -l8"` 
* Search for BUILDENV line
  * Remove the exclamation mark on `ccache`

## Install and configure Git

### Install Git

```shell
sudo pacman -S git
```

### Configure Git

```shell
git config --global user.name "<name>"      #put your desired <name>
git config --global user.email "<email>"    #put your <email>
```

## Install and configure Yay

I use Yay as my AUR helper of choice as it is a maintained successor of Yaourt.

### Install Yay

```shell
cd ~
mkdir Downloads
cd Downloads
git clone https://aur.archlinux.org/yay.git
cd yay
less PKGBUILD                               #check everything is OK
makepkg –si
```

### Enable colored output

```shell
sudo vim /etc/pacman.conf
#Uncomment the line Color
```

### Enable package version comparison mode aka "combinedupgrade"

**WARNING** : when using yay under this mode, NEVER reject a package install or this could leave your system in a [partially updated mode](https://wiki.archlinux.org/index.php/System_maintenance#Partial_upgrades_are_unsupported). You can see [the yay commit](https://github.com/Jguer/yay/commit/3bdb534) that enabled a safe mode by disabling combined updates. However doing so also removed the version comparison feature that was so useful.

```shell
yay --combinedupgrade --save        #this turns on and save combinedupgrade, allowing to see version differences during a yay system update
```

## Install `reflector` to manage `/etc/pacmand.d/mirrorlist` automatically

### Reference

[https://wiki.archlinux.org/index.php/Reflector]

### Install reflector

```shell
yay -S reflector
```

#### Configure reflector (run once)

```shell
sudo reflector --country France --country "United Kingdom" --age 24 --protocol https --sort rate --verbose --save /etc/pacman.d/mirrorlist
# this will fetch the latest servers from FR and UK, and speed rank them, then write the result to mirrorlist
```

#### Create a hook to run selector after each mirrorlist package update

##### Using my mirrorupgrade.hook

```shell
cd /etc/pacman.d/hooks
sudo curl -L -O "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/hooks/mirrorupgrade.hook"
```

##### Manual edit of mirrorupgrade.hook

```shell
sudo vim /etc/pacman.d/hooks/mirrorupgrade.hook ca
```

* Edit the file so that it contains :

```shell
[Trigger]
Operation = Upgrade
Type = Package
Target = pacman-mirrorlist

[Action]
Description = Updating pacman-mirrorlist with reflector and removing pacnew...
When = PostTransaction
Depends = reflector
Exec = /bin/sh -c "reflector --country France --country 'United Kingdom' --age 24 --protocol https --sort rate --verbose --save /etc/pacman.d/mirrorlist;  
rm -f /etc/pacman.d/mirrorlist.pacnew"
```

## Configure Google DNS

```shell
yay -S openresolv dnsutils
sudo vim /etc/resolvconf.conf
```

* Edit name_servers line so that it contains

```shell
name_servers="8.8.8.8 8.8.4.4 2001:4860:4860::8888 2001:4860:4860::8844"
```

```shell
sudo vim /etc/NetworkManager/conf.d/rc-manager.conf
```

* Add to the file /etc/NetworkManager/conf.d/rc-manager.conf

```shell
[main]              #(warning : this is case sensitive)
rc-manager=resolvconf
```

```shell
sudo resolvconf -u  
sudo systemctl restart NetworkManager.service  
vim /etc/resolv.conf
```

* Verify the file looks like this

```shell
#Generated by resolvconf
search home nameserver 8.8.8.8
nameserver 8.8.4.4
nameserver 2001:4860:4860::8888
nameserver 2001:4860:4860::8844
nameserver 192.168.1.254
```

```shell
dig www.google.com
#Verify which server is used (look for line :: SERVER: 8.8.8.8 )
dig -6 www.google.com
#Verify which server is used (look for line :: SERVER 2001:4860:4860::8888 )
```