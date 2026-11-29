# Offline-First Web Messenger

Веб-мессенджер для приватного и группового общения в реальном времени прямо в браузере, без установки отдельного приложения. Спроектирован с поддержкой работы при нестабильной сети: сообщения сохраняются локально, отправляются идемпотентно без дублей и синхронизируются при восстановлении соединения.

- **Демо:** [messenger1-g19r.onrender.com](https://messenger1-g19r.onrender.com/) *(бесплатный тариф Render — при простое первый запуск может занять 30–50 секунд)*
- **Инфраструктура:** фронтенд и бэкенд упакованы в Docker и развёрнуты на Render, база данных — PostgreSQL (Neon), медиафайлы — Yandex Object Storage (S3)
- **CI/CD:** автоматический деплой на Render запускается только после успешного прохождения тестов в GitHub Actions

## Возможности MVP

- Регистрация, авторизация, выход из аккаунта, подтверждение почты и восстановление пароля по ссылке из письма
- Управление профилем и поиск пользователей
- Личные диалоги и групповые беседы
- Отправка и получение сообщений в реальном времени (SignalR / WSS)
- **Offline-First:** локальное хранилище (RxDB / IndexedDB), идемпотентная доставка без дублей и дельта-синхронизация пропущенных сообщений после переподключения
- История переписки с курсорной пагинацией (ULID), удаление сообщений и диалогов
- Фото и голосовые сообщения (S3-совместимое хранилище)
- Ответы, пересылка, закрепление, реакции, статус «прочитано» и индикатор «в сети»

## Технологии

| Слой | Стек |
|------|------|
| Backend | C#, .NET 10, ASP.NET Core, SignalR (WSS), REST API, EF Core + Dapper |
| Frontend | React, TypeScript, RxDB (IndexedDB) |
| Данные | PostgreSQL (ULID), S3-совместимое хранилище (Yandex Object Storage) |
| Инфраструктура и тесты | Docker, GitHub Actions, xUnit, Testcontainers, Vitest |

## Структура репозитория

```text
offline-first-messenger/
├── backend/
│   ├── Messenger.sln
│   ├── src/Messenger.Api/       # REST API + SignalR Hub
│   └── tests/Messenger.Tests/   # unit и интеграционные тесты бэкенда
├── Frontend/                    # React + TS, тесты фронтенда (Vitest)
├── Infrastructure/
│   └── docker-compose.yml       # PostgreSQL для локальной разработки
├── Dockerfile
├── .env.example
├── API.md                       # контракт REST и SignalR
├── DOCUMENTATION.md             # подробная документация
└── README.md
```

## Быстрый старт

### Требования

- .NET SDK 10
- Node.js 20+ и npm
- Docker (для PostgreSQL и интеграционных тестов)

### 1. Запуск инфраструктуры

```bash
docker compose -f Infrastructure/docker-compose.yml up -d
```

Поднимается только PostgreSQL. Файловое хранилище локально не запускается: без переменных `Storage__*` загрузка аватарок, обоев, фото и голосовых отвечает `503`, остальной функционал работает штатно.

### 2. Backend

```bash
cd backend
dotnet restore
dotnet run --project src/Messenger.Api
```

API слушает `http://localhost:5080`, Swagger — `http://localhost:5080/swagger`, SignalR Hub — `/hubs/chat`.  
В режиме Development схема БД создаётся автоматически.

### 3. Frontend

```bash
cd Frontend
npm install
npm run dev
```

### Тесты

```bash
# Backend (для интеграционных тестов нужен запущенный Docker)
cd backend && dotnet test

# Frontend
cd Frontend && npm test
```

## Конфигурация

Секреты (строка подключения к БД, ключи хранилища, JWT-секрет) задаются через переменные окружения или локальный `.env`, который **не коммитится** в репозиторий. Шаблон — в `.env.example`.

Имена переменных используют формат ASP.NET Core (`__` обозначает вложенность):

| Переменная | Назначение |
|------------|------------|
| `ConnectionStrings__Postgres` | Строка подключения к PostgreSQL |
| `Jwt__Key` | Секрет подписи JWT (не короче 32 символов) |
| `Cors__Origins__0` | Разрешённый origin фронтенда (прод: `https://messenger1-g19r.onrender.com`) |
| `App__PublicBaseUrl` | Адрес сайта для ссылок в письмах (прод: `https://messenger1-g19r.onrender.com`) |
| `Resend__ApiKey`, `Resend__From` | Отправка писем через Resend (HTTPS). `From` — адрес на подтверждённом домене, например `no-reply@fozu-dev.site` |
| `Smtp__Host`, `Smtp__Port`, `Smtp__User`, `Smtp__Password`, `Smtp__From` | Альтернатива: свой SMTP (порт 587). На бесплатном Render SMTP-порты закрыты |
| `Storage__Endpoint`, `Storage__Region`, `Storage__Bucket`, `Storage__AccessKey`, `Storage__SecretKey` | Файловое хранилище (прод: Yandex Object Storage). Без них файловые эндпоинты отвечают `503` |
| `Auth__RequireConfirmedEmail` | `true` — вход только с подтверждённой почтой (по умолчанию `false`) |

Если не задан ни `Resend__ApiKey`, ни `Smtp__Host`, в Development письма выводятся в лог, а в Production не отправляются.

### Продакшен (Render)

Сервис развёрнут по адресу [https://messenger1-g19r.onrender.com](https://messenger1-g19r.onrender.com). Переменные окружения задаются в разделе Environment на Render. Письма отправляются через Resend с домена `fozu-dev.site`; подробности настройки описаны в [DOCUMENTATION.md](DOCUMENTATION.md) (раздел «Письма в продакшене»).

## Документация

Подробное описание архитектуры, API, моделей данных, протоколов, безопасности, тестирования и статуса реализации — в [DOCUMENTATION.md](DOCUMENTATION.md).
