# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отклоняет сохранённое приглашение в группу.

## Точный синтаксис

```text
UO.PartyDeclineInvite() -> Unit
```

## Параметры

Параметров нет.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.
- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Отклоняет сохранённое приглашение в группу.

PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyDeclineInvite`.

В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Отклоняет сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Отклоняет сохранённое приглашение в группу.

    # Отклоняет сохранённое приглашение в группу.
    UO.PartyDeclineInvite()
End Sub
```

**Разбор параметров и выполнения:**

- Отклоняет сохранённое приглашение в группу.

### Явный вариант

```vb
# Явный вариант
#
# Отклоняет сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter.
    # Без приглашения действия нет.

    # PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Разбор параметров и выполнения:**

- PartyDeclineInvite при ненулевом Party.Inviter посылает Send_PartyDecline и очищает Inviter. Без приглашения действия нет.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Отклоняет сохранённое приглашение в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса
    # сервером.

    # В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Разбор параметров и выполнения:**

- В примерах WAIT задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
