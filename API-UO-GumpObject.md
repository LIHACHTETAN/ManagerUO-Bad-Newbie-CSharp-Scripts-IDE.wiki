# UO.GumpObject

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Выбирает существующий серверный gump для последующих обращений.

## Точный синтаксис

```text
UO.GumpObject(gumpId:Any) -> Unit
```

## Параметры

- `id` — Integer: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.
- `gumpId` — Integer: сначала сопоставляется LocalSerial или ServerSerial, затем нулевой индекс в текущем списке gumps. Это не ID кнопки.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.
- Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteLegacyManualAlias

Выбирает существующий серверный gump для последующих обращений.

Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteLegacyManualAlias`.

#### 2. SelectGump

Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SelectGump`.

Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Выбирает существующий серверный gump для последующих обращений.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Выбирает существующий серверный gump для последующих обращений.

    # Выбирает существующий серверный gump для последующих обращений.
    If UO.GumpExists(0) Then
        UO.GumpObject(0)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Выбирает существующий серверный gump для последующих обращений.

### Явный вариант

```vb
# Явный вариант
#
# Выбирает существующий серверный gump для последующих обращений.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс
    # 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.

    # Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.
    If UO.GetGumpsCount() > 0 Then
        Dim serial = UO.GetGumpSerial(0)
        UO.GumpObject(serial)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge.SelectGump сохраняет _selectedServerGump. Если serial не совпал, принимает индекс 0..count-1. Не найден — выбранный gump становится null и выводится сообщение.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Выбирает существующий серверный gump для последующих обращений.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии
    # окон; для stable выбора используйте актуальный serial/id.

    # Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.
    If UO.GetGumpsCount() > 0 Then
        UO.GumpObject(0)
        UO.Print(UO.LastGump("gumpid"))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Gump не открывается и ответ серверу не посылается. Индексы меняются при открытии/закрытии окон; для stable выбора используйте актуальный serial/id.

---

[ru](API-UO-GumpObject) · [en](API-UO-GumpObject-en) · [uk](API-UO-GumpObject-uk) · [de](API-UO-GumpObject-de) · [fr](API-UO-GumpObject-fr) · [it](API-UO-GumpObject-it) · [es](API-UO-GumpObject-es) · [zh-tw](API-UO-GumpObject-zh-tw) · [ja](API-UO-GumpObject-ja) · [ko](API-UO-GumpObject-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
