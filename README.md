# PR.SOCIAL-AutomationTask-Muse

Skill untuk mengerjakan task otomasi di [pr.social](https://pr.social/) melalui runtime Muse.

Berisi aturan operasional lengkap: onboarding pilihan browser, mode kecepatan, aturan seleksi tugas, penanganan batas platform, checkpoint, dan format laporan.

## Isi

| File | Keterangan |
|---|---|
| `SKILL.md` | Skill utama — aturan onboarding, pengerjaan tugas, batas keamanan, checkpoint & laporan |

## Cakupan aturan

- **Onboarding** — pilihan Chrome lewat extension (direkomendasikan) vs browser VPS/cloud, lalu pilihan mode kecepatan: Santai (jeda 5 menit), Serius (jeda 1 menit), Barbar (tanpa jeda).
- **Seleksi tugas** — cek semua platform terhubung sekaligus, ambil rate tertinggi yang bisa dikerjakan, tetap di satu platform selama rate itu masih ada.
- **Anti double-work** — verifikasi My Tasks sebelum retry, kirim check tertunda tanpa follow ulang, batalkan target yang sudah Following.
- **Batas & keamanan akun** — stop seketika saat kena limit follow, jeda keamanan, challenge login, atau penolakan tanpa alasan jelas.
- **Checkpoint** — 20 tugas per checkpoint, berhenti dan lapor, tanpa auto-start checkpoint berikutnya.
- **Laporan** — verifikasi awal, rincian per tugas, Paid vs On review dipisah, jumlah Rejected, total batch, kumulatif My Tasks, saldo terbaru.

## Kebutuhan runtime

Skill ini ditulis untuk runtime Muse dan memakai tool berikut:

- `muse.create_options` — menampilkan pilihan onboarding
- `muse.connector_search`, `muse.skill_search` — pencarian connector & skill terkait
- `browser.browse` — eksekusi tugas browser (assignment mandiri, tidak bisa melihat chat)

Untuk dipakai di runtime lain, referensi tool di atas perlu di-remap lebih dulu.

## Struktur yang disarankan untuk dipakai ulang

- Tambahkan YAML frontmatter (`name`, `description`) agar skill bisa di-discover otomatis oleh harness.
- Simpan pilihan browser & mode user ke file state (mis. `.prsocial-state.json`) supaya tidak ditanya ulang tiap sesi.
- Selesaikan dua aturan yang saling tumpang tindih: larangan aksi sosial di bagian "Aturan pengerjaan tugas" vs pengecualian tugas tanpa screenshot.
