# Timetable Manager

Timetable management app by department.

## Features

- Departments
- Timetables

## Tech stack

Django, SQLite

## Run it locally

```bash
git clone https://github.com/YannickMagayane/memoire_dorcas.git
cd memoire_dorcas
python3 -m venv .venv && source .venv/bin/activate
pip install django  # the repository has no dependency list
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Code layout

- `horaire/`
- `memoire/`
- `user/`

## Author

**Yannick Magayane**, software engineer and data scientist in Lubumbashi, DR Congo

- Email: [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn: [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub: [YannickMagayane](https://github.com/YannickMagayane)
