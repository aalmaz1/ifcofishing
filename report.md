# Case study: phishing email breakdown

> **Date received:** 11 December 2026, 16:52 (local) / 08:52:48 GMT
> **Mail provider:** Gmail
> **Attack type:** credential harvesting (suspected) — phishing delivered over **legitimate** transactional-email infrastructure
> **Severity:** medium–high — hostile content delivered through fully authenticated legitimate infrastructure; final redirect target identified (`dreimbuko[.]buzz`), payload page itself not captured (Cloudflare challenge)
> **Evidence:** [ifco-email-print-sujon.pdf](evidence/ifco-email-print-sujon.pdf)

---

## 1. First look at the email

**Sender:** `IFCO <noreply[@]mail.ifco.com.tr>`
**Subject:** `IFCO - Create Your Badge`
**To:** `super.almz2013@gmail.com`

Full body as received (plain-text view):

```text
CREATE YOUR BADGE NOW FOR FAST-TRACK ENTRY

Dear Вау! Ваш уникальный бонус ждёт вас! Посмотрите детали по ссылке
https://goo[.]su/WJXe0,

Your online registration for the IFCO - Istanbul Fashion Connection Apparel &
Fashion Exhibition, which will be held at the Istanbul Expo Center on
February 3-6 2027, has been successful.

Please create your badge to benefit from the advantages of fast entry.

CREATE MY BADGE

IFCO - Istanbul Fashion Connection
```

### Phishing indicators

- [x] **Linguistic inconsistency** — an English marketing email with a Russian lure injected mid-sentence: *"Dear Вау! Ваш уникальный бонус ждёт вас! Посмотрите детали по ссылке https://goo[.]su/WJXe0,"*. The template merges `Dear {name}` with a localized bonus offer — a dynamic injection into the greeting field (mechanism later confirmed: content submitted via an unprotected form, §5/§8).
- [x] **URL shortener** — `https://goo[.]su/WJXe0` hides the final destination. The legitimate part of the template never contains raw shorteners.
- [x] **Urgency / action framing** — "CREATE YOUR BADGE NOW FOR FAST-TRACK ENTRY" pushes the recipient to click without thinking.
- [x] **Context spoofing** — borrows the IFCO brand: a clean, professional layout and the logo loaded from the real `www.ifco.com.tr`. Event details (Istanbul Expo Center, Feb 3–6 2027) match what the real site advertises (verified during the investigation, §4.5).
- [x] **Mixed template** — a single hostile paragraph spliced into an otherwise coherent English HTML template. Combined with the `Feedback-ID` campaign name (§2.3), this initially suggested the campaign template had been modified — an inference later superseded: Mailtrap's investigation found the template left intact, with the hostile content arriving through an unprotected form field (§5, §8).
- [x] **Sender domain check** — verified in §4.1: `ifco.com.tr` is a genuine, 5-year-old domain of İTKİB Fuarcılık A.Ş. The domain is **not** a look-alike; the anomaly is in the content and the sending path.

*Gmail view: remote images blocked by default (the IFCO logo doesn't even load), Gmail's own language-detection banner, and the bilingual splice clearly visible mid-template.*

![Email screenshot](screenshots/email_body.png)

---

## 2. Email headers

<details>
<summary>Full raw headers (click to expand)</summary>

```text
Delivered-To: super.almz2013@gmail.com
Received: by 2002:a05:7000:92a:b0:8e4:7cdc:ed7 with SMTP id jb42csp63307mab; Fri, 11 Dec 2026 00:52:48 -0800 (PST)
X-Received: by 2002:a05:6214:419c:b0:921:6595:a2c6 with SMTP id 6a1803df08f44-923e52d70b1mr24228816d6.21.1796979168593; Fri, 11 Dec 2026 00:52:48 -0800 (PST)
ARC-Seal: i=1; a=rsa-sha256; t=1796979168; cv=none; d=google.com; s=arc-20260327; ...
ARC-Message-Signature: i=1; a=rsa-sha256; c=relaxed/relaxed; d=google.com; s=arc-20260327; ...
ARC-Authentication-Results: i=1; mx.google.com; dkim=pass header.i=@mailtrapsend.com header.s=rwmt2 header.b=yhaK9nIc; dkim=pass header.i=@mail.ifco.com.tr header.s=rwmt2 header.b=blenqISQ; spf=pass (google.com: domain of ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr designates 45.158.83.8 as permitted sender) smtp.mailfrom=ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr; dmarc=pass (p=NONE sp=NONE dis=NONE) header.from=ifco.com.tr
Return-Path: <ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr>
Received: from smtp-83-8.mailtrap.live (smtp-83-8.mailtrap.live. [45.158.83.8]) by mx.google.com with ESMTPS id 6a1803df08f44-923e3f5cc52si15037806d6.265.2026.12.11.00.52.48 for <super.almz2013@gmail.com> (version=TLS1_3 cipher=TLS_AES_256_GCM_SHA384 bits=256/256); Fri, 11 Dec 2026 00:52:48 -0800 (PST)
Received-SPF: pass (google.com: domain of ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr designates 45.158.83.8 as permitted sender) client-ip=45.158.83.8;
Authentication-Results: mx.google.com; dkim=pass header.i=@mailtrapsend.com header.s=rwmt2 header.b=yhaK9nIc; dkim=pass header.i=@mail.ifco.com.tr header.s=rwmt2 header.b=blenqISQ; spf=pass (google.com: domain of ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr designates 45.158.83.8 as permitted sender) smtp.mailfrom=ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr; dmarc=pass (p=NONE sp=NONE dis=NONE) header.from=ifco.com.tr
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; x=1797324768; d=mailtrapsend.com; s=rwmt2; ...
DKIM-Signature: v=1; a=rsa-sha256; c=relaxed/relaxed; x=1797324768; d=mail.ifco.com.tr; s=rwmt2; ...
X-Mailer: Mailtrap/1.0
CFBL-Address: fbl@smtp.mailtrap.live; report=arf
X-Report-Abuse-To: abuse@mailtrap.io
Received: from mail.ifco.com.tr by smtp.mailtrap.live with ESMTPSA 3cd222d5-f540-11f1-bda7-0affe20fdae1; Fri, Dec 11 2026 08:52:48 GMT
Feedback-ID: IFCO_Badge_Verification_EN:1020874:transactional:mailtrap.io
Message-ID: <3d8bf310-f540-11f1-0000-f11143f705dc@mail.ifco.com.tr>
Date: Fri, 11 Dec 2026 08:52:48 +0000
From: "IFCO" <noreply@mail.ifco.com.tr>
Subject: IFCO - Create Your Badge
To: super.almz2013@gmail.com
Content-Type: text/html; charset=UTF-8
```

</details>

### 2.1 Delivery chain (Received)

```
Hop 1:  mail.ifco.com.tr
        → smtp.mailtrap.live (ESMTPSA submission, TLS)
        Fri, 11 Dec 2026 08:52:48 GMT

Hop 2:  smtp-83-8.mailtrap.live [45.158.83.8]
        → mx.google.com (ESMTPS, TLS 1.3)
        Fri, 11 Dec 2026 00:52:48 -0800

Hop 3:  Gmail internal delivery (IPv6, SMTP id jb42csp63307mab)
```

**Analysis:**

- The email did **not** go directly from the sender's mail server to Gmail. It was submitted through **Mailtrap** (`mailtrap.live` / `mailtrapsend.com`) — a legitimate SaaS transactional-email service — from IP **45.158.83.8**.
- The submission hop shows `from mail.ifco.com.tr by smtp.mailtrap.live`: the submission used the SMTP credentials of a Mailtrap account with the domain `mail.ifco.com.tr` configured — per Mailtrap's later investigation those credentials stayed with the organization and were used by its legitimate automated form flow; the attacker only reached the unprotected form (§5, §8).
- Timestamps are consistent across all hops (08:52:48 GMT = 00:52:48 PST); no delivery delay, no queued retries.

### 2.2 Authentication

| Check | Result | What it means |
|-------|--------|---------------|
| SPF | **PASS** | `45.158.83.8` is an authorized sender for `mt86.mail.ifco.com.tr` — the message went *through* pre-existing authorized infrastructure, not a forged envelope |
| DKIM | **PASS** (×2) | Valid signatures for `mailtrapsend.com` **and** `mail.ifco.com.tr`, both selector `rwmt2` — requires the DKIM private key held by the Mailtrap account |
| DMARC | **PASS** but `p=NONE` | Alignment passed, **but the domain enforces no policy** (`p=NONE sp=NONE dis=NONE`) — DMARC is monitoring-only, nothing would reject a failure |
| `Return-Path` | `<ndr-…@mt86.mail.ifco.com.tr>` | Mailtrap bounce/transactional address (`ndr-` prefix, `mt86` = Mailtrap sending host) |
| `Message-ID` | `<3d8bf310-f540-11f1-0000-f11143f705dc@mail.ifco.com.tr>` | UUID matches the Return-Path envelope — generated server-side, consistent with Mailtrap submission |

**Key takeaway:** all checks passed → the hostile content rode an existing, authorized Mailtrap path for `mail.ifco.com.tr`. The headers alone could not show how the content got there (leaked credentials / rogue access / form trigger all fit); Mailtrap's later investigation ruled in the **form trigger** and found no account compromise (§5, §8). *SPF/DKIM/DMARC pass ≠ safe.*

### 2.3 Suspicious fields

- `From:` — `IFCO <noreply[@]mail.ifco.com.tr>` (claimed)
- `X-Mailer: Mailtrap/1.0` — sending client fingerprint
- `Feedback-ID: IFCO_Badge_Verification_EN:1020874:transactional:mailtrap.io` — appears to encode campaign `IFCO_Badge_Verification_EN`, identifier `1020874`, type `transactional`, provider `mailtrap.io` (interpretation of Mailtrap's Feedback-ID format). Consistent with a pre-existing, pre-configured campaign being used for this send
- `X-Report-Abuse-To: abuse@mailtrap.io` — reporting address (see §6)
- Tracking pixel: `https://u4193706817.mailtrapsend.com/op/mxt8K…gif` (1×1) — Mailtrap open-tracking host; the `u4193706817` label *likely* identifies the sending account/subaccount (inference from the hostname pattern)

---

## 3. Indicators of compromise (IOC)

### Domains

| Domain | Purpose | Source |
|--------|---------|--------|
| `mail.ifco.com.tr` | claimed sending domain (DKIM-aligned) | From / Message-ID |
| `mt86.mail.ifco.com.tr` | Mailtrap sending host (envelope sender) | Return-Path |
| `ifco.com.tr` / `www.ifco.com.tr` | impersonated real brand domain; button + logo URLs | From / HTML body |
| `mailtrap.live` (`smtp-83-8.mailtrap.live`, `smtp.mailtrap.live`) | relay infrastructure (legitimate SaaS) | Received / SPF / CFBL |
| `mailtrapsend.com` (`u4193706817.mailtrapsend.com`) | DKIM domain + open-tracking host | DKIM / pixel |
| `mailtrap.io` | Mailtrap platform domain — Feedback-ID provider field, abuse-report address, §4.3 scan target | Feedback-ID / X-Report-Abuse-To |
| `goo[.]su` | URL shortener — **hostile injected link** | HTML body |
| **`dreimbuko[.]buzz`** | **final destination of the injected link** (behind Cloudflare; page content not captured — only the challenge interstitial) | urlscan.io redirect chain |

### IP addresses

| IP | Host | Source |
|----|------|--------|
| `45.158.83.8` | `smtp-83-8.mailtrap.live` (Mailtrap relay) | Received / SPF |
| `188.114.97.3` | `dreimbuko[.]buzz` (CLOUDFLARENET, AS13335 — proxied) | urlscan.io |
| `82[.]202[.]170[.]126` | **`goo[.]su`'s own server** — AS29182 RU-JSCOT JSC OT (Russia). Handled the shortener's redirect hops; cross-referenced: the VT URL report associates `goo[.]su` with this IP, and urlscan contacted it during the redirect chain | urlscan.io / VirusTotal |

### URLs

| URL | Type | Source |
|-----|------|--------|
| `https://goo[.]su/WJXe0` | URL shortener, injected lure link — **primary suspect** | HTML body |
| `goo[.]su/IpJW`, `Pu6LE`, `xUrA6`, `IxmENoK`, `ZrER0`, `fiAnhU`, `i6uEh9v`, `zYbDd`, `N1gvgG`, `QW53tC`, `g0kQ0Z` | 11 more short codes resolving to the **same landing** with different `kw=` tags — related campaign links (see §4.6) | urlscan.io search pivot |
| **`https://dreimbuko[.]buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`** | **effective URL after redirects** — destination of the hostile link; `kw=` looks like a campaign/tracking parameter (interpretation of the name) | urlscan.io |
| `https://www.ifco.com.tr/fair/badge/email/verify?token=sJQXgaBHDfPvv1XpHCzGF8yZCSex9&email=super.almz2013%40gmail.com` | `CREATE MY BADGE` CTA — **verified genuine**: the route exists on the real site (see §4.5). Verification state returned: *failed* (token expired/used) | HTML body / urlscan.io |
| `https://www.ifco.com.tr/assets/images/email/logo_1.png` | logo loaded from real domain | HTML body |
| `https://u4193706817.mailtrapsend.com/op/mxt8K…gif` | 1×1 open-tracking pixel (Mailtrap) | HTML body |

### Other

- Email addresses: `noreply@mail.ifco.com.tr`, `ndr-3d8bf310-f540-11f1-0000-f11143f705dc@mt86.mail.ifco.com.tr`, `fbl@smtp.mailtrap.live`, `abuse@mailtrap.io`
- Identifiers visible in headers: campaign `IFCO_Badge_Verification_EN`, value `1020874` (Feedback-ID), label `u4193706817` (tracking host) — field semantics interpreted from Mailtrap formats, not confirmed against Mailtrap docs
- HybridAnalysis URL-sample hashes: SHA-256 `71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af`, MD5 `92042d47960c3a443c3438121a73a371` (§4.7)
- Attachment hashes: none (no attachment)

---

## 4. Recon on the indicators

### 4.1 WHOIS / domain registration

**Service:** whois (`.tr` registry)
**Result:**

```text
Domain Name: ifco.com.tr
Domain Status: Active
Transfer Status: The domain is LOCKED to transfer.

Registrant:
İTKİB FUARCILIK ANONİM ŞİRKETİ          (hidden on request)

Registrar:
İsimtescil Bilişim Anonim Şirketi, İstanbul, Türkiye (NIC handle: fp39)

Domain Servers:
fattouche.ns.cloudflare.com
faye.ns.cloudflare.com

Created on..............: 2021-Oct-04.
Expires on..............: 2029-Oct-03.
```

**Observations:**

- **Created 2021-10-04** (expires 2029), registrant **İTKİB Fuarcılık A.Ş.** — the real company behind IFCO (Istanbul Fashion Connection); registrar İsimtescil (TR), privacy hidden on request (normal), Active/transfer LOCKED, NS Cloudflare
- **Conclusion:** not spoofing or typosquatting — the domain and its pre-existing Mailtrap authorization are genuine (§2.2, §4.2); the abuse initially appeared to sit at the sending-account level — Mailtrap's later investigation located it at the organization's unprotected contact form instead, with no account compromise found (§5, §8).

### 4.2 DNS records

**Service:** DNS lookup web tool (records for `ifco.com.tr`, apex level)

```text
SOA    fattouche.ns.cloudflare.com dns.cloudflare.com …
NS     fattouche.ns.cloudflare.com / faye.ns.cloudflare.com
A      104.21.23.183 / 172.67.212.187          (Cloudflare proxied)
AAAA   2606:4700:3031::ac43:d4bb / 2606:4700:3035::6815:17b7
MX     aspmx.l.google.com (1), alt1–alt4.aspmx.l.google.com (5/10)
TXT    v=spf1 include:_spf.google.com include:spf.sendi… include:smtp.mailtrap.live ~all
TXT    brevo-code:699de91d876744f4b52b33ba85f796…
TXT    google-site-verification=2f7qpl6Eit27L8SxCSVhZ_NGyYXVI0Y…
```

![DNS](screenshots/dns.png)

**Observations:**

- **SPF explicitly includes `smtp.mailtrap.live`** — the phishing mail's sending path is authorized by the domain owner itself (configuration genuine, predates this message).
- The rest of the stack is a normal corporate/marketing setup: **Google Workspace** (MX), **Cloudflare** (NS/A), **Brevo/Sendinblue** (`brevo-code` TXT — marketing mail), Google site verification.
- **Live lookups of the host-specific records (11 Dec 2026)** confirm the message-derived facts and add detail:
  - `_dmarc.ifco.com.tr` TXT → `v=DMARC1; p=none; rua=mailto:dmarc@smtp-staging.mailtrap.net,mailto=rua@dmarc.brevo.com,mailto=dmarc@ifco.com.tr; pct=100` — the policy is genuinely **`p=none`** (no receiver-side enforcement), and aggregate DMARC reports go to *both* Mailtrap's staging and Brevo — consistent with the multi-ESP brand setup above
  - `mt86.mail.ifco.com.tr` → **CNAME `smtp.mailtrap.live`**, whose published SPF is `v=spf1 ip4:45.158.83.0/24 ip4:5.181.200.0/24 ip4:34.193.89.247 ip4:35.171.128.124 ip4:54.80.69.95 ip4:54.243.84.126 ip4:52.206.72.16 ip4:195.5.115.0/24 ~all` — the phishing sender **`45.158.83.8` sits inside the explicitly listed `45.158.83.0/24`** (Mailtrap's own netblock, §4.3), so SPF passes via a directly authorized range
  - `rwmt2._domainkey.mail.ifco.com.tr` → **CNAME `rwmt2.dkim.smtp.mailtrap.live`** → TXT `v=DKIM1;t=s; p=MIIBIjAN…` — the DKIM key is *hosted on Mailtrap's own domain via CNAME delegation*: the keypair belongs to the ESP's managed setup, so holding only the sending credentials produces valid signatures without any brand-side private key

### 4.3 Reputation checks

| Service | Result | Screenshot |
|---------|--------|------------|
| [VirusTotal — `goo[.]su` (domain)](https://www.virustotal.com/gui/domain/goo.su) | **6/92** engines flagged: Bkav, DNS8, Viettel TI = *Malicious*; Gridinsoft, SafeToOpen, Xcitium = *Phishing*. Community score **−76**, top-10K domain, registrar REG.ru. Last analysis: 11 Dec 2026 | ![VT](screenshots/virustotal.png) |
| VirusTotal — URL report for `goo[.]su/WJXe0` | **9/93** engines: BitDefender, G-Data, LevelBlue, Lionic, SafeToOpen, Xcitium, Gridinsoft = *Phishing*; Bkav, Viettel TI = *Malicious*; Abusix = Clean. Analyzed 11 Dec 2026 18:11 UTC; final URL `dreimbuko[.]buzz` answered **200** at analysis time; tags `blocked-waf`, `external-resources`; associated IP `82.202.170.126` | ![VT URL](screenshots/virustotal_url.png) |
| [VirusTotal crowdsourced context](https://www.virustotal.com/gui/domain/goo.su) | **HIGH** — "Activity related to SMOKELOADER (source: Cluster25, 3 years ago): this domain is used by SMOKELOADER" | ![VT](screenshots/virustotal.png) |
| [urlscan.io — `goo[.]su/WJXe0`](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/) (resolved **without clicking**) | **Redirect chain resolved:** `http://goo[.]su/WJXe0` → 307 → https → 307 → 301 → **`https://dreimbuko[.]buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`** → 307. Scanned 11 Dec 2026 from DE | ![urlscan](screenshots/urlscan.png) |
| urlscan.io — `45.158.83.8` (sending IP) | **Clean / legitimate:** `http://45.158.83.8/` → 307 → 302 → **`https://mailtrap.io/contact-details/`**. IP is `AS14618 AMAZON-AES` (AWS); `mailtrap.io` is a 13-year-old domain owned by **Railsware Products LLC** (US). No malicious classification. **VirusTotal: 0/92**; RDAP network name **`US-MAILTRAP-IO`** — the /24 is Mailtrap's own allocation (registered 2023-08), abuse contact `ACRO42702-RIPE` | ![IP scan](screenshots/ip_45_158_83_8.png) |
| DNS lookup — `ifco.com.tr` | **Legitimate stack confirmed:** SPF includes `smtp.mailtrap.live`; MX → Google Workspace; NS → Cloudflare (see §4.2) | ![DNS](screenshots/dns.png) |
| [VirusTotal — `dreimbuko[.]buzz` (domain)](https://www.virustotal.com/gui/domain/dreimbuko.buzz) | **0/92 clean** — no reputation yet (fresh domain); re-verified 12 Dec, still 0/92 (last analysis 16 h earlier). Registrar **NameSilo, LLC**; passive DNS shows **only Cloudflare IPs since birth** (2026-10-27); 1 subdomain (apex only); 1 SSL cert (first seen 2026-10-27). Details quoted in §4.4 | (VT Details tab — quoted in §4.4) |
| [VirusTotal — `82.202.170.126` (IP, the shortener's server)](https://www.virustotal.com/gui/ip-address/82.202.170.126) | **2/92** engines: BitDefender, G-Data = *Malware*; community score **−3**; tag `self-signed`; reanalyzed 11 Dec 2026. Full breakdown quoted in §4.8 | (VT IP page — quoted in §4.8) |
| [VirusTotal — URL report for the landing `https://dreimbuko[.]buzz/`](https://www.virustotal.com/gui/url/386667897e076ce247fdf4fb344b8fe6d8a0f96fd73fe5921cc4cf11bb289c21) | First submitted **2026-10-28** — one day after the domain was registered; last analysis 2026-11-20. Headline **0/93** ("no malicious"), yet the vendor list shows **alphaMountain.ai = Suspicious, Fortinet = Spam, Gridinsoft = Suspicious**. VT's own fetch **ended at the Cloudflare Turnstile** (final URL = `challenges.cloudflare.com/…/turnstile/…`, body 0 B) — an independent third confirmation of the challenge wall. Categories: "Suspicious, Newly Registered" (alphaMountain.ai), "newly registered websites" (Forcepoint) | (VT URL page) |

**Reading the VirusTotal result:**

- 6/92 on a **top-10K shortener** is normal abuse churn — a low score here does **not** mean safety (verdict kinds in the table are consistent: phishing ×3, malicious ×3).
- Registrar **REG.ru** (Russian) aligns with the Russian-language injection block.
- **SmokeLoader** association (Cluster25, 3 years old) + the URLhaus 2023 entries (§4.8) — the shortener has served malware operators for years.

**Additional reputation & archive checks (11 Dec 2026):**

- [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search?url=https://dreimbuko.buzz/) — **"No unsafe content found"** (page updated 11 Dec 2026): the landing is not yet flagged
- [Cisco Talos](https://talosintelligence.com/reputation_center/lookup?search=dreimbuko.buzz) — Web Reputation **Unknown**, **not** on the Talos block list, no email volume
- [Wayback Machine CDX](https://web.archive.org/cdx/search/cdx?url=dreimbuko.buzz&output=json) — **0 snapshots** of the landing (and 0 of `goo[.]su/WJXe0`): the payload page was never archived — the archive lead is closed
- AbuseIPDB domain check — resolves to Cloudflare's shared proxy (`172.67.155.230`, whitelisted subnet, 0%): no signal is possible for a proxied domain
- PhishTank — the search returned no evidence of a listing; the results were unfiltered, so this is treated as *inconclusive*, not as proof of absence
- **Brand baseline:** [`ifco.com.tr` on urlscan](https://urlscan.io/api/v1/search/?q=page.domain:ifco.com.tr) shows only 1 public scan in 30 days (ours), [0 OTX pulses](https://otx.alienvault.com/api/v1/indicators/domain/ifco.com.tr/general), [VirusTotal domain 0/92](https://www.virustotal.com/gui/domain/ifco.com.tr) (last analysis 15 days before 11 Dec, community 0) — no prior targeting or flagging of the impersonated brand
- [Netcraft site report](https://sitereport.netcraft.com/?url=http://dreimbuko.buzz): **"Date first seen: New"**, site title "Just a moment..." (the challenge itself), Cloudflare netblock, DNSSEC enabled, no SPF/DMARC (the landing sends no mail), client-pull redirect detected — no history, consistent with a 44-day-old domain
- Spamhaus and SURBL — **not listed**: [DBL for the domain](https://dns.google/resolve?name=dreimbuko.buzz.dbl.spamhaus.org&type=A), [ZEN for `45.158.83.8`](https://dns.google/resolve?name=8.83.158.45.zen.spamhaus.org&type=A) and [`82.202.170.126`](https://dns.google/resolve?name=126.170.202.82.zen.spamhaus.org&type=A), [SURBL multi](https://dns.google/resolve?name=dreimbuko.buzz.multi.surbl.org&type=A) — all NXDOMAIN via Google Public DNS; blocklists have not caught up with the fresh domain, the same pattern as GSB/VT 0/92

### 4.4 Live page / infrastructure

**Effective URL:** `https://dreimbuko[.]buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`

Facts from the urlscan.io scan:

- **Domain age: 44 days** as of the scan (urlscan `domainAgeDays: 44`) — registered **27 Oct 2026** (`Creation Date: 2026-10-27T17:09:59Z`, NameSilo registry WHOIS via Cisco Talos), the same day its TLS certs were issued (issuer WE1). A short-lived domain, unlike the 5-year-old impersonated `ifco.com.tr`.
- **Behind Cloudflare** (188.114.97.3 / 172.67.x / IPv6, AS13335, "Ascension Island" GeoIP) — origin IP hidden behind the proxy.
- **Every public scan ends at HTTP 403** (Cloudflare challenge, locale-rotating titles) — all scans through 11 Dec 2026; the detonation that passed it was deflected **302 → google.com** (§4.7). Heaviest scan **251 requests / 14.9 MB** ([example](https://urlscan.io/result/01a264a4-e97b-73de-8179-d00689cd0107/)) still `403` — weight comes from the `goo[.]su` redirect chain, not the landing. [VT URL report](https://www.virustotal.com/gui/url/386667897e076ce247fdf4fb344b8fe6d8a0f96fd73fe5921cc4cf11bb289c21) ends at the **Turnstile endpoint, 0 B**. *Update (12 Dec 2026): for real browsers and generic fetches the challenge no longer appears — they are redirected straight to `google[.]com` (§4.7); automated security scanners still receive the challenge (all 28 scans, §4.6).*
- **The Russian-AS IP is the shortener's server, not the landing's** — `82.202.170.126` (AS29182, RU-JSCOT, JSC OT) is where `goo[.]su` resolved during the redirect chain; cross-referenced by the VT URL report, which associates `goo[.]su` with this IP. The landing itself sits behind Cloudflare. This matches the Russian-language lure and the REG.ru-registered shortener.
- **`kw=1112SUR_INB_NEW_1`** — *looks like* a campaign/keyword tracking parameter (interpretation of the naming convention); suggests victims are tagged by traffic source. Pivot analysis of 28 scans shows a `DDMM`-date pattern across 12 short codes — see §4.6.
- **Scan statistics:** `goo[.]su` scanned 394 times, `dreimbuko[.]buzz` **28 times** (12 Dec 2026; the counter read 22 on 11 Dec) ([live counter](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/)), and urlscan found **14 similar pages on different IPs/domains/ASNs** — a signal that similar pages exist at scale; whether they belong to the *same* campaign is unverified.
- Neither urlscan nor Google Safe Browsing had classified the domain at scan time (fresh domain — reputation may not have caught up yet).

**Registration & passive DNS (VirusTotal domain report):**

```text
Detections:        0/92 — no vendor flagged the domain (last analysis ~11 Dec 2026)
Registrar:         NameSilo, LLC
WHOIS snapshots:   2026-10-27 / 11-03 / 11-15 — registrant handle 3432650ec337c945 stable;
                   2026-11-21 — data withheld
Passive DNS (2):   2026-10-27 → 172.67.155.230, 104.21.81.12 (both CLOUDFLARENET)
SSL:               1 certificate, first seen 2026-10-27,
                   thumbprint ab89c239cae46ea348e05e81fdbe6b10b2e40865
Subdomains:        1 (apex only)
```

**Observations:**

- **Born ready-made:** registration, TLS issuance and first passive-DNS sighting all on **27 Oct 2026**, Cloudflare from day one — **origin IP never observed**; registrant handle stable across 3 WHOIS snapshots (no re-registration during the campaign)
- **0/92 detections**, but category engines already tag it (`new_domain_2m`, "not recommended site", "elevated exposure"; 4 vendors Suspicious/Spam) — the crawl from *unknown* to *flagged* has begun
- **Wildcard TLS from birth:** [CertSpotter](https://api.certspotter.com/v1/issuances?domain=dreimbuko.buzz&include_subdomains=true&expand=dns_names) — **5 certs** for `*.dreimbuko[.]buzz` + apex, three issued within ~1 minute on 27 Oct (16:26–16:27 UTC), re-issues 29 Oct / 3 Nov, ~90-day validity, none revoked — the kit anticipated subdomains from day one

![Landing page](screenshots/urlscan.png)

### 4.5 CTA button verification

**Service:** urlscan.io — [scan of the `CREATE MY BADGE` button URL](https://urlscan.io/result/01a26645-7678-7429-9326-290de3f13e64/) (submitted 11 Dec 2026 from KR, scanned from TR)

**Result: the route is genuine.** The URL served the real `www.ifco.com.tr` site (5-year-old domain, Cloudflare, first-ever scan of the domain on urlscan, no classification):

- Real IFCO layout + footer (*"This fair is organized by ITKIB Fairs. © 2026 IFCO, Türkiye"*); verification block returned **"Verification failed"** — expected for a single-use/expired token, not tampering
- No forms in the DOM, no off-domain redirect, nothing malicious in the response

**Conclusion:** the legitimate CTA was kept intact; only the hostile paragraph was injected — the *legitimate campaign was reused with form-submitted content*, not a forgery (consistent with `Feedback-ID`, §2.3; mechanism confirmed in §5, §8).

**Third-party resources contacted by the page** (reviewed, all legitimate — not IOCs): Yandex Metrica (`mc.yandex.ru` / `.com` / `.com.tr`), Brevo/Sendinblue (`sibautomation.com`, `in-automate.brevo.com`), Google stack (Tag Manager, Analytics, DoubleClick, Fonts), jsDelivr, jQuery CDN, Cloudflare Insights, and the site's web agency `webfactory.com.tr`.

### 4.6 Campaign pivot: related short URLs (urlscan search)

**Query:** [`page.domain:dreimbuko[.]buzz`](https://urlscan.io/api/v1/search/?q=page.domain:dreimbuko.buzz) via the urlscan search API ([human-readable search](https://urlscan.io/search/#page.domain:dreimbuko.buzz)) — **28 public scans in 30 days** as of 12 Dec 2026 (`has_more: false`; scans older than 30 days are outside the search window).

The pivot revealed that our link is **one of at least 12 different `goo[.]su` short codes** resolving to the same landing, each carrying a different `kw=` tag:

| Short code | `kw=` tag | First observed |
|------------|-----------|----------------|
| `WJXe0` **(our email)** | `1112SUR_INB_NEW_1` | 11 Dec 2026 |
| `IpJW` | `0712SUR_11_5` | 11 Dec 2026 |
| `Pu6LE` | `2611PER_11_1` | 5 Dec 2026 |
| `xUrA6` | `3011SUR_11_1` | 4 Dec 2026 |
| `IxmENoK` | `2511PER_11_1` | 3 Dec 2026 |
| `ZrER0` | `2311PER_11_1` | 1 Dec 2026 |
| `fiAnhU` | `2411PER_11_1` | 24 Nov 2026 |
| `i6uEh9v` | `2311PER_11_1` | 23 Nov 2026 |
| `zYbDd` | `2111PER_11_1` | 21 Nov 2026 |
| `N1gvgG` | `2011PER_11_5` | 21 Nov 2026 |
| `QW53tC` | `1311GOSU_SUR_1` | 17 Nov 2026 |
| `g0kQ0Z` | `1111GOSU_PER_IA_1` | 16 Nov 2026 |

(plus direct submissions of `dreimbuko[.]buzz/?kw=2011PER_11_1…` and `…/=1611PER_11_1…`)

**Observations:**

- **`kw=` pattern: `DDMM` + type + suffix.** In all 12 observed cases the leading 4 digits read as a date (DDMM) that is **on or before** the scan date — e.g. our `1112` = 11 December, the day the email arrived; `1111` observed on 16 Nov. *Consistent with a link-creation-date tag* (hypothesis — fits every data point, not confirmed against the operators' tooling).
- **Campaign active since at least 16 Nov 2026** (earliest scan inside the 30-day window) and **still active on 12 Dec 2026** — scans of our own short code continue (latest at 10:53 UTC that morning); the domain itself was born **27 Oct 2026** (registry creation date).
- **Type field varies**: `SUR` vs `PER` vs `GOSU` prefixes — different lure/traffic types sharing one landing (interpretation of the naming, unconfirmed).
- **Already on threat intel radar:** two of the short URLs were submitted by the **HybridAnalysis** sandbox (`zYbDd`, `QW53tC`).
- **No scanner has ever seen the payload page** — all 28 scans ended at the Cloudflare 403 challenge.

---

### 4.7 Sandbox detonation: HybridAnalysis

**Service:** HybridAnalysis (CrowdStrike Falcon Sandbox) — [sample 71a00531…](https://www.hybrid-analysis.com/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af), URL analysis of `https://dreimbuko[.]buzz/`, first seen 11 Dec 2026 18:31 UTC

```text
Verdict:          Suspicious — 62/100 (Windows 10 64-bit detonation)
AV:               0/6 malicious, 1 suspicious
URL-sample hashes: SHA-256 71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af
                   MD5     92042d47960c3a443c3438121a73a371
Behavior tags:    new_domain, proximity
Network:          dreimbuko[.]buzz → 104.21.81.12 (Cloudflare); domain also probed via ICMP
```

**The decisive sequence — even a full sandbox did not see the payload:**

1. `GET /` → **403** (`Cf-Mitigated: challenge`)
2. Cloudflare Turnstile runs → **sandbox solves it**, receives `cf_clearance` cookie (favicon then returns 200)
3. `GET /?sw=1280&sh=673&mywar=&lang=en-US` (fingerprinting params: viewport, language) → **302 Found → `Location: https://google.com/`**

**Interpretation:** the Cloudflare challenge is *not* the only barrier. After passing it, the origin itself **deflected the sandbox to google.com**. Two consistent explanations, not distinguishable from this single observation:

- **Traffic cloaking** — the kit fingerprinted the visitor (viewport/lang heuristics, automated Chrome) and served a benign bounce to bots while showing the real payload to human victims
- **Campaign off-switch** — the campaign was paused at that moment (18:32 UTC, ~10 h after our email) and all visitors were redirected away

Either way this **explains the 28/28 failed captures**: scanners die at the challenge, and the one known detonation that passed it was bounced before seeing content. The payload page remains unknown by design.

**Update (12 Dec 2026):** the behavior changed — a manual visit from a real browser (reported by the recipient) and an independent automated fetch from this study *both* now end at `https://www.google.com/` with **no challenge served at all**. The deflection applies to every non-scanner visitor we could observe (real browsers and generic fetches; automated scanners still receive the challenge, §4.6), which strengthens the *campaign off-switch* reading: as of 12 Dec the payload is withdrawn and the domain exists only as a bounce. The payload page itself was never captured.

**Note on the MITRE mapping** (9 tactics / 15 techniques): most entries are generic browser behavior of the sandbox's own `chrome.exe` (mutexes, cookie access, Google API calls). The meaningful, campaign-specific signals are the network-side ones: recently registered domain (relevance 10/10), commonly-abused TLD, suspicious-domain verdict.

---

### 4.8 Shortener infrastructure profile (`goo.su`)

Profile of `goo[.]su` (a shortener the attacker does not own) — urlscan [`page.domain:goo.su`](https://urlscan.io/api/v1/search/?q=page.domain:goo.su) pivot + abuse.ch + OpenPhish:

- **Established commercial service, not attacker infrastructure:** ~9.5 years old (3,473 days per urlscan), protected by **DDoS-Guard** (not Cloudflare), PTR `main[.]goo[.]su`, AS29182, GlobalSign AlphaSSL certificate
- **Shared across unrelated criminal campaigns:** the 100 most recent public urlscan scans of `task.domain:goo[.]su` (8–11 Dec 2026; [2,582 in 30 days](https://urlscan.io/search/#task.domain:goo.su), ~86/day) land on **≥25 distinct final domains** outside our campaign — RU GitHub Pages credential forms (5 hosts, certs issued 28 Nov 2026), KR Naver login clones (3 hosts, one backend IP `198.20.155.208`), Roblox lookalikes, the Spanish Microsoft login behind OpenPhish's `UB3dx`, a ScreenConnect payload drop, a GitLab `.alz` malware file (`0551f6dba697…`), dead 404 redirectors, casino/VPN/trading redirects — plus legitimate destinations (WhatsApp, Telegram, VK, Sway, Google). Most malicious landings share odd TLS issuers `YR1`/`YR2`/`YE1`; **our landing uses Google Trust Services — separate from the shortener's other tenants**. `v2.goo.su` → **`82[.]148[.]227[.]216`** (RIPE: NetCrafters OU, `/24` registered **31 Oct 2026**) — separate infra from the main shortener (`82[.]202[.]170[.]126`, JSC Datacenter)
- **Scope boundary:** enumerating every code the shortener ever minted is not feasible (millions of codes; brute-forcing would be abusive enumeration, not OSINT), and the shortener's own subdomains can't be listed via certificate transparency (crt.sh unreachable) — but what is enumerable was enumerated, and **the campaign itself is fully covered: all 12 known codes resolve to the same landing** (§4.6)
- **The shortener runs its own mail stack:** VT's last-DNS for `goo[.]su` shows **MX `mxa/mxb.eu.mailgun.org`**, SPF `include:spf.unisender.ru` (Russian email service), SOA `goo[.]su[.]mail[.]ru` (Mail.ru DNS), self-hosted `ns1/ns2[.]goo[.]su` — infrastructure consistent with a platform that sends its own bulk mail, matching the AbuseIPDB spam-campaign reports below
- **Documented SmokeLoader drop channel:** [URLhaus lists four `goo[.]su` URLs](https://urlhaus.abuse.ch/browse.php?search=goo.su) from mid-2023, every one tagged `dropped-by-SmokeLoader` — the same malware family as our VirusTotal verdict (§4.3), independently corroborated years before this campaign
- **Still active in community feeds:** a full scan of the [OpenPhish community feed](https://openphish.com/feed.txt) (11 Dec 2026) contains `https://goo[.]su/UB3dx` as active phishing; our exact `goo[.]su/WJXe0` is not listed ([URLhaus search for `dreimbuko[.]buzz`](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) is also empty)
- **Abuse reports:** [AbuseIPDB on `82.202.170.126`](https://www.abuseipdb.com/check/82.202.170.126) — **8 reports / 5 reporters** since 25 Aug 2026, five naming `goo[.]su` (JSC Datacenter, Moscow): spam-in-mail-body campaigns — **the same TTP as our email** — plus malware hosting ([`goo.su/Cv1Tb`](https://www.virustotal.com/gui/file/91cbc6afe22bf075b99157503801d8ef3b785a7344850c0cc2a3cf4922f4928c): 133 MB ZIP lure `Product_Inspection_Report…zip`, **18/59**, embedded `krpt.dll` **31/68**, Yephiler/Ravartar) and credential phishing (Banco Davivienda, Sep 2026). Score **9% "Caution"** = report staleness, not safety
- **Server fingerprint:** [Shodan InternetDB](https://internetdb.shodan.io/82.202.170.126) shows only ports **80/443**, hostname `main[.]goo[.]su`, running **PHP 8.2.29** + Bootstrap 5.3.3 — Shodan associates 17 CVEs with the detected software versions (version-based association, *not* evidence of exploitation)
- **VirusTotal IP verdict:** [2/92 engines](https://www.virustotal.com/gui/ip-address/82.202.170.126) flag the IP *Malware* (BitDefender, G-Data); community score **−3** (5 votes: four −1, one +1; the two public comments are junk). The IP's own TLS certificate is issued by **`O=ddos-guard`** (thumbprint `d4ea61c5…`, valid 2018–2028) — the shortener terminates DDoS-Guard TLS at the IP level, matching urlscan's `server: ddos-guard` header
- **407 files communicate with this IP** (VT "Communicating Files") — the latest wave is Spanish-language invoice malspam (`.svg`/`.eml`: FACTURA, PAGO, COTIZACION lures), mostly with low detection counts — further proof the shortener is rented out across unrelated campaigns
- **Hosting entity & abuse channel (RDAP):** **JSC Datacenter** / `webdc.ru` — network `RU-WEBDC-20031006`, LIR, Nagornoye Shosse 2, Khimki, Moscow region; RIPE abuse role **`AR46749-RIPE`**. Historical whois shows the range previously under SERVER-NET (Irkutsk, `abuse@irkserver.ru`) — a concrete address for abuse reports about the shortener's server
- **Reverse-IP neighbors:** [HackerTarget](https://api.hackertarget.com/reverseiplookup/?q=82.202.170.126) resolves the IP to `goo[.]su` plus `puriva-life.com` — the neighbor has [0 OTX pulses](https://otx.alienvault.com/api/v1/indicators/domain/puriva-life.com/general), 0 urlscan scans, and an unreachable homepage; no evidence ties it to this campaign (unattributed co-host)
- **IP's scan footprint:** urlscan [`page.ip:82.202.170.126`](https://urlscan.io/api/v1/search/?q=page.ip:82.202.170.126) — every scan touching the IP is part of the `goo[.]su` ecosystem (expired codes → localized 404 pages, one `share.google` hop); no other hosted property appears
- Our exact URL has never been scanned by anyone — [search for `page.url:"https://goo.su/WJXe0"` returns 0 results](https://urlscan.io/api/v1/search/?q=page.url%3A%22https%3A%2F%2Fgoo.su%2FWJXe0%22)

**Conclusion:** rented space on a long-lived shared abuse platform — which is why individual codes leave little trace (§4.6).

---

### 4.9 Cross-template second sample (same day)

**Source:** a second phishing email to the same mailbox, received **11 Dec 2026 at 01:18 local** (≈15.5 h before the IFCO sample's 16:52), filed to **Spam** with Gmail's note that *"similar messages were previously recognized as spam"* — evidence of batch sending across templates.

```text
Subject:   Verify Your Ambassador Account Email
From:      Itty Bitty Book <emails@emails.ittybittybook.com>
Template:  "Welcome to the Itty Pal Perks!" + "Verify Email Address" CTA
Injection: Hello Вам передадут 131325 руб. забрать тут: https://goo.su/1D2cv
           (repeated) — same structure as the IFCO sample's greeting line
Fallback:  ittybittybook.com/referrer/verify-email/10011/45a4b747f955b1967aa8cb5eab6b155bc0ab788c
```

![Second sample — Itty Pal Perks email](screenshots/second_sample.png)

**Checks (12 Dec 2026):**

- New short code **`1D2cv`** — [0 urlscan scans](https://urlscan.io/api/v1/search/?q=page.url:%22https://goo.su/1D2cv%22): destination unknown; resolving it would require clicking a live phishing link — out of scope (§8)
- `ittybittybook.com` — [0 urlscan scans](https://urlscan.io/api/v1/search/?q=page.domain:ittybittybook.com); registered **2020-11-16** (Verisign RDAP), registrar GoDaddy (`abuse@godaddy.com`), NS `ns35/36.domaincontrol.com`, SPF `include:secureserver.net`, MX `mail.ittybittybook.com`, A **`44.205.85.193`** = AWS EC2 `AMAZON-IAD` (ARIN, direct — not proxied): a 6-year-old domain on shared hosting — either a real service whose signup flow is abused the same way, or a compromised one; headers not captured (Gmail UI only)

**Why it matters:** the same TTP in a second, unrelated template (`Hello {lure}` vs `Dear {lure}`) — corroborates the form-field-injection vector (§5), which Mailtrap's revised response later confirmed (§8).

---

## 5. Attack profile

- **Goal:** *suspected* credential harvesting — link resolves to `dreimbuko[.]buzz` (§4.3); payload page never captured (challenge + deflection, §4.7), consistent with **cloaking against automated visitors**; exact payload **unconfirmed**
- **Impersonating:** IFCO — Istanbul Fashion Connection (real brand: real domain per WHOIS, real logo loaded from `www.ifco.com.tr`)
- **Delivery mechanism:** the message traveled a **pre-existing, legitimate sending path** — Mailtrap relay (`45.158.83.8`, redirects to the official `mailtrap.io`) authorized by the domain's own SPF/DKIM records, hence all checks passed
- **Payload delivery:** a Russian-language lure paragraph (`Dear Вау! … бонус …`) spliced into an otherwise coherent English campaign template → `goo[.]su` shortener → `dreimbuko[.]buzz`. The original CTA button was left untouched and verified genuine (§4.5)
- **Compromise vector (confirmed — provider investigation, §8):** **form-field injection via unprotected web forms** — Mailtrap's revised abuse response states the attacker submitted the recipient's address *together with the Russian-language text and the shortener link* through the organization's unprotected contact form, and the content was then included in an otherwise legitimate automated email; their review found **no evidence of account compromise**. Corroborated independently by the genuine badge token generated for this exact recipient in the CTA (§4.5) and the same `greeting {lure}` structure in a second email to the same mailbox (§4.9). The earlier alternative — template-level access via leaked credentials or insider access — is not supported by the provider's review
- **Why it works:** recipients (and mail filters) see `authentication: pass` and a real brand's template — the only red flags are the injected paragraph and the shortener
- **Infrastructure signals:** `dreimbuko[.]buzz` — NameSilo, **27 Oct 2026**, Cloudflare from day one; `goo[.]su` — Russian AS (`82.202.170.126`/AS29182), REG.ru, negative community score; **12+ short codes** → same landing with date-stamped `kw=` tags (§4.6) — multi-day campaign, already tracked by sandboxes

---

## 6. Conclusions and recommendations

### What the analysis showed

1. The phishing was **not** a header forgery: SPF, DKIM, and DMARC all passed because the message used a pre-existing, domain-authorized sending path (Mailtrap).
2. The anomaly sits at the **content-injection level** — the hostile paragraph entered an otherwise legitimate, domain-authorized send. Mailtrap's investigation later located it at the organization's unprotected contact form (form-field injection, no account compromise, §5/§8); headers alone could not have shown *how* the content entered the send.
3. The only reliable human-readable signals were **content-level**: a language-inconsistent injected paragraph and a raw URL shortener inside a polished brand template.
4. The landing evades analysis — the challenge stops scanners; the sandbox that passed it was deflected (§4.7).
5. DMARC policy is `p=none` — monitoring only, no enforcement (§4.2).
6. The **shortener** has a documented **SmokeLoader** history — VirusTotal crowdsourced context on the `goo[.]su` domain (Cluster25) and URLhaus's 2023 drop-channel entries (§4.3, §4.8). Our own payload page was never captured, so its family remains unconfirmed (§4.7, §5).

### How to stay safe

- [ ] Never treat `SPF/DKIM/DMARC = pass` as proof an email is legitimate
- [ ] Be suspicious of any language switch inside an otherwise coherent email
- [ ] Do not click shortened URLs; resolve them first (urlscan.io)
- [ ] Report the campaign to **abuse@mailtrap.io** (provided in `X-Report-Abuse-To`) and to the impersonated brand (IFCO)
- [ ] Enable 2FA on your own accounts

---

## 7. Tools and services used

| Service | Why I used it |
|---------|---------------|
| Gmail "Show original" | extracting raw headers + HTML source |
| Manual header analysis | delivery-chain tracing, auth checks, hidden fields (`Feedback-ID`, `X-Mailer`) |
| [urlscan.io](https://urlscan.io/) | visual page scan + safe redirect resolution of `goo[.]su` ([our scan](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/), [button scan](https://urlscan.io/result/01a26645-7678-7429-9326-290de3f13e64/)) |
| urlscan search API | pivots on [`page.domain:dreimbuko[.]buzz`](https://urlscan.io/api/v1/search/?q=page.domain:dreimbuko.buzz) (campaign timeline, 28 scans) and [`page.domain:goo[.]su`](https://urlscan.io/api/v1/search/?q=page.domain:goo.su) (shortener profile: DDoS-Guard, ~9.5-year domain, other lures — §4.8) |
| [HybridAnalysis](https://www.hybrid-analysis.com/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af) | sandbox detonation of the landing URL — challenge solved, then deflected (§4.7) |
| VirusTotal | [domain `goo[.]su`](https://www.virustotal.com/gui/domain/goo.su) (6/92), [domain `dreimbuko.buzz`](https://www.virustotal.com/gui/domain/dreimbuko.buzz) (0/92 headline + 4 non-clean), [IP `82[.]202[.]170[.]126`](https://www.virustotal.com/gui/ip-address/82.202.170.126) (2/92), [IP `45.158.83.8`](https://www.virustotal.com/gui/ip-address/45.158.83.8) (0/92), URL reports (shortener link, landing) — see §4.3 |
| WHOIS / RDAP | domain registration data (`.tr` registry whois; NameSilo WHOIS history via VT) |
| DNS lookup tool | verifying SPF/MX/NS records of the impersonated domain |
| AlienVault OTX API | pulse counts: [`dreimbuko[.]buzz`](https://otx.alienvault.com/api/v1/indicators/domain/dreimbuko.buzz/general) = 0, [`goo[.]su`](https://otx.alienvault.com/api/v1/indicators/domain/goo.su/general) = 50 (known-abused shortener), [`82.202.170.126`](https://otx.alienvault.com/api/v1/indicators/IPv4/82.202.170.126/general) = 0 (RU, AS29182), `mailtrap.live` + `mailtrapsend.com` = 0 (relay domains clean) |
| [URLhaus (HTML browse)](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) | API was down; HTML search: [`dreimbuko[.]buzz`](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) = 0 URLs, [`goo[.]su`](https://urlhaus.abuse.ch/browse.php?search=goo.su) = 4 URLs all tagged `dropped-by-SmokeLoader` (2023) |
| [OpenPhish community feed](https://openphish.com/feed.txt) | full active-phishing feed scan (11 Dec 2026) — landing absent, `goo.su/UB3dx` present |
| [MalwareBazaar](https://bazaar.abuse.ch/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af/) | hash lookup of the HybridAnalysis URL-sample — no records |
| [AbuseIPDB](https://www.abuseipdb.com/check/82.202.170.126) | abuse history of `82.202.170.126` — 8 reports / 5 reporters since Aug 2026, all tied to `goo[.]su`; confidence 9% "Caution" (decaying) |
| [Wayback Machine CDX](https://web.archive.org/cdx/search/cdx?url=dreimbuko.buzz&output=json) | archive check — 0 snapshots of the landing and of `goo[.]su/WJXe0` |
| [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search?url=https://dreimbuko.buzz/) | transparency report — "No unsafe content found" (11 Dec 2026) |
| [Cisco Talos](https://talosintelligence.com/reputation_center/lookup?search=dreimbuko.buzz) | reputation lookup — Unknown, not on the block list |
| [CertSpotter](https://api.certspotter.com/v1/issuances?domain=dreimbuko.buzz&include_subdomains=true&expand=dns_names) | certificate transparency — 5 wildcard certs, 3 issued within the first minute of the domain's life |
| [Shodan InternetDB](https://internetdb.shodan.io/82.202.170.126) | host fingerprint of the shortener's server — ports, PHP version, version-associated CVEs |
| [HackerTarget reverse IP](https://api.hackertarget.com/reverseiplookup/?q=82.202.170.126) | co-hosted domains on `82[.]202[.]170[.]126` |
| [Netcraft](https://sitereport.netcraft.com/?url=http://dreimbuko.buzz) / Spamhaus / SURBL | site report — "Date first seen: New"; blocklist DNS queries (DBL, ZEN ×2 IPs, `multi.surbl`) — **all not listed** (NXDOMAIN) |
| Google exact-match dorking | `"dreimbuko[.]buzz"`, `"IFCO_Badge_Verification_EN"`, `"u4193706817"` — **0 results each** (§8) |

---

## 8. Open leads & further research

**Actions taken:** abuse reports filed from a separate reporter mailbox — `abuse@mailtrap.io` (primary allegation at the time: compromised sending account — later revised to an unprotected-form trigger, see below), `ifas@itkib.org.tr` (brand contact from the official IFCO contact page; the original email PDF attached to both), `abuse@netcrafters.host` (RIPE `AR46749-RIPE`, for `v2[.]goo[.]su` / `82.148.227.216`) — all three confirmed from the sender's Sent folder:

![Abuse reports filed — Sent folder](screenshots/abuse_reports.png)

**Initial response from Mailtrap (12 Dec 2026, 10:10 UTC, helpdesk ref `HS:3542721104-157115`):** the abuse team replied that they reviewed the send, stated it was *not a phishing attempt*, and attributed it to *someone entering the recipient's address into a web form* — the message was sent automatically in response to that submission; no action needed, and they *notified the sender to secure the form*. This explained the delivery trigger but did not address the message content, leaving the injected lure and the redirect chain (§1, §4.3, §4.7) unexplained — recorded as the **initial position**:

![Mailtrap abuse response](screenshots/mailtrap_response.png)

**Post-report DNS verification (12 Dec 2026, ≈3.5 h after filing):** all five brand-side records unchanged — DMARC still `p=none`, apex SPF still `include:smtp.mailtrap.live`, `mt86` still CNAME `smtp.mailtrap.live`, `rwmt2` DKIM still delegated to Mailtrap, MX still Google Workspace — **no domain-side remediation yet**; account-level action (if any) is not observable via DNS.

**Wave-2 escalation (12 Dec 2026):** further reports filed from the same mailbox — **GoDaddy** `abuse@godaddy.com` (the second-sample sending flow, `ittybittybook.com`, §4.9); **Google Safe Browsing** report form for `dreimbuko[.]buzz` (Threat Type *Social Engineering*, Threat Category *Other Phishing*, redirect-chain and evidence links); **NameSilo** `abuse@namesilo.com` (email report with the original email PDF attached — auto-replied with ticket `33184384:175916`, created 2026-12-12T16:57:59Z, directing abuse handling to their web form, which was submitted the same day with the phishing-email screenshot as proof, target `dreimbuko[.]buzz`, the full `kw=` landing URL and evidence links). Not filed in this wave: Cloudflare abuse form, `webdc[.]ru` host abuse, PhishTank, URLhaus.

**Revised response from Mailtrap (17 Dec 2026, 06:23, same thread):** after reviewing the case again, the abuse team **reversed the initial assessment**: the email *did contain a phishing link*; the sending account was *legitimate with no evidence of compromise*; the organization's contact form *was not protected against automated submissions*, and the attacker *submitted the recipient's address along with the Russian-language text and the `goo[.]su` link*, which was then included in an otherwise legitimate automated email. They explain this is why SPF/DKIM passed (the checks validated the sending path, not the form-submitted content), advise not to open the link and — if any personal information or credentials were entered — to *change the affected passwords as a precaution*, state they have asked the sender to protect the form and are *reviewing how to identify this type of abuse more effectively*, and **apologize for the confusion caused by their initial response**. This confirms the form-field-injection vector (§5) and resolves the tension with the injected lure.

![Mailtrap revised response](screenshots/mailtrap_response_v2.png)

**Exhausted (results in §4):** archives (Wayback 0 snapshots), sandboxes (HybridAnalysis: challenge solved then deflected, §4.7), reputation feeds (VirusTotal, Google Safe Browsing, Cisco Talos, OpenPhish, URLhaus, AbuseIPDB, AlienVault OTX, MalwareBazaar), certificate transparency (5 wildcard certs), server fingerprint (Shodan, HackerTarget), brand baseline (urlscan / OTX / VirusTotal all clean), campaign dorking.

**Negative results worth keeping:**

- VirusTotal file lookup of the HybridAnalysis URL-sample hash (SHA-256 `71a00531…`, MD5 `92042d47…`): **no file entity** — the hash is also *not* sha256 of any plain variant of the landing URL (verified locally); the landing **URL entity** does exist and is recorded in §4.3
- Google exact-match dorks: `"dreimbuko[.]buzz"`, [`"IFCO_Badge_Verification_EN"`](https://www.google.com/search?q=%22IFCO_Badge_Verification_EN%22) (Feedback-ID), [`"u4193706817"`](https://www.google.com/search?q=%22u4193706817%22) (tracking host) — all **0 results**: no indexed footprint, no other public reports of this campaign. Bing no relevant hits; DuckDuckGo (HTTP 500) and Mojeek (captcha) blocked
- `goo[.]su/1D2cv` (second sample, §4.9): **0 urlscan scans** — destination unknown; resolving it would require clicking a live phishing link (out of scope)
- **Re-verification (12 Dec 2026):** Google Safe Browsing still "No unsafe content" (page updated 12 Dec); AbuseIPDB unchanged (9% confidence, 8 reports, latest 3 Dec — spam via `smaqty[.]com` linking `goo[.]su`); no PhishTank sightings of our URLs (search did not filter again); CertSpotter shows **no new certificates since 3 Nov** (no infra restart); `dreimbuko[.]buzz` A/NS unchanged (Cloudflare `172.67.155.230` / `104.21.81.12`, NS `millie`+`alfred.ns.cloudflare.com`)
- Tried and failed/inconclusive: SpamCop, archive.ph, GreyNoise (fetch errors); PhishTank search did not filter; FortiGuard web-filter lookup (captcha); IBM X-Force Exchange (login-gated); AlienVault OTX API for `goo[.]su` unreachable in the final sweep (2 attempts — the earlier count of 50 pulses stands; the campaign itself has 0 pulses)

**Boundary:** capturing the live payload would require a real browser from a residential IP against live phishing infrastructure — outside this study's safe methodology (§4.7). Everything enumerable was enumerated.
