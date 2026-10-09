# UO.PartyDeclineInvite

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Відхиляє збережене запрошення до групи.

## Точний синтаксис

```text
UO.PartyDeclineInvite() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення дії немає.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Відхиляє збережене запрошення до групи.

PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення дії немає.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyDeclineInvite

PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення дії немає.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyDeclineInvite`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Відхиляє збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Відхиляє збережене запрошення до групи.

    # Відхиляє збережене запрошення до групи.
    UO.PartyDeclineInvite()
End Sub
```

**Пояснення параметрів і виконання:**

- Відхиляє збережене запрошення до групи.

### Явний варіант

```vb
# Явний варіант
#
# Відхиляє збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter.
    # Без запрошення дії немає.

    # PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення дії немає.
    UO.PartyDeclineInvite()
    UO.Print(UO.InParty())
End Sub
```

**Пояснення параметрів і виконання:**

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення дії немає.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Відхиляє збережене запрошення до групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.PartyDeclineInvite()
    UO.Wait(500)
    UO.Print(UO.GetArrayLength(UO.PartyMembersList()))
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-PartyDeclineInvite) · [en](API-UO-PartyDeclineInvite-en) · [uk](API-UO-PartyDeclineInvite-uk) · [de](API-UO-PartyDeclineInvite-de) · [fr](API-UO-PartyDeclineInvite-fr) · [it](API-UO-PartyDeclineInvite-it) · [es](API-UO-PartyDeclineInvite-es) · [zh-tw](API-UO-PartyDeclineInvite-zh-tw) · [ja](API-UO-PartyDeclineInvite-ja) · [ko](API-UO-PartyDeclineInvite-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
