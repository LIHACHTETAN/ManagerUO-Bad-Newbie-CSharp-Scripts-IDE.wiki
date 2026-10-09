# UO.WaitingForMenu

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Ограниченно ждёт нужное количество появлений server menu.

## Точный синтаксис

```text
UO.WaitingForMenu(delay:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any) -> Integer
UO.WaitingForMenu(delay:Any, menuCount:Any, blockMenu:Any, menuName:Any) -> Integer
UO.WaitingForMenu(delayValue:Any, menuCountValue:Any, blockMenuValue:Any, menuNameValue:Any, skillOrSerial:Any) -> Integer
```

## Параметры

- `delay` — Integer timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `delayValue` — Integer timeout в миллисекундах, отрицательный становится 0. Даже при 0 выполняется одна проверка.
- `menuCount` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `menuCountValue` — Необязательное число появлений, минимум 1; по умолчанию 1. Это не число пунктов меню.
- `blockMenu` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `blockMenuValue` — Необязательное ненулевое число закрывает menu, когда условие достигнуто; 0 оставляет его.
- `menuName` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `menuNameValue` — Необязательный точный заголовок с учётом регистра; пустой допускает любой.
- `skillOrSerial` — Необязательный последний аргумент: TriggerWaitAction может сначала использовать навык по имени либо объект по serial. По умолчанию 0 — без действия.

## Возвращает

Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

## Поведение

- После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.
- Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. WaitingForMenu

Ограниченно ждёт нужное количество появлений server menu.

После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `WaitingForMenu`.

#### 2. TriggerWaitAction

После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.

Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `TriggerWaitAction`.

#### 3. GetLastMenuIdentity

Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastMenuIdentity`.

#### 4. GetLastMenuCaption

Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `GetLastMenuCaption`.

Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Ограниченно ждёт нужное количество появлений server menu.
#
# Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный
# заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

Sub Main()
    # Ограниченно ждёт нужное количество появлений server menu.

    # Ограниченно ждёт нужное количество появлений server menu.
    UO.Print(UO.WaitingForMenu(3000))
End Sub
```

**Разбор параметров и выполнения:**

- Ограниченно ждёт нужное количество появлений server menu.

### Явный вариант

```vb
# Явный вариант
#
# Ограниченно ждёт нужное количество появлений server menu.
#
# Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный
# заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

Sub Main()
    # После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое
    # identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может
    # засчитаться снова.

    # После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.
    UO.Print(UO.WaitingForMenu(3000, 1, 1, "Craft"))
End Sub
```

**Разбор параметров и выполнения:**

- После TriggerWaitAction читает GetLastMenuIdentity; новое identity увеличивает счётчик. Пустое identity сбрасывает память предыдущего, поэтому то же меню после закрытия/переоткрытия может засчитаться снова.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Ограниченно ждёт нужное количество появлений server menu.
#
# Integer Boolean: 1 — замечены минимум menuCount разных появлений и последнее имеет нужный
# заголовок; 0 — timeout. Существующее меню может засчитываться сразу.

Sub Main()
    # Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает
    # menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

    # Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.
    Dim found = UO.WaitingForMenu(3000, 1, 0, "Craft", "lasttarget")
    If found Then
        UO.Print(UO.GetLastMenuItems())
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Граница count проверяется только при новом identity. При совпадении и blockMenu закрывает menu. Между проверками Wait до 25 ms; заголовок проверяется Ordinal, не substring.

---

[ru](API-UO-WaitingForMenu) · [en](API-UO-WaitingForMenu-en) · [uk](API-UO-WaitingForMenu-uk) · [de](API-UO-WaitingForMenu-de) · [fr](API-UO-WaitingForMenu-fr) · [it](API-UO-WaitingForMenu-it) · [es](API-UO-WaitingForMenu-es) · [zh-tw](API-UO-WaitingForMenu-zh-tw) · [ja](API-UO-WaitingForMenu-ja) · [ko](API-UO-WaitingForMenu-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
