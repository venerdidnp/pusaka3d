# Hasil Pemulihan Repo

Tanggal: 5 November 2026.

Pemulihan dilakukan dengan operasi salin dan pindah berkas utuh. Tidak ada penyuntingan isi berkas yang dipulihkan. Tidak ada penghapusan berkas. Tidak menjalankan make, make clean, pytest, maupun skrip Python repo. Isi gamma_resize_bug.py, resample.py, dan tests.py versi dosen tidak dibaca, dirangkum, atau dikomentari dalam pemulihan ini; penanganannya hanya sebagai berkas utuh dan verifikasi hash.

## Jalur

| Label | Lokasi |
|---|---|
| REPO | `C:\Users\venerdi\Documents\pusaka3d` |
| BACKUP | `C:\Users\venerdi\AppData\Local\Temp\opencode\pusaka3d-backup-20261105` |
| AMAN | `C:\Users\venerdi\Documents\pusaka3d_backup_B` |
| REF | `C:\Users\venerdi\Documents\pusaka3d_dosen_ref` |
| SISA | `C:\Users\venerdi\Documents\pusaka3d_sisa_dosen` |

Pengecualian seluruh operasi: venv/, .git/, __pycache__/, .pytest_cache/, dan data/foto/. Folder tersebut tidak disalin atau dipindahkan, dan isinya tidak diubah. Jumlah berikut tidak memasukkan pengecualian. SHA256 digunakan untuk memverifikasi isi berkas tanpa menginterpretasikan kode.

## Hasil Langkah 0-6

| Langkah | Hasil | Jumlah dan pemeriksaan |
|---|---|---|
| 0. Periksa | Lolos | REPO, BACKUP, REPO/.git, dan direktori induk ada. AMAN, REF, SISA belum ada. Kondisi dicek kembali sebelum operasi salin. |
| 1. Amankan pemilik | Lolos | BACKUP 87 file; AMAN 87 file. Isi seluruh file cocok melalui SHA256. |
| 2. Amankan dosen | Lolos | REPO saat snapshot 52 file; REF 52 file. Isi seluruh file cocok melalui SHA256. |
| 3. Pulihkan pemilik | Selesai | 87 file disalin dari AMAN: 26 path sudah ada dan ditimpa, 61 path dipulihkan sebagai file yang sebelumnya tidak ada. Seluruh 87 file cocok dengan AMAN melalui SHA256. |
| 4. Pindahkan sisa | Selesai | 26 file yang tidak ada di AMAN dipindahkan ke SISA dengan path relatif tetap. Seluruh file pindahan cocok dengan snapshot REF melalui SHA256. Tidak ada file dihapus. |
| 5. Data acuan dosen | Selesai | Delapan file disalin dari REF/data ke REPO/data/dosen. Delapan berhasil, nol tidak ditemukan. Semua cocok melalui SHA256. |
| 6. Periksa hasil | Lolos | Daftar file REPO di luar pengecualian dan data/dosen: 87 file; AMAN: 87 file. Selisih daftar: 0. Seluruh 87 file cocok melalui SHA256. |

Pemeriksaan langkah 6 dilakukan sebelum RESTORE_HASIL.md ini dibuat. Setelah laporan dibuat, laporan ini menjadi satu file tambahan yang disengaja di root REPO. Delapan file data/dosen juga merupakan tambahan yang disengaja dan dikecualikan dari perbandingan langkah 6.

## File Ditimpa pada Langkah 3

Jumlah 26. Istilah ditimpa berarti path file sudah ada sebelum salin; tidak berarti semua isinya pasti berbeda.

```text
.gitignore
boxblur.py
budget.py
cvd.py
data\crop_hifreq.ppm
data\crop_smooth.ppm
data\gradient.ppm
data\manifest.csv
data\relief.ppm
data\relief_rot90.ppm
data\sumber_foto.csv
format_compare.py
gamma_resize_bug.py
histogram.py
luma.py
make_data.py
Makefile
metrics.py
ppm_io.py
README.md
report.py
report\budget.md
report\report.html
requirements.txt
resample.py
srgb.py
```

## File Dipindahkan ke SISA pada Langkah 4

Jumlah 26. Semua path berikut relatif terhadap REPO sebelum pemindahan dan terhadap SISA sesudahnya.

```text
_tmp_selftest.pgm
_tmp_selftest.ppm
data\checker.pgm
data\gradient5.pgm
data\patch8.pgm
data\photo_00.ppm
data\photo_01.ppm
data\photo_02.ppm
data\photo_03.ppm
data\photo_04.ppm
data\photo_05.ppm
data\photo_06.ppm
data\photo_07.ppm
data\photo_08.ppm
data\photo_09.ppm
data\silhouette.pgm
data\silhouette_flip.pgm
data\thumb_buggy.ppm
report\formats_crop_hifreq.md
report\formats_crop_smooth.md
report\relief_diff.ppm
report\relief_linear.ppm
report\relief_linear-box.ppm
report\relief_naive.ppm
report\relief_naive-box.ppm
tests.py
```

## Data Acuan pada Langkah 5

Tujuan seluruh file: `C:\Users\venerdi\Documents\pusaka3d\data\dosen`.

| File dari REF/data | Status |
|---|---|
| thumb_buggy.ppm | Berhasil disalin dan hash cocok. |
| patch8.pgm | Berhasil disalin dan hash cocok. |
| gradient5.pgm | Berhasil disalin dan hash cocok. |
| silhouette.pgm | Berhasil disalin dan hash cocok. |
| silhouette_flip.pgm | Berhasil disalin dan hash cocok. |
| checker.pgm | Berhasil disalin dan hash cocok. |
| relief.ppm | Berhasil disalin dan hash cocok. |
| relief_rot90.ppm | Berhasil disalin dan hash cocok. |

File gagal atau tidak ditemukan: tidak ada.

## Error dan Catatan

- Tidak ada error yang dilaporkan operasi pemulihan atau verifikasi.
- BACKUP tidak diubah. AMAN menyimpan salinan versi pemilik dan REF menyimpan snapshot repo sebelum pemulihan, sesuai pengecualian.
- SISA adalah kumpulan file ekstra yang dipindahkan, bukan salinan lengkap versi dosen. Salinan lengkap sesuai pengecualian berada di REF.
- CLAUDE.md tercatat sebagai salah satu dari 61 path yang dipulihkan sebagai file yang sebelumnya tidak ada saat operasi langkah 3. Ini berdasarkan kondisi filesystem saat pemulihan; penyebab ketidakhadirannya tidak disimpulkan.
- Tidak ada BANDING_HASIL.md dalam daftar file ekstra yang dihasilkan operasi langkah 4. Penyebabnya tidak disimpulkan; laporan ini hanya mencatat hasil operasi aktual.
- Folder kosong yang ditinggalkan pemindahan tidak dihapus. Pemulihan menyalin file beserta direktori induk yang diperlukan; tidak memverifikasi kesamaan direktori kosong.
- Isi data/foto tidak dibaca, dihitung, disalin, dipindahkan, atau diverifikasi. Foto yang sudah ada di REPO dibiarkan di tempatnya.
- .git dan virtual environment tidak disentuh. Tidak membuat commit, staging, atau push.
- Tidak ada klaim tes lulus: tes tidak dijalankan pada pemulihan ini.

## Perintah untuk Pemilik

Perintah berikut disediakan untuk pemilik dan tidak dijalankan dalam pemulihan ini.

```powershell
cd C:\Users\venerdi\Documents\pusaka3d
python -m pytest tests -q
git status --short
```
