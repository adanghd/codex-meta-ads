# Analisis Meta Ads dengan Codex

Hubungkan Codex ke **server MCP resmi Meta** untuk membaca performa iklan Facebook dan Instagram. Panduan ini memakai pengguna sistem dengan akses pelaporan, dilengkapi 13 cuplikan layar berbahasa Indonesia.

[Mulai dari Meta](#1-siapkan-aplikasi-meta) · [Hubungkan Codex](#4-hubungkan-codex) · [Tes koneksi](#5-uji-dengan-laporan-pertama) · [Kumpulan prompt](PROMPT.md) · [Atasi kendala](#jika-ada-kendala)

> **Sudah punya koneksi `meta_ads`?** Langsung ke langkah 5. Jangan membuat token baru jika akses laporan masih berfungsi.

## Contoh hasil

Angka berikut adalah simulasi. Kolom status dan tayangan menjawab dua pertanyaan berbeda.

| Iklan | Status | Tayangan | Belanja | Pembelian | ROAS |
| --- | --- | ---: | ---: | ---: | ---: |
| Video demo | Aktif | 12.000 | Rp300.000 | 8 | 2,40× |
| Foto produk | Aktif | 0 | Rp0 | 0 | — |

**Bacaan singkat** — Video demo menghasilkan nilai pembelian teratribusi Rp720.000. Foto produk berstatus aktif, tetapi tidak mencatat tayangan. Periksa jadwal dan status penayangan sebelum menilai materi iklannya. ROAS tidak menunjukkan laba bersih.

## 1. Siapkan aplikasi Meta

Siapkan akses pengelola ke portofolio bisnis, akun iklan yang ingin dianalisis, serta [Codex CLI](https://developers.openai.com/codex/cli/) yang sudah bisa dijalankan. Untuk langkah terminal di bawah, gunakan PowerShell di Windows.

Di [Meta for Developers](https://developers.facebook.com/apps/), buka aplikasi yang sesuai atau buat aplikasi baru. Pada **Contoh penggunaan → Iklan dan monetisasi**, cari **Buat & kelola iklan dengan Server MCP Iklan**. Hubungkan aplikasi ke portofolio bisnis yang tepat.

![Opsi Server MCP Iklan pada daftar kasus penggunaan Meta](gambar/01-server.png)

Di Pengelola Iklan, buka **Semua fitur → Pengaturan bisnis** atau [masuk langsung ke pengaturan](https://business.facebook.com/settings/).

![Pintasan Pengaturan bisnis pada ikon roda gigi](gambar/02-pengaturan.png)

Pilih portofolio yang memiliki akses ke akun iklan. Di **Akun → Aplikasi**, cocokkan ID aplikasi dengan dasbor pengembang.

![Pilih bisnis berdasarkan nama portofolio](gambar/03-bisnis.png)

## 2. Tetapkan pengguna dan aset

Masuk ke **Pengguna → Pengguna sistem**. Gunakan pengguna khusus laporan jika sudah tersedia.

![Menu Pengguna sistem](gambar/04-pengguna.png)

Jika perlu pengguna baru, klik **Tambahkan**.

![Tombol Tambahkan di samping pencarian](gambar/05-tambah.png)

Beri nama yang mudah dikenali dan pilih **Employee**. Menurut [panduan autentikasi Meta](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started), token pengguna sistem Admin tidak didukung oleh server ini.

![Peran pengguna sistem Employee](gambar/06-employee.png)

Di panel detail pengguna, klik **… → Tetapkan aset**.

![Lokasi menu Tetapkan aset di sebelah Buat token](gambar/07-tetapkan.png)

### Aplikasi

Pilih **Aplikasi**, lalu centang aplikasi yang disiapkan di langkah 1. Nama `ads mcp` di gambar hanya contoh.

![Kategori Aplikasi dan aplikasi terpilih](gambar/08-aplikasi.png)

Berikan peran aplikasi yang disetujui admin. Mencentang nama aplikasi saja belum menetapkan izin. **Kembangkan aplikasi** memberi hak mengubah pengaturan aplikasi. Tinjau kebutuhan itu dengan admin dan hindari akses penuh jika tidak diperlukan.

![Peringatan saat aplikasi dipilih tetapi peran belum ditetapkan](gambar/09-peran-app.png)

### Akun iklan

Pilih **Akun iklan → akun tujuan → Lihat kinerja**. Simpan dengan **Tetapkan aset**, kemudian muat ulang halaman. Pastikan aplikasi dan akun iklan muncul di panel pengguna yang sama. Periksa label berikut pada akun iklan.

![Akses parsial untuk melihat kinerja](gambar/10-kinerja.png)

## 3. Buat token pelaporan

Klik **Buat token** dan pilih aplikasi yang baru diperiksa.

![Pemilihan aplikasi saat pembuatan token](gambar/11-pilih.png)

Pilih masa berlaku sesuai kebijakan bisnis. **Jangan pernah** berarti tidak ada jadwal kedaluwarsa. Akses tetap dapat dicabut. Jika menggunakan token berumur panjang, tetapkan penanggung jawab untuk rotasi dan pencabutan.

![Pilihan 60 hari dan Jangan pernah pada dialog masa berlaku](gambar/12-durasi.png)

Di **Tetapkan izin**, pilih dua izin berikut.

| Izin | Fungsi |
| --- | --- |
| `ads_mcp_management` | Mengakses server MCP iklan Meta |
| `ads_read` | Membaca data iklan dan laporan |

Untuk pelaporan, lewati `ads_management`. Hentikan rekaman layar sebelum klik **Buat token**. Selesaikan verifikasi di Meta, lalu salin token ke pengelola rahasia.

> [!CAUTION]
> Jangan tempel token ke chat, README, isu GitHub, atau perintah terminal. Jangan bagikan layar kode verifikasi dan hasil token. Jika token bocor, cabut melalui Meta dan ganti.

## 4. Hubungkan Codex

Untuk instalasi baru, daftarkan server satu kali. Jika nama ini sudah ada, periksa konfigurasinya dahulu dan pertahankan mekanisme kredensial yang sudah berfungsi.

```powershell
codex mcp add meta_ads --url https://mcp.facebook.com/ads --bearer-token-env-var META_ADS_TOKEN
codex mcp get meta_ads
```

**Codex CLI di Windows** — buka PowerShell di folder proyek yang sudah kamu tinjau. Tempel blok berikut. Masukkan token hanya saat muncul prompt tersembunyi. Proses Codex dan proses turunannya dapat membaca variabel itu selama sesi berjalan.

```powershell
$secret = Read-Host 'Token Meta Ads' -AsSecureString
try {
    $env:META_ADS_TOKEN = [Net.NetworkCredential]::new('', $secret).Password
    codex
} finally {
    Remove-Item Env:META_ADS_TOKEN -ErrorAction SilentlyContinue
    $secret.Dispose()
}
```

**Codex Desktop** — aplikasi yang sudah berjalan tidak mewarisi variabel dari terminal baru. Gunakan konfigurasi MCP dengan sumber kredensial yang tersedia bagi proses Desktop. Jika Desktop sudah memiliki koneksi aktif, cukup uji melalui chat. Lihat [konfigurasi MCP Codex](https://developers.openai.com/codex/mcp/).

## 5. Uji dengan laporan pertama

Salin prompt ini ke Codex. File [AGENTS.md](AGENTS.md) menyediakan aturan analisis saat Codex bekerja di dalam repo ini.

```text
Gunakan meta_ads dalam mode baca saja. Tampilkan nama akun yang dapat diakses.
Jika ada lebih dari satu, tunggu saya memilih akun.
Untuk tujuh hari penuh terakhir sesuai zona waktu akun, tampilkan belanja,
tayangan, klik tautan, pembelian, nilai pembelian dan ROAS per kampanye.
Pisahkan status aktif dari bukti penayangan. Jika kosong, cari hari terakhir
dengan tayangan dalam 90 hari sebelumnya dan sebutkan tanggalnya.
Jangan mengubah iklan, anggaran, atau pengaturan akun.
```

Koneksi teruji jika akun yang diharapkan bisa dibaca dan permintaan laporan berhasil. Hasil kosong berbeda dari kegagalan autentikasi. Lanjutkan dengan [enam prompt analisis](PROMPT.md).

## Jika ada kendala

### Tidak ada izin yang tersedia

![Pesan Meta saat belum ada izin yang dapat dipilih](gambar/13-izin.png)

1. Cocokkan ID aplikasi di dasbor pengembang dan di **Akun → Aplikasi**.
2. Pastikan pengguna **Employee** memiliki peran di aplikasi yang sama dan akses **Lihat kinerja** di akun tujuan.
3. Muat ulang halaman Pengguna sistem lalu buka kembali **Buat token**. Pada uji ini, daftar izin muncul setelah pemuatan ulang.
4. Jika izin tetap kosong, minta admin memeriksa kasus penggunaan Server MCP Iklan. Hindari membuat pengguna berulang kali.

| Gejala | Pemeriksaan berikutnya |
| --- | --- |
| Login OAuth berhenti sebelum persetujuan | Gunakan jalur token resmi di atas bila bisnis mengizinkan. Pertahankan pemeriksaan keamanan OAuth. |
| Server terdaftar, tetapi akses ditolak | Cek apakah proses Codex menerima token, lalu periksa masa berlaku dan kedua izin. |
| Akun tidak muncul | Periksa penetapan akun iklan ke pengguna sistem dan portofolio yang dipilih. |
| Aktif tanpa tayangan | Tinjau periode, zona waktu, jadwal, serta status kampanye dan set iklan. |
| ROAS kosong | Periksa apakah nilai pembelian dilaporkan dan belanja lebih besar dari nol. |

---

Panduan komunitas berbahasa Indonesia. Sumber utama tersedia di [Meta Ads MCP](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started) dan [OpenAI Codex](https://developers.openai.com/codex/mcp/).
