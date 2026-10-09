# UO.SetContextMenuHook

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Реєструє одноразовий вибір контекстного меню.

## Точний синтаксис

```text
UO.SetContextMenuHook(MenuID:Any, EntryNumber:Any) -> Unit
```

## Параметри

- `MenuID` — Serial об'єкт меню, наводиться до uint; 0 підходить будь-якому serial. Це не server gump ID.
- `EntryNumber` — Нульовий індекс пункту; від’ємне значення вимикає очікуваний context hook. 0..GetArrayLength(UO.GetContextMenu())-1.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.
- Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Реєструє одноразовий вибір контекстного меню.

Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SetContextMenuHook

Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.

Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetContextMenuHook`.

#### 3. SetContextMenuHook

Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функція `SetContextMenuHook`.

#### 4. ProcessMenuHooks

Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/YokoInjectionManager.cs`; функція `ProcessMenuHooks`.

Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Реєструє одноразовий вибір контекстного меню.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Реєструє одноразовий вибір контекстного меню.

    # Реєструє одноразовий вибір контекстного меню.
    UO.SetContextMenuHook(0, 0)
End Sub
```

**Пояснення параметрів і виконання:**

- Реєструє одноразовий вибір контекстного меню.

### Явний варіант

```vb
# Явний варіант
#
# Реєструє одноразовий вибір контекстного меню.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge передає дані _manager.SetContextMenuHook, де зберігаються
    # _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче підходяще
    # context menu.

    # Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.
    Dim id = UO.GetSerial("lasttarget")
    UO.SetContextMenuHook(UO.Hex2Int(id), 0)
    UO.RequestContextMenu(id)
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge передає дані _manager.SetContextMenuHook, де зберігаються _contextMenuSerial/_contextMenuEntry. Обробник ProcessMenuHooks чекає існуюче відповідне context menu.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Реєструє одноразовий вибір контекстного меню.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter:
    # Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверне
    # дію.

    # Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.
    UO.SetContextMenuHook(0, -1)
    UO.Print(UO.GetContextMenu())
End Sub
```

**Пояснення параметрів і виконання:**

- Якщо SelectYokoItem успішний, поля очищаються до 0/-1. Меню не запитується цим setter: Використовуйте RequestContextMenu окремо. Сам виклик не блокує та не підтверджує серверну дію.

---

[ru](API-UO-SetContextMenuHook) · [en](API-UO-SetContextMenuHook-en) · [uk](API-UO-SetContextMenuHook-uk) · [de](API-UO-SetContextMenuHook-de) · [fr](API-UO-SetContextMenuHook-fr) · [it](API-UO-SetContextMenuHook-it) · [es](API-UO-SetContextMenuHook-es) · [zh-tw](API-UO-SetContextMenuHook-zh-tw) · [ja](API-UO-SetContextMenuHook-ja) · [ko](API-UO-SetContextMenuHook-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
