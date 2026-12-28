# Raw HTTP API recipes (curl)

Use this only when neither the `decodo` CLI nor an MCP client is available. Authenticate with
a Decodo **API key** from <https://dashboard.decodo.com/web-data/playground>, passed as
`Authorization: Bearer <api-key>`.

- **Endpoint (sync):** `POST https://data.decodo.com/v1/scrape`
- **Auth header:** `Authorization: Bearer $DECODO_AUTH_TOKEN`
- **Body:** JSON; `target` selects what to scrape, plus per-target params.

## Target names

The API uses **snake_case** target values (`universal`, `google_search`, `amazon_product`,
`bing_search`, `youtube_metadata`, …) — the CLI's kebab-case names (`google-search`) map directly to
these. Full list and per-target params: <https://help.decodo.com/docs/web-scraping-api-targets>
and <https://help.decodo.com/docs/web-scraping-api-parameters>.

## Common parameters

| Param | Type | Notes |
| --- | --- | --- |
| `target` | string | Required. e.g. `universal`, `google_search`, `amazon_product` |
| `url` | string | For URL targets (`universal`, `amazon_product` by URL, …) |
| `query` | string | For search targets (`google_search`, `bing_search`, …) |
| `markdown` | bool | Return page content as Markdown |
| `parse` | bool | Return structured JSON (parse-enabled targets only) |
| `geo` | string | Country/geo code, e.g. `us`, `de` |
| `headless` | string | `html` renders JavaScript in a headless browser: from the start for app-like sites (shops, marketplaces, review and social sites), or on a retry when the page came back empty, under ~200 visible characters, raw HTML or failed with `613`. `png` for a screenshot |
| `main_content` | bool | Keep the page's main content, without navigation, headers and footers. Realtime `universal` scrapes only. With `markdown: true` the result is Markdown, otherwise HTML |

## Recipes

### Scrape a page as Markdown

```bash
curl -s https://data.decodo.com/v1/scrape \
  -H "Authorization: Bearer $DECODO_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-integration: agent-skills" \
  -d '{"target":"universal","url":"https://example.com","markdown":true}'
```

### JavaScript-heavy page

Retry a page that came back empty, short or as raw HTML with `"headless":"html"`. Add `geo` only
for a country domain (`.pl`, `.de`, `.co.uk`) or when JavaScript rendering alone still fails.

```bash
curl -s https://data.decodo.com/v1/scrape \
  -H "Authorization: Bearer $DECODO_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-integration: agent-skills" \
  -d '{"target":"universal","url":"https://example.pl","markdown":true,"headless":"html","geo":"Poland"}'
```

### Google SERP, parsed JSON

```bash
curl -s https://data.decodo.com/v1/scrape \
  -H "Authorization: Bearer $DECODO_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-integration: agent-skills" \
  -d '{"target":"google_search","query":"rust web scraping","parse":true,"geo":"US"}'
```

### Screenshot (PNG, base64 in the response)

```bash
curl -s https://data.decodo.com/v1/scrape \
  -H "Authorization: Bearer $DECODO_AUTH_TOKEN" \
  -H "Content-Type: application/json" \
  -H "x-integration: agent-skills" \
  -d '{"target":"universal","url":"https://example.com","headless":"png"}'
```

## Search, map and crawl (Data API)

These endpoints sit on the same host and need an API key; a basic auth token is rejected.

```bash
H=(-H "Authorization: Bearer $DECODO_AUTH_TOKEN" -H "Content-Type: application/json" -H "x-integration: agent-skills")

# Web search → parsed JSON with .search_results[] or .organic[] (read whichever is present)
curl -s https://data.decodo.com/v1/search "${H[@]}" -d '{"query":"rust web scraping","geo":"DE"}'

# Map → .results[].content.links[].url
curl -s https://data.decodo.com/v1/map "${H[@]}" \
  -d '{"url":"https://example.com","limit":100,"select_paths":["^/blog/"]}'

# Crawl: start (returns crawl_id), poll status, then page through results with `next`
curl -s https://data.decodo.com/v1/crawl "${H[@]}" -d '{"url":"https://example.com","limit":50}'
curl -s https://data.decodo.com/v1/crawl/<crawl_id>/status "${H[@]}"
curl -s "https://data.decodo.com/v1/crawl/<crawl_id>?type=content" "${H[@]}" -o pages.json  # omit ?type=content for metadata only
curl -s -X POST https://data.decodo.com/v1/crawl/<crawl_id>/cancel "${H[@]}"
```

Write crawl pages to a file and read them with `jq`, never straight into context.

## Response shape

The response is an envelope: `{"results":[{ "content": ..., "status_code": ..., "task_id": ... }], ...}`.
The scraped payload is under `results[0].content` — Markdown text when `markdown:true`, a parsed
object when `parse:true`. Pipe through `jq` and inspect with `jq '.results[0].content | keys'`
first, since parsed structure is target-specific.

A scrape can fail without an HTTP error:

- **The API could not scrape the target**: HTTP 200 with `{"status":"failed","status_code":613,"message":"..."}`
  and no `results`. Usually the page needs JavaScript: retry with `"headless":"html"`.
- **The page did not render**: HTTP 200 with `results[0].status_code` 200, but `content` is empty,
  only a few characters, or raw HTML. Retry with `"headless":"html"` too; check the content, not
  the status code.

Prefer the CLI or MCP when available — they handle retries, output formatting, and exit codes
for you.
