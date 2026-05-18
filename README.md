# Newsroom Automation Pipeline
### PDF → Claude API → Supabase → Newsletter

A Make.com scenario that watches a Google Drive folder for incoming PDF reports, sends them to the Claude API for extraction and rewriting, stores the structured output in Supabase, and fires a MailerLite newsletter automatically once both monthly articles are ready.

Two PDFs in. Two articles, one newsletter, zero manual editing.

---

## How it works

```
[1] Watch Drive Folder (every 15 min)
       ↓
[2] Download PDF
       ↓
[3] Set Variables  (slug, type, date — all derived from filename)
       ↓
[4] HTTP POST → Claude API  (PDF as base64 + structured prompt)
       ↓
[5] Parse JSON  (Claude returns structured article data)
       ↓
[6] Supabase → Create Row
       ↓
[7] Router
      ↙                        ↘
[8a] Move PDF                [8b] Search Supabase (month check)
     to /02_Processed               ↓
                             [9]  Aggregator
                                    ↓
                             [10] Filter  (need >= 2 articles)
                                    ↓
                             [11] MailerLite → Send Campaign
                                    ↓
                             [12] Supabase → Mark newsletter_sent = true
```

---

## Stack

| Tool | Purpose |
|---|---|
| Make.com | Orchestration |
| Google Drive | File trigger + archiving |
| Claude API (`claude-sonnet-4-6`) | PDF reading + article generation |
| Supabase | Article storage (PostgreSQL) |
| MailerLite | Newsletter delivery |

**Estimated monthly cost:** ~20 CHF total (Make.com Core + Anthropic API tokens)

---

## Files in this repo

```
├── newsroom_pipeline_blueprint.json   ← import this into Make.com
├── README.md                          ← this file
```

---

## Prerequisites

Before importing the blueprint, set up the following:

### 1. Google Drive folders

Create this folder structure in your Google Drive:

```
Reports/
└── MarketData/
    ├── 01_Intake/        ← drop PDFs here
    └── 02_Processed/     ← Make moves them here after success
```

### 2. Anthropic API key

1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Settings → API Keys → Create Key
3. Add a credit card under Plans & Billing (required for API access)
4. Save the key — starts with `sk-ant-...`

### 3. Supabase project + table

1. Create a new project at [supabase.com](https://supabase.com)
2. Choose a region close to your users
3. Open the SQL Editor and run:

```sql
CREATE TABLE marktberichte (
  id                     uuid DEFAULT gen_random_uuid() PRIMARY KEY,
  slug                   text UNIQUE NOT NULL,
  artikel_typ            text NOT NULL,
  publish_date           date NOT NULL,
  titel                  text NOT NULL,
  untertitel             text,
  lead                   text,
  abschnitte             jsonb,
  fazit_fuer_eigentuemer text,
  social_snippet         text,
  newsletter_kurz        text,
  quelle                 text,
  disclaimer             text,
  newsletter_sent        boolean DEFAULT false,
  created_at             timestamptz DEFAULT now()
);
```

4. Go to Settings → API and copy:
   - **Project URL**
   - **service_role key** (not the anon key — the anon key won't have write permissions)

### 4. MailerLite

1. Create an account at [mailerlite.com](https://mailerlite.com)
2. Subscribers → Groups → create a new subscriber group
3. Copy the Group ID from the URL
4. Integrations → Developer API → generate an API token
5. Verify your sender email address

---

## Filename convention (critical)

The entire workflow is driven by the filename. Do not deviate from this format.

```
TYPE_CC_YYYY-MM.pdf

Examples:
KON_CH_2026-05.pdf    →  Konjunktur report, May 2026
IMMO_CH_2026-05.pdf   →  Immobilien report, May 2026
```

| Characters | Content | Example |
|---|---|---|
| 0–5 | Report type | `KON_CH` or `IMMO_C` |
| 7–10 | Year | `2026` |
| 12–13 | Month (zero-padded) | `05` |

Module 3 slices these positions to derive the article type, slug, and publish date. A wrong filename produces wrong output silently.

---

## Importing into Make.com

1. Open Make.com → Create a new scenario
2. Click the three dots `...` at the bottom of the canvas
3. Select **Import Blueprint**
4. Upload `newsroom_pipeline_blueprint.json`
5. The scenario loads with all modules in place

---

## Setup after import

Go through each module and replace the placeholder values:

### Module 1 — Watch Drive Folder
- **Connection:** connect your Google account
- **Folder:** select `01_Intake`

### Module 2 — Download File
- **Connection:** same Google account

### Module 3 — Set Variables
- Nothing to change

### Module 4 — Claude API (HTTP Request)

> This is where most people get stuck. Read carefully.

- **Header `x-api-key`:** paste your Anthropic API key
- **Body Type:** must be set to **Raw**
- **Content Type dropdown** (inside the Raw section): must be set to `application/json`

> Setting the `content-type` header alone is not enough. You also have to set it in the Content Type dropdown inside the Raw body section. If you skip this, Make sends the body as form data and Claude returns a 400 error with a message that doesn't tell you why.

- Leave the request body untouched — `{{2.data}}` is the base64-encoded PDF from module 2, Make handles encoding automatically.
- Set **timeout** to `300` seconds. Claude processing a large PDF can take 30–60 seconds.

### Module 5 — JSON Parser

Claude returns its response as a text string inside a content array. This module extracts the actual JSON fields.

1. Click **Data structure → Add**
2. Name it `Claude_Article_Output`
3. Click **Generator → JSON**
4. Paste this sample and save:

```json
{
  "titel": "Sample title with a number",
  "untertitel": "One sentence hook",
  "lead": "2-3 sentence summary of the key message.",
  "abschnitte": [
    {
      "ueberschrift": "Section heading",
      "text": "Body text with facts and concrete examples.",
      "kennzahl": "+9.2% YoY"
    }
  ],
  "fazit_fuer_eigentuemer": "What this means for someone considering selling.",
  "social_snippet": "One sentence for social media, max 200 characters.",
  "newsletter_kurz": "Three sentences summarizing the key numbers.",
  "quelle": "FPRE Metaanalyse, Mai 2026",
  "disclaimer": "This report does not constitute investment advice."
}
```

### Module 6 — Supabase Create Row
- **Connection:** add new → paste your Project URL and **service_role key**
- **Table:** `marktberichte`
- Field mapping should auto-populate from the blueprint

### Module 7 — Router
- Nothing to configure

### Module 8a — Move PDF to Processed
- **Connection:** same Google account as module 1
- **Destination folder:** select `02_Processed`

### Module 8b — Supabase Search Rows
- **Connection:** same Supabase connection as module 6

### Module 9 — Aggregator
- Nothing to change

### Module 10 — Filter
- Pre-configured: passes only when `length(array) >= 2`
- This is what prevents the newsletter from firing after only the first PDF of the month

### Module 11 — MailerLite Campaign
- **Connection:** paste your MailerLite API token
- **From name:** your sender name
- **From email:** your verified sender address
- **Groups:** paste your subscriber group ID
- The HTML body is pre-built — update the domain URLs inside it to match your actual article URLs

### Module 12 — Supabase Update Row
- **Connection:** same Supabase connection

---

## Running a test

1. Set the scenario trigger to **On demand** while testing — this saves Make.com operations
2. Upload a correctly named PDF to `01_Intake`
3. Click **Run once** in Make.com
4. Watch each module turn green
5. Check Supabase Table Editor — the row should be there
6. Check Google Drive — the PDF should be in `02_Processed`

Once both PDFs for a month are processed and the filter passes, MailerLite will create and send the campaign automatically.

---

## Scheduling

Only activate this after a successful test run:

- Bottom left in Make.com → Scheduling → **Every 15 minutes**
- Toggle the scenario to **On**

---

## Troubleshooting

**Module 4 returns 401**
API key is wrong or missing. Regenerate at console.anthropic.com.

**Module 4 returns 400**
The body is being sent as form data instead of JSON. Check that the Content Type dropdown inside the Raw body section is set to `application/json`, not just the header.

**Module 5 throws JSON parse error**
Claude returned markdown fences around the JSON despite the prompt instruction. Check the raw output in Module 4's run history — it should start with `{`. If it starts with ` ```json `, add a text transform (regex replace) between modules 4 and 5 to strip the fences.

**Module 6 throws duplicate key error**
You are uploading the same PDF again. The `slug` column is UNIQUE. Delete the existing row in Supabase or rename the file with a different date.

**Module 8b returns no results**
The Supabase filter uses PostgREST syntax. Verify the filter string looks exactly like:
`publish_date=gte.2026-05-01&newsletter_sent=eq.false`

**Newsletter fires after only one article**
Make sure module 10's filter condition checks `length(10.array)` and not the bundle count from module 9 directly.

---

## Possible extensions

- Add an error handler on module 4 that moves the PDF to a `/03_Error/` folder and sends you an email notification
- Add a webhook trigger on module 6 to revalidate your frontend cache after saving (Next.js ISR, Astro, etc.)
- Post the `social_snippet` field to Instagram or LinkedIn via Buffer API after the newsletter goes out
- Replace MailerLite with any other ESP by swapping module 11 — all article data is available as mapped variables
