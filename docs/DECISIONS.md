# Decisions

Why things are the way they are. Revisit any of these freely; the reasons
matter more than the choices.

## Product
- **Plain, not personalised.** No accounts, no tracking, no ranking by user
  interest. This is the point of the project, not a missing feature.
- **No topic rules or preferences by default.** Occasional lifestyle stories
  at the top are fine. `extra_rules` exists but is empty.
- **Each regional tab is about its region.** Greek feeds are general front-page
  feeds, so G20 and Trump stories filled the Greece tab and buried Greek news.
  The prompt now scores events outside a non-world region 1-3 unless the region
  is involved. The coverage bonus is capped at +2, so such stories cannot beat
  local ones. Chosen over swapping to section feeds (feeds cannot be tested from the
  dev sandbox, and section feeds may be thinner); section feeds remain the fallback if this is not enough.
- **Regions as tabs, in the source's own language.** Greek stories stay Greek;
  the page does not translate.
- **Editorial serif look, one colour scheme for all regions.** Regions are
  categories, not brands.
- **Visible status log and AI disclosure on the page.** Readers should be able
  to see when it last updated and what failed.

## Technical
- **Static site on GitHub Pages.** Free, no server to maintain.
- **Gemini free tier, no billing.** Chosen after GitHub Models was retired.
  The Google project has no billing attached on purpose, so it cannot
  start spending.
- **One AI call per region and language, with a JSON schema.** Free-form
  answers came back garbled or short; the schema and count limits fixed that.
- **Code checks the model's output.** Numbers must appear in the source text,
  no links or markup, thin summaries are dropped. The model is not trusted
  to follow instructions on its own.
- **Update times are reliable, not punctual.** GitHub's cron skips and delays
  runs, so a frequent check decides whether an update is due, rather than a
  timer firing at the exact time.
- **Publish also runs when code or config changes on main.** Fixes show on the
  page straight away instead of at the next update time. Docs, tests and
  `VERSION` changes do not trigger it.
- **Honest User-Agent kept.** A browser-style one was tried (PR #3) to get past
  the Guardian's 403. It did not help and Bristol Post began returning HTTP 202,
  so it was reverted (PR #4). Blocked sources are replaced, not worked around;
  the Guardian is disabled and the Independent added.
- **Greece has five sources, picked by reach, then one per owner.** Reuters
  Institute 2026 and search-traffic rankings put Newsit, iefimerida and Proto
  Thema at the top. Newsit and in.gr share an owner with To Vima, so they are
  out. Proto Thema has no Greek RSS feed. iefimerida was added for reach and
  efsyn for a centre-left voice. Naftemporiki shares an owner with efsyn and is
  business-only, so it was left out. Ethnos and Channel 4 were also checked;
  Channel 4 News went into UK.
- **Sources are chosen for range, not volume.** A mix of public-service,
  independent and commercial outlets covers different viewpoints, as well as
  local and national coverage. Each must be free to read and have a feed that
  works reliably. Individual feeds will come and go, so the selection rule
  matters more than the list.
- **Few dependencies, plain Python.** No framework, no database.
