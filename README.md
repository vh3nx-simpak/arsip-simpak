# Portal Arsip PDF SIMPAK versi Google Drive (tanpa Apps Script)

Halaman ini menampilkan daftar PDF SIMPAK yang sudah dikirim ke folder
Google Drive **Simpak** (`daftar-pdf.json`), persis seperti portal Apps Script,
tetapi berupa berkas HTML biasa. Bisa di-host di Google Sites, GitHub Pages,
atau dibuka langsung dari komputer. Tidak memakai Apps Script, jadi tidak
terkena bug "Maaf, saat ini tidak dapat membuka file" saat browser masuk ke
beberapa akun Google sekaligus.

Yang dibutuhkan hanya: browser dan internet. Pengguna tidak perlu login Google
untuk membuka daftar; untuk membuka PDF Google Drive sendiri yang meminta
pemilihan akun bila pengguna masuk ke beberapa akun.

Tampilan mengikuti aplikasi SIMPAK: warna, logo, kartu ringkas, dan sakelar
**mode gelap / terang** di kanan atas (pilihan disimpan di browser, bawaan
mode gelap). Di mode gelap pil terpilih berlatar solid dengan teks gelap,
di mode terang teksnya terbaca di atas kertas terang.

## Isi folder

| Berkas | Gunanya |
|---|---|
| `index.html` | Halaman portal. Hanya membaca, tidak pernah mengubah atau menghapus berkas. |
| `README.md` | Panduan ini. |

Alat pendukung di proyek SIMPAK:

| Berkas | Gunanya |
|---|---|
| `tools/buat-indeks-drive.js` | Membuat ulang `daftar-pdf.json` di folder Drive dari database SIMPAK. |
| `tools/uji-indeks-drive.js` | Menguji pembuat indeks pada salinan data (data asli tidak disentuh). |
| `tools/uji-portal-drive.js` | Server Drive tiruan di komputer untuk menguji `index.html` di browser. |

## Yang perlu disiapkan (sekali saja)

### 1. Bagikan folder Simpak di Google Drive

1. Buka folder **Simpak** di Google Drive.
2. Klik kanan folder, pilih **Bagikan** lalu **Bagikan**.
3. Pada "Akses umum", pilih **Siapa saja yang punya tautan** dengan peran
   **Pengunjung** (hanya bisa melihat).
4. Folder turunannya (Dokumen, TA2026, dan seterusnya) ikut bisa dibaca.

Perlu diketahui: siapa pun yang punya tautan folder atau halaman bisa melihat
daftar dan membuka PDF-nya. Sama seperti portal Apps Script yang memakai akses
"Anyone". Jangan bagikan folder lain di luar Simpak.

### 2. Ambil ID folder Simpak

Buka folder di Drive, lihat alamatnya di browser:

```
https://drive.google.com/drive/folders/1AbCdEfGhIjKlMnOpQrStUvWxYz
                                       ^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                       ini ID foldernya
```

### 3. Buat API key Google Drive (gratis)

1. Buka <https://console.cloud.google.com/>, masuk dengan akun Google Anda.
2. Buat proyek baru, misalnya `portal-simpak`.
3. Buka **APIs & Services > Library**, cari **Google Drive API**, klik **Enable**.
4. Buka **APIs & Services > Credentials > Create credentials > API key**.
   Salin kuncinya.
5. (Disarankan) Klik **Edit API key**, di bagian *Application restrictions* pilih
   **Websites** lalu tambahkan alamat tempat halaman ini di-host, misalnya
   `https://sites.google.com` atau `https://namahosting.pages.dev/*`, agar kunci
   tidak bisa dipakai situs lain. Di *API restrictions* pilih **Google Drive API** saja.

Kunci ini memang terlihat di kode halaman (memang begitu cara kerja API key untuk
situs publik); ia hanya bisa membaca berkas yang sudah dibagikan untuk umum.

### 4. Isi pengaturan di `index.html`

Buka `index.html` dengan Notepad, cari bagian `KONFIGURASI` (di bagian atas
`<script>`), lalu isi:

```js
const KONFIGURASI = {
  folderDrive: '1AbCdEfGhIjKlMnOpQrStUvWxYz',
  kunciApi: 'AIza....kunci Anda....',
  namaIndeks: 'daftar-pdf.json',
  alamatApi: 'https://www.googleapis.com/drive/v3'
};
```

Simpan.

### 5. Pasang di Google Sites / GitHub Pages

- **Google Sites**: buka situs Anda, pilih **Insert > Embed > Embed code**, lalu
  tempel seluruh isi `index.html`. Bisa juga menaruh berkas di hosting lalu
  menautkannya dengan tombol/link biasa.
- **GitHub Pages / Netlify / Cloudflare Pages**: unggah folder ini apa adanya.
  Buka `index.html` dengan server (bukan klik dua kali berkasnya) agar Google
  Drive API bisa diakses; alamat `https://...` sudah cukup.

## Kalau `daftar-pdf.json` tidak ada atau perlu dibuat ulang

Jalankan dari folder `simpeka` di komputer yang ada folder Google Drive for
Desktop-nya (musik/sinkron folder Simpak):

```powershell
# hanya memeriksa
node tools\buat-indeks-drive.js "G:\My Drive\Simpak" --cek

# menulis daftar-pdf.json
node tools\buat-indeks-drive.js "G:\My Drive\Simpak"

# memilih folder data atau tahun lain
node tools\buat-indeks-drive.js "G:\My Drive\Simpak" --data "C:\Data\SIMPAK\data" --tahun 2026
```

Daftar lama disimpan sebagai `daftar-pdf.json.lama`. Isi tiap entri sama dengan
yang ditulis SIMPAK saat mengirim PDF, jadi portal Apps Script lama tetap bisa
membacanya.

## Menguji di komputer

```powershell
# 1. uji pembuat indeks pada salinan data
node D:\Game\OpenBot\simpeka\tools\uji-indeks-drive.js

# 2. buat indeks tiruan, lalu jalankan Drive tiruan
node D:\Game\OpenBot\simpeka\tools\buat-indeks-drive.js "$env:TEMP\opencode\uji-portal-drive\Simpak" --data "D:\Game\OpenBot\simpeka\data" --tahun 2026
node D:\Game\OpenBot\simpeka\tools\uji-portal-drive.js "$env:TEMP\opencode\uji-portal-drive\Simpak\daftar-pdf.json" 8781
```

Buka `http://127.0.0.1:8781/` di browser. Tambahkan `?galat=api`, `?galat=404`,
`?galat=izin`, atau `?galat=rusak` untuk melihat tampilan pesan kesalahan.
Server tiruan otomatis mengganti `folderDrive`, `kunciApi`, dan `alamatApi`
di halaman yang disajikan, jadi konfigurasi asli di `index.html` tidak berubah.

## Sama dengan portal Apps Script?

Ya. Tampilan, filter (cari, sub kegiatan, penyedia, jenis dokumen, jenis
pembayaran), urutan dokumen, dan tautan Drive viewer (`https://drive.google.com/file/d/<ID>/view`)
sama seperti `portal-apps-script/Index.html` dan `Code.gs`. Warna, logo, dan
mode gelap/terang ditambahkan mengikuti `app/public/app-desain.css` SIMPAK.

Logo dan ikon halaman disematkan langsung di dalam `index.html` (bukan berkas
terpisah) supaya tetap tampil saat halaman di-embed di Google Sites. Untuk
memperbarui logo, jalankan ulang langkah penyalinan logo di `app/public/logo.png`.
