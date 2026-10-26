# Laravel Forum

A learning forum built with Laravel: sections, nested branches, topics, real-time messages, likes, complaints, roles, and notifications.

Hierarchy: **Section → Branch → Theme → Message**.

## Stack

- PHP 8.3+, Laravel 13
- Inertia.js + Vue 3 + Tailwind CSS + Vite
- SQLite by default (switch to MySQL/PostgreSQL in `.env` if needed)
- Laravel Reverb (WebSockets: new messages, likes, notifications)
- Laravel Breeze (registration / login)
- Pest, Larastan (level 7), Rector, Pint

## Features

- Registration, login, profile, and avatar
- CRUD for sections, branches (including nested ones), and themes
- Messages with mentions (`@userId`) and inline images
- Likes and complaints on messages
- Roles: `admin`, `editor`, section editor / branch editor
- Notifications and an admin area (complaints, roles, users)

## Requirements

- PHP 8.3+ with Laravel extensions (`pdo_sqlite` or your database driver)
- [Composer](https://getcomposer.org/)
- Node.js and npm
- For realtime: a separate Reverb process (port 8080 by default)

## Local setup

```bash
git clone <repository-url>
cd laravel_forum

composer install
copy .env.example .env          # Windows: copy / Linux, macOS: cp .env.example .env
php artisan key:generate
```

If you use SQLite (the default in `.env.example`):

```bash
# Windows PowerShell
New-Item -ItemType File -Path database/database.sqlite -Force

# Linux / macOS
touch database/database.sqlite
```

```bash
php artisan migrate
php artisan db:seed
php artisan storage:link
npm install
```

Start the full local stack in one command (server, queue, logs, Vite):

```bash
composer run dev
```

or `php artisan dev`. App URL: [http://localhost:8000](http://localhost:8000).

Test user after `db:seed`:

| Email | Password |
|-------|----------|
| `test@example.com` | `password` |

### Realtime (Reverb)

`.env.example` sets `BROADCAST_CONNECTION=log` — events go to the log, WebSockets are optional.

To enable live messages, likes, and notifications:

1. Set Reverb credentials in `.env` (usually added by `php artisan reverb:install`) and:

```env
BROADCAST_CONNECTION=reverb
```

2. In a separate terminal:

```bash
php artisan reverb:start
```

### Useful local URLs

| Path | What |
|------|------|
| `/` | home |
| `/login` | login |
| `/telescope` | Laravel Telescope |
| `/log-viewer` | Log Viewer |

## Tests and code quality

```bash
composer test          # Pest
composer stan          # Larastan, level 7
composer rector:dry    # Rector dry run
vendor/bin/pint --dirty
```

Or everything at once (Rector + Pint + Pest):

```bash
composer lint
```

## Production (short)

This is a learning project. A minimal production checklist:

1. `APP_ENV=production`, `APP_DEBUG=false`, a valid `APP_URL` and `APP_KEY`
2. A real database, `php artisan migrate --force`
3. `npm run build`, `php artisan storage:link`
4. A queue worker (`queue:work`) and, if needed, Reverb under a process manager (Supervisor, etc.)
5. Web server (Nginx / Apache) pointing at `public/`

Do not commit `.env`. Serve uploads via `storage:link`, not from the repository.
