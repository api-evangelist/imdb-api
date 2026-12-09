# IMDb-API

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

Community web service (operated under the IMDb-API / TV-API brand) providing movie, TV series and cast information in JSON. Aggregates data from IMDb, TheMovieDb, Wikipedia, Rotten Tomatoes, Metacritic, TheTVDB, FilmAffinity and YouTube. Originally hosted at imdb-api.com and migrated to tv-api.com. Operated by the IMDb-API GitHub user (open source C# client library and Windows client app). NOT an official IMDb / Amazon product — IMDb itself does not expose a public API; community scrapers such as this one (alongside OMDb, TMDB and Apify's IMDb scraper) fill the gap.

**Areas:** Video · Movies · TV · Entertainment · Metadata · Ratings · Public APIs

## IMDb-API on APIs.io

Everything profiled for IMDb-API is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/imdb-api/](https://apis.io/providers/imdb-api/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [IMDb-API External API](https://apis.io/apis/imdb-api/imdb-api-external-api/) — Wikipedia, external sites, reviews, FAQ and other ancillary data.
- [IMDb-API Lists API](https://apis.io/apis/imdb-api/imdb-api-lists-api/) — Curated and aggregated lists (Top 250, Most Popular, In Theaters, Coming Soon, Box Office).
- [IMDb-API Name API](https://apis.io/apis/imdb-api/imdb-api-name-api/) — People (actors, directors, writers) information and awards.
- [IMDb-API Search API](https://apis.io/apis/imdb-api/imdb-api-search-api/) — Free-text and faceted search across titles, names, companies and keywords.
- [IMDb-API Title API](https://apis.io/apis/imdb-api/imdb-api-title-api/) — Movie and series metadata, posters, images, trailers, cast, ratings.
- [IMDb-API Tools API](https://apis.io/apis/imdb-api/imdb-api-tools-api/) — Image utilities and account usage.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [IMDb-API Agentic Access](https://apis.io/agentic-access/imdb-api/imdb-api-agentic-access/)

#### JSON Schema (5)

The data models the API reads and writes.

- [Name](https://apis.io/schemas/imdb-api/imdb-api-name/)
- [Rating](https://apis.io/schemas/imdb-api/imdb-api-rating/)
- [SearchResult](https://apis.io/schemas/imdb-api/imdb-api-search-result/)
- [Title](https://apis.io/schemas/imdb-api/imdb-api-title/)
- [Usage](https://apis.io/schemas/imdb-api/imdb-api-usage/)

#### JSON Structure (3)

Data models expressed in JSON Structure.

- [IMDb-API Name Structure](https://apis.io/json-structure/imdb-api/imdb-api-name-structure/)
- [IMDb-API Rating Structure](https://apis.io/json-structure/imdb-api/imdb-api-rating-structure/)
- [IMDb-API Title Structure](https://apis.io/json-structure/imdb-api/imdb-api-title-structure/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Imdb Api Context](https://apis.io/jsonld/imdb-api/imdb-api-context/)

#### Vocabulary (1)

The provider's domain terms, defined.

- [imdb-api-vocabulary](https://apis.io/vocabularies/imdb-api/imdb-api-vocabulary/)

#### Examples (6)

Example requests and responses.

- [IMDb-API Fullcast Example](https://apis.io/examples/imdb-api/imdb-api-fullcast-example/)
- [IMDb-API Ratings Example](https://apis.io/examples/imdb-api/imdb-api-ratings-example/)
- [IMDb-API Search Example](https://apis.io/examples/imdb-api/imdb-api-search-example/)
- [IMDb-API Title Example](https://apis.io/examples/imdb-api/imdb-api-title-example/)
- [IMDb-API Top250Movies Example](https://apis.io/examples/imdb-api/imdb-api-top250movies-example/)
- [IMDb-API Usage Example](https://apis.io/examples/imdb-api/imdb-api-usage-example/)

#### Collections (7)

Postman and Open Collection request collections.

- [IMDb-API (TV-API)](https://apis.io/collections/imdb-api/open-imdb-api/)
- [IMDb-API (TV-API) External API](https://apis.io/collections/imdb-api/open-imdb-api-external-api/)
- [IMDb-API (TV-API) External Lists API](https://apis.io/collections/imdb-api/open-imdb-api-lists-api/)
- [IMDb-API (TV-API) External Name API](https://apis.io/collections/imdb-api/open-imdb-api-name-api/)
- [IMDb-API (TV-API) External Search API](https://apis.io/collections/imdb-api/open-imdb-api-search-api/)
- [IMDb-API (TV-API) External Title API](https://apis.io/collections/imdb-api/open-imdb-api-title-api/)
- [IMDb-API (TV-API) External Tools API](https://apis.io/collections/imdb-api/open-imdb-api-tools-api/)

#### Governance rules (2)

Spectral rulesets for the provider's contracts.

- [IMDb-API — jsonschema rules](https://apis.io/rules/imdb-api/imdb-api-jsonschema-spectral-rules/)
- [IMDb-API API Rules](https://apis.io/rules/imdb-api/imdb-api-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [IMDb-API Authentication](https://apis.io/security/imdb-api/imdb-api-authentication/)
- [IMDb-API Domain Security](https://apis.io/security/imdb-api/imdb-api-domain-security/)

#### Plans and pricing (2)

Published plans, tiers and prices.

- [IMDb-API Plans Pricing](https://apis.io/plans/imdb-api/imdb-api-plans-pricing/)
- [IMDb-API Price Estimates](https://apis.io/plans/imdb-api/imdb-api-price-estimates/)

#### Rate limits (1)

Published request limits.

- [IMDb-API Rate Limits](https://apis.io/rate-limits/imdb-api/imdb-api-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [IMDb-API Finops](https://apis.io/finops/imdb-api/imdb-api-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://tv-api.com/)
- [Pricing](https://tv-api.com/pricing)
- [Blog](https://tv-api.com/blog/)
- [Terms of service](https://tv-api.com/terms)
- [GitHub](https://github.com/IMDb-API)
- [Status](https://tv-api.com/Status)

## API Evangelist rating

**Kin Score 45.4** — developing · rubric 0.30.0 · scored 2026-12-05

| Facet | Score |
|---|---|
| Discoverability | 66.1 |
| Contract quality | 70.6 |
| Contract governance | 27.3 |
| Operational transparency | 4.8 |
| Developer ergonomics | 38.1 |
| Access clarity | 51.1 |

**Agent readiness 22.6** — agent-aware

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | derived (partial credit) |
| Reversibility Documented | na |
| MCP Server | — |
| Auth Clarity | bearer (partial credit) |
| Idempotency | na |
| Error Semantics | — |
| OpenAPI Examples | documented (partial credit) |
| Rate Limit Signal | derived (partial credit) |
| Event Surface Described | — |
| Agent Skills | — |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | — |
| Dry Run Mode | na |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | — |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |

**Regulatory alignment 10.8** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/imdb-api/](https://apis.io/providers/imdb-api/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for IMDb-API: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/imdb-api/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
