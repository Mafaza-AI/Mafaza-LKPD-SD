GENERATOR PROMPT LKPD SD - PAKET GITHUB PAGES

Isi paket:
- index.template.html : sumber halaman (berisi penanda alamat situs untuk pratinjau WhatsApp)
- index.html          : hasil jadi (dibuat ulang otomatis oleh deploy-github.bat)
- Mafaza_GP.png       : logo transparan. Dipakai di kiri atas halaman, ikon tab browser, dan pratinjau WhatsApp
- deploy-github.bat   : upload PERTAMA KALI (membuat repository, aktifkan Pages). Jika repository sudah ada, otomatis memperbarui
- perbarui-github.bat : khusus MEMPERBARUI file di repository yang sudah ada (tidak pernah membuat repository baru)
- .nojekyll           : agar GitHub Pages menayangkan file apa adanya
- .gitignore          : daftar file yang tidak ikut diunggah

PERTAMA KALI (repository belum ada):
1. Ekstrak semua isi zip ke satu folder (jangan pisahkan file).
2. Pasang Git (https://git-scm.com/download/win). Opsional: GitHub CLI (https://cli.github.com) untuk mode otomatis.
3. Klik dua kali deploy-github.bat, isi username GitHub dan nama repository.
4. Mode otomatis (ada GitHub CLI): repository dibuat dan Pages diaktifkan sendiri.
   Mode manual: buat repository kosong di github.com/new, lalu ikuti petunjuk di layar.
5. Situs aktif di https://USERNAME.github.io/NAMA-REPO/ dalam 1-3 menit.

UPDATE (repository sudah ada), cara paling mudah:
1. Ekstrak zip versi baru di folder mana saja (boleh folder baru).
2. Klik dua kali perbarui-github.bat. (deploy-github.bat juga bisa, hasilnya sama). Username dan nama repository diingat dari sebelumnya,
   cukup tekan Enter. Ketik nama yang sama persis jika ingin mengganti.
3. Skrip mendeteksi repository yang sudah ada, lalu hanya memperbarui file-nya (tidak membuat repository baru).
   Jika tidak ada perubahan, skrip memberi tahu dan tidak melakukan apa-apa.
Pengaturan tersimpan di: %USERPROFILE%\.lkpd-deploy.txt

Pratinjau WhatsApp:
- Judul: Mafaza GP - Generator Prompt LKPD. Deskripsi: Generator Prompt LKPD Tingkat SD. Gambar: Mafaza_GP.png.
- WhatsApp menyimpan pratinjau lama. Jika belum berubah, kirim link dengan tambahan ?v=2 di belakangnya.
- Gambar pratinjau harus bisa dibuka publik, jadi repository harus Public.

Untuk mengubah isi halaman: edit index.template.html (bukan index.html), lalu jalankan lagi deploy-github.bat.
