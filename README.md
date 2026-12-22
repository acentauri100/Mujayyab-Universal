# Mujayyab Universal P1.10

**SamawatLab Instrument Studio — Muhammad Thoyfur**

Simulator rancangan mekanik Rubu’ Mujayyab modern berpenggerak azimut dan elevasi. Versi P1.10 mengganti pemberat berlengan dengan pemberat kompak di tepi siku yang kosong, tanpa mengubah mekanisme azimut tiga lapis.

## Fitur

- Pilihan radius Rubu’ 180–300 mm dan diameter dial azimut 340–600 mm, dengan penyesuaian dimensi transmisi.
- Pergeseran teleskop ke belakang dan simulasi pemberat tepi (massa otomatis/manual, atau dilepas).
- Orientasi sisi baca kanan/kiri.
- Gerak elevasi 0°–90° dan azimut 0°–360°, knob halus, penggaris gravitasi/manual.
- Tampak rakitan, samping, atas, sisi mekanik, serta potongan penunjang.
- Estimasi dimensi, momen gravitasi, massa, resolusi nominal, dan ekspor daftar komponen CSV.

## Berkas

| Berkas | Fungsi |
|---|---|
| `index.html` | Simulator lengkap; CSS, JavaScript dan SVG dirender secara internal. |
| `README.md` | Dokumentasi dan panduan publikasi. |
| `LICENSE` | Ketentuan penggunaan karya. |
| `.nojekyll` | Opsional: menyajikan situs sebagai berkas statis tanpa pemrosesan Jekyll. |

## Menjalankan secara lokal

Ekstrak paket ZIP, lalu buka `index.html` dengan browser modern. Tidak diperlukan instalasi pustaka tambahan, server, API, atau koneksi internet untuk fungsi utama. Tautan referensi teknis eksternal memerlukan internet apabila dibuka.

## Mengunggah ke GitHub Pages

1. Masuk ke GitHub dan buat repositori baru, misalnya `Mujayyab-Universal`. Pilih visibilitas yang sesuai dengan izin publikasi dan kemampuan GitHub Pages pada akun Anda.
2. Ekstrak ZIP. Unggah **isi** paket ke root repositori, bukan ZIP itu sendiri atau folder luarnya. Pastikan `index.html` berada langsung pada branch `main` (atau branch yang Anda pilih).
3. Commit berkas.
4. Buka **Settings → Pages**.
5. Pada bagian **Build and deployment**, pilih **Deploy from a branch**.
6. Pilih branch `main`, folder `/(root)`, kemudian **Save**.
7. Tunggu proses publikasi selesai. Buka tautan situs yang ditampilkan di Settings → Pages. Format URL untuk situs proyek umumnya `https://USERNAME.github.io/NAMA-REPOSITORI/`.

Dokumentasi resmi: [GitHub Pages — configuring a publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

Jika `.nojekyll` tidak terlihat saat upload, paket ini tetap dapat digunakan dengan pemrosesan bawaan karena simulator hanya berisi HTML mandiri tanpa dependensi khusus. Berkas kosong tersebut dapat dibuat langsung lewat **Add file → Create new file** dengan nama `.nojekyll` bila diperlukan.

## Pembaruan versi

Untuk memperbarui situs di kemudian hari, ganti `index.html` pada branch publikasi dengan HTML versi terbaru, pertahankan nama `index.html`, dan commit perubahan.

## Batas model

Ini adalah **simulator konsep mekanik**, bukan gambar manufaktur, kalkulator ephemeris, atau instrumen yang telah divalidasi secara fisik. Dimensi, massa, pusat berat, dan gear merupakan perkiraan desain. Verifikasi kapasitas bearing, rem, stabilitas, alinyemen, clearance komponen, sambungan dan toleransi material sebelum pembuatan. Pemberat yang sama massanya dengan teleskop tidak berarti semua momen elevasi menjadi nol. Jangan melihat Matahari secara langsung melalui teleskop.

Rujukan teknis tersedia pada halaman simulator. Hak penggunaan mengikuti berkas LICENSE. Publikasi repositori dan distribusi ulang memerlukan izin pemilik karya.
