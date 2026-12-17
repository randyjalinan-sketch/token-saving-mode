# Syarat Registrasi VMS/eProc PLN (Penyedia) — catatan riset

Tanggal akses: 2026-12-17. Bahasa catatan: Indonesia. Status: **sebagian besar sumber resmi PLN tidak dapat diakses** (lihat bagian Gaps). Temuan di bawah berasal dari hasil pencarian web dan dokumen pihak ketiga, bukan dari halaman resmi PLN yang dibuka langsung.

## Akses ke portal resmi PLN

Semua percobaan WebFetch ke host PLN gagal dengan `getaddrinfo ENOTFOUND` (host tidak dapat di-resolve dari sesi ini, kemungkinan karena di luar daftar domain jaringan yang diizinkan):
- https://web.pln.co.id — gagal (diakses 2026-12-17)
- https://eproc.pln.co.id — gagal (diakses 2026-12-17)
- https://vms.pln.co.id — gagal (diakses 2026-12-17)
- https://scm.plnindonesiapower.co.id/upload/MANAJEMEN PENYEDIA PT INDONESIA POWER.pdf — gagal (host tidak ter-resolve); dokumen ini hanya muncul sebagai hasil pencarian.
- https://www.plnnusantarapower.co.id/?p=38730 — gagal (host tidak ter-resolve).
- https://ekonomi.bisnis.com/read/20261008/44/2010962/... — gagal fetch; isi diambil dari cuplikan hasil pencarian (WebSearch), bukan dari halaman penuh.
- https://www.petromindo.com/... dan https://m.jpnn.com/... — gagal (host tidak ter-resolve).

Untuk membuka portal, host `web.pln.co.id`, `eproc.pln.co.id`, `vms.pln.co.id`, `scm.plnindonesiapower.co.id`, `www.plnnusantarapower.co.id`, `ekonomi.bisnis.com` perlu diizinkan di pengaturan jaringan sesi.

## Temuan (dengan sumber dan tingkat kepercayaan)

### 1. Akun VMS sebagai prasyarat (sumber sekunder, cuplikan berita 2026)
- Peserta yang belum punya akun VMS wajib mendaftar dahulu melalui aplikasi eProc PLN — [Bisnis.com, 2026-10-08, "PLN Buka Seleksi Penyedia Tanah untuk PLTS dan BESS"](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess) (cuplikan hasil pencarian; halaman tidak dibuka penuh).
- Peserta juga wajib memperoleh status **penyedia terverifikasi** sebelum mendaftar DPT — sumber yang sama.
- Catatan: ini berlaku untuk **DPT Tanah** (penyedia tanah untuk PLTS/BESS), bukan DPT EPC. Pendaftaran DPT Tanah dibuka sampai 29 Oktober 2026 (sumber yang sama).

### 2. Klasifikasi bidang usaha (sumber sekunder, untuk DPT Tanah)
- Calon mitra harus terdaftar dengan klasifikasi bidang usaha **Jasa**, sub-bidang dan sub-sub-bidang **Penyedia Tanah** — [Bisnis.com 2026-10-08](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess) (cuplikan).
- Ini menunjukkan bahwa VMS PLN memakai struktur bidang → sub-bidang → sub-sub-bidang. **Belum ditemukan** daftar klasifikasi untuk EPC/konstruksi; itu tidak tercakup.

### 3. Dokumen administrasi, finansial, dan teknis (sumber sekunder)
- Persyaratan administrasi, finansial, dan teknis baru muncul setelah peserta memilih paket DPT Tanah di aplikasi eProc. Semua dokumen harus berformat **PDF** — [Bisnis.com 2026-10-08](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess) (cuplikan).
- **Daftar dokumen spesifik tidak ditemukan** dari sumber yang bisa diakses. Tidak ada NIB/akta/NPWP/SBU/SIUJK/SKT yang dapat dikonfirmasi sebagai syarat VMS PLN dari sumber resmi.
- Satu presentasi VMS di Scribd (https://id.scribd.com/document/904155256/VMS, hasil pencarian) menyebut dokumen wajib dibedakan menurut jenis pelaku usaha (badan hukum, perorangan, perusahaan asing), tetapi tidak merinci dokumennya dan tidak dapat diverifikasi. **Tidak dijadikan dasar temuan.**

### 4. Hasil evaluasi, biaya, dan bantuan (sumber sekunder)
- Hasil evaluasi dikirim melalui akun eProc masing-masing peserta — [Bisnis.com 2026-10-08](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess) (cuplikan).
- PLN menyatakan seluruh proses VMS dan DPT Tanah **tidak dipungut biaya** — sumber yang sama. Ini pernyataan pada DPT Tanah; belum ada konfirmasi dari halaman resmi VMS umum.
- Pendampingan tersedia di **VMS Corner Kantor Pusat PLN**, Jl. Trunojoyo Blok M-1 No. 135, Kebayoran Baru, Jakarta, pada jam kerja — sumber yang sama.

### 5. Pendaftaran VMS sebagai alat pengelolaan vendor umum (sumber sekunder)
- Artikel PLN MCTN 2025 menggambarkan VMS sebagai sistem digital terintegrasi untuk registrasi dan pengelolaan vendor — [listrikindonesia.com, "PLN MCTN Dorong Pengadaan Ramah Lingkungan Lewat Vendor Gathering 2025"](https://listrikindonesia.com/detail/16786/pln-mctn-dorong-pengadaan-ramah-lingkungan-lewat-vendor-gathering-2025) (cuplikan pencarian; halaman tidak dibuka).

### 6. Precedent EPC PLN (sumber lama, bukan VMS terkini)
- Pengumuman prakualifikasi EPC untuk fasilitas gas oleh PLN (2019) bertujuan membentuk **Daftar Penyedia Terseleksi (DPT)** untuk tender terbatas proyek yang didanai PLN — [Petromindo, "Invitation for pre qualification of EPC company for gas facility"](https://ftp.petromindo.com/tender/detail/invitation-for-pre-qualification-of-epc-company-for-gas-facility) (cuplikan pencarian). Ini **dari 2019** dan tidak menggambarkan alur VMS saat ini.
- Petromindo juga memuat undangan DPT PLN untuk developer PLTS/IPP/PLTA (diakses hanya dari cuplikan; artikel tertanggal sekitar 29 Januari 2026 pada cuplikan, tidak dibuka). Isinya tidak dapat diverifikasi.

### 7. CSMS (keselamatan kontraktor) — terpisah dari VMS
- PLN memakai **CSMS** (Contractor Safety Management System) sebagai registrasi keselamatan kontraktor, terpisah dari VMS — hasil pencarian (sumber: [tjbservices.com csms.pdf](https://tjbservices.com/assets/procurement/csms.pdf), dokumen pihak ketiga yang menyebut CSMS; tidak dibuka penuh). Perlu dicek di sumber PLN.

### 8. Konsorsium dan penyedia asing (sumber sekunder; bukan aturan PLN)
- **Tidak ditemukan aturan PLN (VMS) khusus untuk perusahaan asing atau konsorsium.**
- Pedoman Pengadaan PLN Indonesia Power (cuplikan hasil pencarian, tidak dibuka): salah satu anggota konsorsium wajib memiliki surat izin usaha yang sesuai; konsorsium wajib perjanjian kerja sama yang mengatur persentase, hak, kewajiban, dan lead firm; tenaga ahli asing wajib memenuhi ketentuan ketenagakerjaan dan keimigrasian; ada ketentuan khusus untuk perusahaan asing di jasa konstruksi, tetapi cuplikan terputus. Sumber: [General Purchasing Guidelines, PLN Indonesia Power](https://scm.plnindonesiapower.co.id/upload/General%20Purchasing%20Guidelines.pdf).
- Tender EPCC PGE Pertamina (bukan PLN, hanya pembanding): konsorsium maksimal 3 entitas; bila ada perusahaan asing, lead firm wajib perusahaan dalam negeri/nasional — [PGE Pertamina, pengumuman tender S25LLJ005A](https://www.pge.pertamina.com/Media/Uploads/keberlanjutan/file/%5BFully%20Signed%5D%20PENGUMUMAN%20TENDER%20TERBUKA%20S25LLJ005A.pdf).

### 9. Kerangka hukum pengadaan (sumber sekunder)
- Perpres 46/2025 adalah perubahan kedua atas Perpres 16/2018; ditetapkan 30 April 2025 — [BPK, Perpres 46/2025](https://peraturan.bpk.go.id/Details/318647/perpres-no-46-tahun-2025) (hasil pencarian; halaman tidak dibuka penuh).
- Perpres ini mendefinisikan BUMN sebagai bagian dari "Institusi Lainnya" dan tidak memuat pasal khusus tentang daftar penyedia terdaftar untuk BUMN (hasil pencarian; kutipan dari [Hukumonline](https://www.hukumonline.com/berita/a/strategi-kepatuhan-pbj-bumn-di-tengah-penyesuaian-perpres-46-2025-lt687905fd0f3ec) dan teks BPK).
- Untuk PBJ BUMN, hasil pencarian menyebut Permen BUMN Per-2/MBU/03/2023 — **belum dibuka dan belum diverifikasi**.

## Inferensi (dari temuan di atas)
- VMS PLN berfungsi sebagai gerbang pendaftaran penyedia: akun VMS → status penyedia terverifikasi → pendaftaran DPT per paket di eProc. Ini konsisten di beberapa cuplikan, tetapi baru terkonfirmasi untuk DPT Tanah.
- Kemungkinan besar DPT EPC/konstruksi memakai pola yang sama dengan klasifikasi bidang Jasa → sub-bidang konstruksi, tetapi **ini belum terbukti**.
- Untuk EPC, status hukum konsorsium dengan asing kemungkinan diatur per paket tender, bukan oleh satu aturan VMS umum.

## Gaps (belum terjawab)
1. Daftar lengkap dokumen registrasi VMS PLN (NIB, akta, NPWP, SIUJK/SBU, SKT, laporan keuangan, dll.) — **tidak ditemukan** dari sumber resmi.
2. Tahapan verifikasi dan masa berlaku status penyedia terverifikasi — **tidak ditemukan**.
3. Daftar klasifikasi bidang/sub-bidang untuk **EPC dan konstruksi** di VMS — **tidak ditemukan**.
4. Aturan DPT EPC/konstruksi terkini (persyaratan SBU/SIUJK per sub-bidang) — **tidak ditemukan**; hanya thesis ITS 2020 (akademik, usang) menyebut IUJPTL/IUJK/SBUJK.
5. Aturan resmi penyedia asing dan konsorsium di VMS PLN — **tidak ditemukan**.
6. Biaya VMS umum (di luar DPT Tanah) — hanya pernyataan "tidak dipungut biaya" untuk DPT Tanah.
7. Panduan pengguna VMS/eProc PLN — **tidak ditemukan** (hasil pencarian INAPROC/LKPP bukan untuk eProc PLN).
8. Halaman resmi PLN (web.pln.co.id, eproc.pln.co.id, vms.pln.co.id, pengadaan) — **tidak dapat diakses**; host perlu diizinkan.

## Langkah lanjut yang disarankan
- Izinkan `web.pln.co.id`, `eproc.pln.co.id`, `vms.pln.co.id`, `scm.plnindonesiapower.co.id`, `www.plnnusantarapower.co.id`, `ekonomi.bisnis.com` di pengaturan jaringan sesi, lalu ulangi riset.
- Atau hubungi VMS Corner PLN Kantor Pusat (Jakarta) untuk daftar dokumen terkini.
- Cari Pengumuman DPT EPC/konstruksi PLN terbaru di portal eProc.
- Catatan: cache_lock.py di `/home/user/.claude/hooks/` tidak ditemukan pada saat riset, sehingga hasil tidak disimpan ke cache.
