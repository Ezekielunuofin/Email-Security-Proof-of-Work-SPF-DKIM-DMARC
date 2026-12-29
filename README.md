
# Email Security Proof of Work — ezekielunuofin.online

**Ezekiel Unuofin** · Network & System Security · Nigeria  
Contact: hello@ezekielunuofin.online

> **In one sentence:** I configured SPF, DKIM and DMARC on my own domain so that Gmail, Yahoo and Microsoft can verify my mail is genuine — and, once enforcement is staged to `p=reject`, block fake mail sent using my exact domain. Every record below is public DNS, verified live on 29 December 2026, with a lookup link so you can check it yourself.

## Contents

- [The problem](#the-problem-anyone-can-write-your-domain-in-the-from-line)
- [Before and after](#before-and-after)
- [How the four records work together](#how-the-four-records-work-together)
- [1. MX — mail delivery](#1-mx--mail-delivery)
- [2. SPF — who may send as my domain](#2-spf--who-may-send-as-my-domain)
- [3. DKIM — cryptographic signature](#3-dkim--cryptographic-signature)
- [4. DMARC — policy and reports](#4-dmarc--policy-and-reports)
- [5. Test evidence](#5-test-evidence)
- [Rollout timeline](#rollout-timeline)
- [What this does and does not protect against](#what-this-does-and-does-not-protect-against)
- [Status summary](#status-summary)
- [How I handle client domains](#how-i-handle-client-domains)

## The problem: anyone can write your domain in the From line

Email was not built with identity checks. The visible **From** address is just text that the sending server writes. Without protection, any server in the world can send a message that appears to come from your exact domain — your name, your logo, a fake invoice with a different bank account — and the receiving system has no instruction to block it.

This is not theory. Business email compromise and fake-invoice fraud work exactly this way: the customer sees a familiar domain, trusts it, and pays the wrong account.

Four DNS records fix this. Each answers a different question:

| Record | Question it answers |
|---|---|
| **MX** | Where should mail for this domain be delivered? |
| **SPF** | Which servers are allowed to send mail for this domain? |
| **DKIM** | Can the receiver prove this message came from the domain and was not altered? |
| **DMARC** | What should receivers do with mail that fails those checks — and who gets told? |

## Before and after

| | Before (typical unprotected domain) | After (this domain) |
|---|---|---|
| SPF | Missing or broken — any server can claim to send for you | Single record listing only authorised senders |
| DKIM | Not signing — nothing proves the message is genuine | Every message cryptographically signed |
| DMARC | No policy — receivers have no instruction, you get no reports | Policy published, daily reports flowing, staging to enforcement |
| Fake invoice from your exact domain | Delivered like real mail | Fails checks; blocked at `p=reject` |
| Visibility | You never learn someone is spoofing you | Daily reports show every source sending as your domain |

## How the four records work together

```
flowchart LR
    A[Email sent claiming<br/>to be from my domain] --> B{SPF check<br/>Is the server authorised?}
    A --> C{DKIM check<br/>Is the signature valid?}
    B --> D{DMARC<br/>Did SPF or DKIM pass<br/>in alignment with the From domain?}
    C --> D
    D -->|Yes| E[Delivered normally]
    D -->|No| F[Policy applies:<br/>monitor, quarantine, or reject]
    F --> G[Daily report sent<br/>to domain owner]

```

DMARC passes when **either** aligned SPF **or** aligned DKIM passes — both together is the professional standard, and it is what this domain has.

## 1. MX — mail delivery

MX records point incoming mail to my provider, Zoho Mail. The numbers are priorities: lower is tried first; the others are backups.

```text
10  mx.zoho.com
20  mx2.zoho.com
50  mx3.zoho.com

```

Verify live: [MX lookup — ezekielunuofin.online](https://www.google.com/search?q=https://dns.google/query%3Fname%3Dezekielunuofin.online%26rr_type%3DMX)

## 2. SPF — who may send as my domain

SPF is a public list of servers authorised to send mail using my domain. Anything else fails the check.

```text
v=spf1 include:zohomail.com ~all

```

Piece by piece: `v=spf1` is the version. `include:zohomail.com` authorises Zoho's sending servers. `~all` means everything else is unauthorised (soft fail — the safe setting while monitoring).

Two mistakes I check for on every domain: **more than one SPF record** (which invalidates both), and **more than 10 DNS lookups** in the record (which makes SPF fail with a permanent error). This domain has exactly one record with one lookup.

Verify live: [TXT lookup — ezekielunuofin.online](https://www.google.com/search?q=https://dns.google/query%3Fname%3Dezekielunuofin.online%26rr_type%3DTXT)

## 3. DKIM — cryptographic signature

DKIM signs each outgoing email with a private key held by my mail provider. The matching public key sits in DNS, so any receiver can verify the signature and prove the message genuinely came from my domain, unchanged.

Published at `zmail._domainkey.ezekielunuofin.online` (`zmail` is the selector):

```text
v=DKIM1; k=rsa; p=MIGfMA0GCSqGSIb3DQEBAQUAA4GNADCBiQKBgQD1syeK3qwiA/hDOPCsmGupnyNP+OxDslf4mAgwegBUJwvv921bQlC+sjv81Zl2/k...

```

The full key is in the live record. DKIM keys are generated per domain by the provider — never typed by hand, never reused between domains.

Verify live: [DKIM lookup — zmail._domainkey.ezekielunuofin.online](https://www.google.com/search?q=https://dns.google/query%3Fname%3Dzmail._domainkey.ezekielunuofin.online%26rr_type%3DTXT)

## 4. DMARC — policy and reports

DMARC ties SPF and DKIM together. It tells receivers what to do with mail that fails, and asks them to send daily reports showing who is sending as my domain — legitimate or not.

Published at `_dmarc.ezekielunuofin.online`:

```text
v=DMARC1; p=none; rua=mailto:hello@ezekielunuofin.online

```

Piece by piece: `v=DMARC1` is the version. `p=none` is the policy — monitor only, block nothing yet. `rua=mailto:hello@ezekielunuofin.online` is where daily aggregate reports are delivered.

`p=none` is deliberate. It is step one, not the finish. The safe rollout is staged:

1. **`p=none` (monitoring)** — collect reports; confirm every legitimate sender (mailbox, website forms, invoicing tools, marketing platforms) passes SPF or DKIM.
2. **`p=quarantine`** — failing mail goes to spam; monitor again for anything legitimate being caught.
3. **`p=reject`** — failing mail is blocked outright. Exact-domain spoofing is now refused by Gmail, Yahoo and Microsoft.

Jumping straight to `p=reject` is how companies accidentally block their own invoices and password resets. The staging — and reading the reports between each step — is the professional part of the work.

Verify live: [DMARC lookup — _dmarc.ezekielunuofin.online](https://www.google.com/search?q=https://dns.google/query%3Fname%3D_dmarc.ezekielunuofin.online%26rr_type%3DTXT)

## 5. Test evidence

After publishing the records, I sent a test email from `hello@ezekielunuofin.online` to a Gmail inbox. It landed in the Primary inbox, and Gmail's "Show original" reported:

| Check | Result | What it proves |
| --- | --- | --- |
| SPF | ✅ PASS | The sending server is on my authorised list |
| DKIM | ✅ PASS | The cryptographic signature is valid against my published key |
| DMARC | ✅ PASS | SPF and DKIM align with my visible From domain under my policy |

The monitoring loop is also live: Google sends DMARC aggregate reports (`noreply-dmarc-support@google.com`) to my inbox, confirming how mail from my domain is being authenticated each day.

## Rollout timeline

| Date | Step |
| --- | --- |
| 22 Dec 2026 | Domain registered; Zoho Mail mailbox created |
| 22–23 Dec 2026 | MX, SPF, DKIM and DMARC records published; Gmail test showed SPF / DKIM / DMARC PASS |
| 23 Dec 2026 → | DMARC aggregate reports arriving from Google; monitoring at `p=none` |
| Next | Move to `p=quarantine` after report review, then `p=reject` |

## What this does and does not protect against

**It does:** stop criminals sending mail that appears to come from my exact domain, once DMARC reaches `p=reject`. A fake invoice "from" `ezekielunuofin.online` sent from a scammer's server fails SPF and DKIM, and receivers are instructed to block it.

**It does not:** stop look-alike domains (a misspelled version of my domain registered by someone else), compromised mailboxes, or phishing from free-mail addresses with a similar display name. Any provider promising more than this is overselling.

## Status summary

| Check | Status |
| --- | --- |
| MX published with backup priorities | ✅ Done |
| SPF — single record, authorised senders only | ✅ Done |
| DKIM — signing enabled, public key in DNS | ✅ Done |
| DMARC — published, reports flowing | ✅ Done |
| DMARC enforcement staging (`none` → `quarantine` → `reject`) | 🔄 In progress |
| Gmail authentication test | ✅ SPF PASS · DKIM PASS · DMARC PASS |

## How I handle client domains

During setup and staging, DMARC reports come to me so I can read them and move the policy from monitoring to quarantine to reject safely. Once enforcement is stable, the report address is handed over to the client or agency, unless they want ongoing monitoring. DNS changes are made through delegated access or guided changes — I never ask for passwords — and every change is documented before and after.

---

*This is my own domain, configured by me as documented proof of the process. The same steps apply to any business domain, with the sender inventory and staging schedule adjusted to that business.*

