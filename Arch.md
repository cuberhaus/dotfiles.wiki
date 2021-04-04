# ![Arch icon][arch_icon] Arch

## Arch Install

### To do:
- Give your user privileges
> Video makes backlight work and wheel gives you sudo privileges.

```bash
usermod -a -G video pol
usermod -a -G wheel pol
usermod -a -G input pol
```
- Activate [REISUB](https://forum.manjaro.org/t/howto-reboot-turn-off-your-frozen-computer-reisub-reisuo/3855) for safe reboots if computer freezes.

#### Rclone
Configure rclone with
```
rclone config
```
Then clone from drive:
```
rclonepull
```

#### Bluetooth

- [Auto power-on](https://wiki.archlinux.org/index.php/Bluetooth#Auto_power-on_after_boot) after boot
    ```
    /etc/bluetooth/main.conf

    [Policy]
    AutoEnable=true
    ```

By default, your Bluetooth adapter will not power on after boot.
- [Setting up auto connection](https://wiki.archlinux.org/index.php/Bluetooth_headset#Setting_up_auto_connection)
    ```
    /etc/pulse/default.pa

    ### Automatically switch to newly-connected devices
    load-module module-switch-on-connect
    ```

##### Trust
Make sure that your bluetooth audio device is trusted, otherwise repeated pairing will fail.

### Video Card
Configure nvidia nvidia-xconfig.

### LightDM permissions "Wallpaper error"
Wallpaper error when background is set in desktop, it will also be used by LightDM unless the picture isn't coming from /usr/share/backgrounds.

### Connect to upclink VPN
```bash
f5fpc -s -x -t https://upclink.upc.edu
f5fpc --stop
```

### How to format USB
Format as [exFAT](https://www.howtogeek.com/73178/what-file-system-should-i-use-for-my-usb-drive/#:~:text=File%20systems%20are%20the%20sort,run%20into%20others%20on%20occasion.) for most compatibility with every OS and over 4GB files compatible.

### Swap escape and caps

View file:
```
vim /etc/X11/xorg.conf.d/00-keyboard.conf
```

See mappings for [xkb](https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration#Frequently_used_XKB_options):
```bash
setxkbmap -print -verbose 10
```

Swap caps [spanish keyboard](https://man.archlinux.org/man/xkeyboard-config.7) with [localectl](https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration#Using_localectl):
```bash
localectl --no-convert set-x11-keymap es pc104 cat caps:swapescape
localectl --no-convert set-x11-keymap es pc105 "" caps:swapescape
```

With [linux systemd options](https://wiki.archlinux.org/index.php/Linux_console/Keyboard_configuration) (xbd) or [xorg](https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration) (xkb)

USE ONLY WITH US KEYBOARD  
altgr to type á
```
setxkbmap -rules evdev -model evdev -layout us -variant altgr-intl
```
### Discord fix long calls
Modify .desktop discord file:
```
Exec=/usr/bin/discord --no-sandbox
```

## Application shortcut location
https://wiki.archlinux.org/index.php/Desktop_entries

/usr/share/applications

/home/$USER/.local/share/applications
## Usage

### Bluetooth
To use microphone on bluetooth headset swap from A2DP profile in bluetooth manager or pavucontrol to HSP/HFP
https://wiki.archlinux.org/index.php/Bluetooth_headset
https://bbs.archlinux.org/viewtopic.php?id=116895
https://www.philips.co.in/c-f/XC000008687/what-is-a-bluetooth-profile-hsp,-hsp,-a2dp,-avrcp
### Pacman

Print all environment variables:

```bash
env
```

Remove a package and its _dependancies_:

```bash
sudo pacman -Rs
```

Remove all **orphan** packages:

```bash
pacman -Rns $(pacman -Qtdq)
```

List all AUR packages:

```bash
pacman -Qm
```

List installed packages

```bash
pacman -Qqe > pkglist.txt
```

Remove cache:

```bash
yay -Sc
```

Identify which package owns a file

```bash
pacman -Qo /path/to/file
```

[Pacman failed to commit transaction:](https://forum.manjaro.org/t/update-or-package-installation-returns-failed-to-commit-transaction-conflicting-files-filename-exists-in-filesystem/3598)

```bash
sudo pacman -S $PACKAGE --overwrite '*'
```
#### Flags
- [--needed](https://superuser.com/questions/568967/prevent-pacman-from-reinstalling-packages-that-were-already-installed): prevent pacman from reinstalling packages that were already installed

### Usb

Remove Usb safely:

_Option 1_:

```bash
sync
umount /dev/sdX
```

_Option 2_:

```bash
udisksctl unmount -b /dev/sdXY
udisksctl power-off -b /dev/sdX
```

### Usefull commands
See who is connected to your computer:

> ":0" if its yourself and different ip if its an outsider
```
who
```
Check who is connected to the same router
```
arp
```
See [Default gateway](https://en.wikipedia.org/wiki/Default_gateway)
```
route
```
Print PATH:

```bash
path
```

Print environment variables:

```bash
printenv
```

Print out installed packages by [Homebrew][brew page]:

```bash
brew leaves
```

Find out class of an app:

```bash
xprop
```

View resources usage:

```bash
htop
```

View disk usage:

```bash
ncdu
```

Show all attached devices:

```bash
lsblk
```

To copy files from one place to another place:

```bash
dd
```

Show swap memory:

```bash
swapon --show
```

Gives information about a disk:

```bash
fdisk -l /dev/sdx
```

List blocks with label and [UUID](https://wiki.archlinux.org/index.php/Persistent_block_device_naming)

```bash
lsblk -f
```

List currently running services:

```bash
systemctl --type=service
```

Show systemd Journal:

```bash
journalctl
```

Change user owner of a file:

```bash
chown $user $file
```

Change group of a file:

```bash
chgrp $group $file
```

### Disk Partition

Use cfdisk instead of fdisk

```bash
cfdisk
```

### Pacstrap

```bash
pacstrap /mnt base linux linux-firmware man-db man-pages texinfo vim sudo
```

### GPG keys

Install a [key](https://www.reddit.com/r/linuxquestions/comments/9fxddu/please_help_me_resolve_aur_signing_key_issue/)

```bash
gpg --keyserver hkp://pgp.mit.edu:80 --recv-keys CB9387521E1EE0127DA804843FDBB55084CC5D84
```

- hkp://pgp.mit.edu:80
- hkps://pgp.mit.edu
- hkps://keyserver.ubuntu.com
- hkp://p80.pool.sks-keyservers.net:80

### Jobs

View all background jobs

```bash
jobs
```

Take a job from the background to the foreground

> Takes job number 1 to the foreground

```bash
fg %1
```

Kill a specific job

> Kills job number 2

```bash
kill %2
```

Pressing ‘CTRL+Z’ will suspend the current foreground job.

Making a command execute in background when suspended

```bash
bg %1
```
### Bash
brace expansion:
```
mkdir Teoria\ {1..4}
```
Result: creates folders named Teoria 1, Teoria 2, Teoria 3, Teoria 4

[rclone_icon]: https://i.imgur.com/2S75O8C.png?1
[ssh icon2]: https://i.imgur.com/RY2Xk5O.png?1
[ssh icon]: https://i.imgur.com/Jtz8Dma.png?1
[gnu icon]: https://i.imgur.com/dc4F2u2.png?1
[windows 10 icon]: https://i.imgur.com/b3co2Zl.png
[ova]: https://wikis.utexas.edu/display/MSBTech/Installing+OVA+files+using+VirtualBox#:~:text=An%20OVA%20file%20is%20an,have%20installed%20on%20your%20computer.
[brew page]: https://brew.sh/
[manjaro_icon]: https://i.imgur.com/rfuvfYo.png
[arch_icon]: https://upload.wikimedia.org/wikipedia/commons/a/a5/Archlinux-icon-crystal-64.svg
[ubuntu_icon]: https://i.imgur.com/EX9n2Ib.png?1
[macos_icon]: https://i.imgur.com/olG7ewE.png?1
[gentoo_icon]: https://i.imgur.com/cKReKS2.png
[only commit]: https://stackoverflow.com/questions/9683279/make-the-current-commit-the-only-initial-commit-in-a-git-repository
