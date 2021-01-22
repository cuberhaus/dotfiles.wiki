## ![GNU icon][gnu icon] Stow

Adding files to stow symlink:

1.  Create files with the same name of those we want to add to the repo
    (_in ~/dotfiles/dotfiles_)

    ```bash
    mkdir folder_structure_that_contains_the_file     # skip if it's inside ~/
    touch file_name
    ```

2.  Move files with the same name than those we created with "touch" to our dotfiles folder replacing our "touch" files and create links that replace mgces from the home directory

    ```bash
    stow --adopt -nvt ~ dotfiles/

    ```

Flags:

- -n Do nothing, just to see the effects of the command beforehand
- -v Verbose
- -t Target folder where links will be created "~"
- --adopt Moves the existing files to the -d "destination" folder, without it, just links will be created

Cloning the repo and creating symlinks to the files

Steps:

```bash
cd ~
mkdir dotfiles
cd dotfiles
git clone https://github.com/Pol-Gil/ArchDotfiles
stow -nvt ~ dotfiles/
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
