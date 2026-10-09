# UO.PartyMembersList

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

## Точный синтаксис

```text
UO.PartyMembersList() -> Any
```

## Параметры

Параметров нет.

## Возвращает

Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0 исключаются. Массив может быть пустым.

## Поведение

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.
- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyMembersList

Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.

Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0 исключаются. Массив может быть пустым.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyMembersList`.

Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
#
# Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0
# исключаются. Массив может быть пустым.

Sub Main()
    # Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

    # Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
    Dim members = UO.PartyMembersList()
    UO.Print(UO.GetArrayLength(members))
End Sub
```

**Разбор параметров и выполнения:**

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.

### Явный вариант

```vb
# Явный вариант
#
# Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
#
# Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0
# исключаются. Массив может быть пустым.

Sub Main()
    # Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов
    # не обновляет группу с сервера и не приглашает участников.

    # Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.
    Dim members = UO.PartyMembersList()
    If UO.GetArrayLength(members) > 0 Then
        UO.Print(Hex(members[0]))
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка. Вызов не обновляет группу с сервера и не приглашает участников.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Bridge фильтрует непустые записи Party.Members и сохраняет их serial в порядке списка.
#
# Array Integer serial участников из локального Party.Members. Пустые записи/Serial=0
# исключаются. Массив может быть пустым.

Sub Main()
    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные
    # чтения могут видеть разные состояния.

    # Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.
    Dim before = UO.PartyMembersList()
    UO.Wait(500)
    Dim after = UO.PartyMembersList()
    UO.Print(before)
    UO.Print(after)
End Sub
```

**Разбор параметров и выполнения:**

- Читает текущее локальное состояние. Пакета, target и автоматического обновления нет; отдельные чтения могут видеть разные состояния.

---

[ru](API-UO-PartyMembersList) · [en](API-UO-PartyMembersList-en) · [uk](API-UO-PartyMembersList-uk) · [de](API-UO-PartyMembersList-de) · [fr](API-UO-PartyMembersList-fr) · [it](API-UO-PartyMembersList-it) · [es](API-UO-PartyMembersList-es) · [zh-tw](API-UO-PartyMembersList-zh-tw) · [ja](API-UO-PartyMembersList-ja) · [ko](API-UO-PartyMembersList-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
