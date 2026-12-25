# Citadel — AI-Powered ER Management System

A full-stack web application that uses AI to help tackle the emergency room wait-time crisis: patient intake and check-in, AI-assisted triage, live queue management and predicted wait times, across patient, staff and administrator workflows.

## Highlights

- **AI-assisted triage** — patient symptoms are categorized with the Google Gemini API through a Python AI layer (`backend/ai/triage_processor.py`)
- **Privacy-first design** — patient personal information is sanitized before any data is sent to the AI service
- **Wait-time prediction** — a scikit-learn regression model predicts ER wait times from triage severity and current queue conditions
- **Role-based access control** — separate patient, staff and administrator workflows, enforced by auth middleware (`requireRole`)
- **Live queue management** — real-time queue position, staff triage dashboard with AI suggestions and analytics charts, admin dashboards and PDF status reports

## Tech Stack

PHP, MySQL, Python, scikit-learn, Google Gemini API, HTML/CSS

## Getting Started

Dependencies:

```bash
pip install scikit-learn google-genai python-dotenv
```

Configuration:

- `config/config.php` — Python path, database credentials, Google Maps API key
- `backend/ai/get_wait_time.php` — Python path
- `backend/ai/.env` — Gemini API key

Run:

1. Train the wait-time model: from the `ai` folder, run `python train_regression.py`
2. Serve the project with WAMP (or any PHP/MySQL stack) and import `citadel.sql` for mock data

## Project Structure

```text
project/
├── public/          # User-visible pages (landing, login, signup)
│   ├── admin/       # Admin dashboard, hospital management, approvals
│   ├── staff/       # Triage dashboard with AI suggestions and charts
│   └── patient/     # Patient dashboard and intake/check-in form
├── backend/
│   ├── ai/          # Python AI layer: triage processor, wait-time predictor, training
│   ├── auth/        # Login/signup processing
│   ├── patient/     # Check-in creation (PII sanitization), queue and waitlist
│   ├── staff/       # Waitlist updates, triage queues, analytics
│   ├── admin/       # Hospital and account administration
│   └── export/      # PDF status report generation
└── config/          # App configuration and session/auth middleware
```

## Team Project

Built as a team project (July–August 2026). This repository is my copy for portfolio purposes.
