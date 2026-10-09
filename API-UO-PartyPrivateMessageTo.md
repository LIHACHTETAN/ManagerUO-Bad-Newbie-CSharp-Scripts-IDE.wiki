# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Отправляет приватное сообщение участнику группы.

## Точный синтаксис

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Параметры

- `ObjID` — Serial/ID объекта: Integer, числовая/hex-строка или установленный алиас, например "lasttarget". Это не graphic/type. До действия проверяйте загруженный объект.
- `Msg` — Текст через ToString; сохраняется как передан.

## Возвращает

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

## Поведение

- PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.
- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. ExecuteClientApiCompatibility

Отправляет приватное сообщение участнику группы.

PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.

Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `PartySay`.

Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Отправляет приватное сообщение участнику группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Отправляет приватное сообщение участнику группы.

    # Отправляет приватное сообщение участнику группы.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Разбор параметров и выполнения:**

- Отправляет приватное сообщение участнику группы.

### Явный вариант

```vb
# Явный вариант
#
# Отправляет приватное сообщение участнику группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение
    # переданному serial. Порядок — сначала ObjID, затем Msg.

    # PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- PartySay получает Text(1) и Arg(0); GameActions.SayParty(text, serial) адресует сообщение переданному serial. Порядок — сначала ObjID, затем Msg.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Отправляет приватное сообщение участнику группы.
#
# Unit — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

Sub Main()
    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания
    # подтверждения нет.

    # Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID должен относиться к нужному участнику группы
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Bridge посылает запрос на игровом потоке. Действуют правила сервера; встроенного ожидания подтверждения нет.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
