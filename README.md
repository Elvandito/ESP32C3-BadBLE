# ESP32-C3 BadBLE - Fast Paste UAC Bypass

ESP32-C3 sebagai Bluetooth HID Keyboard yang mengeksekusi perintah dari **clipboard** Windows dengan otomatis melewati prompt UAC (User Account Control).

Saat terhubung, device ini:
1. Menekan `Win + R` (buka Run dialog)
2. Menempelkan (Ctrl+V) isi clipboard
3. Menekan `Enter`
4. Jika muncul prompt UAC, otomatis menekan `Left Arrow + Enter` untuk memilih "Yes" dan melewati konfirmasi

> **PRASYARAT UTAMA:** Salin perintah yang ingin dijalankan ke clipboard (misal `taskkill /f /im svchost.exe`) **SEBELUM** ESP terhubung ke Windows. Perintah akan dijalankan apa adanya.

---

## ⚠️ Disclaimer

Proyek ini dibuat **hanya untuk tujuan edukasi**, testing keamanan pada perangkat milik sendiri, dan riset HID attack. Penggunaan untuk kejahatan siber atau akses tanpa izin adalah ilegal. Gunakan dengan bijak dan tanggung jawab penuh ada di pengguna.

---

## Fitur

- 🎹 Terdeteksi sebagai **"USB Keyboard"** (by Logitech) — tidak butuh driver tambahan
- 📋 Mengeksekusi perintah apa pun yang ada di clipboard Windows
- 🛡️ **Auto UAC bypass** — otomatis memilih "Yes" pada prompt UAC
- ⏱️ State machine non-blocking — tidak memakai `delay()`, loop tetap responsif
- 💡 LED onboard sebagai indikator koneksi
- 🔄 Tombol BOOT untuk reset state machine
- 🧵 Menggunakan **NimBLE** (BLE ringan, hemat RAM dibanding Bluedroid)

---

## Cara Kerja

### Alur State Machine

```
IDLE ──(BLE connected)──▶ WAIT_READY ──(3s)──▶ WIN+R ──▶ PASTE (Ctrl+V)
   │                                                    │
   │                                            ┌───────┘
   ▼                                            ▼
 DONE ◀── UAC_ENTER_REL ◀── UAC_ENTER ◀── UAC_LEFT ◀── WAIT_UAC ──▶ ENTER
```

| State | Aksi | Durasi |
|-------|------|--------|
| `STATE_IDLE` | Menunggu koneksi BLE | - |
| `STATE_WAIT_READY` | Delay sebelum eksekusi (memberi waktu Windows settle) | 3 detik |
| `STATE_WIN_R` | Tekan `Win + R` untuk buka Run dialog | 50 ms |
| `STATE_WIN_R_REL` | Tunggu dialog Run terbuka | 800 ms |
| `STATE_PASTE` | Tekan `Ctrl + V` untuk paste isi clipboard | 50 ms |
| `STATE_PASTE_REL` | Tunggu hasil paste | 150 ms |
| `STATE_ENTER` | Tekan `Enter` (jalankan perintah) | 1.5 detik |
| `STATE_WAIT_UAC` | Tunggu prompt UAC muncul (jika ada) | 300 ms |
| `STATE_UAC_LEFT` | Tekan `Left Arrow` (arahkan ke "Yes") | 150 ms |
| `STATE_UAC_LEFT_REL` | Tunggu | 150 ms |
| `STATE_UAC_ENTER` | Tekan `Enter` (konfirmasi "Yes") | 100 ms |
| `STATE_UAC_ENTER_REL` | Tunggu perintah dieksekusi | 1.5 detik |
| `STATE_DONE` | Selesai, `executed = true` (tidak eksekusi lagi) | - |

### UAC Bypass (Vista/7 dan mode non-secure desktop)

Prompt UAC di Windows (mode non-secure) fokus ke tombol **"No"** secara default. Menekan `Left Arrow` memindahkan fokus ke **"Yes"**, lalu `Enter` mengonfirmasi — sehingga perintah berjalan dengan izin admin tanpa klik manual.

> **Catatan:** Pada Windows 10/11, saat prompt UAC muncul di Secure Desktop (layar biru), input HID tidak diterima. Bypass ini bekerja saat mode UAC disetel ke *"Notify me only when apps try to make changes"* atau pada Vista/7 non-secure mode.

---

## Hardware Requirements

| Komponen | Keterangan |
|----------|-----------|
| ESP32-C3 DevKit (devkitm-1) | Board utama |
| Kabel USB-C | Power + flashing |
| PC Windows | Target (Bluetooth 4.0+) |
| Tombol BOOT | Sudah ada di board (GPIO 9) |

## Dependencies

| Library | Versi | Fungsi |
|---------|-------|--------|
| `t-vk/ESP32 BLE Keyboard` | ^0.3.2 | Emulasi keyboard HID over BLE |
| `h2zero/NimBLE-Arduino` | ^1.4.1 | Stack BLE ringan (diaktifkan via `USE_NIMBLE`) |

---

## Setup & Cara Pakai

### 1. Install Dependencies

```bash
pio pkg install
```

### 2. Flash ke ESP32-C3

```bash
pio run --target upload
```

Atau langsung jalankan `run.bat` (khusus Windows).

### 3. Monitor Serial (opsional)

```bash
pio device monitor
```

### 4. Siapkan Clipboard (WAJIB)

Sebelum ESP terhubung, di PC target salin (Ctrl+C) perintah yang ingin dijalankan, contoh:

```
taskkill /f /im svchost.exe
```

Perintah lain yang bisa dicoba:
- `whoami` — cek user saat ini
- `net user` — daftar user
- `systeminfo` — informasi sistem
- `ipconfig /all` — konfigurasi jaringan
- `shutdown /s /t 0` — shutdown instan

### 5. Pair ke Windows

1. Nyalakan Bluetooth di PC Windows
2. Cari device **"USB Keyboard"**
3. Pair & connect
4. Windows akan mendeteksi sebagai keyboard HID

### 6. Eksekusi Otomatis

Setelah terhubung, ESP menunggu **3 detik** lalu otomatis menjalankan seluruh alur:
`Win+R` → `Ctrl+V` → `Enter` → UAC bypass → selesai.

LED onboard mati (solid) menandakan perintah sudah dieksekusi.

### 7. Reset / Eksekusi Ulang

Tekan tombol **BOOT** (GPIO 9) kapan saja untuk:
- Me-reset state ke `IDLE`
- Memungkinkan eksekusi ulang saat koneksi aktif

---

## Konfigurasi

Semua timing diatur di `src/main.cpp` pada konstanta dan nilai di dalam `runStep()`:

| Pengaturan | Lokasi | Default |
|------------|--------|---------|
| Nama device BLE | `BleKeyboard bleKeyboard(...)` | `"USB Keyboard"` |
| Manufacturer | `BleKeyboard bleKeyboard(...)` | `"Logitech"` |
| Delay antar keystroke | `bleKeyboard.setDelay()` | 5 ms |
| Delay sebelum eksekusi | `STATE_WAIT_READY` | 3000 ms |
| Delay sebelum paste | `STATE_WIN_R_REL` | 800 ms |
| Delay tunggu UAC | `STATE_ENTER` | 1500 ms |
| Delay tunggu UAC → tombol | `STATE_WAIT_UAC` | 300 ms |
| LED onboard | `LED_BUILTIN` (GPIO 8) | - |
| Tombol BOOT | `BOOT_BUTTON` (GPIO 9) | - |

Contoh mengubah nama device:

```cpp
BleKeyboard bleKeyboard("My Keyboard", "MyBrand", 100);
```

Contoh mempercepat eksekusi (risiko UAC belum muncul):

```cpp
// Kurangi delay di case STATE_ENTER: 1500 → 1000
```

---

## Pinout

| Pin | Fungsi |
|-----|--------|
| GPIO 8 | LED Onboard (indikator koneksi) |
| GPIO 9 | Tombol BOOT (reset / re-execute) |

### Indikator LED

| Kondisi | LED |
|---------|-----|
| Tidak terhubung BLE | Blink (500 ms on/off) |
| Terhubung BLE | Nyala solid (LOW) |
| Perintah selesai dieksekusi | Padam |
| Tekan BOOT (reset) | Kedip sesaat (HIGH) |

---

## Struktur Proyek

```
esp32-c3/
├── src/
│   └── main.cpp          # Firmware utama (state machine HID attack)
├── data/
│   └── payload.txt       # Contoh payload (belum diimplementasikan / SPIFFS)
├── platformio.ini        # Konfigurasi PlatformIO
├── run.bat               # Shortcut flash (Windows)
└── README.md
```

---

## Troubleshooting

| Masalah | Solusi |
|---------|--------|
| Device tidak muncul di Bluetooth | Pastikan board ter-flash, reset board, coba pair ulang |
| Pair berhasil tapi tidak eksekusi | Perintah tidak ada di clipboard → salin dulu ke PC target |
| UAC muncul tapi tidak ter-bypass | Mode Secure Desktop aktif; setel UAC ke mode non-secure atau pakai Win 7 |
| Eksekusi tidak jalan setelah BOOT | Pastikan masih terhubung BLE (LED solid) |
| Windows lag / lambat | Perintah dieksekusi berulang oleh sistem, bukan oleh firmware (state machine hanya jalan sekali) |
| Error compile | Jalankan `pio pkg install` untuk download library |

---

## License

**Educational purposes only. Use at your own risk.**

Dikembangkan menggunakan:
- [ESP32 BLE Keyboard](https://github.com/T-vK/ESP32-BLE-Keyboard) — T-vK
- [NimBLE-Arduino](https://github.com/h2zero/NimBLE-Arduino) — h2zero
- PlatformIO + ESP-IDF/Arduino framework
