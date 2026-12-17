# SMART DIGITECH Internship — PHP / Yii2 MVC Training

Repository documenting internal MVC training and backend support work during a 4-month PHP / Web Developer internship at **SMART DIGITECH CO., LTD** (Ho Chi Minh City, 04/2026 – 08/2026).

## What Was Covered

- **Database & Query Troubleshooting:** Normalized MySQL store/CMS tables, resolved N+1 query bottlenecks with eager loading, and verified data consistency across MySQL and Redis.
- **Application Modules:** Built and maintained Yii2 MVC modules for `Cart`, `Order`, `Product`, `Category`, `Auth`, and `Upload` with consistent API response structures.
- **Support & Operations Habits:** Inspected web error logs to isolate root causes with the development team, tested multi-role permissions, edited HTML/CSS report emails, and configured automated SMTP delivery.

## Local Setup

### Option 1: Docker

```bash
docker-compose up -d
```

Then open `http://localhost:8000` (mapped to container port `80`).

### Option 2: Local PHP + Composer

```bash
composer install
php yii migrate
php yii serve
```

## Key Directories

```text
training_DTSMART_Internship/
├── controllers/       # Request handlers and module controllers
├── models/            # ActiveRecord models and validation rules
├── views/             # Server-rendered views
├── migrations/        # Database schema migrations
├── config/            # Application, DB, and web configurations
├── tests/             # Codeception tests
└── docker-compose.yml # Apache + PHP 8.5 container definition
```
