# Learnly — a Udemy-style course marketplace (no auth, no payments)

A full-stack course marketplace clone: browse courses, watch lectures, track
progress, leave reviews, and publish courses as an instructor — with **no
login system and no payment/checkout flow**.

## How "no auth" and "no payments" actually work

Rather than just deleting those features, both are replaced with something
that keeps the app usable end-to-end:

- **No auth → a persona switcher.** The user menu (top-right) lists a handful
  of demo people (a few students, a few instructors). Clicking one "becomes"
  that person for the rest of the session — no password, no session tokens.
  You can also create a brand-new persona via **Become an instructor**. This
  is stored in the browser (`localStorage`) purely to remember *which* demo
  user you last picked, not for any security purpose.
- **No payments → instant enrollment.** Clicking **Enroll** immediately
  creates an enrollment row and drops the course into "My Learning." There's
  no cart, no price checkout, no card form — price is shown for realism but
  is never actually charged.

## Stack

- **Backend:** FastAPI + SQLAlchemy + SQLite (`backend/`)
- **Frontend:** React + Vite + Tailwind CSS + React Router (`frontend/`)
- Videos are public sample MP4s (Big Buck Bunny / Elephants Dream) and
  thumbnails come from picsum.photos — swap these for real media whenever
  you plug in real content.

## Project structure

```
udemy-clone/
├── backend/
│   ├── app/
│   │   ├── main.py            # FastAPI app, CORS, startup seeding
│   │   ├── models.py          # SQLAlchemy tables
│   │   ├── schemas.py         # Pydantic request/response shapes
│   │   ├── crud.py            # shared query/serialization helpers
│   │   ├── seed.py            # demo users/categories/courses
│   │   └── routers/           # users, categories, courses, enrollments, reviews
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── api/client.js       # all backend calls in one place
    │   ├── context/CurrentUserContext.jsx   # the persona switcher
    │   ├── components/         # Navbar, CourseCard, ProgressRing, ...
    │   └── pages/               # Home, CourseListing, CourseDetail,
    │                             # MyLearning, CoursePlayer,
    │                             # InstructorDashboard, CreateCourse, ...
    └── package.json
```

## Running it locally

### 1. Backend

```bash
cd backend
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn app.main:app --reload   # http://127.0.0.1:8000
```

A `udemy_clone.db` SQLite file is created automatically on first run and
seeded with demo users, categories, and 8 courses (with sections, lectures,
enrollments, and reviews already filled in) so the app doesn't look empty.
Interactive API docs live at `http://127.0.0.1:8000/docs`.

### 2. Frontend

In a second terminal:

```bash
cd frontend
npm install
npm run dev                     # http://localhost:5173
```

By default the frontend talks to `http://127.0.0.1:8000`. To point it
somewhere else, create `frontend/.env` with:

```
VITE_API_BASE=http://your-backend-host:8000
```

## Feature tour

| Area | What it does |
|---|---|
| Home | Search-first hero, category chips, trending courses |
| Explore (`/courses`) | Search, category/level filters, sorting |
| Course detail | Curriculum accordion, instructor card, reviews, instant enroll |
| My Learning | Enrolled courses with a progress ring per course |
| Course player | Video playback, lecture list, mark-complete progress tracking |
| Instructor dashboard | Your published courses, student counts, ratings |
| Create course | Publish a course with sections/lectures — goes live immediately |
| Become an instructor | Adds a new demo persona with the instructor role |

## Extending this later

If you outgrow the "no auth / no payments" scope, the seams are already
there: swap `CurrentUserContext` for a real login (e.g. JWT) and the
`user_id`/`viewer_id` params threaded through the API for a session-derived
identity; add a `Stripe`/Razorpay checkout step before the existing
`POST /api/enrollments` call fires.

---

## Deploying to Vercel

This project ships as **two separate Vercel projects** — one for the frontend
and one for the backend. The frontend is a static Vite build; the backend runs
as a Python serverless function.

### Prerequisites

1. A [Vercel](https://vercel.com) account
2. The [Vercel CLI](https://vercel.com/cli) installed globally (`npm i -g vercel`)
3. A production database for the backend (SQLite **will not work** on Vercel
   because the filesystem is ephemeral). Use [Neon](https://neon.tech),
   [Supabase](https://supabase.com), or [Railway](https://railway.app) for
   PostgreSQL.

### Step 1 — Prepare the backend

```bash
cd backend
```

1. Create a PostgreSQL database on your provider of choice and copy the
   connection string (e.g. `postgresql://user:pass@host:5432/dbname`).
2. Open `backend/.env` and set:
   ```
   CORS_ORIGINS=https://your-frontend.vercel.app
   DATABASE_URL=postgresql://user:pass@host:5432/dbname
   ```
3. Push the `backend/` folder to its own Git repository, or deploy it
   directly with the Vercel CLI:
   ```bash
   vercel --prod
   ```
4. After deployment, go to your Vercel dashboard → project → **Settings →
   Environment Variables** and add:
   - `CORS_ORIGINS` — set to `https://your-frontend.vercel.app`
   - `DATABASE_URL` — set to your PostgreSQL connection string
5. **Important:** SQLite tables are created and seeded automatically on first
   run. For PostgreSQL you need to create the tables manually. Run a one-time
   script locally pointing at the production DB:
   ```python
   # backend/seed_prod.py
   from app.database import engine, Base
   from app.seed import seed
   from app.database import SessionLocal
   Base.metadata.create_all(bind=engine)
   with SessionLocal() as db:
       seed(db)
   ```
   Or use a migration tool like Alembic.
6. Note the backend URL — something like `https://your-project.vercel.app`.

### Step 2 — Prepare the frontend

```bash
cd frontend
```

1. Open `frontend/.env` and set:
   ```
   VITE_API_BASE=https://your-backend-project.vercel.app
   ```
2. Push the `frontend/` folder to its own Git repository, or deploy with CLI:
   ```bash
   vercel --prod
   ```
3. Go to the Vercel dashboard → project → **Settings → Environment
   Variables** and add:
   - `VITE_API_BASE` — set to the backend URL from Step 1

   Vite bakes environment variables in at **build time**, so after changing
   `VITE_API_BASE` you must trigger a new deployment (or re-run `vercel --prod`).

### Step 3 — Verify

- Open the frontend URL. The app should load and all API calls (courses,
  enrollment, quizzes, etc.) should work — they'll reach the backend on
  production.
- Check the browser's Network tab: every XHR to `/api/*` should hit your
  backend URL.
- If you see CORS errors, double-check the `CORS_ORIGINS` env var on the
  backend project.

### Environment variables reference

| File | Variable | Development | Production |
|------|----------|-------------|------------|
| `frontend/.env` | `VITE_API_BASE` | `http://127.0.0.1:8000` | `https://your-backend.vercel.app` |
| `backend/.env` | `CORS_ORIGINS` | `*` | `https://your-frontend.vercel.app` |
| `backend/.env` | `DATABASE_URL` | `sqlite:///./udemy_clone.db` | Your PostgreSQL connection string |

### Running in development after deployment setup

```bash
# Terminal 1 — Backend
cd backend
uvicorn app.main:app --reload

# Terminal 2 — Frontend
cd frontend
npm run dev
```

The frontend's `.env` file controls the API base. When `VITE_API_BASE` points
to `http://127.0.0.1:8000`, everything works locally. When it points to the
Vercel backend URL, the running frontend talks to production. No code changes
needed — just update the `.env` value.
