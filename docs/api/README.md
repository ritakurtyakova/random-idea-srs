# Random Idea SRS API Documentation

Документация API-контракта проекта **Random Idea SRS — генератор случайных идей** для лабораторной работы №6.

## Mock Server URL

`https://YOUR-MOCK-ID.mock.pstmn.io`

> Замените адрес выше на URL Mock Server, который Postman выдал при создании сервера. Тот же адрес необходимо указать в переменной `base_url` окружения **Random Idea SRS - Local**.

## Endpoints

### Authentication

Авторизация для описанных запросов не требуется. Отдельный endpoint авторизации в данном API-контракте не предусмотрен.

### Genres

- `GET /genres` — получить список доступных жанров.

### Ideas

- `POST /ideas/generate` — сгенерировать идею (сюжет, персонажа или локацию).
- `GET /ideas/history?limit=30` — получить историю генераций с ограничением количества записей.
- `DELETE /ideas/history` — очистить историю генераций.

### Favorites

- `GET /favorites` — получить список избранных идей.
- `POST /favorites` — добавить идею в избранное.
- `DELETE /favorites/{{favorite_id}}` — удалить идею из избранного по идентификатору.

### Settings

- `GET /settings` — получить текущие настройки генератора.
- `PATCH /settings` — частично обновить настройки генератора.

## Examples

Примеры ниже соответствуют сохранённым Examples в коллекции Postman. Для запросов с несколькими примерами ответа можно явно выбрать нужный пример с помощью заголовка `x-mock-response-name`.

### Get Genres

- **Name:** `Success - genres`
- **URL:** `{{base_url}}/genres`

### Generate Idea

- **Name:** `Success - plot generated`
- **URL:** `{{base_url}}/ideas/generate`
- **Method:** `POST`
- **Body:** `raw` → `JSON`

Пример тела запроса:

```json
{
  "contentType": "plot",
  "genre": "fantasy",
  "race": "human",
  "gender": "any",
  "seed": "lab6-demo",
  "absurdity": 35
}
```

Чтобы получить успешный пример ответа, добавьте заголовок:

```text
x-mock-response-name: Success - plot generated
```

### Generate Idea — Error

- **Name:** `Error - invalid settings`
- **URL:** `{{base_url}}/ideas/generate`
- **Expected status:** `400 Bad Request`

Для этого сценария в коллекции сохранён запрос с некорректным значением `contentType`.

### Get Generation History

- **Name:** `Success - history list`
- **URL:** `{{base_url}}/ideas/history?limit=30`

### Clear Generation History

- **Name:** `Success - history cleared`
- **URL:** `{{base_url}}/ideas/history`

### Get Favorites

- **Name:** `Success - favorites list`
- **URL:** `{{base_url}}/favorites`

### Add Favorite

- **Name:** `Success - favorite added`
- **URL:** `{{base_url}}/favorites`

Дополнительный сохранённый пример ошибки: `Error - duplicate favorite` (`409 Conflict`).

### Delete Favorite

- **Name:** `Success - favorite deleted`
- **URL:** `{{base_url}}/favorites/{{favorite_id}}`

Дополнительный сохранённый пример ошибки: `Error - favorite not found` (`404 Not Found`).

### Get Settings

- **Name:** `Success - current settings`
- **URL:** `{{base_url}}/settings`

### Update Settings

- **Name:** `Success - settings updated`
- **URL:** `{{base_url}}/settings`

Дополнительный сохранённый пример ошибки: `Error - invalid genre` (`400 Bad Request`).

## Импорт файлов Postman

Экспортированные JSON-файлы находятся в этом каталоге:

- `Random-Idea-SRS.postman_collection.json` — коллекция запросов, тестов и Examples.
- `Random-Idea-SRS-Local.postman_environment.json` — окружение с переменными `base_url`, `idea_id` и `favorite_id`.

В Postman выберите **Import** и импортируйте оба JSON-файла. Затем откройте окружение **Random Idea SRS - Local** и установите действительный URL Mock Server в переменную `base_url).

## Создание Mock Server и запуск проверок

1. Импортируйте коллекцию и окружение из JSON-файлов этого каталога.
2. В Postman откройте коллекцию **Random Idea SRS API** и выберите создание Mock Server.
3. Скопируйте выданный Postman URL и укажите его в переменной окружения `base_url`.
4. Выберите окружение **Random Idea SRS - Local**.
5. Откройте запрос и нажмите **Send**. Для POST-запросов с JSON-телом проверьте, что выбрано **Body → raw → JSON**.
6. Результаты автоматических проверок смотрите во вкладке **Test Results**. Для запуска набора запросов используйте **Run** (Collection Runner).

Если запрос имеет несколько Examples, Mock Server может вернуть не тот пример, который нужен для конкретного теста. Для выбора успешного примера добавьте request header `x-mock-response-name` со значением, равным точному имени Example, например `Success - plot generated`.

## Проверки в коллекции

Скрипты Postman проверяют HTTP-статусы, JSON-формат ответов, наличие обязательных полей, допустимые значения настроек, структуру истории и избранного, а также время ответа. Для успешного сценария `POST /ideas/generate` ожидается статус `201 Created` и прохождение пяти проверок.

## Ограничения Mock Server

Исходное приложение Random Idea SRS работает в браузере и хранит пользовательские данные в `localStorage`; отдельный REST backend в проекте не реализован. Postman Mock Server возвращает заранее сохранённые статические Examples. Он позволяет демонстрировать API-контракт и проверять запросы, ответы и тестовые утверждения, но не выполняет настоящую генерацию идей и не сохраняет изменения между запросами как реальный backend.

