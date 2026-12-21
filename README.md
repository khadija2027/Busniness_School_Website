# Souss Massa Business School Website

A dynamic website built with Django for the Souss Massa Business School. It presents the school, its programs, news, events, student life and alumni network, and includes a dashboard for managing content without editing the code.

The user interface is in French.

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Project Structure](#project-structure)
- [Main Routes](#main-routes)
- [Data Model](#data-model)
- [Known Limitations](#known-limitations)
- [Future Improvements](#future-improvements)

## Features

### Public website

- **Home page** with news, programs and a contact form protected by a honeypot field
- **Programs**, each with a presentation, objectives, prerequisites, professors and downloadable documents
- **News and events**, with filtering by theme
- **Alumni**, with key figures, testimonials, success stories, network and graduates
- **School information**: the school, the faculty, the president's message, the team, facilities and regulations
- **Student life**: clubs, student office (BDE), arts office (BDA), sports, student reviews and e-services
- **Careers and partnerships**: recruiters, internships, local and international partners

### Content management

- **Custom dashboard** at `/home`, available after login, linking to the management pages for each content type
- **Create, view, update and delete pages** for news, events, programs, professors, objectives, prerequisites, team members and alumni content
- **Search** in the management lists, matching the beginning of the title, name or description
- **Image and document uploads**
- **Django admin** at `/admin/`, which also covers clubs, BDA, BDE, partners and sports
- **User registration, login and logout** based on Django authentication

## Technology Stack

| Layer | Technology |
| --- | --- |
| Backend | Python, Django 5.1.4 |
| Frontend | HTML, CSS, JavaScript, Bootstrap 4.5, jQuery |
| Interface libraries | Font Awesome, AOS, Swiper (loaded from CDNs) |
| Database | SQLite |
| Image handling | Pillow |
| Application server | Gunicorn |

## Getting Started

### Prerequisites

- Python 3.10 or later
- Git

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/khadija2027/Busniness_School_Website.git
   cd Busniness_School_Website
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   On Linux or macOS:

   ```bash
   source venv/bin/activate
   ```

   On Windows:

   ```bash
   venv\Scripts\activate
   ```

3. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Apply the migrations:

   ```bash
   python manage.py migrate
   ```

5. Create an administrator account:

   ```bash
   python manage.py createsuperuser
   ```

6. Start the development server:

   ```bash
   python manage.py runserver
   ```

The website is then available at `http://127.0.0.1:8000/`. The repository includes a SQLite database with sample content, so the pages are populated on first launch.

## Configuration

The project contains two settings files:

| File | Role |
| --- | --- |
| `ecole/settings.py` | Active settings, used by `manage.py`, `wsgi.py` and `asgi.py` |
| `school/settings.py` | Alternative settings with SMTP options; requires a `captcha` package that is not listed in `requirements.txt` |

### Production

Before deploying, load `SECRET_KEY` and all credentials from environment variables, set `DEBUG = False`, define `ALLOWED_HOSTS`, and configure how static and media files are served. A Gunicorn `Procfile` is provided in `school/`; platforms that expect it at the repository root require it to be moved there.

## Project Structure

```text
Busniness_School_Website/
├── ecole/
│   └── settings.py        Active Django settings
├── school/
│   ├── settings.py        Alternative settings
│   ├── urls.py            Root URL configuration
│   ├── wsgi.py            WSGI entry point
│   ├── asgi.py            ASGI entry point
│   └── Procfile           Gunicorn start command
├── playground/            Main application
│   ├── migrations/        Database migrations
│   ├── static/            Stylesheets, scripts and images
│   ├── templates/         HTML templates
│   ├── admin.py           Django admin registration
│   ├── forms.py           Contact form
│   ├── models.py          Data models
│   ├── urls.py            Application routes
│   └── views.py           Application views
├── media/                 Uploaded images and documents
├── staticfiles/           Output of collectstatic
├── db.sqlite3             SQLite database with sample content
├── manage.py              Django command-line utility
└── requirements.txt       Python dependencies
```

## Main Routes

| Route | Description |
| --- | --- |
| `/` | Home page |
| `/News` | News, filterable by theme |
| `/Events` | Events, filterable by theme |
| `/formation/<id>/` | Program details |
| `/alumni/` | Alumni page |
| `/ecole/` | About the school |
| `/clubs/` | Student clubs |
| `/stages/` | Internships |
| `/register/` | Account creation |
| `/login/` | Login |
| `/home` | Content management dashboard |
| `/admin/` | Django admin |

Routes are case-sensitive: `/News` is the public page, while `/news` is the management list. The same applies to `/Events` and `/events`. The full list is in `playground/urls.py`.

## Data Model

The main models are defined in `playground/models.py`:

| Area | Models |
| --- | --- |
| Communication | `News`, `Event` |
| Programs | `Formati`, `Objec`, `Prerequi`, `Prof` |
| Alumni | `Alumni`, `Retour`, `Histoire`, `Reseau`, `Deplome` |
| Organization | `Equipe`, `Partenaire` |
| Student life | `Club`, `Clubs`, `BDA`, `BDE`, `Sport` |

A program (`Formati`) has many-to-many relations with its objectives, prerequisites and professors. The `Alumni` record groups testimonials, stories, network members and graduates in the same way.
