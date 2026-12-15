# StudyMate

Aplikasi asisten produktivitas mahasiswa: jadwal kuliah, daftar tugas, pengingat, catatan, dan progress.
Dibuat dengan HTML5, CSS3, dan Vanilla JavaScript. Data demo disimpan di localStorage browser.

## Deploy ke GitHub Pages
1. Buat repository baru di GitHub, lalu upload isi folder ini (bukan folder induknya). `index.html` harus berada di root repo.
2. Buka Settings > Pages.
3. Pada "Build and deployment", pilih "Deploy from a branch", branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu sekitar satu menit. Situs aktif di `https://<username>.github.io/<nama-repo>/`.

## Menjalankan lokal
Buka `index.html` langsung di browser. Tidak perlu instalasi atau server.

## Tampilan 3D dan hewan
- Kartu, tombol, dan ikon memiliki efek tebal bergaya 3D. Kartu statistik, banner, dan catatan miring mengikuti kursor (perangkat dengan mouse).
- Hewan (kucing, anjing, kelinci, rubah, kura-kura, anak ayam, kupu-kupu) bergerak di layar. Klik hewan untuk melihat ucapan semangat; mereka melompat saat tugas atau sesi fokus selesai.
- Tombol "Hewan" di pojok kanan bawah mengaktifkan atau mematikan hewan. Efek gerak otomatis dimatikan jika perangkat meminta pengurangan animasi.

## Gaya tampilan baru (Royal, Aurora, Ivory)
- Tombol "Gaya" di kanan bawah mengganti tiga tema: **Royal** (navy dan emas), **Aurora** (neon) dan **Ivory** (krem dan navy). Pilihan tersimpan otomatis.
- Efek: judul serif berkilau, kartu kaca dengan sorotan mengikuti kursor, latar aurora berputar, jam hidup di banner, dan angka statistik yang menghitung naik.
- Pilihan "Tema" lama di Pengaturan disembunyikan karena digantikan tombol Gaya.
