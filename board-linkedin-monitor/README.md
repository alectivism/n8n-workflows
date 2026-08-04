# Board LinkedIn Monitor

Weekly cron that scrapes LinkedIn posts from a configurable roster of accounts (board members, key prospects, partner orgs) and uses Claude to draft 3 candidate comments per post in a named leader's voice. Drafts queue to Airtable for human review. **Nothing posts automatically.**

## What it does

```
Weekly cron (Mon 8am ET)
  → Load Roster (Code node, with an ENABLED_TIERS kill switch)
  → Loop over members
      → Apify: fetch that member's latest LinkedIn posts
      → Flatten + keep posts from the last 8 days
      → Airtable: skip anything already queued (dedupe on post_id)
      → Claude: 3 candidate comments (short / medium / long) + a skip recommendation
      → Airtable: create the row with status 1-Pending
      → Slack: ping the review channel, unless Claude recommended a skip
```

15 nodes. The review side (approve a draft, mark it posted) is a separate webhook workflow and is not included here.

## Cost control

- `limit: 10` per Apify scrape, one call per roster member per week
- Weekly cadence, not daily
- Dedupe happens before the Claude call, so a re-seen post costs nothing
- Claude only runs on genuinely new posts
- Rough math: ~$0.25/week at 50 members, ~$0.55/week at 110

**The kill switch matters.** `Load Roster` ships with `const ENABLED_TIERS = []`, which matches no member, logs `[kill switch]`, and returns zero items. No Apify call runs and the workflow costs nothing until you set a tier deliberately.

## Before you run it

1. **Replace the roster.** `Load Roster` ships 10 obviously fake people with `example-` LinkedIn slugs. Swap in your own names and profile URLs. Set each member's `board_tier` and `suggested_author`.
2. **Fill the voice prompt.** The Claude node's system prompt has three placeholders:
   - `{{LEADER_VOICE_DESCRIPTION}}` — who is commenting and how they sound
   - `{{LEADER_TONE_DESCRIPTION}}` — the tone register, e.g. "energetic not shouty, sharp not rude, confident not arrogant"
   - `{{ORGANIZATION_PROGRAM_NAMES}}` — the real program and product names the model is allowed to cite, so it does not invent acronyms

   Everything around them (the three length budgets, the anti-AI-slop AVOID list, the strict JSON output contract, the skip criteria) is generic and worth keeping.
3. **Set `ENABLED_TIERS`** to the tiers you actually want scanned.

## Credentials to replace

Every credential ID in the JSON is a placeholder (`REPLACE_WITH_*`). After import, open each flagged node, create the matching credential, and select it.

| Node | Credential type | What it needs |
|---|---|---|
| Apify - Fetch LinkedIn Posts | HTTP Header Auth | Name `Authorization`, Value `Bearer apify_api_...` |
| Check If Post Exists / Create Airtable Post | Airtable Token API | A PAT with `data.records:read`, `data.records:write`, `schema.bases:read` on your base |
| Draft 3 Comments (Claude) | Anthropic API | Your Anthropic API key |
| Slack Notify | Slack OAuth2 | A bot with `chat:write` in the review channel |

Also fill `REPLACE_WITH_AIRTABLE_BASE_ID`, `REPLACE_WITH_AIRTABLE_TABLE_ID` (both Airtable nodes), and `REPLACE_WITH_SLACK_CHANNEL_ID`.

## Airtable schema

Create a base with one table. `post_id` is the primary field and the dedupe key.

| # | Field | Type | Options |
|---|---|---|---|
| 1 | `post_id` | Single line text | **Primary.** LinkedIn URN, e.g. `urn:li:activity:7XXXXXXXXX` |
| 2 | `board_member_name` | Single line text | |
| 3 | `company` | Single line text | |
| 4 | `board_tier` | Single select | your tier names, matching `ENABLED_TIERS` |
| 5 | `post_url` | URL | |
| 6 | `post_text` | Long text | rich text off |
| 7 | `post_date` | Date | `YYYY-MM-DD`, no time |
| 8 | `post_type` | Single select | `text`, `image`, `video`, `poll`, `article`, `repost` |
| 9 | `suggested_author` | Single select | your author keys |
| 10 | `draft_1_short` | Long text | |
| 11 | `draft_2_medium` | Long text | |
| 12 | `draft_3_long` | Long text | |
| 13 | `status` | Single select | `1-Pending`, `2-Approved`, `3-Posted`, `4-Skipped` |
| 14 | `selected_draft` | Single select | `short`, `medium`, `long`, `custom` |
| 15 | `reviewer` | Single line text | |
| 16 | `posted_at` | Date | filled after posting |
| 17 | `skip_reason` | Single line text | filled when status is `4-Skipped` |
| 18 | `created_at` | Created time | auto |

Add a `Pending` view filtered to `status = 1-Pending`, sorted by `post_date` descending. That is the review queue.

The `Create Airtable Post` node uses `autoMapInputData` with `typecast: true`, so field names must match exactly.

## Import

1. n8n → **Workflows** → **Import from File** → select `workflow.json`
2. Create and select the four credentials above
3. Fill the Airtable base/table IDs and the Slack channel
4. Replace the roster and the voice prompt placeholders
5. Set `ENABLED_TIERS`
6. Run once manually with a one-person roster, check the Airtable row, then activate

Import through the n8n UI, not the public REST API. `POST /api/v1/workflows` validates credential ownership and rejects the `REPLACE_WITH_*` placeholders on typed credentials; the file import path leaves those nodes unconfigured for you to fill in, which is the intent.

## Sanitized

No API keys, tokens, or webhook secrets. The roster is 10 invented people with `example-` profile slugs, the voice prompt is templated, and credential IDs, Airtable base/table IDs, the Slack channel ID, and workflow `id`/`versionId` are placeholders.

MIT. Part of the [content pipeline](https://www.alecfoster.com/guides/content-pipeline) behind alecfoster.com.
