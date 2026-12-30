# dotfiles

dotfiles and stuff

## neovim stuff

neovim config is a git submodule of my fork of kickstart.nvim. it has an `upstream` remote pointing to the original repo. to sync from latest kickstart.nvim, do this:

```sh
cd ~/.config/nvim
git pull upstream master
# open nvim, check it works
git push
```

any time you modify the submodule (including syncing from latest), do the following to point dotfiles at the new version:

```sh
yadm add ~/.config/nvim
yadm commit -m "Update nvim config"
yadm push
```
