# UO.SetGlobal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная запись заменяет значение того же ключа.

## Точный синтаксис

```text
UO.SetGlobal(GlobalRegion:Any, VarName:Any, VarValue:Any) -> Unit
UO.SetGlobal(name:String, value:Decimal) -> Unit
UO.SetGlobal(name:String, value:Integer) -> Unit
UO.SetGlobal(name:String, value:String) -> Unit
```

## Параметры

- `name` — Имя в короткой форме. Регистр важен: "Loot" и "loot" — разные ключи. Это не путь к файлу.
- `GlobalRegion` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.
- `VarName` — GlobalRegion — пользовательская метка области, VarName — имя внутри неё; оба преобразуются в строки. В этой форме регистр обеих частей не важен. Метки 0 и 1 допустимы, но НЕ включают обмен между профилями и НЕ выбирают серверное хранилище. Не используйте управляющий разделитель U+001F в этих именах.
- `value` — Сохраняемое значение. Короткая форма принимает String, Integer или Decimal, но хранит строку. Числовая короткая форма использует текущую культуру .NET; для переносимых чисел передайте CStr(number). VarValue в форме с регионом тоже преобразуется в строку.
- `VarValue` — Сохраняемое значение. Короткая форма принимает String, Integer или Decimal, но хранит строку. Числовая короткая форма использует текущую культуру .NET; для переносимых чисел передайте CStr(number). VarValue в форме с регионом тоже преобразуется в строку.

## Возвращает

Unit — возвращаемого значения нет. Вызывайте отдельной строкой, без присваивания результата и сравнения с TRUE.

## Поведение

- Короткая форма и форма с регионом — два независимых хранилища в текущем состоянии runtime. SetGlobal("x", value) не записывает в GetGlobal(0, "x"). Снимок состояния включает оба хранилища, однако сам вызов не сохраняет файл: запись на диск выполняет механизм сохранения профиля. Другой профиль не получает эти значения автоматически. Глобальные VAR/Dim и GList — отдельные механизмы.
- Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.
- Сохраняемое значение. Короткая форма принимает String, Integer или Decimal, но хранит строку. Числовая короткая форма использует текущую культуру .NET; для переносимых чисел передайте CStr(number). VarValue в форме с регионом тоже преобразуется в строку.
- [UO.GetGlobal](API-UO-GetGlobal) · [UO.SetGlobal](API-UO-SetGlobal) · [UO.GListGet](API-UO-GListGet)
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

### Внутренние функции: от вызова до результата

Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная запись заменяет значение того же ключа.

#### 1. SetGlobal

name, value

Globals защищает словарь блокировкой. SetGlobal преобразует число в строку и записывает точный ключ; GetGlobal ищет точный ключ и возвращает "N/A" при отсутствии.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/Globals.cs`; функция `SetGlobal`.

#### 2. ExecuteClientApiCompatibility

GlobalRegion, VarName, VarValue

ExecuteClientApiCompatibility преобразует аргументы через Text и соединяет область с именем разделителем U+001F. Словарь GlobalVariables сравнивает ключи без учёта регистра; запись заменяет значение, чтение отсутствующего ключа даёт пустую строку.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ExecuteClientApiCompatibility`.

#### 3. Capture

Globals, GlobalVariables

Capture копирует оба словаря в снимок. Restore вызывает Globals.Replace для коротких имён и заменяет GlobalVariables для областей. Регистр разных коротких имён сохраняется; сам этот код не записывает файл.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/State/InjectionRuntimeState.cs`; функция `Capture`.

Сохранённые "N/A" (короткая форма) и "" (форма с регионом) неотличимы от отсутствия по одному GetGlobal. Для настроек выбирайте допустимые значения, отличные от маркера отсутствия, либо заведите отдельный ключ наличия. Сначала проверяйте строку, затем преобразуйте число.


## Примеры

### SetGlobal — 1

```vb
# SetGlobal — 1
#
# Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная
# запись заменяет значение того же ключа.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой, без присваивания результата и
# сравнения с TRUE.

SUB Main()
    # Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric
    # проверяет её перед Val. WAIT приостанавливает только этот скрипт. Пример не меняет скорость
    # сети.

    UO.SetGlobal("manual.delay", 350)
    UO.SetGlobal("manual.delay", 600)
    VAR text = UO.GetGlobal("manual.delay")
    IF IsNumeric(text) THEN
        WAIT(Val(text))
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Задержка: manual.delay — имя; 350/600 — миллисекунды. GetGlobal читает строку, IsNumeric проверяет её перед Val. WAIT приостанавливает только этот скрипт. Пример не меняет скорость сети.

### SetGlobal — 2

```vb
# SetGlobal — 2
#
# Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная
# запись заменяет значение того же ключа.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой, без присваивания результата и
# сравнения с TRUE.

SUB Main()
    # Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит
    # manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не
    # выполняет.

    UO.SetGlobal("manual", "mode", "idle")
    UO.SetGlobal("gather", "mode", "hide")
    UO.SetGlobal("MANUAL", "MODE", "hide")
    IF UO.GetGlobal("manual", "mode") = "hide" THEN
        UO.UseSkill("Hiding")
    END IF
END SUB
```

**Разбор параметров и выполнения:**

- Режим: manual и gather — разные метки области; mode — ключ. Чтение MANUAL/MODE находит manual/mode. Только режим hide вызывает навык Hiding; сам SetGlobal ничего в игре не выполняет.

### SetGlobal — 3

```vb
# SetGlobal — 3
#
# Записывает именованную настройку скрипта для последующего чтения через UO.GetGlobal. Повторная
# запись заменяет значение того же ключа.
#
# Unit — возвращаемого значения нет. Вызывайте отдельной строкой, без присваивания результата и
# сравнения с TRUE.

SUB Main()
    # ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей,
    # нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками
    # ожидания, не бесконечный.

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

**Разбор параметров и выполнения:**

- ReadDelay(name, fallback) показана целиком: возвращает запасные 350 мс при отсутствующей, нечисловой или выходящей за диапазон 50–5000 настройке. Цикл ограничен тремя попытками ожидания, не бесконечный.

---

[ru](API-UO-SetGlobal) · [en](API-UO-SetGlobal-en) · [uk](API-UO-SetGlobal-uk) · [de](API-UO-SetGlobal-de) · [fr](API-UO-SetGlobal-fr) · [it](API-UO-SetGlobal-it) · [es](API-UO-SetGlobal-es) · [zh-tw](API-UO-SetGlobal-zh-tw) · [ja](API-UO-SetGlobal-ja) · [ko](API-UO-SetGlobal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
