## ![SSH icon2][ssh icon2] SSH

Connect to a computer using ssh:
> systemctl start/enable sshd "ssh daemon"
> Use arp -a to look for possible pc's to connect to.  
```
ssh user@ip_or_alias
```

Create the [key](https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh)

```bash
ssh-keygen -t rsa -b 2048 -C "some name"
```

[Open the program that holds private keys and then add the key](https://stackoverflow.com/questions/17846529/could-not-open-a-connection-to-your-authentication-agent)  
_Tip:_ Do not add the .pub (public key)

```bash
eval `ssh-agent -s`
ssh-add KEYFILE
```

List [remotes](https://help.github.jp/enterprise/2.11/user/articles/changing-a-remote-s-url/) to see their protocol

```bash
git remote -v
```

Change from Https to SSH

```bash
git remote set-url origin git@github.com:cuberhaus/dotfiles.git
```

Change from SSH to Https

```bash
git remote set-url origin https://github.com/cuberhaus/dotfiles.git
```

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
