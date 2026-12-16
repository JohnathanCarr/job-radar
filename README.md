# job-radar

Polls company ATS job boards (Greenhouse, Lever, Ashby, Workday) and the SimplifyJobs
new-grad dataset once a day. Publishes only roles that match the title/location/age filters
and that this repo hasn't seen before. A job's freshness is the date its ID first appeared here,
not a job board's "posted" date.

No LLM calls, scoring, or personal data. Output is read by a separate triage task from
`https://raw.githubusercontent.com/<owner>/job-radar/main/data/new.json`.

## Pipeline

| Time (CT) | Step | Writes |
|---|---|---|
| ~03:17 | `job-radar` (this repo, GitHub Actions) polls ATS boards + Simplify | `data/new.json` |
| ~06:30 | Agency sweep (Claude Duet) browses the enabled agencies in `config/agencies.yaml` | tracker tab **Agency Staging** |
| 08:00 | Triage (scheduled Claude task) dedupes both inputs, applies gates, scores Fit 1-5 | tracker tab **Inbox** |

Agency job boards have no shared ATS or public API, and several sit behind bot protection, so
they are browsed by an agent rather than polled from GitHub Actions. All scoring stays in triage
so every source is judged by the same rules.

### Agency Staging contract

One row per posting, written by the sweep, read by triage. Columns in order:

| Column | Notes |
|---|---|
| `uid` | `agency:<slug>:<job id from the posting URL>` |
| `source` | always `agency` |
| `agency` | name as in `agencies.yaml` |
| `title` | as posted |
| `location` | as posted |
| `employment_type` | `contract`, `contract-to-hire`, `permanent`, or blank |
| `pay` | as posted, e.g. `57-66 USD/hr` |
| `url` | posting URL |
| `posted_at` | `YYYY-MM-DD` or blank |
| `first_seen` | `YYYY-MM-DD`, date the sweep first wrote the row |
| `recruiter` | only if the posting names one |
| `client_hidden` | `true` when the posting only says "our client" |
| `processed` | blank; triage sets `YYYY-MM-DD` after reading the row |

Triage applies `config/filters.yaml` title and location rules to agency rows too.

## Run

```bash
pip install -r requirements.txt -r requirements-dev.txt
python -m radar.main              # normal daily run
python -m radar.main --bootstrap  # fill seen/jobs; new.json gets only jobs posted in the last 7 days
python -m radar.main --only greenhouse   # debug: feeds whose key contains the text
pytest
python -m radar.suggest --days 60 --min 1   # print watchlist.yaml stubs from the Simplify dataset
```

`radar.suggest` lists companies with Texas or remote-US software roles on Simplify in the last
N days whose posting URLs are on Greenhouse, Lever, Ashby or Workday, skipping companies already
on the watchlist. It prints YAML stubs. Fill in `size`/`city`/`why`, and check the endpoint
before adding one.

If `data/seen.json` doesn't exist, the run bootstraps automatically.

GitHub Actions (`.github/workflows/radar.yml`) runs daily at 09:17 UTC (03:17 CST / 04:17 CDT),
commits `data/` as `radar: YYYY-MM-DD (+N new)`, and fails the job (after committing) when more
than half of the feeds error. Run it manually from the Actions tab; the `bootstrap` input does a
bootstrap run.

## Output (`data/`)

| File | Contents |
|---|---|
| `new.json` | `{run_at, count, jobs: [...]}`: jobs first seen this run. Sorted by location tag (preferred first), then `posted_at` desc. Overwritten every run. |
| `jobs.json` | `{run_at, count, jobs: {uid: job}}`: every currently matching job, ordered by `first_seen` desc, then `posted_at` desc. |
| `seen.json` | `{uid: first_seen}`. Entries older than 120 days are pruned unless the job is still live. |
| `run_log.json` | Per feed: `fetched`, `kept`, `new`, `error`; plus totals and runtime. |

Job fields follow the triage contract (brief §11): `uid, source, company, title, locations, remote,
url, posted_at, first_seen, company_size, tags`. One field was added: `meta`, a dict of provenance
fields (`feed`, `posted_at_field`, `posted_at_approx`, `alt_uids`, Simplify `category`/`degrees`/
`sponsorship`). Triage can ignore it.

Tags: `watchlist`, `simplify`, one of `loc-preferred` / `loc-acceptable` / `other-us`, and the
Simplify sponsorship tags `us-citizen-required`, `no-sponsorship`, `offers-sponsorship`.

## Config

- `config/watchlist.yaml`: companies polled directly. Workday `site` can be a list.
- `config/filters.yaml`: title/location/age rules.
- `config/unsupported.yaml`: companies on iCIMS/Oracle/SuccessFactors, to check by hand.
- `config/agencies.yaml`: staffing agencies for the agency sweep, with search URLs per metro and
  the LinkedIn search string triage uses for "Find a contact". Not read by `radar.main`.

## Where live data differed from the brief (verified 2026-11-18)

- **Greenhouse**: `content=true` is not used. `first_published` and `updated_at` come back
  without it, and descriptions add many MB per run (SpaceX has ~2.8k jobs). `absolute_url` is now
  usually `job-boards.greenhouse.io/...`. Some boards put several locations in one string
  separated by `;` or `|`; these are split.
- **Ashby**: titles can have leading/trailing whitespace (trimmed). `isRemote` can be true for
  jobs whose primary location is an office. A remote flag counts as remote-US only when a
  location is in the US (or none is listed).
- **Workday**: `locationsText` is `"N Locations"` for multi-location jobs. For those, the radar
  fetches the job detail (`GET .../wday/cxs/{tenant}/{site}{externalPath}` → `location` +
  `additionalLocations`), but only when the title passes the filter. `total` is only reliable on
  the first page. `posted_at` is derived from relative text (marked `posted_at_approx`), and the
  earliest value recorded for a uid is kept so it doesn't drift.
  **Workday returns HTTP 429 to automated clients.** From this dev container and from GitHub
  Actions, every tenant tried was refused, including with a browser User-Agent (tried and
  reverted). Sentry answered briefly, then started refusing too. No Workday feeds are on the
  watchlist; those companies are in `unsupported.yaml`. The Workday source stays in the code for
  any tenant that allows access.
- **Simplify**: matches the brief. One extra sponsorship value: `Offers Sponsorship`.

## Changes to the brief's filter config

- Location regexes are wrapped in `\b...\b`. Without boundaries, `addison` matched "Madison, WI".
- Title `include` adds `sw` (Visa posts "SW Engineer").
- New `title.exclude_hardware` regex (silicon, ASIC, FPGA, RTL, mechanical, electrical, ...).
- Cross-source dedupe also strips a trailing `/apply` or `/application` from URLs (Simplify
  often links the application page, the ATS links the posting).

## Open issues

- Workday tenants block automated access (see above). Sentry, Visa, Chevron, BP, Insperity,
  PROS, Memorial Hermann and Westlake are in `unsupported.yaml` for manual checks.
- NOV (Oracle), Kinder Morgan (iCIMS), NRG and Phillips 66 (SuccessFactors) aren't on a
  supported ATS; they are in `unsupported.yaml`.
