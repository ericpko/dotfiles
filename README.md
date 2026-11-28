# My Dotfiles
This repo contains my personal dotfiles. It probably won't be useful to anyone else.

# New system install
Install everything in the following order.

## Packages
Install the core tools in one go, then work through the sections below for
anything that needs manual setup.

macOS:
```bash
brew install gh helix nushell starship bat eza lazygit dust fd lf procs ripgrep sd taplo tealdeer tree-sitter fzf yazi zoxide just atuin fastfetch bottom btop carapace glow llmfit croc mole
brew install --cask ghostty stats
```

Arch Linux (note the different package names: github-cli, taplo-cli, tree-sitter-cli):
```bash
paru -S --needed github-cli helix nushell starship bat eza lazygit dust fd lf procs ripgrep sd taplo-cli tealdeer tree-sitter-cli fzf yazi zoxide just atuin fastfetch bottom btop carapace glow llmfit croc dysk ghostty impala bluetui mpv sidra-bin
```

- gh auth login


## Fonts
- brew install --cask font-jetbrains-mono-nerd-font
- brew install --cask font-meslo-lg-nerd-font
- brew install --cask font-noto-nerd-font
- brew install --cask font-roboto
- brew install --cask font-roboto-mono-nerd-font
- brew install --cask font-hack-nerd-font
- brew install --cask font-blex-mono-nerd-font
  - IBM Plex Mono
- brew install --cask font-caskaydia-cove-nerd-font
  - Open Source Caskaydia Code
- brew install --cask font-zed-mono-nerd-font
- brew install --cask font-commit-mono-nerd-font
- brew install --cask font-maple-mono-nf


## oh-my-zsh
Oh-my-zsh can be installed through homebrew or git. It's easier just to go through git and install them as plugins.
Instructions are on the homebrew page if you decide to install through brew.

1. install [oh-my-zsh](https://ohmyz.sh)
  - Use carapace completions instead of zsh-completions
1. install [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions/blob/master/INSTALL.md)
1. install [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting)


## Terminal
1. Ghostty comes from the Packages one-liners
  - Ghostty is installed through the package manager, not the website: rex sits on top of it, so Ghostty rarely gets opened and its own auto-update won't run.
  - On MacOS, go to settings > Keyboard > Keyboard Shortcuts... > App Shortcuts > Add App Ghostty Title: Hide Ghostty, then make a random new bind for Hide Ghostty
1. brew install --cask rex
  - Reminder to download rex manually for now: still in beta with no cask yet, and it has its own auto updates.
1. clone this repo into $HOME/Developer and copy dotfiles into correct places


## Languages

### Rust Language
macOS: install Rust from the [website](https://rust-lang.org/tools/install/) first, then:
```bash
brew install cargo-binstall cargo-update cargo-edit cargo-audit bacon sqlx-cli
```

Arch Linux: skip the website, this installs Rust too:
```bash
paru -S --needed rustup cargo-binstall cargo-update cargo-edit cargo-audit bacon sqlx-cli && rustup default stable
```

Then on both: `rustup component add rust-analyzer`


### Bun
- curl -fsSL https://bun.sh/install | bash


### Web Development
macOS:
```bash
brew install typescript typescript-language-server vscode-langservers-extracted tailwindcss-language-server playwright-cli
```

Arch Linux (vscode-langservers-extracted is split into separate packages; playwright-cli is from the AUR):
```bash
paru -S --needed typescript typescript-language-server vscode-css-languageserver vscode-html-languageserver vscode-json-languageserver eslint-language-server tailwindcss-language-server playwright-cli
```


### Zig Language
- Install Zig Version Manager for now [zvm](https://www.zvm.app)
  - add zvm to .zshrc (copy everything from .profile)
  - zvm i --zls master


### Python Language
- brew install uv
  - curl -LsSf https://astral.sh/uv/install.sh | sh
  - Python package manager written in Rust. Replaces pip, poetry, virtualenv, etc.
- Keep an eye on Pyrefly vs ty for type checking
- Install Pyrefly inside project directory:
  - uvx pyrefly init
  - uvx pyrefly check --summarize-errors
- check helix --health
- add [pyrefly](https://pyrefly.org/en/docs/IDE/#helix) to helix



## AI Tools
- Claude Code
- Claude Desktop
- ChatGPT

- Install skills from [skills.sh](skills.sh)
  - bunx skills add https://github.com/anthropics/skills --skill frontend-design


## Tailscale
- brew install --cask tailscale
- [Install tailscale on Arch Linux](https://tailscale.com/kb/1036/install-arch)
- [Set up VPS Tunneling](https://mattstein.com/thoughts/vps-ssh-tailscale/)


## Homebrew/Linux

### Command-line Tools
https://terminaltrove.com/
https://terminaltrove.com/language/rust/

Optional (not always installed):
- ollama
- jj
  - git alternative written in Rust
- brew tap philocalyst/tap && brew install caligula
  - TUI burning tool written in Rust
- Typst
  - tinymist, typstyle
  - [Zathura](https://github.com/homebrew-zathura/homebrew-zathura) is a pdf viewer in the terminal
- frpc


### Applications
- brew install --cask discord
- brew install --cask zoom
- brew install --cask tradingview
- brew install --cask trezor-suite
- brew install --cask ledger-live


### MacOS specific
- brew install --cask raycast
- brew install --cask sanesidebuttons
- brew install --cask hyperkey
- brew install --cask appcleaner
- brew install --cask iina
- brew install --cask transmission
- brew install --cask antinote
- brew install --cask itsycal
- brew install --cask maccy



### Niri/Linux
A note about keybinds: the Wooting 60HE is remapped in Wootility so the key next
to space (where <command> is on a Mac) sends L-Super and the one beside it (where
<option> is) sends L-Alt. Niri's MOD key is Super (set via `mod-key "Super"` in
`.config/niri/cfg/input.kdl`). On top of that, xremap adds Mac-style app
shortcuts with per-app rules (super-t/super-w for browser tabs, super-a/c/x/v/z/s
select all/copy/cut/paste/undo/save, alt-backspace / super-backspace word/line
delete — translated to Ctrl+Shift in the terminal and readline keys at the
shell; no cut/undo there since Ctrl+Z suspends programs). Config: `.config/xremap/config.yml` (hot-reloads on
save). Noctalia is the shell: bar, launcher (mod+space), lock/idle, session menu,
and it themes niri's colors. The niri config uses CachyOS's structure:
`config.kdl` + `cfg/*.kdl` modules.

Don't bother with: Toshy (wants the whole modifier row) or a Ctrl/Alt XKB swap
with Ctrl as mod (niri's Mod+letter binds globally eat Ctrl+L/F/S/R in every app).

xremap setup:
```bash
paru -S xremap-niri-bin
echo 'KERNEL=="uinput", GROUP="input", MODE="0660"' | sudo tee /etc/udev/rules.d/99-xremap.rules
sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=uinput
sudo gpasswd -a $USER input   # log out/in after
systemctl --user enable --now xremap.service   # unit in .config/systemd/user/
```

Wi-Fi lag spikes (RTL8922AE, `rtw89` driver, NetworkManager): games spiked because
of two things. Wi-Fi power save caused constant packet loss, and background scans
stopped all traffic for about 5 seconds every 5 minutes. Both settings live in
the Wi-Fi connection's NetworkManager profile, not in this repo. They survive
reboots, but a reinstall or new Wi-Fi network needs them set again.
```bash
nmcli -f NAME,TYPE connection show             # find your Wi-Fi connection name
iw dev wlan0 link                              # "Connected to" is the current BSSID
nmcli connection modify "<wifi name>" 802-11-wireless.powersave 2
nmcli connection modify "<wifi name>" 802-11-wireless.bssid <bssid>   # stops the scans
nmcli connection up "<wifi name>"
iw dev wlan0 get power_save                    # should say off
```
The BSSID pin locks the connection to one router radio. If Wi-Fi won't connect
(new router, router reset, BSSID changed), this works with no internet:
```bash
nmcli -f 802-11-wireless.bssid connection show "<wifi name>"   # see the current pin
nmcli connection modify "<wifi name>" 802-11-wireless.bssid ""
nmcli connection up "<wifi name>"
```
With a new router, re-pin using its BSSID once connected. Keep the Wi-Fi name and
BSSID out of this public repo.

Bluetooth audio out of sync with video (Shokz OpenFit 2+, AAC): PipeWire tells
apps the earbuds add no delay, so browsers don't hold the video back. A latency
offset on the earbuds' output fixes it; 164 ms is right for the OpenFit 2+.
WirePlumber saves it in `~/.local/state/wireplumber/default-routes`, so it
survives reconnects and reboots, but a reinstall or new earbuds need it set again.
```bash
pactl list cards short          # find the earbuds' bluez_card.XX_XX_XX_XX_XX_XX
pactl set-port-latency-offset bluez_card.<address> headset-output 164000   # microseconds
```
To tune it, play an "audio video sync test" on YouTube: raise the offset if the
beep comes after the flash, lower it if it comes before. Keep the Bluetooth
address out of this public repo.

[Awesome niri](https://github.com/Vortriz/awesome-niri)
- fix ghostty terminfo
  - this might be fixed in Linux by default in the future
- [niri animations](https://github.com/XansiVA/nirimation)


## VPS
1. Create new user
1. Add user to groups
1. Install tailscale
    - Start tailscale and authenticate
    - Make sure tailscale starts on boot up
1. Install ufw
```bash
# Reset UFW to default state (if needed)
sudo ufw --force reset

# Set default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow HTTP and HTTPS
sudo ufw allow http
sudo ufw allow https

# Allow all traffic on Tailscale interface
sudo ufw allow in on tailscale0

# Enable UFW
sudo ufw enable

# Check status
sudo ufw status verbose
```


## Pi-hole
1. Check router settings
    - Go to DHCP Server and set the Pi-hole to a static IP address
    - Set the primary DNS to the pihole and secondary DNS to Cloudflare 1.1.1.1
    - Change the Router's Primary DNS to Cloudflare and secondary to whatever
2. Install Pi-hole
3. Set up auto updates for OS and Pi-hole
    - See Claude chat for more details
4. Install tailscale on Raspberry Pi
    - [Tailscale guide](https://tailscale.com/kb/1114/pi-hole)
5. Install ufw on Raspberry Pi
```bash
# Install UFW
sudo apt install ufw

# Allow local network
sudo ufw allow from 192.168.0.0/24 to any port 53 comment 'DNS from local network'
sudo ufw allow from 192.168.0.0/24 to any port 80 comment 'Pi-hole dashboard local'
sudo ufw allow from 192.168.0.0/24 to any port 22 comment 'SSH from local network'

# Allow Tailscale
sudo ufw allow in on tailscale0 comment 'Allow Tailscale'

# Deny everything else
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Enable firewall
sudo ufw enable
```
6. Permit all orgins on Pi-hole dashboard


## Containers
- brew install --cask docker
- brew install docker
- brew install --cask podman-desktop
- brew install podman
- brew install --cask orbstack
  - Docker alternative for Mac
- brew install --cask container
- brew install lazydocker
