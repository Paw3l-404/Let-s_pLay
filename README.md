# Let's Play

Map-based web app for finding people to do activities together across Poland.

Pin an activity on the map (volleyball, cycling, football, running, and more), set skill level and price, chat with the organizer, rate organizers after events, and get AI-assisted scam checks on listings.

> Status: early development / MVP in progress

---

## Vision

**Main screen:** interactive map of Poland with activity pins.

Users can:
- browse and filter activities by category, level, price, date, and distance
- create an account and save preferred filters
- add a new activity with a map pin
- message the organizer in a 1:1 chat tied to the listing
- rate organizers after an activity
- trust listings more thanks to AI moderation against scam/spam

---

## Planned MVP features

- [x] Project bootstrap & documentation
- [ ] Authentication and user profiles
- [ ] Activity listings with geo coordinates
- [ ] Poland map view with clustered pins (Leaflet + OpenStreetMap)
- [ ] Filters + saved user filter preferences
- [ ] 1:1 chat with organizer
- [ ] AI moderation pipeline for new/updated listings
- [ ] Organizer ratings and basic reputation
- [ ] Public production deploy

### Later
- Join button + participant list
- Group chat for an activity
- Push/email notifications
- Payments in-app
- Native mobile apps

---

## Tech stack (planned)

| Layer | Choice |
|---|---|
| Backend | Python, FastAPI |
| Database | PostgreSQL |
| Maps | Leaflet.js + OpenStreetMap |
| Frontend | Jinja templates + HTMX + Tailwind CSS (simple start) |
| Chat | WebSocket or short polling (MVP) |
| AI moderation | External LLM API + hard rules |
| Hosting | Render / Railway / Fly.io |

---

## Project structure

```text
lets-play/
├── app/                 # Application code (FastAPI)
├── docs/                # Product & technical notes
├── .gitignore
├── LICENSE
└── README.md
```

The application package will grow as the MVP is implemented (`api`, `models`, `services`, `templates`, `static`).

---

## Getting started (local)

> Exact run commands will be added after the FastAPI scaffold is in place.

### Prerequisites
- Python 3.12+
- Git
- PostgreSQL (local or hosted, e.g. Neon/Supabase) — later stage

### Setup (placeholder)

```bash
git clone https://github.com/<your-username>/lets-play.git
cd lets-play
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate

pip install -r requirements.txt
cp .env.example .env
uvicorn app.main:app --reload
```

---

## Environment variables

Create `.env` from `.env.example` (file will be added with the scaffold). Typical keys:

- `DATABASE_URL`
- `SECRET_KEY`
- `AI_API_KEY`
- `ENVIRONMENT=development`

Never commit real secrets.

---

## Product notes

- Home view is a **map of Poland**, not a city-only feed.
- Growth can still be local (city by city), while the product looks nationwide.
- Use marker clustering and a “Near me” action so an empty/sparse map still feels usable.
- Start with a focused set of activity categories (about 6–8), then expand.

More detail: [`docs/product-brief.md`](docs/product-brief.md)

---

## Contributing

This is currently a solo portfolio/product project. If that changes:

1. Fork the repo
2. Create a feature branch (`feature/short-name`)
3. Open a pull request with a clear description

### Commit style
Use short, imperative messages focused on why:

- `add activity map pins with clustering`
- `fix chat thread creation for listings`
- `block scam-like listings in moderation pipeline`

---

## License

MIT — see [`LICENSE`](LICENSE)

---

## Author

Built as an end-to-end product for real users and as a portfolio project.
