# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Запрашивает приглашение персонажа в группу.

## Точный синтаксис

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Параметры

- `id` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `serialOrName` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Запрашивает приглашение персонажа в группу.

PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartyInvite`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Запрашивает приглашение персонажа в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Запрашивает приглашение персонажа в группу.

    # Запрашивает приглашение персонажа в группу.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Запрашивает приглашение персонажа в группу.

### Явный вариант

```vb
# Явный вариант
#
# Запрашивает приглашение персонажа в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartyInvite ставит serial через _manager.QueueTarget, затем вызывает
    # RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос
    # приглашения.

    # PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- PartyInvite ставит serial через _manager.QueueTarget, затем вызывает RequestPartyInviteByTarget. Сначала готовится очередь цели, затем отправляется запрос приглашения.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Запрашивает приглашение персонажа в группу.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания
    # подтверждения нет.

    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists проверяет только локальную загрузку объекта
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
