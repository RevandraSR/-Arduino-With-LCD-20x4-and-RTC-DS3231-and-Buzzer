# Arduino Digital Clock with LCD 20x4, RTC DS3231, and Buzzer

Proyek ini membuat jam digital menggunakan Arduino Uno, modul RTC DS3231, layar LCD 20x4, dan buzzer. Waktu dan tanggal ditampilkan di layar, sedangkan buzzer menghasilkan bunyi pendek setiap 250 ms di dalam loop.

## Fitur

- Menampilkan hari, tanggal, bulan, dan tahun
- Menampilkan format jam: `HH:MM:SS`
- Menggunakan modul RTC `DS3231` untuk waktu yang akurat
- Tampilkan pesan khusus di baris bawah LCD
- Buzzer menghasilkan nada pendek sebagai indikasi waktu berjalan

## Komponen

- Arduino Uno
- LCD 20x4 dengan antarmuka 4-bit
- Modul RTC DS3231
- Buzzer aktif atau pasif
- Kabel jumper
- Breadboard (opsional)

## Koneksi

### LCD 20x4

- `RS` -> pin 7
- `EN` -> pin 6
- `D4` -> pin 5
- `D5` -> pin 4
- `D6` -> pin 3
- `D7` -> pin 2
- `VSS` -> GND
- `VDD` -> 5V
- `V0` -> potensiometer kontras
- `RW` -> GND
- `A` -> 5V (melalui resistor jika diperlukan)
- `K` -> GND

### RTC DS3231

- `SDA` -> A4 (Arduino Uno)
- `SCL` -> A5 (Arduino Uno)
- `VCC` -> 5V
- `GND` -> GND

### Buzzer

- `+` -> pin 8
- `-` -> GND

### Catatan

- Pin 10 diatur sebagai `OUTPUT` di kode, tetapi tidak digunakan secara langsung di loop.

## Struktur Proyek

- `platformio.ini` - konfigurasi PlatformIO untuk board Arduino Uno dan dependensi library
- `src/main.cpp` - kode utama jam digital

## Library yang Digunakan

- `fmalpartida/LiquidCrystal@^1.5.0`
- `adafruit/RTClib@^2.1.4`

## Kompilasi dan Upload

1. Buka proyek di PlatformIO.
2. Pastikan board `Arduino Uno` terhubung.
3. Jalankan `Build` untuk memverifikasi kode.
4. Jalankan `Upload` untuk mengunggah ke board.

## Penjelasan Singkat Kode

- `lcd.begin(20, 4)` menginisialisasi LCD 20x4.
- `rtc.begin()` memulai komunikasi dengan modul RTC.
- Jika RTC kehilangan daya, waktu disetel ke waktu kompilasi program.
- Fungsi `printAngka()` memastikan angka ditampilkan dalam dua digit.
- `loop()` memperbarui tampilan tanggal, waktu, serta menyalakan buzzer secara berkala.

## Lisensi

Proyek ini dapat digunakan dan dimodifikasi sesuai kebutuhan. Tidak ada lisensi tertentu yang ditetapkan pada file ini.
