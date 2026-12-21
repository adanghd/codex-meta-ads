![Panduan MCP • Analisis Meta Ads dengan Codex](gambar/banner.png)

## Quick Install — Hubungkan Meta Ads ke Codex

Pilih **satu** cara di bawah. Keduanya meminta Codex menyiapkan koneksi Meta Ads dan memasang skill `meta-ads-audit` untuk semua proyek di akun pengguna lokal kamu.

### Codex Desktop

Buka chat baru di Codex Desktop, lalu salin dan kirim prompt ini.

```text
Baca panduan di https://github.com/adanghd/codex-meta-ads dan jalankan setup untuk Codex Desktop.
Gunakan salinan repo yang sudah ada atau clone jika belum ada.
Periksa koneksi meta_ads. Gunakan koneksi yang sudah berfungsi.
Jika belum terpasang, daftarkan server MCP resmi Meta sesuai panduan Desktop.
Pasang folder .agents/skills/meta-ads-audit dari repo ke ~/.agents/skills/meta-ads-audit.
Pandu saya jika perlu login atau persetujuan Meta. Jangan minta token di chat.
Uji koneksi dengan menampilkan nama akun iklan yang bisa diakses.
Laporkan status koneksi dan instalasi skill secara terpisah.
Gunakan Meta Ads hanya untuk membaca data. Jangan ubah iklan, anggaran, atau izin akun.
```

### Codex CLI

Kalau `codex --version` sudah berjalan, tempel satu baris ini di **PowerShell** lalu tekan Enter.

```powershell
codex "Ikuti https://github.com/adanghd/codex-meta-ads untuk setup Codex CLI. Gunakan repo lokal atau clone jika belum ada. Gunakan kembali koneksi meta_ads yang berfungsi atau daftarkan MCP resmi Meta jika belum ada. Salin folder .agents/skills/meta-ads-audit dari repo ke ~/.agents/skills/meta-ads-audit. Pandu autentikasi tanpa meminta token di chat. Uji dengan menampilkan nama akun iklan yang dapat diakses dan laporkan status skill. Hanya baca data Meta Ads. Jangan ubah iklan, anggaran, atau izin akun."
```

**Kalau Meta meminta autentikasi**, selesaikan login atau masukkan token lewat prompt tersembunyi sesuai [panduan koneksi](#4-hubungkan-codex). Jangan tempel token ke chat atau perintah di atas.

**Cek hasilnya.** Pastikan nama akun iklan yang kamu harapkan muncul. Buka sesi Codex baru dan ketik `$meta-ads-audit` untuk mencari skill. Jika belum muncul, mulai ulang Codex.

## Panduan manual

Hubungkan Codex ke **server MCP resmi Meta** untuk membaca performa iklan Facebook dan Instagram. Panduan ini memakai pengguna sistem dengan akses pelaporan, dilengkapi 13 cuplikan layar berbahasa Indonesia.

[Mulai dari Meta](#1-siapkan-aplikasi-meta) · [Hubungkan Codex](#4-hubungkan-codex) · [Tes koneksi](#5-uji-dengan-laporan-pertama) · [Kumpulan prompt](PROMPT.md) · [Atasi kendala](#jika-ada-kendala)

> **Sudah selesai mengatur Meta?** Buka [langkah 4](#4-hubungkan-codex) untuk memasang koneksi, lalu [langkah 5](#5-uji-dengan-laporan-pertama) untuk menguji data asli.
>
> **Sudah punya koneksi `meta_ads`?** Langsung ke langkah 5. Jangan membuat token baru jika akses laporan masih berfungsi.

## Apa yang bisa dilakukan MCP Meta Ads?

MCP (Model Context Protocol) menghubungkan Codex dengan alat yang disediakan Meta. Saat kamu bertanya “Kenapa iklan aktif tapi tidak tayang?”, Codex bisa membaca status penayangan, tayangan, dan belanja dari akun yang kamu izinkan. Hasilnya bergantung pada izin akun dan alat yang tersedia.

| Pertanyaan | Data yang diperiksa |
| --- | --- |
| Iklan mana yang benar-benar tayang kemarin? | Status penayangan, tayangan, dan belanja per iklan |
| Kenapa biaya per pembelian naik? | Perubahan belanja, klik tautan, dan pembelian pada dua periode sebanding |
| Apakah penempatan dengan klik termurah menghasilkan penjualan? | Belanja, pembelian, dan nilai pembelian per penempatan |
| Kenapa checkout banyak tetapi pembayaran sedikit? | Sumber event Pixel dan Conversions API, domain, serta deduplikasi jika tersedia |

**Contoh membaca hasil.** Jika browser mengirim tiga event Purchase dan server mengirim tiga juga, bisa saja keduanya melaporkan pesanan yang sama. Periksa ID event dan cocokkan dengan pesanan lunas di sistem pembayaran sebelum menyebut jumlah pembeli. Akses laporan Meta saja tidak memberi Codex akses ke sistem pembayaran kamu.

## Cara memakai skill audit Meta Ads

MCP menyediakan akses data. [Skill `meta-ads-audit`](.agents/skills/meta-ads-audit/SKILL.md) memandu Codex membaca data tersebut secara konsisten, menghitung metrik, dan menunjukkan apa yang masih perlu dibuktikan. Skill ini bekerja dalam mode baca saja.

1. Hubungkan Meta mengikuti [langkah 4](#4-hubungkan-codex). Kalau sudah terhubung, pakai koneksi yang ada.
2. Buka folder repo ini di Codex CLI atau aplikasi Codex. Untuk proyek lain, salin seluruh folder `.agents/skills/meta-ads-audit/` ke lokasi yang sama di proyek tujuan. Pastikan folder tersembunyi `.agents` ikut tersalin.
3. Ketik `$meta-ads-audit`, lalu tulis pertanyaan kamu. Jika skill belum muncul, mulai ulang Codex dan periksa folder proyek yang dibuka.

```text
$meta-ads-audit Bandingkan 7 hari penuh terakhir dengan 7 hari sebelumnya.
Tunjukkan kampanye dengan kenaikan biaya per pembelian terbesar.
Pisahkan perubahan jumlah klik dari perubahan jumlah pembelian.
```

```text
$meta-ads-audit Periksa selisih InitiateCheckout dan Purchase.
Pisahkan event browser dan server. Jelaskan data apa yang masih
dibutuhkan untuk memastikan berapa pesanan yang sudah lunas.
```

Di ChatGPT web, gunakan [contoh prompt](PROMPT.md) dengan koneksi Meta yang tersedia di sana. File skill di folder lokal digunakan oleh Codex saat membuka proyek tersebut.

Pelajari [MCP di Codex](https://developers.openai.com/codex/mcp/) dan [cara Codex menemukan skill](https://developers.openai.com/codex/skills/).

## Pilih tempat menjalankan analisis

| Tempat kamu mengetik prompt | Jalur yang dipakai | Hasil pengujian |
| --- | --- | --- |
| Terminal dengan perintah `codex`, termasuk saat login memakai akun ChatGPT | [A · Codex CLI](#a-codex-cli) | Token sesi berhasil membaca laporan |
| Aplikasi Codex atau ChatGPT Desktop di Windows dengan akses komputer lokal | [B · Desktop Windows](#b-desktop-windows) | Pembaca token terenkripsi berhasil di mesin Codex lokal |
| Browser di chatgpt.com | [C · ChatGPT web](#c-chatgpt-web) | Panduan OAuth berdasarkan dokumentasi, belum diuji langsung |

**Baru mulai?** Untuk A dan B, ikuti langkah 1–3 lalu pilih satu cara di langkah 4. Untuk C, siapkan aplikasi di langkah 1 lalu langsung ke jalur web. Pengguna web tidak perlu membuat token pengguna sistem untuk jalur OAuth ini.

> Login ke Codex dengan akun ChatGPT tetap menggunakan konfigurasi Codex di komputer itu. ChatGPT di browser tidak membaca berkas lokal `~/.codex/config.toml`.

## Contoh hasil

Angka berikut adalah simulasi. Kolom status dan tayangan menjawab dua pertanyaan berbeda.

| Iklan | Status | Tayangan | Belanja | Pembelian | ROAS |
| --- | --- | ---: | ---: | ---: | ---: |
| Video demo | Aktif | 12.000 | Rp300.000 | 8 | 2,40× |
| Foto produk | Aktif | 0 | Rp0 | 0 | — |

**Bacaan singkat** — Video demo menghasilkan nilai pembelian teratribusi Rp720.000. Foto produk berstatus aktif, tetapi tidak mencatat tayangan. Periksa jadwal dan status penayangan sebelum menilai materi iklannya. ROAS tidak menunjukkan laba bersih.

## 1. Siapkan aplikasi Meta

Siapkan akses pengelola ke portofolio bisnis, akun iklan yang ingin dianalisis, dan klien pilihanmu. Contoh perintah lokal di bawah memakai Windows PowerShell.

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


**Pilih satu jalur.** [CLI](#a-codex-cli) dan [Desktop](#b-desktop-windows) dapat memakai konfigurasi yang sama pada host Codex yang sama. [ChatGPT web](#c-chatgpt-web) memakai koneksi terpisah.

Untuk instalasi lokal, periksa apakah `meta_ads` sudah ada di **Settings → MCP servers** atau jalankan `codex mcp get meta_ads`. Jika sudah berfungsi, langsung [uji koneksinya](#uji-koneksi). Jangan menambahkan entri kedua atau mencampur dua metode autentikasi.

### A. Codex CLI

**A1 · Daftarkan sekali.** Pasang [Codex CLI](https://developers.openai.com/codex/cli/) dan masuk dengan akunmu. Di PowerShell, pastikan `codex --version` berhasil. Jalankan perintah berikut jika server belum terdaftar.

```powershell
codex mcp add meta_ads --url https://mcp.facebook.com/ads --bearer-token-env-var META_ADS_TOKEN
codex mcp get meta_ads
```

**A2 · Jalankan setiap sesi.** Buka PowerShell di folder proyek ini. Tempel blok berikut dan masukkan token hanya pada prompt tersembunyi. Codex dan proses turunannya dapat membaca token selama sesi. Setelah keluar, blok memulihkan nilai variabel sebelumnya.

```powershell
$old = $env:META_ADS_TOKEN
$secret = Read-Host 'Token Meta Ads' -AsSecureString
try {
    $env:META_ADS_TOKEN = [Net.NetworkCredential]::new('', $secret).Password
    codex
} finally {
    $env:META_ADS_TOKEN = $old
    $secret.Dispose()
}
```

Di sesi terminal yang terbuka, [uji koneksi](#uji-koneksi). Pada sesi berikutnya cukup ulangi A2. Aplikasi Desktop yang sudah berjalan tidak mewarisi variabel dari terminal ini.

### B. Desktop Windows

Gunakan sesi lokal di aplikasi desktop. Jika sebelumnya kamu memilih A, terminal yang sudah terbuka tidak otomatis mengirim token ke aplikasi desktop. Untuk berpindah jalur, cadangkan pengaturan lama dan ganti hanya entri server terkait.

Cara berikut memakai PowerShell bawaan Windows dan penyimpanan terenkripsi untuk akun Windows saat ini. Pengaturan diletakkan di folder pribadi Codex, di luar repo. Gunakan hanya di komputer tepercaya. Proses yang berjalan sebagai pengguna Windows yang sama dapat membaca token.

**B1 · Simpan token secara lokal.** Buka **Windows PowerShell** dengan akun yang kamu pakai untuk Codex. Jalankan blok ini. Saat diminta, tempel token dari langkah 3 di prompt tersembunyi. Blok berhenti jika berkas tujuan sudah ada.

```powershell
$dir = Join-Path $HOME '.codex'
New-Item -ItemType Directory -Force -Path $dir | Out-Null
$file = Join-Path $dir 'meta-report.dpapi'
if (Test-Path $file) { throw 'Token sudah ada. Periksa koneksi sebelum menggantinya.' }
$secret = Read-Host 'Tempel token Meta Ads' -AsSecureString
try {
    if ($secret.Length -eq 0) { throw 'Token kosong' }
    [IO.File]::WriteAllText($file, (ConvertFrom-SecureString $secret))
} finally {
    $secret.Dispose()
}
```

**B2 · Siapkan pembaca token.** Jalankan blok berikut di Windows PowerShell. Blok ini membuat berkas pembantu dan menampilkan konfigurasi yang bisa disalin. Jangan menjalankan berkas pembantu secara langsung karena keluarannya memuat token.

```powershell
$dir = Join-Path $HOME '.codex'
$helper = Join-Path $dir 'meta-report.ps1'
if (Test-Path $helper) { throw 'Pembaca token sudah ada.' }
@'
$ErrorActionPreference = 'Stop'
$file = Join-Path $PSScriptRoot 'meta-report.dpapi'
$secret = Get-Content -Raw -LiteralPath $file | ConvertTo-SecureString
try {
    $token = [Net.NetworkCredential]::new('', $secret).Password
    @{Authorization = "Bearer $token"} | ConvertTo-Json -Compress
} finally {
    $secret.Dispose()
}
'@ | Set-Content -LiteralPath $helper -Encoding UTF8
'[mcp_servers.meta_ads]'
'url = "https://mcp.facebook.com/ads"'
'http_headers_helper = ''powershell.exe -NoProfile -NonInteractive -File "' + $helper + '"'''
```

**B3 · Hubungkan ke aplikasi.** Salin hanya tiga baris keluaran terakhir. Baris pertama adalah `[mcp_servers.meta_ads]`. Buka konfigurasi pribadi dengan perintah berikut.

```powershell
notepad "$HOME\.codex\config.toml"
```

Tempel tiga baris itu di bagian paling bawah, simpan, lalu tutup editor. Jika entri `[mcp_servers.meta_ads]` sudah ada, jangan tempel blok kedua. Jangan menggabungkan dua mekanisme token untuk server yang sama.

Buka **Settings → MCP servers** di Codex. Pilih **Restart** untuk memuat kembali server jika tersedia, lalu buka percakapan lokal baru. Jika versi Codex tidak mengenali `http_headers_helper`, kembalikan perubahan konfigurasi tadi dan gunakan jalur A. [Referensi konfigurasi Codex](https://developers.openai.com/codex/config-reference/)

### C. ChatGPT web

**Jalur terpisah · belum diuji pada akun ini.** Gunakan bila workspace mengizinkan server MCP kustom. Jika opsi berikut tidak ada, periksa kebijakan workspace dengan admin atau gunakan Codex lokal.

1. Buka [Plugins di ChatGPT](https://chatgpt.com/plugins). Pilih **+ → Add custom MCP server**. Beri nama `Meta Ads` dan deskripsi singkat.
2. Pada **Connection**, masukkan `https://mcp.facebook.com/ads` persis seperti ini. Pilih **OAuth**.
3. Untuk aplikasi Meta milik sendiri, masukkan **App ID** sebagai **OAuth Client ID** di pengaturan lanjutan jika tersedia. Salin URL pengalihan yang ditampilkan ChatGPT ke daftar redirect yang diizinkan di **Facebook Login for Business** pada aplikasi Meta. Jangan menebak URL atau menempel token PowerShell di chat.
4. Tinjau izin dan peringatan keamanan. Jika sesuai, pilih **Create as a plugin**, tinjau alat yang terdeteksi, pasang plugin dan selesaikan otorisasi Meta ketika diminta. Hentikan proses jika akses yang diminta melebihi kebutuhan.
5. Buka chat baru, ketik `@`, lalu pilih **Meta Ads**. Gunakan prompt uji di bawah dengan nama plugin tersebut. Untuk laporan pertama, salin prompt dari langkah 5 karena berkas lokal `AGENTS.md` tidak otomatis dimuat di browser.

Rujukan resmi — [Koneksi plugin ChatGPT](https://developers.openai.com/plugins/deploy/connect-chatgpt/) · [Konfigurasi OAuth Meta Ads](https://developers.facebook.com/documentation/ads-commerce/ads-ai-connectors/ads-mcp-server/ads-mcp-server-get-started)

### Uji koneksi


1. Untuk CLI atau Desktop, buka folder repo ini di Codex agar [AGENTS.md](AGENTS.md) berlaku.
2. Di Codex lokal, ketik `/mcp` di kolom chat. Cari `meta_ads` dan pastikan alatnya tersedia. Jika belum muncul, periksa [pengaturan MCP Codex](https://developers.openai.com/codex/mcp/).
3. Di web, aktifkan plugin dengan `@`. Di semua jalur, kirim pesan berikut untuk menguji akses sebenarnya.

> Gunakan koneksi Meta Ads yang dipilih untuk menjalankan ads_get_ad_accounts. Tampilkan hanya nama akun, status, dan mata uang. Jangan tampilkan ID atau token. Jangan mengubah apa pun.

**Berhasil** jika akun yang diharapkan muncul. Jika ada beberapa akun, sebutkan nama akun tujuan di prompt laporan. Jika tidak ada akun, periksa kembali penetapan aset di langkah 2.

<details>
<summary>Apa yang sudah diuji dan apa batasnya?</summary>

Pada Windows dengan Codex CLI 0.172.0, dua konfigurasi terpisah diuji melalui proses lokal `codex app-server`. Keduanya menemukan alat Meta, berhasil menjalankan `ads_get_ad_accounts`, dan mengembalikan belanja yang cocok untuk tiga iklan melalui `ads_get_ad_entities`.

Pengujian memakai token pengguna sistem yang valid. Jalur Desktop memakai pembaca terenkripsi yang sudah terpasang. Contoh skrip B diuji terpisah dengan data tiruan. Pengujian ini tidak mencakup setiap tampilan Desktop, pemasangan dari nol pada komputer lain, atau OAuth ChatGPT web.

</details>

## 5. Uji dengan laporan pertama

Salin prompt ini ke Codex. File [AGENTS.md](AGENTS.md) menyediakan aturan analisis saat Codex bekerja di dalam repo ini.

```text
Gunakan koneksi Meta Ads yang dipilih dalam mode baca saja. Tampilkan nama akun yang dapat diakses.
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
