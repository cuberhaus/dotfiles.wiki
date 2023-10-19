## ![Imgur](https://i.imgur.com/nnJ6y17.png) Git

[Go](https://git-scm.com/docs/git-checkout) back 'x' revisions back on a file:
```
git checkout HEAD~x Makefile
```
Search for a specific string changed during all history:
```
git log -S'get info' -p
```

Go back 'x' revisions back:
```
git checkout HEAD~x
```

Go back to a previous commit and uncommit it, keeping any changes done until that commit:
```
git reset --soft HEAD^
```

Add new submodule

```bash
git submodule add URL   DIRECTORY
```

Submodules info

```bash
git submodule status
```

Update all submodules:

```bash
git submodule update --recursive --remote
```

Clone newly added submodules
_See:_ [1](https://stackoverflow.com/questions/1030169/easy-way-to-pull-latest-of-all-git-submodules) and [2](https://stackoverflow.com/questions/38208748/how-do-i-clone-a-local-repo-with-submodules)

```bash
git submodule sync
git submodule update --init --recursive
```

[Move Submodule](https://stackoverflow.com/questions/4604486/how-do-i-move-an-existing-git-submodule-within-a-git-repository)

```bash
git mv old/submod new/submod
```

View submodules differences

```bash
git diff --submodule=diff
```

Download only a part of a repository:

> https://github.com/lodash/lodash/tree/master/test ➜ https://github.com/lodash/lodash/trunk/test

```bash
svn checkout https://github.com/lodash/lodash/trunk/test
```

Make the current commit the [only commit][only commit] in a git repo

```bash
git checkout --orphan newBranch
git add -A  # Add all files and commit them
git commit
git branch -D master  # Deletes the master branch
git branch -m master  # Rename the current branch to master
git push -f origin master  # Force push master branch to github
git reflog expire --all --expire=now  # remove hidden refs
git gc --aggressive --prune=all     # remove the old files
git commit -m "First commit"
git push -f origin master

```

> Doing this didn't reduce the repo size at all

Remove file from all [commits](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/removing-sensitive-data-from-a-repository):

```bash
bfg --delete-files FILE_WITH_SENSITIVE_DATA PATH_TO_REPO
cd some-big-repo.git
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push
```

Remove [folder](https://rtyley.github.io/bfg-repo-cleaner/) from all commits:

```bash
bfg --delete-folders FOLDER_WITH_DATA PATH_TO_REPO
cd some-big-repo.git
git reflog expire --expire=now --all && git gc --prune=now --aggressive
git push
```

When having a problem with git commits because of size (it will uncommit everything from current branch "local")
```
git reset --soft origin/HEAD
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
