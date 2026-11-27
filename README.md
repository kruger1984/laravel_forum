# Laravel Forum

![PHP](https://img.shields.io/badge/PHP-8.3+-777BB4?logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel-13-FF2D20?logo=laravel&logoColor=white)
![Vue.js](https://img.shields.io/badge/Vue.js-3-4FC08D?logo=vuedotjs&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js-2-9553E9?logo=inertia&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?logo=tailwindcss&logoColor=white)
![Pest](https://img.shields.io/badge/tests-Pest-F28D1A)
![PHPStan](https://img.shields.io/badge/Larastan-level_7-2A5EA7)

A full-stack discussion forum built with **Laravel 13**, **Inertia.js** and **Vue 3**, featuring real-time updates over WebSockets (Laravel Reverb), role-based access control, user mentions, likes, complaints moderation and an admin panel.

Content is organised as a hierarchy: **Section → Branch (nested) → Theme → Message**.

## Screenshots

### Forum sections and branches
![Forum sections and branches](docs/1.png)

### Editing a branch (nested branches support)
![Edit branch form](docs/2.png)

### Admin panel — statistics
![Admin panel statistics](docs/3.png)

## Tech stack

| Layer | Technologies |
|-------|--------------|
| Backend | PHP 8.3+, Laravel 13, Eloquent ORM, Form Requests, Policies, Queued Jobs, Events / Broadcasting |
| Frontend | Vue 3, Inertia.js 2, Tailwind CSS, Vite, Ziggy |
| Real-time | Laravel Reverb (WebSockets), Laravel Echo, Pusher protocol |
| Auth | Laravel Breeze, Laravel Sanctum |
| Media | Intervention Image (image upload and processing) |
| Testing | Pest (Feature + Unit tests, factories with role states) |
| Code quality | Larastan / PHPStan (level 7), Rector, Laravel Pint |
| Tooling | Laravel Telescope, Log Viewer, Laravel Boost |

## Features

- **Forum structure** — CRUD for sections, branches (including nested sub-branches) and themes; soft deletes for sections and branches
- **Messages** — rich messages with inline images, replies and `@user` mentions
- **Real-time** — new messages, likes and notifications are pushed instantly to connected users via WebSockets
- **Likes and complaints** — users can like messages and report inappropriate content
- **Notifications** — users are notified when they are mentioned or answered; unread counter in the header
- **Roles and permissions** — `admin`, `editor`, section editor and branch editor, enforced through Laravel Policies
- **Admin panel** — statistics dashboard, complaints moderation, role management and user management
- **User profile** — personal account with avatar upload

## Architecture highlights

- **Authorization via Policies** (`SectionPolicy`, `BranchPolicy`) with granular roles scoped to specific sections / branches
- **Validation via Form Requests**, grouped by domain (`Branch`, `Message`, `Complaint`, `Role`, …)
- **Broadcast events** (`StoreMessageEvent`, `StoreLikeEvent`, `StoreNotificationEvent`) for live UI updates
- **Queued job** (`ProcessMessageJob`) for background message processing
- **Service layer** (`NotificationService`) keeps notification logic out of controllers
- **SPA-like UX without a separate API** — Inertia.js renders Vue pages directly from Laravel controllers
- **Static analysis at Larastan level 7** and automated refactoring with Rector

## Testing

The project is covered by Pest tests:

- **Authorization** — access rules for guests, users, editors and admins (sections, branches, admin area)
- **Forum** — sections, branches and themes CRUD
- **Messages** — storing messages, likes, complaints
- **Images and avatars** — upload and validation
- **Notifications** — marking notifications as read
- **Unit** — `SectionPolicy`, `BranchPolicy`
- **Auth / Profile** — registration, login, password reset, email verification

```bash
composer test          # run the test suite
composer stan          # static analysis (Larastan, level 7)
```

---

## Local setup

### Requirements

- PHP 8.3+ with Laravel extensions and a database driver
- [Composer](https://getcomposer.org/)
- Node.js and npm
- For realtime: a separate Reverb process (port 8080 by default)

### Installation

```bash
git clone https://github.com/kruger1984/laravel_forum.git
cd laravel_forum

composer install
copy .env.example .env          # Windows: copy / Linux, macOS: cp .env.example .env
php artisan key:generate
```

Configure the database in `.env` (`DB_CONNECTION`, `DB_HOST`, `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`). `.env` is not in the repository.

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

### Tests and code quality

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

A minimal production checklist:

1. `APP_ENV=production`, `APP_DEBUG=false`, a valid `APP_URL` and `APP_KEY`
2. Configure the database, then `php artisan migrate --force`
3. `npm run build`, `php artisan storage:link`
4. A queue worker (`queue:work`) and, if needed, Reverb under a process manager (Supervisor, etc.)
5. Web server (Nginx / Apache) pointing at `public/`

Do not commit `.env`. Serve uploads via `storage:link`, not from the repository.
