# 🏆 UFEL — Uzbekistan Football E-League Platform

**Live site:** [ufel.uz](https://ufel.uz)

UFEL is a tournament management platform built for organizing and running eFootball (FIFA mobile) competitions across Uzbekistan. The platform handles the full tournament lifecycle — from player registration to live bracket progression and champion tracking.

## 📋 Overview

UFEL was built to digitize and automate the process of running community eFootball tournaments, replacing manual bracket tracking (spreadsheets, Telegram group chats) with a centralized, real-time web platform.

## ✨ Features

- **Tournament bracket system** — automated single-elimination bracket generation and progression (Round of 16 → Quarterfinals → Semifinals → Final)
- **Live match results** — real-time score tracking and automatic advancement of winners
- **Player profiles** — custom avatars, usernames, and match history
- **Champions leaderboard** — historical ranking of top players by number of tournament wins
- **Filtering system** — filter matches by player or match status (completed / upcoming)
- **Multi-language support** — Uzbek and Russian localization
- **Admin panel** — Django admin interface for tournament organizers to manage brackets, players, and results
- **Mobile companion app** — Flutter app (currently in App Store review) for on-the-go access

## 🛠️ Tech Stack

**Backend:**
- Python
- Django
- SQLite / PostgreSQL (production)
- Django ORM

**Frontend:**
- HTML, CSS, JavaScript
- Django Templates

**Mobile:**
- Flutter (companion app, in progress)

**Deployment:**
- Procfile-based deployment (Heroku-compatible)

## 🚀 Setup & Installation

```bash
# Clone the repository
git clone https://github.com/Fazik0105/ufel.git
cd ufel

# Install dependencies
pip install -r requirements.txt

# Local settings (DJANGO_DEBUG=1); production sets DJANGO_SECRET_KEY and keeps DEBUG off
cp .env.example .env

# Run migrations
python manage.py migrate

# Start the development server
python manage.py runserver
```

The app will be available at `http://127.0.0.1:8000/`

## 📱 Screenshots

*(Add screenshots of the bracket view, champions page, and admin panel here)*

## 🔗 Links

- **Live Platform:** [ufel.uz](https://ufel.uz)
- **Telegram Community:** [@ufel_uz](https://t.me/ufel_uz)
- **Instagram:** [@ufel.uz](https://www.instagram.com/ufel.uz)

## 👨‍💻 Developer

Built and maintained by [Fazliddin G.](https://github.com/Fazik0105) — Full-Stack Developer specializing in Django REST Framework (backend) and Flutter (mobile).

## 📄 License

This project is proprietary software developed for UFEL.