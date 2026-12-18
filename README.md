# Time Clock System — Laravel 12

An employee time clock system built with **Laravel 12**, focused on code quality, a layered architecture and automated tests (**94% coverage**).

Administrators manage employees and see their clock-in records. Employees clock in with a single button.

![PHP](https://img.shields.io/badge/PHP_8.2-777BB4?style=flat-square&logo=php&logoColor=white)
![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Coverage](https://img.shields.io/badge/coverage-94%25-brightgreen?style=flat-square)

---

## Features

**Administrator**
- Full employee CRUD (list, create, edit, delete with soft deletes)
- Each employee is linked to the administrator who created them
- Clock-in report for any employee, filtered by date range and paginated
- Validation for CPF (Brazilian tax ID, full check-digit algorithm), ZIP code, unique email and password strength

**Employee**
- Clock in with duplicate protection
- Change password

**Address lookup**
- The ZIP code fills in the address automatically, with fallback between two providers (ViaCEP first, Correios as backup) and a timeout per provider

## Architecture

```
app/
├── Dtos/                 # Typed data transfer between layers (User, ClockIn)
├── Enums/                # User roles
├── Exceptions/           # Domain exceptions (e.g. duplicate clock-in)
├── Helpers/              # CPF helper
├── Http/
│   ├── Controllers/      # Split by user role
│   ├── Middleware/       # Role-based access control
│   ├── Requests/         # Form Request validation
│   └── Resources/        # API resources
├── Repositories/         # Persistence (Eloquent + raw SQL)
│   └── interfaces/       # Repository contracts for dependency inversion
├── Rules/                # Custom validation rules (CPF, unique CPF, ZIP code)
└── Services/             # Business rules
    └── External/Cep/     # ZIP code providers
```

Patterns used:

- **Repository + Service layer:** business rules stay out of controllers and models, and repositories are bound to interfaces.
- **DTOs:** typed data between layers.
- **Strategy + Factory:** each ZIP code provider is a strategy; a factory builds them and the orchestrator falls back to the next one on failure.

## Tests

PHPUnit, unit and feature tests, with coverage measured by PCOV.

```
Classes: 86.36% (38/44)
Methods: 93.42% (142/152)
Lines:   94.05% (616/655)
```

- **Unit:** services, repositories, DTOs, validation rules, exceptions
- **Feature:** controllers, middleware, Form Requests, full authenticated flows
- **Raw SQL:** the clock-in report repository is tested against real queries

## Technical decisions

- **Raw SQL for the clock-in report:** the report uses a hand-written query with prepared statements and joins, instead of Eloquent, to keep it fast and explicit.
- **Password change for admins too:** the scope only required it for employees, but admins got it as well for security and consistency.
- **Two ZIP code providers:** the address lookup keeps working if one public API is down.

## Getting started

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/wesley-rfa/registro-ponto-laravel.git
cd registro-ponto-laravel
./docker-setup.sh
# open http://localhost:8000
```

The setup script runs a seeder that creates the first administrator (only for local use):

- **Email:** admin@teste.com
- **Password:** 12345678

Useful commands:

```bash
docker compose up -d
docker compose exec app vendor/bin/phpunit
docker compose exec app vendor/bin/phpunit --coverage-text
docker compose exec app php artisan migrate --seed
```
