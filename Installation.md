# Pre-installation

This part follows closely the [Arch wiki Installation Guide](https://wiki.archlinux.org/index.php/Installation_guide), and covers the parts called _Installation_ [link](https://wiki.archlinux.org/index.php/Installation_guide#Installation) and _Configure the system_ [link](https://wiki.archlinux.org/index.php/Installation_guide#Configure_the_system) in the wiki.

The goal is to reach a bare Archlinux install booting from the computer hard drive.

## Update pacman mirror list

My approach is to use the mirrorlist service to fetch a fresh list of mirrors, relevant for my location. Replace GB and FR by the country codes relevant to you.

```shell
cd /etc/pacman.d
sudo curl -l "https://www.archlinux.org/mirrorlist/?country=GB&country=FR&protocol=https&ip_version=4&ip_version=6" -o mirrorlist
```

* edit the `mirrorlist` and uncomment the lines (remove the `#`)

## Install the base packages


```shell
pacstrap /mnt base base-devel dosfstools e2fsprogs linux linux-firmware man-db man-pages vim which zsh
```

* `dosfstools` : userspace utilities for managing vfat (for /boot)
* `e2fsprogs` : userspace utilities for managing ext4
* `linux` : the standard kernel
* `linux-firmware` : binary firmwares likely required by some of your hardware to run (wifi, graphic cards)
* `man-db` : man pages database and tools
* `man-pages` : actual man pages
* `vim` : a text-editor. I kid you not.
* `which` : executable path locator
* `zsh` : the Zsh shell

Why so many things ?
In order to cater for container installs (that aim to be lightweight), Arch [took the decision](https://www.archlinux.org/news/base-group-replaced-by-mandatory-base-package-manual-intervention-required/) to remove a lot of package from `base`. The above reflects the latest [discussions and recommendations](https://wiki.archlinux.org/index.php/Talk:Installation_guide) on the Arch Wiki.

## Configure fstab for partition auto-mounting

```shell
genfstab -U -p /mnt >> /mnt/etc/fstab
```

* verify that the file contains `/`, `/home`, `/boot` and `swap`

## Enter the freshly installed Arch

```shell
arch-chroot /mnt
```

## Setup locales & keymaps

Living in UK, I set my locale to en_GB, except for language where I take en_US. This is a die hard habit from the days where localisation was terrible in anything else than en_US.

```shell
cd /etc
vim /etc/locale.gen     #Uncomment en_US.UTF8 and en_GB.UTF8
locale-gen              #Regenerates the locales
sudo curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/locale.conf" -O
#(alternative) Edit /etc/locale.conf with variables https://jlk.fjfi.cvut.cz/arch/manpages/man/locale.7.en
#vim locale.conf
#    LANG=en_US.UTF-8
#    LC_ALL=fr_CH.UTF-8
#    LC_COLLATE=C
sudo echo "KEYMAP=us-acentos" >> vconsole.conf  
```

## Set local time

```shell
#timedatectl list-timezones (if you need to list available zones)
ln -sf /usr/share/zoneinfo/Europe/Zurich /etc/localtime
```

## Activate TRIM for SSDs

```shell
sudo systemctl enable fstrim.timer
```

## User management

### Set a root password

```shell
passwd
```

### Configure a normal non-root user

```shell
useradd -m -g users -G wheel,storage,power -s /bin/zsh jubi
passwd jubi
EDITOR=vim visudo
```

* uncomment the line `%wheel ALL=(ALL) ALL`

## Network configuration

### Discover network configuration

```shell
sudo pacman -S lshw
sudo lshw -C network
# Logical name gives you the network interface name
# Config: Driver gives you the driver name
```

### Verify which network device is plugged

```shell
cat /sys/class/net/<device>/carrier         #replace <device> by your device name (eg : eno1)
# outputs 1 if plugged, 0 otherwise
```

### ![Workstation](uploads/2f70c08e91e38e043ea322b164e9d77b/Workstation.PNG) Network configuration (workstation)

#### Network interfaces

This is what my Asus X570 Prime + Intel X550 cards expose.

| Name                              | Module                                                | Logical name      |
| :---                              | :---                                                  | :---              |
| Intel X550 Port 0                 | ixgbe                                                 | enp4s0f0          |
| Intel X550 Port 1                 | ixgbe                                                 | enp4s0f1          |
| Realtek RTL8111                   | r8169                                                 | enp5s0            |

#### Set hostname

```shell
echo fastlearner > /etc/hostname
sudo vim /etc/hosts             #edit with the lines below
        127.0.0.1	localhost
        ::1		    localhost
        127.0.0.1	fastlearner.localdomain	fastlearner 
```

### ![Latptop](uploads/d044b9ce9f693f4c7b985186207bf479/Latptop.PNG) Network configuration (T480s)

| Name                              | Module                                                | Logical name      |
| :---                              | :---                                                  | :---              |
| Intel 8265/8275 802.11AC          | iwlwifi                                               | wlp61s0           |
| Intel I219-LM (Gigabit ethernet)  | e1000e                                                | eno1              |

#### Set hostname

```shell
echo T480s > /etc/hostname
sudo vim /etc/hosts             #edit with the lines below
        127.0.0.1	localhost
        ::1		    localhost
        127.0.1.1	T480s.localdomain	T480s
```

### Enable DHCP

This assumes you have a router that can provide an IP address for you.

```shell
sudo pacman -Syy networkmanager
sudo systemctl enable NetworkManager.service
```

## Bootloader configuration

### Install Intel microcode

```shell
sudo pacman -S amd-ucode
```

### ![Workstation](uploads/2f70c08e91e38e043ea322b164e9d77b/Workstation.PNG) Install & configure systemd-bootctl (workstation)

```shell
bootctl install

sudo vim /boot/loader/entries/arch.conf
# Add in the empty file
    title Arch Linux
    linux vmlinuz-linux
    initrd /amd-ucode.img
    initrd /initramfs-linux.img

echo "options root=PARTUUID=$(blkid -s PARTUUID -o value /dev/nvme0n1p3) rw" >> /boot/loader/entries/arch.conf #/dev/nvme0n1p3 is your / partition
```

* Verify by doing `cat/boot/loader/entries/arch.conf` that a new line got added with a proper UUID similar to what blkid outputs (the UUID must match that of the root partition)

### ![Latptop](uploads/d044b9ce9f693f4c7b985186207bf479/Latptop.PNG) Install & configure systemd-bootctl (T480s)

```shell
bootctl install

sudo vim /boot/loader/entries/arch.conf
# Add in the empty file
    title Arch Linux
    linux vmlinuz-linux
    initrd /intel-ucode.img
    initrd /initramfs-linux.img

echo "options root=PARTUUID=$(blkid -s PARTUUID -o value /dev/nvme0n1p6) rw" >> /boot/loader/entries/arch.conf   #/dev/nvme0n1p6 is your / partition
```

* Verify by doing `cat/boot/loader/entries/arch.conf` that a new line got added with a proper UUID similar to what blkid outputs (the UUID must match that of the root partition)

### Create a hook to update the boot configuration upon `bootctl` updates

```shell
cd /etc/pacman.d/
sudo mkdir hooks
cd hooks
sudo curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/hooks/systemd-boot.hook" -O
#(alternative) sudo vim systemd-boot.hook
#   [Trigger]
#   Type = Package
#   Operation = Upgrade
#   Target = systemd
#
#   [Action]
#   Description = Updating systemd-boot
#   When = PostTransaction
#   Exec = /usr/bin/bootctl update
```

## Exit & reboot

```shell
exit
umount -R /mnt            #there should be no error
sudo reboot

```