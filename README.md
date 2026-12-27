# Social Media API

REST API for a social network: profiles, follows, posts, comments, likes and scheduled publishing.

## Features

- Registration, JWT login and logout with token blacklisting
- Profiles with search, follow and unfollow, lists of followers and following
- Posts with images and hashtags, filtered by author, hashtag or text
- Feed with posts from people you follow, and a list of posts you liked
- Comments and likes, one like per user enforced in the database
- Scheduled posts, published by a Celery Beat task that runs every minute
- Only the author or staff can edit or delete a post or comment
- Rate limits, Swagger and ReDoc documentation

## Tech stack

Python 3.12 · Django 6 · Django REST Framework · PostgreSQL 16 · Celery · Redis · Simple JWT · drf-spectacular · Docker Compose

## Run with Docker

```bash
git clone https://github.com/AdekWhat1/Social-Media-API.git
cd Social-Media-API
```

Create a `.env` file:

```env
SECRET_KEY=replace-with-a-long-random-string
POSTGRES_DB=social_media_api
POSTGRES_USER=social_media_user
POSTGRES_PASSWORD=social_media_password
```

Start the API, PostgreSQL, Redis, the Celery worker and Celery Beat:

```bash
docker compose up --build -d
docker compose exec web python manage.py createsuperuser
```

Migrations run on start.

| Page | URL |
| --- | --- |
| Swagger | http://localhost:8000/api/doc/swagger/ |
| ReDoc | http://localhost:8000/api/doc/redoc/ |
| Admin | http://localhost:8000/admin/ |

## API

| Endpoint | Description |
| --- | --- |
| `/api/user/register/`, `/api/user/token/`, `/api/user/logout/` | Account and tokens |
| `/api/user/users/`, `/api/user/users/me/` | Profiles |
| `/api/user/users/{id}/follow/`, `/unfollow/`, `/followers/`, `/following/` | Follows |
| `/api/post/posts/` | Posts |
| `/api/post/posts/feed/`, `/api/post/posts/liked/` | Feed and liked posts |
| `/api/post/posts/{id}/like/`, `/unlike/`, `/upload-image/` | Actions on a post |
| `/api/post/comments/`, `/api/post/hashtags/` | Comments and hashtags |

Send the access token in the header: `Authorization: Bearer <token>`.

## Tests

```bash
docker compose exec web python manage.py test
```
