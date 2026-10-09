# UO.StopBoat

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує зупинку руху човна.

## Точний синтаксис

```text
UO.StopBoat() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує зупинку руху човна.

StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. StopBoat

StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `StopBoat`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує зупинку руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує зупинку руху човна.

    # Запитує зупинку руху човна.
    UO.StopBoat()
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує зупинку руху човна.

### Явний варіант

```vb
# Явний варіант
#
# Запитує зупинку руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без
    # Player) та speed=0. Запит не повертає серверне положення човна.

    # StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.
    If UO.IsOnline() Then
        UO.StopBoat()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- StopBoat викликає BoatMovingManager.MoveRequest з напрямком Player.Direction (або North без Player) та speed=0. Запит не повертає серверне положення човна.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує зупинку руху човна.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.StopBoat()
    UO.Wait(250)
    UO.Print(UO.GetX())
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-StopBoat) · [en](API-UO-StopBoat-en) · [uk](API-UO-StopBoat-uk) · [de](API-UO-StopBoat-de) · [fr](API-UO-StopBoat-fr) · [it](API-UO-StopBoat-it) · [es](API-UO-StopBoat-es) · [zh-tw](API-UO-StopBoat-zh-tw) · [ja](API-UO-StopBoat-ja) · [ko](API-UO-StopBoat-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
