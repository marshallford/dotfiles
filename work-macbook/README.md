# Work MacBook Installation Guide

> macOS, Apple Silicon, Homebrew, Ghostty, Colima containers, Handy dictation

## Bootstrap

```shell
xcode-select --install
```

Install Homebrew from the `.pkg` attached to the latest [release](https://github.com/Homebrew/brew/releases). Everything else, casks included, comes from the Brewfile.

## Clone dotfiles

```shell
mkdir -p ~/Documents/Projects
git clone https://github.com/marshallford/dotfiles.git ~/Documents/Projects/dotfiles # https for bootstrap, see Dotfiles remote
```

## Packages

```shell
cd ~/Documents/Projects/dotfiles # root of dotfiles repository
brew trust --formula platformersdev/tap/kubectl-x
brew trust --cask yuezk/gp-connect/gp-connect
brew bundle install --file=work-macbook/Brewfile
brew bundle check --file=work-macbook/Brewfile # should report everything satisfied
```

Once the dotfiles are stowed, `HOMEBREW_BUNDLE_FILE` points at this Brewfile, so `brew bundle` needs no `--file` from any directory. `brew bundle cleanup` lists anything installed but not declared; add `--force` to remove it.

## macOS preferences

```shell
~/Documents/Projects/dotfiles/work-macbook/defaults.sh
sed 's/^#auth/auth/' /etc/pam.d/sudo_local.template | sudo tee /etc/pam.d/sudo_local # Touch ID for sudo
```

Log out and back in afterwards. This machine is MDM enrolled, and `/Library/Managed Preferences` silently outranks anything written here; `ls /Library/Managed\ Preferences/*.plist` shows what MDM controls.

## Containers

Colima runs the Linux VM that backs the `docker` CLI:

```shell
colima start --cpu 4 --memory 8 --disk 60 --ssh-config=false
```

`--ssh-config=false` stops Colima from writing `~/.ssh/config`, which would otherwise exist as a regular file and make the later stow abort.

Start at login with the saved flags, then manage it via `brew services` only:

```shell
colima stop
brew services start colima
```

Colima supplies the daemon only. `buildx` and `compose` are client-side CLI plugins that Homebrew installs outside the path Docker searches:

```shell
mkdir -p ~/.docker/cli-plugins
ln -sfn /opt/homebrew/lib/docker/cli-plugins/docker-buildx ~/.docker/cli-plugins/
ln -sfn /opt/homebrew/lib/docker/cli-plugins/docker-compose ~/.docker/cli-plugins/
docker buildx version && docker compose version
```

## SSH keys

This machine needs `~/.ssh/{github,github-signing}`:

```shell
ssh-keygen -t ed25519 -C "marshall@work-macbook" -f ~/.ssh/github
ssh-keygen -t ed25519 -C "marshall@work-macbook" -f ~/.ssh/github-signing
ssh-add --apple-use-keychain ~/.ssh/github ~/.ssh/github-signing
```

Add the public halves to GitHub, `github` as an authentication key and `github-signing` as a signing key. Append the signing key to [allowed-signers](../shared/home/git-personal/.config/git/allowed-signers) under a comment naming this machine, otherwise commits signed here will not verify:

```shell
printf '# work-macbook\ninbox@marshallford.me namespaces="git" %s\n' "$(cut -d' ' -f1,2 ~/.ssh/github-signing.pub)" >> ~/Documents/Projects/dotfiles/shared/home/git-personal/.config/git/allowed-signers
ssh -T git@github.com
```

## Dotfiles

VS Code writes `settings.json` and `argv.json` on first launch, and Claude Code writes `~/.claude/settings.json`, so they exist as regular files and stow aborts the whole invocation rather than replace them. Remove them first.

```shell
rm -f ~/.vscode/argv.json ~/Library/Application\ Support/Code/User/settings.json ~/.claude/settings.json
```

```shell
cd ~/Documents/Projects/dotfiles # root of dotfiles repository
stow --no-folding -d shared/home -t ~ claude ghostty git git-personal ssh ssh-personal zsh
stow --no-folding -d work-macbook/home -t ~ ghostty git ssh terraform vpn vscode zsh
```

## Voice-to-text (Handy)

Handy comes from the Brewfile. It saves every setting, along with machine state such as the selected microphone, into one `~/Library/Application Support/com.pais.handy/settings_store.json` that it rewrites whole, so the settings are chosen in the app on first launch instead of stowed:

1. Allow Microphone and Accessibility when prompted
2. Model: Parakeet Unified English 0.6B (Q8_0), the default
3. Transcribe shortcut: Right ⌘ alone, with the default hold-or-toggle activation (hold to talk, tap to keep recording)
4. Overlay position: bottom
5. Launch at login: on

## Secrets

Secrets live in `~/.zshenv.private`. The shared [.zshenv](../shared/home/zsh/.zshenv) sources it last, so it overrides everything above. The file below is created by hand from the stowed `.example` template.

```shell
cp ~/.zshenv.private.example ~/.zshenv.private
chmod 600 ~/.zshenv.private
```

## VS Code

```shell
import-vscode-extensions
```

## GitHub CLI

```shell
gh auth login --web --git-protocol ssh --skip-ssh-key
gh extension install github/gh-actions-lock
```

## Dotfiles remote

```shell
git -C ~/Documents/Projects/dotfiles remote set-url origin git@github.com:marshallford/dotfiles.git
```

## Client work

Client repos live in `~/Documents/Work/<client>/`. The shared git config includes `~/.config/git/work` for that tree, and a repo there with no matching client refuses to commit. The files below are created by hand from the stowed `.example` templates.

```shell
ssh-keygen -t ed25519 -C "marshall@work-macbook" -f ~/.ssh/work-<client>
ssh-keygen -t ed25519 -C "marshall@work-macbook" -f ~/.ssh/work-<client>-signing
cut -d' ' -f1,2 ~/.ssh/work-<client>-signing.pub # key for allowed-signers-work
cd ~/.config/git
cp work.example work # one includeIf block per client
cp work-CLIENT.example work-<client> # email, signing key, sshCommand
cp allowed-signers-work.example allowed-signers-work # client signing keys, one comment line each
```

Replace `CLIENT` and the example values in each copy, then add `work-<client>.pub` as an authentication key and `work-<client>-signing.pub` as a signing key on the client's SCM.

A client GitHub account needs a second `gh` login, completed in a browser signed in as that account. The active account is global, so switch before running `gh` in the client tree.

```shell
gh auth login --web --git-protocol ssh --skip-ssh-key
gh auth status
gh auth switch -u <user>
```

## VPN

[home/vpn](home/vpn/README.md) sets up client GlobalProtect VPNs: SAML sign-in, local routes and DNS, a SwiftBar menu.
