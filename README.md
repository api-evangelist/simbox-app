# SimBox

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

SimBox provides an Android‑based SMS gateway platform that lets businesses turn Android phones into programmable SMS hubs. Through a RESTful API and webhooks, users can send OTPs, alerts, and two‑way messages using SIMs they control, manage delivery via a dashboard, and scale from a free tier to paid plans. The service is offered by Secuno LLC and supports worldwide messaging with detailed analytics and compliance features.

**Areas:** SMS · Android · Gateway · API · Messaging

## SimBox on APIs.io

Everything profiled for SimBox is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/simbox-app/](https://apis.io/providers/simbox-app/)** — or go straight to one of the APIs or properties below.

### APIs (11)

- [SimBox Account API](https://apis.io/apis/simbox-app/simbox-app-account-api/) — Credits, limits, and which key is asking.
- [SimBox Blacklist API](https://apis.io/apis/simbox-app/simbox-app-blacklist-api/) — The account-wide never-send list. Every send is already filtered against it; this is how an integration writes to it.
- [SimBox Campaigns API](https://apis.io/apis/simbox-app/simbox-app-campaigns-api/) — A send as a unit — pause it, stop it, or re-time it before it fires.
- [SimBox Contacts API](https://apis.io/apis/simbox-app/simbox-app-contacts-api/) — Lists and the people on them. Unsubscribe is a state, not a deletion.
- [SimBox Devices API](https://apis.io/apis/simbox-app/simbox-app-devices-api/) — The handsets doing the sending. Read-only: a device arrives by pairing the app, never through this API.
- [SimBox Events API](https://apis.io/apis/simbox-app/simbox-app-events-api/) — The Events API from SimBox, for events.
- [SimBox Messages API](https://apis.io/apis/simbox-app/simbox-app-messages-api/) — Send, and read back what happened.
- [SimBox Meta API](https://apis.io/apis/simbox-app/simbox-app-meta-api/) — The Meta API from SimBox, for meta.
- [SimBox Templates API](https://apis.io/apis/simbox-app/simbox-app-templates-api/) — The message bodies the customer wrote in the panel, so an integration does not ask them to write the same text twice.
- [SimBox USSD API](https://apis.io/apis/simbox-app/simbox-app-ussd-api/) — Dial a network code on a handset and read the answer.
- [SimBox Webhooks API](https://apis.io/apis/simbox-app/simbox-app-webhooks-api/) — Manage your own endpoints. The events they receive are in the `webhooks` section of this document.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Simbox App Webhooks](https://apis.io/asyncapis/simbox-app/simbox-app-webhooks/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [SimBox Agentic Access](https://apis.io/agentic-access/simbox-app/simbox-app-agentic-access/)

#### JSON Schema (6)

The data models the API reads and writes.

- [Account](https://apis.io/schemas/simbox-app/simbox-app-account/)
- [Campaign](https://apis.io/schemas/simbox-app/simbox-app-campaign/)
- [Message](https://apis.io/schemas/simbox-app/simbox-app-message/)
- [Preferences](https://apis.io/schemas/simbox-app/simbox-app-preferences/)
- [Subscription](https://apis.io/schemas/simbox-app/simbox-app-subscription/)
- [Webhook](https://apis.io/schemas/simbox-app/simbox-app-webhook/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Simbox App Context](https://apis.io/jsonld/simbox-app/simbox-app-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [SimBox API Rules](https://apis.io/rules/simbox-app/simbox-app-rules/)

#### Security (3)

Authentication, trust centre, and vulnerability disclosure.

- [SimBox Authentication](https://apis.io/security/simbox-app/simbox-app-authentication/)
- [SimBox Domain Security](https://apis.io/security/simbox-app/simbox-app-domain-security/)
- [SimBox Trust Center](https://apis.io/security/simbox-app/simbox-app-trust-center/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://simbox.app)
- [Documentation](https://simbox.app/docs/getting-started)

## API Evangelist rating

**Kin Score 41.1** — developing · rubric 0.30.0 · scored 2026-12-23

| Facet | Score |
|---|---|
| Discoverability | 73.2 |
| Contract quality | 70.4 |
| Contract governance | 79.1 |
| Operational transparency | 7.1 |
| Developer ergonomics | 27.9 |
| Access clarity | 6.4 |

**Agent readiness 57.5** — agent-native

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | verified |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | verified |
| Agent Skills | unknown |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | yes |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | paginated |
| Operation Distinctiveness | mostly (partial credit) |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 13.3** — Telecommunications

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/simbox-app/](https://apis.io/providers/simbox-app/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for SimBox: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/simbox-app/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
