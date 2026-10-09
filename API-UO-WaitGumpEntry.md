# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Меняет до трёх полей textentry у текущего gump.

## Точный синтаксис

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Параметры

- `index` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `index2` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `index3` — Integer ID элемента либо нулевой индекс, как у SetGump. Аргументы идут парами: selector, value.
- `state` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `state2` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text2` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `state3` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.
- `text3` — Значение поля через ToString. Checkbox включает "checked"/"true"/ненулевое число; textentry принимает текст.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.
- Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Меняет до трёх полей textentry у текущего gump.

ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.

Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `TrySetGumpValueUnsafe`.

Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Меняет до трёх полей textentry у текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Меняет до трёх полей textentry у текущего gump.

    # Меняет до трёх полей textentry у текущего gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Меняет до трёх полей textentry у текущего gump.

### Явный вариант

```vb
# Явный вариант
#
# Меняет до трёх полей textentry у текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1,
    # "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.

    # ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- ExecuteLegacyManualAlias проходит аргументы по парам и для каждой вызывает SetGumpValue(-1, "textentry", selector, value). Все зарегистрированные формы — 2, 4 или 6 аргументов.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Меняет до трёх полей textentry у текущего gump.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При
    # отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

    # Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Название Wait не означает ожидание: здесь нет блокировки и нет очереди для будущего gump. При отсутствии поля выводится ошибка. Ответ кнопкой не отправляется.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
