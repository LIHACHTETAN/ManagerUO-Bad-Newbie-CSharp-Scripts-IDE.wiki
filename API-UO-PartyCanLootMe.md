# UO.PartyCanLootMe

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет разрешение участникам группы снимать вещи с трупа.

## Точный синтаксис

```text
UO.PartyCanLootMe(Value:Any) -> Unit
```

## Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Меняет разрешение участникам группы снимать вещи с трупа.

PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyCanLoot

PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyCanLoot`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет разрешение участникам группы снимать вещи с трупа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет разрешение участникам группы снимать вещи с трупа.

    # Меняет разрешение участникам группы снимать вещи с трупа.
    UO.PartyCanLootMe(1)
End Sub
```

**Разбор параметров и выполнения:**

- Меняет разрешение участникам группы снимать вещи с трупа.

### Явный вариант

```vb
# Явный вариант
#
# Меняет разрешение участникам группы снимать вещи с трупа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled).
    # Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.

    # PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.
    UO.PartyCanLootMe(0)
End Sub
```

**Разбор параметров и выполнения:**

- PartyCanLoot локально задаёт Party.CanLoot и вызывает RequestPartyLootState(enabled). Ненулевой Value включает, 0 выключает. Сервер всё равно проверяет правила.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет разрешение участникам группы снимать вещи с трупа.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания
    # подтверждения нет.

    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.
    ApplyMode(1)
End Sub

Sub ApplyMode(mode)
    # mode передаётся отдельным аргументом
    UO.PartyCanLootMe(mode)
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-PartyCanLootMe) · [en](API-UO-PartyCanLootMe-en) · [uk](API-UO-PartyCanLootMe-uk) · [de](API-UO-PartyCanLootMe-de) · [fr](API-UO-PartyCanLootMe-fr) · [it](API-UO-PartyCanLootMe-it) · [es](API-UO-PartyCanLootMe-es) · [zh-tw](API-UO-PartyCanLootMe-zh-tw) · [ja](API-UO-PartyCanLootMe-ja) · [ko](API-UO-PartyCanLootMe-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
