# Student Management System

A Laravel app for managing student records. An admin logs in and can add, view, edit and delete students, with server-side validation and AJAX deletion, following a clean MVC structure.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)

## Features

- **Admin login** — student pages are protected by admin middleware
- **Student list** — all students shown in a table
- **Create, view and edit** — validated Blade forms
- **AJAX delete** — remove a student without reloading the page

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP, Laravel, Eloquent ORM |
| Frontend | Blade templates, JavaScript (AJAX) |
| Database | MySQL |

## Project structure

```
app/Http/Controllers/   AuthController, StudentController
app/Http/Middleware/    AdminAuth
app/Models/             Student, User
resources/views/        auth/login, students/{index, create, edit, show}
```

## Getting started

```bash
git clone https://github.com/Dev-Santhosh-steven/student-crud-laravel.git
cd student-crud-laravel
composer install
cp .env.example .env
php artisan key:generate
# set your database details in .env
php artisan migrate --seed
php artisan serve
```

Open http://127.0.0.1:8000

## Author

**Santhosh** — [GitHub](https://github.com/Dev-Santhosh-steven)
