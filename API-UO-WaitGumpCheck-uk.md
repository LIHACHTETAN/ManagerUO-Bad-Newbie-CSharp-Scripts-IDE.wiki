# UO.WaitGumpCheck

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює до трьох полів checkbox у поточного gump.

## Точний синтаксис

```text
UO.WaitGumpCheck(index:Any, state:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any) -> Unit
UO.WaitGumpCheck(index:Any, state:Any, index2:Any, state2:Any, index3:Any, state3:Any) -> Unit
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

- ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.
- Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteLegacyManualAlias

Змінює до трьох полів checkbox у поточного gump.

ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteLegacyManualAlias`.

#### 2. SetGumpValue

ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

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
# Змінює до трьох полів checkbox у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює до трьох полів checkbox у поточного gump.

    # Змінює до трьох полів checkbox у поточного gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює до трьох полів checkbox у поточного gump.

### Явний варіант

```vb
# Явний варіант
#
# Змінює до трьох полів checkbox у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1,
    # "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

    # ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteLegacyManualAlias проходить аргументи по парах і кожної викликає SetGumpValue(-1, "checkbox", selector, value). Всі зареєстровані форми - 2, 4 або 6 аргументів.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює до трьох полів checkbox у поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. При
    # без поля виводиться помилка. Відповідь кнопкою не надсилається.

    # Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitGumpCheck(0, 1, 1, 0, 2, 1)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Назва Wait не означає очікування: тут немає блокування та немає черги для майбутнього gump. За відсутності поля виводиться помилка. Відповідь кнопкою не надсилається.

---

[ru](API-UO-WaitGumpCheck) · [en](API-UO-WaitGumpCheck-en) · [uk](API-UO-WaitGumpCheck-uk) · [de](API-UO-WaitGumpCheck-de) · [fr](API-UO-WaitGumpCheck-fr) · [it](API-UO-WaitGumpCheck-it) · [es](API-UO-WaitGumpCheck-es) · [zh-tw](API-UO-WaitGumpCheck-zh-tw) · [ja](API-UO-WaitGumpCheck-ja) · [ko](API-UO-WaitGumpCheck-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
