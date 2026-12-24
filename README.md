# Let's Note CF-SV1 — Arch Linux setup (Dec 2026)

Panasonic Let's Note CF-SV1 (Tiger Lake, 256 GB, JIS keyboard), dual-boot Windows 11 + Arch Linux,
Hyprland 0.55+ (Lua config) with end-4's dots ("illogical-impulse"), fish as login shell.

This is the **final working state**, written so it can be replayed on a fresh install.
Shell commands are for **fish** (`; and` instead of `&&`) unless marked otherwise.

---

## 0. Quick reference — what each key does

| Key | Action |
|---|---|
| Fn+F1 / F2 | Brightness (end-4 default) |
| Fn+F3 | Toggle home VPN (WireGuard) + notification |
| Fn+F4 / F5 / F6 | Mute / volume (end-4 default) |
| Fn+F7 | Lock screen (end-4 lock, same as Super+L) |
| Fn+F8 | Sleep (suspend) |
| Fn+F9 | Toggle power profile performance ↔ balanced (also switches panafanpwr eco/perf) |
| Fn+F10 | Toggle end-4 Night Light (+ notification) |
| Fn+F12 | Screenshot → clipboard as PNG (Ctrl+Fn+F12 saves to file) |
| Super+Shift+S | Area screenshot (end-4 default) |
| カタカナ/ひらがな (bottom right) | Toggle kitty quick-access dropdown terminal |
| 半角/全角 or Ctrl+Space | Japanese input on/off |
| 変換 / 無変換 / F6–F10 | Mozc conversion keys (stock MS-IME behaviour) |
| Shift+英数 (Caps key) | Caps Lock (JIS convention) |
| Super+V | Clipboard history (end-4, cliphist) |
| Alt+V (in fish) | Clipboard history inside the terminal (`clip`) |
| Ctrl+Shift+T / Q / →← | kitty: new tab / close tab / switch tab |
| Super+/ | end-4 keybind cheat sheet |
| Ctrl+Alt+F2 | Plain text console (escape hatch) |

---

## 1. Windows prep (before installing Arch)

1. Back up the BitLocker recovery key (aka.ms/myrecoverykey), then turn BitLocker **off** and wait for decryption
   (Control Panel → BitLocker → 無効). Changing Secure Boot with BitLocker on triggers the recovery screen.
2. Turn off Fast Startup: Control Panel → 電源オプション → 電源ボタンの動作を選択する → 高速スタートアップを有効にする (uncheck).
3. Disk Management → shrink C: by **150000 MB** (Windows keeps ~85 GB).
4. Write the Arch ISO to USB (on macOS):
   ```sh
   diskutil unmountDisk /dev/diskN
   sudo dd bs=4m if=archlinux-YYYY.MM.DD-x86_64.iso of=/dev/diskN status=progress
   ```
5. Shift+Restart → トラブルシューティング → 詳細オプション → UEFI ファームウェアの設定 → Security → **Secure Boot: Disabled** → F10.
   Boot the USB with F12 (or BIOS Exit → Boot Override). BIOS setup = F2.

Notes:
- BIOS updates for this machine are Windows-only (keep Windows around for those).
- Windows partitions: p1 EFI 100 MiB (fat32), p2 MSR 16 MiB, p3 Windows ~81 GiB, p4 recovery 1.3 GiB.

---

## 2. Arch install (archinstall)

In the live ISO:
```sh
loadkeys jp106
iwctl            # station wlan0 connect "SSID"
archinstall
```
Choices used:
- Locales: keyboard `jp106`, timezone `America/Vancouver`
- Disk: **Manual partitioning**
  - existing EFI partition (nvme0n1p1, 100 MiB): **don't format**, mount at `/boot` (used with systemd-boot — note the ESP is small, see §2a)
  - free space → new **btrfs** partition, compression on (zstd), CoW **on**, subvolumes:
    `@ → /`, `@home → /home`, `@log → /var/log`, `@pkg → /var/cache/pacman/pkg`, `@.snapshots → /.snapshots`
  - leave every Windows partition alone
- Bootloader: **systemd-boot**
- Swap: zram (default)
- User with superuser (sudo)
- Profile: minimal (Hyprland via end-4 afterwards)
- Applications → Audio: pipewire, Bluetooth on
- Network: NetworkManager (default backend)

### 2a. Bootloader notes (systemd-boot, 100 MiB ESP)
```sh
sudo efibootmgr                      # put "Linux Boot Manager" first
sudo efibootmgr -o XXXX,YYYY
df -h (bootctl --print-esp-path)     # watch ESP free space
```
If the ESP gets full: in `/etc/mkinitcpio.d/linux.preset` set `PRESETS=('default')`, delete
`initramfs-linux-fallback.img` from the ESP and its entry in `loader/entries/`.
Default entry: press `d` on Arch in the boot menu, or set `default` / `timeout` in `loader/loader.conf`.

Optional — quieter boot / hide the harmless `ucsi_acpi: failed to reset PPM` message:
```sh
echo "blacklist ucsi_acpi" | sudo tee /etc/modprobe.d/no-ucsi.conf; and sudo mkinitcpio -P
# or add `quiet loglevel=3` to the options line in loader/entries/*.conf
```

---

## 3. First boot: network, end-4, base packages

```sh
nmtui                                   # or: nmcli device wifi connect "SSID" --ask
sudo pacman -Syu
sudo pacman -S --needed git base-devel mesa vulkan-intel intel-media-driver sof-firmware \
    pipewire pipewire-pulse wireplumber brightnessctl libnotify playerctl \
    noto-fonts-cjk ttf-jetbrains-mono-nerd kitty wev nmap openssh wireguard-tools
git clone https://github.com/end-4/dots-hyprland
cd dots-hyprland; and ./setup install
```
(end-4 installs yay, quickshell, fish config, starship, etc.)

**Gotcha:** end-4 puts its own Python venv first in PATH. Scripts that need system Python modules
(e.g. `powerprofilesctl`, which needs `python-gobject`) must call `/usr/bin/python3` explicitly.
```sh
sudo pacman -S --needed python-gobject
```

---

## 4. Login, shell, keyring

Login shell = fish:
```sh
chsh -s /usr/bin/fish
```
Auto-start Hyprland on TTY1 (`~/.config/fish/conf.d/hyprland-autostart.fish`):
```sh
mkdir -p ~/.config/fish/conf.d
printf '%s\n' 'if status is-login' '    if test -z "$WAYLAND_DISPLAY"; and test "$XDG_VTNR" = 1' '        exec start-hyprland' '    end' 'end' > ~/.config/fish/conf.d/hyprland-autostart.fish
```
(Use `start-hyprland`, not `Hyprland`. Ctrl+Alt+F2 still gives a normal console.)

Unlock GNOME keyring at TTY login (PAM):
```sh
sudo cp /etc/pam.d/login /etc/pam.d/login.bak
sudo sed -i '/^auth.*system-local-login/a auth       optional     pam_gnome_keyring.so' /etc/pam.d/login
sudo sed -i '/^session.*system-local-login/a session    optional     pam_gnome_keyring.so auto_start' /etc/pam.d/login
```

Touchpad sensitivity shortcut (fish function):
```sh
function sens; hyprctl eval "hl.config({ input = { sensitivity = $argv[1] } })"; end; funcsave sens
```

Shutdown/logout hygiene:
```sh
sudo mkdir -p /etc/systemd/logind.conf.d /etc/systemd/system.conf.d
printf '%s\n' '[Login]' 'KillUserProcesses=yes' | sudo tee /etc/systemd/logind.conf.d/kill-user.conf
printf '%s\n' '[Manager]' 'DefaultTimeoutStopSec=10s' | sudo tee /etc/systemd/system.conf.d/timeout.conf
```

---

## 5. Hyprland config (Lua, end-4)

Never edit `~/.config/hypr/hyprland/*` (end-4 overwrites it). User overrides go in
`~/.config/hypr/custom/{general,env,keybinds,execs}.lua`. After edits:
```sh
hyprctl reload; and hyprctl configerrors
```
Live testing: `hyprctl eval '<lua>'` (the old `hyprctl keyword` doesn't work with Lua configs).

### 5a. `custom/general.lua` — keyboard, touchpad, mouse, monitors
```lua
-- my CF-SV1 overrides
hl.config({
  input = {
    kb_layout = "jp",
    numlock_by_default = false,
    sensitivity = 0.45,
    accel_profile = "adaptive",
  },
})

-- Razer Orochi V2: no acceleration
hl.device({ name = "razer-orochi-v2-mouse", accel_profile = "flat" })
hl.device({ name = "razer-orochi-v2-1", accel_profile = "flat" })

-- monitors: Dell above (1.25), laptop centered below (1)
hl.monitor({ output = "desc:Dell Inc. DELL S2721QS 40WSZY3", mode = "3840x2160@60", position = "0x0", scale = 1.25 })
hl.monitor({ output = "eDP-1", mode = "1920x1200@60", position = "576x1728", scale = 1 })
hl.config({ xwayland = { force_zero_scaling = true } })   -- X11 apps sharp (but small) on scaled screens
```
Scaling notes:
- Positions are in *scaled* pixels: Dell at 1.25 = 3072×1728, so the laptop goes at x = (3072 − 1920) / 2 = 576, y = 1728.
- Pick scales that divide the resolution evenly (3840×2160 ÷ 1.25 = 3072×1728). 1.5 on the Dell was too big.
- Native Wayland apps (Firefox, kitty, Qt 6, Electron in Wayland mode) render fractional scales sharply;
  GTK 3 slightly soft; XWayland apps blurry unless `force_zero_scaling`.
  List XWayland windows: `hyprctl clients | grep -B10 "xwayland: 1" | grep -E "class:|title:"`
- Test layouts live with `hyprctl eval 'hl.monitor({...})'` before saving (eval changes are lost on reload/reboot).
TTY keyboard layout too:
```sh
sudo localectl set-keymap jp106
sudo localectl set-x11-keymap jp
```

### 5b. `custom/env.lua` — input method env
```lua
-- Japanese input (fcitx5) — do NOT set GTK_IM_MODULE on Wayland
hl.env("XMODIFIERS", "@im=fcitx")
hl.env("QT_IM_MODULE", "fcitx")
hl.env("SDL_IM_MODULE", "fcitx")
```

### 5c. `custom/keybinds.lua` — Fn keys, VPN, dropdown terminal
```lua
-- CF-SV1 spare Fn keys
hl.bind("XF86Sleep", hl.dsp.exec_cmd("loginctl lock-session"))                               -- Fn+F7 (end-4 lock)
hl.bind("XF86Launch1", hl.dsp.exec_cmd("systemctl suspend"))                                 -- Fn+F8 sleep
hl.bind("XF86Battery", hl.dsp.exec_cmd(os.getenv("HOME") .. "/.local/bin/toggle-power"))      -- Fn+F9
hl.bind("XF86Suspend", hl.dsp.exec_cmd(os.getenv("HOME") .. "/.local/bin/toggle-nightlight")) -- Fn+F10
hl.bind("XF86Display", hl.dsp.exec_cmd(os.getenv("HOME") .. "/.local/bin/toggle-vpn"))        -- Fn+F3

-- カタカナ/ひらがな: quick dropdown terminal
hl.bind("Hiragana_Katakana", hl.dsp.exec_cmd("kitten quick-access-terminal"))
```
(end-4 already binds brightness/volume/media keys. Ctrl+Shift+Esc is end-4's task manager —
it falls back to gnome-system-monitor / plasma-systemmonitor / btop; install one if wanted.)

Keep logind from acting on the suspend/hibernate keys (Fn+F10 sends XF86Suspend; otherwise logind suspends on it).
Key names: F3 = XF86Display, F7 = XF86Sleep, F8 = XF86Launch1, F9 = XF86Battery, F10 = XF86Suspend, F12 = Print
(check with `wev`; keys already bound in Hyprland don't show there — use `sudo libinput debug-events --show-keycodes`).
```sh
sudo mkdir -p /etc/systemd/logind.conf.d
printf '%s\n' '[Login]' 'HandleSuspendKey=ignore' 'HandleHibernateKey=ignore' | sudo tee /etc/systemd/logind.conf.d/fn-keys.conf
# reboot to apply (restarting systemd-logind can end the session)
```

### 5d. Helper scripts (`~/.local/bin`)
```sh
mkdir -p ~/.local/bin

# Fn+F9: power profile toggle (uses system python because of end-4's venv)
printf '%s\n' '#!/bin/sh' 'P="/usr/bin/python3 /usr/bin/powerprofilesctl"' 'cur=$($P get)' 'if [ "$cur" = "performance" ]; then next=balanced; else next=performance; fi' '$P set "$next"' 'notify-send "Power profile" "$next"' > ~/.local/bin/toggle-power

# Fn+F3: VPN toggle
printf '%s\n' '#!/bin/sh' 'C=letsnote' 'if nmcli -t -f NAME connection show --active | grep -qx "$C"; then' '  nmcli connection down "$C" >/dev/null && notify-send -a VPN -i network-vpn-disconnected "VPN off" "Disconnected from home"' 'else' '  if nmcli connection up "$C" >/dev/null; then' '    notify-send -a VPN -i network-vpn "VPN on" "Connected to home"' '  else' '    notify-send -a VPN -u critical -i dialog-error "VPN" "Failed to connect"' '  fi' 'fi' > ~/.local/bin/toggle-vpn

chmod +x ~/.local/bin/toggle-power ~/.local/bin/toggle-vpn
```

Fn+F7 uses `loginctl lock-session` (end-4's Quickshell lock, same as Super+L / sleep / idle) — plain `hyprlock`
looks different. Keep only one bind per key: an old inline XF86Launch1 power toggle once survived and made F8 toggle power.
Check with `grep -n "XF86" ~/.config/hypr/custom/keybinds.lua`.

**Fn+F10 Night Light** — toggles end-4's own Night Light (button stays in sync). end-4's service has no IPC hook,
so add one (edits an end-4 file: re-apply after end-4 updates; `.bak` to undo):
```sh
cp ~/.config/quickshell/ii/services/Hyprsunset.qml ~/.config/quickshell/ii/services/Hyprsunset.qml.bak
grep -q "^import Quickshell.Io" ~/.config/quickshell/ii/services/Hyprsunset.qml; or sed -i '0,/^import Quickshell/s//import Quickshell.Io\nimport Quickshell/' ~/.config/quickshell/ii/services/Hyprsunset.qml
python3 -c '
import pathlib
p = pathlib.Path.home() / ".config/quickshell/ii/services/Hyprsunset.qml"
s = p.read_text().rstrip()
assert s.endswith("}")
s = s[:-1] + "\n    IpcHandler {\n        target: \"nightLight\"\n        function toggle(): void { root.toggleTemperature(); }\n    }\n}\n"
p.write_text(s)
'
qs -c ii ipc show | grep -A3 nightLight     # must list nightLight / toggle

printf '%s\n' '#!/bin/sh' '# Fn+F10: toggle end-4 Night Light (same as its button)' 'qs -c ii ipc call nightLight toggle' 'sleep 0.3' 'if [ "$(hyprctl hyprsunset temperature 2>/dev/null)" != 6000 ]; then s=on; else s=off; fi' 'notify-send -a "Night light" -i weather-clear-night "Night light" "$s"' > ~/.local/bin/toggle-nightlight
chmod +x ~/.local/bin/toggle-nightlight
```
(end-4 Night Light = `hyprctl hyprsunset temperature <N>`; 6000 = off.)

### 5e. kitty — dropdown terminal, tabs, clipboard picker

**Dropdown** (`~/.config/kitty/quick-access-terminal.conf`):
```
edge top
lines 32
kitty_conf kitty.conf
kitty_override background_opacity=0.85
hide_on_focus_loss no
focus_policy on-demand
start_as_hidden yes
```
Pre-start it hidden at login so the first open is instant (`custom/execs.lua`):
```sh
printf '%s\n' '' '-- pre-start the kitty dropdown hidden' 'hl.on("hyprland.start", function ()' '    hl.exec_cmd("kitten quick-access-terminal")' 'end)' >> ~/.config/hypr/custom/execs.lua
```
- Uses end-4's kitty.conf, so it also gets the tabs below. Changes apply after `pkill -f quick-access-terminal`.
- `focus_policy on-demand` is needed: the default (exclusive) keeps typing going to the dropdown even after
  clicking another window.
- The dropdown is on the layer-shell *overlay* layer, so it draws over end-4's overview/clipboard picker (*top* layer).
  This kitty version has no `layer` option → use `clip` (below) for clipboard history inside the dropdown.

**Tabs for all kitty windows** (macOS-style, colors from end-4's palette).
`~/.config/kitty/tabs.conf`, included from kitty.conf (separate file so end-4 updates only lose one line):
```sh
printf '%s\n' '# tab bar like macOS (slanted, centered, always shown)' 'tab_bar_edge top' 'tab_bar_style slant' 'tab_bar_align center' 'tab_bar_min_tabs 1' 'tab_activity_symbol none' 'tab_title_template "{fmt.fg.tab} {index}  {title[:22]} "' 'active_tab_title_template "{fmt.fg.tab} {index}  {title[:22]} "' 'tab_title_max_length 24' 'active_tab_font_style bold' 'include tab-colors.conf' > ~/.config/kitty/tabs.conf
printf '%s\n' '' 'include tabs.conf' >> ~/.config/kitty/kitty.conf
```
Tab colors (`~/.config/kitty/tab-colors.conf`) from end-4's generated palette — without them kitty's defaults
give unreadable dark text on grey. **Rerun after changing the wallpaper:**
```sh
sudo pacman -S --needed jq
set f (find ~/.local/state/quickshell -name "colors.json" | head -1); echo "file: $f"   # must print a path, else jq hangs
printf '%s\n' "active_tab_foreground   "(jq -r .on_primary $f) "active_tab_background   "(jq -r .primary $f) "inactive_tab_foreground "(jq -r .on_surface_variant $f) "inactive_tab_background "(jq -r .surface_container $f) "tab_bar_background      "(jq -r .surface $f) > ~/.config/kitty/tab-colors.conf
```
Reload kitty config: Ctrl+Shift+F5.
Tab keys (kitty Linux defaults = Mac Cmd keys with Ctrl+Shift): Ctrl+Shift+T new, Ctrl+Shift+→/← switch,
Ctrl+Shift+Q close. Terminal shortcuts use Ctrl+Shift because plain Ctrl+letter goes to the program
(Ctrl+C, Ctrl+W, …); copy/paste = Ctrl+Shift+C / Ctrl+Shift+V (use Ctrl+Shift+V in hidden password prompts).

**Clipboard history in the terminal — `clip` / Alt+V** (fish + fzf, reads end-4's cliphist):
```sh
sudo pacman -S --needed fzf
function clip; cliphist list | fzf --no-sort --height 40% --reverse | cliphist decode | wl-copy; and commandline -i (wl-paste -n); commandline -f repaint; end; funcsave clip
echo 'bind alt-v clip' >> ~/.config/fish/config.fish
```
Type `clip` or press Alt+V, search, Enter → inserted at the cursor.
Alternative not taken: run the dropdown as a Hyprland scratchpad (normal window, so popups draw above it).

### 5f. Screenshots
end-4 binds Print (Fn+F12) to a clipboard-only screenshot (no file, no notification); Ctrl+Print saves.
Override so the clipboard is typed as PNG (Firefox only pastes it as an image then):
```sh
printf '%s\n' '' '-- Fn+F12: clipboard screenshot as a real PNG' 'hl.unbind("Print")' 'hl.bind("Print", hl.dsp.exec_cmd("sh -c \'grim - | wl-copy --type image/png\'"))' >> ~/.config/hypr/custom/keybinds.lua
```
Check: `sleep 5; wl-paste --list-types` and press Fn+F12 during the wait → `image/png`.
(Copying anything afterwards replaces it.) Bound keys never reach `wev`; use
`sudo libinput debug-events --show-keycodes` to see them. Some sites don't accept pasted images from
Firefox on Linux — use the attach button or drag the file instead.

### 5g. Wallpaper
Ctrl+Super+T (picker) or `~/.config/quickshell/ii/scripts/colors/switchwall.sh /path/to/image` — regenerates accent colors.

---

## 6. Touchpad — patched libinput (smaller circular-scroll ring)

libinput ≥1.32 does circular scrolling on the CF-SV1 out of the box, but the ring width is hard-coded
(`CIRCULAR_SCROLL_RING_WIDTH_MM 8.0` in `src/evdev-mt-touchpad-circular-scroll.c`). Rebuild with a smaller value:
```sh
sudo pacman -S --needed base-devel devtools
pkgctl repo clone --protocol=https libinput
cd ~/libinput
gpg --import keys/pgp/*.asc        # or: gpg --keyserver hkps://keyserver.ubuntu.com --recv-keys D7D87F1F4D766DC1
makepkg -o -f --nocheck -s; and set f (find src -name evdev-mt-touchpad-circular-scroll.c); and sed -i 's/RING_WIDTH_MM 8.0/RING_WIDTH_MM 4.0/' $f; and grep RING_WIDTH_MM $f; and makepkg -eif --nocheck -s
sudo sed -i 's/^#IgnorePkg *=.*/IgnorePkg = libinput/' /etc/pacman.conf
```
(4.0 = current choice; 2.0 was being tried. Re-run after `git pull` when a new libinput comes out.)
Check which build is installed: `pacman -Qi libinput | grep -E "Packager|Build Date"` (self-built = "Unknown Packager").

Tip: libinput decides scroll vs pointer at touch-down — start pointer swipes a bit toward the centre.

**Upstream work:** branch `circular-scroll-ring-width` in `~/libinput-upstream` (Mac) adds an
`AttrCircularScrollRingWidth=N` quirk (whole mm, 1–30; changed from N.N after review) (script `add-ring-width-quirk.py`). Fork: gitlab.freedesktop.org/flimflamphlegm/libinput.
MR open; second commit sets the CF-SV1 to 2 mm. Tested on the laptop (`meson setup builddir; ninja -C builddir`, then
`sudo ./builddir/libinput-debug-events --device /dev/input/event7 --verbose` shows `ring width 2mm from quirk`;
touchpad = Synaptics TM3562-003, event7). Maintainer (Peter Hutterer) OK to merge; long-term idea: scale by touchpad size.
Local override once merged (`/etc/libinput/local-overrides.quirks`):
```
[CF-SV1 circular scroll ring]
MatchUdevType=touchpad
MatchDMIModalias=dmi:*svnPanasonicCorporation*:pnCFSV1*
AttrCircularScrollRingWidth=2
```

---

## 7. Fan / power — panafanpwr

The SV1 ships capped at ~10 W ("eco" via DPTF) with the fan always running; panafanpwr writes the EC.
```sh
sudo pacman -S --needed acpi_call power-profiles-daemon
echo acpi_call | sudo tee /etc/modules-load.d/acpi_call.conf
yay -S panafanpwr
sudo systemctl enable --now panafanpwrd.socket panafanpwrd-ppd.service power-profiles-daemon
sudo systemctl enable panafanpwrd-resume.service

# start at boot WITHOUT an ordering cycle (multi-user.target caused one — use graphical.target)
sudo systemctl set-default graphical.target
sudo systemctl add-wants graphical.target panafanpwrd-ppd.service

# don't hang shutdown waiting on the python daemon
sudo mkdir -p /etc/systemd/system/panafanpwrd-ppd.service.d
printf '%s\n' '[Service]' 'TimeoutStopSec=5s' 'KillMode=mixed' | sudo tee /etc/systemd/system/panafanpwrd-ppd.service.d/stop.conf
sudo systemctl daemon-reload
```
Check (run `systemctl` first — `panafanpwr status` itself starts the daemon):
```sh
systemctl is-active panafanpwrd-ppd.service
journalctl -b --no-pager | grep -i "ordering cycle"     # should be empty
panafanpwr status
```
Manual control: `panafanpwr fan-profile quiet|cool`, `panafanpwr fan-speed 0-100` (0 = auto),
`panafanpwr power-mode perf|eco`. Per-profile defaults in `/etc/panafanpwrd.conf`
(`[platform.CFSV1-2.profile.performance]` etc.). performance → perf, balanced/power-saver → eco.

---

## 8. Japanese input — fcitx5 + Mozc (stock, Windows-like)

```sh
sudo pacman -S --needed fcitx5-im fcitx5-mozc noto-fonts-cjk
pkill fcitx5; pkill mozc_server
mkdir -p ~/.config/fcitx5
printf '%s\n' '[Groups/0]' 'Name=Default' 'Default Layout=jp' 'DefaultIM=mozc' '' '[Groups/0/Items/0]' 'Name=keyboard-jp' 'Layout=' '' '[Groups/0/Items/1]' 'Name=mozc' 'Layout=' '' '[GroupOrder]' '0=Default' > ~/.config/fcitx5/profile
fcitx5 -d
```
- Plus the env vars in §5b. fcitx5 must start with Hyprland (end-4 does NOT start it) — add to `custom/execs.lua`
  (Lua config has no `exec_once`; startup commands go in an `hyprland.start` handler):
  ```sh
  printf '%s\n' '' '-- Japanese input' 'hl.on("hyprland.start", function ()' '    hl.exec_cmd("fcitx5 -d --replace")' 'end)' >> ~/.config/hypr/custom/execs.lua
  ```
- Mozc: `/usr/lib/mozc/mozc_tool --mode=config_dialog` → Keymap style **MS-IME** (default).
- After changing Mozc settings always: `pkill mozc_server; fcitx5 -r -d` (the server caches the old keymap).
- Stuck in Japanese and can't type a command? Ctrl+Space / 半角/全角, or Ctrl+Alt+F2 → `pkill fcitx5`.
- Full reset: `pkill fcitx5; pkill mozc_server; rm -rf ~/.config/fcitx5 ~/.config/mozc`, then the block above.

Behaviour (= Windows MS-IME): 半角/全角 on/off, 変換 convert/next candidate, 無変換 cycles
にほん → ニホン → ﾆﾎﾝ, F6–F10 hiragana/katakana/half-katakana/full-alpha/half-alpha.

**Known limitation:** Shift+カタカナ/ひらがな (katakana *mode* before typing) is ignored by Mozc
(fcitx5-mozc 3.35.6354.2): key arrives fine (`key_trace` shows `Shift+Hiragana_Katakana`, rewritten to Mozc
`Katakana`), works mid-word, but `result:0` with empty preedit. Long-standing Mozc-on-Linux issue — use F7/無変換.
Alt+カタカナ/ひらがな sends `Romaji`; Mozc has no romaji/kana-input toggle command (set in General instead).
Debug tool: `fcitx5 --verbose='key_trace=5'`.

---

## 9. Network — mDNS, WireGuard (PiVPN), home LAN

mDNS (`*.local` names):
```sh
sudo pacman -S --needed avahi nss-mdns
sudo systemctl enable --now avahi-daemon
sudo sed -i 's/^hosts: mymachines /hosts: mymachines mdns_minimal [NOTFOUND=return] /' /etc/nsswitch.conf
```

WireGuard client from PiVPN (each device gets its own profile):
```sh
# on the Pi:  pivpn add   (name: letsnote)  → ~/configs/letsnote.conf
scp pi@raspberrypi.local:~/configs/letsnote.conf ~/Downloads/
sudo nmcli connection import type wireguard file ~/Downloads/letsnote.conf
nmcli connection modify letsnote connection.autoconnect no
nmcli -f connection.autoconnect connection show letsnote   # verify: must say no (it was still yes once → VPN came up at boot)
```
Toggle with Fn+F3. Check: `sudo wg show` (recent handshake).

Home network facts (after the router reset):
- Router/gateway `192.168.1.254`; Pi 4 (PiVPN + Pi-hole) `192.168.1.68`, `pi@raspberrypi.local`
- Pi Zero runs motionEyeOS (shows as `meye-…`, not as a Raspberry Pi in nmap)
- **The VPN outage was the Pi's stale static gateway (192.168.1.7).** Fix on the Pi:
  ```sh
  sudo nmcli connection modify "Wired connection 1" ipv4.gateway 192.168.1.254
  sudo nmcli connection up "Wired connection 1"
  ```
  Better long-term: DHCP reservations on the router for the Pi 4 and the camera, then set the Pi to `ipv4.method auto`.
- Find devices: `sudo nmap -sn 192.168.1.0/24`
- `pivpn -d` = PiVPN self-check (doesn't check the gateway).

---

## 10. Bluetooth audio (AirPods / Nothing Ear)

```sh
sudo pacman -S --needed bluez bluez-utils
sudo systemctl enable --now bluetooth
```
Pair (put the buds in pairing mode first — AirPods: open case, hold the back button until it flashes white):
```sh
bluetoothctl
# inside:
power on
agent on
default-agent
scan on
pair XX:XX:XX:XX:XX:XX
trust XX:XX:XX:XX:XX:XX       # auto-reconnect later
connect XX:XX:XX:XX:XX:XX
quit
```
(end-4's sidebar Bluetooth panel works too.) If AirPods won't pair/connect:
```sh
sudo sed -i 's/^#\?ControllerMode *=.*/ControllerMode = bredr/' /etc/bluetooth/main.conf
sudo systemctl restart bluetooth
```

Check the active codec / available codecs:
```sh
pactl list sinks | grep -E "Name:|bluez5.codec"
pactl list cards | grep -iE "a2dp-sink|headset-head-unit|Active Profile"
```
- Nothing Ear on this laptop: **AAC** active (SBC, SBC-XQ, AAC offered; no LDAC). LDAC only shows up if it's
  enabled on the buds in the Nothing X app (then reconnect) and the model supports it; verify PipeWire side with
  `pacman -Qi libspa-bluetooth | grep -i depends` (look for `ldacbt`).
- Switch codec: `pactl send-message /card/bluez_card.XX_XX_XX_XX_XX_XX bluez5/set-codec ldac`
- msbc/cvsd = headset mode (mic in use) → low quality until the mic is released.

---

## 10a. Apps & Japanese study

**Firefox**
- Ctrl+1…9 tab switching: Linux Firefox hard-codes Alt+1…9 (no about:config option). Add-on
  "SelectTab Shortcut Override" (or "Ctrl+Number to switch tabs") adds Ctrl+number.
- Runs natively on Wayland (`about:support` → Window Protocol = wayland).

**Japanese study setup**
- Anki + AnkiConnect (add-on code `2055492159`; Anki must be running to mine). Anki needs `mpv` for card audio:
  `sudo pacman -S mpv`.
- Yomitan (Firefox add-on) + dictionaries (JMdict, pitch accent, frequency), Anki fields mapped (Lapis/Kiku note types).
- asbplayer: works on Firefox, but **the Firefox version can't record audio from DRM streams** (Netflix, Disney+, Prime) —
  cards get sentence + screenshot only. YouTube/non-DRM fine. For DRM sites: `sudo pacman -S chromium`, add asbplayer +
  Yomitan there (export/import Yomitan settings), run with `--ozone-platform=wayland`.
- Local video: mpv + mpvacious. Manga: mokuro. Books: ッツ Ebook Reader. VNs/games: OCR (owocr) — Textractor is Windows-only.

## 11. Misc notes

- Caps Lock on JIS = **Shift+英数**.
- Clipboard: cliphist, default 750 entries, persistent; `cliphist wipe` to clear.
- Timezone: America/Vancouver shows as MST (BC on permanent UTC−7) — correct.
- end-4 has fish dependencies (e.g. its btop fallback runs `fish -c`) — keep fish installed even if switching shells.
- Windows dual-boot clock: if time is off after booting Windows, set `RealTimeIsUniversal` in the Windows registry.

## 12. Open items

- [x] libinput MR: built & tested on the laptop, integer revision pushed (a29572a4) — waiting for merge
- [ ] Optional: libinput follow-up — ring width scaled by touchpad size (maintainer's long-term idea)
- [ ] Optional: report the Mozc Shift+カタカナ/ひらがな issue at github.com/fcitx/mozc with the key traces
- [ ] Optional: DHCP reservations for the Pi 4 and the motionEye camera
- [ ] Optional: report panafanpwr shutdown hang upstream (todo.sr.ht/~szern/panafanpwr)
- [ ] Deferred: fish → zsh migration

---

## 13. Optional — not set up yet

### Tether — iPhone integration (github.com/zackb/tether)
Open-source app that brings iPhone features to Wayland/Hyprland: clipboard sync, file transfer, reading and
replying to SMS/iMessage, notification mirroring, calls, Continuity Camera, OTP codes.
Wi-Fi does clipboard/files/OTP (needs the iOS app); Bluetooth does messages/notifications/calls (no iOS app needed).
Needs BlueZ 5.86+ with the experimental bearer API; notification mirroring needs iOS 19+ and an adapter with
BR/EDR Secure Connections.
```sh
yay -S tether
tether bt setup                 # prints the one-time system steps still needed — do those
tether bt devices               # find the iPhone's address
tether bt pair <address>
tether bt connection            # check what's working
systemctl --user enable --now tetherd.service
tether status
```
Wi-Fi pairing with the iOS app: `tether pending`, then `tether accept <fingerprint>`.
If a firewall is running, allow 5134/tcp and 5353/udp. Terminal UI: `tether-tui` (vim keys, `?` for help).
Call audio: `tether --bt-phone-audio here` / `phone`.

### AirPods extras (LibrePods)
Battery levels, ear detection and noise-control switching don't work on Linux by default. Third-party tools
such as LibrePods add them — optional, not installed.
