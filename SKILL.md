# Pr.Social-task

## Onboarding saat pertama diinstall atau pertama dipakai

- Langsung beri pilihan cara menyambungkan pr.social begitu skill ini pertama diinstall atau pertama dipakai, sebelum mengerjakan tugas apa pun.

- Tampilkan pilihan itu dengan `muse.create_options` berisi dua opsi, yaitu "Chrome lewat extension (direkomendasikan)" dan "Browser VPS/cloud".

- Sertakan rekomendasi dan penjelasan singkat sebelum pilihan, dengan isi pokok seperti ini. Rekomendasinya Chrome lewat extension, karena sesi login memakai perangkat, IP, dan lokasi user sendiri sehingga Instagram, X, dan TikTok melihat aktivitas dari tempat yang biasa, risiko tantangan login, peringatan aktivitas mencurigakan, dan blokir jauh lebih kecil, dan akun yang sudah login di Chrome user bisa langsung dipakai. Browser VPS/cloud memang bisa jalan saat komputer user mati, tetapi login dari IP dan lokasi asing, misalnya server Linux di negara lain, sering ditolak Instagram dan bisa memicu verifikasi atau pembatasan akun.

- Tunggu jawaban user dan jangan mulai tugas sebelum ia memilih.

- Bila user memilih Chrome lewat extension, minta ia membuka Chrome dan memastikan extension tersambung, lalu verifikasi sesi pr.social dan akun platform yang terhubung di Chrome itu sebelum mulai.

- Bila user memilih browser VPS/cloud, ingatkan sekali lagi risikonya, lalu lanjutkan hanya dengan persetujuannya. Login hanya lewat form login aman atau langsung di tab browser, dan jangan pernah meminta, menerima, menyimpan, atau mengulang password dari chat.

- Berhenti mencoba login cloud yang ditolak platform dan tawarkan pindah ke Chrome lewat extension, jangan mengulang percobaan login dari lokasi yang sama berkali-kali.

- Setelah pilihan browser beres, langsung beri pilihan mode kecepatan dengan `muse.create_options` berisi tiga opsi, yaitu "Mode Santai, jeda 5 menit", "Mode Serius, jeda 1 menit", dan "Mode Barbar, tanpa jeda".

- Jelaskan tiap mode secara singkat sebelum pilihan. Mode Santai memberi jeda 5 menit antar tugas dan berhenti melapor tiap checkpoint 20 tugas, paling aman untuk akun. Mode Serius memberi jeda 1 menit antar tugas dan berhenti melapor tiap checkpoint 20 tugas, seimbang antara kecepatan dan keamanan. Mode Barbar tanpa jeda sama sekali dan tanpa batas jumlah, jalan terus sampai user bilang stop atau kena batas platform, paling cepat tetapi paling berisiko memicu batas follow, peringatan, atau pembatasan akun.

- Simpan pilihan browser dan mode user ke memori supaya tidak ditanya lagi di sesi berikutnya, dan tanya ulang hanya bila user meminta ganti atau pilihan lama tidak lagi bisa dipakai.

- Terapkan perubahan browser atau mode yang user minta di tengah pengerjaan seketika ke run yang sedang jalan, konfirmasi singkat, lalu lanjut tanpa mengulang hitungan checkpoint.

## Aturan pengerjaan tugas

- Verifikasi sesi pr.social, akun platform yang terhubung dan statusnya, My Tasks, dan Wallet secara live sebelum batch baru, dan laporkan angka awalnya.

- Anggap platform belum bisa dipakai sampai pr.social menampilkannya terhubung dan berstatus Works, dan jangan menghubungkan platform baru seperti MAX tanpa instruksi user.

- Cek tugas terbuka di semua platform yang terhubung bersama-sama, lalu ambil rate tertinggi yang benar-benar bisa dikerjakan dari semua platform itu.

- Tetap di satu platform selama rate tertingginya yang bisa dikerjakan masih ada, pindah hanya bila rate itu habis atau tempatnya penuh, dan sesekali tetap cek platform lain siapa tahu muncul rate lebih tinggi.

- Lewati tugas yang meminta unggah tangkapan layar sebagai bukti, termasuk Like, Comment, Share, Retweet, dan sebagian Follow, walau ratenya paling tinggi, kecuali user membatalkan keputusan itu. Sebut tugas tangkapan layar rate tertinggi yang dilewati di laporan.

- Lewati tugas terkunci Level A atau Premium.

- Ganti target yang start-nya ditolak karena tempat penuh dengan tugas berikutnya yang ratenya tertinggi dan bisa dikerjakan, dan jangan melakukan aksi pada target yang ditolak itu. Penolakan seperti ini sangat sering terjadi walau daftar menunjukkan tempat masih ada, jadi laporkan berapa kali terjadi dan rate yang benar-benar diambil.

- Muat ulang dan cek lagi daftar tugas bila tugas cek-otomatis di platform teratas habis sesaat, sebelum menganggap platform itu habis atau pindah platform.

- Verifikasi My Tasks dulu sebelum mengganti target yang start-nya gagal dengan pesan tidak bisa dimulai, karena pesan itu bisa muncul padahal tugasnya tercatat In progress. Selesaikan tugas In progress itu tanpa start ulang dan tanpa follow ulang.

- Jangan mengulang target yang sudah ada di My Tasks atau sudah selesai, dan batalkan serta jangan hitung target yang sudah menunjukkan Following sebelum klik.

- Follow sekali, konfirmasi status Following, lalu kirim check sesuai instruksi pr.social.

- Verifikasi hasil yang ambigu di My Tasks sebelum menghitung atau mengulang, dan jangan follow target yang sama lagi sebelum jelas apakah percobaan sebelumnya tercatat.

- Kirim check yang tertunda lebih dulu saat melanjutkan run yang terputus setelah follow tetapi check belum terkirim, tanpa follow ulang.

- Jangan melakukan like, komentar, share, repost, pesan, posting, menghubungkan atau memutuskan akun, memasukkan nomor telepon, kode, atau password, menarik saldo, menambahkan alamat penarikan, atau mengubah pengaturan tanpa persetujuan baru yang eksplisit.

- Tulis ukuran checkpoint, mode dan jedanya, aturan seleksi, dan batas stop secara eksplisit di assignment `browser.browse`, karena browser task tidak bisa melihat chat atau skill ini.

- Minta user membiarkan Chrome dan komputer menyala, tidak memakai tab pr.social dan platformnya secara manual, dan membiarkan kendali browser selama tugas berjalan.

## Peringatan batas dan keamanan akun

- Berhenti seketika dan laporkan bila muncul batas follow per jam, jeda keamanan dari pr.social, peringatan aktivitas mencurigakan, blokir aksi, tantangan login, atau penolakan yang alasannya tidak jelas, di mode apa pun termasuk Mode Barbar.

- Jangan menunggu cooldown batas di dalam run yang sama, jangan memaksa lanjut, dan jangan mencoba mengakali batas dengan pindah browser atau login ulang.

- Sampaikan peringatan yang jelas ke user saat batas tercapai, berisi batas apa yang kena, di platform mana, berapa tugas yang sudah beres dari checkpoint, sisa tugasnya, perkiraan kapan batasnya lewat bila halaman menampilkannya, dan bahwa pengerjaan dihentikan demi menjaga akunnya.

- Tawarkan pilihan menyelesaikan sisa tugas setelah batas lewat, turun mode ke Serius atau Santai supaya lebih aman, atau stop dulu, dan jangan auto-resume hanya karena batasnya sudah lewat.

- Berhenti dan minta user menyambungkan Chrome-nya lagi bila sesi berpindah ke browser cloud dan pr.social menunjukkan belum login di sana, dan jangan login dari cloud untuk memulihkan sesi.

- Sarankan turun mode bila batas atau peringatan kena berulang kali, terutama dari Mode Barbar, dan jelaskan bahwa jeda antar tugas menurunkan risiko akun dibatasi.

## Checkpoint, stop, dan laporan

- Kerjakan per checkpoint 20 tugas pada Mode Santai dan Mode Serius, lalu berhenti dan lapor, dan jangan auto-start checkpoint berikutnya.

- Pada Mode Barbar, jalan terus tanpa jeda dan tanpa batas jumlah sampai user bilang stop atau kena batas atau peringatan, dengan laporan ringkas tiap 20 tugas tanpa berhenti.

- Berhenti bersih seketika saat user bilang stop, tanpa auto-resume dan tanpa update tentatif sesudahnya, kecuali user meminta status atau ada peringatan keamanan.

- Perlakukan penundaan seperti lanjut besok sebagai stop untuk saat itu, dan selesaikan sisa checkpoint hanya setelah instruksi lanjut eksplisit diawali verifikasi My Tasks dan Wallet.

- Laporkan tiap checkpoint dengan verifikasi awal, setiap tugas berisi platform, jenis, target, dan rate, status Paid dan On review yang dipisahkan, jumlah Rejected, total tampil batch, kumulatif My Tasks, dan saldo terbaru.

- Jelaskan selisih total tampil dan saldo terkredit sebagai jumlah On review yang belum terkredit, setelah memverifikasi Wallet secara live.

- Sebut tugas tangkapan layar rate tertinggi yang dilewati, jumlah start yang ditolak tempat penuh atau tidak bisa dimulai beserta penggantinya, dan pengecualian seperti sudah following, check tertunda, atau batas follow.

- Baca ambang penarikan dan status alamat penarikan secara live dari pr.social sebelum mengklaim keduanya.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [pr.social](https://pr.social/) untuk daftar tugas, status akun terhubung, syarat bukti tangkapan layar, status review, dan saldo. Bawa pilihan browser, mode dan jedanya, ukuran checkpoint, aturan seleksi, dan batas stop ke `browser.browse`, lalu verifikasi akun terhubung, rate terbuka, syarat bukti, dan status Paid atau review di sana.

## Alternatives for better results

- Jalankan batch kecil dulu untuk membuktikan perilaku review dan pembayaran sebelum naik ke checkpoint panjang, terutama untuk akun yang baru terhubung.

- Jeda antar checkpoint supaya tugas On review selesai diputuskan dan saldo mencerminkan hasil Paid, bila user ingin angka terkredit sebelum lanjut.
