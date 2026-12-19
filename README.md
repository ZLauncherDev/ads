# Template server banner ZACRAFT

Folder ini adalah **template hosting statis**, bukan jaringan iklan dan belum menghasilkan pendapatan.
File JSON dan gambar akan diambil ZLauncher melalui HTTPS.

## Isi folder
- `manifest.json` — data satu banner.
- `banner.png` — gambar placeholder. Ganti dengan banner sponsor yang memang kamu punya izin untuk tampilkan.

## Hosting gratis dengan GitHub Pages
Minta bantuan orang tua/wali untuk membuat atau mengelola akun/organisasi dan repositori jika diperlukan.

1. Buat repositori GitHub bernama, misalnya `zacraft-ads`.
2. Upload `manifest.json` dan `banner.png` ke root repositori.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, pilih branch `main` dan folder `/ (root)`, lalu simpan.
4. Setelah Pages aktif, alamat file biasanya:
   - `https://USERNAME.github.io/REPOSITORY/manifest.json`
   - `https://USERNAME.github.io/REPOSITORY/banner.png`
5. Edit `manifest.json`: ganti `USERNAME` dan `REPOSITORY` pada `image_url` dengan alamat Pages milikmu.
6. Jika sudah ada sponsor yang sah, isi `click_url` dengan alamat HTTPS resmi sponsor. Kalau belum ada, biarkan kosong.
7. Commit perubahan dan tunggu Pages memperbarui file.

## Hubungkan ke ZLauncher
Di `scripts/launcher.gd`, cari:

```gdscript
const AD_MANIFEST_URL := ""
```

Ganti dengan alamat `manifest.json` milikmu, misalnya:

```gdscript
const AD_MANIFEST_URL := "https://USERNAME.github.io/REPOSITORY/manifest.json"
```

Gunakan URL HTTPS penuh. Jangan masukkan URL contoh sebelum repositorinya benar-benar dibuat.

## Format manifest
`manifest.json` harus tetap memakai nama field ini:

```json
{
  "title": "Sponsor ZACRAFT",
  "description": "Deskripsi sponsor",
  "image_url": "https://USERNAME.github.io/REPOSITORY/banner.png",
  "click_url": ""
}
```

ZLauncher saat ini menerima gambar PNG, JPG, atau WebP melalui HTTPS.
`click_url` boleh kosong; tombol kunjungan sponsor tidak akan ditampilkan jika kosong.

## Catatan penting
- Ini hanya mendistribusikan banner yang kamu unggah sendiri; bukan platform periklanan otomatis.
- Jangan mengambil gambar/logo pihak lain tanpa izin.
- Jangan menaruh token, password, atau kunci rahasia di repositori publik.
- Pastikan banner dan tautannya aman serta sesuai aturan.
- Timer 15 detik di launcher tetap berjalan meskipun manifest tidak tersedia.
