# UO.ReqVirtuesGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запрошує вікно чеснот персонажа.

## Точний синтаксис

```text
UO.ReqVirtuesGump() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- RequestVirtuesGump за наявності Player викликає ReplyGump із gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запрошує вікно чеснот персонажа.

RequestVirtuesGump за наявності Player викликає ReplyGump із gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. RequestVirtuesGump

RequestVirtuesGump за наявності Player викликає ReplyGump із gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `RequestVirtuesGump`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запрошує вікно чеснот персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запрошує вікно чеснот персонажа.

    # Запрошує вікно чеснот персонажа.
    UO.ReqVirtuesGump()
End Sub
```

**Пояснення параметрів і виконання:**

- Запрошує вікно чеснот персонажа.

### Явний варіант

```vb
# Явний варіант
#
# Запрошує вікно чеснот персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # RequestVirtuesGump за наявності Player викликає ReplyGump з gumpID=0x1CD, button=1 та serial
    # персонажа. Без Player запиту немає.

    # RequestVirtuesGump за наявності Player викликає ReplyGump із gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.
    If UO.Self() <> 0 Then
        UO.ReqVirtuesGump()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- RequestVirtuesGump за наявності Player викликає ReplyGump із gumpID=0x1CD, button=1 та serial персонажа. Без Player запиту немає.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запрошує вікно чеснот персонажа.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.ReqVirtuesGump()
    UO.Wait(500)
    UO.Print(UO.GetGumpsCount())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-ReqVirtuesGump) · [en](API-UO-ReqVirtuesGump-en) · [uk](API-UO-ReqVirtuesGump-uk) · [de](API-UO-ReqVirtuesGump-de) · [fr](API-UO-ReqVirtuesGump-fr) · [it](API-UO-ReqVirtuesGump-it) · [es](API-UO-ReqVirtuesGump-es) · [zh-tw](API-UO-ReqVirtuesGump-zh-tw) · [ja](API-UO-ReqVirtuesGump-ja) · [ko](API-UO-ReqVirtuesGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
