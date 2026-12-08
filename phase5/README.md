# Фаза 5. Планирование

## Что здесь

| Файл | Что это |
|---|---|
| [Отчет](https://docs.google.com/document/d/1X0shOWN9wcb8UcS6WZz4FlhrSUQKzOnDI7Ah2d10KKM/edit?usp=sharing)| Отчёт по Фазам 4-5: прогнозирование скорости выполнения задач фазы 5, планирование выполнения проекта. |
| [Таблица]([https://docs.google.com/spreadsheets/d/1j_nH4LPZDntO17_K4tnbZWLd0EC3xZmBFCDUTn1oqdo/edit?hl=ru&gid=0#gid=0](https://docs.google.com/spreadsheets/d/1j_nH4LPZDntO17_K4tnbZWLd0EC3xZmBFCDUTn1oqdo/edit?hl=ru&gid=705880826#gid=705880826))| Оценка задач для выбранного приложения|
|[Вычисления](https://colab.research.google.com/drive/1zzu2l3Tf5dtblJG6VVNOZmt0zIvirTRY?usp=sharing)|Python-скрипт для Colab|

## Результат

Составлен план из 24 задач с указанием часов, ресурсов и предшественников. Команда — 5 ролей: аналитик/PO, backend-, frontend-разработчик, QA, DevOps (частично). Определён критический путь: 1 → 3 → 4 → 7 → 8 → 10 → 12 → 22 → 23 → 24. Сравнены 12 эвристик приоритизации задач по показателю makespan; лучший результат (517) дали LST, LFT и LSTLFT. Построен календарный план для 40-часовой рабочей недели: старт — неделя 1, день 1 (требования), финиш — неделя 13, день 5 (релиз и документация).

Результаты:

| Эвристика | makespan |
| :--- | :--- |
| LST / LFT / LSTLFT | 517 (лучшие) |
| SLK, LPT, GRD | 549 |
| GRWC, ROT | 565 |
| GRPW, MIS | 573 |
| FREE, GCRWC | 581 (худшие) |

Рекомендуемая эвристика — LST (или эквивалентные LFT/LSTLFT): минимальный makespan 517.

План укладывается примерно в 13 недель при 40-часовой неделе.
