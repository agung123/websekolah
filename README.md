# Website Sekolah — SMP Negeri Contoh (Statis HTML/CSS)

Website statis siap pakai untuk sekolah, dibangun dengan HTML, CSS, dan sedikit JavaScript (tanpa framework, tanpa database). Bisa langsung di-hosting **gratis** di GitHub Pages.

## Struktur Folder

```
website-sekolah/
├── index.html          → Beranda
├── profil.html          → Sejarah, Visi-Misi, Struktur Organisasi, Sarana Prasarana
├── akademik.html         → Kurikulum, Ekstrakurikuler, Kalender Akademik
├── ppdb.html            → Jadwal, syarat, dan formulir PPDB
├── berita.html          → Daftar berita & pengumuman
├── galeri.html          → Galeri foto kegiatan
├── kontak.html          → Info kontak, peta lokasi, formulir kontak
├── css/style.css        → Semua styling (warna, tipografi, layout)
├── js/script.js         → Menu mobile & penanda halaman aktif
└── assets/img/          → Logo & foto (masih placeholder, ganti dengan foto asli)
```

## 1. Sebelum Publish — Ganti Konten Placeholder

Semua data di file ini masih **contoh** ("SMP Negeri Contoh", alamat, statistik siswa, dll). Sebelum online, cari dan ganti:

| Yang perlu diganti | Lokasi |
|---|---|
| Nama sekolah, alamat, telepon, email | Muncul di semua file (header & footer) |
| Logo sekolah | `assets/img/logo.png` |
| Foto hero, gedung, galeri | `assets/img/hero-kegiatan.jpg`, `gedung-sekolah.jpg`, `assets/img/galeri/foto1-8.jpg` |
| Visi, misi, sejarah | `profil.html` |
| Kurikulum & ekstrakurikuler | `akademik.html` |
| Jadwal & syarat PPDB | `ppdb.html` |
| Berita | `berita.html` |
| Peta lokasi (Google Maps embed) | `kontak.html` — cara ambil link baru: buka Google Maps → cari lokasi sekolah → **Bagikan** → **Sematkan Peta** → salin kode `src="..."` |

Tips: gunakan fitur **Find and Replace** di editor teks (VS Code, Notepad++) untuk mengganti "SMP Negeri Contoh" ke nama sekolah Bapak di semua file sekaligus.

## 2. Formulir PPDB & Kontak

Form di `ppdb.html` dan `kontak.html` masih tampilan saja (belum terhubung ke mana pun). Untuk membuat form benar-benar mengirim data tanpa perlu server sendiri, dua opsi termudah:

- **Google Forms** — ganti seluruh form dengan formulir Google Forms yang di-embed (gratis, hasil masuk ke Google Sheets otomatis)
- **Formspree** (formspree.io) — tambahkan `action="https://formspree.io/f/xxxxxxx"` dan `method="POST"` pada tag `<form>`, hasil dikirim ke email Bapak

## 3. Deploy ke GitHub Pages (Gratis)

### Langkah-langkah:

1. **Buat akun GitHub** (jika belum punya) di [github.com](https://github.com)

2. **Buat repository baru**
   - Klik tombol **New repository**
   - Beri nama, misalnya `website-sekolah`
   - Pilih **Public**
   - Klik **Create repository**

3. **Upload file website**
   - Di halaman repository, klik **Add file → Upload files**
   - Seret (drag) seluruh isi folder `website-sekolah` (bukan foldernya, tapi isinya: `index.html`, folder `css`, `js`, `assets`, dll)
   - Klik **Commit changes**

4. **Aktifkan GitHub Pages**
   - Buka tab **Settings** pada repository
   - Klik menu **Pages** di sidebar kiri
   - Pada **Source**, pilih branch `main` dan folder `/ (root)`
   - Klik **Save**

5. **Akses website**
   - Tunggu 1–2 menit, lalu website bisa diakses di:
     `https://<username-github-anda>.github.io/website-sekolah/`
   - Alamat ini muncul juga di halaman Settings → Pages setelah aktif

### Alternatif: Menggunakan Git (untuk yang terbiasa command line)

```bash
cd website-sekolah
git init
git add .
git commit -m "Website sekolah pertama"
git branch -M main
git remote add origin https://github.com/<username-anda>/website-sekolah.git
git push -u origin main
```

Lalu aktifkan GitHub Pages seperti langkah 4 di atas.

## 4. (Opsional) Pakai Domain Sekolah Sendiri (.sch.id)

Jika sudah punya domain resmi (misalnya `namasekolah.sch.id`):
1. Di repository GitHub → **Settings → Pages → Custom domain**, masukkan domain tersebut
2. Di panel pengelola domain, tambahkan DNS record jenis **CNAME** yang mengarah ke `<username-github-anda>.github.io`
3. Tunggu propagasi DNS (bisa beberapa jam), lalu centang **Enforce HTTPS**

## 5. Update Konten di Kemudian Hari

Karena ini website statis, update berita/pengumuman dilakukan dengan cara:
1. Edit langsung file `.html` terkait (misalnya tambah satu blok `.news-card` baru di `berita.html`)
2. Upload ulang / commit perubahan ke GitHub
3. Website otomatis ter-update dalam 1–2 menit

Tidak ada dashboard admin di setup ini — jika ke depannya perlu banyak orang non-teknis meng-update berita secara rutin, pertimbangkan migrasi ke WordPress.

---

Dibuat dengan HTML, CSS, dan JavaScript — ringan, cepat, dan gratis untuk di-hosting.
