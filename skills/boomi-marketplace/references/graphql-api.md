# Marketplace GraphQL API

Public, unauthenticated API for querying the Boomi Marketplace catalog at `marketplace.boomi.com` (formerly `discover.boomi.com`).

## Endpoint

```
POST https://platform.boomi.com/graphql
Content-Type: application/json
```

No authentication required.

## Query

```json
{
  "query": "{ catalogListings(input: { offset: 0, limit: 500, catalogListingTagFilter: \"<filter>\", catalogListingStatus: [PUBLISHED] }) { totalCount currentPageSize catalogListings { slug publishedDate listingMetaData { name description } listingArtifact { listingType artifactSourceId } createdByTags { listingTag { categoryCode name id } } listingTags { listingTag { categoryCode name id } } numberOfInstalls } } }"
}
```

## Paging

Results are capped at 500 per request (`limit` above 500 is silently clamped to 500). Broad filters can match more than that, so compare `totalCount` to the number of listings returned and fetch further pages until you have them all.

`offset` is a **page index**, not an item offset — the page starts at item `offset × limit`:

| Request | Items returned |
|---------|----------------|
| `offset: 0, limit: 500` | 0–499 |
| `offset: 1, limit: 500` | 500–999 |
| `offset: 2, limit: 10` | 20–29 |

Keep `limit` the same on every page and increment `offset` by 1 until `currentPageSize` is 0 or the running total of returned listings (before the `listingType` filter) reaches `totalCount`. Passing an item count as `offset` (e.g. `offset: 500`) skips far past the end and returns an empty page.

## Key fields

| Field | Purpose |
|-------|---------|
| `listingMetaData.name` | Recipe display name |
| `listingMetaData.description` | What the recipe does |
| `listingArtifact.artifactSourceId` | Bundle ID — used to install via Bundle API |
| `listingArtifact.listingType` | Always filter to `RECIPE` — the only installable type |
| `slug` | URL path segment, also useful as folder name |
| `numberOfInstalls` | Popularity indicator |

## Required filter: Recipes only

Always include the recipe asset type filter. Recipes are tagged under three asset type names — `Recipe`, `AI Agent Recipe`, and `Designer Agent Recipe` — so include all three.

The tag filter alone is not enough: some `AI Agent Recipe` listings have a `listingType` of `ACCELERATOR`, `PRE_INSTALLED`, or `CUSTOM`. Keep only results whose `listingArtifact.listingType` is `RECIPE`. Other listing types cannot be installed via the Bundle API.

```
listingTags.listingTag.categoryCode = 'solution_asset_type' and listingTags.listingTag.name in ('Recipe', 'AI Agent Recipe', 'Designer Agent Recipe')
```

This is combined with any user-specified filters using AND:

```
(listingTags.listingTag.categoryCode = 'solution_asset_type' and listingTags.listingTag.name in ('Recipe', 'AI Agent Recipe', 'Designer Agent Recipe')) and (listingTags.listingTag.categoryCode = 'solution_app' and listingTags.listingTag.name = 'Salesforce')
```

Use `in` for multiple values within a category:

```
listingTags.listingTag.name in ('Salesforce', 'ServiceNow')
```

### Category codes

| Code | Examples |
|------|----------|
| `solution_asset_type` | Always filter to `Recipe`, `AI Agent Recipe`, and `Designer Agent Recipe` (see required filter above) |
| `solution_app` | Salesforce, ServiceNow, Stripe, Workday, etc. |
| `solution_function` | Analytics, Finance, Human Resources, IT, Sales |
| `solution_usecase` | AI, Data Management, Lead-to-Cash, Order-to-Cash |
| `solution_service_type` | Integration, DataHub, B2B/EDI, API Management |
| `solution_created_by` | Boomi, Accenture, Infosys, Deloitte |

## Keyword search

Tags only find listings that were tagged the way you expect. To search by what a recipe does (e.g. "invoice", "netsuite"), add `searchTerm` to the input alongside the required recipe filter:

```
catalogListings(input: { searchTerm: "invoic", offset: 0, limit: 500, catalogListingTagFilter: "<filter>", catalogListingStatus: [PUBLISHED] })
```

How `searchTerm` matches:

- **Case-insensitive substring** of the listing name and description. Tags are not searched.
- **The whole term is one phrase.** `"invoice extraction"` matches only listings containing that exact phrase; `"extraction invoice"` matches nothing. Run separate single-word searches rather than combining keywords.
- **Use the shortest word stem.** `"invoices"` does not match `"Invoice"`, so it misses listings that `"invoic"` finds.
- **No match returns an empty list**, not an error. An empty string is the same as omitting `searchTerm`.

Broad terms can exceed one page — apply the paging rules above.

The endpoint occasionally hangs without responding. Set a request timeout (e.g. `curl -m 30`) and retry once on timeout.
