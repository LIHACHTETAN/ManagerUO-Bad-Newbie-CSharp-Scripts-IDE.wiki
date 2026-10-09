# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Читає іменоване налаштування скрипту, наприклад затримку або режим роботи. Це сховище API, окреме від змінних BASIC.

## Точний синтаксис

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Параметри

- `name` — Ім’я короткої форми. Регістр важливий: "Loot" і "loot" — різні ключі. Це не шлях до файлу.
- `GlobalRegion` — GlobalRegion — власна мітка області, VarName — її ключ; обидва перетворюються на рядки без урахування регістру. Мітки 0 і 1 допустимі, але НЕ вмикають обмін між профілями чи серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `VarName` — GlobalRegion — власна мітка області, VarName — її ключ; обидва перетворюються на рядки без урахування регістру. Мітки 0 і 1 допустимі, але НЕ вмикають обмін між профілями чи серверне сховище. Не використовуйте роздільник U+001F у цих іменах.

## Повертає

Завжди String: GetGlobal(name) повертає текст або "N/A" за відсутності ключа. GetGlobal(GlobalRegion, VarName) фактично повертає текст або "", хоча зареєстрована як Any. Це не Boolean і не автоматично відновлене число.

## Поведінка

- Коротка форма і форма з областю — незалежні сховища поточного runtime. SetGlobal("x", value) не записує в GetGlobal(0, "x"). Знімок стану містить обидва, проте сам виклик не записує файл: це робить збереження профілю. Інші профілі не отримують значення автоматично. Глобальні VAR/Dim і GList — окремі механізми.
- Збережені "N/A" у короткій формі та "" у формі з областю неможливо відрізнити від відсутності лише через GetGlobal. Не використовуйте маркер відсутності як дані або заведіть окремий ключ наявності. Перевіряйте рядок перед перетворенням числа.
- Значення для запису. Коротка форма приймає String, Integer або Decimal, але зберігає рядок. Числові форми використовують поточну культуру .NET; для переносного запису передайте CStr(number). VarValue форми з областю також перетворюється на рядок.
- [UO.GetGlobal](API-UO-GetGlobal-uk) · [UO.SetGlobal](API-UO-SetGlobal-uk) · [UO.GListGet](API-UO-GListGet-uk)

### Внутрішні функції: від виклику до результату

Читає іменоване налаштування скрипту, наприклад затримку або режим роботи. Це сховище API, окреме від змінних BASIC.

#### 1. GetGlobal

name

Globals блокує словник на час операції. SetGlobal перетворює число на рядок і записує точний ключ; GetGlobal шукає точний ключ і повертає "N/A" за відсутності.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; функція `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility перетворює аргументи через Text і з’єднує область з ім’ям через U+001F. GlobalVariables не враховує регістр; запис замінює значення, читання відсутнього ключа повертає порожній рядок.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture копіює обидва словники у знімок. Restore викликає Globals.Replace для коротких імен і замінює GlobalVariables для областей. Різний регістр коротких імен зберігається; сам код не записує файл.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; функція `Capture`.

Збережені "N/A" у короткій формі та "" у формі з областю неможливо відрізнити від відсутності лише через GetGlobal. Не використовуйте маркер відсутності як дані або заведіть окремий ключ наявності. Перевіряйте рядок перед перетворенням числа.


## Приклади

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Читає іменоване налаштування скрипту, наприклад затримку або режим роботи. Це сховище API,
# окреме від змінних BASIC.
#
# Завжди String: GetGlobal(name) повертає текст або "N/A" за відсутності ключа.
# GetGlobal(GlobalRegion, VarName) фактично повертає текст або "", хоча зареєстрована як Any. Це
# не Boolean і не автоматично відновлене число.

SUB Main()
    # Затримка: manual.delay — ім’я; 350/600 — мілісекунди. IsNumeric перевіряє рядок перед Val.
    # WAIT призупиняє лише цей скрипт, а не змінює швидкість мережі.

    VAR text = UO.GetGlobal("manual.delay")
    VAR delayMs = 350
    IF text <> "N/A" AND IsNumeric(text) THEN
        VAR parsed = Val(text)
        IF parsed >= 50 AND parsed <= 5000 THEN
            delayMs = parsed
        END IF
    END IF
    WAIT(delayMs)
END SUB
```

**Пояснення параметрів і виконання:**

- Затримка: manual.delay — ім’я; 350/600 — мілісекунди. IsNumeric перевіряє рядок перед Val. WAIT призупиняє лише цей скрипт, а не змінює швидкість мережі.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Читає іменоване налаштування скрипту, наприклад затримку або режим роботи. Це сховище API,
# окреме від змінних BASIC.
#
# Завжди String: GetGlobal(name) повертає текст або "N/A" за відсутності ключа.
# GetGlobal(GlobalRegion, VarName) фактично повертає текст або "", хоча зареєстрована як Any. Це
# не Boolean і не автоматично відновлене число.

SUB Main()
    # Режим: manual і gather — різні області, mode — ключ. MANUAL/MODE знаходить manual/mode. Лише
    # режим hide викликає Hiding; SetGlobal сам не виконує ігрову дію.

    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Режим: manual і gather — різні області, mode — ключ. MANUAL/MODE знаходить manual/mode. Лише режим hide викликає Hiding; SetGlobal сам не виконує ігрову дію.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Читає іменоване налаштування скрипту, наприклад затримку або режим роботи. Це сховище API,
# окреме від змінних BASIC.
#
# Завжди String: GetGlobal(name) повертає текст або "N/A" за відсутності ключа.
# GetGlobal(GlobalRegion, VarName) фактично повертає текст або "", хоча зареєстрована як Any. Це
# не Boolean і не автоматично відновлене число.

SUB Main()
    # ReadDelay(name, fallback) наведена повністю: повертає запасні 350 мс, якщо значення відсутнє,
    # нечислове або поза межами 50–5000. Цикл має три очікування, а не нескінченні спроби.

    FOR VAR attempt = 1 TO 3
        WAIT(ReadDelay("manual.delay", 350))
    NEXT
END SUB

FUNCTION ReadDelay(name, fallback)
    VAR text = UO.GetGlobal(name)
    IF text = "N/A" THEN
        RETURN fallback
    END IF
    IF NOT IsNumeric(text) THEN
        RETURN fallback
    END IF
    VAR value = Val(text)
    IF value < 50 OR value > 5000 THEN
        RETURN fallback
    END IF
    RETURN value
END FUNCTION
```

**Пояснення параметрів і виконання:**

- ReadDelay(name, fallback) наведена повністю: повертає запасні 350 мс, якщо значення відсутнє, нечислове або поза межами 50–5000. Цикл має три очікування, а не нескінченні спроби.

---

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
