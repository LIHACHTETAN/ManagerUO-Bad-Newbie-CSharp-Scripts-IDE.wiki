# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: uk -->

Записує іменоване налаштування для UO.GetGlobal. Повторний запис того самого ключа замінює значення.

## Точний синтаксис

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Параметри

- `name` — Ім’я короткої форми. Регістр важливий: "Loot" і "loot" — різні ключі. Це не шлях до файлу.
- `GlobalRegion` — GlobalRegion — власна мітка області, VarName — її ключ; обидва перетворюються на рядки без урахування регістру. Мітки 0 і 1 допустимі, але НЕ вмикають обмін між профілями чи серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `VarName` — GlobalRegion — власна мітка області, VarName — її ключ; обидва перетворюються на рядки без урахування регістру. Мітки 0 і 1 допустимі, але НЕ вмикають обмін між профілями чи серверне сховище. Не використовуйте роздільник U+001F у цих іменах.
- `value` — Значення для запису. Коротка форма приймає String, Integer або Decimal, але зберігає рядок. Числові форми використовують поточну культуру .NET; для переносного запису передайте CStr(number). VarValue форми з областю також перетворюється на рядок.
- `VarValue` — Значення для запису. Коротка форма приймає String, Integer або Decimal, але зберігає рядок. Числові форми використовують поточну культуру .NET; для переносного запису передайте CStr(number). VarValue форми з областю також перетворюється на рядок.

## Повертає

Unit — значення не повертається. Викликайте окремим рядком, без присвоєння результату чи порівняння з TRUE.

## Поведінка

- Коротка форма і форма з областю — незалежні сховища поточного runtime. SetGlobal("x", value) не записує в GetGlobal(0, "x"). Знімок стану містить обидва, проте сам виклик не записує файл: це робить збереження профілю. Інші профілі не отримують значення автоматично. Глобальні VAR/Dim і GList — окремі механізми.
- Збережені "N/A" у короткій формі та "" у формі з областю неможливо відрізнити від відсутності лише через GetGlobal. Не використовуйте маркер відсутності як дані або заведіть окремий ключ наявності. Перевіряйте рядок перед перетворенням числа.
- Значення для запису. Коротка форма приймає String, Integer або Decimal, але зберігає рядок. Числові форми використовують поточну культуру .NET; для переносного запису передайте CStr(number). VarValue форми з областю також перетворюється на рядок.
- [UO.GetGlobal](API-UO-GetGlobal-uk) · [UO.SetGlobal](API-UO-SetGlobal-uk) · [UO.GListGet](API-UO-GListGet-uk)
- У звичайному клієнтському host ці дані стану походять з GetPersistentState менеджера та спільні для скриптів/чату/макросів одного світу/профілю, а не належать одному скрипту. Інший процес або явно окремий InjectionRuntimeState має інший стан. Завантаження/очищення профілю може його замінити; збережені serial потребують перевірки у завантаженому світі.

### Внутрішні функції: від виклику до результату

Записує іменоване налаштування для UO.GetGlobal. Повторний запис того самого ключа замінює значення.

#### 1. SetGlobal

name, value

Globals блокує словник на час операції. SetGlobal перетворює число на рядок і записує точний ключ; GetGlobal шукає точний ключ і повертає "N/A" за відсутності.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; функція `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility перетворює аргументи через Text і з’єднує область з ім’ям через U+001F. GlobalVariables не враховує регістр; запис замінює значення, читання відсутнього ключа повертає порожній рядок.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функція `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture копіює обидва словники у знімок. Restore викликає Globals.Replace для коротких імен і замінює GlobalVariables для областей. Різний регістр коротких імен зберігається; сам код не записує файл.

Код проєкту: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; функція `Capture`.

Збережені "N/A" у короткій формі та "" у формі з областю неможливо відрізнити від відсутності лише через GetGlobal. Не використовуйте маркер відсутності як дані або заведіть окремий ключ наявності. Перевіряйте рядок перед перетворенням числа.


## Приклади

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Записує іменоване налаштування для UO.GetGlobal. Повторний запис того самого ключа замінює
# значення.
#
# Unit — значення не повертається. Викликайте окремим рядком, без присвоєння результату чи
# порівняння з TRUE.

SUB Main()
    # Затримка: manual.delay — ім’я; 350/600 — мілісекунди. IsNumeric перевіряє рядок перед Val.
    # WAIT призупиняє лише цей скрипт, а не змінює швидкість мережі.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Затримка: manual.delay — ім’я; 350/600 — мілісекунди. IsNumeric перевіряє рядок перед Val. WAIT призупиняє лише цей скрипт, а не змінює швидкість мережі.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Записує іменоване налаштування для UO.GetGlobal. Повторний запис того самого ключа замінює
# значення.
#
# Unit — значення не повертається. Викликайте окремим рядком, без присвоєння результату чи
# порівняння з TRUE.

SUB Main()
    # Режим: manual і gather — різні області, mode — ключ. MANUAL/MODE знаходить manual/mode. Лише
    # режим hide викликає Hiding; SetGlobal сам не виконує ігрову дію.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Пояснення параметрів і виконання:**

- Режим: manual і gather — різні області, mode — ключ. MANUAL/MODE знаходить manual/mode. Лише режим hide викликає Hiding; SetGlobal сам не виконує ігрову дію.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Записує іменоване налаштування для UO.GetGlobal. Повторний запис того самого ключа замінює
# значення.
#
# Unit — значення не повертається. Викликайте окремим рядком, без присвоєння результату чи
# порівняння з TRUE.

SUB Main()
    # ReadDelay(name, fallback) наведена повністю: повертає запасні 350 мс, якщо значення відсутнє,
    # нечислове або поза межами 50–5000. Цикл має три очікування, а не нескінченні спроби.

    UO.SetGlobal("manual.delay", "invalid")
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

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
