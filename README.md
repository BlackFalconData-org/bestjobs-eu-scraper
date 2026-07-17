# BestJobs.eu Scraper

Extract structured data from [BestJobs.eu](https://BestJobs.eu) — job listings from BestJobs.eu, a leading Romanian job board. Export salary ranges, remote status, and direct apply links for every listing — ready for recruiters and labor-market analysis.

**[BestJobs.eu Scraper on Apify →](https://apify.com/blackfalcondata/bestjobs-eu-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Search with filters** — Search by keyword and location. Filter by 🌍 country, 📝 description format, and more.

**Detail enrichment** — Fetch full descriptions, salary data, direct apply URLs for each listing.

**Incremental mode** — Only get new or changed listings since your last run. Content hash per listing — no duplicates, no re-processing.

**Change classification** — Track unchanged, expired, cross-run repost detection across runs. Build audit trails of how listings evolve over time.

**Compact output** — Emit core fields only (AI-agent / MCP-friendly). Keeps response size small for LLM workflows.

**Description truncation** — Cap description length per listing to control output size and cost.

**Result cap** — Stop after N listings (up to 1.000). Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from BestJobs.eu on a schedule. Export to CSV, JSON, or directly to your database. Use compact mode to control output size.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from BestJobs.eu.

**Change monitoring**
Run daily or hourly in incremental mode to capture only new, updated, or expired listings. Perfect for price-tracking, churn analysis, and alerting pipelines.

**Compensation benchmarking**
Aggregate salary ranges across roles, industries, and locations on BestJobs.eu to inform pricing decisions, hiring plans, or candidate negotiations.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "query": "developer",
  "location": "Cluj-Napoca",
  "maxResults": 50,
  "includeDetails": true
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `query` | string | — | Job search keyword(s), e.g. "developer" or "asistent manager". Leave empty to browse the newest listings across all categories. Paste a JSON array for multiple keywords, e.g. ["developer","designer"]. |
| `startUrls` | array | `[]` | Paste BestJobs.eu search or category URLs (e.g. https://www.bestjobs.eu/locuri-de-munca/developer or …/developer/cluj-napoca-romania). Each URL becomes its own search; results are merged and deduped across all URLs. When provided, start URLs take precedence over the Search Term / Location fields. |
| `country` | enum | `"RO"` | Which market to search. |
| `location` | string | — | Romanian city to filter by, e.g. "Cluj-Napoca", "București" (or "Bucharest"), "Timișoara". Remote jobs are always included. Leave empty to search nationwide. Paste a JSON array for multiple cities. |
| `remoteOnly` | boolean | `false` | Keep only jobs that can be done remotely. |
| `maxResults` | integer | `25` | Maximum total results (0 = unlimited). |
| `includeDetails` | boolean | `true` | Fetch each job's full description, company info, spoken languages and view count. Turn off for a faster listing-only export. |
| `descriptionMaxLength` | integer | `0` | Truncate description to N chars. 0 = no truncation. |
| `compact` | boolean | `false` | Core fields only (for AI-agent/MCP workflows). |
| `descriptionFormat` | enum | `"all"` | Which description representations to emit. `all` keeps description + descriptionText + descriptionHtml + descriptionMarkdown (default, back-compat). `text` / `html` / `markdown` keep only one variant — typically halves output size. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string / empty-array fields (and fully-null nested objects like socialProfiles) from each output record. Off by default to preserve dataset schema compatibility; turn on to slim output for LLM / agent consumption. |
| `incrementalMode` | boolean | `false` | Compare against previous run state. stateKey is optional — defaults to a stable key derived from your search inputs (query, location, country) so different searches never share state. |
| `stateKey` | string | — | Optional. Stable identifier for the tracked search universe. Leave empty to auto-generate from search inputs. |
| `emitUnchanged` | boolean | `false` | Also emit jobs that have not changed since the last run (incrementalMode only). |
| `emitExpired` | boolean | `false` | Also emit jobs that have disappeared since the last run (incrementalMode only). |
| `skipReposts` | boolean | `false` | When incremental, skip jobs whose content matches an expired job from a prior run (cross-run repost detection). |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID (e.g. "-100123456789"). Required when telegramToken is set. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. Server Settings → Integrations → Webhooks → New Webhook. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. api.slack.com/messaging/webhooks. |
| `notificationLimit` | integer | `5` | Maximum number of jobs included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When Incremental Mode is on, only send notifications for NEW and UPDATED jobs. Has no effect outside incremental mode. |
| `whatsappAccessToken` | string | — | WhatsApp Cloud API permanent access token (System User token from Meta Business). Recipient must have messaged the business number within the last 24h (service-conversation window — free since Nov 2024). |
| `whatsappPhoneNumberId` | string | — | Your WhatsApp Business phone-number ID (numeric, from Meta dashboard). Required when whatsappAccessToken is set. |
| `whatsappTo` | string | — | Recipient phone in E.164 format without + (e.g. "436641234567"). Recipient must have messaged your business number within last 24h. |
| `webhookUrl` | string | — | Receives a JSON POST with {metadata, items} after each run. Universal escape hatch for n8n / Make / Zapier / custom backends. |
| `webhookHeaders` | object | — | Optional JSON object of custom headers (e.g. {"Authorization":"Bearer ..."}). |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results (including any contact details). Best-effort across MCP connectors as Apify expands its catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 58-field schema. Missing values are `null` — never omitted.

- `jobId`
- `jobKey`
- `slug`
- `title`
- `company`
- `companyLogo`
- `companyUrl`
- `companyRating`
- `companyDescription`
- `location`
- `cities`
- `latitude`
- `longitude`
- `description`
- `descriptionText`
- `descriptionHtml`
- `descriptionMarkdown`
- `employmentType`
- `remote`
- `partialRemote`
- `relocation`
- `workplaceJob`
- `languages`
- `vacancies`
- `views`
- `rating`
- `applicationCount`
- `premium`
- `highlighted`
- `salaryText`
- `salaryMin`
- `salaryMax`
- `salaryCurrency`
- `salaryType`
- `salaryEstimated`
- `salaryConfidential`
- `url`
- `portalUrl`
- `applyUrl`
- `hasOwnApplyUrl`
- `extractedEmails`
- `extractedPhones`
- `extractedUrls`
- `socialProfiles`
- `searchQuery`
- `contentQuality`
- `detailFetched`
- `scrapedAt`
- `source`
- `contentHash`
- `changeType`
- `firstSeenAt`
- `lastSeenAt`
- `previousSeenAt`
- `expiredAt`
- `isRepost`
- `repostOfId`
- `repostDetectedAt`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "jobId": "aa836db3f5d32311834ca6ce71631a11596d461a1d42d4f7d0bc8c5af6a4e6c9",
  "jobKey": "52038312",
  "slug": "senior-full-stack-developer-98",
  "title": "Senior full stack developer",
  "company": "AROBS Transilvania Software",
  "companyLogo": "https://imgcdn.bestjobs.eu/cdn/el/plain/employer_logo/58318a820d0f4.jpg",
  "companyUrl": "https://www.bestjobs.eu/company-profile/arobs-transilvania-software-s-a",
  "companyRating": 4.4,
  "companyDescription": "Find out if you #PuzzleIn AROBS! Find your place in the culture of involvement and continuous education AROBS Transilvania Software was born in the heart of Transylvania, in local …",
  "location": "Cluj-Napoca, România",
  "cities": [
    "Cluj-Napoca, România",
    "Baia Mare, România",
    "Iași, România"
  ],
  "latitude": 46.7712101
}
```

*Truncated — full records contain 58 fields. See Output fields for the complete schema.*

**[Try BestJobs.eu Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/bestjobs-eu-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.00005 |
| Result | $0.0015 |

See the [actor on Apify](https://apify.com/blackfalcondata/bestjobs-eu-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How do I scrape BestJobs.eu?**
Use this actor on Apify to extract structured data from BestJobs.eu. Configure your search query and filters in the input, then click Start — no coding required.

**How do I get BestJobs.eu data as JSON, CSV, or Excel?**
The actor writes each listing to Apify's dataset. Download as JSON, CSV, or Excel from the Console, stream via the API, or push to Make, Zapier, Airbyte, or Keboola.

**Is it legal to scrape BestJobs.eu?**
Web scraping of publicly available data is generally legal. This actor only accesses publicly visible information. Always check BestJobs.eu's terms of service for your specific use case.

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**How does incremental mode work?**
Each listing gets a content hash. On subsequent runs, only new or changed listings are emitted — saving time, compute, and storage. Expired listings can be tracked separately.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

- [Djinni Scraper](https://apify.com/blackfalcondata/djinni-scraper?fpr=1h3gvi) — Ukraine & CEE tech jobs with salary and English level
- [Work.ua Scraper](https://apify.com/blackfalcondata/work-ua-scraper?fpr=1h3gvi) — Ukraine's work.ua job listings
- [NoFluffJobs Scraper](https://apify.com/blackfalcondata/nofluffjobs-scraper?fpr=1h3gvi) — Poland & CEE IT jobs with transparent salary ranges
- [OLX Jobs Scraper](https://apify.com/blackfalcondata/olx-jobs-scraper?fpr=1h3gvi) — OLX job listings across 7 CEE countries
- [Prace.cz Scraper](https://apify.com/blackfalcondata/prace-scraper?fpr=1h3gvi) — Czech Republic's prace.cz job board
- [Profession.hu Scraper](https://apify.com/blackfalcondata/profession-scraper?fpr=1h3gvi) — Hungary's profession.hu job board

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [BestJobs.eu Scraper](https://apify.com/blackfalcondata/bestjobs-eu-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 07*
