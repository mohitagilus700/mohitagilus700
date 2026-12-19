# Repository working notes

## Platform repository rename (2026-10-04)

- Infrastructure repository is now `agilusdiagnostics/gcp-platform-ops` (formerly `DevOps`), local directory `/Users/Mohit/Documents/agilus-gcp/gcp-platform-ops`. Cross-repository paths and links use the new name. Team names and `scripts/app-devops-pipeline` paths are unchanged. Historical backups retain their original repository references.

## update-readme.py: GitHub 422 "taking too long" is retried (2026-12-20)

- Run 50217462114 (2026-12-18) failed on the commits call for `agilusdiagnostics/go-consumer-service`
  (author + since filter): HTTP 422 "The request is taking too long to process". That is GitHub's
  server-side query timeout, not a bad query (the same call worked in the runs before and after),
  but `api()` treated every 422 as permanent and never retried.
- Fix: `api()` reads the error body BEFORE classifying; a 422 whose message contains "taking too
  long" is retried with the normal backoff, like a 5xx. Every other 422 (and 403) still fails fast:
  "unknown" must never render as 0.
- `since` is now sent as `YYYY-MM-DDTHH:MM:SSZ` (GitHub's documented form); `isoformat()` put a
  bare `+` in the query string, which decodes as a space.
- Tested with a mocked urlopen: timeout 422 then success (retried), timeout 422 on every attempt
  (ApiError naming the message and attempts), validation 422 (one call, fails fast), date format.
- Local `main` was 411 auto-update commits behind origin on 2026-12-20; the script and workflow were
  identical to origin, so the fix applies cleanly. Pull before committing.
