# Phishing Takedown: Dual-Vector Fraud Campaign with PhaaS Backend (Brazil, 2025)

Pro-bono OSINT investigation conducted in December 2025.
Sensitive identifiers (domain names, brand name, gateway, Supabase project) have been redacted for public disclosure.

---

## Overview

Identified and documented a coordinated phishing campaign targeting customers of a major Brazilian leisure brand. Three cloned websites operated two simultaneous fraud vectors: PIX payment redirection and payment card skimming. Both attacks ran on shared infrastructure across Vercel (frontend) and Supabase (backend storage).

The presence of a structured `test-clones` Supabase bucket with UUID-based folder naming strongly indicates an automated Phishing-as-a-Service (PhaaS) kit rather than a manually built operation.

Takedown reports were submitted to Vercel, Google Safe Browsing, the PIX gateway provider, and Supabase.

---

## Key Findings

- All 3 domains resolved to the same Vercel IP (216.150.1.1), confirming a single attacker-controlled account
- Two simultaneous fraud vectors confirmed: PIX redirection and card skimming via fake checkout API
- PIX victims had funds sent to an attacker-controlled gateway; personal data was captured alongside the transaction
- Card victims had full payment data (PAN, CVV, CPF, address) collected via `POST /api/checkout/save`
- Server returned HTTP 200 with fake order numbers to delay victim suspicion
- Shared Supabase backend (redacted) hosted exfiltration scripts and full clones of brand assets
- UUID-based `test-clones` bucket structure consistent with automated PhaaS kit
- SSL certificates issued 3 days before discovery, indicating rapid deployment

---

## Infrastructure Overview

| Component | Detail |
|---|---|
| Frontend Hosting | Vercel Inc. (USA): IP 216.150.1.1, Next.js, AMAZON-02 ASN |
| Backend Storage | Supabase project (redacted, reported and suspended) |
| Exfiltration Scripts | orchids-browser-logs.js and route-messenger.js (public Supabase storage) |
| Clone Asset Bucket | test-clones/ with UUID-[brand] folder pattern |
| PIX Gateway | Redacted: reported and blocked |

---

## Attack Vectors

### Vector A: PIX Payment Redirection
Victims paying via PIX had funds silently redirected to a gateway controlled by the attacker. Personal data submitted at checkout was also captured alongside the payment.

### Vector B: Card Skimming
Victims paying by card had all submitted data sent to `POST /api/checkout/save`, an attacker-controlled endpoint with no legitimate payment processor. The server returned HTTP 200 with a fake order confirmation number to prevent immediate suspicion.

---

## Methods and Tools

| Category | Tools |
|---|---|
| HTTP Interception and API Analysis | Burp Suite |
| Infrastructure Analysis | Shodan, WHOIS, URLScan.io |
| Backend Discovery | Chrome DevTools, HTTP request inspection |
| Threat Intelligence | VirusTotal |
| Asset Analysis | Supabase Storage URL enumeration |
| Domain Correlation | IP and backend cross-referencing |

---

## Report Contents

1. **Executive Summary**: dual-vector attack overview and PhaaS hypothesis
2. **Scope**: legitimate vs. malicious domains (redacted), shared backend
3. **Technical Infrastructure**
   - 3.1 Frontend: Vercel hosting
   - 3.2 Backend: Supabase storage and PhaaS indicators
   - 3.3 Exfiltration scripts
4. **Attack Vectors**
   - 4.1 PIX payment redirection
   - 4.2 Card skimming via fake checkout API
5. **Tools and Methodology**
6. **Timeline**
7. **Evidence Collected**
8. **Takedown Actions**

---

## Outcome

Full evidence package (.zip with per-domain folders) submitted to:
- Vercel: abuse report
- Google Safe Browsing: phishing reports for all 3 domains
- PIX gateway provider: account block request
- Supabase: project and storage suspension request
- Brand management team alerted
- Police report and Banco Central notification recommended (short term)

---

## Author

**Thiago Yuji Lisse Nisizaka**
Blockchain Intelligence and OSINT Analyst
[linkedin.com/in/thgyuji](https://linkedin.com/in/thgyuji) | [github.com/thgyuji](https://github.com/thgyuji)

Pro-bono investigation. No sensitive personal, financial, or victim data is published in this repository.
