# Tweety

Tweety is a Laravel 8 social microblogging application. Users can register and sign in, publish short tweets, follow other users, browse an activity timeline, view profiles, explore users, and like or unlike tweets.

## Features

- User registration and authentication
- Tweet publishing (maximum 255 characters)
- Personalized timeline for followed users
- Public user profiles
- Follow and unfollow users
- Tweet likes
- Profile editing and avatar uploads
- Explore page

## Technology stack

- PHP 7.3 or PHP 8
- Laravel 8
- MySQL (or another Laravel-supported database)
- Blade templates
- Tailwind CSS and Bootstrap styling
- Laravel Mix, JavaScript, Axios, and Vue 2 dependencies

## Requirements

- PHP 7.3 or later
- Composer
- Node.js and npm
- MySQL or MariaDB
- PHP extensions required by Laravel 8 and Composer

## Local setup

From PowerShell in the project directory:

```powershell
# Install PHP dependencies
composer install

# Create the local environment file
Copy-Item .env.example .env

# Generate the Laravel application key
php artisan key:generate

# Install front-end dependencies
npm install

# Compile front-end assets
npm run dev
```

Create a MySQL database named `tweety`, then update the database values in `.env` as needed:

```dotenv
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=tweety
DB_USERNAME=your_database_username
DB_PASSWORD=your_database_password
```

Run the migrations:

```powershell
php artisan migrate
```

For a local web server, start Laravel:

```powershell
php artisan serve
```

Open `http://127.0.0.1:8000` in a browser.

To keep assets rebuilding while developing:

```powershell
npm run watch
```

## Optional setup

Profile avatars are uploaded to Laravel's public disk. If uploaded avatars do not appear, create the public storage link:

```powershell
php artisan storage:link
```

Mail, Redis, AWS, Pusher, cache, and queue services are optional and can be configured with the matching variables in `.env`.

## Tests

Run the PHPUnit test suite:

```powershell
php artisan test
```

or:

```powershell
vendor\bin\phpunit
```

## Project structure

- `app/Http/Controllers` - HTTP request handling
- `app/Models` - Eloquent models and relationships
- `app/Policies` - profile authorization
- `database/migrations` - database schema
- `database/factories` - test data factories
- `resources/views` - Blade templates
- `resources/js` - JavaScript entry points
- `resources/css` and `resources/sass` - source styles
- `routes/web.php` - web routes
- `public` - compiled assets and public entry point

## Credentials and secrets

A scan of the tracked project source found no live API keys, private keys, or service credentials. `.env` is excluded by `.gitignore`, and `.env.example` contains placeholder and empty values only.

The password hash in `database/factories/UserFactory.php` is a standard Laravel factory test fixture and is not a real account credential. Keep real database, mail, AWS, Pusher, and application credentials in `.env` and never commit `.env` or key files.

## License

This project is based on Laravel and uses the [MIT license](https://opensource.org/licenses/MIT).
