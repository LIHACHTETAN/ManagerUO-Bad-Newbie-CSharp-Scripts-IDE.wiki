# UO.WaitGumpEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює до трьох полів textentry у поточного gump.

## Точний синтаксис

```text
UO.WaitGumpEntry(index:Any, text:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any) -> Unit
UO.WaitGumpEntry(index:Any, text:Any, index2:Any, text2:Any, index3:Any, text3:Any) -> Unit
```

## Параметри

- `index` — Integer ID елемента чи нульовий індекс, як і SetGump. Аргументи йдуть парами: selector, value.
- `index2` — Integer ID елемента чи нульовий індекс, як і SetGump. Аргументи йдуть парами: selector, value.
- `index3` — Integer ID елемента чи нульовий індекс, як і SetGump. Аргументи йдуть парами: selector, value.
- `state` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text2` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `state3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.
- `text3` — Значення поля через ToString. Checkbox включає "checked"/"true"/ненульове число; textentry приймає текст.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.
- Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Змінює до трьох полів textentry у поточного gump.

ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TrySetGumpValueUnsafe`.

Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює до трьох полів textentry у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює до трьох полів textentry у поточного gump.

    # Змінює до трьох полів textentry у поточного gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "Example")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює до трьох полів textentry у поточного gump.

### Явний варіант

```vb
# Явний варіант
#
# Змінює до трьох полів textentry у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1,
    # "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

    # ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "textentry", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює до трьох полів textentry у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. При
    # без поля виводиться помилка. Відповідь кнопкою не надсилається.

    # Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpEntry(0, "First", 1, "Second", 2, "Third")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

---

[ru](API-UO-WaitGumpEntry) · [en](API-UO-WaitGumpEntry-en) · [uk](API-UO-WaitGumpEntry-uk) · [de](API-UO-WaitGumpEntry-de) · [fr](API-UO-WaitGumpEntry-fr) · [it](API-UO-WaitGumpEntry-it) · [es](API-UO-WaitGumpEntry-es) · [zh-tw](API-UO-WaitGumpEntry-zh-tw) · [ja](API-UO-WaitGumpEntry-ja) · [ko](API-UO-WaitGumpEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
