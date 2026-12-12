# Денис Артемьев · Go Backend Developer

Пишу backend на Go: проектирую HTTP API по OpenAPI, работаю с PostgreSQL и Redis. В проектах уделяю внимание транзакциям, параллельной обработке запросов и наблюдаемости.

**Ищу стажировку или junior-позицию в Go backend.**

[Telegram @redukeee](https://t.me/redukeee) · [Проекты](#проекты) · [Стек](#стек)

[![Trip Service: OpenAPI, HTTP-сервис на Go и Chi, PostgreSQL и OpenTelemetry](assets/go-backend.svg)](https://github.com/redukeee-hse/trip-service)

## Проекты

### Trip Service · API сервиса поездок

Учебный микросервис создаёт и завершает поездки, сохраняет координаты и запрашивает позицию у водителей, от которых давно не было обновлений.

- **Данные.** Сервис записывает поездку и историю статусов в одной транзакции. Повторный запрос с тем же `Idempotency-Key` возвращает уже созданную поездку.
- **Конкурентность.** Частичный уникальный индекс PostgreSQL не даёт создать две активные поездки для одного водителя. Фоновый опрос использует очередь с дедупликацией и фиксированный пул воркеров.
- **Эксплуатация.** Логи, метрики и трейсы через `slog` и OpenTelemetry. Интеграционные тесты поднимают PostgreSQL через Testcontainers.

[Код и запуск](https://github.com/redukeee-hse/trip-service) · [Архитектура](https://github.com/redukeee-hse/trip-service#архитектура) · [Технические решения](https://github.com/redukeee-hse/trip-service#решения)

### NixOS + Hyprland · рабочее окружение

Конфигурация рабочего стола с Home Manager, скриптами установки и обновления и отдельными настройками для конкретной машины.

[Конфигурация и скриншоты](https://github.com/redukeee-hse/nixos-config)

## Стек

| Область | Инструменты |
| :--- | :--- |
| HTTP API | **Go**, `net/http`, Chi, OpenAPI, oapi-codegen |
| Хранение данных | PostgreSQL, pgx / pgxpool, Squirrel, goose, Redis |
| Наблюдаемость | `log/slog`, OpenTelemetry, метрики и трассировка |
| Тесты и запуск | `testing`, `httptest`, gomock, Testcontainers, Docker, Make |
