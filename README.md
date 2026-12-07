# KarierKu — CV & Surat Lamaran

Aplikasi web berbasis HTML/CSS/JavaScript murni untuk menyusun **CV** dan **Surat Lamaran Kerja** dengan pratinjau langsung, dukungan foto profil (atau tanpa foto), template ramah ATS, dan ekspor ke Word (`.doc`) maupun PDF.

## Menjalankan Aplikasi
1. Ekstrak file ZIP ke folder pilihan Anda.
2. Buka `index.html` langsung menggunakan browser modern (Google Chrome, Microsoft Edge, Mozilla Firefox, atau Safari).
3. Isi data pada tab **Pembuat CV** atau **Surat Lamaran**, pilih template & warna aksen, lalu lihat hasilnya di **Pratinjau dokumen**.
4. Unduh dokumen melalui tombol **Ekspor Word (.doc)** untuk mengeditnya di Microsoft Word / Google Docs / LibreOffice Writer, atau klik **Cetak / Simpan PDF** untuk mencetak atau menyimpan sebagai PDF.

## Fitur Utama
- **Pembuat CV & Surat Lamaran**: Data diri dari CV otomatis tersinkronisasi ke surat lamaran.
- **Foto Profil & Opsi Tanpa Foto**: Unggah foto (otomatis dikompresi ringan di sisi klien) atau aktifkan opsi tanpa foto.
- **6 Pilihan Desain Termasuk ATS Ramah Sistem**: *Modern*, *Klasik*, *Minimalis*, *Profesional*, *Eksekutif*, dan *ATS Ramah Sistem* (tata letak satu kolom bersih tanpa foto/dekorasi rumit).
- **Ekspor Word (`.doc`) & Cetak/PDF**: Ekspor dokumen yang dapat diedit ke format `.doc` serta tata letak cetak (`@media print`) yang rapi.
- **Penyimpanan Lokal (`localStorage`) & Responsif**: Nyaman digunakan di HP maupun desktop tanpa memerlukan server atau koneksi internet.

## Mengunggah ke GitHub
1. Buat repositori baru di GitHub.
2. Unggah isi folder proyek (`index.html`, `README.md`, `CHANGELOG.md`) ke cabang utama (`main`).
3. Opsional: aktifkan **GitHub Pages** pada pengaturan repositori (`Settings -> Pages -> Deploy from a branch -> main`) agar aplikasi dapat diakses langsung lewat tautan web.

## Catatan
Data tersimpan di `localStorage` pada browser dan perangkat yang digunakan. Jika ukuran foto terlalu besar dan melebihi kuota penyimpanan lokal browser, aplikasi akan menampilkan pemberitahuan agar pengguna dapat menghapus foto atau mengunduh dokumen secara langsung.
