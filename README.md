# 1Lookup

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

1Lookup is a self-serve data verification and enrichment platform for SMBs, exposing more than forty products through a single REST API and one universal credit balance. It validates phone numbers (line type, carrier, HLR reachability, number portability, DNC status, spam/scam reputation, fraud score), email addresses (syntax, MX, deliverability, disposable and role-based detection) and IP addresses (geolocation, VPN/proxy/Tor and datacenter detection), then extends into B2B company and contact data (firmographics, prospect and account search, contact append, skip trace), SEO and web intelligence (domain authority, backlinks, keyword metrics, audience reports, SERP and website scraping), social and media lookups, property data and audio transcription. The same engine powers a web dashboard with batch CSV validation, roughly twenty-five free rate-limited browser tools, and a first-party hosted MCP connector authorized with OAuth 2.1 that gives AI agents five of the core tools without an API key.

**Areas:** Phone Validation · Email Verification · IP Intelligence · Fraud and Risk · Data Enrichment · B2B contact & company data · SEO / web analytics · Audio Transcription · MCP / agent-native · REST API

## 1Lookup on APIs.io

Everything profiled for 1Lookup is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/1lookup/](https://apis.io/providers/1lookup/)** — or go straight to one of the APIs or properties below.

### APIs (14)

- [1Lookup MCP Server](https://apis.io/apis/1lookup/1lookup-mcp-server/) — First-party hosted/remote MCP connector with OAuth 2.1 auth (authorization code + PKCE, dynamic client registration, single `lookup` scope) exposing 5 tools…
- [1Lookup LLMs Index](https://apis.io/apis/1lookup/1lookup-llms-index/) — Machine-readable content indexes (llms.txt and llms-full.txt) for AI and answer engines, indexing the free tools, every product page, the comparison pages…
- [1Lookup Account API](https://apis.io/apis/1lookup/1lookup-account-api/) — Plan, credit balance and usage.
- [1Lookup Bulk API](https://apis.io/apis/1lookup/1lookup-bulk-api/) — Run one product over a list of inputs in the background.
- [1Lookup Business API](https://apis.io/apis/1lookup/1lookup-business-api/) — Verify and enrich business and property records.
- [1Lookup Content API](https://apis.io/apis/1lookup/1lookup-content-api/) — Transcribe audio and video.
- [1Lookup Email API](https://apis.io/apis/1lookup/1lookup-email-api/) — Verify deliverability of email addresses.
- [1Lookup Enrichment API](https://apis.io/apis/1lookup/1lookup-enrichment-api/) — Turn one identifier into a fuller contact or company record.
- [1Lookup IP API](https://apis.io/apis/1lookup/1lookup-ip-api/) — Geolocate IP addresses and flag proxies and VPNs.
- [1Lookup Monitoring API](https://apis.io/apis/1lookup/1lookup-monitoring-api/) — Recheck phone numbers or contacts on a schedule and record what changes.
- [1Lookup Phone API](https://apis.io/apis/1lookup/1lookup-phone-api/) — Validate, classify and scrub phone numbers.
- [1Lookup SEO API](https://apis.io/apis/1lookup/1lookup-seo-api/) — Search, keyword and backlink intelligence.
- [1Lookup Social API](https://apis.io/apis/1lookup/1lookup-social-api/) — Live public social-media data.
- [1Lookup Web API](https://apis.io/apis/1lookup/1lookup-web-api/) — Read and extract data from web pages.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [1Lookup Webhooks](https://apis.io/asyncapis/1lookup/1lookup-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [mcp](https://apis.io/servers/1lookup/mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [1Lookup Agentic Access](https://apis.io/agentic-access/1lookup/1lookup-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/1lookup/1lookup-account/)
- [EmailResult](https://apis.io/schemas/1lookup/1lookup-email-result/)
- [HlrResult](https://apis.io/schemas/1lookup/1lookup-hlr-result/)
- [IpResult](https://apis.io/schemas/1lookup/1lookup-ip-result/)
- [PhoneResult](https://apis.io/schemas/1lookup/1lookup-phone-result/)
- [PhoneSpamResult](https://apis.io/schemas/1lookup/1lookup-phone-spam-result/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [1Lookup Context](https://apis.io/jsonld/1lookup/1lookup-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [1Lookup API Rules](https://apis.io/rules/1lookup/1lookup-rules/)

#### Security (4)

Authentication, trust centre, and vulnerability disclosure.

- [1Lookup Authentication](https://apis.io/security/1lookup/1lookup-authentication/)
- [1Lookup Domain Security](https://apis.io/security/1lookup/1lookup-domain-security/)
- [1Lookup Trust Center](https://apis.io/security/1lookup/1lookup-trust-center/)
- [1Lookup Vulnerability Disclosure](https://apis.io/security/1lookup/1lookup-vulnerability-disclosure/)

#### OAuth scopes (1)

The permissions the API asks for.

- [1Lookup Scopes](https://apis.io/scopes/1lookup/1lookup-scopes/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [1Lookup Plans Pricing](https://apis.io/plans/1lookup/1lookup-plans-pricing/)
- [1Lookup Price Estimates](https://apis.io/plans/1lookup/1lookup-price-estimates/)

#### Rate limits (1)

Published request limits.

- [1Lookup Rate Limits](https://apis.io/rate-limits/1lookup/1lookup-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [1Lookup Finops](https://apis.io/finops/1lookup/1lookup-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.1lookup.io)
- [Documentation](https://app.1lookup.io/api)
- [Getting started](https://app.1lookup.io/api#getting-started)
- [API reference](https://app.1lookup.io/api#endpoints)
- [Pricing](https://www.1lookup.io/pricing)
- [Sign up](https://app.1lookup.io/signup)
- [Support](https://www.1lookup.io/contact)
- [Blog](https://www.1lookup.io/blog)
- [Security](https://www.1lookup.io/security)
- [Compliance](https://www.1lookup.io/security)
- [Terms of service](https://www.1lookup.io/terms)
- [Privacy policy](https://www.1lookup.io/privacy)
- [GitHub](https://github.com/1Lookup)

## API Evangelist rating

**Kin Score 65.3** — strong · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 81.7 |
| Contract quality | 45.3 |
| Contract governance | 18.2 |
| Operational transparency | 45.2 |
| Developer ergonomics | 66.1 |
| Access clarity | 100.0 |

**Agent readiness 57.0** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | verified |
| Auth Clarity | served (partial credit) |
| Idempotency | documented (partial credit) |
| Error Semantics | documented (partial credit) |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | verified |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | served (partial credit) |
| Protected Resource Metadata | verified |
| Dynamic Client Registration | yes |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 45.1** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/1lookup/](https://apis.io/providers/1lookup/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for 1Lookup: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/1lookup/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
