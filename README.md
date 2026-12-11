# ifcofishing

OSINT analysis of a real phishing email: from a raw message in the inbox to a full profile of the attack infrastructure.

## TL;DR

A phishing email impersonating **IFCO (Istanbul Fashion Connection)** passed **SPF, DKIM, and DMARC — all three checks** — because it was sent through the legitimate Mailtrap transactional-email account of the real domain. The hostile part was a single injected Russian-language paragraph with a `goo.su` shortener resolving to a **1-month-old `.buzz` domain behind Cloudflare**, with a Russian-AS IP in the contacted addresses.

**The lesson:** `authentication: pass` proves the *path* is authorized — it says nothing about the *content*.

| Indicator | Finding |
|-----------|---------|
| Sending path | Legitimate (Mailtrap, AWS IP, redirects to official `mailtrap.io`) |
| Impersonated domain | Genuine 5-year-old domain of İTKİB Fuarcılık A.Ş. |
| Injected lure | `Dear Вау! … бонус …` + `https://goo.su/WJXe0` |
| Shortener reputation | VirusTotal 6/92 (domain) and 9/93 (URL), community −76, REG.ru, SmokeLoader history (VT + URLhaus 2023); served from a Russian AS |
| Final destination | `dreimbuko.buzz` — 44 days old, Cloudflare-proxied, payload never captured (403 challenge on all 21 scans) |
| Campaign scale | at least **11 `goo.su` short codes** feed the same landing with date-stamped `kw=` tags; active since ≥16 Nov 2026 |
| DMARC policy | `p=none` (monitoring only) |

## About this project

I received a phishing email. Instead of just deleting it, I ran a full OSINT investigation following the **F1NDX** methodology: extracted indicators from the headers and body, traced the delivery chain, pivoted on the domains, IPs, and infrastructure — and compiled everything into this report.

## Structure

```
├── README.md              <- you are here
├── case_study/
│   └── report.md          <- full email breakdown with IOC and screenshots
├── evidence/              <- the original email saved as evidence
└── screenshots/           <- screenshots of services and check results
```

## How to read

The report in [case_study/report.md](case_study/report.md) flows from general to specific:

1. **What the email is** — first-glance phishing indicators
2. **Headers** — `Received:` chain tracing, SPF/DKIM/DMARC authentication
3. **IOC** — domains, IPs, URLs, addresses
4. **Recon** — checking the indicators against external services (WHOIS, DNS, VirusTotal, urlscan.io)
5. **Attack profile & conclusions** — how the campaign works and how to stay safe

## Disclaimer

This project is for educational and research purposes only. All actions were performed as an analysis of an email received in my own mailbox. The materials are used to demonstrate OSINT methodology.
