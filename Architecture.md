# Целевая архитектура системы (HLD)

Назад к [Home](Home).

Схема описывает запланированную архитектуру учебного проекта. В `main` реализованы HTTP-каркас FastAPI с `/health` и компонент меню на aiogram; транспорт Telegram, пользовательские сценарии и остальные инфраструктурные компоненты предстоит разработать.

![HLD ЮУрГУ.Пары](https://www.plantuml.com/plantuml/svg/ZLLTRnjL47tVNp7AKofQfoW2f3wWVfGsbQeguC0BHkZ6lh6NhE-kTk-sL0Z9SLILoYWXm3kWlgF4yJP9uu-_SFSly4iuCzTnDY8FF4JnxfqvTywPCxDtCwjIctUZm8OsqkJ-Tc_BdllDlQsvFznXsIi7z4_lTreBsvrRJ_Lp7T53dOLj4mJPTcWIbQekDUDk4XjjRDs-14QgcrQPTgGh8IszfVB8FegDVQQwckwbeOegvrb7jU8NeMdJbegoQgQ9MphJ2Nryk_8oLMPx_Z9GJHkdjEJ-AllbhXkvmatA_XAfZ3ARjr3L8k8Nd8xTgPkuqt87qJqGxBjfsPDerUg6eDMCuhn5IniwqcrSjKG_14HVNppI_TZIlVKdtt26RQia37vSvBXV0LsKF_45hg1o1myzDvJR1dEWs4IXqRKip_9QcZVCCbU1o1b7kKEVUaFWEOPJlanisDLVn9knHJmOJ3dALoviZdryDpOXY79AfPA2Atc5I8zzZimthcWOl2dSYQyGYWtAL-JU0ng5k3DQhg_EYrXbWjm4MlfglKxB3-Fcjaxf0VSyqpT4kkT9vjazQuVc-uRPU5g_IS0wyX8pF33T38zJznuyJmNRS7I0l4GrjrLRSnCl9IDtvAP8FlJA0VsHoYoqRnX6GiY16nDY2tS4Whke_l0chNIqYcn7yD4TdwZ2c9k7n7bD7hfyxKwHTUg9ZqMXaMH2QcI2E9Bz7FXcqd-xLUutp7gaNhv8CIAMFg3xMkKstCgZUfmdWWRFPZgTOvtxD95YY5QW0aBnJ6CaLPopWxa9NgCOME4y-yzgon1SB5hcuJmqTpTfVzlAkmdXR7fTqNkU9dJF4q2tb5MRAaC7rkFCjbDT__mfompGy_9dt0bmwMJ11a9lZw78BivdvU0c0ayOjjn70FJ0CJ-FKMYVvUM02R9bv81q9Y_9lIjtyOmJt34G7xKsBytsEBHh-QRllJ2NQaugnZzhcDn4IcUTbIIDlyFM4LAfJcBEyG1qhsd3s6GDy-39oeE74j6KePrl1xfrwrC_oNJdYX6m-Rmr9Y8nQWvaHLn9MCdHsGosmnwr_3zFeAKE0X-0KEzoX5QTIijh6nlhzHk1FqIOcFKY1VQJXFALcwAGVR598HCbrGozILZiW6EH0-sGSjqo-R_juA0HthzcrhE5vz5dkQFAMkOIT80mM509lCqba5SNukG4q1CK3zn3tZpqeLJ9rw6GeN-_GrnIrLQxLJZcTjLpTDLou5IrqpLAkRCWyBDKnVGy1M_YgSl_FIyu9C9mustXboKz8__zm4tz2bf5cUiccK6MHGDUE_AseDNR17cdif3Ur5RA7GZenx5INU7U2HXo0JlVeYDfvgmQdQqYUh7aFT-2Fgaiz22OVnskMFBnPniN2nC2Od_YFlWUkH_DcGO1ZvCaDPbVacSTGjUw2j_AfhXLjZ-kxujWVOW9Ph9WUmov-0xuBSAT6iamdxFt_8AgrzUaEvgTR-CknLky2uYgtmDOpOiuH8Kd-1jAf_fGH8nnlFY1IyK7Cppkkp6wjNSd86-ACSlZHPo8eg29EKVg0Q10mcyy24ULnbzknHe37VWF6HzNkdXXD5ycbtovG54MfeKDLGkqQH6J3UxYLzwD_WK0)

Исходник схемы: [`docs/architecture/hld.puml`](https://github.com/unlaesh/project/blob/main/docs/architecture/hld.puml).

## Текущее состояние реализации

| Область | Состояние основного кода после PR #63, коммит `2b3354e` |
| --- | --- |
| HTTP-сервис | Реализованы FastAPI, запуск Uvicorn и настройки `PARY_*` |
| `/health` | Возвращает статус и версию; проверяет живость процесса, без проверки БД |
| Проверки | Полный набор — 52 теста, включая два теста `/health` и 22 теста навигации |
| CI | GitHub Actions выполняет Ruff, проверку форматирования и Pytest при push в любую ветку и pull request в `main`; проверки PR #63 успешно пройдены |
| Telegram | Реализован компонент меню на aiogram; транспорт, вебхук и обработчики пользовательских сценариев ещё не подключены |
| Парсер, БД и уведомления | Прикладные модули пока не реализованы; исследование источника не является работающим парсером |
| Развёртывание и эксплуатация | Dockerfile, Docker Compose и конфигурация Alembic пока пусты; сборка, деплой, мониторинг и резервное копирование не реализованы в репозитории |

Сборка и автоматический деплой относятся к WBS 2.3.3; сканирование секретов и проверка миграций в CI — к WBS 2.3.2. Наличие этих компонентов на схеме не означает, что они уже развёрнуты.

Компонент навигации включает клавиатуры, передачу кнопок подключённым обработчикам и возврат в меню с очисткой FSM. Он включён в `main` через [PR #63](https://github.com/unlaesh/project/pull/63) после одобрения [ay1nesk](https://github.com/ay1nesk) и успешного CI. Изолированные тесты маршрутизации не подтверждают работу живого Telegram-бота. Результаты реализации приведены в [отчёте пункта 12](https://github.com/unlaesh/project/blob/main/docs/implementation-step12.md); сравнение часов там является учебной моделью, а не фактическим замером.

## Планируемые компоненты

- **Nginx** — принимает HTTPS-соединения (TLS), передаёт вебхук Telegram в сервис бота.
- **Сервис бота (FastAPI + aiogram)** — принимает обновления от Telegram, обрабатывает команды, отдаёт `/health` для мониторинга.
- **Парсер расписания** — отдельный процесс, который выполняет плановые обновления и обрабатывает очередь внеплановых загрузок из PostgreSQL, получает общедоступное расписание ЮУрГУ и сохраняет его в базу. Исследованный кандидат — `new.susu.ru`; получение полного четырёхнедельного горизонта остаётся зависимостью SRC-4W, см. [Feature-Parser](Feature-Parser). Ранее указанный на HLD `online.susu.ru` не считается подтверждённым источником без авторизации.
- **Планировщик уведомлений** — раз в минуту находит пары, начинающиеся через N минут, и отправляет напоминания.
- **PostgreSQL** — единственное хранилище данных; сервисы обмениваются данными только через базу.
- **Резервное копирование** — ежедневный дамп базы во внешнее хранилище.
- **GitHub Actions** — существующие проверки CI; в дальнейшем сборка образов и деплой на сервер при push в `main`.

В целевой архитектуре сервисы обмениваются данными через PostgreSQL; брокер сообщений не предусмотрен. Внеплановые задания на обновление сохраняются в базе и обрабатываются парсером независимо от обработки команд бота.

Ограничение «не чаще одного раза в час на группу» на схеме относится к обычным плановым и внеплановым обновлениям. При временных сбоях допускаются до трёх повторных попыток по UC-07 — это исключение из часового ограничения (см. [Feature-Parser](Feature-Parser) и NFR-3).

Текущий `/health` проверяет живость HTTP-процесса. Успешный ответ сам по себе не подтверждает работоспособность PostgreSQL или Telegram.

Требования к компонентам — на страницах [Requirements](Requirements) и [Non-Functional-Requirements](Non-Functional-Requirements); план реализации — на странице [WBS](WBS).
