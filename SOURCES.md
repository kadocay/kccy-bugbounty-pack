# SOURCES.md — Asal Tiap Sumber

> ATRIBUSI: semua sumber di bawah ini adalah karya author aslinya
> masing-masing — BUKAN karya kadocay. Repo ini hanya mengkurasi +
> menggabungkannya; karya kadocay di sini adalah workflow 2-agent
> (`SKILL.md`, `VALIDATOR.md`). Lisensi tiap sumber mengikuti
> upstream-nya.

Semua sumber di-clone shallow (`--depth 1`) pada 4 Des 2026 dan
ter-push ke repo ini sebagai konten biasa (bukan submodule). Commit SHA
di bawah adalah catatan asal — untuk update, clone ulang dari URL
upstream.

| Komponen | Upstream | Commit (4 Des 2026) | Lisensi |
|---|---|---|---|
| claude-bughunter | https://github.com/elementalsouls/Claude-BugHunter | `6694300` (2026-12-03) | Lihat `sources/claude-bughunter/LICENSE` |
| security-audit-skill | https://github.com/cloudflare/security-audit-skill | `c1c8a8c` (2026-09-14) | Lihat `sources/security-audit-skill/LICENSE` |
| agentic-bug-hunter | https://github.com/awarexone/Agentic-Bug-Hunter | `82f4512` (2026-11-12) | Lihat `sources/agentic-bug-hunter/LICENSE` |
| bug-bounty-hunting-prompts | https://github.com/mdpsec/bug-bounty-hunting-prompts | `5ed4158` (2026-10-03) | Lihat `sources/bug-bounty-hunting-prompts/LICENSE` |
| payloadsallthethings | https://github.com/swisskyrepo/PayloadsAllTheThings | `08ea40e` (2026-10-30) | Lihat repo upstream |
| hacktricks | https://github.com/HackTricks-wiki/hacktricks | `acdcf81` (2026-12-04) | Lihat `sources/hacktricks/src/LICENSE.md` |
| nuclei-templates | https://github.com/projectdiscovery/nuclei-templates | `cd16b85` (2026-12-03) | Lihat repo upstream |

## Ukuran di disk (saat build)

| Komponen | Ukuran |
|---|---|
| hacktricks | 316 MB |
| nuclei-templates | 101 MB |
| payloadsallthethings | 22 MB |
| agentic-bug-hunter | 11 MB |
| claude-bughunter | 8,7 MB |
| bug-bounty-hunting-prompts | 832 KB |
| security-audit-skill | 588 KB |
| **Total `sources/`** | **~458 MB** |

## Dokumen pack ini

`SKILL.md`, `README.md`, `VALIDATOR.md`, `TOOLS.md` ditulis untuk pack ini:
MIT.

## Catatan keamanan (pre-publish)

Sebelum push, materi kunci privat publik yang ikut ter-clone sebagai
payload contoh DIHAPUS dari copy ini (bukan rahasia kadocay — kunci default
publik dari CVE):

- `sources/nuclei-templates/helpers/payloads/cve-2023-34039-keys/` (kunci
  default VMware Aria Operations for Logs)
- `sources/nuclei-templates/helpers/payloads/cve-2024-47575-keys/` (kunci
  default FortiManager `w00t`)
- Blok kunci contoh di
  `sources/hacktricks/src/network-services-pentesting/pentesting-smtp/README.md`
  diganti `[REDACTED]`.

Template nuclei untuk CVE-2023-34039 / CVE-2024-47575 tetap ada, tapi butuh
file kunci upstream — pulihkan dengan `nuclei -update-templates` atau clone
ulang `nuclei-templates` dari upstream. Yang tersisa di repo ini hanyalah
pola regex pendeteksi secret (bukan kunci asli).
