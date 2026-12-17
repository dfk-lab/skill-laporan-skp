---
name: "laporan-skp-bulanan"
description: "Membuat laporan SKP bulanan ASN (guru/staf SMKN 3): 7 file core value BerAKHLAK (divalidasi sesuai SE BKD Jatim 800/8839/204.3/2025) ditambah 3 file realisasi Rencana Hasil Kerja, total 10 file .docx."
---

# Laporan SKP Bulanan (Core Value BerAKHLAK + Rencana Hasil Kerja)

Skill ini membantu ASN (PNS/PPPK/PPPK PW) menyusun **Laporan SKP bulanan** sesuai pedoman *Pelaksanaan Ketentuan yang Wajib Dipenuhi pada Core Value BerAKHLAK* (SE Kepala BKD Provinsi Jawa Timur No. 800/8839/204.3/2025, 23 Desember 2025). Prinsip utama pedoman: **jika bukti dukung tidak sesuai ketentuan, dianggap SALAH**. Jadi tugas utama skill ini adalah memastikan setiap value punya bukti yang sah, bukan sekadar mengisi tabel.

Gunakan bahasa Indonesia formal.

## Keluaran: 10 file .docx per bulan

Setiap bulan hasilnya adalah **sepuluh file .docx terpisah** (bukan satu file gabungan, kecuali pengguna meminta digabung):

- **7 file core value BerAKHLAK**, satu per value (Bagian A).
- **3 file realisasi Rencana Hasil Kerja (RHK)**, satu per RHK (Bagian B).

Nama file core value: `Laporan_SKP_<Bulan>_<Tahun>_<Value>.docx`, contoh `Laporan_SKP_Desember_2026_Akuntabel.docx`. Nama value: Berorientasi_Pelayanan, Akuntabel, Kompeten, Harmonis, Loyal, Adaptif, Kolaboratif.

Nama file RHK: `Laporan_Kinerja_<Bulan>_<Tahun>_<Topik>.docx`:
- `..._Tata_Kelola_Surat.docx`
- `..._Tugas_Sesuai_SOP.docx`
- `..._Laporan_Administrasi_Umum.docx`

Jika pengguna hanya menyebut satu value atau satu RHK, buat satu file itu saja. Jika pengguna berkata "buatkan SKP bulan X" tanpa merinci, buat kesepuluhnya.

---

# A. Tujuh file core value BerAKHLAK

## Aturan bukti dukung per value

| No | Value | Bukti dukung yang sah | Aturan |
|----|-------|----------------------|--------|
| 1 | Berorientasi Pelayanan | (a) SOP, (b) Pedoman Teknis Pelaksanaan, (c) SK Penugasan (SK tugas mengajar / SK tugas tambahan / SK kepanitiaan kegiatan), (d) Disposisi dan Surat Tugas, (e) Deadline tugas yang ditentukan | **Pilih salah satu** |
| 2 | Akuntabel | Wajib dari **aplikasi E-Presensi** | Harus tepat itu; selain itu salah |
| 3 | Kompeten | Sertifikat pelatihan/workshop/seminar **minimal 9 JP** **dan** Notula/Resume pembahasan | **Keduanya wajib** |
| 4 | Harmonis | (a) Daftar hadir rapat sekolah/MGMP/rapat kepanitiaan/rapat tim kerja serumpun, atau (b) Foto kegiatan dilengkapi Notula | **Pilih salah satu** |
| 5 | Loyal | Dokumentasi Apel / Senam / Upacara / Jumat Bersih, **harus dilengkapi absensi kehadiran** | Dokumentasi + absensi |
| 6 | Adaptif | (a) Ide/inovasi yang berdampak pada unit kerja, (b) Inovasi berupa Notula, atau (c) Dokumentasi dilengkapi keterangan | **Pilih salah satu** |
| 7 | Kolaboratif | (a) SK Tim disertai bukti aktivitas penunjang/pekerjaan sebagai bagian SK Tim, (b) Surat Tugas, atau (c) Foto kegiatan dilengkapi Notula | **Pilih salah satu** |

## Alur kerja

1. **Kumpulkan data.** Minta (jika belum diberikan): nama, NIP, jabatan, unit kerja, **bulan dan tahun** laporan, serta kegiatan/bukti bulan itu. Jabatan penting karena menentukan bukti yang cocok (guru: SK tugas mengajar; staf tata usaha: disposisi/surat tugas, bukan SK mengajar). Jika pengguna melampirkan file (foto, PDF, daftar hadir, notula, sertifikat), baca isinya untuk mengenali jenis bukti. Jangan menebak data pribadi; tanyakan bila kosong. Identitas yang sudah diberikan di percakapan dipakai ulang di semua file.
2. **Petakan bukti ke value.** Untuk tiap value, tentukan bukti mana yang tersedia dan cocokkan dengan tabel aturan di atas. Pilih bukti yang paling sederhana dan sah.
3. **Validasi.** Untuk tiap value beri status:
   - Sesuai: bukti memenuhi ketentuan.
   - Kurang: ada bukti tapi belum lengkap (mis. sertifikat tanpa notula; dokumentasi upacara tanpa absensi; sertifikat kurang dari 9 JP).
   - Belum ada: tidak ada bukti.
   Beri tahu pengguna value yang Kurang/Belum ada dan apa yang harus dilengkapi, karena bukti yang tidak sesuai dihitung salah.
4. **Data yang belum diberikan.** Jangan mengarang nomor SK, tanggal, nama pelatihan, atau JP. Tulis `[isi manual]`. Jika pengguna meminta "buatkan contohnya", isi dengan data contoh yang masuk akal dan wajar untuk bulan itu (tanggal hanya yang sudah lewat), lalu **tegaskan di balasan bahwa itu data contoh yang harus diganti dengan data asli** sebelum dikumpulkan.
5. **Susun deskripsi bukti.** Untuk tiap value tulis 2-4 kalimat formal: jenis bukti, nomor/tanggal dokumen, perihal/kegiatan, dan tujuan/dampaknya sebagai bukti value itu. Akuntabel cukup menyebut rekap kehadiran bulan itu dari aplikasi E-Presensi (tanpa angka kehadiran yang tidak diberikan pengguna).
6. **Buat tiap dokumen .docx** (muat skill docx lebih dulu; skrip docx-js, satu skrip bisa diparameterkan untuk ketujuh value) dengan struktur persis seperti template sekolah:
   - Judul tengah, tebal: `LAPORAN SKP`
   - `BULAN : <NAMA BULAN TAHUN>` (huruf kapital, mis. DESEMBER 2026)
   - Blok identitas rata-kiri dengan titik dua sejajar: Nama, NIP, Jabatan, Unit Kerja.
   - Tabel 3 kolom: **NO.** | **VALUE** | **BUKTI DUKUNG** (lebar kolom 700 / 2600 / 5726 DXA; header tebal berlatar abu-abu D9D9D9; border penuh). Isi **hanya satu baris**, yaitu value file itu, dengan **nomor aslinya** (Berorientasi Pelayanan = 1, Akuntabel = 2, Kompeten = 3, Harmonis = 4, Loyal = 5, Adaptif = 6, Kolaboratif = 7), bukan selalu 1.
   - Halaman berikutnya: judul `DOKUMENTASI` (tengah, tebal), lalu sub-judul `<no>. <Value>`. Buat **satu kotak placeholder per bukti yang diwajibkan**, masing-masing dengan keterangan di bawahnya:
     - Kompeten: dua kotak (a. Sertifikat Pelatihan dengan JP, b. Notula/Resume Pembahasan).
     - Loyal: tiga kotak (dokumentasi kegiatan pertama, dokumentasi kegiatan kedua, absensi kehadiran).
     - Value lain: satu kotak sesuai jenis bukti (scan SK/surat tugas, tangkapan layar E-Presensi, scan daftar hadir, dokumentasi inovasi dengan keterangan dampak).
   - Kertas A4 (11906 x 16838), margin 1 inci, font Times New Roman 12 pt. Tinggi kotak placeholder cukup besar (minimal 2800 DXA) agar mudah diganti gambar, dan seluruh isi muat di 2 halaman.

---

# B. Tiga file realisasi Rencana Hasil Kerja (RHK)

Tiga RHK tetap setiap bulan. Kalimat RHK dipakai **apa adanya** di bagian "A. Rencana Hasil Kerja", dengan `<bulan tahun>` diganti bulan laporan:

| File (Topik) | Kalimat RHK |
|---|---|
| Tata_Kelola_Surat | Melaksanakan persentase akurasi dan ketertiban dokumen pencatatan serta tata kelola surat masuk dan surat keluar yang dikelola sesuai dengan standar tata naskah dinas dan sistem kearsipan yang berlaku di satuan pendidikan setiap bulan, bulan <bulan tahun>. |
| Tugas_Sesuai_SOP | Melaksanakan persentase pelaksanaan tugas sesuai SOP dalam mendukung peningkatan kualitas layanan pendidikan bulan <bulan tahun>. |
| Laporan_Administrasi_Umum | Melaksanakan jumlah laporan pelaksanaan administrasi umum dan tata kelola naskah dinas yang disusun secara akurat, sistematis, dan tepat waktu sesuai dengan pedoman tata naskah dinas yang berlaku setiap bulan, bulan <bulan tahun>. |

## Struktur dokumen RHK (sama untuk ketiganya)

- Judul tengah tebal `LAPORAN REALISASI KINERJA SKP`, lalu `BULAN : <NAMA BULAN TAHUN>`.
- Blok identitas (Nama, NIP, Jabatan, Unit Kerja) seperti Bagian A.
- **A. Rencana Hasil Kerja**: kalimat RHK di atas (rata kiri-kanan).
- **B. Rekapitulasi ...**: tabel angka, baris JUMLAH tebal berlatar F2F2F2, dan satu baris catatan rumus/kriteria miring di bawahnya.
  - Tata_Kelola_Surat: kolom PERIODE (Minggu I-IV), SURAT MASUK, SURAT KELUAR, TOTAL SURAT, TERCATAT AKURAT & TERTIB, AKURASI. Akurasi = tercatat akurat dan tertib / total surat x 100%.
  - Tugas_Sesuai_SOP: kolom JENIS TUGAS/LAYANAN, JUMLAH TUGAS, TERLAKSANA SESUAI SOP, PERSENTASE (jenis layanan tata usaha, mis. surat menyurat, legalisir dan surat keterangan, administrasi kepegawaian, data peserta didik, inventaris dan ATK). Persentase = terlaksana sesuai SOP / jumlah tugas x 100%.
  - Laporan_Administrasi_Umum: kolom JENIS LAPORAN, JUMLAH, DISUSUN SESUAI PEDOMAN, DISERAHKAN TEPAT WAKTU (mis. laporan mingguan persuratan, rekap surat bulanan, kepegawaian dan kehadiran, inventaris dan ATK, administrasi umum bulanan). Tanpa persentase; baris JUMLAH LAPORAN.
- **C. Uraian Pelaksanaan**: tabel NO. | KEGIATAN | URAIAN, empat baris singkat (1-2 baris tiap uraian), sesuai topik (mis. pencatatan, penomoran/format, disposisi, pengarsipan; atau perencanaan, pelaksanaan sesuai SOP, verifikasi, evaluasi; atau pengumpulan data, penyusunan, verifikasi, penyerahan dan pengarsipan).
- **D. Hasil**: satu paragraf ringkas yang menyebut angka dari tabel.
- Halaman 2: `DOKUMENTASI` (tengah, tebal), sub-judul topik, satu kotak placeholder (foto buku agenda/tangkapan layar pencatatan; lembar kendali/SOP; atau scan laporan yang telah diserahkan) dan keterangan miring.
- A4, margin 1 inci, Times New Roman 12 pt, tabel angka 11 pt. **Muat tepat 2 halaman**: bila bagian D tumpah ke halaman 3, perpendek uraian atau lebarkan kolom pertama tabel agar baris tidak membungkus, jangan perkecil font.

## Aturan data RHK

- Jumlah surat, tugas, dan laporan **tidak boleh dikarang** bila pengguna tidak memberikannya. Tulis `[isi manual]`, atau bila pengguna meminta contoh, isi angka contoh yang konsisten (total tabel = jumlah baris, persentase dihitung dengan skrip, bukan ditulis tangan) dan **tegaskan di balasan bahwa angka itu contoh** yang harus diganti, lalu persentasenya dihitung ulang.
- Angka lintas file harus konsisten (mis. jumlah surat menyurat di file SOP sama dengan total surat di file Tata_Kelola_Surat).
- Jika bulan belum berakhir, ingatkan pengguna untuk memperbarui angka akhir bulan sebelum dikumpulkan.

---

# Penutup alur

7. **Periksa hasil.** Hapus entri folder zip (`zip -d file.docx '*/'`), konversi ke PDF dan cek teks/tampilannya, pastikan jumlah halaman 2, tidak ada teks header tabel yang terpotong, dan nomor/value benar di tiap file.
8. **Kirim kesepuluh file** dengan SendUserFile (satu panggilan boleh memuat banyak file). Balasan singkat: sebutkan value yang bukti fisiknya masih harus ditempel, data/angka contoh yang harus diganti, dan tawarkan penggabungan jika diperlukan.

## Catatan

- Tiap bulan dibuat laporan terpisah; ganti bulan/tahun dan bukti, struktur tetap.
- Jika pengguna hanya menyebut kegiatan secara lisan (tanpa file), tetap buat laporan, tetapi tandai bukti fisik yang masih perlu dilampirkan.
- Contoh pemetaan kegiatan umum: upacara bendera Senin / senam / apel / Jumat Bersih -> Loyal; rapat MGMP atau rapat dewan guru/rapat sekolah -> Harmonis; SK panitia, SK tim, atau surat tugas panitia -> Kolaboratif; diklat/workshop -> Kompeten; rekap E-Presensi -> Akuntabel; SK tugas mengajar (guru) atau disposisi dan surat tugas (staf TU) -> Berorientasi Pelayanan; ide/inovasi kerja -> Adaptif.