# ifcofishing

OSINT analysis of a real phishing email: from a raw message in the inbox to a full profile of the attack infrastructure.

## TL;DR

A phishing email impersonating **IFCO (Istanbul Fashion Connection)** passed **SPF, DKIM, and DMARC — all three checks** — because it was sent through the legitimate Mailtrap transactional-email account of the real domain. The hostile part was a single injected Russian-language paragraph with a `goo[.]su` shortener resolving to a **1-month-old `.buzz` domain behind Cloudflare**, with a Russian-AS IP in the contacted addresses.

**The lesson:** `authentication: pass` proves the *path* is authorized — it says nothing about the *content*.

| Indicator | Finding |
|-----------|---------|
| Sending path | Legitimate (Mailtrap, AWS IP, redirects to official `mailtrap.io`); OTX: relay domains `mailtrap.live` / `mailtrapsend.com` = 0 pulses |
| Impersonated domain | Genuine 5-year-old domain of İTKİB Fuarcılık A.Ş.; no prior targeting visible (0 OTX pulses, 1 urlscan scan = ours) |
| Injected lure | `Dear Вау! … бонус …` + `https://goo[.]su/WJXe0` |
| Shortener reputation | VirusTotal 6/92 (domain) and 9/93 (URL), community −76, REG.ru, SmokeLoader history (VT + URLhaus 2023); served from a Russian AS |
| Shortener server | `82[.]202[.]170[.]126` (AS29182, JSC Datacenter/webdc[.]ru, Moscow): AbuseIPDB 8 reports, VT 2/92 *Malware*, DDoS-Guard TLS, PHP 8.2.29 |
| Final destination | `dreimbuko[.]buzz` — born ready-made 27 Oct 2026 (reg + TLS + DNS same day), Cloudflare-only passive DNS, **payload never captured by design**: 28/28 scans and VT end at the challenge; the one sandbox that solved it got 302 → google.com |
| Campaign scale | at least **12 `goo[.]su` short codes** feed the same landing with date-stamped `kw=` tags; active since ≥16 Nov 2026 |
| DMARC policy | `p=none` (monitoring only) |

## About this project

I received a phishing email. Instead of just deleting it, I ran a full OSINT investigation following the **F1NDX** methodology: extracted indicators from the headers and body, traced the delivery chain, pivoted on the domains, IPs, and infrastructure — and compiled everything into this report. Every external check in the report links directly to its live result page, so each claim can be reproduced independently.

## Structure

```
├── README.md              <- you are here
├── report.md              <- full email breakdown with IOC and screenshots
├── evidence/              <- the original email saved as evidence
└── screenshots/           <- screenshots of services and check results
```

## How to read

The report in [report.md](report.md) flows from general to specific:

1. **What the email is** — first-glance phishing indicators
2. **Headers** — `Received:` chain tracing, SPF/DKIM/DMARC authentication
3. **IOC** — domains, IPs, URLs, hashes
4. **Recon** — checking the indicators against external services (WHOIS, DNS, VirusTotal, urlscan.io, HybridAnalysis, AbuseIPDB, OTX, Wayback, Shodan, certificate transparency), including the campaign pivot and the sandbox detonation
5. **Attack profile & conclusions** — how the campaign works and how to stay safe
6. **Tools & open leads** — every check links to its live result for reproducibility; what was exhausted and what remains

## Disclaimer

This project is for educational and research purposes only. All actions were performed as an analysis of an email received in my own mailbox. The materials are used to demonstrate OSINT methodology.
