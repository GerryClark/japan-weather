# Trip Weather Report

## Goal
Build and maintain a tool that captures AccuWeather screenshots for each stop of
a trip and publishes them as **one combined web page**. It must run **in the
cloud on a schedule** (the owner will be traveling, away from their computer)
and also be **runnable manually on demand**, ideally from a phone. It is reused
from trip to trip: only `config/trip.yaml` changes.

Trip locations, dates, time zone and run time live in `config/trip.yaml`. That
file is the single source of truth. Never hard-code dates, cities or time zones
in scripts, templates, tests or docs. The committed default is an empty template
(`locations: []`), in which case every run is a no-op.

## What each run produces

For every location in `config/trip.yaml`, in trip order:

1. **10-day overview.** Screenshot of the AccuWeather daily forecast
   (`/daily-weather-forecast/`), **cropped to only the rows/cards for that
   location's dates**. If some of the location's dates are beyond the forecast
   range, show the dates that are available and add a note listing the missing
   dates: "Forecast not yet available for May 18–20."
   If none are available, show the note only (no screenshot).

2. **Hourly detail, per date, in two parts.** For each date at that location:
   - **Day:** `day_hours` (default 06:00–17:59, trip local time)
   - **Night:** `night_hours` (default 18:00 that date to 05:59 the next morning)
   Each part is its own cropped screenshot of the AccuWeather hourly forecast
   (`/hourly-weather-forecast/`, which uses a `?day=N` query parameter).
   Crop to only the hours in that window. If any hours in the window are not
   covered yet, show what exists and say "Hourly forecast not yet available for
   <window>". If none are covered, show the message only.

Travel days appear under both locations (departure and arrival). That is intended.

### Combined page
- One static `index.html` in `site/`, grouped by location, then by date.
- A header showing "Last updated: <timestamp in trip time and `home_timezone`>"
  plus a summary line per location (e.g., "Lisbon: overview 5/5 days, hourly 0/10 parts").
- The page title comes from `title` in the config.
- A jump menu to each location. Mobile-friendly: the owner reads this on a
  phone while traveling. Images should be `loading="lazy"`, scale to width, and be
  compressed (WebP or optimized PNG/JPEG, target under 300 KB each).
- Keep a small `site/history/` of the previous few runs' pages, so a bad scrape
  does not wipe out the last good images. If a capture fails for one item,
  reuse the last good image and mark it "stale, captured <time>". Never fail
  the whole run because one item failed. Never publish a blank or
  loading-placeholder image as current.

## Architecture

```
<repo>/
├── CLAUDE.md                     # this file
├── README.md                     # how to run manually / trigger from phone
├── START.md                      # owner's quick guide: daily use + new-trip setup
├── CHANGELOG.md                  # versions
├── config/
│   └── trip.yaml                 # title, time zones, run_at, hour windows, locations
├── src/
│   ├── capture.py                # Playwright: open pages, find rows, crop screenshots
│   ├── accuweather.py            # URL building + DOM selectors (keep all selectors here)
│   ├── plan.py                   # trip.yaml + today → shots; config validation; --cron
│   ├── build_page.py             # renders site/index.html from manifest.json
│   ├── find_location.py          # look up and verify accuweather_url for a place
│   └── diagnose.py               # debug one page when captures break
├── templates/
│   └── report.html.j2            # Jinja2 template for the combined page
├── site/                         # published output (GitHub Pages), generated, not committed
├── tests/
│   ├── test_plan.py              # date math, night window wrap, travel-day overlap, config
│   ├── test_capture.py           # fallback, blank detection, image output
│   ├── test_selectors.py         # selectors against saved HTML
│   └── fixtures/                 # saved AccuWeather HTML for offline selector tests
├── requirements.txt              # playwright, pyyaml, jinja2, pillow, pytest
└── .github/workflows/weather.yml
```

Stack: Python 3.11+, Playwright (Chromium), Jinja2, Pillow. Keep it simple; no
framework.

### Cropping approach
Prefer **element screenshots** over pixel math: locate the DOM element for each
matching day row or hour row, compute the union bounding box of the first and
last matching elements, and screenshot that clip region (`page.screenshot(clip=...)`).
Read dates/hours from the DOM (hour rows carry a Unix timestamp id), not from
position, and interpret them in the trip's time zone. AccuWeather paints grey
loading placeholders first: scroll rows into view and retry until the crop has
real content. Dismiss cookie/consent banners and ad overlays before capturing.
Use a fixed viewport (e.g., 1280×2000), `locale="en-US"`, and the trip's
time zone as `timezone_id`.

### Forecast availability
Do not assume coverage limits. Detect them at run time from what the page
actually lists (the free daily view has been about 15 days and hourly about 4
days, but this changes). `plan.py` decides what to attempt; `capture.py`
reports what was really found.

## Scheduling & manual runs

**GitHub Actions** (`.github/workflows/weather.yml`)
- `on.schedule`: once a day at `run_at` trip local time. Cron is UTC, so the
  line is regenerated for each trip with `python -m src.plan --cron`.
- `on.workflow_dispatch`: manual run from the GitHub website or mobile app
  (Actions → Weather report → Run workflow).
- Steps: checkout → set up Python → install → check config → stop early if no
  trip or past `end_date` → install Chromium → capture → build page → deploy
  `site/` to GitHub Pages. The last good `site/` is kept in the Actions cache so
  "reuse last good image" works across runs.
- Pushes to `claude/**` branches run a preview (tests + diagnostics, no deploy).
- Between trips the owner may disable the workflow in the Actions tab; enabling
  it again is part of new-trip setup.

**Fallback if AccuWeather blocks GitHub runner IPs** (403, captcha, empty page):
run the same scripts from a Claude Code on the web scheduled task on this repo,
with network access allowing `accuweather.com` and `awxcdn.com`. Document
whichever one works in README.md.

Do not use any API key or paid AccuWeather API unless the owner approves it.

## Privacy
The published page and repo contain **weather only**: city labels and dates.
Do not commit hotel names, addresses, booking numbers, seat numbers, flight
numbers or phone numbers. If Pages must be public (free plan), keep it that way.
Otherwise use a private repo with Pages (paid plan) or an unguessable path.

## Working rules for Claude Code
- Setting up a trip: look up and verify each location's AccuWeather URL with
  `python -m src.find_location` (never guess location keys), fill
  `config/trip.yaml`, run `python -m src.plan` until it reports no problems,
  update the workflow's cron line from `python -m src.plan --cron`, and show the
  URLs to the owner.
- If AccuWeather's layout changes, save fresh HTML into `tests/fixtures/` and
  update selectors in `src/accuweather.py` until the selector tests pass.
- Run the pipeline once (manual workflow run) and show the owner the page
  before relying on the schedule.
- Before a trip, most items legitimately show "not yet available". That is
  correct output, not a bug.
- After setup, give the owner: the Pages URL, how to trigger a manual run from
  the phone, and when the schedule runs in trip time and their home time.
