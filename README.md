[README.md](https://github.com/user-attachments/files/37017877/README.md)
# Gemini Vercel Proxy — strict-режим для ALL

OpenAI-совместимый прокси к Gemini API для Vercel. Предназначен для ступеней
Gemini в каскаде ALL без Happ VPN. Запрос с заголовком
`x-dsh-strict-model: 1` обслуживается строго запрошенной моделью, без
внутреннего резерва. Запросы без этого заголовка могут использовать
`FALLBACK_MODELS`.

## Состав

- `api/v1/chat/completions.js` — чат, streaming, инструменты, strict-режим;
- `api/v1/models.js` — список моделей, включая `gemini-3.5-flash-lite`;
- `api/v1/images/edits.js` — редактирование изображений;
- `vercel.json` — rewrite `/v1/*` на `/api/v1/*`, лимит функции 300 с;
- `package.json` — ESM-проект, зависимостей нет;
- `.env.example` — шаблон переменных окружения.

## Загрузка в GitHub

**Архив нельзя загружать в GitHub как один файл.** GitHub сохранит его как
обычный файл, а Vercel не распаковывает архивы и деплоит только исходники по
путям `api/...`.

1. Распаковать архив.
2. Удалить в репозитории старые файлы, но не удалять сам репозиторий и
   Vercel-проект.
3. Загрузить в корень репозитория содержимое архива с сохранением путей:
   папку `api` целиком и файлы `vercel.json`, `package.json`,
   `.env.example`, `README.md`.
   В GitHub: **Add file → Upload files**. При ручном создании файлов путь
   вводить полностью, например `api/v1/chat/completions.js`.
4. Закоммитить в `main`. При связи репозитория с Vercel начнётся deploy.
5. В Vercel нужен **Production** deployment; после успешной сборки проверить
   его на `https://gemini-vercel-proxy-dsh.vercel.app`.

Preview-адреса Vercel могут быть закрыты Vercel Authentication и для проверки
каскада не подходят.

## Переменные окружения Vercel

Обязательные:

```
GEMINI_API_KEY
PROXY_TOKEN
```

Дополнительные:

```
DEFAULT_MODEL=gemini-3.6-flash
FALLBACK_MODELS=gemini-3.5-flash
ATTEMPT_TIMEOUT_MS=120000
```

`FALLBACK_MODELS` не влияет на запросы ALL: при `x-dsh-strict-model: 1`
используется только запрошенная модель. После изменения переменных нужен
новый deployment.

## Проверка

- `GET /v1/models` должен содержать `gemini-3.6-flash`, `gemini-3.5-flash`,
  `gemini-3.5-flash-lite` и `gemini-3.1-flash-lite`;
- `POST /v1/chat/completions` с `x-dsh-strict-model: 1` и каждой из моделей
  `gemini-3.6-flash`, `gemini-3.5-flash`, `gemini-3.5-flash-lite`,
  `gemini-3.1-flash-lite` должен вернуть в `model_used` ту же модель.
