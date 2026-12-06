# dotfiles

![dotfiles](https://github.com/Udomomo/dotfiles/actions/workflows/ci.yaml/badge.svg)

## installation     
If your environment has built-in git command:

```
git clone https://github.com/Udomomo/dotfiles.git
bash dotfiles/bin/init.sh
```

Or if you cannot install git command beforehand:

```
curl -sL https://dotfiles.udomomo.dev > init.sh
bash init.sh
```

- `init.sh` does the smallest things to:
  - deploy the change of dotfiles, without installing all packages again
  - install homebrew, so that dotfiles work correctly during the setup for a new laptop

### Apply with mise
- Apply dotfiles with `mise dotfiles apply` (or `mise dotfiles apply <target path>` for specific files).
- Apply environment variables with `mise env`.

The project mise configuration is located at `mise.toml` in the repository root.


## environment specific file
This repository also refers following files, so that you can write settings only used in specific environments.

- `~/.zsh.d/<file_name>.zsh`: used in `~/.zshrc`
- `~/.gitconfig_private`: used in `.gitconfig`

## private file
In specific environments, some additional configurations may be required but cannot share them on repository.
In that case, dotfiles recognize following files:

- .zshrc: `~/.zsh.d/*.zsh`
- .gitconfig: `~/.gitconfig-private`

## Apply patch
- If you install dotfiles to the environment without git, use another script to get the update.
- Requires mise to be installed.

```
bash bin/apply_patch.sh
```

## Development
- Just `git clone` as usual
- CI pipeline checks `init.sh` without installing package
