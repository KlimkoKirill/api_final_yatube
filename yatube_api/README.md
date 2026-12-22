# API для Yatube

REST API для социальной сети Yatube: посты, сообщества, комментарии и подписки.
Аутентификация по JWT-токенам.

## Установка

```bash
git clone <адрес вашего репозитория>
cd api-final-yatube-ad
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
cd yatube_api
python manage.py migrate
python manage.py runserver
```

Документация: http://127.0.0.1:8000/redoc/

## Примеры запросов

Получить токен:

    POST /api/v1/jwt/create/
    {"username": "user", "password": "pass"}

Список постов (первые 10):

    GET /api/v1/posts/?limit=10&offset=0

Подписаться на автора:

    POST /api/v1/follow/
    Authorization: Bearer <токен>
    {"following": "author_username"}
