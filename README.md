# Welcome to Django! Recipebox
Django is the most popular Python web framework for making user-facing applications. This is an a new application using DJango that serves recipes from different authors.


### Completed by
Kash Farhadi

## Run it

Set `DJANGO_SECRET_KEY` before running Django. The command below generates a
local key for this shell session. A new key invalidates existing signed sessions.
For deployment, supply a separate, persistent random key from your secret
manager. Use the same key across workers and never reuse a key from Git history.
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
export DJANGO_SECRET_KEY="$(pipenv run python -c 'import secrets; print(secrets.token_urlsafe(64))')"
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser
pipenv run python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin page: http://127.0.0.1:8000/admin/). For local use only: `DEBUG` is on and the secret key is in the repository.

- Run `migrate` to create a local `db.sqlite3` from the migrations.
- Log in at `/login/`. Add authors in the admin page (`/admin/`), because submitting `/addauthor/` raises an error (an old bug, not fixed here).
