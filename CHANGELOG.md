# Changelog

## 2.0

Trip-neutral version, ready to reuse for any destination.

- `config/trip.yaml` is now an empty template with a commented example; runs do
  nothing until stops are added.
- Docs (README, START.md, CLAUDE.md) no longer describe a specific trip.
- Plan tests use a sample trip; selector fixtures renamed; selector tests accept
  `CHROMIUM_PATH` when Playwright and the installed browser versions differ.
- START.md covers enabling/disabling the workflow between trips.

## 1.0

The first trip: five stops, Oct 21 – Nov 5, 2026, daily 05:30 run, published
to GitHub Pages. Includes the start guide, config validation, `--cron` helper
and `find_location`. Tag: `v1.0`. To reuse that exact trip setup, check out the
tag and copy its `config/trip.yaml`.
