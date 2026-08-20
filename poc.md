# Trust & Safety Platform — Business & Technical Requirements Document

**Working name:** TrustShield (placeholder — pick your own brand)
**Scope:** Module A — Product Marketplace Listing Scam Detector + Module B — Local Business Trust Aggregator, built as the first two products in a multi-module subscription platform.

**Product decision:** build one narrow, evidence-led MVP before presenting this as a multi-module platform. The recommended first wedge is an Australian product-marketplace listing safety check for people making a high-stakes online decision. Module B remains a deliberately designed second module, not parallel build work.

---

## 1. Executive Summary

Rather than building two standalone tools, build **one platform with a shared trust/verification engine** and multiple subscribable modules on top. Module A and Module B share the same core capabilities (text pattern classification, identity/registration verification, review authenticity scoring, explainable scoring UI, community reporting). That shared core is your moat: every module you add gets cheaper to build and makes the whole platform more valuable, which is the actual mechanism for "why people come to you and trust you" — not any single feature.

```mermaid
flowchart TB
    subgraph Core["Shared Trust & Safety Core (built once)"]
        NLP[Scam-language classifier]
        IMG[Image similarity engine]
        VER[Identity/registration verifier]
        REV[Review authenticity scorer]
        EXP[Explainable scoring + LLM narration]
        REP[Community reporting/feedback loop]
    end
    Core --> A[Module A: Listing Scam Detector]
    Core --> B[Module B: Local Business Trust Aggregator]
    Core --> C[Module C (future): Inbox Guardian]
    Core --> D[Module D (future): B2B Verification API]
```

---

## 2. Demand Validation — is this a real problem?

Publicly reported, verifiable signals (figures are indicative/publicly reported and change year to year — validate current numbers before quoting them externally):

- **Scale of scams**: ACCC's Scamwatch / Targeting Scams reporting has consistently shown billions of dollars in annual reported scam losses in Australia, with online marketplace and classified-listing scams recurring as named categories every year.
- **Regulatory recognition of fake reviews as a real harm**: the US FTC finalized a rule in 2024 explicitly banning fake reviews and testimonials — regulators consider this significant enough to legislate against, which validates the review-authenticity problem is real and monetizable (compliance tools become sellable to businesses, not just consumers).
- **Underreporting for small business**: small businesses are known to underreport fraud losses (reputational embarrassment, no dedicated fraud/security function to log it), meaning official stats likely *understate* true exposure — the addressable pain is probably larger than headline numbers suggest.
- **Existing tools ignore the SMB/consumer middle**: Abnormal AI and IRONSCALES explicitly market to enterprises (Fortune 500 case studies, SOC teams, annual contracts). WOT/ScamAdviser are generic, ad-supported, and score whole domains, not individual listings or local businesses. Nobody sits in the middle serving individual buyers and small businesses with an explainable, per-decision trust score.

**Conclusion: yes, demand is real and documented.** The gap is not "does the problem exist" — it's "nobody has packaged the existing public data into one affordable, explainable, point-of-decision product."

## 2.1 Product Positioning and Initial Wedge

The product must not claim to decide whether a business or listing is legitimate. It helps a person make a safer decision by showing **verifiable signals, detected patterns, confidence, and the next safe step**. That is both more credible and safer than a universal "trust score."

| Audience | Moment of need | Initial job to be done | Product value |
|---|---|---|---|
| Marketplace buyer | Before sending payment, ID or a deposit | "Help me identify what I should verify before I act." | A fast evidence-led safety check plus an action checklist |
| Local-service customer | Before requesting a quote or hiring a trade | "Help me compare providers without blindly trusting star ratings." | Registration status, visible review-source context and neutral credibility signals |
| Small local business | When customers question its legitimacy | "Help me prove the information I can substantiate." | A claimable profile, verification evidence and a correction path, never paid ranking |

**Recommended initial category:** product marketplace/classified listings, starting with one category where buyers make a meaningful payment before receiving an item. Good candidates are used cars, consumer electronics, event tickets or pets. Restrict the PoC to manually pasted text and user-supplied images. It avoids depending on marketplace scraping or an extension before the core signals prove useful. Only add a browser extension for a named source after its Terms of Service and technical integration path have been reviewed.

**Differentiator:** not another review directory. It is an independent **Decision Safety Check** that presents: (1) source-linked facts, (2) pattern flags, (3) confidence/coverage, (4) what was not checked, and (5) a short "verify before proceeding" checklist. This creates a reason to return even when the result is green: the product teaches and records a repeatable safer-decision workflow.

## 3. Is there a real resource gap small businesses can't access?

This is the most important question to get right before building, and the honest answer is nuanced:

- The **raw data is mostly free and public already**: ABN/business registration lookups, Google Places reviews, Scamwatch reports, WHOIS domain age — none of this is locked away or proprietary.
- What small businesses/consumers **actually lack** is:
  1. **Time and technical skill** to manually cross-check 4–5 sources before trusting a listing or a tradie.
  2. **An aggregated signal at the moment of decision** — nobody combines these sources into one score shown right where the decision is made (on the listing page, on the search result).
  3. **Affordable enterprise-grade tooling** — Abnormal/IRONSCALES-class detection exists, but it's priced and packaged for organizations with IT/security teams and annual contracts, not a sole trader or a 5-person business.

So the "resource gap" is real, but it's a **gap in aggregation, affordability, and UX — not a gap in data availability**. That's actually good news for you: it means your moat isn't a secret data source (which would be hard/risky to acquire), it's the AI-driven aggregation, scoring, and explanation layer — which is exactly the kind of thing your AI skillset is suited to build. Be careful not to over-promise "exclusive data" in your marketing; sell the aggregation/explanation/trust as the value, not access to secret information.

## 4. Where AI is actually used (confirming the AI component)

| Component | AI/ML technique | Why AI (not just rules) |
|---|---|---|
| Scam-language detection in listings/emails | Fine-tuned text classifier or few-shot LLM prompting | Scam phrasing evolves constantly; a static keyword list goes stale in weeks |
| Duplicate/stolen photo detection | Perceptual image hashing + embedding similarity (CNN-based) | Needs to match near-duplicates (cropped, resized, filtered), not just exact copies |
| Fake-review-cluster detection | Anomaly detection on review timing/text-similarity bursts | Statistical/ML pattern, not a simple rule |
| Plain-language score explanation | LLM (local or hosted) generating a short human-readable reason | Turns raw scores into something a non-technical user trusts and understands |
| Price anomaly detection | Simple statistical/ML outlier detection vs product category, condition and region median | Improves over time as more data is collected |

This is a legitimate AI product, not "AI-washing" — but keep the LLM usage scoped to **explanation and classification**, never to "final verdict with no evidence shown." Always show the underlying signals (this is also your differentiation vs black-box competitors like Trustpilot).

## 5. Phased Build Plan

### Phase 1 — Home Lab PoC (what you build first, on your own PC)
Goal: prove the scoring logic and UX work on a small, manually curated dataset — no cloud spend required.

- Minimum hardware: any PC with 16GB+ RAM, a modern CPU; a GPU (even a mid-range consumer one, 8GB+ VRAM) helps if you run a local LLM, but is not mandatory — you can use small quantized models on CPU or call a hosted API sparingly during PoC.
- Run everything locally: Postgres in Docker, Python backend, a local open-weight LLM via Ollama (e.g., Llama 3 8B or similar) for explanation text, so there is **zero per-request cost** while you validate the idea.
- Data: manually collect 100–300 real listings (legitimate + known scam examples from Scamwatch published examples) and 20–50 local businesses (public reviews + ABN lookup) to build your first labelled dataset.
- Output of Phase 1: a working local demo (CLI or simple local web UI) you can screen-record to show early users/investors, plus a labelled dataset you own.

### Phase 2 — Cloud MVP (only after Phase 1 validates the scoring is useful)
- Move backend to a small cloud VM or serverless platform, keep Postgres (add `pgvector` extension for similarity search instead of a separate vector DB), add a public-facing web app and browser extension, open limited public signups.

### Phase 3 — Platform / Multi-Module Subscription
- Add modules (Inbox Guardian, B2B verification API) behind one account and one billing system; cross-sell existing users; open a B2B API tier for marketplaces/portals wanting to embed your score.

## 6. Functional Requirements

### Module A — Listing Scam Detector
- FA1: Given a listing URL or pasted text, extract title, description, price, location, images.
- FA2: Classify description text for scam-pattern likelihood (score 0–100 + top contributing phrases).
- FA3: Check listing images against a stored hash index for duplicates/reuse across other listings.
- FA4: Compare price against a rolling median for the same product category, condition and region; flag statistical outliers.
- FA5: Aggregate into a single Red/Amber/Green badge with a plain-language explanation.
- FA6: Allow users to submit a report ("this was/wasn't a scam") to improve the model over time.
- FA7: Browser extension overlay for supported sites; standalone "paste a URL" web checker for everyone else.
- FA8: Show a separate **coverage/confidence** label (for example, High / Limited) based on the number and freshness of usable signals. A low-risk result with limited data must never read as an endorsement.
- FA9: Provide next-step safety guidance specific to the triggered signals, such as "verify ownership through the official agent channel before paying". It must not tell users to transfer funds, make an accusation, or guarantee safety.
- FA10: Preserve an evidence record for every flag: source type, detection time, model/rule version, and user-visible wording.

### Module B — Local Business Trust Aggregator
- FB1: Search/browse local businesses by category + suburb.
- FB2: Pull public review data (Google Places API, Facebook Page API where permitted) per business.
- FB3: Verify business registration (ABN Lookup API or local equivalent) and display verification status.
- FB4: Detect review-authenticity red flags (burst patterns, near-duplicate review text, rating discontinuities).
- FB5: Compute an explainable Trust Score with a visible breakdown of each contributing signal.
- FB6: Business self-serve claim flow (verify via ABN match + phone/email OTP) and a basic analytics view for claimed businesses.
- FB7: No pay-to-rank — paid tiers unlock verification/analytics only, never score manipulation (state this publicly; it's your core trust claim).
- FB8: Clearly distinguish government registration verification from service-quality claims. An active ABN establishes registration evidence only; it is not an endorsement of workmanship, reliability or safety.
- FB9: Make business search and displayed source data compliant with each source's terms, including required attribution and links. If a source cannot be stored or displayed under its terms, use it only transiently or exclude it.

### Shared / Platform-level
- FS1: Single user account/login across all modules.
- FS2: Central admin dashboard for you to review flagged edge cases and retrain models.
- FS3: Public, plain-English "how our score works" page — required for trust positioning, not optional.
- FS4: Appeals/dispute process for a business or listing owner who disputes a score (see Section 8, defamation risk).
- FS5: Moderated report workflow: unverified user reports are private moderation signals only and cannot directly change a public result. A report needs status, evidence, reviewer decision and audit trail.
- FS6: Score/version transparency: publish the current factor list, factor weights/ranges, known limitations and date last refreshed; retain the version used for every result.

## 7. Non-Functional Requirements

- **Security (OWASP)**: input validation/sanitization on all scraped/user-submitted content before storage or rendering (stored XSS risk from listing text/images); rate-limit public endpoints; never execute or render raw HTML from scraped sources.
- **Privacy**: minimize retention of personal data in reviews/emails; if Module C (Inbox Guardian) is ever added, store only classification metadata, not full email bodies.
- **Data source compliance**: use official APIs (Google Places API, Facebook Graph API) under their terms rather than scraping directly where an API exists; scraping sites without an API (e.g., some classifieds) carries ToS/legal risk — review each source's terms before ingesting it.
- **Explainability**: every score must show its inputs; no unexplained "black box" number.
- **Availability**: PoC has no uptime requirement; Cloud MVP should target simple single-region reliability, nothing enterprise-grade yet.
- **Accessibility and safety UX**: present result colour together with text, evidence and next steps; do not rely on red/amber/green alone. Make limitations visible before a user acts on a result.
- **Data provenance**: record source, collection method, collection time, permitted retention period and attribution obligation for every external-data field. Expire or refresh data according to its source terms.
- **Human-in-the-loop**: no high-impact public change may be made solely from a user report or an LLM output. Content disputes, appeals and low-confidence edge cases require a human review decision.

## 8. Risks & Mitigations (read this before launching publicly)

| Risk | Mitigation |
|---|---|
| **Defamation exposure** — publicly scoring a real business/listing poorly | Always show evidence/sources for a score; provide a clear dispute/appeal process; add a visible disclaimer ("informational, not a determination of wrongdoing"); avoid definitive language like "this is a scam" — use "shares characteristics with known scam patterns." |
| **ToS violations from scraping** | Prefer official APIs; read and respect each source's ToS; avoid scraping sites that explicitly prohibit it. |
| **False negatives/positives causing real harm** | Clear disclaimers, human appeal path, continuous model feedback loop, don't market it as guaranteed protection. |
| **Fake-review-cluster detection wrongly flags a genuinely popular business** | Weight it as one signal among several, never the sole determinant of the score. |
| **Privacy/data handling if you ever touch emails (Module C later)** | Read-only scopes, metadata-only storage, clear consent flow. |

None of this is "financial/legal/medical" advice in the regulated sense, but scoring real businesses/listings does carry ordinary defamation/ToS risk — manageable with the mitigations above, not a reason to avoid the idea.

## 9. Architecture

### Phase 1 — Home Lab PoC
```mermaid
flowchart LR
    UI[Local web UI / CLI] --> API[Python FastAPI backend]
    API --> NLPm[Text classifier - scikit-learn/HF model]
    API --> IMGm[Image hash index - imagehash lib]
    API --> LLMm[Local LLM via Ollama - explanations]
    API --> DB[(Postgres in Docker)]
```

### Phase 2 — Cloud MVP
```mermaid
flowchart LR
    Ext[Browser extension] --> LB[API on small VM / Cloud Run]
    Web[Web app] --> LB
    LB --> NLPm[Classifier service]
    LB --> IMGm[Image similarity - pgvector]
    LB --> LLMm[Hosted or self-hosted LLM]
    LB --> DB[(Managed Postgres + pgvector)]
    LB --> Ext2[External APIs: Google Places, ABN Lookup]
```

## 10. Resources & Tooling (mostly free at PoC stage)

| Need | PoC (home lab) | Cloud MVP |
|---|---|---|
| Compute | Your existing PC | Small VPS (Hetzner/DigitalOcean) or serverless (Cloud Run) |
| Database | Postgres in Docker (free) | Managed Postgres w/ pgvector (~$15–25/mo) |
| LLM | Local via Ollama (free, uses your hardware) | Local model on a GPU VM, or pay-per-token hosted API |
| Business verification | ABN Lookup API (free, AU government) | Same |
| Review data | Google Places API (free tier credit) | Same, monitor quota |
| Image similarity | `imagehash` Python library (free) | Same + pgvector for scale |
| Domain/SSL | Not needed yet | Domain (~$15–20/yr) + Cloudflare free SSL/CDN |
| Monitoring | Local logs | Free tiers: Sentry, Grafana Cloud |
| Notifications (OTP for business claim) | Skip for PoC | Twilio/SendGrid free tier initially |

## 11. Indicative Costing

**Phase 1 — Home Lab PoC: ~$0–20 total**
Everything runs on hardware you already own using free/open-source software. Only optional cost is a domain name if you want a placeholder landing page early.

**Phase 2 — Cloud MVP: roughly $50–150/month at low traffic** (indicative, varies by provider/usage — validate against current provider pricing before committing)
- Small VM or serverless compute: $10–40/mo
- Managed Postgres: $15–25/mo
- Domain: ~$1.5/mo amortized
- API usage (Google Places, others) within free tiers initially: $0, then usage-based
- LLM cost: $0 if self-hosting an open-weight model on your VM; otherwise a pay-per-token hosted API, budget $20–100/mo depending on volume
- Email/SMS for OTP: free tier initially

**Cost-control requirement:** enforce an account-level Google Maps budget cap and alert at 50%, 80% and 100% of the monthly budget. Current pricing is SKU/event-based, rather than a simple universal free allowance, so estimate cost using the exact search/details SKU required before onboarding a new region or data-refresh schedule.

**Phase 3 — Scale-up**: costs become usage-driven (API calls, storage, LLM tokens) — defer detailed budgeting until you have real usage data from Phase 2.

## 12. Multi-Module Platform Strategy ("provider of multiple components")

Building this as a **platform with subscribable modules** rather than one app is the right instinct — it directly supports the trust/visibility goal:

- **Shared core = compounding moat**: the classifier, verification engine, and explanation layer built for Module A/B directly reduce the build cost of every future module (Inbox Guardian, B2B API, etc.).
- **Single account, tiered subscriptions** (illustrative structure, validate pricing against real usage/willingness-to-pay before finalizing):
  - **Free**: limited listing checks/month, basic business search
  - **Starter** (consumer): unlimited listing checks, browser extension, claim your own business trust profile
  - **Business**: analytics for claimed business profiles, priority verification
  - **B2B/API**: license the scoring engine to marketplaces/portals wanting an embedded "Verified" badge — this is likely your highest-margin tier long-term
- **Brand positioning**: market yourself as "the independent trust & safety layer for online buying and local services," not as one narrow tool — this is what makes people come back across multiple use cases and builds durable trust versus a single-purpose competitor.
- **Cross-sell flywheel**: a consumer who uses the Listing Scam Detector is a natural lead for the Business Trust Aggregator (when they later search for a local tradie), and vice versa — one login, one brand, compounding data.

## 13. Success Criteria Before Moving to Cloud

Validate these on the home-lab PoC before spending on cloud infrastructure:
- Classifier achieves meaningfully better-than-chance accuracy on a held-out labelled test set (define your own target, e.g., materially outperform a keyword-only baseline).
- At least a handful of real (non-you) users find the explanation output genuinely useful/trustworthy in informal testing.
- You can articulate, from real test data, at least 2–3 concrete cases where your aggregated score caught something a single source (just Google reviews, or just ABN lookup alone) would have missed — this is your evidence for the "why trust us" pitch.
- At least 15 target users complete a structured usability test; at least 10 can correctly explain what a green, amber and limited-confidence result means. This tests whether the interface earns trust without creating dangerous over-trust.
- The baseline classifier is evaluated against a fixed, date-versioned held-out dataset. Record precision, recall, false-positive rate and coverage separately for the selected marketplace product category; do not publish performance claims until this exists.
- Conduct 10 discovery interviews with marketplace buyers and 10 with local businesses before building paid tiers. Capture current verification workflow, willingness to pay and the exact action they would take after a flagged result.
- Validate the full data-use path for every launch source: collection method, retention, required attribution, source link, removal/refresh rules and owner.

## 13.1 First-Month Demand and Onboarding Test

**Reality check:** a website with a good scam model does not automatically get a footprint. This is an intermittent, high-anxiety use case: a person must notice the service, trust an unknown brand, use it before acting, and have enough time to provide listing information. A broad platform with two modules will almost certainly have no meaningful organic traffic in its first month. Treat the first month as a demand experiment, not a launch.

### The smallest offer to test

Offer a free, no-account **Marketplace Listing Safety Check** for one narrow audience: buyers of one selected product category. The user pastes a listing's text, stated price and screenshots/images. Return a one-page report with observed signals, coverage, limitations and a verification checklist. Do not require a browser extension, marketplace login, URL scraping, business directory account or payment in this test.

This removes the largest onboarding friction: the customer does not need to grant access, learn a new workflow, or believe a black-box score. A manual/hybrid report is acceptable for the first 15–30 users; the goal is to learn which signals and wording make people act, not to prove automation immediately.

### Acquisition channels to validate before building

Do not assume SEO or social posts will work in month one. Secure access to at least two concrete channels before investing the full month:

| Channel | Low-cost first action | Evidence of access |
|---|---|---|
| Local buy/sell groups for the selected category | Ask group admins for permission to offer a limited free safety-check pilot; publish useful checklist content, not promotional spam | Written approval or a scheduled post |
| Category communities | Contact used-car, consumer-electronics, ticketing or pet-owner communities relevant to the chosen category | A named contact agrees to circulate the form |
| Consumer-safety groups | Offer anonymised insight from the pilot and ask to test the checklist | A partner agrees to introduce at least five users |
| Marketplace buyers you already know | Directly recruit participants for a 15-minute observed test | Ten confirmed interviews, not vague interest |

### 30-day experiment and decision gates

| Period | Action | Continue only if |
|---|---|---|
| Days 1–5 | Speak to 10 prospective users before feature build. Show a mock report and ask them to describe their existing verification process. | At least 5 have recently faced this decision and say they would submit a real listing or return for a future one. |
| Days 6–10 | Create a simple landing page/form and produce the first reports manually or with the local PoC. No login and no cloud platform required. | At least 2 acquisition channels agree to share it, or you can directly recruit 15 target users. |
| Days 11–20 | Process 15–30 real submissions. Ask users what action changed because of the report, whether they understood limitations, and whether they would share it. | At least 30% complete the check after opening the form; at least 40% say a specific signal/checklist item changed or confirmed their next action. |
| Days 21–30 | Test a small willingness-to-pay or referral question: "$5 for an instant report" or "would you share this with someone currently searching?" Do not charge until the value is clear. | At least 3 people volunteer payment intent or at least 5 independently refer/share without being prompted repeatedly. |

**Stop / pivot criteria:** pause the automated product build if you cannot recruit 15 relevant people through direct outreach and two channels, or if users consume reports but cannot name an action they would take differently. In that case, interview the non-users and pivot the offer, audience or channel before writing more model/extension code. Lack of response is useful evidence, not a failure of engineering.

**What counts as a footprint in month one:** not thousands of visitors. It is 15–30 real target users, several report-driven decisions, a repeatable way to reach the next 50 people, and one channel owner willing to introduce the product. That is enough evidence to justify a cloud MVP; absent that, it is not.

## 14. Premortem — "It's 12 months later and this failed. Why?"

Assume the platform shut down or stalled a year from now. Working backward, these are the most plausible causes, ranked by likelihood, with the preemptive action already reflected (or to be added) in this plan.

### 14.1 Most likely causes of failure

1. **Solo-founder bandwidth collapse** — building two AI-scoring modules, a browser extension, external API integrations, and a subscription business simultaneously is a lot for one person alongside other commitments. This is the single biggest risk, bigger than any technical or market risk.
   - *Mitigation*: the phased plan (Section 5) exists specifically to avoid this — do not start Module B or the browser extension until Module A's PoC has been validated end-to-end. Resist scope creep into Module C/D until Module A+B are live and used by real people.

2. **Cold-start data problem never actually gets solved** — the classifier and review-authenticity scorer need real labelled data to be credible, but you'll have very little at launch. If early scores are noisy or wrong publicly, the "trust" positioning backfires immediately (a trust product that's visibly wrong once loses credibility fast, worse than a generic product being wrong).
   - *Mitigation*: keep Phase 1 explicitly private/local (Section 5) until precision on a held-out test set is good enough to show real users informally first; do not open public signups until Section 13's success criteria are met.

3. **Nobody claims/verifies their business (Module B chicken-and-egg)** — trust aggregators live or die on two-sided adoption: businesses won't claim profiles until consumers are searching, consumers won't search until there's coverage. Angi/Thumbtack solved this with years of sales-driven lead-gen spend you won't have.
   - *Gap in current plan*: not yet addressed. **Action to add**: launch Module B pre-populated (you compute scores from public data without requiring claiming), so there's useful content on day one even with zero claimed businesses — claiming becomes an upgrade, not a prerequisite.

4. **A defamation complaint or takedown demand arrives before you have a process for it** — Section 8 lists this risk, but the mitigation (appeal process) is not yet a required *pre-launch* gate, just a listed feature.
   - **Action**: promote "dispute/appeal process live and tested" to a hard pre-launch requirement, not a nice-to-have, before Module B goes public with real business names.

5. **Google Places / Facebook Graph API access gets restricted or becomes too costly at scale** — the whole review-aggregation model depends on third-party API goodwill and pricing, which you don't control and can change with no notice.
   - **Action**: track Google Places API usage cost per business profile from day one of Phase 2 so you know your unit economics before scaling, not after; keep the review-fetch code isolated behind one interface (already reflected in the technical doc's `review_fetch.py` module boundary) so a source can be swapped without a rewrite.

6. **Local LLM quality is too weak for coherent explanations, undermining the "explainable" differentiator** — small quantized models can produce inconsistent or subtly wrong summaries.
   - *Mitigation already planned*: the technical doc constrains the LLM to narration-only of pre-computed scores with a post-check filter (Section 7.5) — keep this constraint strict; do not let the LLM see raw unstructured data and free-form reason, which is where hallucination risk concentrates.

7. **A well-funded incumbent (Google, Meta, or a Trustpilot/Angi feature launch) copies the "explainable score" idea** — the individual techniques (ABN check, review burst detection) are not defensible IP.
   - *Mitigation*: the actual defensibility is the labelled dataset and community-reporting feedback loop compounding over time (Section 4), plus being the *independent, non-marketplace-owned* scorer — lean into that positioning explicitly in marketing, since an incumbent scoring its own listings/reviews has an inherent conflict of interest you don't have.

8. **Monetization never materializes because the free tier satisfies most users** — a common trust-tooling failure mode (see Fakespot, which never found a standalone consumer revenue model and was shut down after acquisition, per Section noting its 2024 shutdown).
   - **Action**: prioritize the B2B API tier (Section 12) earlier than originally sequenced — selling the verified-badge API to a handful of small classifieds/portal sites may be more reliably monetizable than consumer subscriptions, and validates revenue before over-investing in consumer growth.

9. **The product trains users to over-trust a green score** — someone suffers harm after treating an incomplete scan as an approval. This is especially damaging because the product's name and visual language imply safety.
   - **Action**: rename outputs to "signals detected" and "coverage" rather than "safe"; test comprehension with users; make the next-step checklist persist for every result, including green; log and review situations where a user says the result was misleading.

10. **The review directory becomes non-compliant or unviable because source data cannot be retained or displayed as planned** — Google Places has caching restrictions and mandatory attribution, author and source-link requirements when reviews are shown. A design based on copying review text into a permanent independent database can fail before market validation.
   - **Action**: treat each source as a contract-bound adapter. Launch Module B first using registration facts and business-supplied/consented proof, then add review sources only where the display, storage, attribution and refresh design passes a source-specific compliance checklist.

11. **Reports become a weapon for competitors or unhappy customers** — a public "report scam" button can be gamed, leading to false claims and expensive moderation.
   - **Action**: reports are private, rate-limited and never published automatically. Require evidence categories, use trust-weighted moderation queues, and expose only independently supported signals in public results.

### 14.2 Acquisition and Onboarding Premortem — "We built for a month and nobody cared"

This is the more likely early failure mode than an ML defect. Assume the one-month PoC received little attention or no repeat use.

1. **There was no distribution path, only a website** — organic search and generic social posts deliver almost no qualified traffic to a new, unknown trust brand; buyers default to the marketplace, Google and advice from people they know.
   - *Early warning*: you cannot name two group admins, partners or communities that will share the pilot before building.
   - *Countermeasure*: secure two channel commitments in Days 1–10. Do outreach before feature work and treat this as a hard go/no-go gate.

2. **The product asks for effort at exactly the wrong moment** — a buyer is trying to close a deal quickly; copying text, images and a URL into a separate app can feel like extra work, particularly when the result is uncertain.
   - *Early warning*: users begin the form but abandon before submitting, or ask "why can't I just use the listing link?"
   - *Countermeasure*: Phase 1 accepts the minimum input needed (pasted text plus optional screenshot), requires no account, gives a result in under two minutes, and explains up front what it can and cannot check. Automate only the inputs proven worth collecting.

3. **An unknown brand is not trusted with a high-stakes decision** — people may think an unfamiliar site is itself risky or may fear that submitting a listing exposes their search activity.
   - *Early warning*: interviewees ask who operates it, what happens to their data, or decline to submit a real listing.
   - *Countermeasure*: publish a short transparent methodology, no-login privacy statement, visible source links and limitations; distribute first through trusted intermediaries rather than paid advertisements alone.

4. **The output is interesting but does not change behaviour** — a generic red/amber indicator may generate curiosity without being useful enough to revisit, recommend or pay for.
   - *Early warning*: users say "nice idea" but cannot identify a verification action they will take.
   - *Countermeasure*: measure action change, not likes. Every report must include a specific verification step related to its evidence, and the interview must ask what the person did next.

5. **The initial audience has the problem but no willingness to pay** — marketplace buyers may only need the tool once, making a consumer subscription a poor first revenue model.
   - *Early warning*: users value the report but reject even a small one-off amount and do not refer it.
   - *Countermeasure*: keep the consumer check free during validation; use it to prove value and discover who benefits commercially (consumer-safety groups, warranty/insurance partners, category dealers or marketplaces). Do not build subscription billing until there is evidence.

6. **The product tried to solve multiple marketplace categories and local-business trust simultaneously** — each audience has different search behaviour, evidence sources and partners, so the message becomes too vague for anyone to adopt.
   - *Early warning*: landing-page visitors ask "who is this for?" or channel partners cannot explain the offer in one sentence.
   - *Countermeasure*: use one audience, one decision, one input flow and one outcome for the first month. Module B is not marketed or built as a competing offer during this experiment.

### 14.3 Updated pre-launch gate (add to Section 13)

Before any public launch of Module B specifically, in addition to the existing success criteria:
- [ ] Dispute/appeal process is built and tested, not just designed
- [ ] Module B has pre-populated public data (no reliance on business claiming to have content on day one)
- [ ] Per-business API cost (Google Places) is measured and projected at 100/1,000/10,000 businesses before opening signups
- [ ] A result-comprehension test confirms users do not read any outcome as a guarantee or a definitive accusation
- [ ] Each data source has a signed-off source register covering permissions, retention, refresh, attribution and removal handling
- [ ] Public reports cannot change published results without reviewer approval and an audit record
- [ ] Two independently reachable acquisition channels have agreed to share the first-month pilot
- [ ] The no-account safety-check flow is tested with ten target users and its completion time is under two minutes
- [ ] At least 15 target users have submitted or observed a real listing check before any cloud build or paid-tier implementation

---

**Next suggested step**: start Phase 1 by scaffolding the Python backend + Postgres-in-Docker + a small labelled dataset for Module A, since it's the faster of the two to get a working demo from. A companion implementation-level spec now exists at [Trust_Safety_Technical.md](Trust_Safety_Technical.md) for whoever picks up the build. Let me know if you want me to scaffold that project structure now.
