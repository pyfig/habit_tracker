# Deploy `habit.xdshka.party`

## Что это

Продакшен-развертывание `habit_tracker` на отдельном субдомене `habit.xdshka.party`.

Схема:

- `Caddy` на VPS завершает TLS и reverse proxy на `127.0.0.1:3001`
- `frontend` контейнер слушает только loopback-хост VPS
- `backend` и `db` не публикуются наружу
- конфигурация хранится в `.env.production`

## DNS

В Porkbun добавить:

- `A habit -> 103.214.69.38`

## Файлы

- `docker-compose.prod.yml`
- `.env.production`

Создание `.env.production`:

```bash
cp .env.production.example .env.production
```

Потом заменить:

- `POSTGRES_PASSWORD`
- `SECRET_KEY`

## Команды на сервере

```bash
cd /srv/apps/habit_tracker
docker compose --env-file .env.production -f docker-compose.prod.yml up -d --build
docker compose --env-file .env.production -f docker-compose.prod.yml ps
docker compose --env-file .env.production -f docker-compose.prod.yml logs --tail=100
```

## Проверки

```bash
curl -I http://127.0.0.1:3001
curl -I https://habit.xdshka.party
```

Ожидаемо:

- локальный порт `3001` отвечает
- внешний `https://habit.xdshka.party` отвечает через `Caddy`

## Rollback

Если новый релиз сломан:

```bash
cd /srv/apps/habit_tracker
git log --oneline -n 5
git checkout <previous-commit>
docker compose --env-file .env.production -f docker-compose.prod.yml up -d --build
```
