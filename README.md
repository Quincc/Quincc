# Максим Головченко

**Контактная информация:**

- Email: golovchenko.work@gmail.com
- Должность: Python Backend-разработчик

## О себе

Разрабатываю бэкенд на Python. Развиваю платформу генерации контента, чат-бота и транспортную CRM. Проектирую API и фоновые задачи, разделяю приложения на самостоятельные сервисы, переношу данные между СУБД и встраиваю ИИ в рабочие сценарии.

## Навыки

- [![Python](https://img.shields.io/badge/Python-306998?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
- [![FastAPI](https://img.shields.io/badge/FastAPI-006B5F?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
- [![Flask](https://img.shields.io/badge/Flask-222222?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
- [![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)
- [![Redis](https://img.shields.io/badge/Redis-A32422?style=for-the-badge&logo=redis&logoColor=white)](https://redis.io/)
- [![Docker Compose](https://img.shields.io/badge/Docker%20Compose-126DA8?style=for-the-badge&logo=docker&logoColor=white)](https://docs.docker.com/compose/)
- [![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)](https://react.dev/)
- [![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)](https://dotnet.microsoft.com/languages/csharp)

**Языки:** Python, SQL, TypeScript, JavaScript, C#, C++ (базовый)

**Бэкенд:** FastAPI, Flask, Pydantic, SQLAlchemy, SQLModel, Alembic, REST API, вебхуки

**Данные и очереди:** PostgreSQL, SQLite, Redis Streams, Taskiq, pgvector, MySQL, Apache Airflow

**ИИ и обработка данных:** OpenRouter, OpenAI-совместимые API, LangChain, LangGraph, RAG, Whisper, pandas

**Фронтенд:** Vue 3, Node.js, React, Next.js

**Инструменты:** Docker Compose, Linux, Git, GitLab CI/CD, GitHub Actions, Nginx, systemd, uv, pytest, Ruff

**Английский:** B2

## Опыт работы

### Backend-разработчик (NDA)

01.03.2026 – н. в.

- **Платформа генерации контента**
  - Развиваю основной API на FastAPI для подготовки и публикации контента. В видеогенерации доработал сценарии, раскадровки, выбор моделей и обработку отказов провайдеров.
  - Выделил онбординг в отдельный микросервис. Переработал анкеты, голосовой ввод и оплату.
  - Перенёс Vue-интерфейс из Python-приложения в самостоятельный сервис на Node.js. Настроил его связку с API и отдельное развёртывание.
  - Поддерживаю сервис генерации документов. Доработал фоновую обработку в Taskiq и Redis, учёт токенов и стоимости, аналитику и вебхуки с результатами.
- **Чат-бот для агрономов**
  - Развиваю бэкенд бота на FastAPI. Доработал анализ фото, чтобы бот мог запросить дополнительные снимки и продолжить диалог с учётом предыдущего запроса.
  - Настроил вебхуки и команды MAX. Добавил управление получателями рассылок, статистику по получателям и восстановление прерванных отправок.
  - Доработал подписки, тарифы и лимиты. Добавил обработку вопросов, ожидающих оплаты, и защиту от повторной обработки платёжных событий.

## Образование

### **Июнь 2026** Магистратура — Инженерия данных

#### НИУ ВШЭ — Национальный исследовательский университет «Высшая школа экономики»

### **Июнь 2024** Бакалавриат — Программная инженерия

#### СПбГУТ — Санкт-Петербургский государственный университет телекоммуникаций им. проф. М. А. Бонч-Бруевича

## Проекты

### CRM транспортной компании (NDA)

Октябрь 2026 — настоящее время

CRM для диспетчеризации рейсов, учёта автопарка и отчётности.

- Перевёл Flask-бэкенд с SQLite на PostgreSQL. Подготовил перенос данных и миграции Alembic, настроил запуск в Docker Compose и покрыл API расписания интеграционными тестами.
- На React и Next.js обновил оформление рабочих экранов CRM, карточки транспорта и компоненты документов.
- В расписании рейсов добавил фильтры с сохранением представлений, поиск дублей, копирование рейсов и предупреждения при назначении транспорта и водителей.
- Собрал рабочий раздел механика с реестром машин, месячными итогами расходов, учётом документов и оснащения.
- Встроил ИИ-помощника в расписание. Добавил голосовые команды, поиск рейсов по естественному запросу и отмену действий. Для назначений предусмотрел подтверждение.
- Добавил подготовку отчётов через ИИ с выгрузкой в Excel. Настроил проверку прав на источники данных в персональном ИИ-чате.

- [ML Metadata Service](https://github.com/Quincc/ML_Metadata_Service) — Python, FastAPI, PostgreSQL, SQLAlchemy, Alembic. Хранит метаданные датасетов и экспериментов, показывает связи от источника данных до модели.
- [Mapping Service](https://github.com/Quincc/Mapping_Service) — Python, FastAPI, pandas. Нормализует CSV, XLSX и JSON по заданной схеме, проверяет качество данных и отправляет результат во внешний API.
- [CableSpanCalc](https://github.com/Quincc/CableSpanCalc) — Python, Kivy, FastAPI, Matplotlib. Рассчитывает нагрузки на опоры при подвесе кабеля и строит график пролёта.
