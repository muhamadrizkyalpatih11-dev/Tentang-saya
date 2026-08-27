# Portfolio — Bima Rizki Maulana

Website portfolio statis (HTML/CSS/JS murni, tanpa framework, tanpa build step).

## Struktur file

```
.
├── index.html      # semua konten & struktur halaman
├── style.css       # semua styling
├── script.js       # semua interaktivitas (menu mobile, scroll reveal, dll)
├── vercel.json     # konfigurasi Vercel (clean URLs + cache headers)
└── .gitignore
```

Karena ini situs statis murni, **tidak perlu `package.json`, `npm install`, atau build command apa pun.** Vercel akan langsung menyajikan `index.html` sebagai halaman utama.

## Cara Deploy ke Vercel

### Opsi A — Lewat Vercel CLI (paling cepat)

1. Install CLI (sekali saja):
   ```bash
   npm install -g vercel
   ```
2. Masuk ke folder project ini lalu jalankan:
   ```bash
   vercel
   ```
3. Ikuti pertanyaan di terminal:
   - Set up and deploy? **Y**
   - Framework preset: pilih **Other**
   - Build Command: kosongkan (Enter)
   - Output Directory: kosongkan / `.` (Enter)
4. Setelah selesai, jalankan `vercel --prod` untuk deploy ke production.

### Opsi B — Lewat GitHub + Dashboard Vercel

1. Push folder ini ke repository GitHub baru:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: portfolio site"
   git branch -M main
   git remote add origin <URL_REPO_KAMU>
   git push -u origin main
   ```
2. Buka [vercel.com/new](https://vercel.com/new), import repository tersebut.
3. Saat konfigurasi project:
   - **Framework Preset:** Other
   - **Build Command:** biarkan kosong
   - **Output Directory:** biarkan kosong
4. Klik **Deploy**. Selesai dalam ~30 detik.

## Kustomisasi cepat

| Yang mau diubah | Lokasi di kode |
|---|---|
| Nama, profesi, deskripsi hero | `index.html` → bagian `<section class="hero">` |
| Foto profil | ganti URL `src` pada tag `<img>` di bagian Hero & About |
| Daftar skill & persentase | `index.html` → bagian `<section class="skills">` |
| Project & link "Lihat Project" | `index.html` → bagian `<section class="projects">` |
| Timeline pengalaman | `index.html` → bagian `<section class="experience">` |
| Link sosial media (IG/GitHub/TikTok/LinkedIn) | ganti `href="#"` di bagian Contact & Footer |
| Warna aksen (emas) | `style.css` → variabel `--accent` di paling atas |
| Font | `style.css` → variabel `--font-display`, `--font-body`, `--font-mono` + link Google Fonts di `index.html` |

## Menjalankan secara lokal (opsional, sebelum deploy)

Tidak wajib, tapi kalau mau preview dulu:

```bash
npx serve .
```

atau cukup buka `index.html` langsung di browser.
