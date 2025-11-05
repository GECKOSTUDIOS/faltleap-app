# Falt Leap Application

A fresh application built with [Falt Leap Framework](https://github.com/GECKOSTUDIOS/faltleap) - a radically simple, zero-dependency PHP framework for PostgreSQL.

## Quick Start

### 1. Configure Database

Copy `.env.example` to `.env` and configure your PostgreSQL connection:

```bash
cp .env.example .env
```

Edit `.env`:
```env
DB_HOST=localhost
DB_USERNAME=postgres
DB_PASSWORD=yourpassword
DB_DATABASE=myapp
DB_SCHEMA=public
```

### 2. Create Database Schema

Create your tables in PostgreSQL:

```sql
CREATE DATABASE myapp;

\c myapp

CREATE TABLE users (
    idusers SERIAL PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    email VARCHAR(100),
    created_at TIMESTAMP DEFAULT NOW()
);
```

### 3. Generate Models

```bash
php vendor/bin/gen all public
```

This will generate Active Record models in the `models/` directory from your PostgreSQL schema.

### 4. Start Development Server

**Using PHP built-in server:**
```bash
php -S localhost:8000 -t public/
```

**Using Docker:**
```bash
docker run -d -p 8080:80 -v $(pwd):/var/www/html php:8-apache
```

Visit http://localhost:8000

## Project Structure

```
├── app/                    # Controllers
│   └── HomeController.php
├── conf/                   # Configuration
│   └── router.config.php   # Routes
├── middleware/             # Custom middleware
├── models/                 # Auto-generated models
├── public/                 # Web root
│   └── index.php          # Entry point
├── storage/               # Session storage
├── views/                 # Templates
│   ├── index.leap.php     # Master layout
│   └── home/
│       ├── index.leap.php
│       └── about.leap.php
├── .env                   # Environment config (not in git)
├── .env.example          # Environment template
├── bootstrap.php         # Application bootstrap
└── composer.json         # Dependencies
```

## Creating Your First Feature

### 1. Add a Route

Edit `conf/router.config.php`:

```php
$routes = [
    "/" => "HomeController@index",
    "/about" => "HomeController@about",
    "/users" => "UsersController@index",           // New route
    "/users/{id}" => "UsersController@show",       // With parameter
];
```

### 2. Create a Controller

Create `app/UsersController.php`:

```php
<?php
declare(strict_types=1);

namespace App\Controllers;

use FlatLeap\LeapController;
use App\Models\Users;

class UsersController extends LeapController
{
    public function index()
    {
        $users = Users::Query()->get();
        $this->view->data = $users;
        $this->view->render('users/index');
    }

    public function show($id)
    {
        $user = Users::Query()
            ->where("idusers = :id", [":id" => $id])
            ->first();

        if (!$user) {
            $this->redirect("/users");
            return;
        }

        $this->view->data = $user;
        $this->view->render('users/show');
    }
}
```

### 3. Create a View

Create `views/users/index.leap.php`:

```php
<div class="container">
    <h1>Users</h1>
    <table class="table">
        <thead>
            <tr>
                <th>ID</th>
                <th>Username</th>
                <th>Email</th>
            </tr>
        </thead>
        <tbody>
            <?php foreach ($data as $user): ?>
            <tr>
                <td><?= $user->idusers ?></td>
                <td><?= htmlspecialchars($user->username) ?></td>
                <td><?= htmlspecialchars($user->email ?? '') ?></td>
            </tr>
            <?php endforeach; ?>
        </tbody>
    </table>
</div>
```

## Working with Models

### Query Examples

```php
// Get all records
$users = Users::Query()->get();

// Find one
$user = Users::Query()
    ->where("username = :u", [":u" => "john"])
    ->first();

// With joins
$posts = Posts::Query()
    ->join(Users::class, 'idusers')
    ->where("posts.status = :s", [":s" => "published"])
    ->get();

// Aggregates
$count = Users::Count();
$total = Orders::Sum('amount', 'status = :s', [':s' => 'completed']);

// Save
$user = new Users();
$user->username = "jane";
$user->email = "jane@example.com";
$user->save();

// Update
$user = Users::Query()->where("idusers = :id", [":id" => 1])->first();
$user->email = "newemail@example.com";
$user->save();

// Delete
$user->delete();
```

### Regenerate Models

After changing your database schema:

```bash
php vendor/bin/gen all public
```

## Configuration

### Database

All database configuration is in `.env`:

```env
DB_HOST=localhost
DB_USERNAME=postgres
DB_PASSWORD=secret
DB_DATABASE=myapp
DB_SCHEMA=public
```

### Routes

Routes are defined in `conf/router.config.php`:

```php
$routes = [
    "/path" => "Controller@method",
    "/users/{id}" => "UsersController@show",
    "/admin" => ["AdminController@index", ["auth"]], // With middleware
];
```

### Views

Views use `.leap.php` extension and are rendered with:

```php
$this->view->data = $myData;
$this->view->render('viewname');
```

Layout is in `views/index.leap.php` with placeholders:
- `{{content}}` - Page content
- `{{flash}}` - Flash messages

## Documentation

- **Framework Documentation**: [GECKOSTUDIOS/faltleap](https://github.com/GECKOSTUDIOS/faltleap)
- **PostgreSQL Docs**: https://www.postgresql.org/docs/

## Framework Features

- ✅ Zero core dependencies
- ✅ PostgreSQL-exclusive support
- ✅ Active Record ORM with query builder
- ✅ PSR-4 autoloading
- ✅ Middleware pipelines
- ✅ Simple template system
- ✅ Schema-driven model generation
- ✅ Bootstrap 5.3 included
- ✅ Convention over configuration

## License

BSD-3-Clause License

---

**Built with Falt Leap Framework** • 2,191 lines • Zero dependencies • PostgreSQL only
