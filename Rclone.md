## ![Rclone_icon][rclone_icon] Rclone

Make remote an exact copy of the local folder
> If you were to use copy instead of sync, it wouldn't delete extra files on the remote that are no longer needed, what we want
> in this case is for the destination to be an exact copy.

> remote = folder  
> REMOTENAME: drive:

```bash
rclone -P sync ~/.thunderbird drive:Thunderbird
rclone -P sync ~/Calibre\ Library drive:Calibre/Calibre\ Library
```

Make local folder an exact copy of the remote

> folder = remote

```bash
rclone -P sync drive:Thunderbird ~/.thunderbird
rclone -P sync drive:Calibre/Calibre\ Library ~/Calibre\ Library
```
On Windows:
```
cd $HOME
rclone sync drive:Calibre/Calibre` Library Calibre` Library -P --create-empty-src-dirs
```

Configure rclone:

```bash
rclone config
```

Quota about a remote:

```bash
rclone about drive:
```

To list remotes:

```bash
rclone listremotes
```

Look for [ changes ](https://rclone.org/commands/rclone_check/) between remote and local:
```bash
rclone check SOURCEDIRECTORY drive:DIRECTORYBEINGCOPIEDTO
```

### Flags

- -P Shows progress in real time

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
