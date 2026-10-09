# UO.ShutdownWindows

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Завжди відхиляє спробу вимкнення Windows зі скрипту.

## Точний синтаксис

```text
UO.ShutdownWindows(state:Any) -> Unit
```

## Параметри

- `state` — Аргумент Legacy збережений у сигнатурі, але не використовується: будь-який виклик блокується.

## Повертає

Нормального результату немає: NativeSubrutineException із повідомленням "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

## Поведінка

- ExecuteLegacyManualAlias відразу кидає виняток. Ні вимкнення, ні перезавантаження, ні запуску зовнішнього процесу не виконується.
- Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Завжди відхиляє спробу вимкнення Windows зі скрипту.

Нормального результату немає: NativeSubrutineException із повідомленням "shutdownwindows is intentionally blocked: scripts may not shut down Windows."

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Завжди відхиляє спробу вимкнення Windows зі скрипту.
#
# Нормального результату немає: NativeSubrutineException з повідомленням "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Завжди відхиляє спробу вимкнення Windows зі скрипту.

    # Завжди відхиляє спробу вимкнення Windows зі скрипту.
    UO.ShutdownWindows(0)
End Sub
```

**Пояснення параметрів і виконання:**

- Завжди відхиляє спробу вимкнення Windows зі скрипту.

### Явний варіант

```vb
# Явний варіант
#
# Завжди відхиляє спробу вимкнення Windows зі скрипту.
#
# Нормального результату немає: NativeSubrutineException з повідомленням "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # ExecuteLegacyManualAlias відразу кидає виняток. Ні вимикання, ні перезавантаження, ні запуску
    # зовнішнього процесу не виконується.

    # ExecuteLegacyManualAlias відразу кидає виняток. Ні вимкнення, ні перезавантаження, ні запуску зовнішнього процесу не виконується.
    UO.ShutdownWindows(1)
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias відразу кидає виняток. Ні вимкнення, ні перезавантаження, ні запуску зовнішнього процесу не виконується.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Завжди відхиляє спробу вимкнення Windows зі скрипту.
#
# Нормального результату немає: NativeSubrutineException з повідомленням "shutdownwindows is
# intentionally blocked: scripts may not shut down Windows."

Sub Main()
    # Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх
    # не можна використовувати як умову успішного вимкнення.

    # Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.
    UO.Print("The next command is expected to fail")
    UO.ShutdownWindows(0)
End Sub
```

**Пояснення параметрів і виконання:**

- Усі три приклади навмисно показують заборонені дзвінки та при запуску завершуються помилкою. Їх не можна використовувати як умову успішного вимкнення.

---

[ru](API-UO-ShutdownWindows) · [en](API-UO-ShutdownWindows-en) · [uk](API-UO-ShutdownWindows-uk) · [de](API-UO-ShutdownWindows-de) · [fr](API-UO-ShutdownWindows-fr) · [it](API-UO-ShutdownWindows-it) · [es](API-UO-ShutdownWindows-es) · [zh-tw](API-UO-ShutdownWindows-zh-tw) · [ja](API-UO-ShutdownWindows-ja) · [ko](API-UO-ShutdownWindows-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
