# Структурная декомпозиция работ (WBS)

> Это план работ, а не отчёт о выполнении. Наличие пункта в WBS не означает готовность функции; фактический статус — на странице [Home](Home).

Назад к [Home](Home).

Декомпозиция построена по комбинированному основанию:

- **уровень 1** — этапы проекта и релизы (управление, инфраструктура, MVP и последующие версии);
- **уровень 2** — функции системы из [Requirements](Requirements) или элементы архитектуры из [Architecture](Architecture);
- **уровень 3** — конкретные работы с описанным результатом и проверяемыми критериями, которые можно оформить задачами в GitHub Projects. Технические задачи подбираются под итерации; ограниченные повторяющиеся управленческие пакеты могут охватывать несколько итераций.

Обязательный [календарь пункта 10](https://github.com/unlaesh/project/blob/main/docs/calendar-step10.md) на 12.11–15.12.2026 включает MVP, организационные работы, материалы сдачи и ранние части проверок 6.3.1–6.3.3: 296,82 чел.-ч. Последующие функции и поздние части проверок — ещё 152 чел.-ч — сохраняются в бэклоге без назначенного срока. Это уточнение календарного объёма по [Concept](Concept), а не удаление элементов WBS или их критериев. Три вспомогательные строки Phase в Roadmap отображают части существующих работ и не создают новых конечных элементов. Майлстоуны текущего календаря — «MVP: фундамент», «MVP: функции», «MVP: выпуск и сдача»; исходная продуктовая декомпозиция ниже сохраняется.

Повторяющиеся пакеты имеют фиксированный объём в новом плане: **1.3.1 — пять итераций и 35 человеко-часов**, **1.3.2 — три контрольные проверки и 4 человеко-часа**. Число событий, их длительность, участники и границы учёта заданы в [Development](Development). Значения получены из принятых плановых нормативов и не являются отчётом о проведённых мероприятиях. Нумерация и состав конечных элементов WBS сохраняются.

Номер ветки задаёт структуру работ, а не обязательную дату их выполнения. В частности, задача 6.3.3 проводится поэтапно: проверка регистрации UC-01 — до MVP, проверка заметок UC-08 — перед релизом 1.1. Требование «не менее четырёх из пяти» оценивается отдельно по каждому сценарию. Соответствующие проверки совместимости также выполняются по мере готовности функций, а полный набор — после готовности функций релиза 1.2, перед его выпуском.

## Схема

[![WBS ЮУрГУ.Пары](https://www.plantuml.com/plantuml/svg/bPZVRbD74CRl_HHx2SYGs2QqHGX14r6G04KAXMidFarSd3YAZKfR8SK9AKLfIVcZ5hMbj8IxgiZv4-B4nf5uWZslq2Vf_3JiyN1qeeggBVRkVD_Ep7upi-PSerbUQ7ursN0tFft8dMaqlwv5PtFoVQnQdbuepxflSyvTgCyrhvPd8tT-eLgklLkOg7uJkK9HlitLAn5syi-LyktgxAtP6zLASyOLYyCikl5ofLATctQdvDiT-Uzq9PflpXmPFgeWmpOo-8uZRh9UgxmFAYWeq-XExipGkm1opMfJjYGcvm_YHT_tEtu_Nl9jz_Pl_ygloz9Zltx2F_VjU35UVTlDvOwvZ0rPFdR65KuulmwFR_jDtnMkDxxZTzwdxljUxfXQO_yKc_WxiMlp_tXDDiCk-t_u0rbj-NRWwZZV5qkuzyLFMToMBti6LXJOhtBE6ypyWTBcNRmSjmZDRyhd7_q-5dZZEn0PV4dmVmfo1_juqVbT0NM4RacM5baMs2OUoTfglEAm4wSMOGonuSHptrM_sGAXCOX9i272b_4oiU0c16BLZN-0MQBbVF5a8y29X1J4BKq1sHTOnr1oy3Dnyku7qXeAIG2A8DKRPCftnN3B-KttMRLvyTQa6r-eVnbDDHiXs5AISOZxd2HeJTmcIOk_nriJF9Y2Uihz6TzyH_EiUe15_iManm6aUh1do8ePBeWn7_S9qucE-exFnaJFxBcOwxk737pFS9RG9tj-2mentHFn2VfU_31U2X76zpqkjxK6yECd2NY5HPLyl8p73dDKT9Tl6aUyFDZNNAeadfjwoHOFTbW-4W6sD4Pei1Ix7UnHIZlJaoCNBuyTDKJu_9VOaMFnSqFEserNoNgYSMEjMMd9iLqkpphdmlLeKGk7ncfh6BUI1XA2BbBfuY4PUMsbehk4EbQVkXajkD7wx7oz4PazmLuVdyZZBjKiuBoxEbsTkvrtrovF64Dn_7mjcfsiJZdkWkAv5yf2qqKlsCBbf1K11JXwQMXqBE5IxVusQ0eGedN4mWfvY5S7zffYlv_H3aWQjqD50gSzQSFKqW6Kyipl6UOIWjEJkJuK8s7HfFQnrDeve8G5bWCbY2lNnpKuZKIxU8lZCczCR8Cnvh_8-XPt9VB7kyISBxeZ2mS6LSn0qSOMaHfzw9233HlfJFXAf5DGAu0GV99AHvt6QtR--1w5juis4jCzGtRIjEfGvXIsdBbCKDm76wIOOIVVNrD9sbHpogCIZblAeMM45Dh9GKbfIs0FyMcJ5YmXB9EEq-v2kT4yFtw9l9IhTHuL1WhxOtoalkaDJiE97pZSeB6nV01Ll6A0cgakTSLnWY0yuTdMKUQ6Pg9ohJaJmWZ3RyjtJAyr6b3n3_4UQk8hkT7Bpxwie7tDVZjbf3OdGyyJcXvfEro70L2053_bz6s9QcqmSDHhOrkqWqOiKSaRB2agZSyy8K2KWaC8H-pwfai83LLc3y3_buX3Az0X8b2OXXX7nEQ5TePq1z1Im3cEq-9CK0NgEzrPo7eeMHlhYBuxKjqZzLgGwU0-7pq-N73_BZvsVFh840G1g2-0784Why7LuRVELLhAMNVIWcHsGlr4hwD7MwCNSGQM1FGaJ1ODNXyOvY6cTbY-4CiDU2M4jc5avW7DwDa1ha-mVl00E2dKkdcOlDuqbGPNCXbVvWhDKvRMobL9bALXHrg2Si1oujCm4-AxRCKjsGox6dgV2MiRL4QY5A2bepL0m7cL2IvbF0raD-MkOIAeHq6LgGD90Qja0if1GAKiqQQuIzaIjPVQILsSmNw0NZ_EE_xuH2Ktaf9S4ScH0U7Hfu3c8OW2XBuuspYeSPfqZuGN5U_T-04NdLId5hIEgS7G9nUqP4EWGs0fao8zWdQogM3A-lKGtoULcG5oNm6eCIJUwfLAHWMeprQ0o5Yo0Aq-RiLEpDVej8OABtuUJBhKWrVBoSn6zTFWI_f8eaHHXBiMrIBcMjvHqWWX4TM-cPY6WRwoddMZZYfAvPHrPf-2_rUws6HBrrmtRjd-C98jMOHP60xzj53C9u8Fln-tFQQl2LdrUogbtvAsJ2nx22FCtwnXmOyoPYDpdO5ZcX_CuKr7MXXS6QoWD3x1150X8x3mSzvnpyaDkajZ1YS96RhLY1OQ-CRBeDamkoLsvolbPkJOhjMdWviayfz38masUFMx-8JlwZDnR3aaGJ1C9AQJthG1Ga-6Tmbcy6vYR1raPLM-GG9D6sFReWqjySn4jNb7D5z4KMMoF7KpX5JAIk4pUHoy20pXXwzv3VFRKvsJexCL6y3PwWjFm2wsz1GUWSbb6J3klKAFekuEvXnr_D1JpqLp5Vaxhly0)](https://www.plantuml.com/plantuml/svg/bPZVRbD74CRl_HHx2SYGs2QqHGX14r6G04KAXMidFarSd3YAZKfR8SK9AKLfIVcZ5hMbj8IxgiZv4-B4nf5uWZslq2Vf_3JiyN1qeeggBVRkVD_Ep7upi-PSerbUQ7ursN0tFft8dMaqlwv5PtFoVQnQdbuepxflSyvTgCyrhvPd8tT-eLgklLkOg7uJkK9HlitLAn5syi-LyktgxAtP6zLASyOLYyCikl5ofLATctQdvDiT-Uzq9PflpXmPFgeWmpOo-8uZRh9UgxmFAYWeq-XExipGkm1opMfJjYGcvm_YHT_tEtu_Nl9jz_Pl_ygloz9Zltx2F_VjU35UVTlDvOwvZ0rPFdR65KuulmwFR_jDtnMkDxxZTzwdxljUxfXQO_yKc_WxiMlp_tXDDiCk-t_u0rbj-NRWwZZV5qkuzyLFMToMBti6LXJOhtBE6ypyWTBcNRmSjmZDRyhd7_q-5dZZEn0PV4dmVmfo1_juqVbT0NM4RacM5baMs2OUoTfglEAm4wSMOGonuSHptrM_sGAXCOX9i272b_4oiU0c16BLZN-0MQBbVF5a8y29X1J4BKq1sHTOnr1oy3Dnyku7qXeAIG2A8DKRPCftnN3B-KttMRLvyTQa6r-eVnbDDHiXs5AISOZxd2HeJTmcIOk_nriJF9Y2Uihz6TzyH_EiUe15_iManm6aUh1do8ePBeWn7_S9qucE-exFnaJFxBcOwxk737pFS9RG9tj-2mentHFn2VfU_31U2X76zpqkjxK6yECd2NY5HPLyl8p73dDKT9Tl6aUyFDZNNAeadfjwoHOFTbW-4W6sD4Pei1Ix7UnHIZlJaoCNBuyTDKJu_9VOaMFnSqFEserNoNgYSMEjMMd9iLqkpphdmlLeKGk7ncfh6BUI1XA2BbBfuY4PUMsbehk4EbQVkXajkD7wx7oz4PazmLuVdyZZBjKiuBoxEbsTkvrtrovF64Dn_7mjcfsiJZdkWkAv5yf2qqKlsCBbf1K11JXwQMXqBE5IxVusQ0eGedN4mWfvY5S7zffYlv_H3aWQjqD50gSzQSFKqW6Kyipl6UOIWjEJkJuK8s7HfFQnrDeve8G5bWCbY2lNnpKuZKIxU8lZCczCR8Cnvh_8-XPt9VB7kyISBxeZ2mS6LSn0qSOMaHfzw9233HlfJFXAf5DGAu0GV99AHvt6QtR--1w5juis4jCzGtRIjEfGvXIsdBbCKDm76wIOOIVVNrD9sbHpogCIZblAeMM45Dh9GKbfIs0FyMcJ5YmXB9EEq-v2kT4yFtw9l9IhTHuL1WhxOtoalkaDJiE97pZSeB6nV01Ll6A0cgakTSLnWY0yuTdMKUQ6Pg9ohJaJmWZ3RyjtJAyr6b3n3_4UQk8hkT7Bpxwie7tDVZjbf3OdGyyJcXvfEro70L2053_bz6s9QcqmSDHhOrkqWqOiKSaRB2agZSyy8K2KWaC8H-pwfai83LLc3y3_buX3Az0X8b2OXXX7nEQ5TePq1z1Im3cEq-9CK0NgEzrPo7eeMHlhYBuxKjqZzLgGwU0-7pq-N73_BZvsVFh840G1g2-0784Why7LuRVELLhAMNVIWcHsGlr4hwD7MwCNSGQM1FGaJ1ODNXyOvY6cTbY-4CiDU2M4jc5avW7DwDa1ha-mVl00E2dKkdcOlDuqbGPNCXbVvWhDKvRMobL9bALXHrg2Si1oujCm4-AxRCKjsGox6dgV2MiRL4QY5A2bepL0m7cL2IvbF0raD-MkOIAeHq6LgGD90Qja0if1GAKiqQQuIzaIjPVQILsSmNw0NZ_EE_xuH2Ktaf9S4ScH0U7Hfu3c8OW2XBuuspYeSPfqZuGN5U_T-04NdLId5hIEgS7G9nUqP4EWGs0fao8zWdQogM3A-lKGtoULcG5oNm6eCIJUwfLAHWMeprQ0o5Yo0Aq-RiLEpDVej8OABtuUJBhKWrVBoSn6zTFWI_f8eaHHXBiMrIBcMjvHqWWX4TM-cPY6WRwoddMZZYfAvPHrPf-2_rUws6HBrrmtRjd-C98jMOHP60xzj53C9u8Fln-tFQQl2LdrUogbtvAsJ2nx22FCtwnXmOyoPYDpdO5ZcX_CuKr7MXXS6QoWD3x1150X8x3mSzvnpyaDkajZ1YS96RhLY1OQ-CRBeDamkoLsvolbPkJOhjMdWviayfz38masUFMx-8JlwZDnR3aaGJ1C9AQJthG1Ga-6Tmbcy6vYR1raPLM-GG9D6sFReWqjySn4jNb7D5z4KMMoF7KpX5JAIk4pUHoy20pXXwzv3VFRKvsJexCL6y3PwWjFm2wsz1GUWSbb6J3klKAFekuEvXnr_D1JpqLp5Vaxhly0)

Схема открывается в полном размере по клику. Исходник: [`docs/architecture/wbs.puml`](https://github.com/unlaesh/project/blob/main/docs/architecture/wbs.puml).

## Дерево работ

- **1. Управление проектом**
  - **1.1. Инициация**
    - 1.1.1. Описание и оценка идей ([Ideas](Ideas), [Evaluation](Evaluation))
    - 1.1.2. Концепция, устав, классификация и экономика ([Concept](Concept))
    - 1.1.3. Реестр заинтересованных сторон ([Stakeholders](Stakeholders))
  - **1.2. Планирование**
    - 1.2.1. Функциональные требования и пользовательские сценарии ([Requirements](Requirements))
    - 1.2.2. Нефункциональные требования ([Non-Functional-Requirements](Non-Functional-Requirements))
    - 1.2.3. WBS и бэклог задач в GitHub Projects
  - **1.3. Контроль и завершение**
    - 1.3.1. Недельные итерации: планирование, демонстрация результата
    - 1.3.2. Контроль сроков по контрольным точкам устава
    - 1.3.3. Итоговый отчёт и защита проекта

- **2. Архитектура и инфраструктура**
  - **2.1. Проектирование**
    - 2.1.1. Высокоуровневая архитектура (HLD)
    - 2.1.2. Схема базы данных: пользователи, группы, занятия, заметки, настройки, журналы
    - 2.1.3. Исследование страницы расписания ЮУрГУ: формат, доступность без авторизации
  - **2.2. Окружение**
    - 2.2.1. Docker Compose: сервис бота, парсер, планировщик, PostgreSQL
    - 2.2.2. VPS, домен, Nginx и TLS-сертификат
    - 2.2.3. Alembic и начальная миграция базы данных
  - **2.3. CI/CD**
    - 2.3.1. GitHub Actions: линтер и автотесты при каждом push
    - 2.3.2. Проверки в CI: сканирование секретов, применение миграций к пустой базе
    - 2.3.3. Автоматический деплой на сервер при push в `main`

- **3. MVP**
  - **3.1. Парсер расписания** ([Feature-Parser](Feature-Parser))
    - 3.1.1. Загрузка списка групп
    - 3.1.2. Загрузка и разбор расписания группы на четыре недели
    - 3.1.3. Сохранение в базу с выявлением добавленных, изменённых и удалённых пар
    - 3.1.4. Плановый запуск, повторные попытки при недоступности сайта, журнал обновлений
  - **3.2. Основа бота**
    - 3.2.1. Приём вебхука: FastAPI и aiogram
    - 3.2.2. Главное меню на кнопках
    - 3.2.3. Служебный адрес `/health`
  - **3.3. Регистрация** ([Feature-Registration](Feature-Registration))
    - 3.3.1. Команда `/start` и поиск группы по названию
    - 3.3.2. Смена группы в настройках
  - **3.4. Просмотр расписания** ([Feature-Schedule](Feature-Schedule))
    - 3.4.1. Расписание на сегодня и завтра
    - 3.4.2. Расписание на неделю с навигацией
    - 3.4.3. Расписание на произвольную дату
    - 3.4.4. Формат вывода: выделение текущей пары, дата последнего обновления
  - **3.5. Тестирование и релиз MVP**
    - 3.5.1. Автотесты парсера на сохранённых HTML-страницах
    - 3.5.2. Ручная проверка сценариев UC-01 – UC-07
    - 3.5.3. Релиз на одногруппников и сбор обратной связи

- **4. Релиз 1.1 — заметки к парам** ([Feature-Notes](Feature-Notes))
  - **4.1. Данные и логика**
    - 4.1.1. Таблица заметок и миграция
    - 4.1.2. Пометка заметок отменённых пар
    - 4.1.3. Автоудаление заметок прошедших пар через 30 дней
  - **4.2. Интерфейс**
    - 4.2.1. Добавление заметки к паре
    - 4.2.2. Список заметок, редактирование и удаление
    - 4.2.3. Вывод заметки под парой в расписании
  - **4.3. Тестирование**
    - 4.3.1. Автотесты логики заметок
    - 4.3.2. Ручная проверка сценариев UC-08, UC-09

- **5. Релиз 1.2 — уведомления** ([Feature-Notifications](Feature-Notifications))
  - **5.1. Настройки**
    - 5.1.1. Включение уведомлений и выбор интервала
    - 5.1.2. Отключение и изменение интервала
  - **5.2. Планировщик уведомлений**
    - 5.2.1. Выбор пар, начинающихся через заданный интервал, с учётом часового пояса
    - 5.2.2. Журнал отправленных уведомлений, защита от повторной отправки
    - 5.2.3. Отправка с соблюдением лимитов Telegram, обработка блокировки бота
    - 5.2.4. Уведомления об изменениях в расписании
  - **5.3. Тестирование**
    - 5.3.1. Автотесты выбора пар для уведомлений
    - 5.3.2. Ручная проверка сценариев UC-10 – UC-12, замер задержки отправки

- **6. Релиз 1.3 — администрирование и эксплуатация**
  - **6.1. Панель администратора** ([Feature-Admin](Feature-Admin))
    - 6.1.1. Проверка прав по списку Telegram ID
    - 6.1.2. Команды `/users` и `/stats`
    - 6.1.3. Команды `/update` и `/log`
  - **6.2. Эксплуатация**
    - 6.2.1. Внешний мониторинг доступности
    - 6.2.2. Ежедневное резервное копирование во внешнее хранилище, пробное восстановление
    - 6.2.3. Команды `/help` и `/feedback`
  - **6.3. Проверка нефункциональных требований**
    - 6.3.1. Нагрузочное тестирование
    - 6.3.2. Проверка на клиентах Telegram (Android, iOS, десктоп, Web)
    - 6.3.3. Юзабилити-тестирование на пяти пользователях

## Проверка черновика

Черновик WBS был сгенерирован с помощью LLM и проверен по трём критериям.

**Дублирующиеся задачи** — объединены:

- «Разработка парсера» и «Интеграция с сайтом ЮУрГУ» описывали одну работу → объединены в 3.1.
- «Настройка базы данных» и «Миграции Alembic» → объединены в 2.2.3.
- Отдельная фаза «Тестирование» дублировала тесты внутри релизов → тестирование оставлено в каждом релизе (3.5, 4.3, 5.3, 6.3), чтобы релиз считался завершённым только после проверки.

**Пропущенные работы** — добавлены после сверки с требованиями:

- просмотр расписания на произвольную дату (FR-5) и смена группы (FR-2);
- показ даты последнего обновления при недоступности сайта (FR-8);
- ручной запуск обновления администратором (FR-17);
- исследование страницы расписания (2.1.3) — без него оценка сроков парсера ненадёжна;
- работы для нефункциональных требований: `/health`, мониторинг, резервное копирование, `/feedback`, сканирование секретов, нагрузочное тестирование.

**Полнота декомпозиции** — ветки «Панель администратора» и «CI/CD» в черновике не были разложены дальше второго уровня; доведены до третьего.

## Покрытие функциональных требований

| Требование | Работа в WBS |
|---|---|
| FR-1 | 3.3.1 |
| FR-2 | 3.3.2 |
| FR-3 | 3.4.1, 3.4.2 |
| FR-4 | 3.4.4 |
| FR-5 | 3.4.3 |
| FR-6 | 3.1.1 – 3.1.3 |
| FR-7 | 3.1.3, 3.4.1 |
| FR-8 | 3.1.4, 3.4.4 |
| FR-9 | 4.2.1 |
| FR-10 | 4.2.3 |
| FR-11 | 4.2.2 |
| FR-12 | 5.1.1 |
| FR-13 | 5.2.1 – 5.2.3 |
| FR-14 | 5.1.2 |
| FR-15 | 6.1.2 |
| FR-16 | 6.1.2 |
| FR-17 | 6.1.3 |
