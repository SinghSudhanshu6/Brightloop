# Brightloop

**Subscription billing made simple: plans, recurring invoices, taxes, discounts and payments in one Django app.**

Brightloop lets a business sell subscription products, bill customers automatically on a schedule, track payments against invoices, and see recurring revenue at a glance. Staff manage the catalog, subscriptions and invoices. Customers sign up and see only their own data.

It is a server-rendered Django site with Django templates, a small amount of vanilla JavaScript and CSS, and no frontend build step.

## Demo video

[▶ Watch the walkthrough](https://drive.google.com/file/d/1bP4pzS5xP4PvpgJ3mDGHzuMTzgob_ErU/view?usp=sharing)

## Features

| Area | What it does |
|---|---|
| **Accounts** | Email-based login, self-service signup, password reset, three roles (Admin, Staff, Customer), admin-created staff accounts |
| **Catalog** | Products (service / software / physical) with variants and extra prices, billing plans, reusable quotation templates |
| **Subscriptions** | Draft → Quotation → Confirmed → Active → Closed lifecycle, create from template, renew closed subscriptions |
| **Billing** | Automatic recurring invoices, tax engine, discount engine, invoice lifecycle, email delivery, PDF invoices |
| **Payments** | Record UPI, bank, card, cash, cheque or other payments against confirmed invoices, with overpayment blocked |
| **Dashboards** | Staff view: MRR, ARR, outstanding balance, 30-day revenue, overdue invoices, monthly payments. Customer view: own subscriptions, balance, overdue count |

### How the main pieces work

- **Plans** support daily, weekly, monthly or yearly billing, with a minimum quantity, availability dates, auto-close at end, and closable / pausable / renewable flags.
- **Recurring billing** is idempotent and catches up on missed periods. Re-running it never creates duplicate invoices, because the database enforces one invoice per subscription per period. A failure on one subscription never blocks the rest of the batch.
- **Discounts** are percent or fixed, with minimum purchase, minimum quantity, a start/end window, a usage limit and optional product scope. The best single eligible rule is applied per line, on top of any manual line discount.
- **Taxes** are configurable per subscription line (for example GST 18% or 5%), and customers can store a GSTIN / Tax ID.
- **Payments** lock the invoice row while recording, reject zero or negative amounts and overpayments, and mark the invoice paid automatically once the balance reaches zero.
- **Access control:** customers only ever see their own subscriptions and invoices (other customers' records return 404), and staff-only pages return 403 for customers.

## Tech stack

- **Backend:** Django 5 (custom user model, role-based access)
- **Database:** SQLite by default, PostgreSQL if configured
- **PDFs:** ReportLab (invoice PDFs)
- **Dates:** python-dateutil (billing period arithmetic)
- **Frontend:** Django templates, vanilla JS, plain CSS

## Quick start

```bash
git clone <your-repo-url>
cd Brightloop
python -m venv .venv && source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_demo                              # demo users, catalog, subscriptions, invoices
python manage.py runserver
```

Open http://127.0.0.1:8000/ and log in with one of the demo accounts.

### Demo accounts

These are created by `seed_demo` for local use only. Do not use them in production.

| Role | Email | Password |
|---|---|---|
| Admin | `admin@brightloop.test` | `Admin@12345` |
| Staff | `staff@brightloop.test` | `Staff@12345` |
| Customer | `acme@brightloop.test` | `Customer@123` |

Two more customer accounts (`zen@brightloop.test`, `nova@brightloop.test`) use the same customer password.

Running `seed_demo` again is safe: it does nothing if the demo data already exists.

## Configuration

Settings are read from environment variables. The defaults work for local development.

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | `dev-only-change-me` | Django secret key. **Set this in production.** |
| `DEBUG` | `1` | Set to `0` for production. This also turns on secure cookies and HTTPS redirect. |
| `ALLOWED_HOSTS` | `*` | Comma-separated host list |
| `POSTGRES_DB` | *(unset)* | Set to switch from SQLite to PostgreSQL |
| `POSTGRES_USER` | `postgres` | |
| `POSTGRES_PASSWORD` | *(empty)* | |
| `POSTGRES_HOST` | `localhost` | |
| `POSTGRES_PORT` | `5432` | |
| `EMAIL_BACKEND` | console backend | Emails (invoices, password resets) print to the terminal by default. Point this at a real SMTP backend in production. |

To use PostgreSQL, install the driver first: `pip install "psycopg[binary]>=3.1"`.

The time zone is `Asia/Kolkata` and amounts are shown in rupees. Change `TIME_ZONE` in `config/settings.py` if you need something else.

## Recurring billing

Create invoices for every active subscription that is due:

```bash
python manage.py run_billing
```

It is safe to re-run at any time. To bill automatically, schedule it once a day with cron or your platform's scheduler:

```cron
0 2 * * *  cd /path/to/Brightloop && /path/to/.venv/bin/python manage.py run_billing
```

Staff can also trigger a billing run from the app.

## Tests

```bash
python manage.py test billing
```

The suite covers variant pricing, billing catch-up and idempotency, tax and discount maths (including usage limits), payments and overpayment blocking, subscription lifecycle rules, customer data isolation, case-insensitive duplicate signups, and the password policy.

## Password policy

Passwords must be more than 8 characters and include an uppercase letter, a lowercase letter and a special character. Common passwords are rejected.

## Project structure

```
Brightloop/
├── config/            # settings, root URLs, WSGI
├── accounts/          # custom User, Customer profile, auth views, roles, seed_demo command
├── catalog/           # products, variants, plans, quotation templates
├── subscriptions/     # subscription lifecycle and lines
├── billing/           # taxes, discounts, invoices, billing engine, PDF, run_billing command
├── payments/          # payment recording
├── templates/         # Django templates
├── static/            # CSS and JavaScript
└── manage.py
```

## In progress

The repository also contains work-in-progress modules that are **not yet enabled** in `INSTALLED_APPS` or the URL config:

- `portal/`: customer self-service portal (subscriptions, invoices, online payment, profile)
- `notifications/`: payment reminder rules (dunning), renewal notices, churn and renewal insights, and a `run_daily` job
- `reports/`: MRR movement snapshots, analytics and export
- `audit/`: audit log of important actions

These need additional pieces (a payment gateway module, subscription change tracking, templates and settings) before they can be switched on.
