# Архитектура системы (HLD)

Назад к [Home](Home).

![HLD ЮУрГУ.Пары](https://www.plantuml.com/plantuml/svg/ZLLTRnjL47tVNp7AKofQfoW2f3wWVfGsbQeguC0BHkZ6lh6NhE-kTk-sL0Z9SLILoYWXm3kWlgF4yJP9uu-_SFSly4iuCzTnDY8FF4JnxfqvTywPCxDtCwjIctUZm8OsqkJ-Tc_BdllDlQsvFznXsIi7z4_lTreBsvrRJ_Lp7T53dOLj4mJPTcWIbQekDUDk4XjjRDs-14QgcrQPTgGh8IszfVB8FegDVQQwckwbeOegvrb7jU8NeMdJbegoQgQ9MphJ2Nryk_8oLMPx_Z9GJHkdjEJ-AllbhXkvmatA_XAfZ3ARjr3L8k8Nd8xTgPkuqt87qJqGxBjfsPDerUg6eDMCuhn5IniwqcrSjKG_14HVNppI_TZIlVKdtt26RQia37vSvBXV0LsKF_45hg1o1myzDvJR1dEWs4IXqRKip_9QcZVCCbU1o1b7kKEVUaFWEOPJlanisDLVn9knHJmOJ3dALoviZdryDpOXY79AfPA2Atc5I8zzZimthcWOl2dSYQyGYWtAL-JU0ng5k3DQhg_EYrXbWjm4MlfglKxB3-Fcjaxf0VSyqpT4kkT9vjazQuVc-uRPU5g_IS0wyX8pF33T38zJznuyJmNRS7I0l4GrjrLRSnCl9IDtvAP8FlJA0VsHoYoqRnX6GiY16nDY2tS4Whke_l0chNIqYcn7yD4TdwZ2c9k7n7bD7hfyxKwHTUg9ZqMXaMH2QcI2E9Bz7FXcqd-xLUutp7gaNhv8CIAMFg3xMkKstCgZUfmdWWRFPZgTOvtxD95YY5QW0aBnJ6CaLPopWxa9NgCOME4y-yzgon1SB5hcuJmqTpTfVzlAkmdXR7fTqNkU9dJF4q2tb5MRAaC7rkFCjbDT__mfompGy_9dt0bmwMJ11a9lZw78BivdvU0c0ayOjjn70FJ0CJ-FKMYVvUM02R9bv81q9Y_9lIjtyOmJt34G7xKsBytsEBHh-QRllJ2NQaugnZzhcDn4IcUTbIIDlyFM4LAfJcBEyG1qhsd3s6GDy-39oeE74j6KePrl1xfrwrC_oNJdYX6m-Rmr9Y8nQWvaHLn9MCdHsGosmnwr_3zFeAKE0X-0KEzoX5QTIijh6nlhzHk1FqIOcFKY1VQJXFALcwAGVR598HCbrGozILZiW6EH0-sGSjqo-R_juA0HthzcrhE5vz5dkQFAMkOIT80mM509lCqba5SNukG4q1CK3zn3tZpqeLJ9rw6GeN-_GrnIrLQxLJZcTjLpTDLou5IrqpLAkRCWyBDKnVGy1M_YgSl_FIyu9C9mustXboKz8__zm4tz2bf5cUiccK6MHGDUE_AseDNR17cdif3Ur5RA7GZenx5INU7U2HXo0JlVeYDfvgmQdQqYUh7aFT-2Fgaiz22OVnskMFBnPniN2nC2Od_YFlWUkH_DcGO1ZvCaDPbVacSTGjUw2j_AfhXLjZ-kxujWVOW9Ph9WUmov-0xuBSAT6iamdxFt_8AgrzUaEvgTR-CknLky2uYgtmDOpOiuH8Kd-1jAf_fGH8nnlFY1IyK7Cppkkp6wjNSd86-ACSlZHPo8eg29EKVg0Q10mcyy24ULnbzknHe37VWF6HzNkdXXD5ycbtovG54MfeKDLGkqQH6J3UxYLzwD_WK0)

Исходник схемы: [`docs/architecture/hld.puml`](https://github.com/unlaesh/project/blob/main/docs/architecture/hld.puml).

## Компоненты

- **Nginx** — принимает HTTPS-соединения (TLS), передаёт вебхук Telegram в сервис бота.
- **Сервис бота (FastAPI + aiogram)** — принимает обновления от Telegram, обрабатывает команды, отдаёт `/health` для мониторинга.
- **Парсер расписания** — по расписанию загружает расписание с online.susu.ru и сохраняет в базу.
- **Планировщик уведомлений** — раз в минуту находит пары, начинающиеся через N минут, и отправляет напоминания.
- **PostgreSQL** — единственное хранилище данных; сервисы обмениваются данными только через базу.
- **Резервное копирование** — ежедневный дамп базы во внешнее хранилище.
- **GitHub Actions** — тесты, сборка образов и деплой на сервер при push в `main`.

Требования к компонентам — на страницах [Requirements](Requirements) и [Non-Functional-Requirements](Non-Functional-Requirements).