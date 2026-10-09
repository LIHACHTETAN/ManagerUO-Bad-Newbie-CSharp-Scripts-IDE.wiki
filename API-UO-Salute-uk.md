# UO.Salute

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Запитує анімацію привітання.

## Точний синтаксис

```text
UO.Salute() -> Unit
```

## Параметри

Параметрів немає.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, що не текст UO.Say.
- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Запитує анімацію привітання.

Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, що не текст UO.Say.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. Salute

Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, що не текст UO.Say.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `Salute`.

У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Запитує анімацію привітання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Запитує анімацію привітання.

    # Запитує анімацію привітання.
    UO.Salute()
End Sub
```

**Пояснення параметрів і виконання:**

- Запитує анімацію привітання.

### Явний варіант

```vb
# Явний варіант
#
# Запитує анімацію привітання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, не
    # Текст UO.Say.

    # Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, що не текст UO.Say.
    If UO.IsOnline() Then
        UO.Salute()
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Salute викликає GameActions.EmoteAction("salute") через Invoke. Це дія персонажа, що не текст UO.Say.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Запитує анімацію привітання.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту
    # сервером.

    # У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.
    UO.Salute()
    UO.Wait(1000)
    UO.Print("Salute requested")
End Sub
```

**Пояснення параметрів і виконання:**

- У прикладах WAIT задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

---

[ru](API-UO-Salute) · [en](API-UO-Salute-en) · [uk](API-UO-Salute-uk) · [de](API-UO-Salute-de) · [fr](API-UO-Salute-fr) · [it](API-UO-Salute-it) · [es](API-UO-Salute-es) · [zh-tw](API-UO-Salute-zh-tw) · [ja](API-UO-Salute-ja) · [ko](API-UO-Salute-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
