# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

PowerDNS-Admin is a Flask web UI and REST API that fronts a PowerDNS Authoritative Server via PDNS's own HTTP API. The Flask app does **not** manage DNS data directly — it stores its own users, accounts, ACLs, settings and history in a SQL database, and proxies DNS-record CRUD through to PDNS using `pdns_api_url` + `pdns_api_key` (configured in the runtime `Setting` table, not in static config).

## Common commands

Local dev (Python 3.10+, requires the system libs in `docker-test/Dockerfile` — libxmlsec1, libldap2, libmariadb, libpq):

```bash
pip install -r requirements.txt
yarn install --pure-lockfile
export FLASK_APP=powerdnsadmin/__init__.py
export FLASK_CONF=../configs/development.py   # path is relative to the powerdnsadmin/ package
flask assets build                            # bundles JS/CSS into powerdnsadmin/static/generated/
flask db upgrade                              # apply Alembic migrations
./run.py                                      # dev server on $BIND_ADDRESS:$PORT (default 127.0.0.1:9191)
```

Docker (production-style, what `docker-compose.yml` runs):

```bash
docker compose up           # builds nothing — pulls powerdnsadmin/pda-legacy:latest
docker build -f docker/Dockerfile -t pda-legacy .   # to build locally
```

Tests — there are two kinds and they run very differently:

```bash
# Unit tests (no PDNS needed) — driven by configs/test.py + tests/conftest.py
pytest tests/unit -W ignore::DeprecationWarning -vv

# Integration tests — require a live PDNS server; the supported way is the test compose stack
docker compose -f docker-compose-test.yml build
docker compose -f docker-compose-test.yml up      # runs pytest inside the container, exits when done
docker compose -f docker-compose-test.yml down && docker compose -f docker-compose-test.yml rm

# Single test
pytest tests/unit/zone/test_user.py::test_name -vv
```

DB migration after a model change:

```bash
flask db migrate -m "describe change"   # generates a script under migrations/versions/
flask db upgrade
```

## Architecture

### App factory and config layering (`powerdnsadmin/__init__.py`)
`create_app()` is the only entry point. Config is loaded in this order, each step overriding the previous:

1. `powerdnsadmin/docker_config.py` if it exists (the Docker build concatenates `default_config.py` + `configs/docker_config.py` into this file), otherwise `powerdnsadmin/default_config.py`.
2. The file pointed to by the `FLASK_CONF` env var (e.g. `configs/development.py`, `configs/test.py`).
3. The `config` argument passed to `create_app(config=...)` (used by tests).
4. `AppSettings.load_environment(app)` — reads any key from `AppSettings.defaults` (in `powerdnsadmin/lib/settings.py`) from an uppercased env var, plus the Docker-secret convention `<NAME>_FILE=/path/to/secret`.

When changing default behavior, prefer adding a key to `AppSettings.defaults` rather than hardcoding — it gets env-var support for free and shows up in the README's pointer to that dict.

### Two settings systems — don't confuse them
- **App config** (`app.config`, the Flask config): static, loaded at boot from the layers above. Things like `SECRET_KEY`, `SQLALCHEMY_DATABASE_URI`, SAML cert paths.
- **`Setting` model** (`powerdnsadmin/models/setting.py`, table `setting`): runtime-mutable, edited from the admin UI. This is where `pdns_api_url`, `pdns_api_key`, feature toggles, OAuth client secrets etc. live. Code reads them with `Setting().get('key_name')`. Tests stub this via `load_data` in `tests/conftest.py`.

### Layout
- `powerdnsadmin/routes/` — Flask blueprints registered in `routes/__init__.py`: `index`, `user`, `dashboard`, `domain`, `admin`, `api` (+ `apilist_bp`). `base.py` holds shared error handlers and the `login_manager`/`csrf`/`captcha` extensions.
- `powerdnsadmin/models/` — SQLAlchemy models. `base.py` exports the shared `db`. Domain logic (calling out to PDNS) lives on the model classes themselves (see `domain.py`, `record.py`, `server.py`) — these methods do HTTP calls to the PDNS API and translate responses.
- `powerdnsadmin/services/` — external auth/email integrations: `saml.py`, `oidc.py`, `google.py`, `github.py`, `azure.py`, `email.py`, `token.py`. Wired up via `authlib_oauth_client` in `services/base.py`.
- `powerdnsadmin/lib/` — non-Flask helpers: `settings.py` (the `AppSettings` defaults dict), `helper.py`, `utils.py`, `validators.py`, `schema.py`, `certutil.py`, `errors.py`.
- `powerdnsadmin/decorators.py` — auth/role decorators used across blueprints (`@login_required_with_basic_auth`, role gates, API-key auth, etc.). Read this before adding a new protected route.
- `powerdnsadmin/templates/` — Jinja templates. Custom Jinja filters are registered in `__init__.py` (`display_record_name`, `pretty_domain_name`, `format_zone_type`, …).
- `powerdnsadmin/assets.py` — Flask-Assets bundles. **Important**: the production Docker image rewrites this file at build time to point at pre-built `generated/*.js|css` (see `docker/Dockerfile`). Don't expect the bundle definitions to be live in a deployed container.
- `powerdnsadmin/swagger-spec.yaml` — the OpenAPI spec served by the API blueprint; keep it in sync when changing `routes/api.py`.

### Database & migrations
SQLAlchemy + Flask-Migrate (Alembic). SQLite, MySQL, and PostgreSQL are all supported via `SQLALCHEMY_DATABASE_URI`. Migration scripts under `migrations/versions/` are the source of truth — never edit existing ones; always generate a new revision.

The Docker entrypoint (`docker/entrypoint.sh`) runs `flask db upgrade` automatically before starting gunicorn.

### Frontend pipeline
jQuery + AdminLTE 3 + Bootstrap 4 + Knockout, bundled via Flask-Assets (`yarn install` populates `powerdnsadmin/static/node_modules/`, then `flask assets build` writes minified bundles to `powerdnsadmin/static/generated/`). There is no SPA build step or React/Vue toolchain.

### Tests
- `tests/conftest.py` builds the app via `create_app('../configs/test.py')` (path is relative to the `powerdnsadmin/` package). Integration fixtures (`initial_data`, `initial_apikey_data`) read `PDNS_PROTO`/`PDNS_HOST`/`PDNS_PORT`/`PDNS_API_KEY` from the env (set by `docker-test/env`) and run `flask db upgrade` against a temporary SQLite DB at `TEST_DB_LOCATION`.
- Unit tests live under `tests/unit/`, integration tests under `tests/integration/api/{apikey,management,zone}/`.
- The integration container starts with `wait-for-pdns.sh` to block until the companion `pdns-server` container is ready, then runs `pytest -W ignore::DeprecationWarning -vv`.

## Conventions worth knowing

- Two parallel auth modes for the JSON API: session cookies (web UI) and `X-API-KEY` (programmatic). Both are dispatched in `routes/api.py` via decorators in `decorators.py`. New API endpoints must explicitly opt into the right one.
- DNS names are stored and compared **with the trailing dot** (`example.org.`) to match PDNS's API conventions. The `display_record_name` / `pretty_domain_name` Jinja filters strip it for display.
- Model methods that mutate DNS state typically return a `{'status': 'ok'|'error', 'msg': ...}` dict rather than raising — callers in routes branch on that shape. Preserve it when adding new model methods.
- The Docker image runs as user `pda` and binds port 80 via Linux capabilities (`setcap cap_net_bind_service`); avoid changes that require root at runtime.
