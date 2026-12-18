# Planning Perbaikan Sistem AutoGate UNS

**Tanggal:** 18 Desember 2026  
**Status:** Draft  
**Dokumen ini merencanakan perbaikan pada sistem Pos Satpam (Node Backend + Frontend) setelah ditemukan beberapa masalah operasi.**

---

## 1. Ringkasan Masalah yang Ditemukan

| No | Masalah | Gejala | Dampak |
|----|---------|--------|--------|
| 1 | Error `503 Service Unavailable` pada Relay Controller | `Gagal terhubung ke Modbus Relay di 192.168.1.117:502` | Tidak bisa membuka/tutup gate via API |
| 2 | Error 503 muncul kembali setelah beberapa saat bekerja | Koneksi Modbus muncul tiba-tiba hilang setelah beberapa operasi | Gangguan berulang pada kontrol relay |
| 3 | Modal RFID tidak muncul otomatis saat deteksi radar nyata | `/api/detec
tions/pending` kosong meski radar mendeteksi objek | Alur RFID otomatis terganggu |
| 4 | Konflik baca input radar dan tulis output relay pada perangkat yang sama | Radar dan relay berbagi perangkat Modbus yang sama (`192.168.1.117`) | Satu fungsi berhasil, fungsi lain gagal bergantian |
| 5 | Tidak ada timeout pada klien Modbus | `ModbusTcpClient` tanpa parameter `timeout` | Koneksi bisa menunggu lama saat perangkat tidak merespons |

---

## 2. Analisis Akar Masalah (Root Cause Analysis)

### Masalah 1 & 2: Error 503 Relay (Koneksi Modbus)

**Penyebab utama:** Kode `RelayController.py` membuka koneksi TCP baru setiap kali fungsi `control()` dipanggil, namun `client.close()` **tidak selalu terpanggil** saat terjadi exception (socket leak).

Titik kode bermasalah:
```python
result = client.write_coil(address, payload.status)
client.close()   # ← dilewati jika write_coil() melempar exception

if result.isError():
    raise HTTPException(status_code=500, ...)
```

**Penyebab pendukung:**
- Tidak ada `timeout` pada `ModbusTcpClient`, sehingga koneksi bisa terjatuh tanpa detected segera.
- Fungsi `open_and_close_delayed()` memanggil `control()` 4 kali berturut-turut (buka 1s, tutup 1s, buka 1s, tutup 1s), menghasilkan 4 siklus koneksi dalam waktu singkat.
- `toggle_relay()` membuka 2-3 koneksi secara berurutan (baca → tulis open → tulis close).
- Fungsi sinkron (`pymodbus`) dipanggil dalam konteks `async`, memblokir event loop.

**Perangkat relay:** Bisa hanya menerima satu klien Modbus TCP sekaligus. Ketika soket bocor (leak), slot koneksi penuh → koneksi baru ditolak → error 503.

### Masalah 3: Modal RFID Tidak Muncul Otomatis

**Penyebab:** `/api/detections/pending` mengembalikan array kosong. Artinya deteksi radar fisik tidak sampai ke backend.

Alur yang seharusnya:
```
Radar Hardware → RadarService (polling) → DetectionService buat record (status awaiting_rfid) → SQLite → Frontend polling /api/detections/pending → RfidInputModal muncul
```

Titik kerusakan kemungkinan:
- `RADAR_ENABLED=false` di `.env`
- `RADAR_HOST` / `RADAR_PORT` tidak sesuai dengan perangkat radar asli
- Radar tidak online / tidak mengirim sinyal Modbus
- `RADAR_ADDRESS_IN` / `RADAR_ADDRESS_OUT` tidak cocok dengan hardware radar

**Catatan:** Tombol "Tes Radar" di `GateCard` berhasil munculkan modal → frontend dan logika modal sudah benar. Masalah ada di upstream (radar fisik → backend).

### Masalah 4: Konflik Radar vs Relay pada Perangkat yang Sama

Jika radar dan relay menggunakan perangkat Modbus fisik yang sama (`192.168.1.117:502`), keduanya bertanding pada satu port TCP. Beberapa perangkat Modbus hanya mengizinkan **satu klien sekaligus**.

- Saat RadarService polling input → RelayController tidak bisa menulis output → 503
- Saat RelayController menulis output → RadarService tidak bisa baca input → data radar hilang

---

## 3. Rencana Perbaikan

### Prioritas TINGGI (Harus Diperbaiki Segera)

#### A. Perbaikan `RelayController.py` — Stop Socket Leak

1. Tambahkan `timeout=3` pada semua inisialisasi `ModbusTcpClient`.
2. Bungkus semua operasi klien dalam `try/finally` agar `client.close()` selalu terpanggil meski exception terjadi.
3. Tambahkan `asyncio.Lock` agar hanya satu operasi Modbus yang berjalan pada satu waktu (menghindari bentrok radar vs relay).
4. Pertimbangkan penggunaan satu klien yang dibuka sekali untuk beberapa operasi dalam satu fungsi (misal `toggle_relay` buka sekali, baca + tulis, tutup sekali).

**File target:**  
`/home/leafs/Projects/Python/AutoGateUNS/node/backend/app/Http/Controllers/RelayController.py`

#### B. Verifikasi Konfigurasi Radar di `.env`

Pastikan di `node/backend/.env`:
```env
RADAR_ENABLED=true
RADAR_HOST=192.168.1.xxx   # IP radar asli, BUKAN IP relay jika berbeda
RADAR_PORT=502
RADAR_ADDRESS_IN=0
RADAR_ADDRESS_OUT=1
```

**File target:**  
`/home/leafs/Projects/Python/AutoGateUNS/node/backend/.env`

#### C. Pisahkan Perangkat Radar dan Relay (jika memungkinkan hardware)

Jika radar dan relay saat ini satu perangkat fisik di `192.168.1.117`, pertimbangkan:
- Memisahkan ke dua perangkat Modbus yang berbeda (satu untuk radar input, satu untuk relay output), atau
- Menambahkan jeda/koordinasi antar klien agar tidak mengakses port 502 secara bersamaan.

---

### Prioritas SEDANG (Perbaikan Lanjutan)

#### D. Perbaikan `toggle_relay()` dan `open_and_close_delayed()`

- Gunakan pola `try/finally` untuk menutup klien.
- Kurangi jumlah pembukaan koneksi dalam satu operasi logis.

#### E. Logging yang Lebih Informative

Tambahkan log saat:
- Koneksi Modbus berhasil / gagal
- Soket ditutup
- Deteksi radar masuk / tidak masuk
- Modal RFID ditampilkan / ditutup

---

### Prioritas RENDAH (Peningkatan)

#### F. Async Modbus Client

Pertimbangkan migrasi dari `pymodbus.client.ModbusTcpClient` (sync) ke `pymodbus.client.AsyncModbusTcpClient` agar tidak memblokir event loop FastAPI.

---

## 4. Langkah Implementasi (Roadmap)

### Fase 1: Stabilisasi Koneksi Relay (Hari 1)
- [ ] Edit `RelayController.py`: tambah `timeout=3` dan `try/finally` pada `control()`
- [ ] Edit `RelayController.py`: tambah `try/finally` pada `toggle_relay()`
- [ ] Edit `RelayController.py`: tambah `asyncio.Lock` untuk serialisasi akses Modbus
- [ ] Restart backend dan uji panggilan API relay berulang kali (minimal 10 kali)
- [ ] Verifikasi tidak ada error 503 setelah sekian waktu

### Fase 2: Debug Deteksi Radar (Hari 1-2)
- [ ] Cek `RADAR_ENABLED` di `.env` (harus `true`)
- [ ] Cek indikator "Radar: Online" di Dashboard frontend
- [ ] Buka `http://<backend>:3000/api/detections/pending` saat mobil melewati radar
- [ ] Jika kosong: cek `RADAR_HOST` / `RADAR_PORT` / `RADAR_ADDRESS_IN/OUT`
- [ ] Jika ada item `awaiting_rfid` tapi modal masih nggak muncul: cek console browser dan `VALIDATION_MODE`

### Fase 3: Koordinasi Radar + Relay (Hari 2-3)
- [ ] Konfirmasi apakah radar dan relay menggunakan satu IP Modbus yang sama
- [ ] Jika iya, terapkan lock bersama antara RadarService dan RelayController
- [ ] Jika bisa, pisahkan perangkat hardware atau gunakan port Modbus yang berbeda

### Fase 4: Uji End-to-End (Hari 3-4)
- [ ] Uji alur penuh: Radar deteksi → Modal RFID muncul → Input RFID → Capture kamera → Gate buka
- [ ] Uji alur manual: Tombol Capture → Modal RFID → Input → Gate buka
- [ ] Uji stabilitas dalam waktu lama (berjalan minimal 1 jam tanpa error 503)

---

## 5. Checklist Verifikasi Sebelum Produksi

- [ ] `/api/relay/control` bisa dipanggil berulang kali tanpa error 503
- [ ] `/api/detections/pending` menampilkan item saat radar mendeteksi objek
- `Modal RFID muncul otomatis saat ada deteksi `awaiting_rfid`
- [ ] `RADAR_ENABLED=true` dan indikator Radar Online di Dashboard
- [ ] Tidak ada socket leak di log backend (cek `ss -tanp \| grep 502`)
- [ ] Gate dapat buka/tutup melalui API relay setelah deteksi + RFID selesai

---

## 6. Catatan Teknik Tambahan

### Default IP dalam `config.py` (perlu diperhatikan)
```python
MODBUS_HOST = "192.168.1.200"   # Default relay
RADAR_HOST  = "192.168.1.117"   # Default radar
```
Pastikan `.env` tidak menimpa satu ke lain secara tidak sengaja.

### Lokasi File Utama
| File | Tanggung Jawab |
|------|----------------|
| `app/Http/Controllers/RelayController.py` | Kontrol relay Modbus |
| `app/Services/RadarService.py` | Polling input radar |
| `app/Services/DetectionService.py` | Buat & kelola record deteksi |
| `app/Http/Controllers/DetectionController.py` | Endpoint `/api/detections/pending` |
| `node/frontend/src/views/DashboardView.vue` | Polling deteksi + tampilkan modal RFID |
| `node/frontend/src/components/gate/RfidInputModal.vue` | UI modal input RFID |
| `node/backend/.env` | Konfigurasi host, port, enable radar |

---

## 7. Kontak & Referensi

Jika perlu bantuan lebih lanjut pada implementasi salah satu item di atas, buka issue atau diskusikan dengan tim pengembang.
