# lc: Laravel real-time broadcasting playground

A Laravel 10 application built on the Jetstream (Livewire) starter kit, set up to experiment with real-time event broadcasting. A `MessageEvent` is broadcast over WebSockets (Pusher protocol, self-hostable with `beyondcode/laravel-websockets`) and received in the browser through Laravel Echo.

## Features

- **Jetstream + Fortify authentication**: registration, login, email verification, password reset, profile and password updates, two-factor authentication
- **Teams** with invitations, and account deletion
- Sanctum-protected `/api/user` endpoint
- **Real-time messaging prototype**:
  - `POST /api/send` (`MessageController@send`) broadcasts `MessageEvent` to the public `channel-name` channel (`toOthers()`)
  - The front end subscribes with Laravel Echo + `pusher-js` and listens for `MessageEvent`
- WebSockets server and statistics table from `laravel-websockets`
- Tailwind CSS UI built with Vite

## Tech stack

- PHP 8.1+, Laravel 10, Jetstream 4 (Livewire 3), Fortify, Sanctum
- `beyondcode/laravel-websockets`, `pusher/pusher-php-server`
- Laravel Echo, `pusher-js`, Axios
- Tailwind CSS, Vite
- MySQL

## Getting started

```bash
composer install
npm install

cp .env.example .env
php artisan key:generate
```

Edit `.env`:

- Database: `DB_DATABASE`, `DB_USERNAME`, `DB_PASSWORD`
- Broadcasting: set `BROADCAST_DRIVER=pusher` and fill `PUSHER_APP_ID`, `PUSHER_APP_KEY`, `PUSHER_APP_SECRET`, `PUSHER_HOST`, `PUSHER_PORT`, `PUSHER_SCHEME` (the `VITE_PUSHER_*` values are passed to the front end)

Then:

```bash
php artisan migrate
php artisan websockets:serve   # local WebSockets server (when not using hosted Pusher)
npm run dev                    # or: npm run build
php artisan serve
```

Send a test message:

```bash
curl -X POST http://localhost:8000/api/send -d "message=hello"
```

Open the site in a browser with DevTools open; the received message is logged to the console.

## Project structure

```
app/
├── Events/MessageEvent.php               # Broadcast event
├── Http/Controllers/MessageController.php
├── Actions/, Models/, Policies/          # Jetstream teams and users
resources/
├── js/bootstrap.js                       # Echo + Pusher client setup
└── views/                                # Jetstream Blade / Livewire views
routes/
├── web.php                               # Welcome + dashboard
└── api.php                               # /api/user, /api/send
```

## License

PolyForm Noncommercial 1.0.0. See [LICENSE](LICENSE).
