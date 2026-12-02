# Monitoring PDP sampai Oktober 2026 — DIV SAK, PT PLN (Persero)

Dashboard satu halaman (single-page) untuk memantau **PDP (Pekerjaan Dalam
Pelaksanaan)**: infografis sebaran proyek per UIP, performance monitoring,
early warning system (EWS), rincian kategori D1–D4, 9 cluster proyek
berkendala, daftar legacy **Proyek Ex-APBN** (dengan filter **Kondisi
Aktual**), menu baru **61 Proyek PDP PWC** (proyek terindikasi impairment
hasil review auditor eksternal), dan rekonsiliasi nilai PDP DIV PMO vs DIV
AKT (SAP). Tampilan & logikanya mengikuti dashboard versi sebelumnya, namun
datanya sekarang diambil dari **DUA Google Spreadsheet sekaligus** (lihat
bagian "Sumber data" di bawah) sehingga selalu bisa diperbarui tanpa
mengedit HTML.

## Struktur folder

```
index.html               -> tampilan dashboard (HTML+CSS+JS, tidak perlu diedit)
build_data.py             -> script Python yang mengambil data dari KEDUA Google
                             Spreadsheet dan mengubahnya menjadi data/pdp-data.json
map_path.txt              -> data path SVG peta Indonesia (statis, untuk peta bubble)
data/pdp-data.json        -> data hasil olahan (dibaca oleh index.html lewat fetch())
requirements.txt          -> dependency Python (openpyxl)
.github/workflows/
  update-data.yml          -> GitHub Action: ambil data terbaru tiap hari + deploy ke Pages
```

## Cara kerja singkat

1. `build_data.py` membaca **dua** spreadsheet:
   - Spreadsheet **utama** "Pelaporan PDP Oktober 2026 inc EXAPBN dan PWC"
     (env `SHEET_ID`) — sumber untuk sheet `ATBM`, `All Settlement`,
     `Rekap Settlement`, `Rekap Nilai PDP-ATBM`, `D1`, `D2`, `D3`, `D4`,
     `Rekap Biaya ditangguhkan`, `Biaya Ditangguhkan`, `SAP-DIVAKT`,
     `Ringkasan Ex APBN vs PDP Juni`, `List Project Ex-APBN`, dan
     `61 Proyek PDP PWC`.
   - Spreadsheet **lama** "data pdp sampai juni" (env `SHEET_ID_OLD`) —
     **hanya** dipakai untuk sheet `Cluster Proyek 1-9`, karena sheet ini
     sudah tidak ada lagi di spreadsheet utama yang baru (dikonfirmasi: data
     cluster tetap memakai sumber lama apa adanya, belum dimigrasikan oleh
     pemilik data ke spreadsheet baru).

   Keduanya digabung menjadi satu file `data/pdp-data.json` — persis skema
   data yang dipakai dashboard.
2. `index.html` memuat `data/pdp-data.json` lewat `fetch()` saat halaman
   dibuka, lalu menjalankan seluruh logika dashboard (peta, grafik Chart.js,
   tabel, filter, deteksi proyek kritis) di sisi browser. Teks periode di
   topbar/sidebar/footer juga di-set otomatis dari `data.meta` saat halaman
   dimuat, jadi tidak perlu diedit manual lagi setiap bulan snapshot berganti.
3. GitHub Action (`update-data.yml`) menjalankan `build_data.py` setiap
   hari secara otomatis, meng-commit `data/pdp-data.json` jika ada
   perubahan, lalu mem-publish ulang ke GitHub Pages — jadi dashboard
   selalu menampilkan data terbaru dari kedua spreadsheet tanpa Anda perlu
   melakukan apa pun secara manual.

## Deploy ke GitHub Pages (langkah demi langkah)

1. Buat repository baru di GitHub (bisa publik atau privat — privat pun
   tetap bisa memakai GitHub Pages di paket berbayar; kalau ingin gratis,
   pakai repo publik).
2. Upload semua file di folder ini ke repository tersebut (lewat
   "Add file → Upload files" di web GitHub, atau lewat `git push` biasa).
3. Buka **Settings → Pages** di repo, pada "Build and deployment" pilih
   source **GitHub Actions**.
4. Buka **Settings → Actions → General**, pastikan "Workflow permissions"
   diset ke **Read and write permissions** (supaya Action bisa melakukan
   commit otomatis untuk `data/pdp-data.json`).
5. Buka tab **Actions**, jalankan workflow **"Update data & deploy
   dashboard"** sekali secara manual ("Run workflow") untuk build pertama.
6. Setelah selesai, link dashboard bisa dilihat di
   **Settings → Pages** (format umumnya
   `https://<username>.github.io/<nama-repo>/`).

Setelah langkah di atas, dashboard akan otomatis memperbarui datanya
**setiap hari jam 06:00 WIB** mengikuti isi kedua spreadsheet terbaru. Anda
juga bisa memicu update kapan saja lewat tombol "Run workflow" di tab
Actions.

## Sumber data (Google Spreadsheet)

**Spreadsheet utama** (data PDP, EX-APBN, PWC — bulan snapshot Oktober 2026):
`https://docs.google.com/spreadsheets/d/1tedZS1v7bmuiWOfuHewqLaaeLj03eW0P_1a6cTSspsU`

**Spreadsheet lama** (hanya untuk sheet Cluster Proyek 1-9):
`https://docs.google.com/spreadsheets/d/15RlWr9D1QsWxqBKnzFlz0bcFhzkxxM_xLvxYjpR-SzQ`

Kedua spreadsheet ini **harus** tetap di-share sebagai **"Anyone with the
link can view"** (siapa pun yang punya link bisa melihat) agar
`build_data.py` bisa mengambil datanya secara otomatis lewat GitHub Action.
Jika Anda membuat salinan spreadsheet sendiri, atur ID spreadsheet baru
lewat **Settings → Secrets and variables → Actions → Variables**, buat
variable `SHEET_ID` (spreadsheet utama) dan/atau `SHEET_ID_OLD` (spreadsheet
cluster) berisi ID spreadsheet Anda (bagian di antara `/d/` dan `/edit`
pada URL spreadsheet).

Struktur sheet yang dibutuhkan dari **spreadsheet utama** (nama sheet harus
persis sama):

| Sheet                     | Isi                                                        |
|---------------------------|-------------------------------------------------------------|
| `SAP-DIVAKT`               | Saldo PDP per entitas (tarikan SAP dari DIV AKT)             |
| `Rekap Settlement`         | Target & realisasi settlement PDP/ATBM ke Aset Tetap per UIP (bulanan JAN-DES + target s.d bulan snapshot) |
| `D1`, `D2`, `D3`           | Daftar proyek per kategori (settlement, penerbitan SLO, konstruksi berjalan) |
| `D4`                       | Material PDP yang belum termanfaatkan                        |
| `Biaya Ditangguhkan`       | Biaya pra-konstruksi yang belum masuk PDP                    |
| `List Project Ex-APBN`     | Daftar legacy proyek era APBN (kontrak, kontraktor, progres ST-1/ST-2/RLB/SLO/STOP-STAP-STP, klausul FAC/PRK, **Kondisi Actual**) |
| `61 Proyek PDP PWC`        | 61 proyek terindikasi impairment tahun 2026 (hasil review auditor eksternal PWC) — nama proyek, jenis, saldo PDP |

Sheet `ATBM`, `All Settlement`, `Rekap Nilai PDP-ATBM`, `Rekap Biaya
ditangguhkan`, dan `Ringkasan Ex APBN vs PDP Juni` sudah ada di spreadsheet
utama tapi **belum dipakai** oleh dashboard versi ini (di luar permintaan
awal); bisa jadi bahan pengembangan menu baru berikutnya bila diperlukan.

Dari **spreadsheet lama**, hanya sheet `Cluster Proyek 1-9` yang dibaca.

Khusus sheet `List Project Ex-APBN`: formatnya adalah formulir baku (template
pelaporan BPKP) dengan header yang menyebar 2-3 baris dan proyek dikelompokkan
per UIP lewat baris judul `UIP <NAMA>` (tanpa nomor urut) yang diselingi baris
proyek bernomor. `build_data.py` mencari baris header secara otomatis (baris
yang kolom pertamanya persis "NO"), lalu kolom-kolom berikutnya diambil sesuai
urutan tetap A-X pada template ini. Kalau BPKP mengubah urutan kolom di
template, sesuaikan konstanta `C_FUNGSI`, `C_KONTRAK`, dst. di fungsi
`parse_ex_apbn()` pada `build_data.py`.

## Menjalankan / mengetes secara lokal

```bash
pip install -r requirements.txt

# opsi A: pakai kedua spreadsheet online langsung (harus sudah publik/"anyone with link")
python3 build_data.py

# opsi B: pakai file Excel yang sudah didownload manual (File > Download > .xlsx)
#   letakkan sebagai sheet.xlsx (utama) dan sheet_old.xlsx (cluster) di folder ini, lalu:
LOCAL_XLSX=sheet.xlsx LOCAL_XLSX_OLD=sheet_old.xlsx python3 build_data.py

# lalu buka dashboard lewat web server lokal (WAJIB pakai server, tidak bisa
# dibuka langsung dari file lokal karena fetch() butuh http:// atau https://)
python3 -m http.server 8000
# buka http://localhost:8000/index.html di browser
```

## Menambah bulan baru di spreadsheet

Struktur spreadsheet saat ini mendukung 14 bulan tetap: September 2025
sampai Oktober 2026, dengan **Oktober 2026 sebagai bulan snapshot** yang
ditampilkan di seluruh dashboard (KPI, peta, tabel D1-D4, dsb). Karena nama
bulan September & Oktober muncul dua kali (2025 dan 2026), pencarian kolom
snapshot SELALU menyertakan tahun supaya tidak salah kena kolom tahun
sebelumnya (lihat variabel `SNAPSHOT_BULAN`/`SNAPSHOT_TAHUN` di
`build_data.py`).

Kalau Anda menambah kolom bulan baru (misal November 2026) di sheet
`D1`/`D2`/`D3`/`D4`/`Biaya Ditangguhkan`, ikuti nama kolom yang sama persis
dengan pola sebelumnya (`Saldo PDP <Bulan> <Tahun>`, `Progress Fisik (%) ...
<Bulan> <Tahun>` khusus `D3`, `Nilai <Bulan> <Tahun>` khusus `Biaya
Ditangguhkan`), lalu:

1. Tambahkan entri bulan baru ke daftar `BULAN` di bagian atas
   `build_data.py`.
2. Ubah `PERIODE_LABEL` di `build_data.py` ke bulan snapshot yang baru
   (mis. `"November 2026"`) — `SNAPSHOT_BULAN`/`SNAPSHOT_TAHUN` otomatis
   mengikuti entri terakhir `BULAN`, jadi biasanya cukup ubah `BULAN` dan
   `PERIODE_LABEL` saja.
3. Di sheet `Rekap Settlement`, kolom bulanan JAN-DES sudah mencakup
   kalender penuh satu tahun — tidak perlu ditambah, cukup pastikan nama
   bulan snapshot baru (`SNAPSHOT_BULAN`) ada di daftar pemetaan bulan pada
   `parse_rekap_settlement()`.

Script ini mencari kolom berdasarkan **teks header**, bukan posisi/urutan
kolom, jadi cukup aman walau urutan kolom di spreadsheet berantakan — asal
teks headernya konsisten dengan bulan-bulan sebelumnya.

## Menggunakan dashboard ini di aplikasi lain / AI app builder

`index.html` + folder `data/` adalah situs statis biasa (tidak butuh
backend/database server) — jadi bisa langsung dipakai/di-embed di:
- **GitHub Pages** (lihat langkah di atas) — paling sederhana.
- Platform hosting statis lain (Netlify, Vercel, Cloudflare Pages, dsb) —
  cukup upload folder ini, atur `build_data.py` untuk jalan terjadwal
  lewat fitur scheduled build masing-masing platform.
- Di-embed via `<iframe>` ke dalam website/aplikasi lain.
- Dibaca ulang oleh AI app builder (mis. untuk dimodifikasi tampilannya)
  karena seluruh logika ada di satu file `index.html` yang mudah dibaca.

## Menu "Proyek Ex-APBN" (+ filter Kondisi Aktual baru)

Menu ini (di "Detail Proyek PDP") menampilkan legacy proyek era APBN yang
datanya diambil dari sheet `List Project Ex-APBN`: kartu infografis (total
proyek, sudah beroperasi, jenis proyek terbanyak, jumlah proyek yang belum
ada amandemen FAC, sisa anggaran investasi), grafik distribusi per
fungsi/kondisi/unit/status perusahaan kontraktor, serta tabel proyek yang
bisa dicari & difilter per **UIP**, **Kondisi Aktual**, dan **Fungsi**
sekaligus (filter baru: dropdown "Semua Kondisi Aktual" di sebelah filter
UIP, berisi seluruh nilai Kondisi Actual yang ada di spreadsheet — mis.
Operasi, Konstruksi, Selesai, Terkendala, Terminasi, dll). Klik satu baris
untuk melihat detail lengkap: nomor & tanggal kontrak, kontraktor, status
proyek, progres serah terima (ST-1/ST-2/RLB/SLO/STOP-STAP-STP), klausul
PA/Klaim/FAC, status PRK, dan keterangan tambahan.

Beberapa nilai teks yang ejaannya tidak konsisten di spreadsheet asal (mis.
"Aktif"/"AKTIF", "Tidak ada"/"Tidak Ada"/"TIDAK") dirapikan/dikelompokkan
otomatis oleh `build_data.py` khusus untuk kebutuhan grafik ringkasan —
teks asli apa adanya (termasuk untuk filter Kondisi Aktual) tetap
ditampilkan di tabel & detail per proyek.

## Menu baru "61 Proyek PDP PWC"

Menu ini (di "Detail Proyek PDP", tepat di bawah "Proyek Ex-APBN")
menampilkan **List 61 Proyek Terindikasi Impairment Tahun 2026**, hasil
review auditor eksternal PWC (PricewaterhouseCoopers), diambil dari sheet
`61 Proyek PDP PWC`: kartu infografis (total proyek, jenis proyek
terbanyak, jumlah jenis proyek, total saldo PDP yang tersedia), grafik
distribusi jenis proyek (PLTA/PLTU/PLTMG/PLTM/Transmisi), dan tabel yang
bisa dicari & difilter per jenis.

**✓ Status kualitas data (terakhir dicek):** kolom "Saldo PDP Oktober 2026"
pada sheet sumber ini sempat bernilai `#REF!` (referensi formula rusak)
untuk seluruh 61 baris pada versi spreadsheet sebelumnya — **sudah
diperbaiki oleh pemilik spreadsheet** dan sekarang berisi nilai valid untuk
seluruh 61 proyek (total Rp 40,02 T, cocok dengan baris "Total" di sheet
sumber). Dashboard menampilkan banner hijau "Kualitas Data Baik" di menu
ini selagi semua baris valid.

`build_data.py` tetap menoleransi kemungkinan `#REF!`/`#N/A`/`#VALUE!`
muncul kembali di masa depan pada baris tertentu (mis. kalau ada proyek
baru yang formulanya belum sempat dihitung ulang): baris yang bermasalah
akan ditandai, ditampilkan sebagai "– (data rusak)" di tabel tanpa
menggagalkan seluruh proses build, dan dashboard otomatis menampilkan
banner merah berisi jumlah baris yang masih bermasalah bila itu terjadi.

## Catatan tentang struktur data baru vs versi sebelumnya

Dibanding versi dashboard sebelumnya (snapshot Juni 2026, 1 spreadsheet, 8
sheet), versi ini memakai 2 spreadsheet (14 sheet di spreadsheet utama + 1
sheet cluster dari spreadsheet lama) dengan beberapa perubahan struktur:

- Kolom "Nilai Kontrak Awal" & "Nilai Kontrak Akhir" di sheet `D1`/`D2`
  sekarang terpisah & berurutan benar (versi sheet lama punya bug urutan
  kolom yang membuat `build_data.py` versi lama harus memakai workaround;
  workaround itu sudah **dihapus** di versi ini karena tidak diperlukan lagi).
- Sheet `Rekap Settlement` sekarang jauh lebih sederhana: target & realisasi
  settlement per UIP sudah tersedia langsung sebagai kolom biasa (versi
  lama harus men-scan 5 tabel pivot "Sum of NILAI SETTLEMENT" secara manual
  — logika pivot-scanning itu sudah **dihapus** dan diganti pembacaan tabel
  langsung, jauh lebih sederhana & tidak rapuh terhadap perubahan tata letak).
- Tabel bulanan settlement (JAN-DES) sekarang mencakup kalender penuh 12
  bulan (vs. Jan-Jun saja sebelumnya); dashboard tetap hanya menampilkan
  tren sampai bulan snapshot (Oktober) karena kolom bulan-bulan setelahnya
  tampak berisi nilai yang belum tentu merupakan realisasi aktual
  (kemungkinan proyeksi/forward-dated), sehingga tidak ditampilkan di tren
  grafik agar tidak menyesatkan pembaca.
- Teks periode snapshot di topbar/period-pill/sidebar-footer/footer
  sekarang **dinamis** (diambil dari `data.meta.period`/`data.meta.generated`
  saat halaman dimuat), bukan hardcode di HTML seperti versi sebelumnya —
  jadi tidak akan basi lagi kalau lupa diedit manual saat bulan snapshot
  berganti.

Peta sebaran (path SVG Indonesia dan posisi bubble tiap UIP di
`map_path.txt`/`build_data.py`) bersifat statis/presentasional dan tidak
berasal dari spreadsheet — hanya nilai (d1/d2/d3/d4/total) di tiap unit
yang dihitung dari data live.
