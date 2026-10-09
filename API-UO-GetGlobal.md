# UO.GetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает именованную настройку скрипта, например задержку или выбранный режим работы. Это отдельное хранилище API, а не чтение переменной BASIC.

## Точный синтаксис

```text
UO.GetGlobal(GlobalRegion:Any, VarName:Any) -> Any
UO.GetGlobal(name:String) -> String
```

## Параметры

- `name` — Имя в короткой форме. Регистр важен: "Loot" и "loot" — разные ключи. Это не путь к файлу.
- `GlobalRegion` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.
- `VarName` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.

## Возвращает

Всегда String: GetGlobal(name) возвращает сохранённую строку или "N/A", если ключ отсутствует. GetGlobal(GlobalRegion, VarName) фактически возвращает строку или "" при отсутствии, хотя зарегистрирована как Any. Это не Boolean и не автоматически восстановленное число.

## Поведение

- Короткая форма и форма с регионом — два независимых хранилища в текущем состоянии runtime. SetGlobal("x", value) не записывает в GetGlobal(0, "x"). Снимок состояния включает оба хранилища, однако сам вызов не сохраняет файл: запись на диск выполняет механизм сохранения профиля. Другой профиль не получает эти значения автоматически. Глобальные VAR/Dim и GList — отдельные механизмы.
- Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.
- Сохраняемое значение. Короткая форма принимает String, Integer или Decimal, но хранит строку. Числовая короткая форма использует текущую культуру .NET; для переносимых чисел передайте CStr(number). VarValue в форме с регионом тоже преобразуется в строку.
- [UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GListGet](API-UO-GListGet)

### Внутренние функции: от вызова до результата

Читает именованную настройку скрипта, например задержку или выбранный режим работы. Это отдельное хранилище API, а не чтение переменной BASIC.

#### 1. GetGlobal

name

Globals защищает словарь блокировкой. SetGlobal преобразует число в строку и записывает точный ключ; GetGlobal ищет точный ключ и возвращает "N/A" при отсутствии.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; функция `GetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName

ExecuteClientApiCompatibility преобразует аргументы через Text и соединяет область с именем разделителем U+001F. Словарь GlobalVariables сравнивает ключи без учёта регистра; запись заменяет значение, чтение отсутствующего ключа даёт пустую строку.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture копирует оба словаря в снимок. Restore вызывает Globals.Replace для коротких имён и заменяет GlobalVariables для областей. Регистр разных коротких имён сохраняется; сам этот код не записывает файл.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; функция `Capture`.

Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.


## Примеры

### GetGlobal — 1

```vb
# GetGlobal — 1
#
# Читает именованную настройку скрипта, например задержку или выбранный режим работы. Это
# отдельное хранилище API, а не чтение переменной BASIC.
#
# Всегда String: GetGlobal(name) возвращает сохранённую строку или "N/A", если ключ отсутствует.
# GetGlobal(GlobalRegion, VarName) фактически возвращает строку или "" при отсутствии, хотя
# зарегистрирована как Any. Это не Boolean и не автоматически восстановленное число.

SUB Main()
    # Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric
    # проверяет её перед Val. WAIT приостанавливает только этот скрипт. Пример не меняет скорость
    # сети.

    # Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric проверяет её перед Val. WAIT приостанавливает только этот скрипт. Пример не меняет скорость сети.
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

**Разбор параметров и выполнения:**

- Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric проверяет её перед Val. WAIT приостанавливает только этот скрипт. Пример не меняет скорость сети.

### GetGlobal — 2

```vb
# GetGlobal — 2
#
# Читает именованную настройку скрипта, например задержку или выбранный режим работы. Это
# отдельное хранилище API, а не чтение переменной BASIC.
#
# Всегда String: GetGlobal(name) возвращает сохранённую строку или "N/A", если ключ отсутствует.
# GetGlobal(GlobalRegion, VarName) фактически возвращает строку или "" при отсутствии, хотя
# зарегистрирована как Any. Это не Boolean и не автоматически восстановленное число.

SUB Main()
    # Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит
    # manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не
    # выполняет.

    # Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не выполняет.
    UO.SetGlobal("manual", "mode", "hide")
    UO.SetGlobal("gather", "mode", "idle")
    VAR mode = UO.GetGlobal("MANUAL", "MODE")
    IF mode = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не выполняет.

### GetGlobal — 3

```vb
# GetGlobal — 3
#
# Читает именованную настройку скрипта, например задержку или выбранный режим работы. Это
# отдельное хранилище API, а не чтение переменной BASIC.
#
# Всегда String: GetGlobal(name) возвращает сохранённую строку или "N/A", если ключ отсутствует.
# GetGlobal(GlobalRegion, VarName) фактически возвращает строку или "" при отсутствии, хотя
# зарегистрирована как Any. Это не Boolean и не автоматически восстановленное число.

SUB Main()
    # ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей,
    # нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками
    # ожидания, не бесконечный.

    # ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей, нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками ожидания, не бесконечный.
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

**Разбор параметров и выполнения:**

- ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей, нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками ожидания, не бесконечный.

---

[ru](API-UO-GetGlobal) · [en](API-UO-GetGlobal-en) · [uk](API-UO-GetGlobal-uk) · [de](API-UO-GetGlobal-de) · [fr](API-UO-GetGlobal-fr) · [it](API-UO-GetGlobal-it) · [es](API-UO-GetGlobal-es) · [zh-tw](API-UO-GetGlobal-zh-tw) · [ja](API-UO-GetGlobal-ja) · [ko](API-UO-GetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
