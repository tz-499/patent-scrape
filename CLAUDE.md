# patent-scrape

Weekly batch job that reads every new US patent grant and published application,
keeps the ones matching the topics in `config.yaml`, and commits a ranked Markdown
digest to `digests/`. See `README.md` for setup and usage.

## Layout

- `patent_tracker/odp.py` - USPTO Open Data Portal client: lists weekly files
  (`ipgYYMMDD.zip` grants, Tuesdays; `ipaYYMMDD.zip` applications, Thursdays) and
  downloads them. Shared session retries 429s with backoff; the API rate-limits
  back-to-back calls, so keep calls spaced out.
- `patent_tracker/parse.py` - each weekly file is ~10k XML documents concatenated;
  split on `<?xml` and parse one document at a time (keeps memory flat on ~1 GB files).
- `patent_tracker/score.py` - stage 1: CPC-prefix or keyword hit per topic. Stage 2:
  TF-IDF cosine similarity to the topic description plus CPC/keyword/assignee boosts.
  `select()` keeps one entry per application number and at most `max_per_assignee`.
- `patent_tracker/summarize.py` - optional Claude summaries for top matches; runs only
  when `ANTHROPIC_API_KEY` is set. Failures are logged and skipped, never fatal.
- `patent_tracker/digest.py` - renders the Markdown digest.
- `patent_tracker/cli.py` - `python -m patent_tracker run`; tracks processed files in
  `data/state.json`. `--file` runs on a local zip/xml without the API; `--force` reprocesses.
- `.github/workflows/weekly.yml` - Fridays 09:17 UTC (GitHub often starts it hours late);
  tests, run, commit `digests/`, `data/matches/`, `data/state.json`.

## Working here

- Run tests with `python -m pytest -q`. They use `tests/fixtures/sample_week.xml`, a
  hand-written file in the real format, so they need no API key or network.
- Tune topics and scoring in `config.yaml`, not in code.
- Don't commit raw downloads (`data/raw/` is gitignored) or any API key.

## Status (as of 2026-12-22)

- Scheduled runs have succeeded every week since the Nov 20 rate-limit fix.
- No digest has LLM summaries yet: the `ANTHROPIC_API_KEY` repo secret has not been
  added, so the `summarize.py` path has never run against the real API.

## Open to-dos

1. Add the `ANTHROPIC_API_KEY` secret, trigger a run, and verify/fix the summaries.
2. LLM reranking: take the top ~30 TF-IDF matches per topic, have Claude score 1-5,
   order the final 15 mostly by that score and drop 1-2s. This replaces the idea of
   raising `scoring.min_score` to ~0.25.
3. The "Idle compute and GPU scheduling" topic fills with generic resource-scheduling
   patents on weak weeks; reranking (item 2) is the intended fix.
4. Later ideas from the original plan: embeddings instead of TF-IDF, novelty/trend
   scoring, a historical backfill from Google Patents on BigQuery, EPO coverage.
