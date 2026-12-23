# Welcome to Django! Recipebox
Django is the most popular Python web framework for making user-facing applications. This is an a new application using DJango that serves recipes from different authors.


### Completed by
Kash Farhadi

## Run it
Needs Python 3.13 and [Pipenv](https://pipenv.pypa.io/).

```sh
pipenv sync --dev
pipenv run python manage.py migrate
pipenv run python manage.py createsuperuser
pipenv run python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin page: http://127.0.0.1:8000/admin/). For local use only: `DEBUG` is on and the secret key is in the repository.

- `db.sqlite3` is committed with sample data. `migrate` and anything you add are written to that file; `git restore db.sqlite3` undoes it.
- Log in at `/login/`. Add authors in the admin page (`/admin/`), because submitting `/addauthor/` raises an error (an old bug, not fixed here).
