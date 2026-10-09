# UO.HelpRequest

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує серверне меню допомоги.

## Точний синтаксис

```text
UO.HelpRequest() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає GameActions.RequestHelp. Зміст меню визначається сервером.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує серверне меню допомоги.

ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає GameActions.RequestHelp. Зміст меню визначається сервером.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. HelpRequest

ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає GameActions.RequestHelp. Зміст меню визначається сервером.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `HelpRequest`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує серверне меню допомоги.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує серверне меню допомоги.

    # Запитує серверне меню допомоги.
    UO.HelpRequest()
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує серверне меню допомоги.

### Явний варіант

```vb
# Явний варіант
#
# Запитує серверне меню допомоги.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає
    # GameActions.RequestHelp. Зміст меню визначається сервером.

    # ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає GameActions.RequestHelp. Зміст меню визначається сервером.
    If UO.IsOnline() Then
        UO.HelpRequest()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility викликає HelpRequest, який через Invoke передає GameActions.RequestHelp. Зміст меню визначається сервером.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує серверне меню допомоги.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    If UO.IsOnline() Then
        UO.HelpRequest()
        UO.Print("Help requested")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-HelpRequest) · [en](API-UO-HelpRequest-en) · [uk](API-UO-HelpRequest-uk) · [de](API-UO-HelpRequest-de) · [fr](API-UO-HelpRequest-fr) · [it](API-UO-HelpRequest-it) · [es](API-UO-HelpRequest-es) · [zh-tw](API-UO-HelpRequest-zh-tw) · [ja](API-UO-HelpRequest-ja) · [ko](API-UO-HelpRequest-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
