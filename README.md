# API для Yatube

REST API для социальной сети Yatube: публикации, сообщества, комментарии и подписки на авторов.
Аутентификация по JWT-токенам. Анонимным пользователям доступно только чтение,
изменять и удалять можно только свой контент.

## Установка

    git clone <адрес вашего репозитория>
    cd api-final-yatube-ad
    python -m venv venv
    source venv/bin/activate
    pip install -r requirements.txt
    cd yatube_api
    python manage.py migrate
    python manage.py runserver

Документация API (Redoc): http://127.0.0.1:8000/redoc/

## Примеры запросов

Получить JWT-токен:

    POST /api/v1/jwt/create/
    {"username": "user", "password": "pass"}

Список публикаций с пагинацией:

    GET /api/v1/posts/?limit=10&offset=0

Создать публикацию:

    POST /api/v1/posts/
    Authorization: Bearer <токен>
    {"text": "Мой первый пост"}

Подписаться на автора:

    POST /api/v1/follow/
    Authorization: Bearer <токен>
    {"following": "author_username"}

Поиск по своим подпискам:

    GET /api/v1/follow/?search=author_username
