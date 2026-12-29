# Content Pipeline: Web Capture Webhook

Webhook endpoint for a browser extension or share target. Scrapes a URL through Jina Reader, falls back to Firecrawl when the page needs JS rendering, and files the page in Notion as a full-text source plus one content idea scored by Claude.

## How it works

- **Trigger:** webhook — POST to `/content-capture`, with your secret in the `X-Webhook-Secret` header
- **Nodes:** 15
- **Sink:** two pages per share in a Notion database (the shared intake DB for the pipeline): a Source and one Idea

### Request body

```json
{
  "url": "https://example.com/article",
  "title": "Optional title",
  "content": "Optional body text the caller already has",
  "needsScrape": true,
  "source": "arcpush",
  "sourceType": "web",
  "redditImages": []
}
```

If the caller supplies `content`, the workflow files what it was given and skips scraping. If it sets `needsScrape: true`, the scraper chain runs.

### Scraper chain

```
Scrape via Jina Reader → Jina Returned Content? → (true)  Merge Scraped Fields
                                                → (false) Scrape via Firecrawl → Merge Scraped Fields
```

- **Jina Reader** (`GET https://r.jina.ai/<url>`) is the default. Fast, returns markdown as plain text. The free tier works with no credential; add one only if you hit rate limits.
- **Firecrawl** (`POST https://api.firecrawl.dev/v2/scrape`) is the fallback for JS-rendered and anti-bot pages.
- Both HTTP nodes run with **Always Output Data** on and **On Error: continue**, so a failed Jina call falls through to Firecrawl instead of killing the run.

The gate between them is one expression:

```js
typeof $json.data === "string"
  && $json.data.length > 200
  && !$json.data.includes("Warning: Target URL returned error")
```

A length floor alone is not enough. Jina answers a blocked page with HTTP 200 and a stub that begins `Warning: Target URL returned error 403: Forbidden`, and that stub can clear a naive character count. Testing for the warning string is what routes those pages to Firecrawl.

`Merge Scraped Fields` normalizes the two response shapes. Jina puts markdown in `$json.data` as a string; Firecrawl puts it in `$json.data.markdown` with the title in `$json.data.metadata.title`. It also records which service ran in a `scraper` field, written to the Notion `Comment` property as `Scraped via jina` / `Scraped via firecrawl` / `Scraped via extension`. After a week of captures that tells you how often Jina alone was enough, which is the number that decides whether Firecrawl earns its bill.

### Reddit

Neither scraper is dependable on Reddit (verified 2026-08-04):

- **Firecrawl** returns `403` with an explicit "we do not support this site" message.
- **Jina** is inconsistent. It sometimes returns the page and sometimes returns its 403 warning stub, depending on whether Reddit's edge blocks that request.
- Appending `.json` to a Reddit URL, which used to work, now returns `403`.

Send Reddit through the `content` field instead: have the browser extension pass the post body it can already read from the rendered page, with `needsScrape: false`. That is what the pass-through branch is for.

### Source page and Idea page

After the scrape, `Build Capture` writes a **Source** page (`Type = Source`) with the full text under `## Article`, `## Post` (Reddit) or `## Transcript` (YouTube or Vimeo), up to about 178,000 characters in 1,900-character paragraphs (Notion takes 100 blocks per request and 2,000 characters per text item).

`Claude Extract Capture Idea` then reads up to 60,000 characters and returns exactly one idea: hook, key points, observations, quotes, topics, audience, utility, hot-take potential, format, draft angle. The person picked the link by hand, so the prompt forbids an empty answer and `Parse Capture Idea` sets Relevance to High; utility and hot-take potential come from the model. Quotes are checked against the text and dropped when they don't appear in it.

`Notion: Create Idea Page` writes the **Idea** (`Type = Idea`), linked to the Source through the `Episode Source` relation. The Claude node runs with **On Error: continue**: if the call fails or the reply can't be parsed, the Idea is still written with the title, link and first 500 characters, so a share is never lost.

## Credentials to replace

Every credential ID in the JSON is a placeholder (`REPLACE_WITH_*`). After import, open each flagged node, create the matching credential in your own instance, and select it.

| Node | Credential | Type | Value |
|---|---|---|---|
| Scrape via Jina Reader | Jina Reader | HTTP Header Auth | Name `Authorization`, Value `Bearer jina_...` (optional; the free tier works keyless) |
| Scrape via Firecrawl | Firecrawl API | HTTP Header Auth | Name `Authorization`, Value `Bearer fc-...` |
| Notion: Create Capture Source, Notion: Create Idea Page | Notion API v2 | HTTP Header Auth | Name `Authorization`, Value `Bearer <integration token>` |
| Claude Extract Capture Idea | Anthropic API | HTTP Header Auth | Name `x-api-key`, Value your Anthropic key |
| Web Capture Webhook | Webhook secret | HTTP Header Auth | Name `X-Webhook-Secret`, Value a long random string (`openssl rand -hex 32`). n8n answers 403 to any request without it. |

The model comes from the n8n variable `ANTHROPIC_MODEL`. Keys belong in credentials, never in a node's header parameters. A header parameter ends up in the workflow JSON, in every export, and in the execution log.

Get keys at [jina.ai/reader](https://jina.ai/reader), [firecrawl.dev](https://www.firecrawl.dev/app/api-keys) and [console.anthropic.com](https://console.anthropic.com/).

## Notion properties

The two Code nodes `Build Capture` and `Parse Capture Idea` build the page bodies. Replace `REPLACE_WITH_DATABASE_ID` in both, and create these properties or rename them in the code.

| Property | Type | Written on |
|---|---|---|
| Title | title | both |
| Type | select (`Source`, `Idea`) | both |
| Source Type | select (`manual`) | both |
| Source URL | url | both |
| Episode | rich text | both |
| Transcript Source | select | both |
| Comment | rich text | both |
| Episode Source | relation to the same database | Idea |
| Summary | rich text | Idea |
| Relevance, Utility, Hot Take Potential | select (`High`, `Medium`, `Low`) | Idea |
| Format | select | Idea |
| Topics, Audience | multi-select | Idea |
| Extraction Model | select | Idea |
| Status | status (`Not started`) | Idea |

## Import

1. n8n → **Workflows** → **Import from File** → select `workflow.json`
2. Replace the placeholder credentials (above)
3. Point both Code nodes at your own Notion database ID
4. Run once manually, then activate

Test with three requests to exercise every branch: a static page (`https://example.com`) exits on Jina, an anti-bot page (`https://www.g2.com/`) falls through to Firecrawl, and a request carrying `content` with `needsScrape: false` skips the scrapers. Each should leave one Source and one linked Idea in the database.

## Sanitized
No API keys, tokens, or webhook secrets. Credential IDs, workflow `id`/`versionId`, and personal identifiers (Notion DB IDs, monitored rosters) are placeholders or samples.

MIT. Part of the [content pipeline](https://www.alecfoster.com/guides/content-pipeline) behind alecfoster.com.
