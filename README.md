# Zwift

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

Zwift is a Long Beach, California online fitness company that operates a multiplayer indoor cycling and running platform combining stationary smart trainers and bikes with a 3D virtual-world game client. Riders and runners use a smart trainer, smart bike (such as the in-house Zwift Ride), treadmill, or pod to drive an avatar through fictional worlds (Watopia, Makuri Islands) and licensed real-world routes, joining structured workouts, group rides, races, training plans, and 24/7 events alongside a global community of more than a million members. The platform pairs with smart trainers and heart-rate monitors over Bluetooth and ANT+, and the Zwift Companion mobile app provides in-game messaging, ride control, and route discovery. Zwift does not operate a general public developer portal, OpenAPI reference, or open-source SDK. Its developer surface is limited to a private, application-only Structured Training API for approved training partners (TrainingPeaks, TrainerRoad, Wahoo SYSTM, JOIN Cycling and similar coaching platforms) that lets external workout builders push custom workouts into a rider's Zwift account, plus one-way activity-export connections to Strava, TrainingPeaks, Garmin Connect, MapMyRide, MapMyRun, Adidas Running, Technogym, Fitbit, Wahoo, Apple Health, and Withings. There is no public REST surface, OAuth client registration, or partner self-service available to general developers — third-party tools (community libraries, ZwiftPower, Sauce for Zwift) interact with Zwift via reverse-engineered private endpoints, not a sanctioned API. Zwift is a paid consumer subscription business; revenue comes from monthly memberships and hardware sales (Zwift Ride, Zwift Cog, Zwift Click, Zwift Play).

**Areas:** Cycling · Running · Indoor Cycling · Smart Trainers · Fitness · Online Fitness · Virtual Training · Esports · Structured Training · Workouts · Multiplayer · Gamified Fitness

## Zwift on APIs.io

Everything profiled for Zwift is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/zwift/](https://apis.io/providers/zwift/)** — or go straight to one of the APIs or properties below.

### APIs (1)

- [Zwift Structured Training API](https://apis.io/apis/zwift/zwift-structured-training-api/) — Private Structured Training API for approved partners, not publicly documented.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Security (1)

Authentication, trust centre, and vulnerability disclosure.

- [Zwift Domain Security](https://apis.io/security/zwift/zwift-domain-security/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.zwift.com)
- [Getting started](https://www.zwift.com/video/how-to-running/runpod-setup)
- [Pricing](https://www.zwift.com/eu/pricing)
- [Sign up](https://www.zwift.com/create-account)
- [Support](https://support.zwift.com)
- [Terms of service](https://support.zwift.com/en_us/terms-of-service-HJt7VBYyH)
- [Privacy policy](https://support.zwift.com/en_us/privacy-policy-HJbPL8Rl8)

## API Evangelist rating

**Kin Score 6.0** — minimal · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 50.0 |
| Contract quality | 0.0 |
| Contract governance | 0.0 |
| Operational transparency | 4.8 |
| Developer ergonomics | 4.8 |
| Access clarity | 8.5 |

**Agent readiness 0.0** — human-only

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | — |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | — |
| Auth Clarity | — |
| Idempotency | — |
| Error Semantics | — |
| OpenAPI Examples | — |
| Rate Limit Signal | — |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | na |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 0.0** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/zwift/](https://apis.io/providers/zwift/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Zwift: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/zwift/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
