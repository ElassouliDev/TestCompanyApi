# Test Company API

Small Laravel API for user accounts and addresses.

## Features

- Sign up and log in
- User profile
- Regions
- Create, view and update addresses

## Tech stack

- Laravel 8.12
- PHP `^7.3|^8.0`
- MySQL or another Laravel-supported database
- Laravel Sanctum

## Getting started

You need:

- PHP matching `^7.3|^8.0`
- Composer
- A database such as MySQL
- Node.js and npm

```bash
git clone https://github.com/ElassouliDev/TestCompanyApi.git
cd TestCompanyApi
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
php artisan serve
```

Set the `DB_*` values in `.env` before running the migrations.

## Project structure

| Path | Contents |
|---|---|
| `routes/api.php` | API routes |
| `routes/web.php` | Web routes |
| `app/Http/Controllers` | Controllers |
| `app/Models` | Models |
| `database/migrations` | Database structure |
| `resources/views` | Blade templates |

## Notes

- This project uses an older Laravel version that no longer receives security updates. Upgrade it before using it in production.
- Older project, not under active development. Last updated in 2021.
