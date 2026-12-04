# VALIDATOR.md — Checklist Validasi Agent 2

Dokumen ini dipakai oleh **Agent 2 (Validator)**. Agent 2 adalah agent
terpisah dari Agent 1 (Recon + PoC) dan **tidak boleh** menerima klaim Agent 1
mentah-mentah.

## Prinsip

1. **Buktikan sendiri dari bukti mentah.** Agent 2 menjalankan ulang PoC
   dari script + perintah + input yang diserahkan Agent 1, di environment
   sendiri (local fork / testnet / akun sendiri). "Katanya terbukti" = bukan
   bukti.
2. **Kalau tidak bisa direproduksi → GAGAL.** Bukan "perlu dicek lagi".
   False positive tidak boleh lolos ke kadocay apalagi ke vendor.
3. **Severity dinilai sendiri.** Agent 2 menghitung CVSS + dampak dari hasil
   reproduksinya sendiri, bukan menyalin angka Agent 1.
4. **Satu checklist gagal = verdict GAGAL** (kecuali yang ditandai opsional).

## Input yang harus diterima dari Agent 1

Sebelum mulai, pastikan Agent 1 menyerahkan SEMUA ini. Kalau ada yang hilang,
kembalikan ke Agent 1 — jangan validasi dengan tebakan.

- [ ] PoC lengkap: script + perintah persis + input (URL, parameter, header,
      body, akun yang dipakai)
- [ ] Log mentah hasil eksekusi PoC Agent 1
- [ ] State-diff: keadaan SEBELUM vs SESUDAH (database, saldo, role, file,
      respons — bukan cuma status code)
- [ ] Program bounty: nama, URL policy, scope, reward table, cara lapor
- [ ] Klaim Agent 1 (dampak + severity) — dicatat sebagai KLAIM, bukan fakta

## Checklist

### A. Reproduksi PoC (wajib)

- [ ] A1. PoC dijalankan ulang oleh Agent 2 dari nol, dengan input yang sama
      persis seperti yang diserahkan.
- [ ] A2. Hasil reproduksi SAMA dengan yang diklaim Agent 1 (dampak yang sama,
      bukan cuma "request berhasil").
- [ ] A3. PoC dijalankan minimal 2x (ulangi) — hasil konsisten, bukan
      kebetulan / race / data basi.
- [ ] A4. Dampak dibuktikan lewat state-diff nyata (misal: saldo berubah,
      role berubah, data akun lain terbaca, file terhapus), bukan sekadar
      HTTP 200 / pesan error.

### B. Scope + rules program (wajib)

- [ ] B1. Target yang dites MASUK scope policy program (domain / asset /
      fitur tercatat di policy).
- [ ] B2. Cara testing mematuhi rules: akun sendiri / testnet / local fork;
      tidak ada data user lain yang diakses, diubah, atau disimpan.
- [ ] B3. Rate limit program dipatuhi (bukti: perintah yang dipakai memakai
      rate rendah / sesuai aturan).
- [ ] B4. Program masih aktif + reward table masih berlaku (policy dibuka
      dan dibaca, bukan dari ingatan / snippet lama).

### C. Duplikat + known issues (wajib)

- [ ] C1. Cek duplikat: cari laporan / CVE / advisory publik untuk bug yang
      sama di target yang sama.
- [ ] C2. Cek known issues program: halaman policy / repo / SECURITY.md
      — bug ini TIDAK tercantum sebagai known / out of scope / tidak
      diterima.
- [ ] C3. Cek apakah bug ini sudah pernah dilaporkan kadocay sendiri
      (riwayat submission).

### D. Severity jujur + CVSS (wajib)

- [ ] D1. CVSS dihitung ulang oleh Agent 2 dari dampak yang TERBUKTI di
      reproduksi, bukan dari dampak hipotetis ("kalau attacker...").
- [ ] D2. Precondition ditulis jujur (misal: butuh akun insider, butuh
      interaksi korban, hanya di testnet).
- [ ] D3. Tidak ada exaggeration: dampak yang tidak terbukti jangan ditulis
      sebagai fakta. Tulis "tidak terbukti" kalau memang tidak terbukti.
- [ ] D4. Severity akhir (Critical/High/Medium/Low/Info) konsisten dengan
      CVSS + dampak nyata + reward table program.

### E. Dampak nyata (wajib)

- [ ] E1. Siapa yang dirugikan dan bagaimana — dijawab dengan bukti, bukan
      teori.
- [ ] E2. Apakah dampaknya butuh aksi korban / kondisi khusus? Tulis
      eksplisit.
- [ ] E3. Apakah ada jalan yang lebih sederhana untuk mencapai dampak yang
      sama tanpa bug ini? Kalau ya, catat (menurunkan nilai temuan).

### F. Re-verifikasi (wajib)

- [ ] F1. Semua langkah di atas diulang sekali lagi setelah perbaikan /
      koreksi apa pun (tidak ada "sudah dicek kemarin" tanpa bukti baru).
- [ ] F2. Bukti final (log reproduksi Agent 2 + state-diff Agent 2)
      disimpan di folder temuan, terpisah dari bukti Agent 1.

## Verdict

| Hasil | Arti | Langkah berikut |
|---|---|---|
| **VALID** | Semua checklist A–F lolos | Serahkan ke kadocay: ringkasan + bukti Agent 1 + bukti Agent 2 + draft laporan. Kadocay putuskan submit / tidak. |
| **GAGAL** | Ada satu saja checklist wajib gagal / PoC tidak bisa direproduksi | Temuan DITOLAK. Tulis alasan gagalnya (checklist mana, bukti apa). Jangan buat draft laporan. Kembalikan ke Agent 1 hanya kalau ada hipotesis perbaikan yang konkret. |

## Yang TIDAK BOLEH dilakukan Agent 2

- Menerima klaim Agent 1 tanpa reproduksi.
- Mengubah PoC Agent 1 diam-diam supaya "lolos" (kalau PoC harus diubah,
  itu temuan baru — ulangi dari Agent 1).
- Menulis / mengirim laporan ke vendor.
- Memakai kata "PROVEN" — kata itu hanya untuk kadocay setelah dia
  memverifikasi sendiri.
