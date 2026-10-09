# UO.SetGump

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Змінює поле існуючого серверного gump.

## Точний синтаксис

```text
UO.SetGump(gumpId:Any, identifier:Any, key:Any, stateValue:Any) -> Unit
UO.SetGump(identifier:Any, key:Any, stateValue:Any) -> Unit
```

## Параметри

- `gumpId` — Лише форма з чотирма аргументами: serial/id чи нульовий індекс gump. Форма з трьома використовує -1 - вибраний/останній gump.
- `identifier` — Рядок "checkbox", "radio" або "textentry", регістр не важливий. Ім'я, що не підтримується, не змінює поле.
- `key` — Integer: спочатку елемент LocalSerial/ID, потім нульовий індекс серед елементів зазначеного виду. Немає елемента – повідомлення про помилку.
- `stateValue` — Для checkbox/radio: "checked", "true" без урахування регістру або ненульовий розпізнаний Integer включає; інше вимикає. Для textentry весь текст через ToString.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump і не реєструє очікування нового вікна hook.
- Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. SetGump

Змінює поле існуючого серверного gump.

SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump і не реєструє очікування нового вікна hook.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `SetGump`.

#### 2. SetGumpValue

SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump і не реєструє очікування нового вікна hook.

Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TrySetGumpValueUnsafe`.

Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Змінює поле існуючого серверного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Змінює поле існуючого серверного gump.

    # Змінює поле існуючого серверного gump.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("checkbox", 0, 1)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Змінює поле існуючого серверного gump.

### Явний варіант

```vb
# Явний варіант
#
# Змінює поле існуючого серверного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже
    # існуючого gump і не реєструє hook очікування нового вікна.

    # SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump і не реєструє очікування нового вікна hook.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump(0, "textentry", 0, "Example")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- SetGumpValue викликає TrySetGumpValue; при 0 виводить повідомлення. Змінює локальне поле вже існуючого gump і не реєструє очікування нового вікна hook.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Змінює поле існуючого серверного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді вибирайте
    # кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

    # Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.
    If UO.GetGumpsCount() > 0 Then
        UO.SetGump("radio", 0, "true")
        UO.SetGump("checkbox", 0, 0)
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- Зміна checkbox/textentry не надсилає відповідь серверу сама по собі. Для відповіді виберіть кнопку через SendGumpSelect/WaitGump; радіокнопки обробляються окремим видом.

---

[ru](API-UO-SetGump) · [en](API-UO-SetGump-en) · [uk](API-UO-SetGump-uk) · [de](API-UO-SetGump-de) · [fr](API-UO-SetGump-fr) · [it](API-UO-SetGump-it) · [es](API-UO-SetGump-es) · [zh-tw](API-UO-SetGump-zh-tw) · [ja](API-UO-SetGump-ja) · [ko](API-UO-SetGump-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
