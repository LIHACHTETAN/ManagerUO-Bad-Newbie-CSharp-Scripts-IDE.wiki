# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает выход текущего персонажа из группы.

## Точный синтаксис

```text
UO.PartyLeave() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает выход текущего персонажа из группы.

PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyLeave`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает выход текущего персонажа из группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает выход текущего персонажа из группы.

    # Запрашивает выход текущего персонажа из группы.
    UO.PartyLeave()
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает выход текущего персонажа из группы.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает выход текущего персонажа из группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player
    # ничего не посылает.

    # PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Разбор параметров и выполнения:**

- PartyLeave при наличии Player вызывает GameActions.RequestPartyQuit(_world.Player); без Player ничего не посылает.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает выход текущего персонажа из группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
