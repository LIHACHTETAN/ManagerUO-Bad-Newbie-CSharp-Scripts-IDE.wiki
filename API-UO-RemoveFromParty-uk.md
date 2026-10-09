# UO.RemoveFromParty

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує видалення учасника групи serial.

## Точний синтаксис

```text
UO.RemoveFromParty(ObjID:Any) -> Unit
```

## Параметри

- `id` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `ObjID` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `serialOrName` — Serial/ID об'єкта: Integer, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує видалення учасника групи serial.

PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyRemove

PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyRemove`.

Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує видалення учасника групи serial.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує видалення учасника групи serial.

    # Запитує видалення учасника групи serial.
    Dim id = UO.GetSerial("lasttarget")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує видалення учасника групи serial.

### Явний варіант

```vb
# Явний варіант
#
# Запитує видалення учасника групи serial.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та
    # сервера; Список учасників не змінюється цією командою синхронно.

    # PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.
    Dim id = UO.GetSerial("self")
    If UO.Exists(id) Then
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- PartyRemove викликає RequestPartyRemoveMember. Дозвіл залежить від ролі поточного персонажа та сервера; Список учасників не змінюється цією командою синхронно.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує видалення учасника групи serial.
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
        UO.RemoveFromParty(id)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

---

[ru](API-UO-RemoveFromParty) · [en](API-UO-RemoveFromParty-en) · [uk](API-UO-RemoveFromParty-uk) · [de](API-UO-RemoveFromParty-de) · [fr](API-UO-RemoveFromParty-fr) · [it](API-UO-RemoveFromParty-it) · [es](API-UO-RemoveFromParty-es) · [zh-tw](API-UO-RemoveFromParty-zh-tw) · [ja](API-UO-RemoveFromParty-ja) · [ko](API-UO-RemoveFromParty-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
