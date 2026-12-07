# Dotfiles Setup Playbook

This is a dotfiles repo for macOS and Linux (Ubuntu/Pop!_OS). When asked to
"set up this machine", follow every section below in order. Ask the user before
installing anything marked **optional**.

---

## 1. Detect Environment

```bash
OS=$(uname -s)   # Darwin = macOS, Linux = Linux
```

Use `$OS` to branch on platform-specific steps throughout this guide.

---

## 2. Create Directories

```bash
mkdir -p ~/Code
mkdir -p ~/.local/scripts
mkdir -p ~/.zsh/plugins
mkdir -p ~/.config/ghostty
mkdir -p ~/.config
```

---

## 3. Install Packages

### Linux (apt + other methods)

```bash
sudo apt update && sudo apt install -y \
  build-essential btop curl wget git fd-find fzf golang-go gopls jq neovim tmux xclip zsh eza
```

Additional tools (install individually):

- **Starship prompt**: `curl -sS https://starship.rs/install.sh | sh`
- **delta** (git's pager, set in `.gitconfig`): `sudo apt install -y git-delta` on Ubuntu
  23.04+; on older releases (Pop!_OS 22.04) install the `.deb` from
  https://github.com/dandavison/delta/releases with `sudo dpkg -i`
- **Google Chrome**: download the `.deb` from https://www.google.com/chrome/ and install with `sudo dpkg -i`
- **Ghostty**: `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/mkasberg/ghostty-ubuntu/HEAD/install.sh)"`

Communication apps:
```bash
sudo snap install slack teams-for-linux
```
- **Zoom**: download `.deb` and install (snap has sandboxing issues):
  ```bash
  wget -O /tmp/zoom_amd64.deb https://zoom.us/client/latest/zoom_amd64.deb
  sudo dpkg -i /tmp/zoom_amd64.deb
  ```

Fonts:
```bash
sudo apt install -y fonts-firacode
```

- **Optional** (ask user first): Spotify, VLC, EasyEffects, Zig

WiFi drivers (MacBook Pro running Linux — Broadcom BCM4360):
```bash
sudo apt install -y bcmwl-kernel-source broadcom-sta-dkms b43-fwcutter
```
Reboot after installing. The `wl` kernel module should load automatically. If WiFi
still doesn't work, try `sudo modprobe wl`.

### macOS (Homebrew)

If Homebrew is not installed:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Core CLI tools:
```bash
brew install bat btop eza fd fzf git go gopls jq moreutils neovim python3 ripgrep wget tmux tree-sitter-cli yt-dlp starship git-delta
```

Core applications:
```bash
brew install --cask google-chrome firefox docker-desktop slack spotify vlc karabiner-elements ghostty zoom microsoft-teams rectangle notion hammerspoon beekeeper-studio
```

Fonts:
```bash
brew install --cask font-hack-nerd-font font-fira-code
```

Notes:
- **Apple Silicon**: Homebrew installs to `/opt/homebrew`, not `/usr/local`. `zsh/.zshrc`
  runs `eval "$(/opt/homebrew/bin/brew shellenv)"` (guarded) to put `brew`, `starship`,
  `eza` and `fzf` on PATH. Without that, the section 14 checks for the prompt, fzf
  keybindings and aliases all fail.
- Docker's cask is **`docker-desktop`**.
- Docker Desktop and Karabiner-Elements each need an approval in
  System Settings → Privacy & Security on first launch.
- **Hammerspoon** handles the app-switch shortcuts (`Ctrl+1`–`Ctrl+4`: Ghostty, Chrome,
  Slack, Notion) instead of Karabiner. Karabiner's `shell_command` runs on the Mac the
  keyboard is paired with, so under Universal Control it switched apps on the wrong Mac;
  plain keys are forwarded, so the Mac with the pointer handles them. Install it on
  every Mac that shares the keyboard. The old Karabiner rules are kept in
  `karabiner/backup/app-switch-rules.json`.
- **Deskflow** replaces Universal Control for sharing the keyboard and mouse between
  the Macs. It isn't a Homebrew cask, so see "Deskflow" at the end of this section.
- **Beekeeper Studio** is the only SQL client.
  Connections live in `~/Library/Application Support/beekeeper-studio/app.db`, with
  passwords encrypted using the per-install key in that directory's `.key`. Its ER
  diagrams (Tools → Open ER Diagram) need a paid licence — every download includes a
  14-day trial, after which the rest of the app stays free as the Community Edition.
- Hammerspoon needs **Accessibility** permission (System Settings → Privacy & Security →
  Accessibility). macOS reserves `Ctrl+1` for "Switch to Desktop 1" even while that
  shortcut is disabled, so Hammerspoon can't register it as a hotkey and catches it
  with an event tap instead, which needs the permission.
- Karabiner does not always notice edits to `karabiner.json` through the symlink. If a
  change doesn't take effect, restart its services:
  ```bash
  launchctl kickstart -k gui/$(id -u)/org.pqrs.service.agent.Karabiner-Core-Service-rev2
  launchctl kickstart -k gui/$(id -u)/org.pqrs.service.agent.Karabiner-Console-User-Server
  ```

**Optional** (ask user first):
```bash
brew install --cask dropbox alfred appcleaner the-unarchiver
```

### Deskflow: one keyboard and mouse for both Macs (macOS)

[Deskflow](https://github.com/deskflow/deskflow) (open-source Synergy) replaces Universal
Control. Universal Control has no shortcut to switch Macs: the pointer has to be pushed
across the screen edge. With Deskflow, `` Ctrl+` `` toggles the keyboard and pointer
between the Macs without touching the mouse, and crossing the edge still works.

| Mac | Role | Deskflow name | Why |
| --- | --- | --- | --- |
| iMac (Intel, `Lucass-iMac.local`) | **server** | `imac` | the K780 keyboard and Magic Mouse are paired with it over Bluetooth |
| MacBook (Apple Silicon) | **client** | `macbook` | its screen sits **below** the iMac's |

The screen layout and hotkey live in `deskflow/server.conf`, which only the server reads.
The iMac was set up on 2026-12-07. To work out which Mac you're on, run
`scutil --get ComputerName` and `uname -m`.

**1. Install** (both Macs). There's no Homebrew cask. Download the DMG for this Mac's
architecture, verify it, and copy the app:
```bash
d=$(mktemp -d) && cd "$d"
gh release download --repo deskflow/deskflow -p "deskflow-*-macos-$(uname -m).dmg" -p sums.txt
grep macos sums.txt; shasum -a 256 deskflow-*.dmg      # the two hashes must match
yes | hdiutil attach -nobrowse -readonly -mountpoint "$d/mnt" deskflow-*.dmg >/dev/null
spctl -a -vv -t exec "$d/mnt/Deskflow.app"             # expect: accepted, Notarized Developer ID
ditto "$d/mnt/Deskflow.app" /Applications/Deskflow.app && hdiutil detach "$d/mnt"
```
The DMG shows a licence agreement first. Without `yes |`, `hdiutil attach` fails with
"attach canceled".

**2. Seed the settings.** Deskflow reads `~/Library/Deskflow/Deskflow.conf`. The file
differs per machine, so write it instead of symlinking it, before the first launch:
```bash
# iMac (server)
mkdir -p ~/Library/Deskflow && printf '[core]\ncomputerName=imac\ncoreMode=2\n\n[server]\nexternalConfig=true\nexternalConfigFile=%s\n\n[computer_imac]\nname=imac\n\n[computer_macbook]\nname=macbook\n' "$HOME/.dotfiles/deskflow/server.conf" > ~/Library/Deskflow/Deskflow.conf

# MacBook (client)
mkdir -p ~/Library/Deskflow && printf '[core]\ncomputerName=macbook\ncoreMode=1\n\n[client]\nremoteHost=Lucass-iMac.local\n' > ~/Library/Deskflow/Deskflow.conf
```
`coreMode` is 1 for client and 2 for server. `computerName` must match a screen name in
`server.conf`. Then `open -a Deskflow`.

Since Deskflow 1.27 the server reads its list of screens from the `[computer_<name>]`
groups in `Deskflow.conf`, not from a `section: screens` in `server.conf`. That
section is ignored with a warning, and `links` that name an unlisted screen make the
server exit with `unknown computer name "imac"` (error code 4). If you add a screen to
`server.conf`, add its group to the iMac's `Deskflow.conf` too. Deskflow's own
configuration dialog deletes groups it doesn't know, so don't edit screens there.

**3. Steps only the user can do** (tell them; Claude can't click these):
- Grant Deskflow **Accessibility** on each Mac (System Settings → Privacy & Security →
  Accessibility). Without it Deskflow can't capture or inject input.
- Turn off **Universal Control** on each Mac (System Settings → Displays → Advanced →
  "Allow your pointer and keyboard to move between any nearby Mac or iPad"), so it
  doesn't compete with Deskflow at the screen edge. (Already done on the iMac.)
- Start the server in the iMac's Deskflow window, and connect from the MacBook's.
- On the first connection, accept the MacBook's TLS fingerprint on the iMac.

**4. Verify:** `` Ctrl+` `` moves the pointer and keyboard to the MacBook and back, and
pushing the pointer past the bottom edge of the iMac's screen does the same.
Claude Code's sandbox hides other processes (`ps`, `pgrep` and `lsof` show nothing for
Deskflow), so ask the user what's on screen instead of checking for the process.

Notes:
- While the pointer is on the MacBook, Deskflow captures every key on the iMac (with an
  input hook that runs before Hammerspoon's) and forwards it to the MacBook. So
  `Ctrl+1`–`Ctrl+4` are handled by the MacBook's Hammerspoon, and a double-tap of a
  modifier (e.g. Ctrl, Ctrl) can't be the switch key: the iMac's Hammerspoon never
  sees the taps while the MacBook is active. Deskflow's own hotkeys need a real combo,
  which it matches even while the pointer is on the client.
- `` Ctrl+` `` never reaches apps on either Mac while Deskflow is running (e.g. VS Code's
  terminal toggle). To change the shortcut or the layout, edit `deskflow/server.conf`
  and restart the server from the iMac's Deskflow window.

---

## 4. Keyboard Configuration (Linux only)

Remap Caps Lock to Ctrl:
```bash
gsettings set org.gnome.desktop.input-sources xkb-options "['ctrl:nocaps']"
```

Set fast key repeat (200ms delay, 20ms repeat):
```bash
gsettings set org.gnome.desktop.peripherals.keyboard delay 200
gsettings set org.gnome.desktop.peripherals.keyboard repeat-interval 20
```

Install Input Remapper for system-wide vim navigation (Ctrl+HJKL → arrow keys):
```bash
sudo apt install -y input-remapper
```
After installing, open Input Remapper and create a "VIM Navigation" preset for the
keyboard with these mappings:
- Ctrl+H → Left
- Ctrl+J → Down
- Ctrl+K → Up
- Ctrl+L → Right

---

## 5. Shell Setup

Set zsh as the default shell:
```bash
chsh -s $(which zsh)
```

On modern macOS this is already the default and the command is a no-op; check with
`dscl . -read /Users/$(whoami) UserShell` before bothering (it prompts for a password).

Install zsh plugins manually:
```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ~/.zsh/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ~/.zsh/plugins/zsh-syntax-highlighting
git clone https://github.com/zsh-users/zsh-completions.git ~/.zsh/plugins/zsh-completions
git clone https://github.com/rupa/z.git ~/.zsh/plugins/z
```

---

## 6. Node.js Setup

Install nvm:
```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh | bash
```

Then install the latest LTS version of Node:
```bash
nvm install --lts
```

### Chrome DevTools MCP (Claude Code and Cursor)

Gives coding agents a Chrome to drive: load pages, take screenshots, read the console
and network requests, run performance traces. It runs through `npx`, so set up Node
first. `--headless` keeps the agent's Chrome from opening a window; drop it to watch
what the agent does.

Claude Code (user scope, so every project gets it; config lands in `~/.claude.json`):
```bash
claude mcp add chrome-devtools --scope user -- npx -y chrome-devtools-mcp@latest --headless
```

Cursor (the `cursor-agent` CLI and the editor) does not read Claude Code's config. Its
global servers live in `~/.cursor/mcp.json`; merge the entry in, keeping any others:
```bash
f=~/.cursor/mcp.json; mkdir -p ~/.cursor; [ -f "$f" ] || echo '{}' > "$f"
jq '.mcpServers["chrome-devtools"] = {command: "npx", args: ["-y", "chrome-devtools-mcp@latest", "--headless"]}' "$f" > "$f.new" && mv "$f.new" "$f"
```

The two configs are separate, so change both when changing the server's flags. Check
with `claude mcp get chrome-devtools` (expect `✔ Connected`) and `cursor-agent mcp list`
(expect `chrome-devtools: ready`). New tools only appear in sessions started afterwards.

### Agent skills

Skills are reusable instructions an agent loads when a task matches. Install them with
the `skills` CLI rather than committing them here: the content is fetched from someone
else's repo, like `~/.local/share/nvim/plugged`, so this repo records the command and
the CLI fetches the files.

```bash
npx skills add vercel-labs/agent-skills -g -s vercel-react-best-practices -a '*' -y
```

`-g` installs user-wide and `-a '*'` targets every agent, so the skill lands once in
`~/.agents/skills/` — the cross-agent path Codex, Cursor, Amp and Cline read directly,
and that Claude Code and ~55 others get symlinked into (`~/.claude/skills/<name>` →
`~/.agents/skills/<name>`). One copy, one `npx skills update -g` to refresh them all.

Check with `npx skills list -g`. Skills load at session start, so start a new session
afterwards. Note the skill is named `vercel-react-best-practices`, not
`react-best-practices`; `npx skills add vercel-labs/agent-skills -l` lists the real
names.

`~/.agents/.skill-lock.json` pins each skill by source and content hash, but nothing
restores global skills from it — `skills experimental_install` reads a *project*
`skills-lock.json` instead — so it is not worth committing. Skills written here, by
contrast, are ours: keep them in the repo and symlink them in from section 7.

---

## 7. Create Symlinks

Use `ln -sf` for each link. The repo should be cloned to `~/.dotfiles`.

### Both platforms

```bash
ln -sf ~/.dotfiles/zsh/.zshrc ~/.zshrc
ln -sf ~/.dotfiles/git/.gitconfig ~/.gitconfig
ln -sf ~/.dotfiles/git/.gitignore ~/.gitignore
ln -sf ~/.dotfiles/git/.extras ~/.extras
ln -sf ~/.dotfiles/shell/aliases/aliases/.aliases ~/.aliases
ln -sf ~/.dotfiles/tmux/.tmux.conf ~/.tmux.conf
ln -sf ~/.dotfiles/tmux/.ready-tmux ~/.ready-tmux
ln -sf ~/.dotfiles/ghostty/config ~/.config/ghostty/config
ln -sf ~/.dotfiles/zsh/starship.toml ~/.config/starship.toml

# Neovim (symlink the directory)
ln -sf ~/.dotfiles/nvim/.config/nvim ~/.config/nvim
```

### macOS only

```bash
# Karabiner
ln -sf ~/.dotfiles/karabiner/.config/karabiner ~/.config/karabiner

# Hammerspoon (link the file: Hammerspoon keeps its own data in ~/.hammerspoon)
mkdir -p ~/.hammerspoon
ln -sf ~/.dotfiles/hammerspoon/init.lua ~/.hammerspoon/init.lua
```

Then launch Hammerspoon once (`open -a Hammerspoon`) and grant it Accessibility
permission; `init.lua` enables launch at login.

---

## 8. Local Scripts

Copy scripts and make them executable:
```bash
cp ~/.dotfiles/local/scripts/* ~/.local/scripts/
chmod +x ~/.local/scripts/*
```

---

## 9. Tmux Plugin Manager

Install TPM:
```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

The `.tmux.conf` already declares these TPM plugins:
- **tmux-sensible** — sensible defaults
- **tmux-resurrect** — save/restore sessions (`prefix + Ctrl-s` / `prefix + Ctrl-r`)
- **tmux-continuum** — automatic session restore on tmux start

Tell the user to open tmux and press `prefix + I` to install plugins.

Or install them without the manual step:
```bash
~/.tmux/plugins/tpm/bin/install_plugins
```

`prefix + f` opens `tmux-sessionizer` (section 8) in a new window. It lists open sessions
first, most recent first, then `~/Code/*`, git repos one level deeper
(`~/Code/index-connect/index-ui` becomes the session `index-connect/index-ui`), the
folders inside the `workspaces` the script lists (`~/Code/fullstack-journey` and its
`projects/`, one session per course or project) and `~/.local/*`. New sessions get the layout from `tmux/.ready-tmux`. tmux's own
`prefix + L` jumps back to the previous session.

---

## 10. Neovim Plugins

Tell the user to open nvim and run:
```
:PlugInstall
```

Or install them without the manual step:
```bash
nvim --headless +PlugInstall +qall
```
Plugins land in `~/.local/share/nvim/plugged`. Requires Node for `coc.nvim`, so run
this after section 6.

These plugins need a step that `:PlugInstall` does **not** cover:

- **`vim-ai`** needs `pynvim`. On macOS, `init.vim` points `g:python3_host_prog` at a
  venv that the repo does not ship (it is gitignored), so create it:
  ```bash
  python3 -m venv ~/.config/nvim/venv/nvim-python-stable
  ~/.config/nvim/venv/nvim-python-stable/bin/python3 -m pip install pynvim
  ```
  On Linux it uses `/usr/bin/python3`, so install `pynvim` for that interpreter.
  Without it, every nvim start prints "Python 3 support is required for vim-ai plugin".
  Verify with `:echo has('python3')` (expect `1`).

- **`nvim-treesitter`** (the `main` branch) compiles a parser per language, which needs
  the `tree-sitter` CLI (0.26.1+, installed in section 3 on macOS; on Linux use
  `cargo install tree-sitter-cli` — the apt package is too old, and the plugin says
  not to use npm) and a C compiler. `init.vim` installs the parser list on start, in
  the background; to build them up front instead:
  ```bash
  nvim --headless -c 'lua require("nvim-treesitter").install({"go","gomod","gosum","python","javascript","typescript","tsx","json","html","css","scss","yaml","toml","bash","lua","vim","vimdoc","markdown","markdown_inline","dockerfile","sql","prisma"}):wait(600000)' -c qa
  ```
  Parsers land in `~/.local/share/nvim/site/parser`. Check with
  `:checkhealth nvim-treesitter`. Without the CLI, files fall back to the old regex
  syntax highlighting.

- **Theme**: `colors/benokai.lua` (Monokai colours on the terminal's background)
  colours Tree-sitter captures and coc's semantic tokens. `coc-settings.json` turns
  semantic tokens on (`gopls` needs `go.goplsOptions.semanticTokens` too), and
  `init.vim` sets `g:coc_default_semantic_highlight_groups = 0` so coc's default
  links don't override Tree-sitter's finer colours. A `CursorHold` autocmd
  highlights every reference to the symbol under the cursor (`CocHighlightText`,
  `CocHighlightWrite` for assignments).

- **`diffview.nvim`** is for reviewing changes: `,gd` toggles a view of every
  uncommitted change, `,gD` reviews the whole branch against `origin/HEAD`
  (uncommitted changes included), `,gh` shows the current file's history, and `q`
  closes it. `,gD` needs `origin/HEAD`, which `git clone` sets; for a repo that was
  `git init`-ed and pushed, run `git remote set-head origin -a` once. In the terminal,
  `gd` (`git diff`) goes through `delta`, themed with the same diff colours.

- **`coc-go`** uses the system `gopls` (installed in section 3), not its own copy:
  `coc-settings.json` sets `"go.goplsPath": "gopls"`, so `brew upgrade` keeps it
  current. coc-go's own update check is broken — it looks for `gopls/` tags on the
  first page of GitHub's `golang/tools` tags, which no longer has any — and warned
  "checking for a new gopls version failed" daily. Setting `goplsPath` skips it. If
  `gopls` is missing from PATH, Go files show "goplsPath is configured … but does not
  exist!".

- **`markdown-preview.nvim`** needs its prebuilt browser binary. The
  `mkdp#util#install()` hook does not run under headless `:PlugInstall`, so fetch it
  directly:
  ```bash
  bash ~/.local/share/nvim/plugged/markdown-preview.nvim/app/install.sh
  ```
  It picks the right build per `uname -sm` (`markdown-preview-macos-arm64` on Apple
  Silicon). Then `,m` toggles the preview from any markdown buffer.

  Relative links to other markdown files (`[x](./other.md)`, `../other.md`) open in
  the preview thanks to `nvim/.config/nvim/patches/markdown-preview-local-links.patch`,
  which the plugin's `do` hook in `init.vim` applies to `app/routes.js`. The patched
  file is read by the prebuilt binary at server start (`--path app/server.js`), so no
  rebuild is needed — but a preview server that is already running must be restarted
  (`:MarkdownPreviewStop`, then `,m` again).

  vim-plug runs `do` hooks only for plugins it just installed or updated
  (`autoload/plug.vim`, `s:do()`), so the hook does **not** fire on a plain
  `:PlugInstall` over an already-installed plugin. Force it:
  ```
  :PlugInstall! markdown-preview.nvim
  ```
  Or apply the patch by hand. Unlike the hook, this doesn't check first: on a plugin
  that is already patched, `git apply` fails with "patch does not apply", which is
  harmless:
  ```bash
  git -C ~/.local/share/nvim/plugged/markdown-preview.nvim apply ~/.config/nvim/patches/markdown-preview-local-links.patch
  ```
  Check whether it is applied with
  `grep -c 'local markdown links' ~/.local/share/nvim/plugged/markdown-preview.nvim/app/routes.js`.

---

## 11. Git & SSH Setup

Generate an SSH key for GitHub:
```bash
ssh-keygen -t ed25519 -C "user@email.com" -f ~/.ssh/github
```

Ask the user for their email before running this command.

Add SSH config:
```bash
cat >> ~/.ssh/config << 'EOF'
Host github.com
  HostName github.com
  User git
  IdentityFile ~/.ssh/github
  IdentitiesOnly yes
EOF
```

Copy the public key to clipboard:
- Linux: `xclip -selection clipboard < ~/.ssh/github.pub`
- macOS: `pbcopy < ~/.ssh/github.pub`

Tell the user to add the key at https://github.com/settings/ssh/new

Test the connection:
```bash
ssh -T git@github.com
```

---

## 12. Clone Personal Repos

All personal projects live in `~/Code`. Clone over **SSH**, not HTTPS — several of
these repos are private, and HTTPS would prompt for a username and a personal access
token on every clone, fetch and push. SSH uses the key from section 11 and just works
once the key is on the account.

Requires section 11 to be complete, including adding the public key at
https://github.com/settings/ssh/new. Verify first:

```bash
ssh -T git@github.com   # expect: "Hi <user>! You've successfully authenticated..."
```

Then clone:

```bash
mkdir -p ~/Code && cd ~/Code
for repo in pv7 personal-site cartadeadeus myscrobble weatherapp; do
  [ -d "$repo" ] || git clone "git@github.com:lucasbittar/$repo.git"
done
```

| Repo | Visibility |
| --- | --- |
| `pv7` | private |
| `personal-site` | public |
| `cartadeadeus` | private |
| `myscrobble` | public |
| `weatherapp` | public |

If a repo was already cloned over HTTPS, switch its remote to SSH:

```bash
cd ~/Code/<repo>
git remote set-url origin git@github.com:lucasbittar/<repo>.git
```

---

## 13. macOS System Preferences (macOS only)

Run the macOS defaults script:
```bash
bash ~/.dotfiles/.macos
```

The cleanup loop force-quits Chrome, Finder, Dock, Mail, Messages, Safari, Calendar,
Contacts and Activity Monitor **without saving**, so close unsaved work first. It also
wipes the Dock's persistent apps (`persistent-apps -array`), so you will rebuild the
Dock afterward. Needs an interactive sudo password, and some changes — including the
key repeat rate — only apply to apps launched after a logout.

`Terminal` is not in the kill list, so the script is safe to run from Terminal.app.

---

## 14. Verification Checklist

After setup, verify each of these:

- [ ] `echo $SHELL` shows zsh
- [ ] Starship prompt is rendering
- [ ] `nvim` opens without errors
- [ ] `tmux` starts correctly
- [ ] `fzf` keybindings work (Ctrl+R for history, Ctrl+T for files)
- [ ] Aliases are loaded (`type ll` should show the eza alias)
- [ ] `git` is configured (`git config user.name` returns a value)
- [ ] `ssh -T git@github.com` authenticates successfully
- [ ] Personal repos are cloned into `~/Code` (section 12)
- [ ] `top` launches btop
- [ ] Rectangle is running (macOS window snapping; needs Accessibility permission)
- [ ] Hammerspoon is running and `Ctrl+1`–`Ctrl+4` switch apps on the Mac the pointer
      is on (Ghostty, Chrome, Slack, Notion)
- [ ] Deskflow is connected (iMac server, MacBook client) and `` Ctrl+` `` moves the
      pointer and keyboard between the Macs (section 3, "Deskflow")
- [ ] `claude mcp get chrome-devtools` and `cursor-agent mcp list` show the Chrome
      DevTools MCP connected (section 6)
- [ ] `npx skills list -g` lists `vercel-react-best-practices` under
      `~/.agents/skills` (section 6)
