Нужны Node.js LTS, npm и Docker Compose v2. Команды выполняются в Bash. Корень репозитория — каталог с этим файлом и папкой project/

Первый блок выполнить из корня репозитория:

```bash
cd project
npm ci --include=dev
for service in user blog comment notify api-gateway; do
  cp --update=none "apps/$service/.env.example" "apps/$service/.env"
done
```

Все дальнейшие команды первого терминала выполнять из project/

Шаблоны подходят для локального запуска. JWT_SECRET должен совпадать у всех пяти приложений. JWT_REFRESH_SECRET в User должен отличаться от него. Настройки находятся в project/apps/<service>/.env

В первом терминале запустить базы, RabbitMQ и SMTP, затем применить миграцию. Если нужно заменить прежнюю историю миграций текущей init, в блоке ниже вместо `npx nx run blog:db-deploy` выполнить `npx nx run blog:db-reset`. Сброс удаляет структуру и данные.

```bash
for service in notify user blog comment; do
  docker compose --project-directory "apps/$service" up -d --wait
done
npx nx run blog:db-deploy
```

В первом терминале запустить приложения и дождаться сообщений о запуске всех пяти. Оставить этот терминал работать:

```bash
npx nx run-many -t serve --parallel=5 --inspect=false
```

Для создания демонстрационных пользователей и публикаций следующий блок выполнить во втором терминале из корня репозитория:

```bash
cd project
npx nx run blog:db-fill
```

Адреса по умолчанию: Gateway — http://localhost:3004/api, Swagger — http://localhost:3004/api/docs. Swagger отдельных сервисов доступен по /api/docs на портах 3000 (User), 3001 (Blog), 3002 (Comment), 3003 (Notify).

После db-fill для входа использовать SEED_AUTHOR_EMAIL или SEED_READER_EMAIL и SEED_PASSWORD из project/apps/blog/.env. В Swagger Gateway выполнить POST /api/auth/login и вставить значение accessToken в Authorize без префикса Bearer. Рассылка запускается через POST /api/notifications/send в том же Swagger с этой авторизацией.

Письма: http://localhost:8080. RabbitMQ: http://localhost:15672. PgAdmin: http://localhost:8082; адрес сервера PostgreSQL в PgAdmin — postgres, порт — 5432. Реквизиты PostgreSQL и PgAdmin находятся в project/apps/blog/.env, RabbitMQ — в project/apps/notify/.env.

Для остановки приложений нажать Ctrl+C в первом терминале, где работает serve. В этом же терминале, оставаясь в project/, остановить контейнеры:

```bash
for service in user blog comment notify; do
  docker compose --project-directory "apps/$service" down
done
```
