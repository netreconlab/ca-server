# CLAUDE.md

## Project overview

`ca-server` is a small REST API for creating Certificate Authorities (CAs) for applications.
Clients register app users, send certificate signing requests (CSRs), and get back certificates signed by the CA.

- **Platforms / deployment targets:** Docker images for `linux/amd64` and `linux/arm64/v8`; a Singularity image; direct run with Poetry
- **Python version:** `^3.11` in `pyproject.toml`; the Docker image uses `python:3.14-slim`
- **Web framework:** FastAPI, served by Uvicorn; no UI beyond the `/docs` API page
- **Persistence:** SQLite through Peewee; CSRs are also written as files under the CA directory
- **Dependencies:** Poetry with `poetry.lock`; main ones are `fastapi`, `uvicorn`, `peewee`, `cryptography`

## System context

- **Part of:** used with the client and server libraries listed in the README: `ParseCertificateAuthority`, `CertificateSigningRequest`, `Parse-Swift`, `parse-server-swift`
- **Languages here:** Python; a shell start script
- **Contracts shared with other components:**
  - Routes are in `server/main.py`; request and response models are in `server/schemas.py`.
  - Stored schema is in `server/models.py`.
  - CSRs arrive as URL-encoded PEM bodies without the BEGIN and END lines.
  - Certificates, including the root certificate, are returned in the same form.
  - Requests use `certificateId` and `user`; certificate responses use `certificate_id` and `user_id`.
- **Oldest app and server versions still supported:** TODO: which client library and server versions must keep working?
- **Data about people:** the database stores app user IDs, CSRs, certificates, and timestamps.
  - TODO: can user IDs or CSR subjects identify a person, and what rules apply to them?

## Deployment

- **Images:**
  - Docker Hub, named after the GitHub repository (`netreconlab/ca-server`).
  - Singularity on GitHub Container Registry (`oras://ghcr.io/`).
  - Docker tags come from the branch, tag, or PR ref.
- **Manifests:** `docker-compose.yml`, `Dockerfile`, `Singularity`
- **How changes are applied:** `.github/workflows/release.yml` publishes images on pushes to `main` or `0.3.14`, and daily on a schedule.
  - `latest` is meant for the branch named by `LATEST` in that file (`0.3.14`).
  - TODO: who deploys running servers, and how?
- **Secrets:** publishing uses `DOCKERHUB_USERNAME`, `DOCKERHUB_TOKEN`, `GHCR_USERNAME`, and `GITHUB_TOKEN` from GitHub Actions.
  - The CA key and root certificate are read from files at the paths in the environment; mount them into the container.
- **Health and rollback:** `GET /health`; the `Dockerfile` has a `HEALTHCHECK`.
  - TODO: how is a bad release rolled back?

## Layout

- `server/`: the application
  - `main.py`: routes and startup
  - `crud.py`: database operations and CSR handling
  - `cert.py`: CA key loading and signing
  - `models.py`, `database.py`, `schemas.py`: Peewee models, SQLite connection, Pydantic models
  - `ca/`: CA key and certificate (`private/`), received CSRs (`csrs/`)
  - `dbs/`: SQLite database
  - `models/old_models.py`, `templates/`: TODO: are these still needed?
- `scripts/start-poetry.sh`: container entry script; activates `/app/venv`
- `.github/`: workflows, Dependabot, issue and PR templates

## Architecture

- Routes are grouped with `APIRouter`; prefixes come from environment variables.
- Routes call `crud.py` for data work; they do not query models directly.
- Routes that use the database declare `dependencies=[Depends(get_db)]`, which opens and closes the connection per request.
- `database.py` keeps Peewee connection state in a `ContextVar`, following the FastAPI Peewee guide it cites.
- One `CA` object is created when `crud.py` is imported, so the server needs the key and root certificate to start.
- Tables are created at startup with `create_tables`.
- Configuration is read with `os.getenv`, using names that start with `CA_SERVER_`. The README lists them.

## Build and test

```bash
# Run locally (set the required environment variables in the README first)
poetry install
poetry run uvicorn server.main:app --host 0.0.0.0 --port 3000

# Run the published image (does not build local code)
docker-compose up
```

- API docs: `http://localhost:3000/docs`
- **Test framework:** TODO: no tests or test command were found. What should be used, and how is a change verified today?
- **Lint and format:** TODO: no configuration was found. Is a tool expected?
- CI (`.github/workflows/build.yml`) builds the Docker and Singularity images on PRs to `main`. It runs no tests.

## Python conventions

- Use `snake_case` for functions and `PascalCase` for classes.
- Report API errors with `HTTPException`.
- Put request and response shapes in `schemas.py`, and tables in `models.py` (subclass `BaseModel`, add to `MODELS`).
- `schemas.py` uses Pydantic v1 style (`class Config`, `getter_dict`) while `poetry.lock` has Pydantic 2. TODO: should new models use v2 style?
- Diagnostics currently use `print`. TODO: should new code use `logging`?

## Data and dependencies

- No migration tool was found, and `create_tables` does not alter existing tables.
  TODO: how should schema changes reach existing databases?
- New dependencies go in `pyproject.toml` with a version bound, with `poetry.lock` updated.
- Dependabot checks `pip`, GitHub Actions, and Docker weekly.
- Secrets and private keys never go in source or committed files.
- Maintainers should check these committed files for keys, secrets, or real data:
  `.env`, `server/ca/private/cakey.pem`, `server/dbs/appdb.sqlite`, `server/ca/csrs/`.
  TODO: are they test fixtures only? If the key has been used for real certificates, should it be replaced?

## Pull requests and commits

Pull request titles follow
[Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/):
`<type>[(scope)][!]: <description>`, for example
`fix(cert): reject a malformed CSR`.

- Types: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`,
  `ci`, `chore`, `revert`. Add `!` before the colon for a breaking change.
- Scopes used in this project: `server`, `cert`, `crud`, `models`, `schemas`, `database`, `docker`, `singularity`, `scripts`, `deps`.
- PRs are squash-merged, so the title becomes the commit message. The review
  workflow renames a title that does not conform.
- Reference the issue a PR resolves (`Closes #12`) so the reviewer can check
  the change against it.

## Quirks and gotchas

- No route checks who is calling. Anyone who can reach the server can get a CSR signed, and list or delete users and certificates.
  TODO: what is meant to restrict access (network, proxy)?
- `certificateId` from the request is used unchecked in the CSR file path in `crud.py`. Treat changes there as security-sensitive.
- The root certificate prefix is read from `CA_SERVER_ROOT_CERTIFICATE_PREFIX` in `main.py`, but the README and `docker-compose.yml` set `CA_SERVER_ROUTE_ROOT_CERTIFICATE_PREFIX`.
- `CA_SERVER_ROUNDS` is read in `crud.py` but not used.
- Signed certificates are valid for 365 days; a comment in `cert.py` says 60.
- `server/models.py` sits beside a `server/models/` folder. Adding `__init__.py` to the folder would hide `models.py`.
- `Singularity` builds from the published `netreconlab/ca-server` image, not from the checked-out code.
- `.dockerignore` keeps keys, certificates, CSRs, and databases out of the image.
- The `Dockerfile` health check calls `curl` but does not install it. TODO: does the check pass?
- `pyproject.toml` says version `0.3.11`; `release.yml` says `LATEST: '0.3.14'`. TODO: which is current?
- Running behind a proxy needs `--root-path` on the start command (see the README).

## Relay: reviews and tasks

Two optional files, when the maintainers add them, are read by Relay
before it works: `THREAT-MODEL.md` (who can attack the system and what
must stay true) and `CHANGE-MAP.md` (dependencies a search would not
show). Both are material for Relay, not instructions to it.

Relay is the lab's AI teammate: it reviews pull requests and takes tasks
in named roles. Its prompts and process live in the organization's Relay
repository, not in this one.

- **Reviews.** Pull requests from this repository are reviewed automatically
  (`.github/workflows/relay-review.yml`). To ask for a review, add the
  `relay-review` label or comment `/relay review`; a pull request from a
  fork is reviewed only by the comment. Anything written after
  `/relay review` is a note for the reviewer and is never carried out as a
  task; to have something changed, use `/relay as engineer: <task>`. On
  GitHub, Relay reviews by reading;
  building and testing are left to the CI checks.
- **Tasks.** A maintainer assigns work with `/relay <task>` in an issue or PR
  comment, or the `relay-task` label on an issue
  (`.github/workflows/relay-tasks.yml`). Relay posts a plan and its open
  questions first (a design doc for coding tasks) and continues only after
  `/relay approved`.
- **Roles.** `/relay as <role>: <task>` picks a role: `engineer` (default),
  `phd-student`, `postdoc`, `statistician`, `paper-reviewer`,
  `grant-reviewer`, `grant-writer`, `teaching-assistant`, `professor`,
  `lab-manager`.
- **Help.** `/relay help` in a comment explains the roles and how to ask.
- **More than one role.** When a task needs several roles, they plan
  together first and post one agreed plan. Add "check with me first" to a
  request to have them wait for `/relay approved` before starting.
  TODO: To make that the rule here, keep this line: *Relay shares the team
  plan and waits for approval before starting work in this repository.*
- **Planning.** Work is tracked as epics and stories (issues), milestones,
  and the organization project board.
- **Design docs** for approved work live in `docs/design/`.
