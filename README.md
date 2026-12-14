## Brain Bridge LMS

A learning platform backend and API built with Laravel. It connects students and teachers through courses, video lessons, live lesson sessions and bookable time slots, and exposes a versioned REST API secured with Laravel Sanctum.

### Features

- **Authentication:** API authentication with Laravel Sanctum, Google sign-in and Firebase authentication
- **Courses:** courses, modules and video lessons, enrollments and course requests
- **Teachers and students:** teacher profiles, teacher levels, skills and subjects, student profiles and student points
- **Scheduling:** available slots, in-person slots and slot booking, lesson sessions, attendance and session history
- **Communication:** chat messages and notifications
- **Payments:** transactions, earnings and Stripe payments
- **Reviews and referrals:** course and teacher reviews, referral tracking
- **Roles and permissions:** role-based access with Spatie Laravel Permission
- **API documentation:** Swagger documentation generated with L5-Swagger

### Tech stack

- PHP 8.2+, Laravel 12
- Laravel Sanctum
- Spatie Laravel Permission
- Firebase (Kreait Firebase PHP), Google API Client
- Stripe PHP SDK
- Pusher
- L5-Swagger
- Tailwind CSS 4, Vite

### Getting started

Requirements: PHP 8.2 or newer, Composer, Node.js and npm, MySQL.

```bash
git clone https://github.com/gm-zesan/Brain-Bridge-LMS.git
cd Brain-Bridge-LMS
composer setup
```

The `composer setup` script installs dependencies, creates `.env` from `.env.example`, generates the application key, runs migrations and builds the frontend assets.

Configure your database and any third-party service credentials (Firebase, Google, Stripe, Pusher) in `.env`, then load the sample data:

```bash
php artisan db:seed
composer dev
```

### API documentation

Generate the Swagger documentation and open it from the Swagger UI route:

```bash
php artisan l5-swagger:generate
```

### Tests

```bash
composer test
```
