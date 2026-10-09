# UO.UseSelfPaperdollScroll

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

## Точний синтаксис

```text
UO.UseSelfPaperdollScroll() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. UseObject

ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `UseObject`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

    # Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
    UO.UseSelfPaperdollScroll()
End Sub
```

**Пояснення параметрів і виконання:**

- Використовує поточний персонаж, зазвичай відкриваючи paperdoll.

### Явний варіант

```vb
# Явний варіант
#
# Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання
    # або натискання елемента paperdoll; це звичайний запит UseObject для self.

    # ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.
    If UO.Self() <> 0 Then
        UO.UseSelfPaperdollScroll()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility викликає bridge.UseObject(bridge.Self). Немає окремого читання чи натискання елемента paperdoll; це звичайний запит UseObject для self.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Використовує поточний персонаж, зазвичай відкриваючи paperdoll.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.UseSelfPaperdollScroll()
    UO.Wait(500)
    UO.Print(UO.Name())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-UseSelfPaperdollScroll) · [en](API-UO-UseSelfPaperdollScroll-en) · [uk](API-UO-UseSelfPaperdollScroll-uk) · [de](API-UO-UseSelfPaperdollScroll-de) · [fr](API-UO-UseSelfPaperdollScroll-fr) · [it](API-UO-UseSelfPaperdollScroll-it) · [es](API-UO-UseSelfPaperdollScroll-es) · [zh-tw](API-UO-UseSelfPaperdollScroll-zh-tw) · [ja](API-UO-UseSelfPaperdollScroll-ja) · [ko](API-UO-UseSelfPaperdollScroll-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
