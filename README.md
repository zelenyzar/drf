# Домашняя работа

## Описание проекта

Проект на Django + DRF с асинхронными задачами через Celery:
- аутентификация по JWT (djangorestframework-simplejwt);
- разграничение прав доступа через группы;
- платежи через Stripe;
- фоновые задачи и рассылки (Celery + Redis);
- документация API (drf-yasg).

## Технологии

Python 3.13, Django, DRF, PostgreSQL, Redis, Celery, Docker, docker-compose

## Содержание

1. [Установка](#установка)
2. [Запуск проекта](#запуск-проекта)
3. [Использование](#использование)
4. [Остановка проекта](#остановка-проекта)

## Установка

1. Клонируйте репозиторий:
   `git clone https://github.com/zelenyzar/drf`
2. Перейдите в папку проекта и скопируйте файл с примером переменных окружения:
   - создайте копию файла `.env.sample` с именем `.env`;
   - заполните переменные: секретный ключ Django, параметры базы данных,
     ключи Stripe, данные почтового сервера.
3. Убедитесь, что установлены Docker и Docker Compose:
   `docker --version` и `docker compose version`

## Запуск проекта

Все сервисы (PostgreSQL, Redis, Django, Celery worker, Celery beat)
поднимаются одной командой:

`docker compose up -d --build`

При первом старте автоматически выполняются:
- миграции базы данных;
- загрузка фикстур (`fixtures/data_groups.json`).

Сервисы в проекте:

| Сервис | Назначение |
|---|---|
| `web` | Django-приложение, доступно на http://localhost:8000 |
| `db` | PostgreSQL, данные сохраняются в volume `postgres_data` |
| `redis` | Брокер сообщений для Celery, данные сохраняются в volume `redis_data` |
| `celery` | Воркер для выполнения фоновых задач |
| `celery-beat` | Планировщик периодических задач |

Полезные команды (выполняются внутри контейнера):

- `docker compose exec web python manage.py csu` — создать суперпользователя;
- `docker compose exec web python manage.py loaddata fixtures/data_groups.json` — загрузить фикстуры вручную;
- `docker compose logs web -f` — посмотреть логи приложения.

## Использование

1. Откройте в браузере http://localhost:8000/.
2. Документация API доступна по адресу http://localhost:8000/swagger/ (путь зависит от настроек `config/urls.py`).
3. Для доступа к защищённым эндпоинтам получите JWT-токен и передавайте его в заголовке запросов.

## Остановка проекта

- `docker compose down` — остановить все сервисы (данные базы и Redis сохранятся);
- `docker compose down -v` — остановить и удалить данные (база будет пустой при следующем запуске).
