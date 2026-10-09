# UO.PartyAcceptInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Приймає збережене запрошення до групи.

## Точний синтаксис

```text
UO.PartyAcceptInvite() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter і очищає Inviter. Без запрошення дії немає.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Приймає збережене запрошення до групи.

PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter і очищає Inviter. Без запрошення дії немає.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyAcceptInvite

PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter і очищає Inviter. Без запрошення дії немає.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyAcceptInvite`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Приймає збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Приймає збережене запрошення до групи.

    # Приймає збережене запрошення до групи.
    UO.PartyAcceptInvite()
End Sub
```

**Пояснення параметрів і виконання:**

- Приймає збережене запрошення до групи.

### Явний варіант

```vb
# Явний варіант
#
# Приймає збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально
    # привласнює Leader=Inviter та очищає Inviter. Без запрошення дії немає.

    # PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter і очищає Inviter. Без запрошення дії немає.
    UO.PartyAcceptInvite()
    UO.Print(UO.InParty())
End Sub
```

**Пояснення параметрів і виконання:**

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter і очищає Inviter. Без запрошення дії немає.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Приймає збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.PartyAcceptInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-PartyAcceptInvite) · [en](API-UO-PartyAcceptInvite-en) · [uk](API-UO-PartyAcceptInvite-uk) · [de](API-UO-PartyAcceptInvite-de) · [fr](API-UO-PartyAcceptInvite-fr) · [it](API-UO-PartyAcceptInvite-it) · [es](API-UO-PartyAcceptInvite-es) · [zh-tw](API-UO-PartyAcceptInvite-zh-tw) · [ja](API-UO-PartyAcceptInvite-ja) · [ko](API-UO-PartyAcceptInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
