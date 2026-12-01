cd ~/cachyos-niri-noctalia-dotfiles
printf '%s\n' \
'# CachyOS Dotfiles — Niri + Noctalia Shell' \
'' \
'Dokumentasi dan cadangan konfigurasi pribadi untuk **CachyOS** menggunakan Wayland compositor **Niri** (`~/.config/niri/cfg/`) dan **Noctalia Shell**, dioptimalkan untuk **keyboard 60%**.' \
'' \
'## Struktur Direktori' \
'- `niri/` — Konfigurasi modular Niri (`config.kdl` dan `cfg/*.kdl` termasuk custom keybinds 60%).' \
'- `noctalia/` — Pengaturan panel, skema warna, widget, dan plugin Noctalia Shell.' \
'' \
'## Daftar Shortcut Utama (Keyboard 60%)' \
'| Fungsi | Shortcut |' \
'| :--- | :--- |' \
'| App Launcher | `Mod + Space` |' \
'| Terminal (Alacritty) | `Mod + Return` |' \
'| Browser (Firefox) | `Mod + B` |' \
'| File Manager (Dolphin) | `Mod + E` |' \
'| Editor (Code - OSS) | `Mod + V` |' \
'| Noctalia Settings | `Mod + I` |' \
'| Wallpaper Selector | `Mod + W` |' \
'| Control Center | `Mod + S` |' \
'| Session Menu (Power) | `Mod + Shift + Q` |' \
'| Lock Screen | `Mod + Alt + L` |' \
'| Screenshot Area | `Mod + Shift + S` |' \
'| Toggle Tabbed Column | `Mod + Shift + W` |' \
'| Volume (Mute/Down/Up) | `Mod + Alt + 1 / 2 / 3` |' \
'| Brightness (Down/Up) | `Mod + Alt + 4 / 5` |' \
'| Mic Mute | `Mod + Alt + 6` |' \
'' \
'## 1. Cara Install / Restore Konfigurasi Ini' \
'1. Kloning repositori:' \
'   `git clone https://github.com/ramayy-do/cachyos-niri-noctalia.git ~/cachyos-niri-noctalia-dotfiles`' \
'2. Cadangkan konfigurasi lama (opsional):' \
'   `mv ~/.config/niri ~/.config/niri.bak && mv ~/.config/noctalia ~/.config/noctalia.bak`' \
'3. Salin konfigurasi ke `~/.config`:' \
'   `mkdir -p ~/.config/niri ~/.config/noctalia && cp -r ~/cachyos-niri-noctalia-dotfiles/niri/* ~/.config/niri/ && cp -r ~/cachyos-niri-noctalia-dotfiles/noctalia/* ~/.config/noctalia/`' \
'' \
'## 2. Dependensi Keyring (Login GitHub di Code - OSS)' \
'Pasang `gnome-keyring` dan `libsecret`:' \
'`sudo pacman -S --needed gnome-keyring libsecret`' \
'Pastikan `spawn-at-startup "gnome-keyring-daemon" "--start" "--components=secrets"` ada di `niri/cfg/autostart.kdl`.' \
'' \
'## 3. Cara Update Backup ke GitHub' \
'`cp -r ~/.config/niri/* ~/cachyos-niri-noctalia-dotfiles/niri/ && cp -r ~/.config/noctalia/* ~/cachyos-niri-noctalia-dotfiles/noctalia/ && cd ~/cachyos-niri-noctalia-dotfiles && git add . && git commit -m "Update config" && git push`' \
> README.md
