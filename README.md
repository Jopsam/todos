# 🧂 Todos (golden)

Public golden app for **SALLT** generation. Regenerated from:

```bash
composer create-project ryanthompson/sallt …
php artisan streams:onboard --recipe=todos --apply
```

Do not hand-maintain domain/UI plumbing here — rebase onto a fresh `--apply` when generators change.

## Setup

Requires PHP 8.2+ with `pdo_sqlite`, Composer, and Node/npm. Every dependency installs from Packagist, npm, or GitHub, so no sibling checkouts are needed.

```bash
git clone https://github.com/RyanThompson/todos.git
cd todos
composer run setup   # install, copy .env, generate key, create SQLite and migrate
npm ci
npm run build
```

The panel login reads `.env.state`, which setup does not create yet. Create it with the demo credentials:

```bash
php -r 'echo "ADMIN_EMAIL=admin@todos.test\nADMIN_PASSWORD=".password_hash("password", PASSWORD_BCRYPT)."\n";' > .env.state
```

Then run the app at `http://localhost:8000`:

```bash
composer run dev
```

## Walk through

| URL | What |
|---|---|
| `/` | Blade + Alpine. Adds and toggles todos through this app's API |
| `/admin/login` | `admin@todos.test` / `password` (hash in `.env.state`) |
| `/admin` | Panel. Todos manage page uses a modal add action |
| `/api/streams/todos/entries` | Allowlisted Streams API (`todos`, `categories`, `tags`). Other handles are 404 |

```bash
php artisan streams:validate
php artisan test --filter=GoldenDemoTest
composer golden:check
```

## Canon and docs

[ADR-SALLT](https://github.com/RyanThompson/ADR-SALLT) · starter [SALLT](https://github.com/RyanThompson/SALLT) · onboard write-up lives in the streams.dev repo at `docs/packages/sdk/onboard.md`

## License

MIT
