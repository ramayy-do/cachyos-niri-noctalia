printf '%s\n' \
'# CachyOS Dotfiles — Niri + Noctalia Shell + SDDM' \
'' \
'## Pendahuluan' \
'' \
'Repositori ini berisi cadangan (*backup*) konfigurasi lingkungan desktop pribadi di **CachyOS Linux**. Setup ini menggabungkan **Niri** (*scrollable-tiling Wayland compositor*), **Noctalia Shell** (panel atas, pusat kontrol, peluncur aplikasi, dan manajemen tema), serta **SDDM** dengan tema **Astronaut** sebagai layar login utama.' \
'' \
'Seluruh pintasan keyboard (*keybinds*) pada konfigurasi ini telah disesuaikan agar nyaman dan efisien digunakan pada **keyboard ukuran 60%**. Panduan di bawah ini disusun secara berurutan agar mudah diikuti, bahkan jika Anda baru pertama kali melakukan pemulihan (*restore*) konfigurasi Linux.' \
'' \
'### Isi Direktori' \
'' \
'- `niri/` — Konfigurasi inti dan modular Niri (`config.kdl` serta folder `cfg/*.kdl`).' \
'- `noctalia/` — Pengaturan tampilan panel, skema warna, widget, dan plugin Noctalia Shell.' \
'- `sddm/` — Konfigurasi sistem untuk menentukan tema layar login SDDM (`/etc/sddm.conf.d/`).' \
'- `sddm-theme/` — File `metadata.desktop` yang menyimpan pilihan preset sub-tema aktif pada `sddm-astronaut-theme`.' \
'' \
'---' \
'' \
'## Daftar Pintasan Utama (Keyboard 60%)' \
'' \
'| Fungsi | Pintasan Keyboard |' \
'| :--- | :--- |' \
'| Membuka App Launcher | `Mod + Space` |' \
'| Membuka Terminal (Alacritty) | `Mod + Return` |' \
'| Membuka Browser (Firefox) | `Mod + B` |' \
'| Membuka File Manager (Dolphin) | `Mod + E` |' \
'| Membuka Editor Kode (Code - OSS) | `Mod + V` |' \
'| Membuka Pengaturan Noctalia | `Mod + I` |' \
'| Memilih Wallpaper | `Mod + W` |' \
'| Membuka Control Center | `Mod + S` |' \
'| Menu Daya (Shutdown / Reboot / Logout) | `Mod + Shift + Q` |' \
'| Mengunci Layar (Lock Screen) | `Mod + Alt + L` |' \
'| Tangkapan Layar Area (Screenshot) | `Mod + Shift + S` |' \
'| Mode Tab pada Kolom Jendela | `Mod + Shift + W` |' \
'| Volume (Mute / Kecilkan / Besarkan) | `Mod + Alt + 1 / 2 / 3` |' \
'| Kecerahan Layar (Turunkan / Naikkan) | `Mod + Alt + 4 / 5` |' \
'| Bisukan Mikrofon (Mic Mute) | `Mod + Alt + 6` |' \
'' \
'---' \
'' \
'## Langkah 1: Mengunduh Repositori dari GitHub' \
'' \
'Langkah pertama adalah mengunduh seluruh file konfigurasi dari GitHub ke dalam folder lokal di direktori Home Anda.' \
'' \
'1. Buka terminal (Alacritty), lalu jalankan perintah berikut untuk mengkloning repositori:' \
'' \
'   ```fish' \
'   git clone [https://github.com/ramayy-do/cachyos-niri-noctalia.git](https://github.com/ramayy-do/cachyos-niri-noctalia.git) ~/cachyos-niri-noctalia-dotfiles' \
'   ```' \
'' \
'2. Masuk ke dalam folder hasil unduhan tersebut:' \
'' \
'   ```fish' \
'   cd ~/cachyos-niri-noctalia-dotfiles' \
'   ```' \
'' \
'---' \
'' \
'## Langkah 2: Memulihkan (Restore) Konfigurasi Niri & Noctalia' \
'' \
'Pada tahap ini, konfigurasi bawaan di sistem baru akan dicadangkan terlebih dahulu agar aman, lalu digantikan dengan konfigurasi dari repositori ini.' \
'' \
'1. Cadangkan konfigurasi Niri dan Noctalia lama Anda (opsional, sebagai pengaman jika sewaktu-waktu ingin dikembalikan):' \
'' \
'   ```fish' \
'   mv ~/.config/niri ~/.config/niri.bak 2>/dev/null; true' \
'   mv ~/.config/noctalia ~/.config/noctalia.bak 2>/dev/null; true' \
'   ```' \
'' \
'2. Buat ulang folder tujuan di direktori `~/.config`:' \
'' \
'   ```fish' \
'   mkdir -p ~/.config/niri ~/.config/noctalia' \
'   ```' \
'' \
'3. Salin seluruh file konfigurasi Niri dan Noctalia dari repositori ke sistem:' \
'' \
'   ```fish' \
'   cp -r ~/cachyos-niri-noctalia-dotfiles/niri/* ~/.config/niri/' \
'   cp -r ~/cachyos-niri-noctalia-dotfiles/noctalia/* ~/.config/noctalia/' \
'   ```' \
'' \
'---' \
'' \
'## Langkah 3: Memasang Layar Login SDDM & Tema Astronaut' \
'' \
'Jika Anda menginstal ulang sistem dari awal, layar login grafis (SDDM) dan tema Astronaut perlu dipasang terlebih dahulu sebelum menerapkan file konfigurasinya.' \
'' \
'1. Matikan display manager bawaan lain jika masih aktif (misalnya `plasmalogin.service` pada CachyOS KDE):' \
'' \
'   ```fish' \
'   sudo systemctl disable --now plasmalogin.service 2>/dev/null; true' \
'   ```' \
'' \
'2. Pasang paket SDDM beserta pustaka Qt6 yang dibutuhkan agar animasi dan antarmuka tema berjalan lancar:' \
'' \
'   ```fish' \
'   sudo pacman -S --needed sddm qt6-svg qt6-virtualkeyboard qt6-multimedia-ffmpeg git' \
'   ```' \
'' \
'3. Unduh tema `sddm-astronaut-theme` dari repositori resminya dan salin ke folder tema sistem:' \
'' \
'   ```fish' \
'   git clone -b master --depth 1 [https://github.com/keyitdev/sddm-astronaut-theme.git](https://github.com/keyitdev/sddm-astronaut-theme.git) /tmp/sddm-astronaut-theme' \
'   sudo rm -rf /usr/share/sddm/themes/sddm-astronaut-theme' \
'   sudo cp -r /tmp/sddm-astronaut-theme /usr/share/sddm/themes/sddm-astronaut-theme' \
'   ```' \
'' \
'4. Pasang font bawaan tema dan perbarui cache font sistem:' \
'' \
'   ```fish' \
'   sudo cp -r /usr/share/sddm/themes/sddm-astronaut-theme/Fonts/* /usr/share/fonts/' \
'   fc-cache -fv' \
'   ```' \
'' \
'5. Terapkan file konfigurasi SDDM dan preset tema pilihan dari repositori ini:' \
'' \
'   ```fish' \
'   sudo mkdir -p /etc/sddm.conf.d' \
'   sudo cp -r ~/cachyos-niri-noctalia-dotfiles/sddm/* /etc/sddm.conf.d/' \
'   sudo cp ~/cachyos-niri-noctalia-dotfiles/sddm-theme/metadata.desktop /usr/share/sddm/themes/sddm-astronaut-theme/' \
'   ```' \
'' \
'6. Uji pratinjau layar login untuk memastikan tampilan berjalan normal tanpa error (tekan `Mod + Q` atau `Esc` untuk menutup pratinjau):' \
'' \
'   ```fish' \
'   sddm-greeter-qt6 --test-mode --theme /usr/share/sddm/themes/sddm-astronaut-theme' \
'   ```' \
'' \
'7. Aktifkan layanan SDDM agar berjalan otomatis setiap kali laptop dinyalakan:' \
'' \
'   ```fish' \
'   sudo systemctl enable sddm.service' \
'   ```' \
'' \
'---' \
'' \
'## Langkah 4: Memasang Dependensi Keyring (Login Akun di Aplikasi)' \
'' \
'Agar aplikasi seperti Code - OSS (VS Code) dapat menyimpan sesi login GitHub secara permanen di lingkungan Niri, pasang paket keyring berikut:' \
'' \
'1. Instal `gnome-keyring` dan `libsecret`:' \
'' \
'   ```fish' \
'   sudo pacman -S --needed gnome-keyring libsecret' \
'   ```' \
'' \
'2. Pastikan baris berikut sudah tercantum di dalam file `~/.config/niri/cfg/autostart.kdl` (sudah otomatis disertakan dalam repositori ini):' \
'' \
'   ```kdl' \
'   spawn-at-startup "gnome-keyring-daemon" "--start" "--components=secrets"' \
'   ```' \
'' \
'---' \
'' \
'## Langkah 5: Menyinkronkan & Mengunggah Pembaruan Backup ke GitHub' \
'' \
'Gunakan langkah ini setiap kali Anda mengubah pengaturan Niri, Noctalia, atau mengganti preset SDDM dan ingin menyimpan versi terbarunya ke GitHub.' \
'' \
'1. Bersihkan folder lokal backup dan salin ulang seluruh file konfigurasi aktif terbaru dari sistem:' \
'' \
'   ```fish' \
'   rm -rf ~/cachyos-niri-noctalia-dotfiles/{niri,noctalia,sddm,sddm-theme}' \
'   mkdir -p ~/cachyos-niri-noctalia-dotfiles/{niri,noctalia,sddm,sddm-theme}' \
'   cp -r ~/.config/niri/* ~/cachyos-niri-noctalia-dotfiles/niri/' \
'   cp -r ~/.config/noctalia/* ~/cachyos-niri-noctalia-dotfiles/noctalia/' \
'   cp -r /etc/sddm.conf.d/* ~/cachyos-niri-noctalia-dotfiles/sddm/ 2>/dev/null; true' \
'   cp /usr/share/sddm/themes/sddm-astronaut-theme/metadata.desktop ~/cachyos-niri-noctalia-dotfiles/sddm-theme/' \
'   ```' \
'' \
'2. Masuk ke folder repositori, catat perubahan (*commit*), lalu unggah (*push*) ke GitHub:' \
'' \
'   ```fish' \
'   cd ~/cachyos-niri-noctalia-dotfiles' \
'   git add .' \
'   git commit -m "Update konfigurasi Niri, Noctalia, & SDDM"' \
'   git push' \
'   ```' \
> ~/cachyos-niri-noctalia-dotfiles/README.md