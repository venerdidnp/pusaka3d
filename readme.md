# pusaka3d — Praktikum Grafika Komputer, Modul 1

Representasi digital, warna, dan memori: citra dibangun dari nol dengan NumPy
(tanpa OpenCV/skimage untuk bagian inti). Dikerjakan oleh Venerdi, S1 Informatika,
Universitas Muhammadiyah Surabaya.

Laporan terstruktur dikumpulkan terpisah dari repositori ini.

## Cara menjalankan (panduan demo)

Semua perintah dijalankan dari folder repo, di **PowerShell**. Sudah diuji di
Windows 11 + Python 3.11: 56 tes lulus.

### A. Persiapan (cukup sekali)

```powershell
cd C:\Users\venerdi\Documents\pusaka3d
python -m venv venv                  # lewati jika folder venv sudah ada
venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Kalau PowerShell menolak `Activate.ps1` (execution policy), jalankan sekali:
`Set-ExecutionPolicy -Scope Process Bypass`, lalu aktifkan ulang. Tanda venv aktif:
prompt berawalan `(venv)`.

### B. Alur utama (urutan sama dengan target dosen)

```powershell
make PY=python data      # 1. bangkitkan 21 citra sintetis ke data/*.ppm
make PY=python test      # 2. jalankan tes -> harus "56 passed"
make PY=python report    # 3. tulis report/budget.md dan report/report.html
start report\report.html   # 4. buka laporan di browser
```

Catatan: tulis `PY=python` karena di Windows nama `python3` sering mengarah ke stub
Microsoft Store. Kalau `make` tidak dikenali, pakai padanannya:

```powershell
python make_data.py
python -m pytest -q
python report.py
```

### C. Perintah tambahan untuk ditunjukkan saat demo

| Perintah | Yang ditunjukkan |
| --- | --- |
| `python -m pytest tests -v` | Daftar tiap tes beserta hasilnya (nilai acuan modul) |
| `python budget.py --manifest data/manifest.csv` | Anggaran memori 15 foto (MB vs MiB), flythrough 10 detik @ 30 fps |
| `python baseline.py` | PSNR/SSIM downscale naif vs Pillow BOX vs versi benar |
| `$env:PYTHONPATH="."; python bukti\bukti_gamma.py --papan` | Bug gamma pada papan catur: gambar bukti ke `report\bukti\` |
| `python format_compare.py data/foto/10_relief_dinding_batu.jpg --box 1400 1400 512 --label relief` | Perbandingan JPEG/PNG/WebP/AVIF: ukuran, rasio, PSNR |

`bukti\bukti_gamma.py` butuh `PYTHONPATH` karena letaknya di subfolder; tanpa itu
muncul `ModuleNotFoundError: boxblur`.

### D. Kalau ada yang gagal

| Gejala | Penyebab / solusi |
| --- | --- |
| `make` tidak dikenali | Pakai tiga perintah Python di bagian B |
| `ModuleNotFoundError: numpy` | venv belum aktif atau `pip install -r requirements.txt` belum dijalankan |
| `data/foto` kosong | Foto tidak ikut di-commit (besar). Tanpa foto, `make data`, `make test`, dan `make report` tetap jalan; `format_compare.py` dan `budget.py --manifest data/manifest.csv` butuh foto/manifest-nya |
| `report/report.html` berubah di `git status` | Normal, file ini dibangkitkan ulang oleh `make report` |
| Jangan jalankan `make clean` sebelum demo | Targetnya `rm -rf data report`: **ikut menghapus `data/foto/` (foto tidak ada di git, tidak bisa dipulihkan) dan `data/dosen/`**. Tidak perlu dipakai untuk demo |

Persiapan malam sebelumnya: jalankan bagian A dan B sekali sampai selesai, supaya
tidak ada kejutan di depan dosen.

## Ringkasan target make

| Perintah | Fungsi |
| --- | --- |
| `make data` | Bangkitkan citra sintetis ke `data/*.ppm` |
| `make test` | Jalankan seluruh tes (`pytest -q`) |
| `make report` | Bangkitkan `report/budget.md` dan `report/report.html` |
| `make clean` | **Awas:** hapus seluruh `data/` (termasuk `data/foto/`) dan `report/`. Jangan dipakai sebelum demo |

Manifest foto dibuat dengan `python make_manifest.py` (bukan target make).

## Data foto

15 foto Candi Prambanan dari Wikimedia Commons, disimpan di `data/foto/`
(tidak di-commit karena besar). Atribusi dan lisensi tiap foto ada di kolom
`deskripsi` pada `data/manifest.csv`; pemetaan nama berkas ke judul Commons ada
di `data/sumber_foto.csv`. Foto bisa diunduh ulang dari judul tersebut.

## Langkah pengerjaan

### Lab 1 — Alat, data, dan anggaran memori

1. `python check_env.py` mencatat toolchain ke `report/lab1_toolchain.md`.
2. Kumpulkan foto ke `data/foto/`, lalu `python audit_foto.py` memeriksa resolusi
   dan kelayakan.
3. `python make_manifest.py` membuat `data/manifest.csv`;
   `python fetch_meta.py` mengisi kolom `deskripsi` dari API Commons
   (ada jeda dan retry untuk HTTP 429; `--paksa` mengisi ulang).
4. `python contact_sheet.py` membuat lembar kontak
   `report/bukti/kontak_foto.jpg`.
5. `python budget.py --manifest data/manifest.csv` menghitung byte hasil decode
   (W×H×3), working set, dan skenario flythrough 10 detik @ 30 fps ke
   `report/lab1_budget.md`.
6. `python decode_vs_disk.py <3 berkas>` membandingkan ukuran decode dengan ukuran
   di disk ke `report/lab1_decode_vs_disk.md`.
7. `make data` membangkitkan citra sintetis (`make_data.py`), dengan pembaca/penulis
   PPM di `ppm_io.py` dan metrik MSE/PSNR/SSIM di `metrics.py`.

### Lab 2 — Warna, resampling, dan aliasing (kode inti dari nol)

| Berkas                                | Isi                                                     |
| ------------------------------------- | ------------------------------------------------------- |
| `srgb.py`                             | Konversi sRGB ke linear dan sebaliknya                  |
| `histogram.py`                        | Histogram dengan loop                                   |
| `boxblur.py`                          | Box blur 2×2 dan 3×3                                    |
| `resample.py`                         | Nearest dan bilinear (pusat piksel)                     |
| `luma.py`                             | Greyscale Rec.709 di ruang linear                       |
| `tugas3.py`                           | Gradien terkuantisasi, lebar pita (banding), dithering  |
| `tugas5.py`                           | Sinyal chirp, aliasing, efek pre-filter                 |
| `gamma_resize_bug.py`                 | Downscale naif (pada kode sRGB) vs benar (linear)       |
| `bukti_gamma.py`, `plot_histogram.py` | Bukti visual dan histogram bug gamma ke `report/bukti/` |

Catatan: `gamma_resize_bug.py` ditulis sendiri karena berkas dari instruktur tidak
diberikan.

Tes: `tests/test_lab2.py`.

### Lab 3 — Format berkas dan simulasi CVD

1. `python format_compare.py <foto> --box X Y UKURAN --label <nama>` membandingkan
   JPEG (q40/75/92), PNG, WebP (lossless dan q80), dan AVIF q50 lewat ukuran
   berkas, rasio, dan PSNR. Hasil ke `report/lab3_formats_<label>.md`.
2. `python baseline.py` membandingkan downscale naif, Pillow BOX, dan versi benar.
3. `cvd.py` mensimulasikan protanopia dan deuteranopia (matriks Machado 2009 di
   ruang linear); tes di `tests/test_cvd.py`.
4. `make report` merangkai tabel dan gambar menjadi `report/report.html`.

## Tes

```powershell
python -m pytest tests -q
```

## Pembagian peran

Kode inti Lab 2 (srgb, histogram, boxblur, resample, luma, cvd, tugas3, tugas5,
diagnosis gamma) dan seluruh teks laporan ditulis sendiri. Alat bantu, tes, dan
skrip bukti dibuat dengan bantuan asisten AI. Detailnya di `CLAUDE.md`.
