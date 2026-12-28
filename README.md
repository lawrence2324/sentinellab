# SentinelLab

An interactive, self-contained cybersecurity training web app built as a single static HTML file (`index.html`). All labs execute safely in an isolated client-side simulation—no backend, real credentials, or external API calls are required.

Progress, XP, streaks, lab completions, and badges persist automatically in browser `localStorage`, and the interface adapts to light and dark system themes via CSS custom properties.

## Modules

- **Overview Hub** — Overall mastery ring, rank progression (`Recruit` → `Security Architect`), domain breakdown, daily security check question, badges, and progress reset.
- **Phishing Inbox Inspector** — 6 realistic email scenarios (lookalike payroll lure, BEC gift-card scam, homoglyph vendor wire fraud, spoofed MFA reset attachment, and legitimate emails). Inspect `SPF`/`DKIM`/`DMARC` headers, hover/tap links to reveal true destinations, flag suspicious phrases, and classify each message.
- **Password & Auth Forge** — Live password entropy analyzer (with leet-speak, dictionary, year, repeated-char, and keyboard-walk detection), crack-time estimates across 4 attack models, Diceware passphrase generator, and a 4-scenario MFA resistance challenge (`SIM swap`, `AiTM proxy`, `MFA fatigue`, `credential stuffing`).
- **OWASP Top 10 Sandbox** — Safe exploit-and-fix simulations:
  - SQL Injection (`A03:2021`) with live query preview & parameterized query fix
  - Reflected XSS (`A03:2021`) with simulated DOM output & `textContent` encoding fix
  - Broken Access Control / IDOR (`A01:2021`) invoice API inspector & ownership check fix
  - Code Audit (`A02`/`A05`) spotting hardcoded secrets, debug stack traces, and unsalted `MD5`
- **SIEM Log Triage (`Operation Nightfall`)** — Filterable log console (`AUTH`, `HTTP`, `DNS`, `EDR`) to flag 5 malicious IOCs plus a 5-step incident containment ordering challenge.
- **Cyber Readiness Assessment** — 12 scenario-based questions across 5 domains with explanations, domain score breakdown, and review mode.
- **Security Playbook** — Searchable quick-reference cheat sheet covering OWASP fixes, HTTP security headers, cookie hardening, KDF/MFA baselines, PICERL, and high-risk ports.

## Run Locally

Open `index.html` directly in any modern browser, or serve it with a static server:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## Deploy with GitHub Pages

1. Go to **Settings → Pages** in this repository.
2. Under **Source**, choose **Deploy from a branch**, select `main` and `/ (root)`, and click **Save**.
   *(Note: GitHub Pages for private repositories requires a GitHub Pro/Team/Enterprise plan; switch the repo visibility to Public if you want free GitHub Pages hosting.)*

## Safety Note

All attack payloads (SQLi, XSS, IDOR, phishing links, and SIEM logs) are strictly simulated in memory for defensive education. No real network requests or code execution occur.
