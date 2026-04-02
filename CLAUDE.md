# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

### Setup & Development
```bash
composer run setup       # Full setup: install deps, .env, migrate, npm install, build
composer run dev         # Start all dev servers concurrently (Laravel, queue, Pail logs, Vite)
```

`composer run dev` runs these in parallel:
- `php artisan serve` — HTTP server
- `php artisan queue:listen --tries=1` — Queue worker
- `php artisan pail --timeout=0` — Log tail
- `npm run dev` — Vite HMR

### Testing
```bash
composer run test                          # Clear config cache + run all tests
php artisan test                           # Run all tests
php artisan test --filter=ExampleTest      # Run a single test class
php artisan test tests/Feature/ExampleTest.php  # Run a specific file
```

Tests use SQLite in-memory (`:memory:`) — no MySQL needed for testing.

### Code Style
```bash
./vendor/bin/pint          # Fix code style (Laravel Pint)
./vendor/bin/pint --test   # Check without fixing
```

### Frontend
```bash
npm run build    # Production Vite build
npm run dev      # Vite dev server with HMR
```

## Architecture

### Stack
- **Laravel 13** — PHP framework
- **MySQL** — primary database (local dev); SQLite in-memory for tests
- **Tailwind CSS v4** — via `@tailwindcss/vite` plugin
- **Vite 8** — asset bundling with Laravel Vite plugin
- **Database-backed sessions, cache, and queues** (all stored in MySQL)

### Current State
This is a foundational Laravel 13 skeleton. Despite the repo name, no multi-tenancy implementation exists yet — no tenant models, middleware, or multi-database logic. The intent is to build multi-tenancy on top of this base.

### Key Files
- `routes/web.php` — single `GET /` route returning the welcome view
- `app/Models/User.php` — only model; standard Eloquent with `HasFactory`, `Notifiable`
- `app/Http/Controllers/Controller.php` — empty base controller
- `app/Providers/AppServiceProvider.php` — empty, ready for service registrations
- `resources/views/welcome.blade.php` — landing page (Tailwind v4 inline)

### Testing Structure
- `tests/Feature/` — HTTP/integration tests (uses `RefreshDatabase` against SQLite `:memory:`)
- `tests/Unit/` — Pure unit tests

### Environment
Database credentials, queue, cache, session, and mail drivers are all configured via `.env`. Mail defaults to `log` driver (no real mail in dev). Queue and cache default to `database` driver.
