# Plain news

Static, non-personalised, multi-region news briefing on GitHub Pages.
RSS feeds → Gemini groups and summarises → code ranks and renders. See README.md.

## Commands
- Tests: `python -m unittest`
- Build locally: `python -m plainnews.build`
- Check what the scheduler would do: `GITHUB_REPOSITORY=dimkaram/plain-news python -m plainnews.updates --dry-run`

## Things to know
- `sources.yaml` is the only config. Prefer changing it over changing code.
- Updates are reliable, not punctual: GitHub's cron is unreliable, so
  `check-schedule.yml` decides when to start `publish.yml` (see `plainnews/updates.py`).
- Free Gemini tier only, with no billing on the project. Keep calls per run low.
- Scheduled workflows are disabled after 60 days without a commit. Bump `VERSION` to restart the clock.
- Cloud sandboxes can't reach the feeds or Gemini. Merging a change to `plainnews/`, `sources.yaml` or
  `requirements.txt` starts Publish on its own, so check that run (or start one by hand) to verify.
- Keep it simple: no personalisation, no topic filtering, few dependencies. The one built-in rule: non-world
  regions score out-of-region stories low (see `docs/DECISIONS.md`).

## Working with the owner
- One step at a time. For technical choices, state the preferred option and
  the alternatives with brief trade-offs and reasons, then wait for the choice.
- Keep answers short; he often reads on a phone.
- Don't ask him to run commands for information you already have.
- Changes go on a branch and a PR so `tests.yml` runs before merge.
