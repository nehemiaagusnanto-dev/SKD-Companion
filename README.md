# SKD Companion — Try Out & Latihan SKD CPNS 2027

Aplikasi web *mobile-first* pendamping belajar **SKD CPNS (TWK, TIU, TKP)** berbasis satu file HTML statis mandiri (*tanpa server/database*).

> **Disclaimer:** Seluruh **520 soal** di dalam aplikasi ini adalah **SOAL CONTOH** orisinal yang mengikuti pola standar CAT (bukan soal resmi BKN/Panitia Seleksi). Ketentuan jumlah soal, durasi, dan nilai ambang batas (*passing grade*) mengacu pada rujukan KepmenPANRB No. 674 Tahun 2026 dan dapat berubah — selalu verifikasi pengumuman resmi pada periode seleksi terkait.

## Fitur Utama

- **Bank 520 Soal Contoh**: TWK (90 soal: Nasionalisme, Integritas, Bela Negara/AGHT, Pilar Negara & pasal kunci UUD 1945, Bahasa Indonesia), TIU (105 soal: Verbal, Analogi kata/kalimat, Silogisme, Penalaran Analitik, Numerik Pecahan/Desimal/Persen, Deret Angka & Huruf, Perbandingan Berbalik Nilai, Aritmetika Sosial, Kecepatan & Debit, Perbandingan Kuantitatif `P vs Q`, serta 8 soal Figural visual SVG), dan TKP (105 soal skala bobot 1–5).
- **Mode Try Out (CAT) & Pilihan 3 Paket**: Pilih **Paket 1** (incl. 8 Figural SVG), **Paket 2**, **Paket 3 (Baru)**, atau **Acak 520 Soal**. Setiap Try Out Penuh tetap mengikuti standar resmi **110 soal / 100 menit** (TWK 30, TIU 35, TKP 45), tersedia juga Mini Try Out Harian (15 soal / 12 menit) atau per sesi.
- **Mode Latihan Nyaman**: Pembahasan 2 tingkat (*Trik 10 Detik* & *Detail*), *Pelajari konsep ini · 3 menit*, pilihan alasan salah (*indikasi*), dan fitur *Laporkan soal*.
- **Dashboard Progres**: Grafik akurasi per kategori, riwayat skor (Chart.js), rata-rata waktu per soal, serta **Peta Topik** (minimal 5 soal per topik).
- **Buku Kesalahan & Kebiasaan**: 4 koleksi bookmark + catatan pribadi, riwayat soal salah (*Error Log*), target mingguan fleksibel, *streak* manusiawi dengan fitur jeda.
- **Pengaturan**: Mode gelap, ukuran font (Kecil/Normal/Besar), mode fokus, pengingat opsional, ekspor data JSON, dan hapus data lokal.

## Cara Deploy / Update di GitHub Pages

1. Buka repository GitHub kamu (contoh: `skd-companion`).
2. Ekstrak file ZIP ini, lalu upload **`index.html`**, **`.nojekyll`**, dan **`README.md`** (bisa lewat tombol **Add file → Upload files**; file lama dengan nama sama akan otomatis terganti saat kamu klik **Commit changes**).
3. Pastikan **Settings → Pages → Source** tetap **Deploy from a branch** (`main` / `/ (root)`).
4. Tunggu 1–2 menit, lalu muat ulang halaman GitHub Pages kamu.


## Pembaruan Bank 520 Soal (Paket 4 — Format 2026)
- **TWK 150** (+30 soal baru: Pilar Negara & Konstitusi, Integritas & Netralitas ASN, Nasionalisme, Bela Negara, Bahasa Indonesia).
- **TIU 175** (+35 soal baru termasuk format baru **Deret Tabel**, **Kecukupan Data**, **Berhitung Cepat Pasangan Operasi Setara**, Diskon Berantai, Proyek 3 Variabel, Pipa Isi–Kuras, dan Analisis Data Tabel).
- **TKP 195** (+45 soal skenario modern: Pelayanan Publik, Jejaring Kerja, TIK & Keamanan Data, Profesionalisme, Sosial Budaya, Anti Radikalisme).
- Seluruh soal berlabel **SOAL CONTOH** (diadaptasi secara orisinal, bukan salinan langsung) dan mengacu pada **KepmenPANRB No. 674 Tahun 2026** (TWK 65, TIU 80, TKP 166; Sekolah Kedinasan memakai KepmenPANRB No. 406 Tahun 2026 dengan TKP 156).


## Pembaruan Bank 520 Soal (Paket 5 — HOTS & Kisi-Kisi Baru 2026)
- **TWK 150** (+30 soal HOTS: Empat Konsensus Kebangsaan, polarisasi pemilu, KKN, paradigma pembangunan, kausal-organis Pembukaan UUD 1945, Reformasi 1998, otonomi daerah konkuren, nasionalisme sempit, tokoh pergerakan & Bahasa Indonesia evaluatif).
- **TIU 175** (+35 soal HOTS termasuk **Penalaran Induktif** — format resmi baru pengganti Analogi Kata di KepmenPANRB 674/2026 — plus analitis prasyarat/piket/divisi, silogisme rantai, deret multi-pola, median tabel frekuensi, kombinatorika pintu, dan aritmetika bertingkat).
- **TKP 195** (+45 soal HOTS dilema etis pelayanan publik, integritas, kepemimpinan tim, AI governance & keamanan cloud, sosial budaya, serta anti radikalisme).
- Seluruh soal berlabel **SOAL CONTOH** (diadaptasi secara orisinal, bukan salinan verbatim).


## Setup Sinkron Cloud (Supabase — Gratis, Tanpa Coding)
1. Buat akun gratis di https://supabase.com lalu klik **New Project**.
2. Buka menu **SQL Editor** → **New query**, tempel kode berikut lalu klik **Run**:
```sql
create table if not exists skd_progress (
  user_id uuid primary key references auth.users(id) on delete cascade,
  data jsonb not null,
  updated_at timestamptz default now()
);
alter table skd_progress enable row level security;
create policy "Users manage own progress"
  on skd_progress for all
  using (auth.uid() = user_id)
  with check (auth.uid() = user_id);
```
3. Buka **Project Settings** → **API** (atau **API Keys**), salin **Project URL** dan **Anon / Publishable Key**.
4. Di aplikasi SKD Companion, klik ikon **Lokal** (pojok kanan atas) atau **Pengaturan**, tempel keduanya di **1. Atur Koneksi Supabase**, klik **Simpan Koneksi**, lalu **Daftar Baru / Masuk** dengan email & kata sandi.
