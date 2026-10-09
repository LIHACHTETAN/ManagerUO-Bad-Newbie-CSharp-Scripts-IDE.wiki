# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Принимает сохранённое приглашение в группу.

## Точный синтаксис

```text
UO.PartyAcceptInvite() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Принимает сохранённое приглашение в группу.

PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyAcceptInvite`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Принимает сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Принимает сохранённое приглашение в группу.

    # Принимает сохранённое приглашение в группу.
    UO.PartyAcceptInvite()
End Sub
```

**Разбор параметров и выполнения:**

- Принимает сохранённое приглашение в группу.

### Явный вариант

```vb
# Явный вариант
#
# Принимает сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально
    # присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.

    # PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Разбор параметров и выполнения:**

- PartyAcceptInvite при ненулевом Party.Inviter посылает RequestPartyAccept, локально присваивает Leader=Inviter и очищает Inviter. Без приглашения действия нет.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Принимает сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
