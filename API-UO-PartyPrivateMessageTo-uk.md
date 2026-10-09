# UO.PartyPrivateMessageTo

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Надсилає приватне повідомлення учаснику групи.

## Точний синтаксис

```text
UO.PartyPrivateMessageTo(ObjID:Any, Msg:Any) -> Unit
```

## Параметри

- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `Msg` — Текст через ToString; зберігається як переданий.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Надсилає приватне повідомлення учаснику групи.

PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartySay

PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartySay`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Надсилає приватне повідомлення учаснику групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Надсилає приватне повідомлення учаснику групи.

    # Надсилає приватне повідомлення учаснику групи.
    UO.PartyPrivateMessageTo("lasttarget", "Ready")
End Sub
```

**Пояснення параметрів і виконання:**

- Надсилає приватне повідомлення учаснику групи.

### Явний варіант

```vb
# Явний варіант
#
# Надсилає приватне повідомлення учаснику групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення
    # переданому serial. Порядок спочатку ObjID, потім Msg.

    # PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.PartyPrivateMessageTo(id, "Ready")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- PartySay отримує Text(1) та Arg(0); GameActions.SayParty(text, serial) адресує повідомлення переданому serial. Порядок спочатку ObjID, потім Msg.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Надсилає приватне повідомлення учаснику групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування
    # підтвердження немає.

    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.
    SendPartyMessage(UO.GetSerial("lasttarget"), "Ready")
End Sub

Sub SendPartyMessage(id, message)
    # ID повинен ставитись до потрібного учасника групи
    If id <> "0x00000000" And Len(message) > 0 Then
        UO.PartyPrivateMessageTo(id, message)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-PartyPrivateMessageTo) · [en](API-UO-PartyPrivateMessageTo-en) · [uk](API-UO-PartyPrivateMessageTo-uk) · [de](API-UO-PartyPrivateMessageTo-de) · [fr](API-UO-PartyPrivateMessageTo-fr) · [it](API-UO-PartyPrivateMessageTo-it) · [es](API-UO-PartyPrivateMessageTo-es) · [zh-tw](API-UO-PartyPrivateMessageTo-zh-tw) · [ja](API-UO-PartyPrivateMessageTo-ja) · [ko](API-UO-PartyPrivateMessageTo-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
