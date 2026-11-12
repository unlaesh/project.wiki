# Оценка трудоёмкости и календарный план

[Главная](Home) · [GitHub Project](https://github.com/users/unlaesh/projects/1) · [Roadmap](https://github.com/users/unlaesh/projects/1/views/4) · [Текущий спринт](https://github.com/users/unlaesh/projects/1/views/8)

## Метод оценки

Для индивидуального учебного проекта вместо командного Planning Poker применена относительная экспертная оценка: эталон — [#28 «Смена учебной группы»](https://github.com/unlaesh/project/issues/28), **4 чел.-ч**, остальные задачи сопоставлены с ним по объёму, проверкам и неопределённости. Для MVP выполнен PERT: `E = (O + 4M + P) / 6`, `σ = (P − O) / 6`; в поле Estimate записано E с округлением до двух знаков.

Оценены 58 карточек WBS, покрывающих 59 конечных элементов; #44 объединяет два элемента. Идеи #58/#59 исключены из объёма. Единица Estimate — командные человеко-часы разработки, проверки, ревью и документации. [Оценки и обоснования](https://github.com/unlaesh/project/blob/main/docs/estimation-step3.md) · [Таблица Estimates](https://github.com/users/unlaesh/projects/1/views/6).

## PERT первого майлстоуна «MVP: фундамент»

Исходные значения сохраняются после закрытия задач; #13 уже завершена. O — оптимистичная, M — наиболее вероятная, P — пессимистичная оценка; все величины в человеко-часах.

| Задача | O | M | P | E | σ |
| --- | ---: | ---: | ---: | ---: | ---: |
| [#12 — схема БД](https://github.com/unlaesh/project/issues/12) | 8 | 12 | 22 | 13,00 | 2,33 |
| [#13 — исследование источника](https://github.com/unlaesh/project/issues/13) | 4 | 8 | 18 | 9,00 | 2,33 |
| [#14 — Docker Compose](https://github.com/unlaesh/project/issues/14) | 5 | 8 | 15 | 8,67 | 1,67 |
| [#15 — VPS, Nginx и TLS](https://github.com/unlaesh/project/issues/15) | 5 | 8 | 16 | 8,83 | 1,83 |
| [#16 — начальная миграция](https://github.com/unlaesh/project/issues/16) | 5 | 8 | 14 | 8,50 | 1,50 |
| [#18 — проверки CI](https://github.com/unlaesh/project/issues/18) | 4 | 6 | 12 | 6,67 | 1,33 |

[Полный расчёт PERT и допущения](https://github.com/unlaesh/project/blob/main/docs/pert-step4.md). Общий резерв учитывается отдельно от E.

## Часы → дни, объём и резерв

Принята доступность **4 ч на участника в будний день**, пять ролей. Активная длительность `D = ceil(H / (n × 4))`, где H — командные часы, n — число одновременно работающих исполнителей; для обычной карточки n = 1. За 12.11–15.12.2026 доступно 24 будних дня, или 480 чел.-ч; организационные события и календарные ожидания включены в расписание. [Расчёт длительностей](https://github.com/unlaesh/project/blob/main/docs/durations-step7.md).

Базовый план обязательного MVP, организационных работ и сдачи — **296,82 чел.-ч**; резерв текущего плана **60 ч**, итого **356,82 ч**. Резерв около 20% выбран для рисков внешнего источника, интеграции и проверок; он размещён по ролям в свободных окнах 10–15 декабря и входит в дневную доступность.

Исходный открытый объём всех релизов — 448,82 ч, общий фонд резерва — 90 ч. Из них 152 ч работы и 30 ч резерва отложены за пределы текущего срока; 67 ч ранее закрытых задач входят только в историческую сумму Estimate 515,82 ч. [Резерв и правила учёта](https://github.com/unlaesh/project/blob/main/docs/reserve-step6.md) · [Состав текущего плана](https://github.com/unlaesh/project/blob/main/docs/calendar-step10.md).

## Критический путь и календарь

В исходной восьмиузловой CPM-модели критический путь — [#13](https://github.com/unlaesh/project/issues/13) → [#21](https://github.com/unlaesh/project/issues/21) → [#22](https://github.com/unlaesh/project/issues/22) → [#23](https://github.com/unlaesh/project/issues/23) → [#33](https://github.com/unlaesh/project/issues/33) → [#34](https://github.com/unlaesh/project/issues/34): **25 рабочих дней, TF = FF = 0**; с двухдневным буфером — 27 дней против доступных 24. Этот результат выявил необходимость пересмотра порядка работ; [полный расчёт TF/FF](https://github.com/unlaesh/project/blob/main/docs/dependencies-step9.md) сохраняется как исходный вариант.

Принятый календарь разделяет задачи на фазы и учитывает занятость ролей: запуск MVP — **09.12**, обратная связь — **14.12**, итоговые материалы — **15.12**. Завершающий критический участок перед запуском включает фазы [#31](https://github.com/unlaesh/project/issues/31) → [#34](https://github.com/unlaesh/project/issues/34) → [#35](https://github.com/unlaesh/project/issues/35); точные TF/FF по рабочим сегментам — в [расчёте календарной сети](https://github.com/unlaesh/project/blob/main/docs/calendar-network-step10.json). Резервные окна 10–15 декабря распределены по ролям; 14–15 декабря частично заняты сдачей и не являются двумя полностью свободными днями.

| Майлстоун | Срок |
| --- | --- |
| [MVP: фундамент](https://github.com/unlaesh/project/milestone/5) | 23.11.2026 |
| [MVP: функции](https://github.com/unlaesh/project/milestone/6) | 08.12.2026 |
| [MVP: выпуск и сдача](https://github.com/unlaesh/project/milestone/1) | 15.12.2026 |

В Roadmap показаны 28 полных задач и три ранние фазы проверок, фильтр `plan:MVP,Phase`. Зависимости представлены нативными связями GitHub и во view [Blocked Tasks](https://github.com/users/unlaesh/projects/1/views/7). Настроены итерации 12–18.11, 19–25.11 и 26.11–02.12; [распределение по итерациям](https://github.com/unlaesh/project/blob/main/docs/iterations-step11.md).

## Проверка оценок на реализации

В учебном эксперименте для #13 принят Actual **11 ч** при Estimate 9 ч (**+22,22%**), для #25 — **3 ч** при Estimate 4,17 ч (**−28,06%**). Всего 14 ч против 13,17 ч, отклонение **+6,30%**; причины разобраны в комментариях [#13](https://github.com/unlaesh/project/issues/13#issuecomment-6832505029) и [#25](https://github.com/unlaesh/project/issues/25#issuecomment-6832505850). Разнонаправленные результаты разных типов задач не дают основания менять все оставшиеся оценки.

Обе задачи прошли [ревью и слияние PR #63](https://github.com/unlaesh/project/pull/63), имеют `Done`; [подробный план-факт](https://github.com/unlaesh/project/blob/main/docs/implementation-step12.md). Получение полного четырёхнедельного расписания остаётся открытой зависимостью SRC-4W для #21 и учитывается отдельно от оценки завершённого исследования.
