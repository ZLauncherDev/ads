# Template server banner ZACRAFT — banyak banner acak

Folder ini adalah hosting statis untuk banner yang kamu kelola sendiri. Ini bukan jaringan iklan dan tidak otomatis menghasilkan pendapatan.

## Cara kerja
- `manifest.json` menyimpan daftar banner di dalam array `ads`.
- ZLauncher memilih **satu banner secara acak** setiap kali slot iklan dimuat.
- Untuk menambah banner, tambahkan objek baru ke array `ads` dan unggah file gambarnya.
- Format manifest lama yang hanya berisi satu objek juga tetap didukung oleh launcher.

## Menambah banner
Setiap objek iklan memakai field:
- `title`: judul sponsor.
- `description`: deskripsi singkat.
- `image_url`: URL gambar HTTPS (PNG, JPG, atau WebP).
- `click_url`: URL HTTPS tujuan; boleh dikosongkan.

Contoh:

```json
{
  "ads": [
    {
      "title": "Sponsor Pertama",
      "description": "Deskripsi banner pertama",
      "image_url": "https://USERNAME.github.io/REPOSITORY/banner-1.png",
      "click_url": ""
    },
    {
      "title": "Sponsor Kedua",
      "description": "Deskripsi banner kedua",
      "image_url": "https://USERNAME.github.io/REPOSITORY/banner-2.png",
      "click_url": ""
    }
  ]
}
```

Pastikan setiap file gambar sudah diunggah dan URL-nya benar. Untuk menambah banner ketiga, keempat, dan seterusnya, salin satu objek di dalam array `ads`, ubah datanya, lalu pisahkan antarobjek dengan koma.

## Hosting gratis dengan GitHub Pages
1. Buat repositori, misalnya `zacraft-ads`.
2. Unggah `manifest.json` dan semua file banner ke root repositori.
3. Buka **Settings → Pages**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu simpan.
4. Ganti `USERNAME` dan `REPOSITORY` pada seluruh `image_url`.
5. Aktifkan Pages dan tunggu sampai URL HTTPS tersedia.

URL manifest biasanya:
`https://USERNAME.github.io/REPOSITORY/manifest.json`

## Hubungkan ke ZLauncher
Di `scripts/launcher.gd`, atur:

```gdscript
const AD_MANIFEST_URL := "https://USERNAME.github.io/REPOSITORY/manifest.json"
```

Ganti contoh URL dengan URL milikmu yang benar.

## Catatan
- Pemilihan acak terjadi setiap kali ZLauncher meminta manifest untuk menampilkan slot iklan.
- Ini hanya mendistribusikan banner yang kamu unggah sendiri; bukan platform periklanan.
- Gunakan gambar dan tautan yang memang kamu punya izin untuk tampilkan.
- Jangan taruh password, token, atau kunci rahasia di repositori publik.
- Timer 15 detik tetap berjalan meskipun server gagal diakses.
