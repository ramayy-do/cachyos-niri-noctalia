# cachyos-niri-noctalia

![Stars](https://img.shields.io/github/stars/ramayy-do/cachyos-niri-noctalia?color=dd864a&labelColor=1b1b25&style=for-the-badge)
![Forks](https://img.shields.io/github/forks/ramayy-do/cachyos-niri-noctalia?color=bf616a&labelColor=1b1b25&style=for-the-badge)
![OS](https://img.shields.io/badge/OS-CachyOS-00a896?style=for-the-badge&labelColor=1b1b25)
![Compositor](https://img.shields.io/badge/Compositor-Niri-88c0d0?style=for-the-badge&labelColor=1b1b25)

[cachyos-niri-noctalia](https://github.com/ramayy-do/cachyos-niri-noctalia) adalah konfigurasi *dotfiles* pribadi untuk **[CachyOS](https://cachyos.org/)** yang memadukan *scrollable-tiling Wayland compositor* **[Niri](https://github.com/YaLTeR/niri)** dengan **[Noctalia Shell](https://github.com/noctalia-dev/noctalia-shell)** dan layar login **[SDDM](https://github.com/sddm/sddm)** bertema **[sddm-astronaut-theme](https://github.com/Keyitdev/sddm-astronaut-theme)**.

Konfigurasi ini dirancang dengan estetika monokrom minimalis dan **dioptimalkan khusus untuk keyboard 60%**, sehingga seluruh navigasi jendela, kontrol media, hingga manajemen daya dapat dilakukan cepat tanpa harus bergantung pada tombol navigasi terpisah.

## Preview

![Desktop Clean](./assets/desktop-clean.png)

<details>
<summary><h2>Detailed previews</h2></summary>

**Niri Scrollable Tiling**|**Noctalia Media Center**
|:--:|:--:|
![niri-tiling](./assets/niri-tiling.jpeg)|![noctalia-media](./assets/noctalia-media.png)
**SDDM Login Screen (Japanese Aesthetic)**|**Clean Monochrome Desktop**
![sddm-login](./assets/sddm-login.jpeg)|![desktop-clean](./assets/desktop-clean.png)

</details>

## Repository Structure

- [`niri/`](./niri/) — Konfigurasi utama Niri (`config.kdl`) beserta modul pecahan di `cfg/*.kdl` (keybinds 60%, autostart, window rules, layout).
- [`noctalia/`](./noctalia/) — Konfigurasi panel atas, kontrol media, skema warna, dan plugin Noctalia Shell.
- [`sddm/`](./sddm/) — Konfigurasi sistem `/etc/sddm.conf.d/` untuk mengaktifkan tema SDDM dan virtual keyboard.
- [`sddm-theme/`](./sddm-theme/) — File [`metadata.desktop`](./sddm-theme/metadata.desktop) yang menyimpan preset sub-tema aktif (`japanese_aesthetic.conf`).
- [`assets/`](./assets/) — Kumpulan *screenshot* tampilan desktop dan layar login.

## Keybindings (60% Keyboard Layout)

| Action | Keybind |
| :--- | :--- |
| App Launcher | `Mod + Space` |
| Terminal (Alacritty) | `Mod + Return` |
| Browser (Firefox) | `Mod + B` |
| File Manager (Dolphin) | `Mod + E` |
| Code Editor (Code - OSS) | `Mod + V` |
| Noctalia Settings | `Mod + I` |
| Wallpaper Selector | `Mod + W` |
| Control Center | `Mod + S` |
| Power / Session Menu | `Mod + Shift + Q` |
| Lock Screen | `Mod + Alt + L` |
| Area Screenshot | `Mod + Shift + S` |
| Toggle Tabbed Column | `Mod + Shift + W` |
| Volume (Mute / Down / Up) | `Mod + Alt + 1 / 2 / 3` |
| Brightness (Down / Up) | `Mod + Alt + 4 / 5` |
| Microphone Mute | `Mod + Alt + 6` |

## Installation

### 1. Clone Repository

```fish
git clone [https://github.com/ramayy-do/cachyos-niri-noctalia.git](https://github.com/ramayy-do/cachyos-niri-noctalia.git) ~/cachyos-niri-noctalia-dotfiles
cd ~/cachyos-niri-noctalia-dotfiles
```

### 2. Restore Niri & Noctalia Configs

1. **Backup existing configuration** (opsional sebagai pengaman)
   ```fish
   mv ~/.config/niri ~/.config/niri.bak 2>/dev/null; true
   mv ~/.config/noctalia ~/.config/noctalia.bak 2>/dev/null; true
   ```

2. **Copy dotfiles to `~/.config/`**
   ```fish
   mkdir -p ~/.config/niri ~/.config/noctalia
   cp -r ./niri/* ~/.config/niri/
   cp -r ./noctalia/* ~/.config/noctalia/
   ```

### 3. Install & Configure SDDM (`sddm-astronaut-theme`)

1. **Disable existing display manager** (jika sebelumnya menggunakan `plasmalogin.service`)
   ```fish
   sudo systemctl disable --now plasmalogin.service 2>/dev/null; true
   ```

2. **Install dependencies**
   ```fish
   sudo pacman -S --needed sddm qt6-svg qt6-virtualkeyboard qt6-multimedia-ffmpeg git
   ```

3. **Clone theme & install fonts**
   ```fish
   git clone -b master --depth 1 [https://github.com/keyitdev/sddm-astronaut-theme.git](https://github.com/keyitdev/sddm-astronaut-theme.git) /tmp/sddm-astronaut-theme
   sudo rm -rf /usr/share/sddm/themes/sddm-astronaut-theme
   sudo cp -r /tmp/sddm-astronaut-theme /usr/share/sddm/themes/sddm-astronaut-theme
   sudo cp -r /usr/share/sddm/themes/sddm-astronaut-theme/Fonts/* /usr/share/fonts/
   fc-cache -fv
   ```

4. **Apply SDDM config & selected preset (`japanese_aesthetic.conf`)**
   ```fish
   sudo mkdir -p /etc/sddm.conf.d
   sudo cp -r ./sddm/* /etc/sddm.conf.d/
   sudo cp ./sddm-theme/metadata.desktop /usr/share/sddm/themes/sddm-astronaut-theme/
   ```

5. **Preview theme before enabling**
   ```fish
   sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/sddm-astronaut-theme/
   ```
   > Tekan `Mod + Q` atau `Esc` untuk menutup jendela pratinjau.

6. **Enable SDDM service**
   ```fish
   sudo systemctl enable sddm.service
   ```
   > Saat layar login muncul setelah reboot, pastikan pilihan **Session** di bagian bawah/pojok layar disetel ke **Niri**.

### 4. Keyring Setup (VS Code / GitHub Auth)

```fish
sudo pacman -S --needed gnome-keyring libsecret
```
> Pastikan `spawn-at-startup "gnome-keyring-daemon" "--start" "--components=secrets"` aktif di [`niri/cfg/autostart.kdl`](./niri/cfg/autostart.kdl).

## Sync & Backup Updates

Gunakan perintah berikut untuk menyinkronkan perubahan terbaru dari sistem ke repositori GitHub:

```fish
rm -rf ~/cachyos-niri-noctalia-dotfiles/{niri,noctalia,sddm,sddm-theme}
mkdir -p ~/cachyos-niri-noctalia-dotfiles/{niri,noctalia,sddm,sddm-theme}
cp -r ~/.config/niri/* ~/cachyos-niri-noctalia-dotfiles/niri/
cp -r ~/.config/noctalia/* ~/cachyos-niri-noctalia-dotfiles/noctalia/
cp -r /etc/sddm.conf.d/* ~/cachyos-niri-noctalia-dotfiles/sddm/ 2>/dev/null; true
cp /usr/share/sddm/themes/sddm-astronaut-theme/metadata.desktop ~/cachyos-niri-noctalia-dotfiles/sddm-theme/
cd ~/cachyos-niri-noctalia-dotfiles
git add .
git commit -m "Update dotfiles: Niri, Noctalia, & SDDM"
git push
```

## Credits

- **[Niri](https://github.com/YaLTeR/niri)** by YaLTeR
- **[Noctalia Shell](https://github.com/noctalia-dev/noctalia-shell)** by noctalia-dev
- **[sddm-astronaut-theme](https://github.com/Keyitdev/sddm-astronaut-theme)** by Keyitdev
