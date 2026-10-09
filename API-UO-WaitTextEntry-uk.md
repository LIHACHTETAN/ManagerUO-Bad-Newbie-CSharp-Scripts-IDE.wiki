# UO.WaitTextEntry

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Намагається записати текст у textentry поточного gump.

## Точний синтаксис

```text
UO.WaitTextEntry(Value:Any) -> Unit
```

## Параметри

- `Value` — Текст через ToString; зберігається як переданий.

## Повертає

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.
- Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.

### Внутрішні функції: від дзвінка до результату

Етапи нижче вказують реальні методи проекту та потік даних цієї команди. Функції скрипта визначено у прикладах.

#### 1. ExecuteClientApiCompatibility

Намагається записати текст у textentry поточного gump.

ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.

Вихідник проекту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 2. SetGumpValue

ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.

Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `SetGumpValue`.

#### 3. TrySetGumpValueUnsafe

Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.

Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Вихідник проекту: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функція `TrySetGumpValueUnsafe`.

Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.


## Приклади

### Прямий виклик

```vb
# Прямий виклик
#
# Намагається записати текст у textentry поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Намагається записати текст у textentry поточного gump.

    # Намагається записати текст у textentry поточного gump.
    UO.WaitTextEntry("Example")
End Sub
```

**Пояснення параметрів і виконання:**

- Намагається записати текст у textentry поточного gump.

### Явний варіант

```vb
# Явний варіант
#
# Намагається записати текст у textentry поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не
    # є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле
    # зіставляється з таким ID у реалізації gump.

    # ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.
    If UO.GetGumpsCount() > 0 Then
        UO.WaitTextEntry("Example")
    End If
End Sub
```

**Пояснення параметрів і виконання:**

- ExecuteClientApiCompatibility викликає SetGumpValue(-1, "textentry", -1, Text(0)). key=-1 не є звичайним нульовим індексом: запис можливий тільки якщо існуюче поле зіставляється з таким ID у реалізації gump.

### Повна допоміжна функція

```vb
# Повна допоміжна функція
#
# Намагається записати текст у textentry поточного gump.
#
# Unit - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

Sub Main()
    # Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає,
    # SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.

    # Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.
    UO.WaitTextEntry("Example")
    UO.Print("Check the target field in the current gump")
End Sub
```

**Пояснення параметрів і виконання:**

- Не чекає майбутній gump, не відкриває prompt та не реєструє hook. Якщо потрібного поля немає, SetGumpValue виводить повідомлення. Для відомого поля використовуйте SetGump із явним ID/індексом.

---

[ru](API-UO-WaitTextEntry) · [en](API-UO-WaitTextEntry-en) · [uk](API-UO-WaitTextEntry-uk) · [de](API-UO-WaitTextEntry-de) · [fr](API-UO-WaitTextEntry-fr) · [it](API-UO-WaitTextEntry-it) · [es](API-UO-WaitTextEntry-es) · [zh-tw](API-UO-WaitTextEntry-zh-tw) · [ja](API-UO-WaitTextEntry-ja) · [ko](API-UO-WaitTextEntry-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
