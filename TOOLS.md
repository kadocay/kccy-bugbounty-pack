# TOOLS.md — Daftar Tool + Versi + Path

Semua tool diverifikasi 4 Des 2026 (`-h` / `-version` merespons). Jangan
jalankan scan ke target luar dari pack ini tanpa scope program yang sah.

## Lokasi biner (mesin build kadocay)

| Lokasi | Isi |
|---|---|
| `~/.pdtm/go/bin/` | Tool ProjectDiscovery yang di-install via `pdtm` |
| `~/workspace/tools/bin/` | `pdtm`, `ffuf`, `interactsh-client` (go install manual) |
| `~/workspace/tools/venv/bin/` | `sqlmap`, `dirsearch` (Python venv) |
| `~/workspace/tools/go/bin/` | Go toolchain 1.23.4 (untuk install/update tool Go) |

Tambahkan ke PATH sebelum memakai:

```bash
export PATH="$HOME/.pdtm/go/bin:$HOME/workspace/tools/bin:$HOME/workspace/tools/venv/bin:$PATH"
```

## Tool Go (ProjectDiscovery + ffuf)

| Tool | Versi | Path | Verifikasi |
|---|---|---|---|
| pdtm | v0.1.5 | `~/workspace/tools/bin/pdtm` | `pdtm -version` |
| subfinder | v2.17.0 | `~/.pdtm/go/bin/subfinder` | `subfinder -version` |
| httpx | v1.13.0 | `~/.pdtm/go/bin/httpx` | `httpx -version` |
| katana | v1.9.0 | `~/.pdtm/go/bin/katana` | `katana -version` |
| nuclei | v3.11.1 | `~/.pdtm/go/bin/nuclei` | `nuclei -version` |
| dnsx | 1.3.1 | `~/.pdtm/go/bin/dnsx` | `dnsx -version` |
| naabu | 2.8.0 | `~/.pdtm/go/bin/naabu` | `naabu -version` (butuh libpcap untuk scan SYN penuh) |
| tlsx | v1.5.0 | `~/.pdtm/go/bin/tlsx` | `tlsx -version` |
| notify | 1.0.7 | `~/.pdtm/go/bin/notify` | `notify -version` |
| ffuf | 2.1.0-dev | `~/workspace/tools/bin/ffuf` | `ffuf -V` |
| interactsh-client | 1.4.1 | `~/workspace/tools/bin/interactsh-client` | `interactsh-client -version` |

Catatan install:

- `ffuf` dan `interactsh-client` **tidak ada** di daftar `pdtm`
  (`ffuf not found in the list`) — di-install manual via `go install`:
  `go install github.com/ffuf/ffuf/v2@latest` dan
  `go install github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest`.
- `naabu` memperingatkan soal `libpcap-dev` (opsional; tanpa itu, mode
  tertentu tidak jalan). `nmap` opsional, tidak wajib.
- Update semua tool ProjectDiscovery: `pdtm -ua`. Update ffuf /
  interactsh-client: ulangi `go install ...@latest`.

## Tool Python

| Tool | Versi | Path | Verifikasi |
|---|---|---|---|
| sqlmap | 1.10.12 | `~/workspace/tools/venv/bin/sqlmap` | `sqlmap --version` |
| dirsearch | v0.5.0 | `~/workspace/tools/venv/bin/dirsearch` | `dirsearch --version` |

Install ulang: `~/workspace/tools/venv/bin/pip install sqlmap dirsearch`.

## Rantai pemakaian (ringkas)

```
subfinder → httpx → katana → nuclei → ffuf / dirsearch → sqlmap (SQLi)
→ interactsh-client (OOB) → dnsx / naabu / tlsx (infra)
```

**Rate limit wajib:** nuclei / httpx / katana default 150 req/detik.
Turunkan (`-rl 50` atau lebih kecil) sesuai aturan program. ffuf default
tidak ada batas rate — wajib set `-rate`.

## Template nuclei

`sources/nuclei-templates/` (clone shallow, 101 MB, commit `cd16b85`).
Update: `nuclei -update-templates` (mengunduh ke `~/nuclei-templates`).
