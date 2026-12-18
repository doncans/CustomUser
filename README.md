# Django Custom User

A Django project that replaces the default username-based user with a custom user model that signs in by **email address**.

## Highlights

- Custom `User` model built on `AbstractBaseUser`, with email as the unique login field
- Extra profile fields (name, mobile number) stored on the user itself
- `registration` app as the home for sign-up and account views

## Project layout

```
CustumUser/      Django project settings, URLs and WSGI entry point
registration/    Custom user model and registration app
manage.py
```

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
export DJANGO_SECRET_KEY="choose-a-long-random-value"
python manage.py migrate
python manage.py runserver
```

Settings read `DJANGO_SECRET_KEY` and `DJANGO_DEBUG` from the environment, so no secrets live in the code.

## Tech

Python · Django
