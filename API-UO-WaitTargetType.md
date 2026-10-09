# UO.WaitTargetType

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

## Точный синтаксис

```text
UO.WaitTargetType(type:Any) -> Unit
UO.WaitTargetType(type:Any, color:Any) -> Unit
```

## Параметры

- `type` — Graphic/type Integer, hex-строка либо установленный именованный type. Это не serial предмета.
- `color` — Необязательный Integer hue; по умолчанию -1 — любой цвет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.
- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WaitTargetType

Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitTargetType`.

#### 2. FindType

Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `FindType`.

#### 3. WaitTargetObject

Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `WaitTargetObject`.

Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

    # Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
    UO.WaitTargetType("0x0E21")
End Sub
```

**Разбор параметров и выполнения:**

- Ищет предмет по graphic/hue и ставит его в очередь следующей цели.

### Явный вариант

```vb
# Явный вариант
#
# Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при
    # serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime
    # TicksTarget.

    # Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.
    UO.WaitTargetType("0x0E21", -1)
End Sub
```

**Разбор параметров и выполнения:**

- Область: рюкзак с рекурсивным поиском. Bridge.FindType возвращает найденный serial; при serial>0 вызывается bridge.WaitTargetObject. Эти методы напрямую не обновляют runtime TicksTarget.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Ищет предмет по graphic/hue и ставит его в очередь следующей цели.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems;
    # команда не использует найденный предмет и не ждёт cursor.

    # Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.
    UO.WaitTargetType("0x0E21", -1)
    UO.Print(UO.Waiting())
    UO.CancelWaitTarget()
End Sub
```

**Разбор параметров и выполнения:**

- Нет предмета — сообщение и CancelNextTarget. Поиск может менять общие FindItem/FoundItems; команда не использует найденный предмет и не ждёт cursor.

---

[ru](API-UO-WaitTargetType) · [en](API-UO-WaitTargetType-en) · [uk](API-UO-WaitTargetType-uk) · [de](API-UO-WaitTargetType-de) · [fr](API-UO-WaitTargetType-fr) · [it](API-UO-WaitTargetType-it) · [es](API-UO-WaitTargetType-es) · [zh-tw](API-UO-WaitTargetType-zh-tw) · [ja](API-UO-WaitTargetType-ja) · [ko](API-UO-WaitTargetType-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
