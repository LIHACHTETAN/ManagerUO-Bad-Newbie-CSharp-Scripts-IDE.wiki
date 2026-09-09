# Полный Runtime API Manual — 51.0.1

Для рабочей версии **V52.0.13** добавлен [раздел проверенных изменений API](V52-Runtime-API). Он содержит новые параметры, возвраты и разобранные примеры; релиз и полный справочник ещё готовятся.

Справочник сверен с регистрацией и исходниками выпущенной сборки **ClassicUO 51.0.1**. Каждая команда имеет отдельную страницу с параметрами и несколькими примерами.

[Все команды по алфавиту](Runtime-API-Alphabetical-Index) · [Практические правила и сценарии](Runtime-API-Usage) · [Аудит](Runtime-API-Audit) · [Внешняя папка API Manual](API-Manual-and-Inspector)

| Что подсчитано | Количество |
| --- | ---: |
| Уникальные символы, включая команды, значения, слои и именованные объекты | 1103 |
| Имена вызываемых команд | 1037 |
| Типизированные регистрации команд | 1614 |
| Сочетания имени команды и числа аргументов | 1520 |
| Зарегистрированные runtime-значения | 310 |
| Константы слоёв | 42 |
| Именованные объекты | 9 |

Числа не складываются напрямую: одно имя может быть одновременно функцией и значением. 1614 включает типизированные перегрузки одного имени с одинаковым числом аргументов.

## Быстрые примеры

- [Info](API-UO-Info), [InfoGump](API-UO-InfoGump), [InfoGumps](API-UO-InfoGumps), [Hide](API-UO-Hide).
- [Ожидание серверного target](API-UO-WaitForTarget), [автоматическая цель](API-UO-WaitTargetObject), [выбор пользователем](API-UO-ClientRequestObjectTarget).
- [Move: проверка состояния](API-UO-Move), [MoveXY](API-UO-MoveXY), [NewMoveXY](API-UO-NewMoveXY), [MoveXYZ](API-UO-MoveXYZ).
- [FindAnyType](API-UO-FindAnyType), [FindByNotoriety](API-UO-FindByNotoriety), [AttackNearest](API-UO-AttackNearest).

## Тематические разделы

| Раздел | Символов |
| --- | ---: |
| [Бой и способности](Runtime-API-01-Combat-and-Abilities) | 8 |
| [Использование предметов](Runtime-API-02-Item-Use) | 3 |
| [Расстояние и направление](Runtime-API-03-Distance-and-Direction) | 4 |
| [Гампы и меню](Runtime-API-04-Gumps-and-Menus) | 55 |
| [Сохранённые объекты](Runtime-API-05-Stored-Objects) | 5 |
| [Способности оружия](Runtime-API-06-Weapon-Abilities) | 11 |
| [Идентификация](Runtime-API-07-Identification) | 16 |
| [Именованные параметры](Runtime-API-08-Named-Parameters) | 70 |
| [Управление клиентом](Runtime-API-09-Client-Control) | 8 |
| [Управление скриптом](Runtime-API-10-Script-Control) | 1 |
| [Команды каста](Runtime-API-11-Casting-Commands) | 5 |
| [Команды движения](Runtime-API-12-Movement-Commands) | 40 |
| [Контейнеры](Runtime-API-13-Containers) | 8 |
| [Координаты](Runtime-API-14-Coordinates) | 11 |
| [Линия видимости](Runtime-API-15-Line-of-Sight) | 2 |
| [Логические константы](Runtime-API-16-Boolean-Constants) | 2 |
| [Речь в игровом мире](Runtime-API-17-World-Speech) | 3 |
| [Навыки](Runtime-API-18-Skills) | 13 |
| [Настройки движения](Runtime-API-19-Movement-Settings) | 6 |
| [Операции экипировки](Runtime-API-20-Equipment-Operations) | 27 |
| [Сопротивления](Runtime-API-21-Resistances) | 40 |
| [Перемещение предметов](Runtime-API-22-Item-Movement) | 6 |
| [Сообщения клиента](Runtime-API-23-Client-Messages) | 29 |
| [Постоянное состояние](Runtime-API-24-Persistent-State) | 278 |
| [Поиск маршрута](Runtime-API-25-Pathfinding) | 8 |
| [Поиск персонажей](Runtime-API-26-Mobile-Search) | 2 |
| [Поиск предметов](Runtime-API-27-Item-Search) | 17 |
| [Флаги состояния](Runtime-API-28-State-Flags) | 26 |
| [Предметы](Runtime-API-29-Items) | 23 |
| [Прицел и цели](Runtime-API-30-Targeting) | 26 |
| [Репутация и отношения](Runtime-API-31-Notoriety-and-Relations) | 4 |
| [Мир и клиент](Runtime-API-32-World-and-Client) | 13 |
| [Списки и глобальные значения](Runtime-API-33-Lists-and-Globals) | 12 |
| [Тайлы и статика](Runtime-API-34-Tiles-and-Statics) | 36 |
| [Торговля и продавцы](Runtime-API-35-Trade-and-Vendors) | 20 |
| [Файлы](Runtime-API-36-Files) | 13 |
| [Фильтры поиска](Runtime-API-37-Search-Filters) | 16 |
| [Характеристики персонажа](Runtime-API-38-Character-Stats) | 85 |
| [Время и ожидание](Runtime-API-39-Time-and-Waiting) | 39 |
| [Чтение журнала](Runtime-API-40-Journal-Reading) | 48 |
| [Слои и экипировка](Runtime-API-41-Layers-and-Equipment) | 44 |
| [Yoko BASIC](Runtime-API-42-Yoko-BASIC) | 20 |

## Границы справочника

Пользовательские SUB/FUNCTION из AutoLoad не являются встроенными командами. Для фактического серверного эффекта нужны подходящие объекты, подключение и поддержка сервером. Проверка синтаксиса не заменяет игровое испытание каждого сценария. Подробные карточки написаны по-русски и частично по-английски; названия команд и сигнатуры одинаковы для всех языков интерфейса.
