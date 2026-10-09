# UO.InviteToParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запрошує запрошення персонажа до групи.

## Точний синтаксис

```text
UO.InviteToParty(ObjID:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запрошує запрошення персонажа до групи.

PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyInvite

PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyInvite`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запрошує запрошення персонажа до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запрошує запрошення персонажа до групи.

    # Запрошує запрошення персонажа до групи.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Запрошує запрошення персонажа до групи.

### Явний варіант

```vb
# Явний варіант
#
# Запрошує запрошення персонажа до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyInvite ставить serial через _manager.QueueTarget, потім викликає
    # RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит
    # запрошення.

    # PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- PartyInvite ставить serial через _manager.QueueTarget, потім викликає RequestPartyInviteByTarget. Спочатку готується черга мети, потім надсилається запит запрошення.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запрошує запрошення персонажа до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування
    # підтвердження немає.

    # Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.
    ApplyToLoaded(UO.GetSerial("lasttarget"))
End Sub

Sub ApplyToLoaded(id)
    # Exists перевіряє лише локальне завантаження об'єкта
    If UO.Exists(id) Then
        UO.InviteToParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-InviteToParty) · [en](API-UO-InviteToParty-en) · [uk](API-UO-InviteToParty-uk) · [de](API-UO-InviteToParty-de) · [fr](API-UO-InviteToParty-fr) · [it](API-UO-InviteToParty-it) · [es](API-UO-InviteToParty-es) · [zh-tw](API-UO-InviteToParty-zh-tw) · [ja](API-UO-InviteToParty-ja) · [ko](API-UO-InviteToParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
