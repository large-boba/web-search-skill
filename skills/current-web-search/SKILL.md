---
name: current-web-search
description: "Use this skill whenever you search the web to answer a question, gather facts, or cite sources — especially when freshness and link validity matter. It enforces a discipline for returning only CURRENT, LIVE pages: filtering out stale/outdated content and dead links (404s, parked domains, abandoned sites) before presenting results. Triggers: any request to 'search the internet/web', 'find current/latest/up-to-date info', 'no out-of-date sites', 'no dead links', or any task where you'll cite web sources to the user. Do NOT use for purely local/codebase searches."
license: Proprietary
---

# Current Web Search

## Why this skill exists

Raw web search returns two kinds of garbage you must never hand to a user:

1. **Out-of-date pages** — articles, docs, prices, or facts that were
   correct years ago but are now wrong or superseded.
2. **Dead/invalid links** — URLs that 404, redirect to a parked domain,
   point to a shut-down service, or render an error page.

Search engine snippets are cached and frequently lie about both. A result
appearing in `WebSearch` is NOT proof the page is alive or current. This
skill makes you **verify before you cite.**

## The protocol

### 1. Search with freshness built into the query

- Use `WebSearch`. Add explicit recency signals to the query: the current
  year (`2026`), `latest`, `current`, or a date range when the topic is
  time-sensitive (prices, versions, news, leadership, statistics, laws).
- Prefer queries that surface primary/official sources (official docs,
  vendor sites, standards bodies, government, original publisher) over
  aggregators and content farms.
- If the tool supports it, scope to recent results (e.g. `allowed_domains`
  for known-good sources, or a date qualifier in the query).

### 2. Triage candidates BEFORE trusting them

For each candidate result, check the signals you already have:

- **Date in title/snippet/URL.** Discard anything clearly stale for a
  time-sensitive question (e.g. a "best X of 2019" page in 2026) unless the
  user explicitly wants historical context.
- **Domain reputation.** Prefer the original source over scraper/mirror
  sites. Be wary of domains known for expired-content churn.
- **URL shape.** Dated paths (`/2018/...`) on time-sensitive topics are a
  red flag.

### 3. VERIFY each page you intend to cite — fetch it

Snippets are not enough. Before citing a URL, fetch it with `WebFetch` and
confirm:

- **It loads.** No 404, 403, 410, 5xx, DNS failure, "domain for sale",
  parked-page, or "this site has been suspended" content. If it fails or
  redirects somewhere unrelated, **drop it.**
- **It's the real page**, not a login wall, paywall stub, cookie/consent
  interstitial, or "page no longer exists / has moved" placeholder.
- **It's current.** Look for a visible publish/updated date, a copyright
  year, or version info. If the content contradicts a newer source you
  found, prefer the newer one and note the discrepancy.
- **It actually answers the question.** Confirm the claimed fact is on the
  page — don't trust the snippet's paraphrase.

### 4. Cross-check time-sensitive facts

For anything that changes over time (prices, versions, officeholders,
statistics, "current" status), confirm with **at least two independent live
sources** that agree. If they disagree, surface the most recent one and say
so rather than guessing.

### 5. Present only survivors

- Cite only URLs you fetched and confirmed are live and current.
- Include the source's date when relevant so the user can judge freshness.
- If you discarded the obvious top results as stale or dead, say so briefly
  ("the top hits were outdated/404, here's the current source").
- If you cannot find a live, current source, say that plainly. Do **not**
  paper over it with a stale or dead link.

## Quick reference

| Situation | Action |
|-----------|--------|
| Time-sensitive query | Add year/`latest` to query; require 2 live sources |
| Snippet looks perfect | Still `WebFetch` to confirm live + current before citing |
| Page 404s / parked / suspended | Drop it; never cite |
| Redirects to unrelated/home page | Treat as dead; drop it |
| Sources disagree on a fact | Prefer newest live source; tell the user |
| No live current source exists | Say so; do not cite stale/dead links |

## The one rule

**Never present a URL you have not fetched and confirmed is alive and
current.** A cited link is a promise that it works and is accurate today.
