# KAVDS Feedback

Независимый репозиторий технической обратной связи для автора KAVDS. Здесь собраны воспроизводимые дефекты, предложения по развитию, результаты исследований, проверки совместимости и самостоятельно разработанные диагностические инструменты. Основной язык материалов — русский.

*Independent technical feedback for the developer of KAVDS, a vehicle dynamics mod for Project Zomboid. The repository collects reproducible reports, proposals, research, compatibility notes, and original diagnostic tools.*

[Официальные релизы KAVDS](https://github.com/Jurassic228/KAVDS-releases/releases)

## Материалы

| Материал | Проверенная среда | Результат |
| --- | --- | --- |
| [Дефект 001. После остановки двигателя на dedicated блокируется повторный пуск](reports/001-dedicated-engine-stall/README.md) | KAVDS 0.7.3 native Full, Windows dedicated PZ 42.23.0, клиент и сервер на одном хосте, loopback, NoSteam, без MSC и Viewpoint | **Исправление подтверждено в KAVDS 0.7.3 на проверенной конфигурации dedicated.** [Проверка 0.7.3](reports/001-dedicated-engine-stall/README.md#проверка-kavds-073) · [Дефект в 0.7.0](reports/001-dedicated-engine-stall/README.md#проверка-kavds-070) · [Дефект в 0.7.2](reports/001-dedicated-engine-stall/README.md#проверка-initial-z-072) |
| [Предложение 001. Развитие официальной интеграции Maskarad’s Summer Car](proposals/001-msc-integration/README.md) | Lua-проверки KAVDS 0.7.0 и одиночные замеры Initial Z 0.7.2, PZ 42.23.0 | Подтверждена передача основных состояний MSC. Обсуждаются раздельные отказы, замена двигателя и обновление параметров. |
| [Предложение 002. Развитие универсального Vehicle API](proposals/002-vehicle-api/README.md) | Initial Z 0.7.2 с companion 0.7.0, native Full и Java Full, PZ 42.23.0 | Подтверждены основные эффекты API. Обсуждаются учёт штатного груза, правила работы нескольких источников и совместимость автомобильных деталей. |
| [Исследование 001. KAVDS 0.7.5: проверка совместимости на выделенном сервере](research/001-kavds-075-dedicated/README.md) | Initial Z 0.7.5, native Full и Java Full, Windows dedicated PZ 42.23.0 | Подтверждены улучшения интеграции MSC и Vehicle API. Выявлены два сетевых расхождения: состояние жидкости АКПП и масса инвентаря пассажира. |

## Навигация

| Каталог | Содержание |
| --- | --- |
| [reports](reports/) | Воспроизводимые дефекты с шагами проверки и доказательствами. |
| [proposals](proposals/) | Предложения по развитию с обоснованием и критериями приёмки. |
| [research](research/) | Технические исследования с методикой и границами применимости. |
| [compatibility](compatibility/) | Проверки сочетаний версий PZ, KAVDS и сторонних модов. |
| [tools](tools/) | Оригинальные диагностические инструменты и эталонные примеры. |
| [templates](templates/) | Шаблоны [баг-репорта](templates/BUG_REPORT.md) и [технического предложения](templates/PROPOSAL.md). |

[Лицензии и область их действия](LICENSING.md)
