# UO.PartyLeave

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує вихід поточного персонажа із групи.

## Точний синтаксис

```text
UO.PartyLeave() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не надсилає.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує вихід поточного персонажа із групи.

PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не надсилає.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. PartyLeave

PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не надсилає.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `PartyLeave`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує вихід поточного персонажа із групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує вихід поточного персонажа із групи.

    # Запитує вихід поточного персонажа із групи.
    UO.PartyLeave()
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує вихід поточного персонажа із групи.

### Явний варіант

```vb
# Явний варіант
#
# Запитує вихід поточного персонажа із групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player
    # нічого не посилає.

    # PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не надсилає.
    If UO.InParty() Then
        UO.PartyLeave()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не надсилає.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує вихід поточного персонажа із групи.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.PartyLeave()
    UO.Wait(500)
    UO.Print(UO.InParty())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-PartyLeave) · [en](API-UO-PartyLeave-en) · [uk](API-UO-PartyLeave-uk) · [de](API-UO-PartyLeave-de) · [fr](API-UO-PartyLeave-fr) · [it](API-UO-PartyLeave-it) · [es](API-UO-PartyLeave-es) · [zh-tw](API-UO-PartyLeave-zh-tw) · [ja](API-UO-PartyLeave-ja) · [ko](API-UO-PartyLeave-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
