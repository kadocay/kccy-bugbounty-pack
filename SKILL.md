# bug-bounty-mega-pack

Mega-pack bug bounty: 4 skill bundle + 2 referensi metodologi + 10 tool, digabung
dalam satu skill induk. Dibangun 4 Des 2026 untuk kadocay.

## Model kerja: 2 AGENT TERPISAH (wajib)

Pack ini bekerja dengan **2 agent terpisah**, bukan 1 agent yang mengerjakan
semuanya lalu menilai hasilnya sendiri:

| | Agent 1 — Recon + PoC | Agent 2 — Validator (independen) |
|---|---|---|
| Tugas | Cari target, recon, scan, bangun PoC reproducible + log + state-diff | Validasi hasil Agent 1 **dari nol** |
| Output | Kandidat + PoC + bukti mentah (log, respons, state-diff) | Verdict **VALID** atau **GAGAL** + laporan validasi |
| Dilarang | Mengklaim finding "terbukti/valid" | Menerima klaim Agent 1 mentah-mentah ("katanya terbukti") |

**Aturan pemisah (tidak bisa ditawar):**

- Agent 2 harus membuktikan sendiri dari **bukti mentah** (log, state-diff,
  respons target). Dia menjalankan ulang PoC secara independen.
- Kalau Agent 2 **tidak bisa mereproduksi** PoC, status temuan = **GAGAL**,
  bukan "perlu dicek lagi". False positive **TIDAK BOLEH** lolos.
- Status maksimal dari Agent 1: **"kandidat + PoC siap divalidasi"**.
- Status maksimal dari Agent 2: **VALID** (lolos semua checklist
  `VALIDATOR.md`).
- Kata **"PROVEN" hanya boleh dipakai setelah kadocay sendiri memverifikasi.**
- Keputusan akhir **tetap di kadocay**: setelah Agent 2 menyatakan VALID +
  lolos pre-write gate, kadocay yang putuskan submit atau tidak.
- **Agent tidak submit apa pun tanpa go-ahead eksplisit kadocay.**

**Handoff Agent 1 → Agent 2** (apa yang diserahkan):

- PoC lengkap yang bisa dijalankan ulang (script + perintah + input persis)
- Log mentah hasil eksekusi PoC
- State-diff: keadaan SEBELUM vs SESUDAH (bukan cuma status code)
- Scope + aturan program yang dipakai, dan bukti program masih aktif
- **BUKAN kesimpulan.** Agent 1 tidak menyerahkan "ini terbukti Medium" —
  Agent 2 yang menilai severity + CVSS sendiri.

**Kenapa dipisah (alasan singkat):** program bounty menutup laporan hasil AI
mentah, laporan invalid merusak reputasi hunter, dan hanya validasi independen
yang bisa menangkap false positive sebelum sampai ke vendor.

## Alur kerja (end-to-end)

```
pre-write gate (Agent 2) ──> recon ──> scan ──> kandidat ──> PoC (Agent 1)
        │                                                        │
        │   (scope/rules, duplikat/known issues,                ▼
        │    safe testing, re-verifikasi)              VALIDASI Agent 2
        │                                                        │
        └─────────── VALID + gate lolos ──> draft laporan ──> kadocay putuskan
                                                              submit / tidak
```

1. **Pre-write gate (Agent 2, sebelum draft laporan):** scope + rules program
   dicek, duplikat + known issues dicek, safe testing dipastikan,
   re-verifikasi dilakukan. Nyatakan eksplisit mana yang sudah dicek dan mana
   yang masih outstanding. Jangan tawarkan draft sebagai langkah pertama.
2. **Recon (Agent 1):** subfinder → httpx → katana. Petakan permukaan.
3. **Scan (Agent 1):** nuclei (+ nuclei-templates), ffuf, dirsearch. Cari
   kandidat. Scan otomatis hanya menghasilkan kandidat, bukan finding.
4. **Kandidat → PoC (Agent 1):** untuk tiap kandidat, bangun PoC reproducible
   + log + state-diff. Satu kandidat = satu PoC.
5. **Validasi (Agent 2):** jalankan `VALIDATOR.md` dari nol. Verdict VALID
   atau GAGAL.
6. **Laporan (Agent 1 draft, Agent 2 cek):** 1 laporan = 1 bug, kecuali chain
   yang dijelaskan sebagai chain. Struktur: judul spesifik (tipe + lokasi +
   dampak), ringkasan, severity + CVSS + reasoning jujur tanpa exaggeration,
   langkah reproduksi detail, PoC, dampak realistis, rekomendasi remediasi,
   info tambahan (environment, CWE/OWASP).
7. **Submit:** hanya atas go-ahead eksplisit kadocay.

## Aturan main (mengikat semua agent)

- Test **HANYA** di scope yang diizinkan program, akun sendiri, local fork,
  atau testnet. Jangan sentuh data user lain, jangan DoS, jangan brute force
  massal, jangan pakai akun utama kadocay untuk testing.
- **Rate limit wajib:** nuclei / httpx / katana default **150 req/detik** —
  TURUNKAN sesuai aturan program (`-rate-limit`, `-rl`, `-c` kecil).
  Default tool yang agresif bisa kena ban.
- Severity jujur + CVSS, tanpa exaggeration. Dampak yang tidak terbukti
  jangan ditulis sebagai fakta.
- Jangan pernah mengklaim "sudah di-submit" dari catatan file saja — cek
  record pengiriman yang sebenarnya dulu.
- Jangan simpan kredensial / token / private key di repo ini atau di laporan.

## Peta isi pack

> ATRIBUSI: semua komponen di `sources/` adalah karya orang lain
> (author aslinya, lihat `SOURCES.md`) — BUKAN karya kadocay. Karya
> kadocay di repo ini hanya kurasi + workflow 2-agent (`SKILL.md`,
> `VALIDATOR.md`). Jangan diklaim sebagai hasil sendiri.

### Skill bundle (`sources/`)

| Sub-skill | Lokasi | Isi | Dipakai untuk |
|---|---|---|---|
| Claude-BugHunter | `sources/claude-bughunter/` | 85 skill, 16 command (`recon`, `hunt`, `validate`, `report`, `triage`, `scope`, `surface`, `chain`, `diff`, `intel`, `autopilot`, `web3-audit`...), kurasi 681 laporan HackerOne, 24 kelas vuln | Perintah + skill per kelas vuln (hunt-idor, hunt-ssrf, hunt-jwt-crypto, hunt-business-logic, dst.); `validate` = pola validasi Agent 2 |
| security-audit-skill | `sources/security-audit-skill/skills/security-audit/` | Skill audit Cloudflare: RECONNAISSANCE, WEB-PROTOCOL-AND-AUTH, ATTACK-CLASSES, VALIDATION-AND-REPORTING, HUNTING, + report-schema.json | Checklist audit menyeluruh; VALIDATION-AND-REPORTING = rujukan format laporan + validasi |
| Agentic-Bug-Hunter | `sources/agentic-bug-hunter/` | 20+ skill (`bug-chaining`, `report-writing`, `graphql-audit`, `credential-attack`, `client-reverse`...), `SKILL.md`, `install_tools.sh` | Bug chaining, penulisan laporan, audit GraphQL/MCP/LLM |
| bug-bounty-hunting-prompts | `sources/bug-bounty-hunting-prompts/phases/` | Prompt fase 00–10: recon → access → sweep → closeout → scope → critical → triage → validate/escalate → verify/escalate → independent-escalation → triage-gate → self-duplicate-check | Alur fase per fase; `phase-08a-independent-escalation` + `phase-10-self-duplicate-check` = pola Agent 2 |

### Referensi / metodologi (`sources/`, rujukan saja)

| Referensi | Lokasi | Dipakai untuk |
|---|---|---|
| PayloadsAllTheThings | `sources/payloadsallthethings/` | Payload + bypass per kelas vuln (XSS, SQLi, SSRF, IDOR, dst.). Rujukan teknik — **jangan copy mentah ke laporan**. |
| HackTricks | `sources/hacktricks/src/` | Wiki teknik (`pentesting-web`, `network-services-pentesting`, `generic-methodologies-and-resources`). Rujukan teknik. |
| nuclei-templates | `sources/nuclei-templates/` | 11.000+ template deteksi untuk nuclei (CVE, misconfig, exposed panel). |
| OWASP CheatSheetSeries | (online, tidak di-clone) | Rujukan hardening + checklist per kelas vuln. |

### Tools (biner di `~/workspace/tools/`)

Rantai baku: **subfinder → httpx → katana → nuclei → ffuf/dirsearch →
dalfox/sqlmap (per kelas) → interactsh (OOB)**. Detail + versi + path di
`TOOLS.md`. Ringkas:

| Tahap | Tool | Perintah contoh |
|---|---|---|
| Subdomain pasif | subfinder | `subfinder -d target.com -o subdomains.txt` |
| Live host + fingerprint | httpx | `httpx -l subdomains.txt -title -tech-detect -status-code -rl 50` |
| Crawl endpoint | katana | `katana -u https://target.com -rl 50 -o urls.txt` |
| Scan template | nuclei | `nuclei -l live.txt -t ~/workspace/custom-skills/bug-bounty-mega-pack/sources/nuclei-templates/ -rl 50` |
| Fuzz path/param | ffuf | `ffuf -u https://target.com/FUZZ -w wordlist.txt -rate 50` |
| Direktori | dirsearch | `dirsearch -u https://target.com -e php,html,js` |
| SQLi | sqlmap | `sqlmap -u "https://target.com/?id=1" --batch --level 1` |
| OOB / blind | interactsh-client | `interactsh-client -o oob.txt` (jalankan dulu, pakai URL-nya di payload) |
| DNS / port / TLS | dnsx, naabu, tlsx | `dnsx -l subdomains.txt`; `naabu -host target.com -top-ports 100`; `tlsx -u https://target.com` |
| Notifikasi | notify | `notify -id slack` (opsional) |

**Penting:** semua contoh di atas memakai rate rendah. Sesuaikan dengan aturan
program — kalau program melarang scanning otomatis, JANGAN jalankan nuclei /
ffuf / dirsearch, pakai recon pasif + testing manual saja.

## Struktur folder pack

```
bug-bounty-mega-pack/
├── SKILL.md            # skill induk ini
├── README.md           # README bilingual (ID + EN) — versi repo GitHub
├── VALIDATOR.md        # checklist validasi Agent 2
├── TOOLS.md            # daftar tool + versi + path biner
├── .gitignore
├── SOURCES.md          # asal tiap sumber + commit SHA + lisensi
└── sources/            # clone upstream (bukan submodule)
    ├── claude-bughunter/
    ├── security-audit-skill/
    ├── agentic-bug-hunter/
    ├── bug-bounty-hunting-prompts/
    ├── payloadsallthethings/
    ├── hacktricks/
    └── nuclei-templates/
```

## Lisensi

Isi pack ini mengikuti lisensi masing-masing upstream (lihat `SOURCES.md`).
Dokumen pack ini (SKILL.md, README.md, VALIDATOR.md, TOOLS.md): MIT.
