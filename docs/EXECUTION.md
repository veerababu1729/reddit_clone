# Execution Log:
Core principle followed: One step at a time.

This file has what we did step by step.

## Step 1 - User Personas

We made the user personas and stories  for our Reddit clone.

Files: `docs/user-personas.md`  `docs/user-stories.md`

---

## Step 2 - Setting up Django App

We created the Django project and app.

What we did:

- Made a virtual environment (`venv`)
- Installed Django 6.1.4 inside it
- Created the project `reddit_clone` with `django-admin startproject reddit_clone .`
- Created the app `core` with `python manage.py startapp core`
- Added `core` to `INSTALLED_APPS` in `settings.py`
- Added a `.gitignore` file

Files made:

- `manage.py`
- `reddit_clone/` (project: settings.py, urls.py, wsgi.py, asgi.py)
- `core/` (app: models.py, views.py, admin.py, migrations/)
- `venv/` (virtual environment, not committed)
- `.gitignore`

---

## Step 3 - Deploying to render:
 
Deployed this initial django app to render so that we deploy everytime after each commit and push.