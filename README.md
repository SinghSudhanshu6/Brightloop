# Brightloop

A subscription management and billing system built with Django. Brightloop covers the flow from product catalog and quotations to subscriptions, invoices and payments.

## Features

- **Three roles:** Admin, Internal staff and Customer. Customers see only their own records.
- **Catalog:** products with variants, recurring plans (daily, weekly, monthly, yearly) and quotation templates.
- **Subscriptions:** Draft → Quotation → Confirmed → Active → Closed, with renewal for renewable plans.
- **Billing:** recurring invoice generation that catches up on missed days and never bills the same period twice.
- **Taxes and discounts:** configurable tax rates, and percentage or fixed discounts with date, quantity, amount and usage limits.
- **Invoices:** confirm, cancel, email and download as PDF.
- **Payments:** full or part payments by UPI, bank transfer, card, cash or cheque, with overpayment blocked. Payments are recorded manually; there is no payment gateway.
- **Dashboard:** MRR, ARR, outstanding and overdue amounts.

## Tech stack

Django 5, SQLite (PostgreSQL optional), ReportLab, python-dateutil, HTML templates with custom CSS and JavaScript.

## Getting started

You need Python 3.10 or later.

```bash
# from the project folder (the one containing manage.py)
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt

python manage.py migrate
python manage.py seed_demo      # optional demo data
python manage.py runserver
```

Open http://127.0.0.1:8000/

## Demo accounts

Created by `seed_demo`. For local testing only.

| Role     | Email                 | Password     |
|----------|-----------------------|--------------|
| Admin    | admin@brightloop.test | Admin@12345  |
| Staff    | staff@brightloop.test | Staff@12345  |
| Customer | acme@brightloop.test  | Customer@123 |

## Recurring billing

```bash
python manage.py run_billing
```

Schedule this to run once a day (cron, or a scheduled task on your host).

## Configuration

Settings are read from environment variables.

| Variable | Default | Purpose |
|----------|---------|---------|
| `SECRET_KEY` | development key | Set a strong value in production |
| `DEBUG` | `1` | Set to `0` in production |
| `ALLOWED_HOSTS` | `*` | Comma-separated host names |
| `EMAIL_BACKEND` | console | Django email backend |
| `POSTGRES_DB` | not set | Setting it switches to PostgreSQL (install `psycopg[binary]`) |
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_HOST`, `POSTGRES_PORT` | `postgres`, empty, `localhost`, `5432` | Database connection |

With `DEBUG=0`, run `python manage.py collectstatic` and serve static files through your web server.

## Project structure

```
accounts/        users, roles, authentication
catalog/         products, variants, plans, quotation templates
subscriptions/   subscription lifecycle
billing/         invoices, taxes, discounts, PDF
payments/        payment recording
config/          Django settings and URLs
templates/       HTML templates
static/          CSS and JavaScript
```

CodeMavricks
