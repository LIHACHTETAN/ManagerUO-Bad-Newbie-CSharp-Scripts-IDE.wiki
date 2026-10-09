# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Регистрирует одноразовый выбор пункта контекстного меню.

## Точный синтаксис

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Параметры

- `MenuID` — Serial объекта меню, приводится к uint; 0 подходит любому serial. Это не server gump ID.
- `EntryNumber` — Нулевой индекс пункта; отрицательное значение выключает ожидающий context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.
- Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Регистрирует одноразовый выбор пункта контекстного меню.

Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.

Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SetContextMenuHook`.

#### 3. SetContextMenuHook

Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функция `ProcessMenuHooks`.

Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Регистрирует одноразовый выбор пункта контекстного меню.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Регистрирует одноразовый выбор пункта контекстного меню.

    # Регистрирует одноразовый выбор пункта контекстного меню.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Разбор параметров и выполнения:**

- Регистрирует одноразовый выбор пункта контекстного меню.

### Явный вариант

```vb
# Явный вариант
#
# Регистрирует одноразовый выбор пункта контекстного меню.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются
    # _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее
    # context menu.

    # Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Разбор параметров и выполнения:**

- Bridge передаёт данные _manager.SetContextMenuHook, где сохраняются _contextMenuSerial/_contextMenuEntry. Обработчик ProcessMenuHooks ждёт существующее подходящее context menu.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Регистрирует одноразовый выбор пункта контекстного меню.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter:
    # используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное
    # действие.

    # Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Разбор параметров и выполнения:**

- Если SelectYokoItem успешен, поля очищаются до 0/-1. Меню не запрашивается этим setter: используйте RequestContextMenu отдельно. Сам вызов не блокирует и не подтверждает серверное действие.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
