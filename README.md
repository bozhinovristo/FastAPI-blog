fastapi-blog
============

FastAPI-powered blog app with server-rendered pages, JSON API endpoints, JWT auth, and profile image uploads. Data is stored in a local SQLite database with async SQLAlchemy.

**Features**
- Server-rendered pages with Jinja2 templates and static assets.
- JSON API for users and posts with pagination.
- JWT-based authentication (email + password).
- Profile picture upload with image normalization and resizing.
- Seed script that creates sample users, posts, and profile images.

**Tech Stack**
- FastAPI + Starlette
- SQLAlchemy (async) + SQLite (`blog.db`)
- Pydantic + pydantic-settings
- Jinja2 templates
- Pillow for image processing

**Requirements**
- Python `>=3.14` (see `pyproject.toml`)

**Quick Start**
1. Create a virtual environment and install dependencies.
2. Set required environment variables.
3. Run the app.

```powershell
# From the repo root
python -m venv .venv
.venv\Scripts\activate
python -m pip install -e .
```

This project uses `pyproject.toml` and `uv.lock`. If you use `uv`:

```powershell
uv sync
```

**Environment Variables**
Create a `.env` file (copy from `.env.example`) with at least:

```
SECRET_KEY=your-random-secret
```

Optional settings are defined in `config.py`:
- `ALGORITHM` (default `HS256`)
- `ACCESS_TOKEN_EXPIRE_MINUTES` (default `30`)
- `MAX_UPLOAD_SIZE_BYTES` (default `5242880`)
- `POSTS_PER_PAGE` (default `10`)

**Run the App**
```powershell
uvicorn main:app --reload
```

Open:
- UI: `http://localhost:8000/`
- API docs: `http://localhost:8000/docs`

**Seed Sample Data**
The seed script clears existing data, creates sample users/posts, and uploads sample profile images.

```powershell
python populate_db.py
```
If you want an empty database, just run the app once; it will create `blog.db` and tables on startup.

**API Overview**
Auth:
- `POST /api/users` create user
- `POST /api/users/token` login (uses email in the `username` field)
- `GET /api/users/me` current user

Users:
- `GET /api/users/{user_id}`
- `PATCH /api/users/{user_id}`
- `DELETE /api/users/{user_id}`
- `PATCH /api/users/{user_id}/picture`
- `DELETE /api/users/{user_id}/picture`
- `GET /api/users/{user_id}/posts`

Posts:
- `GET /api/posts?skip=0&limit=10`
- `POST /api/posts`
- `GET /api/posts/{post_id}`
- `PUT /api/posts/{post_id}`
- `PATCH /api/posts/{post_id}`
- `DELETE /api/posts/{post_id}`

**Pages (Server-Rendered)**
- `GET /` and `GET /posts`
- `GET /posts/{post_id}`
- `GET /users/{user_id}/posts`
- `GET /login`, `GET /register`, `GET /account`

**Project Structure**
- `main.py`: app entrypoint, routes, template rendering
- `routers/`: API endpoints for users and posts
- `models.py`: SQLAlchemy models
- `schemas.py`: Pydantic schemas
- `database.py`: async DB setup
- `auth.py`: JWT + password hashing
- `image_utils.py`: profile image processing
- `templates/`: Jinja2 templates
- `static/`: CSS, JS, icons
- `media/profile_pics/`: uploaded avatars
- `populate_db.py`: seed script
- `populate_images/`: sample images used by the seed script

**Notes**
- Profile pictures are normalized to `300x300` and saved as JPEG in `media/profile_pics/`.
- The SQLite database is stored at `blog.db` and is ignored by git.
- Only the default avatar in `media/profile_pics/default.jpg` is tracked; uploaded avatars are ignored.
