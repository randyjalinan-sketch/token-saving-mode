# Persyaratan VMS EPC asing belum bisa dipastikan

**Keputusan awal: jangan pakai laporan ini sebagai daftar syarat registrasi VMS PLN untuk EPC asing atau China.** Situs resmi PLN tidak dapat dibuka dari sesi ini, jadi semua temuan berasal dari cuplikan pencarian dan sumber sekunder. Riset tidak menemukan aturan VMS yang khusus untuk EPC, perusahaan asing, konsorsium, atau jasa pengeboran panas bumi. Yang tercatat hanya alur umum: akun VMS, status penyedia terverifikasi, lalu pendaftaran DPT per paket di eProc. Alur itu tercatat untuk pengadaan tanah PLTS/BESS, bukan EPC ([Bisnis.com, 8 Okt 2026](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess)). Dua hal inti bertentangan antarsumber dan harus dicek dulu: batas kepemilikan asing untuk konstruksi (100% atau 67%/70%) dan modal PT PMA (Rp 2,5 miliar atau Rp 10 miliar). Untuk Mataloko, sumber terbaru berasal dari Juli 2026. Tidak ditemukan pemenang tender pengeboran. Tidak ditemukan kontraktor China yang terkonfirmasi di pengeboran PLN panas bumi. Langkah pertama adalah membuka host PLN yang diblokir, mengambil daftar dokumen VMS terbaru, lalu menghubungi VMS Corner.

## Batasan akses dan status verifikasi

**Batasan utama:** host `web.pln.co.id`, `eproc.pln.co.id`, dan `vms.pln.co.id` gagal di-resolve dari sesi ini. Host regulator (`peraturan.bpk.go.id`, JDIH, `pasal.id`) dan sebagian situs tender juga gagal. Tidak ada butir dalam laporan ini yang sudah dicek ke teks atau halaman resmi PLN. Jawaban informal sebelumnya tidak dipakai.

Label yang dipakai:

- **[VERIFIKASI]**: fakta dari cuplikan atau sumber sekunder. Harus dicek ke teks atau halaman resmi sebelum dipakai untuk keputusan.
- **[CEK]**: klaim yang bertentangan, atau status berlaku yang belum jelas. Prioritas tinggi.
- **[ASUMSI]**: kesimpulan peneliti. Ini bukan fakta dari sumber.

Cache lock (`cache_lock.py`) tidak ada di `/home/user/.claude/hooks/`, sehingga tidak ada hasil cache yang dipakai.

## Apa yang tercatat tentang registrasi VMS PLN

Registrasi dimulai dari akun VMS. Peserta yang belum punya akun harus mendaftar lewat aplikasi eProc PLN **[VERIFIKASI]** ([Bisnis.com, 8 Okt 2026](https://ekonomi.bisnis.com/read/20261008/44/2010962/pln-buka-seleksi-penyedia-tanah-untuk-plts-dan-bess)). Status yang tercatat ada tiga: Teregistrasi, Terverifikasi, dan Terseleksi (DPT). Hanya status Terverifikasi yang dapat mendaftar DPT di e-Proc **[VERIFIKASI]**. Sumber untuk daftar status ini adalah halaman PLN Nusantara Power SMART SCM, bukan VMS PLN pusat. Apakah aturan yang sama berlaku di VMS pusat belum diketahui **[CEK]** ([PLN Nusantara Power SMART SCM, registrasi](https://smartscm.plnnusantarapower.co.id/index.php/homepage/register.shtml)).

Dokumen administrasi, finansial, dan teknis baru muncul setelah peserta memilih paket DPT di eProc. Semua dokumen harus berformat PDF **[VERIFIKASI]**. Daftar dokumen spesifik tidak ditemukan. Riset tidak mengonfirmasi NIB, akta, NPWP, SBU, SIUJK, atau SKT sebagai syarat VMS **[CEK]**. Satu presentasi VMS menyebut dokumen dibedakan menurut jenis badan usaha, termasuk perusahaan asing. Presentasi itu tidak dapat diverifikasi dan tidak dipakai sebagai dasar ([Scribd, presentasi VMS](https://id.scribd.com/document/904155256/VMS)).

PLN menyatakan proses VMS dan DPT Tanah tidak dipungut biaya **[VERIFIKASI]**. Pernyataan itu hanya tercatat untuk DPT Tanah. Biaya VMS umum belum diketahui **[CEK]**. Pendampingan tersedia di VMS Corner Kantor Pusat PLN, Jl. Trunojoyo Blok M-1 No. 135, Kebayoran Baru, Jakarta, pada jam kerja **[VERIFIKASI]**. Jendela pendaftaran DPT Tanah tercatat sampai 29 Oktober 2026 **[VERIFIKASI]**, sehingga sudah lewat per 17 Desember 2026. Tidak ditemukan jendela DPT EPC yang sedang terbuka **[CEK]**.

CSMS (Contractor Safety Management System) tercatat sebagai sistem terpisah untuk keselamatan kontraktor. Sumbernya dokumen pihak ketiga yang tidak dibuka penuh **[CEK]** ([tjbservices, csms.pdf](https://tjbservices.com/assets/procurement/csms.pdf)). Contoh tender PLN Indonesia Power dan PLN NP Services mensyaratkan peringkat CSMS minimal, pengalaman sejenis, izin usaha, dan kepatuhan pajak **[VERIFIKASI]**. Contoh itu berasal dari tender jasa VMS dan security, bukan EPC ([Indonesia Power, PLTGU Grati 2025](https://scm.plnindonesiapower.co.id/tenders/jasa-sewa-visitor-management-system-vms-pltgu-grati-tahun-2025/3902)).

Kriteria pengalaman untuk EPC pembangkit berasal dari dokumen lama. DPT EBT mensyaratkan kontrak IPP, EPC pembangkit, atau O&M yang selesai dalam 10 tahun terakhir **[CEK]** ([Petromindo](https://www.petromindo.com/tenders/detail/ipp-solar-pv-power-plants)). Tanggal dokumen itu tidak jelas. Prakualifikasi EPC gas tahun 2019 bertujuan membentuk DPT untuk tender terbatas **[CEK]** ([Petromindo, 2019](https://ftp.petromindo.com/tender/detail/invitation-for-pre-qualification-of-epc-company-for-gas-facility)). Kedua contoh ini tidak menunjukkan alur VMS yang berlaku sekarang.

## Persyaratan badan usaha asing dan China

Perusahaan asing bisa berusaha di jasa konstruksi lewat PT PMA atau lewat kantor perwakilan BUJKA yang bekerja sama dalam KSO dengan BUJK nasional **[VERIFIKASI]**. PP 14/2021 menurut ringkasan sekunder mewajibkan badan usaha berbadan hukum Indonesia untuk jasa konsultansi, konstruksi menengah atau besar, dan pekerjaan terintegrasi. Kantor perwakilan BUJKA wajib berbadan hukum di negara asal. KSO diatur Pasal 70D dengan prinsip kesetaraan kualifikasi, kesamaan subklasifikasi, dan tanggung renteng **[VERIFIKASI]** ([Sosialisasi Sulsel, lampiran PP 14/2021](https://putr.sulselprov.go.id/uploads/data_bidang/22052024035450-lampiran.pdf)). Materi itu adalah bahan sosialisasi, bukan teks resmi.

Batas kepemilikan asing untuk konstruksi bertentangan antarsumber. Leks menyebut jasa konstruksi bangunan terbuka 100% **[CEK]** ([Leks Blawg](https://blog.lekslawyer.com/daftar-bidang-usaha-penanaman-modal-baru-berdasarkan-perpres-no-102021/)). Tesis UI menyebut batas BUJKA non-ASEAN 67% dan ASEAN 70% di Lampiran PP 5/2021 **[CEK]** ([UI](https://lib.ui.ac.id/detail?id=9999920519556&lokasi=lokal)). JJP Partners menyatakan batas 67%/70% tetap berlaku pada KBLI konstruksi di OSS setelah PP 28/2025 **[CEK]** ([JJP Partners](https://jjp-partners.com/id/publications/mergers-and-acquisitions-in-indonesia-a-legal-guide-for-foreign-investors/)). Catatan riset menilai JJP sebagai sumber yang lebih kredibel **[ASUMSI]**. Teks PP 5/2021 dan PP 28/2025 belum dibuka.

Modal PT PMA juga bertentangan. Satu sumber menyebut modal disetor minimum Rp 2,5 miliar berdasarkan Perka BKPM 5/2025 **[CEK]** ([izin.co.id](https://izin.co.id/blog/pma-adalah/)). Sumber lain menyebut investasi minimal Rp 10 miliar per bidang usaha **[CEK]** ([easybiz.id](https://www.easybiz.id/syarat-dan-prosedur-pendirian-pt-pma-di-indonesia)). Satu sumber komersial juga menyebut modal kualifikasi pelaksana konstruksi sekitar Rp 50 miliar **[CEK]** ([adhikari.co.id](https://adhikari.co.id/sbu-untuk-pma-berikut-ini-syarat-dan-prosedur/)).

SBU konstruksi wajib bagi BUJK, berlaku 3 tahun, dan tenaga ahli wajib memiliki SKK sesuai subklasifikasi **[VERIFIKASI]** ([izin.co.id, Pasal 99 PP 5/2021, sekunder](https://izin.co.id/indonesia-business-tips/2025/04/12/aturan-jasa-konstruksi-terbaru/)). Kode SBU panas bumi BS015 dan ST008 tercatat di situs konsultan, bukan regulasi **[CEK]** ([PartnerKita](https://partnerkita.id/sbu-bs015-untuk-bangunan-sipil-panas-bumi/)). Tenaga kerja konstruksi asing hanya terbuka untuk jabatan ahli tertentu dan wajib dicatat kepada Menteri PU **[VERIFIKASI]**.

Untuk tenaga kerja asing, sumber mencatat RPTKA melalui Permenaker 8/2021 dan TKA Online **[VERIFIKASI]** ([JDIH Kemnaker](https://jdih.kemnaker.go.id/asset/data_puu/2021PERMEN8.pdf)). Sumber itu juga menyebut pengalaman minimal 5 tahun dan alih keahlian. Catatan riset menyebut Permenaker 8/2021 mungkin sudah digantikan Permenaker 10/2024. Dugaan itu berasal dari ingatan model, bukan sumber **[CEK]**. Permenaker 7/2026 tentang alih daya memasukkan kelistrikan sebagai jasa penunjang. Serikat pekerja PLN menolak. Kemnaker menyatakan akan merevisi pada Juli 2026. Revisi itu belum terkonfirmasi **[CEK]** ([Okezone, 19 Jun 2026](https://economy.okezone.com/read/2026/06/19/320/3225413/kemnaker-bakal-revisi-aturan-jasa-penunjang-kelistrikan-pada-juli-2026)).

TKDN belum bisa dipastikan. Permenperin 35/2025 disebut menggantikan Permenperin 16/2011 dan 46/2022 **[CEK]** ([GIMNI](https://gimni.org/permenperin-35-2025-ketentuan-dan-tata-cara-sertifikasi-tingkat-komponen-dalam-negeri-tkdn-dan-bobot-manfaat-perusahaan-bmp)). Penerapannya pada jasa, termasuk jasa pengeboran, belum diketahui. Ambang TKDN untuk EPC PLN dan pengeboran tidak ditemukan. Permenperin 05/2022 yang disebut pengguna tidak terkonfirmasi. Perpres 46/2025 disebut mewajibkan TKDN minimal 25% untuk belanja pemerintah, BUMN, dan BUMD **[VERIFIKASI]** ([Bisnis.com, 7 Mei 2025](https://ekonomi.bisnis.com/read/20250507/257/1875038/prabowo-revisi-aturan-tkdn-untuk-belanja-pemerintahbumn-jadi-minimal-25)). Apakah angka itu berlaku untuk PLN belum diketahui **[ASUMSI]**.

Untuk izin ESDM, Permen ESDM 33/2021 mengatur K3LL dan kaidah teknis panas bumi. Pengeboran hanya boleh dimulai setelah pemeriksaan dan persetujuan Kepala Inspektur **[VERIFIKASI]** ([JDIH ESDM, salinan Permen ESDM 33/2021](https://jdih.esdm.go.id/common/dokumen-external/Salinan%20Permen%20ESDM%20No.%2033%20Tahun%202021.pdf)). Permen ESDM 7/2026 ditetapkan 8 Juni 2026 dan mengatur standar perizinan berbasis risiko, termasuk IUPTL dan IUJPTL **[VERIFIKASI]** ([pasal.id](https://pasal.id/peraturan/permen/permen-esdm-no-7-tahun-2026)). Permen ESDM 5/2021 disebut dicabut oleh Permen ESDM 7/2026 **[CEK]**. Status IUJPTL juga bertentangan: Permen ESDM 12/2021 disebut mengganti 38/2018, sedangkan sebagian situs menyebut Permen ESDM 11/2021 **[CEK]**. Kode KBLI 06202, 43xxx, dan 42xxx yang diajukan pengguna belum diverifikasi di OSS **[CEK]**.

Untuk aturan PLN sendiri, Perdir PT PLN (Persero) 0018.P/DIR/2023 tercatat sebagai pedoman pengadaan terbaru. Judulnya terkonfirmasi dari daftar pustaka karya ilmiah. Isinya belum dibaca **[CEK]** ([UGM ETD](https://etd.repository.ugm.ac.id/home/detail_pencarian_downloadfiles/1451348)). Perdir 0022.P/DIR/2020 masih dikutip dalam dokumen tender 2020. Riset tidak menemukan bukti pencabutannya **[CEK]**. Permen BUMN PER-08/MBU/12/2019 tercatat "Dicabut" di satu sumber tanpa tanggal dan tanpa peraturan pencabut **[CEK]** ([pasal.id](https://pasal.id/peraturan/permen/permen-bumn-no-per-08-mbu-12-2019-tahun-2019)). Pengganti resminya belum ditemukan. Perpres 16/2018 telah diubah Perpres 12/2021 dan Perpres 46/2025. Apakah PLN dikecualikan dari Perpres itu belum diketahui **[CEK]**.

Pedoman pengadaan PLN Indonesia Power, yang hanya tercatat dari cuplikan, mewajibkan salah satu anggota konsorsium memiliki izin usaha yang sesuai. Konsorsium wajib perjanjian kerja sama yang mengatur persentase, hak, kewajiban, dan lead firm. Tenaga ahli asing wajib memenuhi ketentuan ketenagakerjaan dan keimigrasian **[CEK]** ([PLN Indonesia Power, General Purchasing Guidelines](https://scm.plnindonesiapower.co.id/upload/General%20Purchasing%20Guidelines.pdf)). Cuplikan itu terputus pada ketentuan khusus perusahaan asing. Pedoman ini berasal dari PLN Indonesia Power, bukan PLN UIP Nusra. Penerapannya pada Mataloko belum diketahui **[ASUMSI]**.

## Konteks PLTP Mataloko dan jasa pengeboran

Unit yang mengelola Mataloko adalah PLN UIP Nusantara **[VERIFIKASI]** ([RRI Mataram, 30 Jul 2026](https://rri.co.id/mataram/regional/2614917/pln-percepat-pengembangan-pltp-mataloko-untuk-perkuat-kelistrikan-flores)). Menurut ThinkGeoEnergy, persiapan infrastruktur sudah 100% selesai, termasuk well pad dan jalan akses **[VERIFIKASI]** ([ThinkGeoEnergy, 1 Jul 2026](https://www.thinkgeoenergy.com/infrastructure-work-completed-in-preparation-of-geothermal-drilling-in-mataloko-indonesia/)). Pada akhir Juli 2026, PLN masih menunggu keputusan KfW tentang skema air untuk pengeboran **[VERIFIKASI]** ([RRI, 31 Jul 2026](https://rri.co.id/mataram/regional/2614917/pln-percepat-pengembangan-pltp-mataloko-untuk-perkuat-kelistrikan-flores)). Status pengeboran per Desember 2026 belum diketahui **[CEK]**.

Pengadaan pengeboran tercatat dalam beberapa paket terpisah. Paket pertama adalah pekerjaan dan material pengeboran yang didanai KfW. Tender itu dibatalkan karena penawaran tidak memenuhi persyaratan secara substansial. Tanggal pembatalan tidak diketahui **[VERIFIKASI]** ([GTAI](https://gtai.de/en/trade/indonesien/tenders/drilling-works-and-material-for-pltp-ulumbu-5-20-mw-and-pltp-mataloko-2x10-mw-1019462)). Paket kedua adalah well logging dan well testing, dengan batas penawaran 12 Februari 2024 **[VERIFIKASI]** ([ThinkGeoEnergy](https://www.thinkgeoenergy.com/tender-well-logging-testing-in-ulumbu-mataloko-geothermal-sites-indonesia/?amp=1)). Paket ketiga adalah prakualifikasi well targeting dan peer review, yang didanai APLN. Tanggal pastinya belum jelas; sumber menyebut 2022 **[CEK]** ([ThinkGeoEnergy](https://www.thinkgeoenergy.com/pln-announces-tender-for-peer-review-well-targeting-of-indonesia-geothermal-projects/?amp=1)). Bahwa paket dipecah, bukan satu kontrak EPC pengeboran, adalah kesimpulan dari judul pengumuman **[ASUMSI]**.

Persyaratan SBU, jumlah rig, TKDN, dan pengalaman untuk tender Mataloko tidak diketahui **[CEK]**. Pembatalan tender drilling menunjukkan ada batas teknis yang cukup ketat **[ASUMSI]**.

Pemain yang tercatat di pengeboran panas bumi PLN adalah operator rig Indonesia. Apexindo tercatat menerima kontrak Rp 110,37 miliar untuk lokasi Tulehu, Ambon **[CEK]** ([ThinkGeoEnergy](https://www.thinkgeoenergy.com/pt-pln-signs-contract-for-infrastructure-to-support-geothermal-drilling-in-atadei-indonesia/?amp=1)). PDSI disebut mencari kontrak pengeboran panas bumi dari PLN **[CEK]** ([Petromindo](https://www.petromindo.com/news/article/pdsi-seeks-geothermal-drilling-contract-from-pln)). Harmand Intimarin, anak usaha MCI, memenangkan lelang WKP Kepahiang **[VERIFIKASI]** ([Bloomberg Technoz](https://www.bloombergtechnoz.com/detail-news/82782/mitra-cakrawala-menang-lelang-wkp-kepahiang-milik-pln/2)). Greatwall Drilling (CNPC) disebut bersiap masuk pengeboran panas bumi Indonesia. Sumbernya tidak bertanggal **[CEK]** ([Upstream](https://www.upstreamonline.com/news/2-1-624615)). Tidak ditemukan kontrak pengeboran panas bumi PLN dengan kontraktor China yang terkonfirmasi.

Mataloko juga menghadapi penolakan warga terkait kerusakan lingkungan dan lahan **[VERIFIKASI]** ([Mongabay, 28 Apr 2026](https://mongabay.co.id/2026/04/28/nestapa-warga-ntt-terdampak-pembangkit-panas-bumi/)). PLN menyebut satu well pad memerlukan 6 sampai 7 bulan **[VERIFIKASI]** ([Bisnis.com, 25 Okt 2025](https://ekonomi.bisnis.com/read/20251025/44/1923309/5-fakta-pltp-mataloko-berbasis-geotermal-dari-target-progress-hingga-dampak-sosial)).

## Konflik sumber yang harus diselesaikan

| Topik | Klaim A | Klaim B | Label |
|---|---|---|---|
| Modal PT PMA | Rp 2,5 miliar, Perka BKPM 5/2025 ([izin.co.id](https://izin.co.id/blog/pma-adalah/)) | Rp 10 miliar per bidang usaha ([easybiz.id](https://www.easybiz.id/syarat-dan-prosedur-pendirian-pt-pma-di-indonesia)) | [CEK] |
| Kepemilikan asing konstruksi | 100% terbuka ([Leks](https://blog.lekslawyer.com/daftar-bidang-usaha-penanaman-modal-baru-berdasarkan-perpres-no-102021/)) | Maks. 67% non-ASEAN, 70% ASEAN ([UI](https://lib.ui.ac.id/detail?id=9999920519556&lokasi=lokal)); 67% tetap berlaku di OSS setelah PP 28/2025 ([JJP](https://jjp-partners.com/id/publications/mergers-and-acquisitions-in-indonesia-a-legal-guide-for-foreign-investors/)) | [CEK] |
| COD PLTP Mataloko | 2031 ([VOI](https://voi.id/en/amp/527333); [Bisnis, 25 Okt 2025](https://ekonomi.bisnis.com/read/20251025/44/1923309/5-fakta-pltp-mataloko-berbasis-geotermal-dari-target-progress-hingga-dampak-sosial)) | 2027 ([Bisnis, 27 Okt 2025](https://ekonomi.bisnis.com/read/20251027/44/1923670/pln-jelaskan-pentingnya-pltp-mataloko-bagi-pasokan-listrik-flores-ntt)); PLN "2026 lalu 2027" ([ThinkGeoEnergy](https://www.thinkgeoenergy.com/pt-pln-looking-towards-start-of-geothermal-drilling-in-mataloko-indonesia-by-2026/)) | [CEK] |
| Permen ESDM 5/2021 | Berlaku (daftar BPK, [Details/175252](https://peraturan.bpk.go.id/Home/Details/175252/permen-esdm-no-5-tahun-2021)) | Dicabut oleh Permen ESDM 7/2026 (indeks, belum diverifikasi) | [CEK] |
| Dasar IUJPTL | Permen ESDM 12/2021, menggantikan 38/2018 | Permen ESDM 11/2021 (sebagian situs) | [CEK] |
| Masa berlaku sertifikat TKDN | 5 tahun ([alatanindonesia](https://alatanindonesia.id/blog/aturan-baru-tkdn-bmp-2025)) | 3 tahun (versi sebelumnya; riset menandai konflik) | [CEK] |
| Perdir pengadaan PLN | 0018.P/DIR/2023 (terbaru yang ditemukan) | 0022.P/DIR/2020 masih dikutip 2020; belum ada bukti pencabutan | [CEK] |
| PER-08/MBU/12/2019 | "Dicabut" ([pasal.id](https://pasal.id/peraturan/permen/permen-bumn-no-per-08-mbu-12-2019-tahun-2019)) | Pengganti tidak ditemukan; tidak ada sumber pencabutan kedua | [CEK] |
| Permenaker RPTKA | 8/2021 | 10/2024 (dugaan dari ingatan model, bukan sumber) | [CEK] |
| Permenperin 05/2022 (TKDN listrik) | Disebut pengguna | Tidak ada sumber yang menyebut | [CEK] |

## Implikasi untuk keputusan

Hambatan utama bagi EPC asing kemungkinan ada pada bentuk badan usaha dan SBU, bukan pada VMS saja **[ASUMSI]**. Jalur PT PMA berkualifikasi besar atau KSO dengan BUJK nasional tampaknya paling kuat secara hukum. Keduanya perlu SBU dari LPJK **[ASUMSI]**. Keputusan memilih jalur harus menunggu hasil pengecekan batas kepemilikan asing dan modal PT PMA. Dua angka itu menentukan struktur kepemilikan yang bisa dipakai.

Untuk Mataloko, tidak ada bukti kontrak pengeboran yang sudah diberikan. Tidak ada bukti kontraktor China yang sudah masuk. Operator rig Indonesia tampak paling sering muncul di pengumuman dan berita **[ASUMSI]**. Jendela DPT Tanah sudah tutup, dan belum ada jendela DPT EPC yang terbuka dalam riset ini **[ASUMSI]**. Pengecekan eProc adalah langkah yang menentukan apakah ada tender pengeboran yang sedang berjalan.

## Daftar verifikasi, urut prioritas

1. Izinkan host `web.pln.co.id`, `eproc.pln.co.id`, dan `vms.pln.co.id` di pengaturan jaringan sesi. Ambil daftar dokumen registrasi VMS terkini, termasuk untuk badan usaha asing dan PT PMA. **[CEK]**
2. Cari pengumuman DPT atau prakualifikasi EPC, konstruksi, dan pengeboran panas bumi terbaru di eProc. **[CEK]**
3. Cek batas kepemilikan asing konstruksi di teks PP 5/2021 (Lampiran) dan PP 28/2025 melalui peraturan.go.id atau JDIH. **[CEK]**
4. Cek modal PT PMA di OSS dan Perka BKPM 5/2025. **[CEK]**
5. Cek teks Perdir 0018.P/DIR/2023 dan status 0022.P/DIR/2020 di JDIH PLN. **[CEK]**
6. Cek status Permen ESDM 5/2021 dan dampak Permen ESDM 7/2026 di JDIH ESDM. Cek juga dasar IUJPTL: 12/2021 atau 11/2021. **[CEK]**
7. Cek status PER-08/MBU/12/2019 dan pengganti Permen BUMN di JDIH Kementerian BUMN. **[CEK]**
8. Cek persyaratan SBU dan SKK untuk pekerjaan pengeboran panas bumi di LPJK dan Ditjen EBTKE. **[CEK]**
9. Cek apakah Permenperin 35/2025 berlaku untuk jasa dan berapa ambang TKDN untuk paket EPC PLN. Cek juga angka 25% dari Perpres 46/2025. **[CEK]**
10. Cek apakah Permenaker 7/2026 sudah direvisi, dan status Permenaker 8/2021 atau 10/2024. **[CEK]**
11. Cek kode KBLI 06202, 43xxx, dan 42xxx di OSS. **[CEK]**
12. Cek hasil tender well logging 2024 dan status tender pengeboran Mataloko di eProc atau LPSE. **[CEK]**
13. Konfirmasi COD Mataloko: 2027 atau 2031. **[CEK]**
14. Konfirmasi unit pemilik PLTP Mataloko dan apakah ada skema KSO. **[CEK]**

## Pertanyaan untuk VMS Corner dan kontak PLN

1. Apa daftar dokumen lengkap registrasi VMS untuk badan usaha asing dan PT PMA?
2. Apakah VMS memiliki klasifikasi bidang EPC, konstruksi, atau pengeboran panas bumi? Apa kode dan sub-bidangnya?
3. Berapa lama status Terverifikasi berlaku, dan apa tahapan verifikasinya?
4. Apakah konsorsium atau KSO dengan lead nasional diterima untuk DPT EPC? Apa persyaratan perjanjian kerja samanya?
5. Apakah ada ambang TKDN minimum untuk paket EPC dan pengeboran panas bumi?
6. Apakah ada prakualifikasi khusus untuk pengeboran di Mataloko atau Ulumbu? Kapan tender pengeboran berikutnya dibuka?
7. Apakah pengalaman 10 tahun masih berlaku untuk DPT EPC? Berapa nilai dan jumlah kontrak minimalnya?
8. Berapa peringkat CSMS minimal untuk paket EPC dan pengeboran?
9. Apakah pernyataan "tidak dipungut biaya" juga berlaku untuk VMS umum, di luar DPT Tanah?
10. Kapan jendela DPT EPC berikutnya dibuka?

## Kesimpulan

Riset ini tidak menjawab pertanyaan inti dengan dasar yang kuat. Persyaratan VMS khusus untuk EPC asing belum terkonfirmasi. Yang ada hanya alur umum dari pengadaan tanah. Dua angka yang paling menentukan, yaitu batas kepemilikan asing dan modal PT PMA, bertentangan antarsumber. Keduanya harus dicek sebelum ada keputusan struktur badan usaha.

Untuk pengeboran Mataloko, sumber terakhir berasal dari Juli 2026. Setelah itu tidak ada pengumuman pemenang atau kontrak yang ditemukan. Peluang bagi perusahaan China kemungkinan ada lewat subkontrak atau kemitraan dengan operator rig Indonesia **[ASUMSI]**. Jalur itu belum terbukti dari sumber mana pun.
