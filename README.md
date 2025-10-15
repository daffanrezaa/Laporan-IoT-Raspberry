# Anggota Kelompok
| Nama          | NRP          |
| ------------- | ------------ |
| Salomo | 5027221063 |
| Ahmad Rafi F.D. | 5027241068 |
| Aditya Reza D. | 5027241034 |

-----

# Laporan Proyek: IoT - Sistem Pengukuran Jarak Real-time dengan Sensor Ultrasonik pada Raspberry Pi


![cover](assets/wleee.jpg)

## 1. Judul

**Implementasi Sistem IoT untuk Pengukuran Jarak Real-time menggunakan Sensor Ultrasonik HC-SR04 pada Raspberry Pi**

-----

## 2. Abstrak

Proyek ini mendemonstrasikan implementasi sistem *Internet of Things* (IoT) untuk pengukuran jarak secara *real-time* menggunakan Raspberry Pi dan sensor ultrasonik HC-SR04. Sistem ini memanfaatkan GPIO (*General Purpose Input/Output*) pada Raspberry Pi untuk mengirim pulsa ultrasonik dan menghitung waktu pantulan gelombang suara. Dengan menerapkan prinsip fisika gelombang dan kecepatan suara, sistem mampu mengukur jarak objek dengan akurasi tinggi hingga rentang 2 cm - 400 cm. Data pengukuran ditampilkan secara kontinu pada terminal, memberikan monitoring jarak secara *real-time*.

-----

## 3. Tujuan

1. Mengonfigurasi GPIO Raspberry Pi untuk berkomunikasi dengan sensor ultrasonik HC-SR04.
2. Mengimplementasikan algoritma pengukuran jarak berbasis waktu tempuh gelombang ultrasonik.
3. Menampilkan hasil pengukuran jarak secara kontinu dan *real-time* pada terminal.
4. Memahami prinsip kerja sensor ultrasonik dan penerapan GPIO programming pada Raspberry Pi.

-----

## 4. Alat dan Bahan

![alat bahan](assets/alatbahan_rasberrypie.jpg)

- Raspberry Pi (Model 3/4 atau yang kompatibel)
- Sensor Ultrasonik HC-SR04
- Kabel jumper (Female-to-Female)
- Adaptor/Power Supply untuk Raspberry Pi
- Komputer untuk akses SSH atau monitor langsung
- Sistem Operasi Raspberry Pi OS (sudah terinstall)

-----

## 5. Metodologi / Langkah Pengerjaan

1. **Persiapan Hardware**

   * Pastikan Raspberry Pi sudah terinstall Raspberry Pi OS dan dapat diakses (via SSH atau monitor langsung).
   * Hubungkan sensor HC-SR04 ke Raspberry Pi:
     * VCC → Pin 1 (3V3 power)
     * GND → Pin 6 (Ground)
     * TRIG → GPIO 23 (Pin 16)
     * ECHO → GPIO 24 (Pin 18) 
     
        > Rekomendasi: 
        > melalui voltage divider (resistor 1kΩ dan 2kΩ) untuk menurunkan tegangan dari 5V ke 3.3V

2. **Persiapan Software**

   * Update sistem Raspberry Pi:
     ```bash
     sudo apt-get update
     sudo apt-get python3
     ```
   * Install library GPIO untuk Python (biasanya sudah terinstall):
     ```bash
     sudo apt-get install python3-rpi.gpio
     ```

3. **Persiapan Kode**
> Jika belum membuat file program:
   * Buat file Python baru:
     ```bash
     nano jarak.py
     ```
   * Salin kode program ke dalam file tersebut.
   * Simpan file dengan menekan `Ctrl+X`, kemudian `Y`, dan `Enter`.

4. **Menjalankan Program**

   * Jalankan program dengan perintah:
     ```bash
     python3 jarak.py
     ```
   * Program akan mulai menampilkan hasil pengukuran jarak setiap 1 detik.

5. **Verifikasi**

   * Posisikan objek pada berbagai jarak di depan sensor (minimal 2 cm).
   * Amati perubahan nilai jarak pada terminal.
   * Untuk menghentikan program, tekan `Ctrl+C`.

-----

## 6. Penjelasan Kode

![code](assets/code_rasberrypie.jpg)

Dokumen ini menjelaskan alur kerja dan detail dari kode Python yang digunakan untuk membaca data jarak dari sensor ultrasonik HC-SR04 menggunakan Raspberry Pi.

### 6.1. Import Library

Kode dimulai dengan mengimport library yang diperlukan.

```python
import RPi.GPIO as GPIO
import time
```

- **`RPi.GPIO`**: Library utama untuk mengontrol GPIO pada Raspberry Pi. Diimport dengan alias `GPIO` untuk kemudahan penggunaan.
- **`time`**: Library standar Python untuk fungsi terkait waktu, seperti `sleep()` dan `time()`.

### 6.2. Konfigurasi GPIO

```python
# Gunakan penomoran BCM
GPIO.setmode(GPIO.BCM)

# Atur GPIO
TRIG = 23
ECHO = 24

GPIO.setup(TRIG, GPIO.OUT)
GPIO.setup(ECHO, GPIO.IN)
```

- **`GPIO.setmode(GPIO.BCM)`**: Mengatur mode penomoran pin menggunakan BCM (*Broadcom SOC channel*), yang merupakan nomor GPIO langsung (bukan nomor fisik pin).
- **TRIG dan ECHO**: Pin GPIO yang digunakan untuk berkomunikasi dengan sensor.
  - `TRIG` (GPIO 23): Pin output untuk mengirim pulsa trigger.
  - `ECHO` (GPIO 24): Pin input untuk menerima sinyal echo (pantulan).
- **`GPIO.setup()`**: Mengkonfigurasi mode pin sebagai OUTPUT atau INPUT.

### 6.3. Fungsi Pengukuran Jarak

#### Prinsip Kerja Sensor HC-SR04

Sensor ultrasonik bekerja dengan prinsip SONAR (*Sound Navigation and Ranging*):
1. Sensor mengirim gelombang ultrasonik (40 kHz) saat menerima pulsa trigger.
2. Gelombang memantul saat mengenai objek.
3. Sensor menerima pantulan gelombang melalui pin ECHO.
4. Waktu tempuh gelombang dihitung, lalu dikonversi menjadi jarak.

```python
def hitung_jarak():
    # Set TRIG rendah untuk memastikan tidak ada pulsa
    GPIO.output(TRIG, False)
    time.sleep(0.5)

    # Kirim pulsa selama 10 mikrodetik
    GPIO.output(TRIG, True)
    time.sleep(0.00001)
    GPIO.output(TRIG, False)
```

**Fase 1: Persiapan dan Trigger**
- Pin TRIG diset ke LOW selama 0.5 detik untuk memastikan kondisi stabil.
- Pulsa HIGH dikirim selama 10 mikrodetik (0.00001 detik) untuk memicu sensor.

```python
    # Waktu sinyal mulai
    while GPIO.input(ECHO) == 0:
        waktu_mulai = time.time()

    # Waktu sinyal diterima kembali
    while GPIO.input(ECHO) == 1:
        waktu_akhir = time.time()
```

**Fase 2: Pengukuran Waktu**
- Loop pertama menunggu pin ECHO menjadi HIGH (sinyal mulai dipancarkan).
- Loop kedua menunggu pin ECHO kembali menjadi LOW (sinyal diterima kembali).
- Perbedaan `waktu_akhir` dan `waktu_mulai` adalah total waktu tempuh gelombang (pergi dan pulang).

```python
    durasi = waktu_akhir - waktu_mulai

    # Kecepatan suara = 34300 cm/s
    jarak = durasi * 17150
    jarak = round(jarak, 2)

    return jarak
```

**Fase 3: Kalkulasi Jarak**
- Rumus: `Jarak = (Durasi × Kecepatan Suara) / 2`
- Kecepatan suara di udara ≈ 343 m/s = 34300 cm/s
- Karena gelombang pergi-pulang, dibagi 2: `34300 / 2 = 17150`
- Hasil dibulatkan hingga 2 desimal untuk akurasi.

### 6.4. Program Utama

```python
try:
    while True:
        jarak = hitung_jarak()
        print(f"Jarak: {jarak} cm")
        time.sleep(1)

except KeyboardInterrupt:
    print("Menghentikan program")
    GPIO.cleanup()
```

**Loop Utama:**
- Program berjalan dalam loop tak terbatas (`while True`).
- Memanggil fungsi `hitung_jarak()` setiap iterasi.
- Menampilkan hasil ke terminal menggunakan f-string formatting.
- Delay 1 detik antara setiap pembacaan.

**Exception Handling:**
- `KeyboardInterrupt`: Menangkap sinyal `Ctrl+C` untuk menghentikan program dengan aman.
- `GPIO.cleanup()`: Membersihkan konfigurasi GPIO, mengembalikan pin ke kondisi default. Ini penting untuk mencegah warning pada eksekusi program berikutnya.

-----

## 7. Hasil & Pembahasan

### 7.1 Hasil Pengukuran di Terminal

![output](assets/output_rasberrypie.jpg)

**Pembahasan:**

- Terminal menampilkan hasil pengukuran jarak secara kontinu setiap 1 detik.
- Format output yang sederhana dan jelas memudahkan monitoring real-time.
- Nilai jarak berubah sesuai dengan perubahan posisi objek di depan sensor.
- Presisi hingga 2 desimal memberikan akurasi yang cukup untuk kebanyakan aplikasi IoT.

### 7.2 Koneksi Hardware

![wiring](assets/alatbahan_rasberrypie.jpg)

**Pembahasan:**

- **Voltage Divider**: Sangat penting untuk melindungi GPIO Raspberry Pi yang hanya tahan tegangan 3.3V, sedangkan pin ECHO sensor mengeluarkan 5V.
  - Rumus voltage divider: `Vout = Vin × (R2 / (R1 + R2))`
  - Dengan R1 = 1kΩ dan R2 = 2kΩ: `Vout = 5V × (2k / 3k) = 3.33V` ✓ Aman
- Pin TRIG dapat langsung terhubung karena Raspberry Pi output 3.3V sudah cukup untuk trigger sensor (threshold minimum sensor adalah 2.5V).

### 7.3 Diagram Blok Sistem

**Pembahasan:**

```
┌─────────────┐      Pulsa Trigger       ┌──────────────┐
│ Raspberry Pi│ ────────────────────────> │  Sensor      │
│   (GPIO)    │                           │  HC-SR04     │
│             │ <──────────────────────── │              │
└─────────────┘      Sinyal Echo         └──────────────┘
       │                                         │
       │                                         │
       v                                         v
   Kalkulasi                            Deteksi Pantulan
   Jarak                                Gelombang Ultrasonik
```

Sistem bekerja dalam siklus berulang: trigger → pantulan → deteksi → kalkulasi → display.

### 7.4 Kode Program Lengkap

![code](assets/code_rasberrypie.jpg)

**Pembahasan:**

- Struktur kode yang modular dengan fungsi terpisah memudahkan debugging dan maintenance.
- Penggunaan exception handling memastikan program dapat dihentikan dengan aman tanpa meninggalkan GPIO dalam kondisi tidak stabil.
- Komentar yang informatif membantu pemahaman alur program.


## 8. Kesimpulan

- Sistem berhasil diimplementasikan dengan Raspberry Pi mampu membaca data jarak dari sensor HC-SR04 secara akurat dan real-time.

- Implementasi voltage divider sangat penting untuk melindungi pin GPIO Raspberry Pi dari tegangan berlebih.
- Program dilengkapi dengan exception handling yang proper untuk memastikan GPIO cleanup, mencegah warning atau error pada eksekusi program selanjutnya.
- Proyek ini menjadi fondasi yang solid untuk pengembangan aplikasi IoT lebih kompleks, seperti:
  - Integrasi dengan MQTT untuk monitoring jarak secara cloud-based
  - Sistem alarm jarak dengan buzzer atau LED indicator
