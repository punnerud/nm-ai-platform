# Server findings

Findings from a local end-to-end review of this repository at commit `a607f78`.

The platform shell was started with Docker Compose, seeded with a throwaway
competition and two tasks, and driven through the full submission path — browser
API and MCP agent, both `endpoint` and `code` mode — until scores reached the
leaderboard. Every finding below was reproduced against a running stack; none is
inferred from reading alone.

Seed data, the demo validator and all scratch files were kept outside the
repository, which was left unmodified during the review — `git diff a607f78 -- apps/`
is empty. Finding 1 was additionally re-verified from a pristine clone built with
`--no-cache`, to rule out the review environment as a cause.

## Summary

| # | Severity | Finding | Location |
|---|---|---|---|
| 1 | **Critical** | Validator cannot start — all three documented entry points | `apps/validators/Dockerfile:18` |
| 2 | Medium | No submission UI for `endpoint` tasks | `apps/frontend/.../submit-client.tsx:114` |
| 3 | Medium | Quota request targets a route that does not exist | `apps/frontend/.../submit-client.tsx:47` |
| 4 | Low | `max_upload_mb` missing from the task list response | `apps/backend/app/routers/competitions.py:48` |
| 5 | Low | Lost lease cancels the rest of the batch | `apps/validators/validator-template/main.py:44` |
| 6 | Low | `batch_jobs` and `private_evaluations` have no worker | `apps/backend/app/routers/code_submissions.py:692` |

What passed: 70 backend tests, 6 validator tests, 3 mcp-challenge tests,
`schema_integrity.sql`, `ruff` and `compileall` — all green. Eight separate
attempts to bypass a platform rule (wrong submission mode, plain HTTP, credentials
in URL, missing `Origin`, unauthenticated write, joining a locked roster, reading
another team's submission, minting a token from a `cmp_` token) were each rejected
by the correct layer.

---

## 1. Validator image cannot start at all — Critical

`apps/validators/Dockerfile:18`

```dockerfile
WORKDIR /app
COPY --chown=appuser:appuser shared/ shared/
COPY --chown=appuser:appuser validator-template/ validator-template/
CMD ["python", "validator-template/main.py"]
```

Running a script by path puts the *script's* directory on `sys.path`, not the
working directory. `sys.path[0]` is therefore `/app/validator-template`, and
`/app` is never on the path, so `from shared import db` at `main.py:4` fails
before any other code runs. The Dockerfile never sets `PYTHONPATH`.

Any operator who follows the task author guide — copy the template, implement
`BaseScorer`, build the image — gets a container that exits immediately.

**Reproduce**

```bash
docker build -t championship-validator -f apps/validators/Dockerfile apps/validators
docker run --rm -e TASK_ID=<any-uuid> championship-validator
# ModuleNotFoundError: No module named 'shared'   (main.py line 4)

docker run --rm -e PYTHONPATH=/app -e TASK_ID=<any-uuid> championship-validator
# RuntimeError: Implement TemplateScorer and set TEMPLATE_READY=true …  (line 66)
```

With `PYTHONPATH=/app` the process reaches the intended fail-closed guard, which
confirms the import path is the only thing in the way.

Verified from a clean room: a fresh `git clone` of this repository at `a607f78`,
built with `--no-cache`, run with no bind mounts and no environment beyond
`TASK_ID`, fails identically. `/app/shared` is present in the image with every
module in it, so this is a `sys.path` problem, not a missing-file problem.

**Not specific to Docker.** `just validator-template` runs
`cd apps/validators && validator-template/.venv/bin/python validator-template/main.py`
(`justfile:113-115`), which puts `validator-template/` on `sys.path` for exactly
the same reason. Both documented ways to start a validator are affected.

**The template's own README documents the failing command.**
`apps/validators/validator-template/README.md:28-34` instructs the operator to
`cd apps/validators` and run `python validator-template/main.py`, then states:
"The process will still refuse to start until the template has been implemented."
The author expected the fail-closed `RuntimeError`. What actually happens is
`ModuleNotFoundError` at import time, several steps earlier. Documented behaviour
and real behaviour disagree.

The requirement is already known elsewhere in the repo: CI runs the validator
tests as `PYTHONPATH=apps/validators python -m pytest -q apps/validators/tests`
(`.github/workflows/ci.yml:94`). `PYTHONPATH` appears nowhere else in the
repository — not in `apps/validators/Dockerfile`, not in `compose.yaml`, and
there are no deployment manifests that could supply it at run time.

**Ruled out as environment-specific.** The image contains no `shared`
distribution and no `.pth` file in `site-packages`, so nothing was expected to
put `/app` on the path. The pattern reproduces with no repository files involved
at all, on both architectures:

```bash
docker run --rm --platform linux/amd64 python:3.13-slim sh -c '
  mkdir -p /app/shared /app/sub && : > /app/shared/__init__.py
  printf "from shared import x\n" > /app/sub/main.py
  cd /app && python sub/main.py'
# ModuleNotFoundError: No module named 'shared'      (linux/amd64 and linux/arm64)
```

With `PYTHONPATH=/app` the same command resolves the import. This is documented
CPython behaviour — `sys.path[0]` is the script's directory, never the working
directory — so it is independent of host OS, architecture and Docker version.

**Why CI does not catch it.** The `containers` job builds the image and then runs
`docker run --rm --entrypoint id "$image" -u` for the non-root assertion
(`.github/workflows/ci.yml:136-141`). Overriding the entrypoint means the real
`CMD` is never executed, so the image is verified to build and to run as uid
10001 — but never to start.

**Fix**

```dockerfile
ENV PYTHONPATH=/app
```

and in the `justfile`, run the module with `/app`-equivalent on the path — e.g.
`PYTHONPATH=. validator-template/.venv/bin/python validator-template/main.py`.

Worth pairing with a CI smoke step that runs the actual `CMD` and asserts the
process fails with the fail-closed `RuntimeError` rather than an import error.

---

## 2. No submission UI for `endpoint` tasks — Medium

`apps/frontend/app/(main)/submit/[slug]/_components/submit-client.tsx:114-121`

The component renders `CodeUploadForm` unconditionally; it never branches on
`task.submission_mode`. A participant opening an `endpoint` task is shown a ZIP
upload form, and the backend then rejects the upload. Endpoint submissions are in
practice only reachable through the API or `mcp-submit`.

Because the failure surfaces as a server rejection of a form the platform itself
presented, this is likely to generate the most participant support load of
anything in this list.

**Fix.** Branch on `submission_mode` and render an endpoint form (URL plus optional
API key) for `endpoint` tasks, or explicitly state that the task is
agent/API-only.

---

## 3. Quota request targets a route that does not exist — Medium

`apps/frontend/app/(main)/submit/[slug]/_components/submit-client.tsx:47`

```ts
const res = await fetch(`${API_BASE}/tasks/${taskId}/quota`, { credentials: "include" })
if (res.ok) setQuota(await res.json())
} catch {}
```

The backend route is `/tasks/{task_id}/submissions/quota`
(`apps/backend/app/routers/code_submissions.py:436`). `/tasks/{task_id}` will not
match a path with an extra segment, so the request 404s, the empty `catch` swallows
it, and `quota` stays `null`. The quota panel never populates, with no error
anywhere.

**Reproduce**

```
GET /tasks/{id}/quota              -> 404 {"detail":"Not Found"}
GET /tasks/{id}/submissions/quota  -> 200 {"remaining":48, "max_in_flight":5, …}
```

**Fix.** Correct the path. Consider surfacing the failure instead of discarding it —
a silent `catch {}` is what let this survive.

---

## 4. `max_upload_mb` missing from the task list response — Low

`apps/backend/app/routers/competitions.py:48-56`

`GET /competitions/{slug}/tasks` selects and returns `id`, `slug`, `name`,
`description`, `submission_mode`, `is_active`, `opens_at`, `closes_at` and
`max_response_time_ms` — but not `max_upload_mb`. The client reads
`task.max_upload_mb` (`submit-client.tsx:20`) and falls back to the hardcoded
420 MB ceiling in `code-upload-form.tsx:22`.

The server enforces the correct per-task limit, so this is a UX defect rather than
a security one: a participant is rejected *after* uploading an oversized archive
instead of before starting.

**Fix.** Include `max_upload_mb` (from `scoring_config`) in the response, as
`GET /tasks/{task_id}` already does via `PUBLIC_SCORING_KEYS`.

---

## 5. Lost lease cancels the rest of the batch — Low

`apps/validators/validator-template/main.py:44-49`

```python
except Exception:
    logger.exception("evaluation_failed", submission_id=str(submission.id))
    await fail_submission(..., worker_id=settings.worker_id)
```

`fail_submission` raises `LeaseLostError` when the fencing predicate matches no
row (`apps/validators/shared/leaderboard.py:115-116`). Raised from inside the
`except` block, it propagates out of `evaluate()` into the
`asyncio.gather(*(evaluate(s) for s in submissions))` in `worker_loop`
(`main.py:59`), which cancels the sibling evaluations in the same batch.

A single expired lease can therefore disrupt every other submission the worker
had claimed. The watchdog re-queues them, so nothing is lost permanently, but
throughput and `attempt_count` suffer under exactly the conditions where the
worker is already struggling.

**Fix.** Catch `LeaseLostError` around both `update_leaderboard` and
`fail_submission` in the template, and/or pass `return_exceptions=True` to
`asyncio.gather`. Since the template is what every operator copies, fixing it here
propagates the correction to every task.

---

## 6. `batch_jobs` and `private_evaluations` have no worker — Low

`apps/backend/app/routers/code_submissions.py:692-713`

The admin endpoint inserts a `batch_jobs` row with `job_type='private_eval'` and
two further endpoints read job status and results. Nothing in the repository ever
claims those jobs or writes the results:

- `batch_jobs` — one `INSERT` and one `SELECT`, both in `code_submissions.py`.
- `private_evaluations` — read in `helpers.py`, `leaderboard.py`, `certificate.py`
  and `code_submissions.py`; **never** inserted.
- `code_scan_results` — zero references in Python. Table exists in the schema only.
- `evaluations.sandbox_exit_code` and `evaluations.execution_logs` — never written.

Private evaluations feed the final reveal, the overall ranking and certificates,
so an operator can enable the flow and see it silently never complete.

**Fix.** Either ship a reference worker, or state plainly in the operator guide
that the private-evaluation worker is operator-supplied — as the guide already
does for the sandbox. The schema-only tables would benefit from the same note.

---

## Minor observations

**`schema_integrity.sql` is destructive and not idempotent.**
`apps/backend/tests/schema_integrity.sql:11-18` inserts a competition with
`is_active = true` inside a `DO` block that commits. Verified: a second run against
the same database fails with `duplicate key value violates unique constraint
"competitions_slug_key"`, and two competition rows remain afterwards. Because the
row is active, running it against any database that already has an active
competition also violates the `competitions_one_active` partial unique index. It
needs a throwaway database per run; nothing in the file says so.

**`LOCAL_STORAGE_DIR` is undocumented.** `code_submissions.py:53` reads it at
module level and it is the only way to test code submissions without GCS, but it
appears in neither `.env.example` nor `compose.yaml`. Without it, uploads fail with
500, and the submission is marked `error_type='infrastructure'`, consuming infra
freebies.

**`update_leaderboard_score` is O(n) per evaluation.**
`apps/backend/migrations/001_schema.sql:667-683` rescans every evaluation for the
`(team, task)` pair on each insert. Correct and robust, but worth watching for
teams with many submissions.

**Duplicate Dockerfile.** `apps/validators/Dockerfile` and
`apps/validators/validator-template/Dockerfile` are byte-identical (same MD5).
One should be removed or made a documented copy, so the `PYTHONPATH` fix does not
have to be applied twice.

---

## Out of scope by design

These are documented operator responsibilities, listed only so the boundary is
explicit — they are not defects:

- **No sandbox for participant code.** The template never executes uploads. The
  backend's size and magic-byte checks are input validation, not isolation. In
  practice `code` mode is not production-ready without substantial operator work;
  `endpoint` mode is much closer, since `SafeHTTPClient` already does the hard part.
- No network perimeter, WAF, DDoS protection, secret manager or privacy program.
- No competition/task provisioning API — deliberately a private operator process.

## What holds up well

Worth recording alongside the defects:

- Integrity is enforced by 18 database triggers, not only by application code —
  team membership, submission scope, mode matching, roster locking and leaderboard
  updates. A bug in the API layer would struggle to corrupt a competition.
- `shared/http/safe_client.py` is a thorough SSRF defence: non-global address
  blocklists, validation of *every* DNS answer, connection pinned to a validated
  IP with SNI preserved, no redirects, port allowlist and bounded response size.
- Lease fencing works as specified — an expired worker cannot overwrite a newer
  result, verified against a live queue.
- Normalization uses operator-configured fixed bounds and fails closed to weight 0
  when they are missing, so participant-observed extrema can never be manipulated.
- Participant-visible errors are sanitized in two layers; a scorer exception
  surfaced as `error_type: execution` with `error_message: null` and no stack trace.
