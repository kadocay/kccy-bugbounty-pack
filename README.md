# kccy-bugbounty-pack

## What is this

One complete bug bounty pack for a solo hunter: 4 skill bundles + 2
methodology references + 10 security tools, merged into a single repo. Built
for [kadocay](https://github.com/kadocay) — used by 2 separate agents
(Agent 1: recon + PoC, Agent 2: independent validator) so no invalid report
reaches a vendor.

### ⚠️ Credits — read first

**All skills, tools, and references in this pack are other people's work
(their original authors) — NOT kadocay's work.** This repo only **curates
and bundles** their work in one place. Kadocay's original contribution
here is only: the curation + the 2-agent workflow (`SKILL.md`,
`VALIDATOR.md`) + documentation. Full author list + upstream links are in
[`SOURCES.md`](SOURCES.md) — do not claim the contents of `sources/` as
your own.

### Contents

| Component | Source | Stars | Purpose |
|---|---|---|---|
| Claude-BugHunter | elementalsouls/Claude-BugHunter | 30.2K ★ | 85 skills + 16 commands; curated from 681 HackerOne reports, 24 vuln classes |
| security-audit-skill | cloudflare/security-audit-skill | 81.2K ★ | Cloudflare audit skill: recon, web/auth, attack classes, validation + reporting |
| Agentic-Bug-Hunter | awarexone/Agentic-Bug-Hunter | 6.1K ★ | Bug chaining, report writing, GraphQL/MCP/LLM audits |
| bug-bounty-hunting-prompts | mdpsec/bug-bounty-hunting-prompts | 954 ★ | Phase 00–10 prompts: recon → triage → validation → duplicate-check |
| PayloadsAllTheThings | swisskyrepo/PayloadsAllTheThings | 83.1K ★ | Payloads + bypasses per vuln class (technique reference) |
| HackTricks | HackTricks-wiki/hacktricks | 12.8K ★ | Hacking techniques wiki (technique reference) |
| nuclei-templates | projectdiscovery/nuclei-templates | 13.4K ★ | 11,000+ detection templates for nuclei |
| subfinder | projectdiscovery/subfinder | 14.9K ★ | Passive subdomain enumeration |
| httpx | projectdiscovery/httpx | — | Live-host probing + fingerprinting |
| katana | projectdiscovery/katana | — | Endpoint crawler (incl. SPA/JS) |
| nuclei | projectdiscovery/nuclei | 33.4K ★ | Template scanner for CVEs/misconfigs |
| ffuf | ffuf/ffuf | 17.1K ★ | Path/parameter/virtual-host fuzzer |
| dirsearch | maurosoria/dirsearch | 15.1K ★ | Web directory brute-forcer |
| sqlmap | sqlmapproject/sqlmap | — | SQL injection detection + exploitation |
| interactsh-client | projectdiscovery/interactsh | — | OOB server for blind bugs (SSRF, XXE, etc.) |
| dnsx / naabu / tlsx / notify | projectdiscovery | — | DNS, port scan, TLS, notifications |

### Install

Prerequisites: `git`, Go ≥ 1.22, Python ≥ 3.10.

```bash
# 1. Clone this repo
git clone https://github.com/kadocay/kccy-bugbounty-pack.git
cd kccy-bugbounty-pack

# 2. Install Go tools via pdtm (or one by one, see below)
go install github.com/projectdiscovery/pdtm/cmd/pdtm@latest
pdtm -i subfinder,httpx,katana,nuclei,dnsx,naabu,tlsx,notify

# ffuf + interactsh are not in pdtm's list — install manually:
go install github.com/ffuf/ffuf/v2@latest
go install github.com/projectdiscovery/interactsh/cmd/interactsh-client@latest

# 3. Install Python tools
python3 -m venv venv && source venv/bin/activate
pip install sqlmap dirsearch

# 4. Update nuclei templates
nuclei -update-templates
```

### Usage

End-to-end example (replace `target.com` with a domain that is **in scope
for the program** — never scan out-of-scope targets):

```bash
# Passive recon: gather subdomains
subfinder -d target.com -o subdomains.txt

# Probing: which hosts are live + tech stack
httpx -l subdomains.txt -title -tech-detect -status-code -rl 50 -o live.txt

# Crawl: collect endpoints
katana -u https://target.com -rl 50 -o urls.txt

# Template scan (low rate, follow program rules!)
nuclei -l live.txt -rl 50 -o nuclei-out.txt

# Fuzz directories/parameters
ffuf -u https://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -rate 50
dirsearch -u https://target.com -e php,html,js

# Per vuln class
sqlmap -u "https://target.com/?id=1" --batch --level 1

# OOB for blind bugs — run first, use its URL in payloads
interactsh-client -o oob.txt
```

**Then:** manually test every scan candidate → build a reproducible PoC +
log + state-diff (Agent 1) → independent validation (Agent 2, see
`VALIDATOR.md`) → draft report → kadocay decides whether to submit.

### How it works

```
pre-write gate ──> recon ──> scan ──> candidate ──> PoC (Agent 1)
     (scope, duplicates,                          │
      safe testing, re-verification)               ▼
                                        VALIDATION (Agent 2)
                                              │
                        VALID + gate passed ────┴──> draft report
                                                        │
                                              kadocay decides
                                              submit / not
```

**Why each step exists:**

1. **Pre-write gate** — before drafting a report: check scope/rules,
   duplicates/known issues, safe testing, re-verification. Prevents reports
   that get instantly rejected or duplicated.
2. **Recon** — map the attack surface before testing; without it, testing
   is blind and wastes requests.
3. **Scan** — automation only produces *candidates*, not findings. Scanners
   don't understand business context.
4. **PoC + state-diff** — evidence that can be re-run. A status code alone
   is not evidence; a change of state (balance, role, data) is.
5. **Independent validation (Agent 2)** — Agent 1 must not grade its own
   work. Agent 2 reproduces from scratch; if it can't reproduce → FAIL.
   This is what stops invalid reports from damaging reputation.
6. **Submit decision by kadocay** — only the human account owner can judge
   real-world risk + impact, and bounty programs close raw AI-generated
   reports.

**2-agent split:**

| | Agent 1 — Recon + PoC | Agent 2 — Validator |
|---|---|---|
| Job | Find targets, recon, scan, build PoC + log + state-diff | Validate from scratch: reproduce PoC, check scope/rules, duplicates, severity + CVSS |
| Output | Candidate + PoC ready for validation | Verdict VALID / FAIL |
| Forbidden | Claiming "proven/valid" | Accepting Agent 1's claims at face value |

Agent 1 → Agent 2 handoff: PoC + logs + raw evidence, **NOT conclusions**.
The word "PROVEN" may only be used after kadocay verifies it himself.

### Rules

- Test **ONLY** in-scope targets for the program, your own accounts, a
  local fork, or testnet. Don't touch other users' data. No DoS. No mass
  brute force.
- **Rate limits are mandatory:** nuclei / httpx / katana default to
  **150 req/sec** — LOWER them per program rules (`-rl 50` or less).
  Aggressive defaults can get you banned.
- Don't submit without the program owner's / kadocay's go-ahead.
- One report = one bug, unless it is a chain explained as a chain.
- Honest severity + CVSS, no exaggeration. Unproven impact must not be
  written as fact.

### Folder structure

```
kccy-bugbounty-pack/
├── SKILL.md            # parent skill (how this pack works)
├── README.md           # this file
├── VALIDATOR.md        # Agent 2 validation checklist
├── TOOLS.md            # tool list + versions + binary paths
├── SOURCES.md          # origin of each source + commit + license
├── .gitignore
└── sources/            # third-party work (see Credits above)
    ├── claude-bughunter/
    ├── security-audit-skill/
    ├── agentic-bug-hunter/
    ├── bug-bounty-hunting-prompts/
    ├── payloadsallthethings/
    ├── hacktricks/
    └── nuclei-templates/
```

### License

MIT — see `LICENSE`. Contents of `sources/` are their original authors'
work and follow their respective upstream licenses (see `SOURCES.md`).

### Disclaimer

This pack is only for lawful security testing: authorized bug bounty
programs, your own systems, or lab environments. Misuse is the user's
responsibility.
