# Blueprint Upgrade Premium — HSRC Honda Sinar Rejeki Cicalengka

Tanggal: 22 Des 2026. Level paket: Premium (demo terima-beres). Teh Mira belum deal — tidak ada harga jasa/deal di web.

## Scope
1. Detail unit lengkap: modal spesifikasi contoh, pilihan warna, status + jumlah stok, tombol WA per unit, simulasi kredit existing tetap.
2. Form minat kredit/booking konsultasi: nama, unit, DP, tenor, kota → pesan WA rapi via wa.me/api.whatsapp.com, tanpa backend.
3. Mode owner `?owner=1` (tidak diiklankan di publik): dashboard ringkas, CRUD unit/stok/harga/promo di localStorage, catat lead manual, export CSV stok + lead, print laporan. Data publik default contoh; perubahan owner hanya di browser itu, dijelaskan di dashboard.
4. SEO/meta OG/schema dasar, mobile rapi, aksesibilitas dasar (label, aria, focus, kontras).

## Aturan keras
- Semua motor BARU. Nol km/kilometer, second/bekas, test ride.
- WA admin 085721377783 (perlu konfirmasi Teh Mira, jangan ganti). Satu logo Honda kiri atas. Tanpa foto toko.
- Data unit/harga contoh, ditandai jelas. Jangan karang alamat/jam operasional/testimoni asli/nomor lain. Jam operasional lama di footer dihapus jadi placeholder tanya WA.
- Fitur existing tetap: promo Cash & Kredit, filter budget, favorit, bandingkan, simulasi DP/tenor + WA, FAQ, search/sort.

## Definition of Done
- [ ] Tes lokal: serve + JS jalan tanpa error, fitur kunci (filter, detail, form WA link, owner CRUD/CSV) terverifikasi.
- [ ] Grep bersih: km, kilometer, second, bekas, test ride.
- [ ] Commit + push GitHub.
- [ ] Deploy manual Vercel via connector gitSource (GitHub integration tidak terhubung), status READY.
- [ ] URL live https://honda-sinar-rejeki.vercel.app readback memuat fitur baru.
- [ ] Laporan: fitur, commit, URL, hasil tes, sisa contoh/perlu data Teh Mira.
