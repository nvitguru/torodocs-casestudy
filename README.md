<!--
  PORTFOLIO CASE STUDY — fill the two placeholders below, then this is ready to publish publicly.
  Search for: [YOUR NAME]  and  [your-email-or-linkedin]
-->

<p align="center">
  <img src="assets/logo.png" alt="ToroDocs" width="120">
</p>

<h1 align="center">ToroDocs</h1>
<p align="center"><strong>E-signatures, minus the bull.</strong></p>

<p align="center">
  A production, multi-tenant electronic-signature SaaS — upload a document, place fields, send it for
  legally-binding signature, and get back a tamper-evident sealed PDF with a public verification page.
</p>

<p align="center">
  🌐 <a href="https://torodocs.com">torodocs.com</a> &nbsp;·&nbsp; 🟢 Live in production with real payments &nbsp;·&nbsp; 🏢 ToroDocs LLC
</p>

![ToroDocs](assets/hero.png)

> **This is a portfolio case study.** It describes the product and the engineering behind it. The full
> application source is **private and proprietary** — available for review on request (see [below](#-source-access)).

---

## At a glance

| | |
|---|---|
| **What** | Self-serve DocuSign/SignNow alternative for solo professionals and SMBs |
| **Type** | Multi-tenant B2B SaaS, live with real Stripe payments |
| **My role** | Sole architect & full-stack engineer — product, backend, frontend, infra, ops |
| **Stack** | Laravel (PHP 8.3) · MySQL · Redis · Stripe · Sanctum · TCPDF/FPDI · Bootstrap 5 · self-hosted PDF.js |
| **Scope** | Auth, document editor, signing flow, PKCS#7 sealing + verification, team billing, REST API, webhooks, admin console, WordPress + Zapier integrations |
| **Compliance** | U.S. ESIGN Act & UETA — consent gate, audit trail, digitally-signed sealed PDFs |

---

## What it does

1. **Upload & prepare** — drop in a document; it's normalized to PDF, then you place fields (signature, initials, date, text, checkbox) in a drag-and-drop editor built on self-hosted PDF.js.
2. **Send** — bundle the document into an *envelope* for one or more recipients, in parallel or sequential routing order. Each recipient gets a unique signing link.
3. **Sign** — recipients draw/type/upload a signature after an ESIGN/UETA consent gate. Every view, consent, sign, and decline is timestamped with IP and user-agent.
4. **Seal** — once everyone signs, the document is flattened, **digitally signed (PKCS#7)**, fingerprinted (SHA-256), and a **Certificate of Completion** is appended with the full audit trail.
5. **Verify** — anyone can independently confirm a sealed document's integrity at a public `/verify` page.

<p align="center">
  <img src="assets/certificate-of-completion.png" alt="Certificate of Completion" width="720"><br>
  <em>The auto-generated Certificate of Completion, stamped inside the signed byte-range of every sealed PDF.</em>
</p>

---

## Architecture

```mermaid
flowchart TD
    subgraph Client
      UI[Marketing site + App UI<br/>Bootstrap 5 · PDF.js editor]
      SIGN[Public signing pages]
    end
    subgraph App[Laravel application · multi-tenant by Team]
      AUTH[Fortify auth<br/>verify-before-login]
      DOCS[Documents & field placement]
      ENV[Envelopes & recipients]
      SEAL[Seal service<br/>TCPDF/FPDI · PKCS#7 · SHA-256]
      API[REST API v1<br/>Sanctum team tokens]
      HOOKS[Outbound webhooks<br/>HMAC-signed]
      BILL[Stripe billing<br/>metered overage]
      ADMIN[Admin console]
    end
    subgraph Infra
      MYSQL[(MySQL)]
      REDIS[(Redis · queues)]
      SPACES[(Object storage<br/>sealed PDFs, private)]
      STRIPE[[Stripe]]
      MAIL[[Transactional email]]
    end
    UI --> AUTH --> DOCS --> ENV --> SEAL
    SIGN --> ENV
    SEAL --> SPACES
    ENV --> HOOKS
    API --> ENV
    BILL --> STRIPE
    App --> MYSQL
    App --> REDIS
    SEAL -. queued .-> REDIS
    App --> MAIL
    WP[WordPress plugin] --> API
    ZAP[Zapier app] --> API
    HOOKS --> ZAP
```

Every resource is **team-scoped** — a personal Team is created at registration, and all documents,
envelopes, billing, and API tokens belong to a Team. This makes the app multi-tenant from day one
without a separate "organization" bolt-on later.

---

## Engineering highlights

### 🔏 Tamper-evident sealing that actually verifies
The sealed PDF is the product's legal backbone, so its integrity is non-negotiable. The seal pipeline
flattens the completed document, stamps signatures and a Certificate of Completion, then applies a
**PKCS#7 digital signature over the entire file**. Two properties I held as invariants:

- **Everything visible is inside the signature.** The certificate and any stamped content are drawn
  *before* signing, so they fall within the signed `ByteRange` — you can't add a logo or a line after
  the fact without breaking verification.
- **Resolution independence.** Field positions are stored as page fractions (0–1, top-left origin), not
  pixels, so a field lands in the same spot regardless of the source PDF's dimensions or DPI.

Verification is provable, not decorative: a sealed file's signature validates in any PDF reader
(Acrobat/Preview) *and* against a public `/verify` page backed by the stored SHA-256.

### 🔑 A freemium growth engine, gated by design
ToroDocs is designed to spread through the tools people already use. The **WordPress plugin** and
**Zapier app** work on **every plan, including free** — but the API cleanly separates *core*
capabilities (send, status, download) from *advanced* ones (webhooks), so the free tier is genuinely
useful while paid tiers unlock more. A single config flag flips the whole strategy on:

```php
// Core API for everyone; advanced features stay paid.
$coreForAll = config('integrations.core_api_for_all');   // freemium switch
$canUseCore = $team->hasFeature('api') || $coreForAll;   // send / status / download
$canUseWebhooks = $team->hasFeature('api');              // advanced, paid only
```

### 🧩 A public REST API + signed webhooks
A versioned `/api/v1` authenticated with **Sanctum tokens minted on the Team** (so a token *is* the
tenant), with read/write ability scoping and idempotency keys on writes. Outbound webhooks are
**HMAC-signed** (timestamp + signature header) with retries and auto-disable on repeated failure — the
same event stream the Zapier triggers subscribe to.

### 💳 Predictable metered billing
Stripe team subscriptions with a transparent model — a fixed base per tier plus a metered
per-document overage — instead of surprise usage walls. The document limit is enforced server-side at
send time, and fee/overage math has a single source of truth in config.

### ✅ Verification-first testing
A comprehensive Pest suite covers the parts that must never regress — the seal/verify pipeline, the
signing flow and its no-cross-user guard, billing math, and the public API contract. The rule I worked
by: **if reality and folklore disagree, the code wins** — every documented claim was checked against it.

---

## Integrations (the "exposure" layer)

| Integration | What it does | Distribution |
|---|---|---|
| **WordPress plugin** | Send any ToroDocs template for signature from the WP dashboard, or auto-send on a Gravity Forms submission. A thin, secure client over the REST API. | Submitted to the WordPress.org plugin directory |
| **Zapier app** | REST-hook triggers (envelope sent/completed, recipient signed), a *Create Envelope* action, and a *Find Template* search. | Built on the Zapier Platform |

<p align="center">
  <img src="assets/wordpress-plugin.png" alt="WordPress plugin — Send for Signature" width="720"><br>
  <em>The WordPress plugin's "Send for Signature" screen.</em>
</p>

---

## Selected engineering lessons

- **Digital signatures are unforgiving about ordering.** Anything you want covered by the signature has
  to exist before you sign; I proved the seal end-to-end with `openssl cms -verify` over the real
  `ByteRange` rather than trusting that "it looked fine."
- **Multi-tenancy is cheapest when it's the default.** Scoping everything to a Team from the first
  migration avoided a painful retrofit later.
- **A freemium funnel breaks silently at its narrowest point.** The API opened to free users, but the
  UI entry point to *create a key* was still gated — a reminder that a growth strategy is only as open
  as its least-open step.

---

## 🔒 Source access

The complete source is kept in a **private repository** for confidentiality (it's a live product with
real customers and payments). I'm happy to walk through it or grant read access for evaluation —
just reach out.

## About

Designed, built, and operated end-to-end by **[YOUR NAME]** — full-stack product engineering, from the
signing cryptography to the Stripe billing to the deployment.

📫 **[your-email-or-linkedin]** &nbsp;·&nbsp; 🌐 [torodocs.com](https://torodocs.com)

---

<sub>© 2026 ToroDocs LLC. This case study (text and images) and the ToroDocs application are proprietary.
Shared for portfolio review; see <a href="LICENSE">LICENSE</a>.</sub>
