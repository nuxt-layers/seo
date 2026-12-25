
# SEO — editorial assignment and preview public contract

**Status:** scoped target facet, contract compatibility 1; not a complete site/crawler/operations contract, implementation or release. The authoritative [SEO services record](https://github.com/nuxt-layers/architecture/blob/master/docs/services/seo/services-record.md) supplies the remaining design. These interfaces are required by Content Editor's optional SEO panel. No source dependency on Editor. SEO owns assignments, findings and derived projection; source owner owns content, revision and public eligibility. No source mutation, crawlability claim, indexing guarantee or approval via a panel.

Target package `@nuxt-layers/seo`, public `SeoEditorial` types at root; the server-only `composeSeo` operation selects the owner providers, and returns a service exposing the selected facet below. A host selects the provider's context panel using its independently authorised composition; not a host-specific SEO service. SEO and source-owner access must both be present. No browser-provided authority. If the optional facet is absent or incompatible, panel disabled; source document stays independently usable.

## Consumed site binding

SEO takes a site's verified origins from Site Hosting (target compatibility 1) through one server-only port, satisfied by Site Hosting's `readSiteOrigins` without a package dependency. It never derives an origin from a request header.

```ts
export interface SiteOriginsPort {
  readSiteOrigins(context: unknown, input: { siteId: string }): Promise<
    | { ok: true; value: { siteId: string; revision: number; asOf: string; primary: string | null;
        aliases: readonly { origin: string; behaviour: 'redirect' | 'serve' }[];
        withdrawn: readonly { origin: string; withdrawnAt: string }[]; withdrawnTruncated: boolean } }
    | { ok: false; error: { code: string } }>
}
```

A missing binding, a null `primary` or a failed read suppresses absolute and public artefacts. A name listed in `withdrawn` is removed from them. `revision` is the binding revision recorded with each projection.

## Editorial facet

```ts
export namespace SeoEditorial {
  export type Id = string
  export type Instant = string
  export type Scope = { tenantId: Id; siteId: Id }
  export type Key = { scope: Scope; sourceOwner: Id; resourceId: Id; locale: string }
  export type State = 'draft'|'validated'|'approved'|'active'|'superseded'|'withdrawn'
  export type Directives = { index?: boolean; follow?: boolean }
  export type Fields = { title?: string | null; description?: string | null; canonicalTarget?: Key | null;
    directives?: Directives | null; socialTitle?: string | null; socialDescription?: string | null;
    imageRef?: string | null; schemaType?: string | null; factSelection?: readonly string[] | null; expiresAt?: Instant | null }
  export type Finding = { code: string; severity: 'info'|'warning'|'blocking'; key?: Key; field: string;
    sourceRevision: string; detectedAt: Instant; status: 'open'|'resolved' }
  export interface Assignment { id: Id; key: Key; revision: number; sourceRevision: string; state: State;
    fields: Fields; actor: Id; approvalRef?: Id; digest: string; createdAt: Instant; changedAt: Instant }
  export interface Call<E> { event: E; correlationId: Id; signal?: AbortSignal }
  export interface Command { expectedRevision: number; idempotencyKey: string }
  export type Failure = { code: string; category: string; retry: 'no'|'conditional'|'unknown';
    outcome: 'rejected'|'not_committed'|'unknown'|'failed'|'suppressed'; correlationId: Id }
  export type Result<T> =
    | { outcome: 'confirmed'|'pending'|'stale'|'suppressed'|'unsupported'|'failed'|'unknown';
        data?: T; scope: Scope; revision: string; cutoff: Instant; completeness: 'complete'|'partial'|'unknown';
        findings: readonly Finding[]; correlationId: Id }
    | { error: Failure }
  export type Receipt = { operationId: Id; revision?: number; jobId?: Id;
    certainty: 'confirmed'|'not-committed'|'unknown'; timestamp: Instant; correlationId: Id }
  export interface PreviewResult {
    renderingSafety: { noindex: true; nofollow: true; publicCanonical: false; publicJsonLd: false; discovery: false }
    simulation: { title?: string; description?: string; displayUrlText?: string; canonicalText?: string;
      socialTitle?: string; socialDescription?: string; structuredFacts?: Readonly<Record<string, string|number|boolean|null>>;
      alternates?: readonly { locale: string; displayUrlText: string }[] }
    findings: readonly Finding[]; sourceRevision: string; assignmentRevision?: number; bindingRevision: string;
    policyRevision: string; qualification: 'confirmed'|'stale'|'suppressed'|'unknown'; provenance: readonly string[]
  }
  export interface Query { cursor?: string; limit?: number; filter?: { sourceOwner?: Id; locale?: string;
    status?: State; severity?: 'info'|'warning'|'blocking'; from?: Instant; to?: Instant; search?: string };
    sort?: 'updatedAt'|'sourceKey'|'severity' }
  export type ListItem = { id: Id; key: Key; displayTitle?: string; state: State; sourceRevision: string;
    indexability: 'eligible'|'not-indexable'|'unknown'; activeRevision?: number; draftRevision?: number;
    findings: readonly Finding[]; changedAt: Instant }
  export interface Service<E> {
    readonly contractVersion: 1
    listAssignments(call: Call<E>, input: Query): Promise<Result<{ items: readonly ListItem[]; nextCursor?: string }>>
    getAssignment(call: Call<E>, input: { id: Id; revision?: number }): Promise<Result<Assignment>>
    saveAssignment(call: Call<E>, input: Command & { key: Key; sourceRevision: string; fields: Fields }): Promise<Result<Receipt>>
    validateAssignment(call: Call<E>, input: Command & { id: Id }): Promise<Result<{ digest?: string; receipt: Receipt; findings: readonly Finding[] }>>
    approveAssignment(call: Call<E>, input: Command & { id: Id; digest: string; procedureRef: Id }): Promise<Result<Receipt>>
    activateAssignment(call: Call<E>, input: Command & { id: Id; digest: string; procedureRef: Id }): Promise<Result<Receipt>>
    withdrawAssignment(call: Call<E>, input: Command & { id: Id; reason: string }): Promise<Result<Receipt>>
    previewHead(call: Call<E>, input: { key: Key; sourceRevision: string } &
      ({ revision?: number; candidate?: never } | { candidate: Fields; revision?: never })): Promise<Result<PreviewResult>>
    getReceipt(call: Call<E>, input: { id: Id }): Promise<Result<Receipt>>
  }
  export type Client = { [K in Exclude<keyof Service<unknown>, 'contractVersion'>]: Service<unknown>[K] extends (call: Call<unknown>, input: infer I) => infer R ? (input: I, signal?: AbortSignal) => R : never } & { readonly contractVersion: 1 }
}
export declare function createSeoEditorialClient(options: { fetch: typeof fetch; baseUrl: string; headers?: () => Record<string,string> }): SeoEditorial.Client
```

The public client uses the typed HTTP mappings below; it accepts no caller, tenant grant or trusted event, never supplies credentials beyond the host's authenticated request mechanism, and preserves source errors/unknown outcomes. The source service remains independently callable on the server. An embedding Editor may display its contextual panel with this client, not reproduce SEO assignment or eligibility checks.

IDs owner-issued opaque; assignment and operation identifiers UUIDv7, scope immutable; correlation UUID, revision positive integer except expectedRevision 0 for create; BCP47 canonical locale; source revision opaque equality. Title 1–200 and description 1–500 Unicode code points, social text same respective bounds; null means inherit, absent means unchanged. Current verified active site binding only, exact source revision and current permissions. Safe allowlisted schema types/facts from the registered source; no raw JSON-LD, untrusted scripts, dynamic schema fetching or arbitrary links. Unknown properties and invalid input reject; no source facts inferred. Current eligibility, policy and mandatory procedures enforced by SEO; unknown authority suppresses. Source permission plus relevant SEO permission applies at every operation. Separate approval and activation; changed source version suspends active assignment until revalidated and activated. Never overwrite active revision; a save produces a draft. Confirmed receipt alone establishes the stated SEO effect. Identical idempotency key/input returns prior receipt after reauthorisation; differing payload conflicts; uncertainty reconcile receipt, never blind retry.

| Operation | HTTP relative to /api/seo | Permission |
|---|---|---|
| listAssignments | GET /assignments | seo.assignment:view |
| getAssignment | GET /assignments/{id} | seo.assignment:view |
| saveAssignment | POST /assignments | seo.assignment:edit |
| validateAssignment | POST /assignments/{id}/validate | seo.assignment:edit |
| approveAssignment | POST /assignments/{id}/approve | seo.assignment:approve + independent approver, fresh phishing-resistant assurance, exact procedure |
| activateAssignment | POST /assignments/{id}/activate | seo.assignment:activate + fresh assurance and approval |
| withdrawAssignment | POST /assignments/{id}/withdraw | seo.assignment:activate + fresh assurance |
| previewHead | POST /preview | seo.assignment:view; edit for candidate |
| getReceipt | GET /receipts/{id} | originating permission |

JSON body as typed input minus path ID, GET query scalar parameters plus URL-encoded strict JSON for filter; event, trusted scope and correlation derived server-side (scope inside key is checked assertion, not proof). Protected no-store/noindex/no-referrer/non-frameable, same-origin mutations. Responses typed JSON, 200 confirmed, 201 new draft, 202 durable pending, 400 invalid, 401 unauthenticated, 403 denied/assurance, concealed 404, 409 revision/procedure conflict, 429 throttled, 503 unavailable or uncertain. Query page limit 1–100 default 25, reauthorise each page, no hidden totals. Cancellation before commit no effect; after dispatch retain qualified receipt. No direct source writes. Optional feature absence distinct from no data.

### F1 — Assignment and policy (listAssignments, getAssignment, saveAssignment, previewAssignmentBatch, saveAssignmentBatch, validateAssignment, approveAssignment, activateAssignment, withdrawAssignment, getSitePolicy, validateSitePolicy)

An authorised editor chooses a resource through its owner (or lists previously assigned public resources); a draft may refer to an authorised nonpublic source solely for private preview. Create or save a new revision with expectedRevision (0 for new). Editing active data creates a new draft; an active revision is immutable. Validate against current source/binding, policy and schema rules; findings accompany validation, blocking findings prevent approval. A successful validation records its exact digest; approval requires a separately authorised actor, distinct from the submitting editor, and the required procedure evidence, with fresh authority. Activate only the approved exact digest, rechecking current source revision, current binding and applicable policy. Supersede prior active revision atomically, publish event and invalidate affected projections. Repeated identical command returns existing receipt; stale revision rejects with no effect. Withdrawal or expiry atomically removes override, invalidates output and uses safe source defaults if still eligible. New drafts do not replace effective assignments; an active assignment with changed source revision is suspended from use until revalidated and activated; restrictive directives remain a floor until safely reconciled. Source deletion removes public projection immediately and marks reference withdrawn; no automatic revival on republish. Retain prior protected revisions only under retention policy.

Batch drafting is part of the wider SEO design, not this single-resource selector facet.

Configuration owns setting changes and approval; SEO exposes effective policy and validates the proposed policy through its settings declaration. Activation of a validated policy revision triggers regeneration and invalidation. Site-wide indexing relaxation, crawler rule changes and provider sharing require fresh phishing-resistant authentication plus independent approval bound to the exact revision. A rejected or unavailable configuration cannot enable those changes; preserve previously validated restrictive policy only while eligibility remains known.

### F2 — Head, canonical and structured data (projectHead, previewHead, listFindings)

Resolve public eligibility and verified active origin before rendering. The source's security/visibility and privacy/legal restrictions always prevail; deny or unknown means suppress source-dependent metadata, sitemap and structured data. A private preview requires both SEO and source-owner view access, no-store, noindex/nofollow, no public canonical, no public JSON-LD or discovery. previewHead returns a protected PreviewResult separated into renderingSafety (always noindex/nofollow, no public canonical/JSON-LD/discovery), simulation (typed effective or candidate title, description, display URL/canonical text, social descriptors, supported structured fact projection and alternate list), findings and source/assignment/binding/policy revisions, provenance and qualification. Simulation is inert, explicitly illustrative text/data, never head elements, script, navigable protected URL, remote embed or crawlable document; evaluate effective eligibility and suppress values whose source authority is unknown. Nonpublic authorised sources may preview their own permitted editorial text and proposed fields privately, but do not derive a public URL, public JSON-LD or confirmed alternate/image eligibility; show the unresolved prerequisites. For a public eligible source, the simulation may include safely authorised projected canonical/JSON-LD values as text for inspection, not public markup. A simulated display is not a claim of crawler rendering, rank, actual indexation or approval. Do not perform remote search or fetch preview graphics from external search/social providers; use only authorised eligible image references via their source owner. SEO never turns restricted output public. A public source may be noindex; retain safe title/description but omit it from sitemap, and produce noindex in HTML metadata or X-Robots-Tag for non-HTML. Crawling restriction is separate from indexing: warn when robots blocks a URL that requires a crawler to see noindex; never equate robots with security or guaranteed removal.

Precedence: source eligibility and binding > mandatory restrictions > most restrictive source/site/resource indexing/follow directives > valid active assignment > source head > locale-aware site title template > omit absent values. Never invent title, description, modification date or facts. Template permits only {title} and {siteName}, latter supplied by site owner; apply at most once. Collapse whitespace, reject markup/control characters, render and escape exactly once. Accept index/noindex, follow/nofollow, nosnippet, noarchive, noimageindex and bounded max-snippet/max-image-preview/max-video-preview where supported; restrictive combination wins, unsupported directives are findings rather than silent approval. Public site may choose discovery opt-out.

Default canonical is the current public absolute source URI, not request query parameters. Canonical override is a source-confirmed equivalent key in same verified site and language, never a free URL, redirect, cross-tenant target, private path or cycle. Resolve through owner; target must independently be public and indexable, no chains; otherwise use safe self canonical or suppress, with finding. Absolute HTTPS URLs preserve authoritative path encoding and meaningful owner-declared query; strip fragment and unapproved tracking parameters, reject ambiguous percent encoding, traversal, credentials, other schemes. Alias requests use primary verified origin; host still owns redirect response. Hreflang uses reciprocal confirmed public indexable locale keys, canonical URLs and exact BCP 47 tags; no invented translation, one URL per locale, optional x-default only if source confirms default. Non-reciprocal or stale groups are suppressed with finding.

Open Graph title, description, URL, type, locale and image use the same eligible source projection; optional image only with confirmed public licensed asset, HTTPS and alt text if supplied. No external URL probing or tracking pixel. Head outputs are typed descriptors, not raw executable markup. Host merges once, preserving stricter source instructions and HTTP status. Structured data supports WebPage, WebSite, Article, Product, Offer, BreadcrumbList, Organization and JobPosting where source supplies facts; no unsupported claims, ratings or fabricated identifiers. Require @context schema.org, @type, stable canonical @id; require names/headline as applicable, source-confirmed URL, and type-specific facts: Article author/publication time if public, Product name and approved image where available, Offer price/currency/availability from owner, JobPosting title/description/datePosted/hiringOrganization and applicable location or remote facts, BreadcrumbList ordered public links. Omit unsupported optional facts; suppress incomplete or conflicting required-type objects, preserve safe base WebPage. No arbitrary context, scripts, arbitrary nested objects or remote schema dereference. JSON-LD safely serialises text including closing-script characters. Findings distinguish missing, invalid, contradictory, inaccessible, stale and unsupported; warning versus blocking based on safe output, not character-count scoring.



### Error catalogue

Use error-normalisation's pure normaliseError with SEO-owned catalogue schema 1; code and messageKey identical, source seo. Explicit safe public fields only, no raw upstream errors/stack/provider text. Outcome supplied by SEO; unknown mapping generic unclassified, never committed implied; retry conditional unless explicitly safe. Logging, audit and error normalisation are separate.

| Code | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| seo.invalid-input, seo.invalid-url, seo.invalid-locale, seo.invalid-schema, seo.invalid-robots | invalid; malformed or unsafe fields | rejected; no, correct fields | same key; approved field token only |
| seo.unauthenticated | unauthenticated | rejected; conditional after sign-in | same key |
| seo.forbidden, seo.assurance-required | forbidden; no grant or freshness | rejected; no or conditional after step-up | same key; no resource existence |
| seo.not-found | not_found; missing or hidden | rejected; no | same key |
| seo.stale-revision, seo.invalid-transition, seo.approval-required, seo.idempotency-conflict, seo.held | conflict; stale, invalid state, missing procedure, different digest, hold | not_committed; conditional after correction | same key; authorised state only |
| seo.source-unavailable, seo.binding-unavailable, seo.configuration-unavailable, seo.audit-unavailable, seo.storage-unavailable, seo.provider-unavailable | unavailable; prerequisite missing or failed | not_committed or unknown if boundary crossed; conditional | same key; no upstream detail |
| seo.source-ineligible, seo.canonical-conflict, seo.generation-stale | conflict; cannot release requested projection | suppressed/not_committed; conditional on authoritative change | same key |
| seo.limit-exceeded, seo.rate-limited | throttled | rejected; conditional, bounded retry | same key; approved integer retrySeconds |
| seo.provider-rejected | conflict; definite rejection | failed; conditional after cause fixed | same key |
| seo.outcome-unknown | unavailable, ambiguity after dispatch/commit | unknown; receipt/reconcile before retry | same key |
| seo.internal | internal; unexpected defect | unknown/not_committed as established; conditional | same key, generic |

Finding codes: seo.finding.missing-title, missing-description, invalid-canonical, canonical-cycle, duplicate-address, blocked-noindex, invalid-alternate, missing-fact, invalid-fact, unavailable-image, source-stale, policy-conflict, incomplete-coverage, unsupported-directive; stable severity and field as §2; no protected value in public finding.



The independently mounted panel receives current exact eligible source key/revision and reopens it through its own authority. Consumers display inert simulation data, never install it into head or emit public JSON-LD, and never claim a rank or actual indexation. Source-qualified authorised source data is not an SEO permission. Contract substitutes reproduce absence, scope denial, stale revisions, availability, exact digest and approval, confirmed/pending/unknown outcomes and non-public preview. The full approved SEO design remains required for eventual implementation; only this facet is published here.
