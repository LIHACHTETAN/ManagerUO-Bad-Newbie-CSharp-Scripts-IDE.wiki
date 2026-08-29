# Полный Runtime API Manual

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->

![API Manual — украинский тёмно-золотой стиль](images/api-manual-ukrainian.png)

Это полный справочник API, сформированный непосредственно из зарегистрированного InjectionScript Runtime. Старые JSON-справочники и пользовательские процедуры не используются как источник команд.

- **Зарегистрировано элементов:** 1088
- **Точных зарегистрированных сигнатур:** 1690
- **Элементов с перегрузками:** 398
- **Максимум перегрузок у одного элемента:** 7
- **Категорий:** 42
- **Язык описаний в Runtime-снимке:** `uk-UA`
- **Правило:** `Runtime registration → API Manual`

[Алфавитный указатель всех команд](Runtime-API-Alphabetical-Index) · [Отчёт аудита](Runtime-API-Audit) · [Как устроены Manual и Inspector](API-Manual-and-Inspector)

## Разделы

| Раздел | Runtime category | Элементов |
| --- | --- | ---: |
| [Бой и способности](Runtime-API-01-Combat-and-Abilities) | Бій і здібності | 7 |
| [Использование предметов](Runtime-API-02-Item-Use) | Використання предметів | 3 |
| [Расстояние и направление](Runtime-API-03-Distance-and-Direction) | Відстань і напрямок | 4 |
| [Гампы и меню](Runtime-API-04-Gumps-and-Menus) | Ґампи й меню | 55 |
| [Сохранённые объекты](Runtime-API-05-Stored-Objects) | Запам'ятовані об'єкти | 3 |
| [Способности оружия](Runtime-API-06-Weapon-Abilities) | Здібності зброї | 11 |
| [Идентификация](Runtime-API-07-Identification) | Ідентифікація | 14 |
| [Именованные параметры](Runtime-API-08-Named-Parameters) | Іменовані параметри | 70 |
| [Управление клиентом](Runtime-API-09-Client-Control) | Керування клієнтом | 7 |
| [Управление скриптом](Runtime-API-10-Script-Control) | Керування скриптом | 1 |
| [Команды каста](Runtime-API-11-Casting-Commands) | Команди касту | 5 |
| [Команды движения](Runtime-API-12-Movement-Commands) | Команди руху | 40 |
| [Контейнеры](Runtime-API-13-Containers) | Контейнери | 8 |
| [Координаты](Runtime-API-14-Coordinates) | Координати | 11 |
| [Линия видимости](Runtime-API-15-Line-of-Sight) | Лінія видимості | 2 |
| [Логические константы](Runtime-API-16-Boolean-Constants) | Логічні константи | 2 |
| [Речь в игровом мире](Runtime-API-17-World-Speech) | Мовлення в ігровому світі | 3 |
| [Навыки](Runtime-API-18-Skills) | Навички | 13 |
| [Настройки движения](Runtime-API-19-Movement-Settings) | Налаштування руху | 6 |
| [Операции экипировки](Runtime-API-20-Equipment-Operations) | Операції екіпірування | 27 |
| [Сопротивления](Runtime-API-21-Resistances) | Опори | 40 |
| [Перемещение предметов](Runtime-API-22-Item-Movement) | Переміщення предметів | 6 |
| [Сообщения клиента](Runtime-API-23-Client-Messages) | Повідомлення клієнта | 29 |
| [Постоянное состояние](Runtime-API-24-Persistent-State) | Постійний стан | 280 |
| [Поиск маршрута](Runtime-API-25-Pathfinding) | Пошук маршруту | 8 |
| [Поиск персонажей](Runtime-API-26-Mobile-Search) | Пошук персонажів | 1 |
| [Поиск предметов](Runtime-API-27-Item-Search) | Пошук предметів | 16 |
| [Флаги состояния](Runtime-API-28-State-Flags) | Прапорці стану | 26 |
| [Предметы](Runtime-API-29-Items) | Предмети | 23 |
| [Прицел и цели](Runtime-API-30-Targeting) | Приціл і цілі | 25 |
| [Репутация и отношения](Runtime-API-31-Notoriety-and-Relations) | Репутація та відносини | 4 |
| [Мир и клиент](Runtime-API-32-World-and-Client) | Світ і клієнт | 13 |
| [Списки и глобальные значения](Runtime-API-33-Lists-and-Globals) | Списки й глобальні значення | 12 |
| [Тайлы и статика](Runtime-API-34-Tiles-and-Statics) | Тайли й статика | 36 |
| [Торговля и продавцы](Runtime-API-35-Trade-and-Vendors) | Торгівля й продавці | 20 |
| [Файлы](Runtime-API-36-Files) | Файли | 12 |
| [Фильтры поиска](Runtime-API-37-Search-Filters) | Фільтри пошуку | 16 |
| [Характеристики персонажа](Runtime-API-38-Character-Stats) | Характеристики персонажа | 85 |
| [Время и ожидание](Runtime-API-39-Time-and-Waiting) | Час і очікування | 38 |
| [Чтение журнала](Runtime-API-40-Journal-Reading) | Читання журналу | 42 |
| [Слои и экипировка](Runtime-API-41-Layers-and-Equipment) | Шари й екіпірування | 44 |
| [Yoko BASIC](Runtime-API-42-Yoko-BASIC) | Yoko BASIC | 20 |

## Как читать запись

Для каждого элемента показаны все зарегистрированные перегрузки, тип результата, обязательность параметров, допустимые значения, пример Yoko Script, точка регистрации и раскрываемый технический маршрут до реализации Runtime/ClassicUO.

<!-- LOCALIZED-NAVIGATION:START -->
**Навигация:**
- [Руководство](Manual-RU)
- [Установка](Installation)
- [Bad Newbie](Bad-Newbie-Features)
- [Yoko Runtime и IDE](Yoko-Injection-Runtime)
- [AutoLoad и макросы](AutoLoad-and-Macros)
- [API Manual](API-Manual-and-Inspector)
- [Полный Runtime API](Runtime-API-Manual)
- [Сборка и тестирование](Build-from-Source)
- [Устранение неполадок](Troubleshooting)
- [Языки](Languages)

**Age of Power:**
- [Обзор](Age-of-Power)
- [Команды сервера](Age-of-Power-Console-Commands)
- [Квесты](Age-of-Power-Quests)
- [Крафт](Age-of-Power-Crafting)
- [Ресурсы](Age-of-Power-Resources)
- [Каталог предметов](Item-Guide-Age-of-Power)
<!-- LOCALIZED-NAVIGATION:END -->
