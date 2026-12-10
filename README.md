# ArtBooth Manager

Name: Ingrid Mae M. Ontario
Section: CSIT327-G5

Database-driven web app for artists and small merchandise sellers to manage booths at conventions.

## Features
- Account Feature (PD1): registration, login/logout, role-based dashboards (Owner and Booth Assistant), and user profile.
- Core Feature (PD2): Sales Recording with automatic stock deduction.

## Documentation
- [Software Requirements Specification (SRS)](docs/ArtBoothManager-Ontario-IngridMae-G5-SRS.pdf)

## Core Feature: Sales Recording
Owners create items and events, assign per-event stock, and record sales.
Booth Assistants assigned to an event can record sales for it.
Each sale validates stock, deducts it automatically, saves the unit price at the time of sale,
computes the total, and records the payment method. A completed sale can be voided by the Owner,
which restores the stock. Sales can only be recorded while the event is Ongoing.

## Tech stack
- Django (full stack, Django templates + Bootstrap 5)
- PostgreSQL (hosted; Supabase or another managed PostgreSQL provider)
- Gunicorn and WhiteNoise for production serving

## How to run
1. Clone the repository and open the project folder.
2. Create and activate a virtual environment:
   ```powershell
   python -m venv .venv
   .\.venv\Scripts\Activate.ps1
   ```
3. Install dependencies:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Copy `.env.example` to `.env`, then fill in the database credentials and secret key.
5. Apply migrations:
   ```powershell
   python manage.py migrate
   ```
6. Create an administrator account:
   ```powershell
   python manage.py createsuperuser
   ```
7. Start the server:
   ```powershell
   python manage.py runserver
   ```
8. Open <http://127.0.0.1:8000/register/> or <http://127.0.0.1:8000/login/>.

Never commit `.env`; it is excluded by `.gitignore`.

## Deployment

Deployment link: _Add the public HTTPS URL after the production service is deployed._

The Render configuration in `render.yaml` deploys the `main` branch. To deploy:

1. Create a hosted PostgreSQL database (for example, a Supabase project) and copy its connection URL.
2. Create a Render Web Service connected to this repository, using the `main` branch and the checked-in `render.yaml` settings.
3. Set `DATABASE_URL` to the hosted database connection URL in the Render dashboard. Render generates `SECRET_KEY`; keep `DEBUG` set to `false`.
4. Deploy. The build collects static files, and the start command applies migrations before launching Gunicorn.
5. Confirm the Render hostname is allowed automatically, then open the HTTPS site and verify login, sales recording, and an invalid URL (custom 404).
6. Create test users with secure, unique credentials in the hosted database, then create an ongoing event, add inventory, and assign the assistant to the event.

Do not put database URLs, passwords, or other credentials in this repository. Render's free web service may sleep when idle; open the site before testing.

## Run automated tests

```powershell
python manage.py test
```

To run tests for each app separately:

```powershell
python manage.py test accounts
python manage.py test booth
```

## Test accounts
Test credentials are not published. Create local test accounts through the registration page.