# Gestion des horaires

Application de gestion des horaires par département.

## Fonctionnalités

- Départements
- Horaires

## Technologies

Django, SQLite

## Lancer le projet en local

```bash
git clone https://github.com/YannickMagayane/memoire_dorcas.git
cd memoire_dorcas
python3 -m venv .venv && source .venv/bin/activate
pip install django  # aucune liste de dépendances dans le dépôt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Organisation du code

- `horaire/`
- `memoire/`
- `user/`

## Auteur

**Yannick Magayane**, ingénieur logiciel et data scientist à Lubumbashi (RD Congo)

- E-mail : [yannickmagayaneyannick@gmail.com](mailto:yannickmagayaneyannick@gmail.com)
- LinkedIn : [yannick-magayane](https://www.linkedin.com/in/yannick-magayane-8509ba1ab/)
- GitHub : [YannickMagayane](https://github.com/YannickMagayane)
