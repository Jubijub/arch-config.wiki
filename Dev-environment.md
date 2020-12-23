# Introduction

The goal is to reach a fully development environment including code editors, IDEs  and main dev libraries.

# Yubikey

**FIXME** : this section covers how to use the U2F mode (touching the key when required for 2FA), but no fancy things such as gpg key storage, etc... Maybe later.

## Reference

* [GitHub Yubikey guide](https://github.com/drduh/YubiKey-Guide)
* [Linode 2FA Yubikey guide](https://www.linode.com/docs/security/authentication/how-to-use-yubikey-for-two-factor-ssh-authentication/)
* [GPG/SSH with Yubikey 5](https://zeos.ca/post/2018/gpg-yubikey5/) : updated version of the two guides below, for Yubikey 5
* [gnuPG with Yubikey guide](https://github.com/drduh/YubiKey-Guide) - Super long and comprehensive guide
* [Ageis guide](https://gist.github.com/ageis/5b095b50b9ae6b0aa9bf) - other good article covering all the cases
* [PGP and SSH key on a Yubikey Neo](https://www.esev.com/blog/post/2015-01-pgp-ssh-key-on-yubikey-neo/) - from 2015, complete view of the process

## Enable U2F mode
This enables Chrome and other apps to access key touches for 2FA.

### Reference

* [Yubico U2F with Linux guide](https://support.yubico.com/support/solutions/articles/15000006449-using-your-u2f-yubikey-with-linux)

## U2F configuration

```shell
cd /etc/udev/rules.d/
curl -L https://raw.githubusercontent.com/Yubico/libu2f-host/master/70-u2f.rules -O
```

* Restart for it to take effect

## Install required packages

```shell
yay –S yubico-pam yubikey-manager yubikey-manager-qt yubikey-personalization yubikey-personalization-gui   #installs PAM module + ykman client/GUI + personalization GUI)
yay - S acsccid                         #enables python to recognize the USB key)
```

## Configure the services

```shell
sudo systemctl enable pcscd.service
sudo systemctl start pcscd.service
```

## Create user-key mapping file

 * touch your key while plugged : it will output its OTP in the terminal

```shell
sudo vim /etc/yubikey_mappings
```

 * Edit the file as follows :

```shell
[User]:[12 first characters of Yubikey OTP]
```

## Configure PAM module

```shell
sudo vim /etc/pam.d/sshd
```

* Add to the file :

```shell  
auth sufficient pam_yubico.so id=[Your API Client ID] authfile=/etc/yubikey_mappings
```

# Java

## Reference

* [ArchLinux Wiki on OpenJDK](https://wiki.archlinux.org/index.php/java#OpenJDK) to get the package name for the latest version of openjdk JDK.

## Install

```shell
yay -S jdk-openjdk
```

# Python

## Base python

```shell
yay -S python
```

## Anaconda

* Download anaconda from the site
* `bash Anaconda3-x.y.z-Linux-x86_64.sh`
  * Accept the install path as /home/<user>/anaconda3
* Add Anaconda to `$PATH` : `/usr/local/anaconda/bin`

# Jetbrains Toolbox

```shell
yay –S jetbrains-toolbox
```

# CUDA

## Reference

* [nVidia CUDA on Linux installation guide](https://docs.nvidia.com/cuda/cuda-installation-guide-linux/index.html)

## Installation

```shell
yay –S cuda
```

## Configure CUDA

* Edit shell config
* Add to `$PATH` : `/opt/cuda/bin`
* Add to `.zshenv` : `export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/opt/cuda/lib64`

## Install samples

### Reference
[nVidia CUDA Sample guide - Getting samples on Linux](https://docs.nvidia.com/cuda/cuda-samples/index.html#getting-samples-on-linux)

```shell
mkdir –p ~/Projects/cuda-samples
mv -R /opt/cuda/samples ~/Projects/cuda_samples
cd ~/Projects/cuda_samples/samples/1_Utilities/deviceQuery
vim Makefile
```

* Edit the path by changing `CUDA_PATH=/opt/cuda/`. This is required because the path is hardcoded in the Makefiles, and this is not the path Arch installer uses.

```shell
make                #should run with no issues
./deviceQuery       #should output data about the GPUs
```

# SSH

## Reference

* [SSH.com ssh-keygen guide](https://www.ssh.com/ssh/keygen/)
* [Risan Bagja Pradana's article on Medium : Upgrade your SSH key to Ed25519](https://medium.com/risan/upgrade-your-ssh-key-to-ed25519-c6e8d60d3c54)
* [Gert 'g3rt'van Dijk blog article 'Upgrade your SSH keys'](https://blog.g3rt.nl/upgrade-your-ssh-keys.html)

**Which SSH key algorithm to chose ?**

| Algorith              | Advisable strength (09.2019)  | Recommended                        |
| :---                  | ---:                          | :---                               |
|rsa                    |4096                           | Yes, most compatible               |
|dsa                    |Deprecated                     | Deprecated                         |
|dsa                    |521                            | No                                 |
|ed25519                |n/a                            | Yes, likely the strongest          |

## Install SSH

I generate a new key for each machine, and every time I reinstall.

```shell
yay -S openssh
ssh-keygen -o -a 100 -t ed25519 -f ~/.ssh/id_ed25519 -C "<your email>"    # Generate a new key for the machine
```

* Save the passphrase in your password manager
* Add the key to Gitlab / GitHub

## ssh-agent

See below GnuPG agent.

# GnuPG
This setup uses `gpg-agent` both for GPG keys and SSH keys.
The GnuPG uses a 4096 RSA/DSA key, and a separate ed25519 key for SSH. It doesn’t use a sign-only key as part of the GPG master key.

## Reference

* [General GPG usage](https://www.digitalocean.com/community/tutorials/how-to-use-gpg-to-encrypt-and-sign-messages)
* [Add a GPG key to Gitlab](https://docs.gitlab.com/ee/user/project/repository/gpg_signed_commits/#adding-a-gpg-key-to-your-account)
* [Use GPG agent with a foreign SSH key](https://eklitzke.org/using-gpg-agent-effectively)

**Alternative** : using a GPG subkey as the SSH key (not used in this guide)

* [incenp.org article on using an OpenPGP key as an SSH key](https://incenp.org/notes/2015/gnupg-for-ssh-authentication.html)
* [opensource.com article on how to eliminate SSH keys and use a GnuPG subkey instead](https://opensource.com/article/19/4/gpg-subkeys-ssh)

**Alternative** : FIXME : using a Yubikey to store the key (not explored)

## Install GnuPG

```shell
yay -S gnupg
```

## First time configuration

### Generate a new key

```shell
gpg --full-gen-key
```

* Algorithm : `1 RSA and DSA`
* Keysize : `4096`
* Expire in : `1y` (one year)
* Is this correct ? `y`
* Identity
  * Real name : `<name>`
  * eMail address : `<email>`
  * Comments : `none`
* Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? `O`
* Enter the passphrase and save it in your password manager

* If you want to add a second email address to this key

```shell
gpg --edit-key <email>
```

* `adduid`
* Real name : `<name>`
* eMail address : `<email2>` 
* Comments : `none` or URL
Change (N)ame, (C)omment, (E)mail or (O)kay/(Q)uit? `O`
* `save`

### Generate a revocation certificate and backups

#### Reference

* [Mike 'msol'Solomon article on how to backup your gpg key](https://msol.io/blog/tech/back-up-your-pgp-keys-with-gpg/)

```shell
cd ~/.gnupg
gpg --armor --gen-revoke <email> > pgp-revocation.asc
```

* Reason : `1` (Key has been compromised)
* Description : `none`
* Is this okay ? `y`

```shell
chmod 600 pgp-revocation.asc
gpg --armor --export > pgp-public-keys.asc
gpg --armor --export-secret-keys > pgp-private-keys.asc
gpg --export-ownertrust > pgp-ownertrust.asc
```

* Backup those somewhere (I use Google drive, because I trust Google security team more than myself)


### Export the public key

```shell
gpg --list-secret-keys --keyid-format LONG <email>
```

* Copy the keyname after `sec rsa4096/<the key ID> <date> [SC][expires : <date>]`

```shell
gpg --armor --export <the key ID>
```

* Upload the GnuPG public key to Github / Gitlab

## Configure gpg-agent

### Configuration files

* list all available implementations of `pinentry`

```shell
pacman -Ql pinentry | grep /usr/bin/            #lists available pinentry-program

#On my system : 
#pinentry /usr/bin/pinentry-curses              #the one I use : ugly looking, but does the job
#pinentry /usr/bin/pinentry-emacs
#pinentry /usr/bin/pinentry-gnome3              #WARNING : never managed to get it work with my key
#pinentry /usr/bin/pinentry-gtk-2
#pinentry /usr/bin/pinentry-qt
#pinentry /usr/bin/pinentry-tty
```

```shell
vim ~/.gnupg/gpg-agent.conf 
```

* Edit the file as follows :

```shell
max-cache-ttl           60480000
default-cache-ttl       60480000
max-cache-ttl-ssh       60480000
default-cache-ttl-ssh   60480000
pinentry-program        /usr/bin/pinentry-curses
enable-ssh-support
supervised
```

* Configure `pam_environment`

```shell
vim ~/.pam_environment
```

* Edit the `pam_environment` as follows :

```shell
GSM_SKIP_SSH_AGENT_WORKAROUND	DEFAULT=1                                          #Prevent GNOME <3.24 keyring from overwriting SSH_AUTH_SOCK
SSH_AGENT_PID                   DEFAULT=
SSH_AUTH_SOCK	                DEFAULT="${XDG_RUNTIME_DIR}/gnupg/S.gpg-agent.ssh" #says we will use gpg-agent implementation (not keyring, not ssh-agent)
```

* Configure GnuPG to use gpg-agent

```shell
vim ~/.gnupg/gpg.conf
```

* Edit the file as follows :

```shell
use-agent
```

### Configure gpg-agent for PGP and SSH

#### Prevent GNOME keyring ssh-agent from starting

```shell
mkdir ~/.config/autostart
cp /etc/xdg/autostart/gnome-keyring-ssh.desktop ~/.config/autostart/ &&
echo 'Hidden=true' >> ~/.config/autostart/gnome-keyring-ssh.desktop
```

#### Make ssh-agent load at startup

* DO ONLY IF you need to purge the old gpg-agent service config, eg if you are migrating from ssh-agent to gpg-agent

```shell
rm ~/.config/systemd/user/default.target.wants/gpg-agent.service 
mkdir -p ~/.config/systemd/user
cd /usr/share/doc/gnupg/examples/systemd-user
cp *.{socket,service} ~/.config/systemd/user
systemctl --user daemon-reload
systemctl --user enable *.socket
systemctl --user start *.socket
```

* RESTART!
* Add the SSH key to gpg-agent

```shell
ssh-add ~/.ssh/id_ed25519
```

#### Remove the SSH key from gpg-agent (cleanup)

You may use this for cleanup purposes, or to reset your configuration if something goes wrong.

```shell
vim ~/.gnupg/sshcontrol
```

* Note the fingerprint of the key (uncommented line under the MD5 and SHA256 fingerprints)

```shell
# Ed25519 key added on: yyyy-mm-dd HH:mm:ss
# Fingerprints:  MD5:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
#                SHA256:xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx 0
```

* Remove the group of lines

```shell
cd ~/.gnupg/private-keys-v1.d
```

* Remove the key with the name `xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx` (as found above)

### Verify `gpg-agent` setup

```shell
echo $SSH_AUTH_SOCK             #should display /run/user/1000/gnupg/S.gpg-agent.ssh and nothing with keyring in the name
```

```shell
ssh-add -l                      # shoud dipslay ssh-ed25519 <key fingerprint> <email>
```

```shell
cat ~/.gnupg/sshcontrol
```

* should display something like :

```shell
# Ed25519 key added on: <date>
# Fingerprints:  MD5:<hash>
#                SHA256:<hash>
<another fingerprint>
```

* Remove ssh-agent configuration (if it existed)
* Remove the line `SSH_AUTH_SOCK DEFAULT="${XDG_RUNTIME_DIR}/ssh-agent.socket"` from `~./pam_environment`
* `systemctl --user disable ssh-agent.service`

## Associate GnuPG with Git

```shell
gpg --list-secret-keys --keyid-format LONG <email>
```

* Copy the key name after `sec rsa4096/<the key ID>`

```shell
git config --global user.signingkey <the key ID>
git config --global commit.gpgsign true             #avoids having to specify -S flag at every commit)
```

## Restore keys on a newly installed computer

### Download the keys

* Download the public key, private key and ownertrust from Google Drive

```shell
cd ~/Downloads
unzip  drive-download-20yymmddxxxxxxxxxx-00x.zip  
```

### Restore backups

#### Reference

* [Mike 'msol'Solomon article on how to backup your gpg key](https://msol.io/blog/tech/back-up-your-pgp-keys-with-gpg/)

```shell
gpg --import pgp-public-keys.asc
gpg --import pgp-private-keys.asc
gpg --import-ownertrust pgp-ownertrust.asc
```

* Verify that the key is well imported
  
```shell
gpg --list-secret-keys --keyid-format LONG <email>
```

### Restore config dotfiles

#### ~/.gnupg/gpg-agent.conf

```shell
cd ~/.gnupg
curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/gpg-ssh/gpg-agent.conf" -O
```

#### ~/.gnupg/gpg.conf

```shell
cd ~/.gnupg
curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/gpg-ssh/gpg.conf" -O
```

#### ~/.pam_environment

```shell
cd ~
curl -L "https://gitlab.com/Jubijub/linux-config-files/raw/master/dotfiles/gpg-ssh/.pam_environment" -O
```

#### Revoke the key using a certificate

##### Reference

* [Mike 'msol'Solomon article on how to backup your gpg key](https://msol.io/blog/tech/back-up-your-pgp-keys-with-gpg/)

```shell
gpg --import pgp-revocation.asc
```

# Docker

## Enable VSsysCall emulation

```shell
sudo vim /boot/loader/entries/arch.conf
```

* Add to options line `vsyscall=emulate`

## Install

```shell
yay –S docker
sudo systemctl start docker.service
sudo systemctl enable docker.service
```
