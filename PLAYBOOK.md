# PLAYBOOK.md — Consolidated Bug Bounty Playbook

> **Note.** This playbook is written in our own words. It distils the
> third-party reference library bundled in `sources/` into one working
> document. The bundled works remain their authors' property — copyright
> notices are in [`NOTICE.md`](NOTICE.md). What is original here is the
> *selection, ordering and the 2-agent workflow* built for
> [kadocay](https://github.com/kadocay). Where a section needs the full
> detail, it points at `sources/<path>` instead of duplicating thousands
> of lines of templates and payloads.

---

## 0. How to use this playbook

Read top to bottom once, then use it as a checklist during a hunt:

1. **Before touching the target** — §1 (engagement mode) and §2 (pre-write gate).
2. **Start of a session** — §3 (pick one goal, one or two vuln classes, one feature).
3. **Recon** — §4, run the tool chain in order, at a safe rate.
4. **Hunting** — §5, work one vuln class at a time with its checklist.
5. **Found something?** — §6 (chain or kill), §7 (build the PoC), §8 (Agent 2 validates).
6. **Reporting** — §9 (templates) and §10 (evidence hygiene).

`templates/`, `payloads/` and `wiki/` are the
**reference library** — this playbook tells you *when* and *why* to reach
for them, not their full contents.

---

## 1. Engagement mode — decide this before anything else

The same target produces a different report depending on the engagement
type. Write the mode as the first line of your hunt notes. If you cannot
answer it from the program page, ask once — do not assume.

| Mode | What counts as a finding | What gets rejected |
|---|---|---|
| **Bug bounty** (HackerOne / Bugcrowd / Intigriti / self-hosted VDP) | Impact-demonstrated bugs only — a full chain to harm an attacker can actually cause | Hygiene alone: end-of-life software, permissive CSP, stack traces, info disclosure with no concrete impact, "best practice" violations |
| **Red team** (client engagement) | Hygiene + recon + defensive observations are all deliverables | Nothing — even "no finding here" is a reportable observation |
| **Pentest** (signed scope of work) | Whatever the SoW says — usually hygiene + impact + recon | Anything out of scope |
| **Internal audit** | Findings mapped to a control (PCI / ISO / NIST / GDPR) | Findings with no control mapping |

**Hard rule for this pack:** we hunt in **bug bounty mode** unless stated
otherwise. A scanner hit is not a finding. A finding is a *demonstrated
attack* — a working sequence that causes real harm.

### The five goals — pick one per session

1. **Confidentiality** — read data the attacker should not see.
2. **Integrity** — change data the attacker should not change.
3. **Availability** — disrupt the service (application-level only, never infrastructure DoS).
4. **Account takeover** — control another user's account.
5. **RCE** — run code on the server.

Then pick **one feature and one or two vuln classes** for that session.
Wandering across the whole app with no focus is how sessions end with
nothing.

### Think like the developer's blind spot

- A feature that *has* auth checks means a similar, newer feature probably
  does not — test the sibling first.
- Complex flows (coupon + points + refund, checkout + webhook) hide edge
  cases — that is where business-logic bugs live.
- `/api/v2/user` exists? Try `/api/v1/user` — the old version often has
  weaker checks.
- A control disabled in the UI (greyed-out button, hidden field) is not a
  control at all — send the request directly.

---

## 2. The pre-write gate — run before drafting any report

A report is only drafted after these checks. State explicitly which are
done and which are still outstanding; never present a draft as
submission-ready until all of them pass.

1. **Scope and rules** — the vulnerable asset is in scope, the vuln class
   is not excluded, the program's rate limits and testing rules were
   followed.
2. **Duplicates and known issues** — searched the program's disclosed
   reports, advisories and changelog for the same root cause. A different
   parameter on the same broken check is still a duplicate.
3. **Safe testing** — only your own accounts, your own data, a local fork
   or testnet. No other user's data was read, changed or deleted. No
   denial-of-service testing.
4. **Re-verification** — the PoC was re-run from scratch and still works;
   the effect is not a stale cache, a test artifact, or a one-off error.

### The 7-question gate (one wrong answer kills the finding)

Ask in order. Stop at the first failure — do not keep polishing a dead
finding.

1. **Can an attacker use this right now, step by step?** Write the exact
   request (method, URL, headers, body) and the exact result. If you cannot
   write the request, kill it.
2. **Is the impact on the program's accepted list?** Check the program's
   severity/impact table and its out-of-scope list. If the impact maps to a
   listed exclusion, kill it.
3. **Is the root cause in an in-scope asset?** Production asset, listed
   domain — not staging, not a third-party service the company merely uses.
4. **Is the impact real, not theoretical?** Show the data read, the state
   changed, or the account taken over. Words like "could potentially" are
   not proof — either it does the thing or it does not.
5. **Is it reproducible?** A second run, from a clean state, produces the
   same result. Flaky, one-time behaviour is not a finding.
6. **Is it the root cause, not a symptom?** The same broken check in five
   endpoints is one finding (or one chain), not five reports.
7. **Would a triager understand it in 60 seconds?** If the title and
   summary cannot explain the bug and its harm in one paragraph, the report
   is not ready.

Detail: `sources/hunt-skills/skills/triage-validation/SKILL.md`.

---

## 3. The 2-agent workflow

| | Agent 1 — Recon + PoC | Agent 2 — Validator |
|---|---|---|
| **Job** | Find the target surface, recon, scan, build a reproducible PoC + log + state-diff | Validate from scratch: re-run the PoC, check scope/rules, duplicates, severity + CVSS |
| **Output** | Candidate + PoC ready for validation | Verdict: VALID or FAIL |
| **Forbidden** | Claiming "proven / valid" | Accepting Agent 1's claims at face value |

**Handoff Agent 1 → Agent 2:** the PoC, its run log, raw responses and
the state-diff — **never conclusions**. Agent 2 must be able to reproduce
the result from the raw evidence alone.

**If Agent 2 cannot reproduce it, the finding FAILS.** It is not "needs
more checking" — it is dead. Move on to the next class.

**Final decision stays with kadocay.** Agent 2's VALID verdict means
"ready to draft". Only kadocay decides submit or not, and no agent submits
anything without his explicit go-ahead.

This separation exists for one reason: the agent that found the bug cannot
grade its own work. Independent validation is what keeps invalid reports
from reaching a vendor and damaging reputation. Programs also close
raw AI-generated reports — a human-verified, evidence-backed report is the
only kind that survives triage.

Detail: [`VALIDATOR.md`](VALIDATOR.md),
`sources/audit-skill/skills/security-audit/VALIDATION-AND-REPORTING.md`.

---

## 4. Recon playbook — the tool chain

Run in order. Each step feeds the next. **Rate limits are mandatory:**
`nuclei`, `httpx` and `katana` default to **150 requests/second** — lower
them to `-rl 50` or less, per program rules. `ffuf` has no default rate
cap — always set `-rate`. Aggressive defaults get accounts banned.

```bash
export PATH="$HOME/.pdtm/go/bin:$HOME/workspace/tools/bin:$HOME/workspace/tools/venv/bin:$PATH"
```

### Step 1 — Subdomain enumeration (passive)

```bash
subfinder -d target.com -o subdomains.txt
```

Passive sources only — quiet, no direct traffic to the target. Good for
wide-scope programs. Cross-check with certificate transparency
(`crt.sh`) and the project's own asset lists when available.

### Step 2 — Live-host probing

```bash
httpx -l subdomains.txt -title -tech-detect -status-code -rl 50 -o live.txt
```

Keep title + tech fingerprint + status code in the output. This is your
triage list: dead hosts drop out here, interesting stacks (admin panels,
old frameworks, login pages) get flagged for manual review.

### Step 3 — Crawling

```bash
katana -u https://target.com -rl 50 -o urls.txt
```

Collects endpoints, JS files and parameters — including ones no scanner
would guess. For JS-heavy single-page apps, crawl with the headless mode
and save the JS files: endpoints and IDs often live only in the bundle.

### Step 4 — Template scan (candidates only, never findings)

```bash
nuclei -l live.txt -rl 50 -o nuclei-out.txt
nuclei -update-templates   # keep templates fresh; bundled copy is in sources/templates/
```

A nuclei hit is a **candidate**. It tells you where to look manually.
Read the matched template before believing the result — templates fire on
patterns, not on impact.

### Step 5 — Fuzzing (directories, parameters, vhosts)

```bash
ffuf -u https://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/common.txt -rate 50
dirsearch -u https://target.com -e php,html,js
```

Useful for hidden admin paths, backup files, API versions and debug
endpoints. Filter by response size/status so real differences stand out
from the 404 noise.

### Step 6 — Targeted tools per class

| Need | Tool | Notes |
|---|---|---|
| SQL injection | `sqlmap` | Confirm manually first; `--batch --level 1` for a first pass |
| Blind / out-of-band bugs | `interactsh-client` | Start the listener **before** sending payloads; one unique subdomain per test |
| DNS / ports / TLS | `dnsx`, `naabu`, `tlsx` | Infrastructure context; `naabu` full SYN scan needs libpcap |

### Step 7 — Manual surface map (the step scanners skip)

Before hunting a class, map the feature by hand in the browser/proxy:

- Every form, every state-changing button, every file upload.
- Every ID in a URL, body or header (`user_id`, `order_id`, `org_id`,
  `invoice`, `thread_id`) — these are your IDOR candidates.
- Every place the app fetches a URL you supply (avatars, previews,
  webhooks, imports) — SSRF candidates.
- Every place your input comes back in a response — XSS candidates.
- Auth flows end to end: login, logout, password change, email change,
  2FA, OAuth — session candidates.

A small accurate map beats an exhaustive wildcard inventory. Record it in
the hunt notes; later phases use it to tell tested hypotheses apart from
untested ones.

Detail: `sources/audit-skill/skills/security-audit/RECONNAISSANCE.md`,
`sources/hunt-prompts/phases/phase-00-recon.md`,
[`TOOLS.md`](TOOLS.md).

---

---

## 5. Vuln-class checklists

Work one class at a time. For each candidate, answer three questions:
**what did I test, what did the target do, what state changed?** A
finding without a state change is a suspicion, not a bug.

### 5.1 IDOR / BOLA — broken object-level authorisation

**What to check.** Any endpoint that takes an object identifier owned by a
user: `/api/users/{id}`, `/orders/{order_id}`, `/invoices?id=`,
`/messages/{thread_id}`, `/orgs/{org_id}/members`, GraphQL queries with an
`id` argument. Sequential integers are the softest target; UUIDs that leak
in other responses are next. Multi-tenant SaaS (org/account/business IDs)
pays best because one broken check crosses tenants.

**Test pattern (two accounts, always).**
1. Account A creates an object (order, document, message, invoice).
2. Account B requests the same object by its ID, with B's own session.
3. Change the ID by +1 / -1, swap in IDs seen in other responses, try the
   object ID from a different tenant.
4. Repeat for write actions: update, delete, change role, invite member.

**How to prove.** A response containing **another user's data** (B reads
A's order, including address or payment details) or a **state change on
someone else's object** (B deletes A's document). Screenshot the request
with B's session and the response with A's data — redact A's PII beyond
what proves the impact.

**Common false positives.** A 200 that returns only your own data because
the server ignored the ID and used the session instead; an error message
that echoes the ID back without fetching it; IDs that are actually public
(shared links, public profiles).

Detail: `sources/hunt-skills/skills/hunt-idor/SKILL.md`.

### 5.2 SSRF — server-side request forgery (incl. blind)

**What to check.** Any feature where the server fetches a URL you supply:
link previews, avatar-by-URL, file imports, webhooks, PDF generators,
image proxies, "fetch URL" fields.

**Test pattern.**
1. Point the feature at a URL you control and watch for a hit (DNS or
   HTTP) — that proves the server fetches.
2. Then try internal targets: cloud metadata (`169.254.169.254`),
   `localhost` admin panels, internal service names. Never read real
   internal data beyond proving reachability — one metadata token read is
   enough for the report; do not exfiltrate further.
3. For blind cases, **out-of-band confirmation is mandatory**: start an
   `interactsh-client` listener first, use one unique subdomain per
   parameter, wait 30–120 seconds, then poll. One payload per parameter —
   batching several fields under one payload makes attribution impossible.

**How to prove.** A callback in your listener (DNS lookup or HTTP hit from
the server's IP) tied to exactly one parameter, or a response containing
internal data. The proof must name the parameter — the fix depends on it.

**Common false positives.** The server **echoing your URL in an error
message** ("the web application at http://evil.example.com could not be
found") — that is string formatting, not a fetch. A different status code
for external vs `localhost` URLs — that can come from a URL validator, not
a fetch. A slow response — DNS parsing can be slow without any fetch
happening. Zero callbacks across all tagged parameters means **retract the
claim**, even if the errors look suspicious.

Detail: `sources/hunt-skills/skills/hunt-ssrf/SKILL.md`.

### 5.3 XSS — reflected, stored, DOM

**What to check.** Every place your input is reflected in a response or
stored and shown to another user: search boxes, comments, usernames,
ticket titles, profile fields, error pages, file names.

**Test pattern.**
1. Confirm reflection first: send a unique canary string and check it
   comes back **unescaped**. `<script>` in the response is a signal;
   `&lt;script&gt;` is safe encoding — not a bug.
2. Try contexts in order: inline tag injection, attribute breakout
   (`" onmouseover="...`), URL/`href` context (`javascript:...`).
3. For stored XSS: inject into a field another page renders, then load
   that page and check for the unescaped payload. Stored outranks reflected
   because it fires for every viewer.
4. Use a **unique numeric canary** in the payload (e.g. `alert(90210)`),
   not `alert(1)` — tutorial pages are full of `alert(1)` decoys, and a
   unique number proves the alert is yours.

**How to prove.** The payload string appears in the response with raw,
unescaped angle brackets, in a context a browser would execute. For
stored XSS, the rendering page shows the same.

**Common false positives.** Encoded reflection; reflection inside a JSON
string that is never inserted as HTML; a WAF block page; self-XSS (only
fires for the attacker — needs a separate delivery gadget to matter).

Detail: `sources/hunt-skills/skills/hunt-xss/SKILL.md`,
`sources/payloads/XSS Injection/`, `sources/wiki/src/pentesting-web/xss-cross-site-scripting/`.

### 5.4 SQL injection (and NoSQL)

**What to check.** Search, listing, filter, sort and report endpoints —
anywhere user input plausibly reaches a query. Also GraphQL arguments and
ORM-backed API filters.

**Test pattern.**
1. Send a single quote and watch for a database error or a changed/broken
   response — that is your injection signal.
2. If the endpoint **reflects rows**, prefer UNION: find the column count
   first (increment `ORDER BY` / add NULLs one at a time, up to ~12 — a
   wrong count silently returns nothing and looks like "not vulnerable"),
   then find which columns are reflected with marker values, then read data
   through the reflected positions.
3. If nothing is reflected, use blind boolean extraction last — it costs
   hundreds of requests and the value never appears in a response.
4. NoSQL backends: try operator injection (`$ne`, `$regex`, `$where`) on
   JSON inputs instead of SQL syntax.

**How to prove.** Data from the database (rows, hashes, schema names)
appearing in a response, or a boolean/time behaviour that flips exactly
with the injected condition.

**Common false positives.** A generic 500 on any malformed input (the app
errors on everything); a WAF block; a quote that is stripped, not executed.

Detail: `sources/hunt-skills/skills/hunt-sqli/SKILL.md`,
`sources/hunt-skills/skills/hunt-nosqli/SKILL.md`,
`sources/payloads/SQL Injection/`.

### 5.5 Authentication & session management

**What to check.** Login, logout, password change, email change, 2FA
enrolment and recovery, "remember me", OAuth/OIDC callbacks, SAML
endpoints, password-reset flows, session cookies.

**Test pattern (two sessions, always).**
1. **Logout invalidation:** log in, note the session token, log out, replay
   the old token against a protected endpoint. A 200 with user data means
   the session survives logout.
2. **Password-change rotation:** log in (session A), change the password,
   replay session A. A 200 means the old session was not killed.
3. **Fixation:** take a pre-login session token, log in, compare the token
   before and after. Unchanged means fixation.
4. **Cookie attributes:** missing `Secure` / `HttpOnly` / `SameSite` is a
   note, not a finding on its own — focus on lifecycle invalidation, which
   pays.
5. **Forgot-password:** test token predictability, reuse, and whether the
   reset link leaks in the `Referer` header to third parties.

**How to prove.** A protected-resource 200 with user data using a session
that should have been dead. State-diff: session valid before the lifecycle
event, still valid after it.

**Common false positives.** A session that looks alive but only returns a
generic page; a token that is refreshed rather than invalidated (check the
new token actually differs and the old one is rejected).

Detail: `sources/hunt-skills/skills/hunt-session/SKILL.md`,
`sources/hunt-skills/skills/hunt-auth-bypass/SKILL.md`,
`sources/hunt-skills/skills/hunt-forgot-password/SKILL.md`.

### 5.6 JWT — forgeable tokens

**What to check.** Any `Authorization: Bearer <redacted>` or token cookie
whose first segment decodes to a JSON header (`eyJ...`).

**Test pattern.**
1. Decode the header: note `alg` and `kid`/`jku` if present.
2. Always try `alg:none` first — drop the signature, set the header to
   `none`, edit the payload (your user ID, or `role: admin`). It costs one
   request and catches verifiers that trust the token's own algorithm field.
3. If `alg` is RS256, try key confusion: sign an edited payload with HS256
   using the RSA **public** key as the HMAC secret (the public key is
   public by definition — find it at `/.well-known/jwks.json` or in the JS
   bundle).
4. Try `kid` tricks only after the first two fail: path traversal in `kid`,
   `jku` pointing at a URL you control.

**How to prove.** A forged token that the server accepts for another user
or an admin-only endpoint — a 200 with someone else's data, or an admin
action that succeeds.

**Common false positives.** The server rejecting the token with a clear
signature error (correct behaviour); a token that is accepted but the
server re-checks the user against the session store (then the token is not
the authority).

Detail: `sources/hunt-skills/skills/hunt-jwt-crypto/SKILL.md`,
`sources/payloads/JSON Web Token/`.

### 5.7 CSRF — cross-site request forgery

**What to check.** State-changing actions a browser could be tricked into
making cross-site: email change, password change, social-account linking,
API-key creation, money transfers, settings changes.

**Test pattern.**
1. First check cheaply with a raw HTTP client: replay the state-changing
   request with a spoofed `Origin` / `Referer`. Many apps only do a naive
   string check on the header — if a forged header passes, no attacker page
   is needed to prove it.
2. Check the token properly: remove it, use a wrong one, use another user's
   token, use a token from a different form. Any of those succeeding means
   the token is not enforced.
3. Check `SameSite` on the session cookie and whether the endpoint accepts
   GET for state changes (GraphQL mutations over GET are a classic).
4. Only build a real cross-origin proof page when the app enforces origin
   in a way a spoofed header cannot satisfy.

**How to prove.** The state change lands (email actually changed, account
actually linked) from a request that carries no valid anti-CSRF token, or
from a forged origin. Chain it: CSRF on email change plus a weak reset
flow is account takeover, not just CSRF.

**Common false positives.** A token that is present but the request fails
for another reason (expired session, missing field) — re-run with a fresh
session before concluding. `SameSite=Lax` alone is not a finding without a
working bypass (e.g. a sibling-subdomain gadget or a GET-based action).

Detail: `sources/hunt-skills/skills/hunt-csrf/SKILL.md`.

### 5.8 File upload

**What to check.** Avatar, attachment, import, document and "upload"
endpoints — anything that stores a file and serves it back, or processes
it (images, Office docs, archives).

**Test pattern.** Try, one at a time: double extension (`shell.php.jpg`),
case variants (`.pHp`, `.PHP`), alternate extensions (`.phtml`, `.php5`),
Content-Type mismatch (PHP body with `image/jpeg`), magic-bytes prefix
(`GIF89a` in front of code), SVG/HTML with script for stored XSS,
Office/ZIP files carrying XXE or path traversal (`../../` entries in
archives), filename injection.

**How to prove.** For RCE: the uploaded file executes (command output
returned). For stored XSS: the served file executes script in a victim's
browser. For XXE/traversal: file contents or a callback from the parser.
An upload that is merely *accepted* proves nothing — the file must be
reachable and processed.

**Common false positives.** The file is stored but never served or
executed; the server renames to a random name with a safe extension;
the file is processed by a library that strips active content.

Detail: `sources/hunt-skills/skills/hunt-file-upload/SKILL.md`,
`sources/payloads/Upload Insecure Files/`.

### 5.9 Business logic

**What to check.** Anything where the app trusts client-supplied numbers
or order: checkout totals, quantities, coupons, prices, subscription
tiers, verification steps, refunds, rate limits, multi-step flows.

**Test pattern.**
- **Price/quantity tampering:** negative quantity, zero quantity,
  fractional quantity, price field edited in the request, currency swapped.
- **Coupon/points:** reuse a single-use coupon, stack two coupons, apply a
  coupon twice in parallel (race the requests).
- **Flow skipping:** call `/checkout/success` or the final step directly
  without completing payment/verification; skip 2FA by navigating straight
  to `/dashboard`.
- **Race conditions:** send the same state-changing request many times in
  parallel (redeem, refund, vote, claim) and compare the final state.
- **Mass assignment:** add fields the UI never sends (`role`, `is_admin`,
  `price`, `discount`) to update requests.

**How to prove.** A state-diff with money or entitlement impact: an order
completed below its real price, a subscription unlocked without payment, a
coupon redeemed twice, a verification step bypassed. Record the before/after
totals — the numbers are the proof.

**Common false positives.** The UI shows a tampered price but the server
recalculates at checkout (client-side only — check the final charged
amount); a "bypass" that only works on your own test account's draft state.

Detail: `sources/hunt-skills/skills/hunt-business-logic/SKILL.md`.

### 5.10 API & GraphQL

**What to check.** REST endpoints, GraphQL endpoints (`/graphql`,
`/api/graphql`, `/gql`), API version drift (`/api/v1` vs `/api/v2`),
shadow APIs found in JS bundles, internal/admin GraphQL fields.

**Test pattern.**
- Enumerate the schema (introspection, if enabled) and look for mutations
  and fields the UI never calls — especially admin ones.
- Test object-level authorisation on every query/mutation with an ID
  argument (same two-account method as §5.1).
- Try batching: many queries in one request (rate-limit and cost bypass),
  deeply nested queries (resource exhaustion — test gently, never DoS).
- Try REST/GraphQL disagreement: an action blocked in REST but allowed
  through a GraphQL mutation, or vice versa — especially privilege changes
  that one API still honours after the other revoked them.
- Check field-level authorisation: a field that returns data (email,
  tokens, internal notes) the caller's role should not see.

**How to prove.** Same as IDOR: another tenant's/user's data returned, or
a mutation that changes state you should not be able to change.

**Common false positives.** Introspection enabled but no sensitive fields
exposed (informational at most); a query that returns an error shaped like
data; a deprecated `v1` endpoint that is actually disabled.

Detail: `sources/hunt-skills/skills/hunt-graphql/SKILL.md`,
`sources/hunt-skills/skills/hunt-api-misconfig/SKILL.md`,
`sources/payloads/GraphQL Injection/`.

### 5.11 Quick passes — run these on every target

| Class | One-line check | Proof bar |
|---|---|---|
| Open redirect | `?next=` / `?redirect=` with your domain — does it 302 there? | Needs a trust context (OAuth `redirect_uri`, login flow) to matter |
| CORS | `Origin` of your domain on an authenticated API — is it reflected with `Access-Control-Allow-Credentials: true`? | Reflection + credentials + sensitive data; reflection alone is not enough |
| Clickjacking | Sensitive action page without `X-Frame-Options` / frame-ancestors | Needs a realistic framed-action scenario; alone it is Low at best |
| Race condition | Parallel identical requests on redeem/refund/claim | Final state shows the action applied more times than allowed |
| XXE / SSTI | XML input with an external entity; template syntax (`{{7*7}}`) in rendered fields | File contents returned / callback received / `49` rendered |
| Host header / cache poisoning | `Host` of your domain — does the app generate links/cache with it? | A poisoned response served to another user, or a password-reset link pointing at your host |

---

## 6. Chaining — turning a Low into a payout

A lone low-severity bug rarely earns much. A chain of small issues that
together let an attacker cause real harm is what earns the big payouts.

### The 10-question chain filter

Run this for every candidate finding before spending more than 30 minutes
on it:

1. Cross-user impact? (IDOR family)
2. Cross-tenant impact? (huge multiplier on SaaS)
3. Leaks credentials or tokens? (especially cloud/admin secrets)
4. Pre-auth? (no login needed — removes a whole barrier)
5. Zero-click? (no victim interaction needed)
6. Persistent / stored? (keeps paying after the report)
7. Reaches internal systems or cloud metadata? (SSRF chain)
8. Reads source code or config? (feeds the next bug)
9. Leads to RCE, SQLi or admin? (critical)
10. Mass-exploitable? (every user, not one)

**3+ yes → ready to report** (after validation). **1–2 yes → keep
escalating**: find the connector gadget. **0 yes → kill it and move on.**

### Proven chain shapes (in plain words)

- **Source disclosure → flood.** An exposed `.git` directory, source map
  or public storage bucket hands you the code. Read it, grep for SQL
  strings, command runners, deserialisation, hard-coded secrets, weak JWT
  keys and internal endpoints — then test each one live. One leak becomes
  many findings.
- **Stored XSS + session that never dies.** XSS alone steals a session;
  if the session also survives logout and password change (§5.5), the
  takeover is permanent. That combination is worth far more than either
  part alone.
- **SSRF → cloud credentials → takeover.** A blind SSRF that reaches the
  cloud metadata service returns temporary credentials. Those credentials
  are the chain's second link — show what they can do, not just that they
  exist.
- **IDOR + mass assignment.** Reading another user's object is one bug;
  writing fields the UI never sends (`role`, `is_admin`) on that same
  object is escalation.
- **CSRF → account takeover.** CSRF on email change, plus a password reset
  sent to the new address, is full takeover — report the chain, not the
  CSRF alone.
- **Two APIs disagreeing.** A privilege revoked in the REST API but still
  honoured by a GraphQL mutation (or the reverse) is a persistent-access
  bug — test both sides of every state change.

**30-minute rule:** if a chain idea has not produced a working link in 30
minutes, write down the hypothesis and move on. Come back only with a new
angle.

Detail: `sources/chain-skills/skills/bug-chaining/SKILL.md`.

---

## 7. PoC template — build it so Agent 2 can re-run it

Every finding gets its own folder. If Agent 2 cannot re-run the PoC from
the folder alone, the PoC is incomplete.

```text
findings/<program>-<bug-class>/
├── poc.sh / poc.py          # the exact commands, no manual steps hidden
├── poc.log                  # raw output of a full run
├── state-before.txt         # state BEFORE (balance, role, data, response)
├── state-after.txt          # state AFTER — the diff is the proof
├── evidence/                # screenshots, raw responses (redacted, see §10)
└── notes.md                 # what was tried, what failed, open questions
```

**PoC rules:**
- Copy-paste runnable. No "then log in and click around" without the
  exact request.
- Use two test accounts (attacker + victim) wherever cross-user impact is
  claimed, and name them in the log.
- Record the state-diff, not just a status code. `200 OK` is not proof;
  "balance 100 → 0" or "role user → admin" is.
- Capture screenshots of real output only — never synthesise, mock or
  redraw a result. If a capture fails, note it and retry; do not fake it.
- Clean up after yourself: reverse test transactions where possible, note
  what test data remains.

Detail: `sources/hunt-skills/skills/evidence-hygiene/SKILL.md`.

---

## 8. Report template — kadocay's structure

One report = one bug, unless it is a chain explained as a chain. Impact
first, human tone. **Never write "could potentially" / "may allow"** —
either it does the thing or it does not. If you have not proved it, do not
claim it.

### Title formula

`[Bug type] in [location] allows [impact]`

Good: `IDOR in /api/v1/orders allows any user to read another user's
order history including address`. Bad: `Security issue in API`.

### Body

1. **Summary** — one paragraph: what the bug is, where it is, what an
   attacker gains. A triager must understand it in 60 seconds.
2. **Severity + CVSS + reasoning** — the score, the vector, and *why* in
   plain words. Honest, no exaggeration. Preconditions stated (needs an
   insider account, needs victim interaction, testnet only).
3. **Steps to reproduce** — numbered, copy-paste ready, starting from a
   clean state. Include the two test accounts used.
4. **Proof of concept** — the PoC script/commands + its log + the
   state-diff (before vs after).
5. **Impact** — realistic: who is harmed, how, at what scale. Only what
   was demonstrated.
6. **Remediation** — concrete fix: check ownership server-side on every
   object access, invalidate sessions on logout/password change, deny
   by default — not "improve security".
7. **Additional info** — environment (browser, account type, testnet),
   CWE, OWASP category, references.

### Pre-submit checklist (60 seconds)

- [ ] Title follows the formula, no hype words.
- [ ] Every claim in the report is backed by the PoC log or a screenshot.
- [ ] No "could potentially" / "may allow" anywhere.
- [ ] Severity matches the demonstrated impact, not the imagined one.
- [ ] Scope, duplicates and known issues re-checked today, not last week.
- [ ] Evidence redacted (session cookies, other users' PII — see §10).
- [ ] Submitted only after kadocay's explicit go-ahead.

Detail: `sources/chain-skills/skills/report-writing/SKILL.md`,
`sources/hunt-skills/skills/report-writing/SKILL.md`.

---

## 9. Severity quick guide

| Severity | Typical shape (when demonstrated) |
|---|---|
| Critical | Any-user account takeover with no interaction, RCE, SQLi with data exfiltration, admin auth bypass |
| High | Mass PII exfiltration, privilege escalation, internal SSRF with data access, stored XSS affecting all users |
| Medium | IDOR on specific non-critical user data, XSS on a sensitive page requiring a click, session surviving logout |
| Low | Non-sensitive information disclosure, clickjacking with a working PoC |
| Info | Hygiene with no demonstrated impact — do not submit as a bounty finding |

CVSS is computed from the **demonstrated** impact, not the worst
imaginable one. When in doubt, score lower and let the evidence speak —
triagers downgrade exaggerated reports and remember the reporter.

---

## 10. Evidence hygiene — redact before attaching

Evidence exists to convince a triager. Anything beyond that does not
belong in the report.

| Data | Treatment |
|---|---|
| Your session cookies, OAuth tokens, refresh tokens, API keys | Always redact — even in private platform attachments |
| Other users' PII (names, emails, phones, addresses, faces) | Redact unless it is the impact itself; then show the minimum and mask faces |
| Trace IDs, request IDs, timestamps, your test-account email/UID, GraphQL operation names | Leave visible — they help the triager reproduce |
| Test-account passwords | Acceptable only if rotated immediately after submission so the shown value is dead |

**Practical rules:** capture console output, not the Network tab's Headers
panel (cookies are not echoed there). In a proxy, hide the request body
before screenshotting. In HAR files and terminal transcripts, strip
`Cookie` / `Set-Cookie` / `Authorization` values. Rotate any credential
that appears in evidence right after submitting.

---

## Appendix — where the detail lives

This playbook is the map; the bundled library is the territory.

| Need | Look in |
|---|---|
| Per-class hunting depth (60+ classes) | `sources/hunt-skills/skills/hunt-*/SKILL.md` |
| Audit checklists (recon, web/auth, attack classes, validation) | `sources/audit-skill/skills/security-audit/*.md` |
| Chaining patterns + report writing | `sources/chain-skills/skills/bug-chaining/SKILL.md`, `sources/chain-skills/skills/report-writing/SKILL.md` |
| Phase-by-phase hunt prompts (00–10) | `sources/hunt-prompts/phases/*.md` |
| Payloads + bypasses per vuln class | `sources/payloads/<class>/` |
| Technique wiki (web, network, methodology) | `sources/wiki/src/pentesting-web/`, `sources/wiki/src/network-services-pentesting/`, `sources/wiki/src/generic-methodologies-and-resources/` |
| Detection templates (11,000+) | `sources/templates/` |
| Tool versions, paths, install | [`TOOLS.md`](TOOLS.md) |
| Agent 2 validation checklist | [`VALIDATOR.md`](VALIDATOR.md) |
| Copyright notices for bundled works | [`NOTICE.md`](NOTICE.md) |

**Rules of the pack (one more time):** test only in scope, on your own
accounts, a local fork or testnet. Rate limits are mandatory. One report
is one bug. Severity is honest. Agent 1 finds, Agent 2 validates, kadocay
decides.
