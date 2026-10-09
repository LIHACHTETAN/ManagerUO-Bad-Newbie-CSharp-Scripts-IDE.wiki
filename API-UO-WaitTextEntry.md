# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Пытается записать текст в textentry текущего gump.

## Точный синтаксис

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Параметры

- `Value` — Текст через ToString; сохраняется как передан.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.
- Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Пытается записать текст в textentry текущего gump.

ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.

Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TrySetGumpValueUnsafe`.

Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Пытается записать текст в textentry текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Пытается записать текст в textentry текущего gump.

    # Пытается записать текст в textentry текущего gump.
    UO.WaitTextEntry("Example")
End Sub
```

**Разбор параметров и выполнения:**

- Пытается записать текст в textentry текущего gump.

### Явный вариант

```vb
# Явный вариант
#
# Пытается записать текст в textentry текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не
    # является обычным нулевым индексом: запись возможна только если существующее поле
    # сопоставляется с таким ID в реализации gump.

    # ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteClientApiCompatibility вызывает SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не является обычным нулевым индексом: запись возможна только если существующее поле сопоставляется с таким ID в реализации gump.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Пытается записать текст в textentry текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет,
    # SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

    # Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Разбор параметров и выполнения:**

- Не ждёт будущий gump, не открывает prompt и не регистрирует hook. Если подходящего поля нет, SetGumpValue выводит сообщение. Для известного поля используйте SetGump с явным ID/индексом.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
