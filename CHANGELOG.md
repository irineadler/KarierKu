# Catatan Perubahan (CHANGELOG)

## v2.0.0
- **Ekspor Word (`.doc`)**: Menambahkan tombol **Ekspor Word (.doc)** di header dan panel editor untuk mengunduh CV maupun surat lamaran ke format `.doc` yang dapat diedit di Microsoft Word, Google Docs, atau LibreOffice Writer.
- **Foto Profil & Opsi Tanpa Foto**: Menambahkan unggah gambar dengan pratinjau thumbnail, kompresi ukuran otomatis di browser, sakelar tampil/sembunyikan foto, serta tombol **Hapus / Tanpa Foto**.
- **Template ATS Ramah Sistem**: Menambahkan template `ATS Ramah Sistem` dengan tata letak satu kolom polos, kontras tinggi, tipografi standar, dan penyembunyian foto otomatis agar ramah parser ATS.
- **Desain Tambahan & Konsistensi**: Menambahkan template `Eksekutif` dan menyeragamkan penerapan desain serta warna aksen pada mode CV dan Surat Lamaran, sekaligus menampilkan *sumber informasi lowongan* dan *alamat perusahaan* secara kondisional pada surat lamaran.
- **Perbaikan Bug & Ketahanan Penyimpanan**: Membungkus akses `localStorage` dengan `try/catch`, menambahkan status bar notifikasi non-blokir, serta memperbaiki tata letak responsif di layar kecil dan mode cetak (`@media print`).
