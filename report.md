# Case study: phishing email breakdown

> **Date received:** 11 December 2026, 16:52 (local) / 08:52:48 GMT
> **Mail provider:** Gmail
> **Attack type:** credential harvesting (suspected) — phishing delivered over **legitimate** transactional-email infrastructure
> **Severity:** medium–high — hostile content delivered through fully authenticated legitimate infrastructure; final redirect target identified (`dreimbuko.buzz`), payload page itself not captured (Cloudflare challenge)
> **Evidence:** [ifco-email-print.pdf](evidence/ifco-email-print.pdf)

---

## 1. First look at the email

**Sender:** `IFCO <noreply@mail.ifco.com.tr>`
**Subject:** `IFCO - Create Your Badge`
**To:** `super.almz2013@gmail.com`

Full body as received (plain-text view):

```text
CREATE YOUR BADGE NOW FOR FAST-TRACK ENTRY

Dear Вау! Ваш уникальный бонус ждёт вас! Посмотрите детали по ссылке
https://goo.su/WJXe0,

Your online registration for the IFCO - Istanbul Fashion Connection Apparel &
Fashion Exhibition, which will be held at the Istanbul Expo Center on
February 3-6 2027, has been successful.

Please create your badge to benefit from the advantages of fast entry.

CREATE MY BADGE

IFCO - Istanbul Fashion Connection
```

### Phishing indicators

- [x] **Linguistic inconsistency** — an English marketing email with a Russian lure injected mid-sentence: *"Dear Вау! Ваш уникальный бонус ждёт вас! Посмотрите детали по ссылке https://goo.su/WJXe0,"*. The template merges `Dear {name}` with a localized bonus offer — a clear sign of list-based mass mailing with a dynamic injection block.
- [x] **URL shortener** — `https://goo.su/WJXe0` hides the final destination. The legitimate part of the template never contains raw shorteners.
- [x] **Urgency / action framing** — "CREATE YOUR BADGE NOW FOR FAST-TRACK ENTRY" pushes the recipient to click without thinking.
- [x] **Context spoofing** — borrows the IFCO brand: a clean, professional layout and the logo loaded from the real `www.ifco.com.tr`. Event details (Istanbul Expo Center, Feb 3–6 2027) are as stated in the email itself — not independently verified.
- [x] **Mixed template** — a single hostile paragraph spliced into an otherwise coherent English HTML template. Combined with the `Feedback-ID` campaign name (§2.3), this is *consistent with* an existing legitimate campaign template being modified before sending — an inference, not a confirmed fact.
- [x] **Sender domain check** — verified in §4.1: `ifco.com.tr` is a genuine, 5-year-old domain of İTKİB Fuarcılık A.Ş. The domain is **not** a look-alike; the anomaly is in the content and the sending path.

**What caught my eye immediately:**

The broken bilingual sentence is the giveaway. A real organizer would never ship `Dear Вау!` — the injection block collides with the English template, exposing the campaign as a mass mailing.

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
- The submission hop shows `from mail.ifco.com.tr by smtp.mailtrap.live`: whoever sent this had working SMTP credentials for a Mailtrap account with the domain `mail.ifco.com.tr` configured.
- Timestamps are consistent across all hops (08:52:48 GMT = 00:52:48 PST); no delivery delay, no queued retries.

### 2.2 Authentication

| Check | Result | What it means |
|-------|--------|---------------|
| SPF | **PASS** | `45.158.83.8` is an authorized sender for `mt86.mail.ifco.com.tr` — the message went *through* pre-existing authorized infrastructure, not a forged envelope |
| DKIM | **PASS** (×2) | Valid signatures for `mailtrapsend.com` **and** `mail.ifco.com.tr`, both selector `rwmt2` — requires the DKIM private key held by the Mailtrap account |
| DMARC | **PASS** but `p=NONE` | Alignment passed, **but the domain enforces no policy** (`p=NONE sp=NONE dis=NONE`) — DMARC is monitoring-only, nothing would reject a failure |
| `Return-Path` | `<ndr-…@mt86.mail.ifco.com.tr>` | Mailtrap bounce/transactional address (`ndr-` prefix, `mt86` = Mailtrap sending host) |
| `Message-ID` | `<3d8bf310-f540-11f1-0000-f11143f705dc@mail.ifco.com.tr>` | UUID matches the Return-Path envelope — generated server-side, consistent with Mailtrap submission |

**Key takeaway:** every authentication check passed. The most consistent explanation — given the hostile content inside an authenticated, pre-configured sending path — is **unauthorized use of an existing Mailtrap account for `mail.ifco.com.tr`** (leaked credentials, rogue access, or a compromised upstream system are all possible variants; the headers alone cannot distinguish them). Either way: a textbook example of *SPF/DKIM/DMARC pass does not mean the email is safe*.

### 2.3 Suspicious fields

- `From:` — `IFCO <noreply@mail.ifco.com.tr>` (claimed)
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
| `goo.su` | URL shortener — **hostile injected link** | HTML body |
| **`dreimbuko.buzz`** | **final destination of the injected link** (behind Cloudflare; page content not captured — only the challenge interstitial) | urlscan.io redirect chain |

### IP addresses

| IP | Host | Source |
|----|------|--------|
| `45.158.83.8` | `smtp-83-8.mailtrap.live` (Mailtrap relay) | Received / SPF |
| `188.114.97.3` | `dreimbuko.buzz` (CLOUDFLARENET, AS13335 — proxied) | urlscan.io |
| `82.202.170.126` | **`goo.su`'s own server** — AS29182 RU-JSCOT JSC OT (Russia). Handled the shortener's redirect hops; cross-referenced: the VT URL report associates `goo.su` with this IP, and urlscan contacted it during the redirect chain | urlscan.io / VirusTotal |

### URLs

| URL | Type | Source |
|-----|------|--------|
| `https://goo.su/WJXe0` | URL shortener, injected lure link — **primary suspect** | HTML body |
| `goo.su/Pu6LE`, `xUrA6`, `IxmENoK`, `ZrER0`, `fiAnhU`, `i6uEh9v`, `zYbDd`, `N1gvgG`, `QW53tC`, `g0kQ0Z` | 10 more short codes resolving to the **same landing** with different `kw=` tags — related campaign links (see §4.6) | urlscan.io search pivot |
| **`https://dreimbuko.buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`** | **effective URL after redirects** — destination of the hostile link; `kw=` looks like a campaign/tracking parameter (interpretation of the name) | urlscan.io |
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

- **Registration date: 4 October 2021** — a mature, 5-year-old domain, not a freshly registered look-alike.
- **Registrant: İTKİB Fuarcılık A.Ş.** — the Turkish fair-organization company behind IFCO (Istanbul Fashion Connection). The impersonated brand and the sending domain are **the real thing**.
- **Registrar:** İsimtescil (Turkish registrar) — consistent with a genuine Turkish business.
- **Whois privacy:** hidden on request (normal for a legitimate company).
- **Status:** Active, transfer LOCKED; NS on **Cloudflare**.
- **Conclusion:** this is **not** a domain-spoofing or typosquatting case. The passing SPF/DKIM checks (§2.2) prove the domain's DNS already authorized Mailtrap *before* this message — the domain owner legitimately uses this sending path. Most likely the abuse happened at the **sending-account level**; full DNS compromise cannot be excluded from headers alone, but it is the less parsimonious explanation.

**Checks performed after WHOIS (see §4.2):**

1. SPF at the apex **confirms `include:smtp.mailtrap.live`** — Mailtrap is deliberately authorized by the domain owner.
2. DMARC `p=none` — confirmed directly by Google's `Authentication-Results` header in this very message (`dmarc=pass (p=NONE sp=NONE dis=NONE)`); the apex DNS table does not show subdomain/host-specific records.
3. MX records point at **Google Workspace**, not Mailtrap — the domain receives mail normally; Mailtrap is used only for outbound transactional sending.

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

- **SPF explicitly includes `smtp.mailtrap.live`** — the sending path used by the phishing mail is authorized by the legitimate domain owner. This closes the loop: IFCO really does use Mailtrap for outbound mail, and the checks passed because the configuration is genuine.
- The rest of the stack is a normal corporate/marketing setup: **Google Workspace** (MX), **Cloudflare** (NS/A), **Brevo/Sendinblue** (`brevo-code` TXT — marketing mail), Google site verification.
- **Live lookups of the host-specific records (11 Dec 2026)** confirm the message-derived facts and add detail:
  - `_dmarc.ifco.com.tr` TXT → `v=DMARC1; p=none; rua=mailto:dmarc@smtp-staging.mailtrap.net,mailto=rua@dmarc.brevo.com,mailto=dmarc@ifco.com.tr; pct=100` — the policy is genuinely **`p=none`** (no receiver-side enforcement), and aggregate DMARC reports go to *both* Mailtrap's staging and Brevo — consistent with the multi-ESP brand setup above
  - `mt86.mail.ifco.com.tr` → **CNAME `smtp.mailtrap.live`**, whose published SPF is `v=spf1 ip4:45.158.83.0/24 ip4:5.181.200.0/24 ip4:34.193.89.247 ip4:35.171.128.124 ip4:54.80.69.95 ip4:54.243.84.126 ip4:52.206.72.16 ip4:195.5.115.0/24 ~all` — the phishing sender **`45.158.83.8` sits inside the explicitly listed `45.158.83.0/24`** (Mailtrap's own netblock, §4.3), so SPF passes via a directly authorized range
  - `rwmt2._domainkey.mail.ifco.com.tr` → **CNAME `rwmt2.dkim.smtp.mailtrap.live`** → TXT `v=DKIM1;t=s; p=MIIBIjAN…` — the DKIM key is *hosted on Mailtrap's own domain via CNAME delegation*: the keypair belongs to the ESP's managed setup, so holding only the sending credentials produces valid signatures without any brand-side private key

### 4.3 Reputation checks

| Service | Result | Screenshot |
|---------|--------|------------|
| [VirusTotal — `goo.su` (domain)](https://www.virustotal.com/gui/domain/goo.su) | **6/92** engines flagged: Bkav, DNS8, Viettel TI = *Malicious*; Gridinsoft, SafeToOpen, Xcitium = *Phishing*. Community score **−76**, top-10K domain, registrar REG.ru. Last analysis: 11 Dec 2026 | ![VT](screenshots/virustotal.png) |
| VirusTotal — URL report for `goo.su/WJXe0` | **9/93** engines: BitDefender, G-Data, LevelBlue, Lionic, SafeToOpen, Xcitium, Gridinsoft = *Phishing*; Bkav, Viettel TI = *Malicious*; Abusix = Clean. Analyzed 11 Dec 2026 18:11 UTC; final URL `dreimbuko.buzz` answered **200** at analysis time; tags `blocked-waf`, `external-resources`; associated IP `82.202.170.126` | ![VT URL](screenshots/virustotal_url.png) |
| [VirusTotal crowdsourced context](https://www.virustotal.com/gui/domain/goo.su) | **HIGH** — "Activity related to SMOKELOADER (source: Cluster25, 3 years ago): this domain is used by SMOKELOADER" | ![VT](screenshots/virustotal.png) |
| [urlscan.io — `goo.su/WJXe0`](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/) (resolved **without clicking**) | **Redirect chain resolved:** `http://goo.su/WJXe0` → 307 → https → 307 → 301 → **`https://dreimbuko.buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`** → 307. Scanned 11 Dec 2026 from DE | ![urlscan](screenshots/urlscan.png) |
| urlscan.io — `45.158.83.8` (sending IP) | **Clean / legitimate:** `http://45.158.83.8/` → 307 → 302 → **`https://mailtrap.io/contact-details/`**. IP is `AS14618 AMAZON-AES` (AWS); `mailtrap.io` is a 13-year-old domain owned by **Railsware Products LLC** (US). No malicious classification. **VirusTotal: 0/92**; RDAP network name **`US-MAILTRAP-IO`** — the /24 is Mailtrap's own allocation (registered 2023-08), abuse contact `ACRO42702-RIPE` | ![IP scan](screenshots/ip_45_158_83_8.png) |
| DNS lookup — `ifco.com.tr` | **Legitimate stack confirmed:** SPF includes `smtp.mailtrap.live`; MX → Google Workspace; NS → Cloudflare (see §4.2) | ![DNS](screenshots/dns.png) |
| [VirusTotal — `dreimbuko.buzz` (domain)](https://www.virustotal.com/gui/domain/dreimbuko.buzz) | **0/92 clean** — no reputation yet (fresh domain). Registrar **NameSilo, LLC**; passive DNS shows **only Cloudflare IPs since birth** (2026-10-27); 1 subdomain (apex only); 1 SSL cert (first seen 2026-10-27). Details quoted in §4.4 | (VT Details tab — quoted in §4.4) |
| [VirusTotal — `82.202.170.126` (IP, the shortener's server)](https://www.virustotal.com/gui/ip-address/82.202.170.126) | **2/92** engines: BitDefender, G-Data = *Malware*; community score **−3**; tag `self-signed`; reanalyzed 11 Dec 2026. Full breakdown quoted in §4.8 | (VT IP page — quoted in §4.8) |
| [VirusTotal — URL report for the landing `https://dreimbuko.buzz/`](https://www.virustotal.com/gui/url/386667897e076ce247fdf4fb344b8fe6d8a0f96fd73fe5921cc4cf11bb289c21) | First submitted **2026-10-28** — one day after the domain was registered; last analysis 2026-11-20. Headline **0/93** ("no malicious"), yet the vendor list shows **alphaMountain.ai = Suspicious, Fortinet = Spam, Gridinsoft = Suspicious**. VT's own fetch **ended at the Cloudflare Turnstile** (final URL = `challenges.cloudflare.com/…/turnstile/…`, body 0 B) — an independent third confirmation of the challenge wall. Categories: "Suspicious, Newly Registered" (alphaMountain.ai), "newly registered websites" (Forcepoint) | (VT URL page) |

**Reading the VirusTotal result:**

- Only 6/92 engines flag `goo.su` — expected for a **popular, top-10K shortener**: high-traffic services get abused daily and stay below detection thresholds. A low score here does **not** mean safety.
- The verdicts are consistent in kind: *phishing* (Gridinsoft, SafeToOpen, Xcitium) and *malicious* (Bkav, DNS8, Viettel).
- Registrar **REG.ru** (Russian) aligns with the Russian-language injection block in the email.
- The **SmokeLoader** association (Cluster25) is historical (3 years ago) — it shows the shortener's infrastructure has been used by malware operators before, which raises the priority of resolving the actual redirect target

**Additional reputation & archive checks (11 Dec 2026):**

- [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search?url=https://dreimbuko.buzz/) — **"No unsafe content found"** (page updated 11 Dec 2026): the landing is not yet flagged
- [Cisco Talos](https://talosintelligence.com/reputation_center/lookup?search=dreimbuko.buzz) — Web Reputation **Unknown**, **not** on the Talos block list, no email volume
- [Wayback Machine CDX](https://web.archive.org/cdx/search/cdx?url=dreimbuko.buzz&output=json) — **0 snapshots** of the landing (and 0 of `goo.su/WJXe0`): the payload page was never archived — the archive lead is closed
- AbuseIPDB domain check — resolves to Cloudflare's shared proxy (`172.67.155.230`, whitelisted subnet, 0%): no signal is possible for a proxied domain
- PhishTank — the search returned no evidence of a listing; the results were unfiltered, so this is treated as *inconclusive*, not as proof of absence
- **Brand baseline:** [`ifco.com.tr` on urlscan](https://urlscan.io/api/v1/search/?q=page.domain:ifco.com.tr) shows only 1 public scan in 30 days (ours) and [0 OTX pulses](https://otx.alienvault.com/api/v1/indicators/domain/ifco.com.tr/general) — no prior targeting of the impersonated brand is visible

### 4.4 Live page / infrastructure

**Effective URL:** `https://dreimbuko.buzz/?kw=1112SUR_INB_NEW_1&YGgGnGAQ`

Facts from the urlscan.io scan:

- **Domain age: 44 days** as of the scan (urlscan `domainAgeDays: 44`) — registered ~28 Oct 2026, one day after the TLS cert was issued (27 Oct 2026, issuer WE1). A short-lived domain, unlike the 5-year-old impersonated `ifco.com.tr`.
- **Behind Cloudflare** (188.114.97.3 / 172.67.x / IPv6, AS13335, "Ascension Island" GeoIP) — origin IP hidden behind the proxy.
- **Every public scan of the landing returned HTTP 403** with the Cloudflare challenge page (titles rotate by scanner locale: "Nur einen Moment…", "Just a moment…", "Un momento…", "רק רגע…", "Pieni hetki…"). The one known detonation that *passed* the challenge (HybridAnalysis, §4.7) was then deflected with a **302 to google.com** — the payload page has never been captured, apparently by design (cloaking or campaign off-switch). Even the heaviest scans — up to **251 requests / 14.9 MB** ([example](https://urlscan.io/result/01a264a4-e97b-73de-8179-d00689cd0107/)) — still end at `403` with a challenge title (verified per-scan via the search API); their weight comes from the `goo.su` redirect chain (Yandex.Metrica, video/ad CDNs), not from the landing. VirusTotal's fetch confirms this independently: its [URL report for the landing](https://www.virustotal.com/gui/url/386667897e076ce247fdf4fb344b8fe6d8a0f96fd73fe5921cc4cf11bb289c21) ends with **final URL = the Turnstile challenge endpoint** and a 0-byte body.
- **The Russian-AS IP is the shortener's server, not the landing's** — `82.202.170.126` (AS29182, RU-JSCOT, JSC OT) is where `goo.su` resolved during the redirect chain; cross-referenced by the VT URL report, which associates `goo.su` with this IP. The landing itself sits behind Cloudflare. This matches the Russian-language lure and the REG.ru-registered shortener.
- **`kw=1112SUR_INB_NEW_1`** — *looks like* a campaign/keyword tracking parameter (interpretation of the naming convention); suggests victims are tagged by traffic source. Pivot analysis of 21 scans shows a `DDMM`-date pattern across 11 short codes — see §4.6.
- **Scan statistics:** `goo.su` scanned 394 times, `dreimbuko.buzz` **22 times** ([live counter](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/)), and urlscan found **14 similar pages on different IPs/domains/ASNs** — a signal that similar pages exist at scale; whether they belong to the *same* campaign is unverified.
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

- **Born ready-made:** registration, TLS cert issuance, and first passive-DNS sighting all land on **27 October 2026** — the domain went live already behind Cloudflare.
- **Origin IP never observed** — passive DNS contains only Cloudflare addresses from day one; there is no pre-proxy history in VT's data.
- **0/92 detections** — the reputation pipeline has not caught up with a 44-day-old domain (same pattern as `goo.su` scoring only 6/92). The headline count is still 0, but category engines already tag it (`new_domain_2m`, "not recommended site", "elevated exposure") and four vendors give Suspicious/Spam verdicts — the crawl from *unknown* to *flagged* has begun.
- **Stable registrant handle** across three WHOIS snapshots — the registration was not being rotated or re-registered during the campaign window.
- **Wildcard TLS from birth:** [CertSpotter](https://api.certspotter.com/v1/issuances?domain=dreimbuko.buzz&include_subdomains=true&expand=dns_names) shows **5 certificates** covering `*.dreimbuko.buzz` + apex — three issued within ~1 minute on 27 Oct 2026 (16:26–16:27 UTC), then re-issues on 29 Oct and 3 Nov, all valid ~90 days (to late Jan 2027), none revoked. The wildcard signals the kit anticipated subdomains from day one.

![Landing page](screenshots/urlscan.png)

### 4.5 CTA button verification

**Service:** urlscan.io — [scan of the `CREATE MY BADGE` button URL](https://urlscan.io/result/01a26645-7678-7429-9326-290de3f13e64/) (submitted 11 Dec 2026 from KR, scanned from TR)

**Result: the route is genuine.** The URL served the real `www.ifco.com.tr` site (5-year-old domain, Cloudflare, first-ever scan of the domain on urlscan, no classification):

- Page rendered the legitimate IFCO layout: event banner "February 3-6, 2027, Istanbul Expo Center", full site navigation (About / Exhibitors / Products / Visitors / Events / Media / Blog / Contact Us), language switcher, cookie banner
- Footer confirms ownership: *"This fair is organized by ITKIB Fairs. © 2026 IFCO, Türkiye"*
- The verification block itself returned **"Verification failed — please check information"** — expected when scanning a single-use/expired token after the fact; it does not indicate tampering
- No forms in the DOM, no redirect off-domain, nothing malicious in the response

**Conclusion:** the attacker kept the original legitimate CTA intact and injected only the hostile paragraph above it. The email is therefore a *modified legitimate campaign*, not a fully forged one — consistent with the `Feedback-ID` evidence in §2.3.

**Third-party resources contacted by the page** (reviewed, all legitimate — not IOCs): Yandex Metrica (`mc.yandex.ru` / `.com` / `.com.tr`), Brevo/Sendinblue (`sibautomation.com`, `in-automate.brevo.com`), Google stack (Tag Manager, Analytics, DoubleClick, Fonts), jsDelivr, jQuery CDN, Cloudflare Insights, and the site's web agency `webfactory.com.tr`.

### 4.6 Campaign pivot: related short URLs (urlscan search)

**Query:** [`page.domain:dreimbuko.buzz`](https://urlscan.io/api/v1/search/?q=page.domain:dreimbuko.buzz) via the urlscan search API ([human-readable search](https://urlscan.io/search/#page.domain:dreimbuko.buzz)) — **21 public scans in 30 days** (`has_more: false`; scans older than 30 days are outside the search window).

The pivot revealed that our link is **one of at least 11 different `goo.su` short codes** resolving to the same landing, each carrying a different `kw=` tag:

| Short code | `kw=` tag | First observed |
|------------|-----------|----------------|
| `WJXe0` **(our email)** | `1112SUR_INB_NEW_1` | 11 Dec 2026 |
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

(plus direct submissions of `dreimbuko.buzz/?kw=2011PER_11_1…` and `…/=1611PER_11_1…`)

**Observations:**

- **`kw=` pattern: `DDMM` + type + suffix.** In all 11 observed cases the leading 4 digits read as a date (DDMM) that is **on or before** the scan date — e.g. our `1112` = 11 December, the day the email arrived; `1111` observed on 16 Nov. *Consistent with a link-creation-date tag* (hypothesis — fits every data point, not confirmed against the operators' tooling).
- **Campaign active since at least 16 Nov 2026** (earliest scan inside the 30-day window); the domain itself was born ~28 Oct 2026.
- **Type field varies**: `SUR` vs `PER` vs `GOSU` prefixes — different lure/traffic types sharing one landing (interpretation of the naming, unconfirmed).
- **Already on threat intel radar:** two of the short URLs were submitted by the **HybridAnalysis** sandbox (`zYbDd`, `QW53tC`).
- **No scanner has ever seen the payload page** — all 21 scans ended at the Cloudflare 403 challenge.

---

### 4.7 Sandbox detonation: HybridAnalysis

**Service:** HybridAnalysis (CrowdStrike Falcon Sandbox) — [sample 71a00531…](https://www.hybrid-analysis.com/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af), URL analysis of `https://dreimbuko.buzz/`, first seen 11 Dec 2026 18:31 UTC

```text
Verdict:          Suspicious — 62/100 (Windows 10 64-bit detonation)
AV:               0/6 malicious, 1 suspicious
URL-sample hashes: SHA-256 71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af
                   MD5     92042d47960c3a443c3438121a73a371
Behavior tags:    new_domain, proximity
Network:          dreimbuko.buzz → 104.21.81.12 (Cloudflare); domain also probed via ICMP
```

**The decisive sequence — even a full sandbox did not see the payload:**

1. `GET /` → **403** (`Cf-Mitigated: challenge`)
2. Cloudflare Turnstile runs → **sandbox solves it**, receives `cf_clearance` cookie (favicon then returns 200)
3. `GET /?sw=1280&sh=673&mywar=&lang=en-US` (fingerprinting params: viewport, language) → **302 Found → `Location: https://google.com/`**

**Interpretation:** the Cloudflare challenge is *not* the only barrier. After passing it, the origin itself **deflected the sandbox to google.com**. Two consistent explanations, not distinguishable from this single observation:

- **Traffic cloaking** — the kit fingerprinted the visitor (viewport/lang heuristics, automated Chrome) and served a benign bounce to bots while showing the real payload to human victims
- **Campaign off-switch** — the campaign was paused at that moment (18:32 UTC, ~10 h after our email) and all visitors were redirected away

Either way this **explains the 21/21 failed captures**: scanners die at the challenge, and the one known detonation that passed it was bounced before seeing content. The payload page remains unknown by design.

**Note on the MITRE mapping** (9 tactics / 15 techniques): most entries are generic browser behavior of the sandbox's own `chrome.exe` (mutexes, cookie access, Google API calls). The meaningful, campaign-specific signals are the network-side ones: recently registered domain (relevance 10/10), commonly-abused TLD, suspicious-domain verdict.

---

### 4.8 Shortener infrastructure profile (`goo.su`)

The CTA chain runs through `goo.su` — a shortener the attacker does not own. Pivoting on [`page.domain:goo.su`](https://urlscan.io/api/v1/search/?q=page.domain:goo.su) in the urlscan search API, plus abuse.ch databases and the OpenPhish feed, gives it a clear profile:

- **Established commercial service, not attacker infrastructure:** ~9.5 years old (3,473 days per urlscan), protected by **DDoS-Guard** (not Cloudflare), PTR `main.goo.su`, AS29182, GlobalSign AlphaSSL certificate
- **Shared across unrelated criminal campaigns — full landing census:** enumerating the 100 most recent public urlscan scans of `task.domain:goo.su` (8–11 Dec 2026; the 30-day total is [2,582 scans](https://urlscan.io/search/#task.domain:goo.su), ~86/day) surfaces **≥25 distinct final domains** outside our campaign: Russian GitHub Pages credential forms titled «Форма регистрации» (`briefyin`/`entireupward`/`mustyboulde`/`pettyenthusi`/`equatorialcr.github.io` — all TLS certs issued 28 Nov 2026), Korean Naver login clones (`nid-naverdxp.serveftp.com`, `nid-naverodm.servepics.com`, `nid-naverlvp.servemp3.com` — one backend IP `198.20.155.208`), Roblox-lookalike profile pages (`roblox.et`, `roblox.ss`), the Spanish Microsoft-login page behind OpenPhish's `goo.su/UB3dx` (`validat3ws-inicar.iceiy.com` — same Wildcard UK AS34119 as the dead `yzz.me` redirector), a ScreenConnect client payload drop (`theshoemakerselves.screenconnect.com/…/ScreenConnect.ClientSetup.exe`), a GitLab-hosted `.alz` malware file (SHA-256 `0551f6dba697…`), a Netlify «protect» page, dead 404 redirectors (`zaodata.com`, `onebulletleftmusic.com`), and casino/VPN/trading affiliate redirects (`drag0n7.casino`, `d2w.to`, `vpn-gos.top`, `4vo1k-fx.com`). Legitimate destinations appear too (WhatsApp, Telegram, VK, Microsoft Sway, and Google — the latter being Hybrid Analysis' deflection target behind the **`v2.goo.su`** subdomain). Many of these unrelated malicious landings share the same unusual TLS issuers (`YR1`/`YR2`/`YE1`), while **our landing uses Google Trust Services — infra-wise separate from the shortener's other tenants**; earlier scans also captured Roblox lures (`www.roblox.com.mu`, `www.roblox.com.bi`, `masixk.us.cc`). The `v2.goo.su` subdomain itself resolves to **`82.148.227.216`** — RIPE RDAP: `82.148.227.0/24` **NetCrafters OU** (Estonia, abuse `abuse@netcrafters.host`), a block registered **31 Oct 2026** — *different* infrastructure from the main shortener (`82.202.170.126`, JSC Datacenter), consistent with a recently deployed "v2" endpoint
- **Scope boundary:** enumerating every code the shortener ever minted is not feasible (millions of codes; brute-forcing would be abusive enumeration, not OSINT), and the shortener's own subdomains can't be listed via certificate transparency (crt.sh unreachable) — but what is enumerable was enumerated, and **the campaign itself is fully covered: all 11 known codes resolve to the same landing** (§4.6)
- **The shortener runs its own mail stack:** VT's last-DNS for `goo.su` shows **MX `mxa/mxb.eu.mailgun.org`**, SPF `include:spf.unisender.ru` (Russian email service), SOA `goo.su.mail.ru` (Mail.ru DNS), self-hosted `ns1/ns2.goo.su` — infrastructure consistent with a platform that sends its own bulk mail, matching the AbuseIPDB spam-campaign reports below
- **Documented SmokeLoader drop channel:** [URLhaus lists four `goo.su` URLs](https://urlhaus.abuse.ch/browse.php?search=goo.su) from mid-2023, every one tagged `dropped-by-SmokeLoader` — the same malware family as our VirusTotal verdict (§4.3), independently corroborated years before this campaign
- **Still active in community feeds:** a full scan of the [OpenPhish community feed](https://openphish.com/feed.txt) (11 Dec 2026) contains `https://goo.su/UB3dx` as active phishing; our exact `goo.su/WJXe0` is not listed ([URLhaus search for `dreimbuko.buzz`](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) is also empty)
- **Documented in abuse reports:** [AbuseIPDB](https://www.abuseipdb.com/check/82.202.170.126) lists **8 reports from 5 reporters** against `82.202.170.126` since 25 Aug 2026. Five of the eight explicitly name `goo.su` (hostname `main.goo.su`, domain `webdc.ru`, ISP JSC Datacenter, Moscow — IPInfo): a French reporter logged *"advertised spam domain in mail body"* spam campaigns (Aug 2026, Proxmox Mail Gateway body analysis) — **the same TTP as our email** (a `goo.su` link inside a bulk message); others report malware hosting ([`goo.su/Cv1Tb`](https://www.virustotal.com/gui/file/91cbc6afe22bf075b99157503801d8ef3b785a7344850c0cc2a3cf4922f4928c), Oct 2026 — on VT the sample resolves to a 133 MB ZIP lure (`Product_Inspection_Report…zip`), **18/59** detections, its embedded `krpt.dll` loader **31/68**, families Yephiler/Ravartar) and credential-phishing impersonation (Banco Davivienda, Sep 2026). The overall confidence score is only **9% ("Caution")** because the reports are aging and the activity trend is decaying — a low score here reflects report staleness, not safety
- **Server fingerprint:** [Shodan InternetDB](https://internetdb.shodan.io/82.202.170.126) shows only ports **80/443**, hostname `main.goo.su`, running **PHP 8.2.29** + Bootstrap 5.3.3 — Shodan associates 17 CVEs with the detected software versions (version-based association, *not* evidence of exploitation)
- **VirusTotal IP verdict:** [2/92 engines](https://www.virustotal.com/gui/ip-address/82.202.170.126) flag the IP *Malware* (BitDefender, G-Data); community score **−3** (5 votes: four −1, one +1; the two public comments are junk). The IP's own TLS certificate is issued by **`O=ddos-guard`** (thumbprint `d4ea61c5…`, valid 2018–2028) — the shortener terminates DDoS-Guard TLS at the IP level, matching urlscan's `server: ddos-guard` header
- **407 files communicate with this IP** (VT "Communicating Files") — the latest wave is Spanish-language invoice malspam (`.svg`/`.eml`: FACTURA, PAGO, COTIZACION lures), mostly with low detection counts — further proof the shortener is rented out across unrelated campaigns
- **Hosting entity & abuse channel (RDAP):** **JSC Datacenter** / `webdc.ru` — network `RU-WEBDC-20031006`, LIR, Nagornoye Shosse 2, Khimki, Moscow region; RIPE abuse role **`AR46749-RIPE`**. Historical whois shows the range previously under SERVER-NET (Irkutsk, `abuse@irkserver.ru`) — a concrete address for abuse reports about the shortener's server
- **Reverse-IP neighbors:** [HackerTarget](https://api.hackertarget.com/reverseiplookup/?q=82.202.170.126) resolves the IP to `goo.su` plus `puriva-life.com` — the neighbor has [0 OTX pulses](https://otx.alienvault.com/api/v1/indicators/domain/puriva-life.com/general), 0 urlscan scans, and an unreachable homepage; no evidence ties it to this campaign (unattributed co-host)
- **IP's scan footprint:** urlscan [`page.ip:82.202.170.126`](https://urlscan.io/api/v1/search/?q=page.ip:82.202.170.126) — every scan touching the IP is part of the `goo.su` ecosystem (expired codes → localized 404 pages, one `share.google` hop); no other hosted property appears
- Our exact URL has never been scanned by anyone — [search for `page.url:"https://goo.su/WJXe0"` returns 0 results](https://urlscan.io/api/v1/search/?q=page.url%3A%22https%3A%2F%2Fgoo.su%2FWJXe0%22)

**Conclusion:** the attacker rented space on a long-lived, shared abuse platform — which is why individual short codes leave little trace while the platform itself carries years of malware history.

---

## 5. Attack profile

- **Goal:** *suspected* credential harvesting or traffic redirection — the injected link resolves to `dreimbuko.buzz` after a multi-hop redirect chain. The payload page itself has never been captured: scanners die at the Cloudflare challenge, and the one sandbox that passed it was deflected with a 302 to google.com (§4.7) — consistent with **cloaking against automated visitors**. The exact payload remains **unconfirmed**
- **Impersonating:** IFCO — Istanbul Fashion Connection (real brand: real domain per WHOIS, real logo loaded from `www.ifco.com.tr`)
- **Delivery mechanism:** the message traveled a **pre-existing, legitimate sending path** — Mailtrap relay (`45.158.83.8`, redirects to the official `mailtrap.io`) authorized by the domain's own SPF/DKIM records, hence all checks passed
- **Payload delivery:** a Russian-language lure paragraph (`Dear Вау! … бонус …`) spliced into an otherwise coherent English campaign template → `goo.su` shortener → `dreimbuko.buzz`. The original CTA button was left untouched and verified genuine (§4.5)
- **Most likely compromise vector (hypothesis):** unauthorized use of an existing Mailtrap sending account configured for `mail.ifco.com.tr` (campaign `IFCO_Badge_Verification_EN` already present). Alternatives not excluded by the headers: leaked credentials, rogue insider/agency access, or compromise of a system that can trigger Mailtrap sends
- **Why it works:** recipients (and mail filters) see `authentication: pass` and a real brand's template — the only red flags are the injected paragraph and the shortener
- **Infrastructure signals:** `.buzz` domain registered at **NameSilo on 27 Oct 2026** and live behind Cloudflare from day one (origin never observed in passive DNS); the shortener `goo.su` is served from a Russian AS (`82.202.170.126` / AS29182) and registered at REG.ru with a negative community score; **at least 11 short codes** feed the same landing with date-stamped `kw=` tags (§4.6) — purpose-built, multi-day campaign infrastructure rather than a one-off, already partially tracked by sandboxes (HybridAnalysis)

---

## 6. Conclusions and recommendations

### What the analysis showed

1. The phishing was **not** a header forgery: SPF, DKIM, and DMARC all passed because the message used a pre-existing, domain-authorized sending path (Mailtrap).
2. The anomaly sits at the **sending-account level** — someone was able to send hostile content through infrastructure configured by the legitimate domain owner. Headers alone cannot prove *how* that access was obtained.
3. The only reliable human-readable signals were **content-level**: a language-inconsistent injected paragraph and a raw URL shortener inside a polished brand template.
4. The landing actively evades analysis: Cloudflare challenge stops scanners, and a Falcon sandbox that solved the challenge was still deflected with a 302 to google.com — the payload is hidden from machines by design (§4.7).
5. The domain's DMARC policy is `p=none` (as reported by Google's `Authentication-Results`) — monitoring only, no enforcement.
6. The payload family is identified as **SmokeLoader** (VirusTotal crowdsourced verdict, Cluster25), and the delivery shortener independently shows a multi-year history as a SmokeLoader drop channel (URLhaus, 2023) — two independent sources converge on the same family (§4.3, §4.8).

### How to stay safe

- [ ] Never treat `SPF/DKIM/DMARC = pass` as proof an email is legitimate
- [ ] Be suspicious of any language switch inside an otherwise coherent email
- [ ] Do not click shortened URLs; resolve them first (urlscan.io)
- [ ] Report the campaign to **abuse@mailtrap.io** (provided in `X-Report-Abuse-To`) and to the impersonated brand (IFCO)
- [ ] Enable 2FA on your own accounts

---

## 7. Tools and services used

*Every external check below links directly to its live result page or query, so each claim in this report can be reproduced independently.*

| Service | Why I used it |
|---------|---------------|
| Gmail "Show original" | extracting raw headers + HTML source |
| Manual header analysis | delivery-chain tracing, auth checks, hidden fields (`Feedback-ID`, `X-Mailer`) |
| [urlscan.io](https://urlscan.io/) | visual page scan + safe redirect resolution of `goo.su` ([our scan](https://urlscan.io/result/01a26627-d8d3-73fa-9416-55e2c3a8bb20/), [button scan](https://urlscan.io/result/01a26645-7678-7429-9326-290de3f13e64/)) |
| urlscan search API | pivots on [`page.domain:dreimbuko.buzz`](https://urlscan.io/api/v1/search/?q=page.domain:dreimbuko.buzz) (campaign timeline, 21 scans) and [`page.domain:goo.su`](https://urlscan.io/api/v1/search/?q=page.domain:goo.su) (shortener profile: DDoS-Guard, ~9.5-year domain, other lures — §4.8) |
| [HybridAnalysis](https://www.hybrid-analysis.com/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af) | sandbox detonation of the landing URL — challenge solved, then deflected (§4.7) |
| VirusTotal | [domain `goo.su`](https://www.virustotal.com/gui/domain/goo.su) (6/92), [domain `dreimbuko.buzz`](https://www.virustotal.com/gui/domain/dreimbuko.buzz) (0/92 headline + 4 non-clean), [IP `82.202.170.126`](https://www.virustotal.com/gui/ip-address/82.202.170.126) (2/92), [IP `45.158.83.8`](https://www.virustotal.com/gui/ip-address/45.158.83.8) (0/92), URL reports (shortener link, landing) — see §4.3 |
| WHOIS / RDAP | domain registration data (`.tr` registry whois; NameSilo WHOIS history via VT) |
| DNS lookup tool | verifying SPF/MX/NS records of the impersonated domain |
| AlienVault OTX API | pulse counts: [`dreimbuko.buzz`](https://otx.alienvault.com/api/v1/indicators/domain/dreimbuko.buzz/general) = 0, [`goo.su`](https://otx.alienvault.com/api/v1/indicators/domain/goo.su/general) = 50 (known-abused shortener), [`82.202.170.126`](https://otx.alienvault.com/api/v1/indicators/IPv4/82.202.170.126/general) = 0 (RU, AS29182), `mailtrap.live` + `mailtrapsend.com` = 0 (relay domains clean) |
| [URLhaus (HTML browse)](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) | API was down; HTML search: [`dreimbuko.buzz`](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz) = 0 URLs, [`goo.su`](https://urlhaus.abuse.ch/browse.php?search=goo.su) = 4 URLs all tagged `dropped-by-SmokeLoader` (2023) |
| [OpenPhish community feed](https://openphish.com/feed.txt) | full active-phishing feed scan (11 Dec 2026) — landing absent, `goo.su/UB3dx` present |
| [MalwareBazaar](https://bazaar.abuse.ch/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af/) | hash lookup of the HybridAnalysis URL-sample — no records |
| [AbuseIPDB](https://www.abuseipdb.com/check/82.202.170.126) | abuse history of `82.202.170.126` — 8 reports / 5 reporters since Aug 2026, all tied to `goo.su`; confidence 9% "Caution" (decaying) |
| [Wayback Machine CDX](https://web.archive.org/cdx/search/cdx?url=dreimbuko.buzz&output=json) | archive check — 0 snapshots of the landing and of `goo.su/WJXe0` |
| [Google Safe Browsing](https://transparencyreport.google.com/safe-browsing/search?url=https://dreimbuko.buzz/) | transparency report — "No unsafe content found" (11 Dec 2026) |
| [Cisco Talos](https://talosintelligence.com/reputation_center/lookup?search=dreimbuko.buzz) | reputation lookup — Unknown, not on the block list |
| [CertSpotter](https://api.certspotter.com/v1/issuances?domain=dreimbuko.buzz&include_subdomains=true&expand=dns_names) | certificate transparency — 5 wildcard certs, 3 issued within the first minute of the domain's life |
| [Shodan InternetDB](https://internetdb.shodan.io/82.202.170.126) | host fingerprint of the shortener's server — ports, PHP version, version-associated CVEs |
| [HackerTarget reverse IP](https://api.hackertarget.com/reverseiplookup/?q=82.202.170.126) | co-hosted domains on `82.202.170.126` |
| Google exact-match dorking | `"dreimbuko.buzz"` — **0 results**: the landing is not indexed anywhere on the web |

---

## 8. Open leads & further research

**Checked and exhausted in this report:**

- urlscan: [21 public scans of the landing](https://urlscan.io/api/v1/search/?q=page.domain:dreimbuko.buzz) — all ended at the Cloudflare 403; redirect chain fully resolved; [`page.domain:goo.su` pivot](https://urlscan.io/api/v1/search/?q=page.domain:goo.su) profiled the shortener (§4.8)
- [HybridAnalysis detonation](https://www.hybrid-analysis.com/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af): challenge solved, then **302 → google.com** — payload hidden from machines by design (cloaking / off-switch)
- VirusTotal domain report: [0/92](https://www.virustotal.com/gui/domain/dreimbuko.buzz), NameSilo WHOIS history, passive DNS Cloudflare-only since birth — origin IP lead effectively closed
- URLhaus (HTML browse): no URLs for [`dreimbuko.buzz`](https://urlhaus.abuse.ch/browse.php?search=dreimbuko.buzz); [`goo.su`](https://urlhaus.abuse.ch/browse.php?search=goo.su) has 4 historical entries, all tagged `dropped-by-SmokeLoader` (2023)
- AlienVault OTX: 0 pulses for the [landing](https://otx.alienvault.com/api/v1/indicators/domain/dreimbuko.buzz/general) (too fresh), 50 for the [shortener](https://otx.alienvault.com/api/v1/indicators/domain/goo.su/general) (long-term abuse history), 0 for [`82.202.170.126`](https://otx.alienvault.com/api/v1/indicators/IPv4/82.202.170.126/general)
- [OpenPhish community feed](https://openphish.com/feed.txt) (full scan): landing not listed; `goo.su/UB3dx` active — the shortener keeps serving other campaigns
- [MalwareBazaar](https://bazaar.abuse.ch/sample/71a00531b5e27af8d193574c2411234892d059a13a7c0013fca1c595c54f66af/): no records for the HybridAnalysis URL-sample hash
- [AbuseIPDB](https://www.abuseipdb.com/check/82.202.170.126): 8 reports from 5 reporters since 25 Aug 2026, five explicitly naming `goo.su` (spam-in-mail-body campaigns, malware hosting, phishing); confidence 9% "Caution" — report staleness, not safety
- Wayback Machine: **0 snapshots** of the landing and of `goo.su/WJXe0` — payload never archived; Google Safe Browsing: no unsafe content (11 Dec); Cisco Talos: Unknown, not blocklisted; PhishTank: no evidence (inconclusive)
- CertSpotter: 5 wildcard certificates (3 within the first minute of birth, re-issues 29 Oct / 3 Nov); Shodan InternetDB + HackerTarget reverse IP: server runs PHP 8.2.29, neighbors are `goo.su` and an unattributed `puriva-life.com` (0 pulses, 0 scans)
- Brand baseline: `ifco.com.tr` — 1 urlscan scan in 30 days (ours), 0 OTX pulses, [VirusTotal domain 0/92](https://www.virustotal.com/gui/domain/ifco.com.tr) (last analysis 15 days before 11 Dec, community score 0, all vendors Clean/Unrated) — no prior targeting or flagging of the impersonated brand visible
- Web dorking: Google exact-match `"dreimbuko.buzz"` = **0 results** — the landing is not indexed anywhere on the web; exact-match dorks for the header campaign identifiers — [`"IFCO_Badge_Verification_EN"`](https://www.google.com/search?q=%22IFCO_Badge_Verification_EN%22) (Feedback-ID) and [`"u4193706817"`](https://www.google.com/search?q=%22u4193706817%22) (tracking-host label) — also = **0 results**: the campaign has no indexed footprint and no other public reports of it surfaced. Bing served no relevant hits; DuckDuckGo (HTTP 500) and Mojeek (captcha) blocked. OTX: `mailtrap.live` and `mailtrapsend.com` = **0 pulses** — the sending platform carries no abuse history
- Tried and failed/inconclusive this round: SpamCop blocklist lookup, archive.ph, GreyNoise API (fetch errors); PhishTank search did not filter; AlienVault OTX API for `goo.su` unreachable during the final sweep (two attempts) — the previously recorded count of 50 pulses stands, pulse contents not re-enumerated (the campaign itself has 0 pulses and is too fresh to appear in historical pulse data)
- VirusTotal IP report: 2/92 *Malware* (BitDefender, G-Data), community −3, `ddos-guard` cert on the IP, 407 communicating files (Spanish invoice malspam), hosting = JSC Datacenter with RIPE abuse contact `AR46749-RIPE`
- VirusTotal file lookups for the HybridAnalysis URL-sample hash (SHA-256 `71a00531…`, MD5 `92042d47…`): **no file entity** ("Item not found") — the hash is also *not* sha256 of any plain variant of the landing URL (verified locally). The landing **URL entity** does exist and is recorded in §4.3
- VirusTotal deep tabs (relations/DNS/file): sending IP `45.158.83.8` = 0/92 with RDAP netblock `US-MAILTRAP-IO`; `goo.su` mail stack (Mailgun MX, Unisender SPF, mail.ru SOA); the `goo.su/Cv1Tb` malware sample = 18/59 ZIP lure with a 31/68 `krpt.dll` loader (§4.8)
- WHOIS/DNS of the impersonated domain, button-route verification ([scan](https://urlscan.io/result/01a26645-7678-7429-9326-290de3f13e64/)), VT domain + URL reports

**Open leads (not yet completed):**

1. **Abuse reports** — `abuse@mailtrap.io` (deferred) and the impersonated brand (IFCO)

**Diminishing returns:** capturing the live payload page. Cloudflare stops scanners; the one sandbox that passed the challenge was deflected to google.com (§4.7); the archives are empty — Wayback has 0 snapshots of the landing or the short URL (§4.3). A real browser from a residential IP *might* receive the payload, but interacting with live phishing infrastructure to compare cloaking behavior is outside the safe methodology of this study.
