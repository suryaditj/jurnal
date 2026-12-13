# TradeVault — Jurnal Trading M-Banking (Dark Mode)

Web app jurnal trading bergaya m-banking yang bisa langsung dijalankan lewat **GitHub Pages** dan menyimpan catatan transaksi ke **repo private GitHub**.

## Fitur Utama
- Tampilan ala m-banking Dark Mode (saldo ekuitas + tombol sembunyikan nominal).
- Catatan lengkap per entry: Pair, Buy/Sell, Lot, Status (**TP / SL / BEP**), **jumlah pips** (hitung otomatis atau manual), nominal P&L, dan catatan setup.
- Ringkasan harian & kalender mutasi: jumlah entry per hari beserta rincian **TP / SL / BEP** dan total pips.
- Grafik pertumbuhan ekuitas & performa per pair.
- Sinkronisasi langsung ke file JSON di repo private GitHub.

## Cara Pasang di GitHub (Dari HP)
1. **Buat 2 Repo di GitHub:**
   - Repo 1 (Public): misalnya `jurnal-trading-app` -> Upload isi folder ini (`index.html`, `manifest.json`, `README.md`), lalu aktifkan **Settings > Pages > Branch: main** supaya jadi link web app.
   - Repo 2 (Private): misalnya `jurnal-trading-data` -> Centang *Add a README file* agar branch `main` langsung aktif.
2. **Buat Personal Access Token (PAT):**
   - Buka GitHub **Settings > Developer settings > Personal access tokens > Fine-grained tokens**.
   - Pilih akses **Only select repositories** -> pilih repo `jurnal-trading-data` (Private).
   - Di bagian **Repository permissions**, ubah **Contents** menjadi **Read and write**.
   - Generate token dan salin kodenya.
3. **Hubungkan di Aplikasi:**
   - Buka link GitHub Pages kamu di Chrome HP, pilih **Add to Home Screen** agar jadi aplikasi.
   - Masuk ke tab **Pengaturan**, isi Username, Nama Repo Private (`jurnal-trading-data`), dan Token PAT, lalu tekan **Simpan & Push**.
