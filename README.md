# School Management System

A **Laravel 7** school management system with localized (Arabic/English) dashboards for administrators, teachers, students, and parents — covering academics, fees, attendance, exams, online classes, and a library.

## What's included

- **Multi-type login** — a selection page routes each user type (admin/teacher/student/parent) to its own login form and dashboard.
- **Academic structure** — grades, chapters (classrooms), sections, specializations, and subjects, with AJAX chapter lookup by grade and bulk chapter deletion/filtering.
- **People** — students, teachers (assigned to sections), and parents (managed with a Livewire form), including parent attachments, student images, nationalities, religions, blood types, and genders.
- **Fees & accounting** — study fees, fees invoices, receipt vouchers, processing fees, student payments, fund accounts, and student account statements.
- **Attendance** tracking for students.
- **Exams** — exams, questions, and degrees.
- **Online classes** — Zoom integration via `macsidigital/laravel-zoom`.
- **Library**, events, promotions (student promotion between grades), and site settings.
- **Localization** — locale-prefixed routes via `mcamara/laravel-localization` and translatable models via Spatie Laravel Translatable.

## Tech stack

| Layer | Technology |
|---|---|
| Backend | PHP 7.2.5+ / 8.0+, Laravel 7 |
| Frontend | Blade, Bootstrap 4, Vue 2, Livewire 2, Laravel Mix |
| Localization | `mcamara/laravel-localization`, Spatie Laravel Translatable |
| Online classes | Zoom (`macsidigital/laravel-zoom`) |
| Database | MySQL (via Eloquent migrations) |

## Getting started

### Requirements

- PHP 7.2.5 or higher
- Composer
- MySQL
- Node.js and npm

### Installation

```bash
git clone https://github.com/mohamedelfert/school_system.git
cd school_system

composer install
cp .env.example .env
php artisan key:generate
```

Set your database credentials in `.env` (and Zoom API credentials if you use online classes), then run:

```bash
php artisan migrate --seed
npm install
npm run dev
php artisan serve
```

Open `http://127.0.0.1:8000` and choose your user type to log in.

## Testing

```bash
php artisan test
```
