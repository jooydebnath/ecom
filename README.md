# Ecom — Django E-commerce Project

A Django e-commerce project (`ecom` project) with templates, a `frontend/` folder for front-end assets, and a local SQLite database.

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static/front-end assets

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
ecom/        Project settings and root URLs
frontend/    Front-end assets/code
templates/   Page templates
db.sqlite3   Local SQLite database
manage.py    Django CLI entrypoint
```

## License

Personal project — all rights reserved.
