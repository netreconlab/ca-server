# Update or remove outdated dependencies

**Status:** Approved (2026-12-31) · **Issue:** #293 (epic) · **Discussion:** #295 · **Size:** M (5 stories) · **Milestone:** Dependency tidy

Stories: #297 (S1), #298 (S3), #299 (S2), #300 (S4), #301 (S5).

## Problem

PR #291 (Dependabot, `python:3.14-slim` to `3.15-slim`) fails in the `docker` job. The build stage installs Poetry into `/app/venv` and then runs `poetry install` into the same venv. pip installs Poetry's own dependencies at their latest versions, including `cffi 2.1.1` and `cryptography 51.0.1`. `poetry install` then syncs the venv to the lock, which moves `cryptography` back to 50.0.0 and `cffi` back to 2.0.0. `cffi 2.0.0` publishes wheels only up to cp314, so pip builds it from source, and the build stops at `src/c/_cffi_backend.c:15:10: fatal error: ffi.h: No such file or directory`.

Poetry stops at the first failure, so `cffi` is the only error in the log. `pydantic-core 2.41.3` would fail next: it is a Rust extension with per-version wheels only up to cp314 (no abi3), and the image has no Rust toolchain. That failure is inferred from PyPI's file list, not observed.

The cause is the lock, not the code. Seven declared dependencies are unused, and they pull in old transitive packages.

## Goals and non-goals

Goals:

- Remove every dependency the code does not use, except `python-dotenv`, which the maintainer chose to keep.
- Get every package the code uses onto a release that installs on Python 3.15.
- Bring the used dependencies to their latest stable releases, with tests in place before the larger moves.
- Name a replacement for anything unmaintained that is still needed. None is needed.

Non-goals:

- The Python base image bump. #291 does that and is rebased after S1.
- The release process (#294), including any backport to the `0.3.14` branch.
- The Dockerfile's Poetry layout and the other items under "Follow-ups noticed".
- Any change to routes, schemas, the stored schema, or the wire format.

## Current behavior

Direct dependencies (`pyproject.toml`, `[tool.poetry.dependencies]`). Latest versions were read from PyPI on 2026-12-31. An OSV batch query of all 31 locked packages returned no advisories.

| Package | Declared | Locked | Latest stable | Used by the code? | Decision |
|---|---|---|---|---|---|
| fastapi | `^0.135.1` | 0.135.1 | 0.170.9 (newest at least a week old: 0.168.4) | Yes: `server/main.py` | Update (S4) |
| uvicorn | `>=0.40,<0.59` | 0.58.0 | 0.58.0 | Yes: Dockerfile `CMD`, README | Keep |
| peewee | `>=3.19,<5.0` | 4.5.5 | 4.5.5 | Yes: `models.py`, `database.py`, `schemas.py` | Keep |
| cryptography | `>=46.0.5,<51.0.0` | 50.0.0 | 51.0.1 | Yes: `cert.py`, `crud.py` | Update (S5) |
| python-dotenv | `^1.2.1` | 1.2.5 | 1.2.5 | Not imported; available for `uvicorn --env-file` | Keep (maintainer decision) |
| jinja2 | `^3.1.6` | 3.1.6 | 3.1.6 | No | Remove (S1) |
| python-multipart | `>=0.0.22,<0.0.32` | 0.0.31 | 0.0.37 | No; no `Form` or `File` parameters | Remove (S1) |
| aiofiles | `^25.1.0` | 25.1.0 | 25.1.0 | No | Remove (S1) |
| requests | `^2.32.5` | 2.33.0 | 2.34.2 | No | Remove (S1) |
| fastapi-utils | `^0.8.0` | 0.8.0 | 0.8.0, unmaintained since 2024-11 | No | Remove (S1); nothing replaces it |
| bcrypt | `^5.0.0` | 5.0.0 | 5.1.0 | No | Remove (S1) |
| greenlet | `^3.3.1` | 3.5.6 | 3.5.6 | No; only `server/models/old_models.py` refers to SQLAlchemy, which is not installed | Remove (S1) |
| pydantic | not declared | 2.12.1 (through fastapi) | 2.14.4 | Yes: `server/schemas.py` | Declare `^2.14.4` (S1) |

Transitive packages that block Python 3.15:

| Package | Locked | Comes from | Python 3.15 | After S1 |
|---|---|---|---|---|
| cffi | 2.0.0 | cryptography | No cp315 wheel; source build fails (observed) | 2.1.1, which has a cp315 wheel |
| pydantic-core | 2.41.3 | pydantic | No cp315 wheel (inferred failure) | 2.50.5, pinned by pydantic 2.14.4 |
| markupsafe | 3.0.3 | jinja2 | No cp315 wheel | Removed |

Every package left after S1 has a wheel for CPython 3.15: pure Python, abi3 (cryptography 50.0.0 ships cp311-abi3), or cp315.

## Proposed design

### S1 (#297): remove unused packages, declare pydantic, move the two blockers

`[tool.poetry.dependencies]` becomes:

```toml
python = "^3.11"
fastapi = "^0.135.1"
uvicorn = ">=0.40,<0.59"
python-dotenv = "^1.2.1"
peewee = ">=3.19,<5.0"
cryptography = ">=46.0.5,<51.0.0"
pydantic = "^2.14.4"
```

The lock must match what these commands produce with Poetry 2.x and Python 3.14 (see Q2 for how it was produced):

```shell
poetry lock
poetry update --lock cffi
```

Expected lock diff:

- Removed (12): aiofiles, bcrypt, certifi, charset-normalizer, fastapi-utils, greenlet, jinja2, markupsafe, psutil, python-multipart, requests, urllib3.
- Moved: pydantic 2.12.1 to 2.14.4, pydantic-core 2.41.3 to 2.50.5, cffi 2.0.0 to 2.1.1; typing-extensions to at least 4.16.0 and typing-inspection to at least 0.4.4, as pydantic 2.14.4 requires.
- Nothing else moves.

### S3 (#298): tests and checks of the results

- pytest and httpx in a `[tool.poetry.group.dev.dependencies]` group, replacing the `[tool.group.dev.dependencies]` header, which Poetry does not read.
- Fixtures: a CA key and root certificate generated in the test, a temporary SQLite file, and a temporary `CA_SERVER_CA_DIRECTORY`, set in the environment before `server.main` is imported, because `crud.py` builds the `CA` at import.
- Characterization tests for every route (`/`, `/health`, the root certificate, app-user and certificate CRUD): success, 400, and 404, with response bodies pinned, including the URL-encoded PEM form.
- Correctness tests: the issued certificate verifies against the CA public key; its subject equals the CSR's and its issuer the CA's; validity is 365 days; `sanitize_cert` and the CSR decoding in `generate_cert` reverse each other.
- The CI job YAML goes in the PR description; a maintainer adds it. It includes an import check on the built image: a single-platform build with `load: true` (the multi-platform build in `build.yml` is not loaded into the runner's Docker), then `docker run --rm <image> /app/venv/bin/python -c "import server.schemas"`. `server/schemas.py` imports only `peewee` and `pydantic`, so it loads without the CA key. This covers the `pydantic.v1` redirect on every PR, including #291's 3.15 image; serialization still needs the tests.

### S2 (#299): remove the pydantic v1 shim from `server/schemas.py`

`pydantic.utils.GetterDict` is redirected to `pydantic.v1.utils` with a deprecation warning, and `getter_dict` is a removed V2 config key, so `PeeweeGetterDict` is already ignored. Delete it and replace both `class Config` blocks with `model_config = ConfigDict(from_attributes=True)`. Response shapes stay the same; S3's tests confirm it.

### S4 (#300): FastAPI and the patch and minor group

Raise FastAPI to the newest release at least a week old on the day S4 starts, then `poetry update --lock` for the rest. FastAPI requires `opentelemetry-api` since 0.142.0; S4 checks that nothing is exported by default. Breaking changes that touch this code: router internals (0.137.0), JSON `null` versus omitted values (0.151.0; request fields are required `str`), Python 3.10 dropped (0.162.6), OpenTelemetry exporter setup opt-in (0.143.0).

### S5 (#301): cryptography 50 to 51

Raise the bound to `<52.0.0` and lock 51.0.1. X.509 names now reject non-ASCII `IA5String` values, so a CSR with a non-ASCII `emailAddress` in its subject raises `ValueError` in `x509.load_pem_x509_csr`, which is unhandled and returns HTTP 500. Returning 400 goes in a separate `fix:` issue.

## Offline and failure behavior

Not affected. Nothing here syncs, queues, or retries. A failed image build leaves the published image in place.

## Alternatives considered

- **Regenerate the whole lock in S1.** Rejected: with no tests, one PR would move FastAPI's dependencies along with the two blockers.
- **Tests first (S3 before S1).** Rejected for this epic by the maintainer (Q1): S1 changes no code, and a recorded smoke check covers it.
- **Install Poetry outside the app venv.** Removes the downgrade but leaves `cffi 2.0.0` and `pydantic-core 2.41.3` in the lock. Follow-up.

## Impact

- **API and compatibility:** none intended. Routes, models, the SQLite schema, and the PEM form are unchanged, except the S5 case above.
- **Security and privacy:** 12 fewer packages in the lock. Eight leave the image; `requests`, `certifi`, `charset-normalizer`, and `urllib3` stay because Poetry, which is installed into `/app/venv` and shipped, depends on them (see "Follow-ups noticed"). CA key handling is unchanged.
- **Dependencies:** 7 direct removed, pydantic declared (S1); 2 bounds raised (S4, S5); pytest and httpx added as dev dependencies (S3).

## Test plan

- **S1:** CI `docker` build on `python:3.14-slim` for amd64 and arm64; a smoke check run by a person and recorded in the PR (start the server, `GET /health`, `GET /openapi.json`, register a user, `POST` one CSR, `GET` the root certificate). #291's rebased build only shows that the lock installs on Python 3.15; the same smoke check, run on #291's image and recorded there before it merges, is the Python 3.15 check.
- **S2, S4, S5:** S3's tests pass with no test edited.
- **S3:** the new tests pass on `main`. A failing new test is a wrong test.

## Rollout and migration

- `release.yml` publishes an image tagged `main` on every push to `main`. `latest` is built from `0.3.14`, so these changes do not reach `latest` until #294 settles releases.
- No stored data or schema changes. Each story is undone by reverting its PR.
- Dependabot pip PRs are held while a lock story is open; Docker and Actions PRs merge as usual.

## Decisions (2026-12-31)

| Q | Decision |
|---|---|
| 1 | S1 goes before the tests, with a recorded smoke check. |
| 2 | A person regenerates the lock locally and pushes it to the S1 branch. Revised for S1 at the maintainer's request: Relay edited the lock, removing the 12 entries and rebuilding the 5 moved ones from PyPI's file lists, with `content-hash` recomputed by Poetry's method (checked against the previous hash). Running `poetry lock` on the branch should leave the file unchanged apart from the header line. |
| 3 | Keep `python-dotenv`. |
| 4 | The 3.15 base image stays in #291, rebased after S1. |
| 5 | No backport to `0.3.14` in this epic. |
| 6 | A maintainer adds the CI test job from the YAML in S3's PR. |
| 7 | cryptography 51's stricter name parsing is accepted; 400 instead of 500 is a separate `fix:` issue. |
| 8 | Dependabot pip PRs are held while a lock story is open. |
| 9 | The epic has no target date. |

## Follow-ups noticed

- The `Dockerfile` installs Poetry into the app venv and ships it in the runtime image.
- `python3-dev` from apt installs Debian's headers, unused; `gcc` is needed only for source builds.
- `cert.py` uses `datetime.utcnow()`, deprecated since Python 3.12.
- `server/models/old_models.py` imports packages that are not installed.
- `server/templates/` is not served by any route.
- `CA_SERVER_ROUNDS` is read but never used.
