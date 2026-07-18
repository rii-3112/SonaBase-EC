# AGENTS.md

## Cursor Cloud specific instructions

This is a Rails 8.1 app (`SonaBase EC`) with a Vite + React frontend and PostgreSQL. Ruby is `3.4.4` (see `.ruby-version`), managed via `rbenv`. The JS package manager is `bun` (see `config/vite.json`), not npm — ignore the stale `package-lock.json`.

### Environment (already provisioned by the update script / snapshot)
- Ruby 3.4.4 is installed via `rbenv`; `~/.rbenv/shims` and `~/.bun/bin` are on `PATH` via `~/.bashrc`. In non-login shells, prepend them yourself: `export PATH="$HOME/.rbenv/shims:$HOME/.bun/bin:$PATH"`.
- The update script only refreshes dependencies (`bundle install`, `bun install`). It does NOT start services.

### Starting services (not done by the update script)
- PostgreSQL is not auto-started. Start it before running the app or tests: `sudo pg_ctlcluster 16 main start`.
- Postgres auth is peer/socket-based; an `ubuntu` superuser role exists, so `config/database.yml` (no host/user in development) works over the local socket.
- If the databases are missing, run `bin/rails db:prepare`.

### Running the app (development)
- `bin/dev` only starts the Rails server — it does NOT start Vite. Run both processes for a full dev environment (see `Procfile.dev`):
  - Vite: `bin/vite dev` (dev server on port 3036)
  - Rails: `bin/rails s` (port 3000)
- Because `config/vite.json` sets `autoBuild: true` in development, `bin/rails s` alone still works (Vite assets are built on demand), but you lose HMR.
- The root page (`/`) renders the React component in `app/frontend/components/App.tsx` into `#root`.

### Lint / test / security (see `config/ci.rb` and `.github/workflows/ci.yml`)
- Lint: `bin/rubocop`
- Tests: `bin/rails test` (there are currently no tests, so this is a no-op harness run)
- Full CI locally: `bin/ci`
- `bin/importmap` referenced in CI does not exist in `bin/`; the `importmap audit` CI step is not runnable locally as-is.
