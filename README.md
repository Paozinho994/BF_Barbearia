# 💈 BF Barbearia — Smart Scheduling & Autonomous Spot-Recovery System

🌐 **Live Application (Production):** [https://bf-barbearia.onrender.com/](https://bf-barbearia.onrender.com/)
🌐 **Development Environment:** [https://bf-barbearia-dev.onrender.com/](https://bf-barbearia-dev.onrender.com/)

Full-stack ecosystem for **BF Barbearia**, a barbershop scheduling platform that automates appointment management, eliminates no-shows, and recovers cancelled slots in real time. By integrating directly with **Evolution API** (unofficial WhatsApp), the system achieves **zero per-message cost**, bypassing Meta's official WhatsApp Business API fees.

---

## 🚀 Core Features

### 1. Spot-Recovery Engine ("Caça-Vagas")
When a slot is freed — via customer cancellation, admin action, **or rescheduling** — a background engine wakes up:

* Scans `agendamentos` chronologically for clients booked in the same time slot on future dates.
* Sends sequential, time-limited (30-minute) WhatsApp invitations to the best candidates.
* Uses a stateful cascade (`ativo` → `em_proposta` → `vaga_reservada` → `ativo` / `recusado_ciclo` / `cancelado`) to walk the queue autonomously on rejection or timeout.
* Rescheduling creates a "ghost" cancelled record for the freed slot, so the engine treats it exactly like a cancellation.

### 2. Anti-Overbooking (Concurrency Control)
* A **partial unique index** (`uq_slot_ocupado`) on `(data, hora, barbeiro)` guarantees at the database level that no two occupying statuses (`ativo`, `em_proposta`, `vaga_reservada`) share a slot — race conditions are impossible even under concurrent writes.
* During "SIM" confirmation, the target row is locked with SQLAlchemy's `.with_for_update()` inside the transaction.

### 3. Passwordless Tokenized Self-Service
* No logins for customers: cancellations, reschedules and status checks run through cryptographically secure URL tokens (`secrets.token_urlsafe(16)`).
* Immune to sequential-ID scraping; privacy-first by design.

### 4. Smart Calendar & Load Balancing
* **Time-gated guard**: rejects past dates and closed days (Sundays) using `Europe/Lisbon` timezone.
* **Workload balancer**: the "Any Barber (Fastest)" option distributes appointments evenly across available barbers.

### 5. Admin Panel
* Session-authenticated dashboard (`/admin`) with today's agenda, manual walk-in booking, one-click Caça-Vagas trigger, and a recovered-revenue report.

---

## 🛠️ Tech Stack

* **Backend**: Python 3.12, Flask (Application Factory pattern), Flask-SQLAlchemy, Flask-WTF (CSRF)
* **Database**: PostgreSQL on Render — `bf_barbearia_1rs3` (production), `bf_barbearia_dev` (development); SQLite fallback for local tests
* **Scheduler**: APScheduler `BackgroundScheduler` (daily 08:00 reminders + Caça-Vagas timeouts)
* **Messaging**: Evolution API v2 (Node.js/Express) via REST — WhatsApp Web protocol
* **Frontend**: HTML5, CSS3, Vanilla JS (Fetch API)
* **Tests**: pytest suite covering services, routes and the Caça-Vagas engine

---

## 🏗️ Architecture

Two runtimes, one database:

1. **Flask app** (gunicorn on Render): HTTP routing, business logic, Jinja2 templates, PostgreSQL persistence.
2. **Evolution API** (Node.js, port 8080): WhatsApp socket management, message delivery, webhook emission.

In production both run on Render; the Flask webhook endpoint `/webhook/confirmar-antecipacao` receives SIM/NÃO replies forwarded by Evolution API, authenticated via `WEBHOOK_TOKEN` query param + `hmac.compare_digest`.

---

## 🔧 Local Development Setup

### Prerequisites
* Python 3.12+ (venv recommended)
* Node.js 20+ (only for Evolution API)
* PostgreSQL (local or Render) — or rely on the SQLite fallback
* ngrok (for WhatsApp webhook tunneling in dev)

### 1. Flask Backend
```bash
git clone https://github.com/Paozinho994/BF_Barbearia.git
cd BF_Barbearia
git checkout dev

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Environment Variables
Create `.env` in the project root:

```env
# Flask Core
FLASK_SECRET_KEY=your_secure_session_key_here
FLASK_DEBUG=1

# Database (Render Postgres — dev uses bf_barbearia_dev, prod uses bf_barbearia_1rs3)
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Evolution API (WhatsApp gateway)
EVOLUTION_API_URL=https://your-static-domain.ngrok-free.dev
EVOLUTION_API_KEY=your_evolution_api_key

# Webhook security (must match the token configured in Evolution API)
WEBHOOK_TOKEN=your_secure_random_token

# Public base URL used in WhatsApp links (cancel/reschedule)
URL_PUBLICO_SaaS=https://bf-barbearia-dev.onrender.com
```

> **Note:** `DATABASE_URL` is the only database variable the app reads. If unset, it falls back to `sqlite:///bf_barbearia_fallback.db` — fine for quick local runs, but data is ephemeral on Render (container filesystem).

### 3. Run
```bash
flask run            # or: python app.py
```
The app creates all tables automatically on startup (`db.create_all()`).

### 4. Evolution API (separate repo/folder)
```bash
cd ~/evolution-api
npm install
npx prisma db generate
npx prisma db push --schema ./prisma/postgresql-schema.prisma   # shares the same Postgres instance
npm run dev:server    # listens on :8080
```

### 5. ngrok Tunnel (dev only)
```bash
ngrok http 8080       # with a reserved static domain configured in ngrok.yml
```
Point `EVOLUTION_API_URL` and the Evolution API webhook settings to the static ngrok domain so WhatsApp replies reach your local Flask via the tunnel.

### 6. Tests
```bash
pytest -q
```
Tests run against a temporary SQLite DB with WhatsApp calls mocked — no external services needed.

---

## 🚀 Deployment (Render)

| Service | Branch | Database | URL |
|---|---|---|---|
| `BF_Barbearia` (main) | `main` | `bf_barbearia_1rs3` | bf-barbearia.onrender.com |
| `BF_Barbearia-Dev` | `dev` | `bf_barbearia_dev` | bf-barbearia-dev.onrender.com |

* Push to `dev` → auto-deploys to the dev service; merge `dev` → `main` for production.
* Both services share the same Render Postgres instance (`dpg-...-a`) but use **separate databases** — test data never touches production.
* `Procfile`: `web: gunicorn app:app`

> ⚠️ **Render free tier spins down after ~15 min of inactivity.** APScheduler jobs (Caça-Vagas timeouts, 08:00 reminders) are in-memory and are lost on sleep/restart. Keep this in mind when testing time-based flows.

---

## 🔐 Security Measures

* **CSRF**: Global protection via Flask-WTF; the webhook endpoint is explicitly exempted (`csrf.exempt` on the view function).
* **Webhook auth**: `WEBHOOK_TOKEN` validated with `hmac.compare_digest` (timing-attack safe).
* **Session cookies**: `HttpOnly`, `Secure`, `SameSite=Lax`.
* **Tokens**: `secrets.token_urlsafe(16)` for all customer-facing links; `unique=True` + `nullable=False` at DB level.
* **Race safety**: partial unique index + `with_for_update()` on confirmation.
* **Input escaping**: all user data rendered through auto-escaped Jinja2 templates.

---

## 📄 License

MIT License.