# UO.SkillVal

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: ru -->

Читает legacy-значение навыкa или его режим/прирост.

## Точный синтаксис

```text
UO.SkillVal(skill:Any, variant:Any) -> Integer
UO.SkillVal(skillName:String) -> Integer
```

## Параметры

- `variant` — Необязательный Integer: 0 — эффективное значение (по умолчанию), 1 — базовое значение, 2 — прирост базового значения от первого чтения этого навыка в runtime, 3 — режим блокировки.
- `skillName` — Имя из словаря runtime skillNameToSkillId, например "Mining". Регистр не важен, но пробелы не обрезаются и _ не заменяется. Числовой текст в этой legacy-функции не является индексом; неизвестное имя выводит сообщение и даёт 0.
- `skill` — Имя из словаря runtime skillNameToSkillId, например "Mining". Регистр не важен, но пробелы не обрезаются и _ не заменяется. Числовой текст в этой legacy-функции не является индексом; неизвестное имя выводит сообщение и даёт 0.

## Возвращает

Integer: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не Boolean.

## Поведение

- Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.
- Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

### Внутренние функции: от вызова до результата

Этапы ниже указывают реальные методы проекта и поток данных этой команды. Функции скрипта определены в примерах.

#### 1. SkillVal

Читает legacy-значение навыкa или его режим/прирост.

Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `SkillVal`.

#### 2. ConvertSkillName

Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.

Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

Исходник проекта: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; функция `ConvertSkillName`.

#### 3. SkillVal

Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

Integer: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не Boolean.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SkillVal`.

#### 4. SkillBaseVal

Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

Integer: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не Boolean.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SkillBaseVal`.

#### 5. SkillLockVal

Имя из словаря runtime skillNameToSkillId, например "Mining". Регистр не важен, но пробелы не обрезаются и _ не заменяется. Числовой текст в этой legacy-функции не является индексом; неизвестное имя выводит сообщение и даёт 0.

Integer: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не Boolean.

Исходник проекта: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; функция `SkillLockVal`.

Integer: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не Boolean.


## Примеры

### Прямой вызов

```vb
# Прямой вызов
#
# Читает legacy-значение навыкa или его режим/прирост.
#
# Integer: варианты 0/1/2 — целые десятые очка навыка (951 означает 95.1); вариант 3 — 0/1/2
# (рост/снижение/блокировка). Неизвестный навык/вариант даёт 0, поэтому это не Boolean.

Sub Main()
    # Читает legacy-значение навыкa или его режим/прирост.

    # Читает legacy-значение навыкa или его режим/прирост.
    UO.Print(UO.SkillVal("Mining"))
    UO.Print(UO.SkillVal("Mining", 1))
End Sub
```

**Разбор параметров и выполнения:**

- Читает legacy-значение навыкa или его режим/прирост.

### Явный вариант

```vb
# Явный вариант
#
# Читает legacy-значение навыкa или его режим/прирост.
#
# Integer: варианты 0/1/2 — целые десятые очка навыка (951 означает 95.1); вариант 3 — 0/1/2
# (рост/снижение/блокировка). Неизвестный навык/вариант даёт 0, поэтому это не Boolean.

Sub Main()
    # Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется
    # baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста
    # variant=2.

    # Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.
    Dim baseline = UO.SkillVal("Mining", 2)
    UO.Wait(1000)
    UO.Print(UO.SkillVal("Mining", 2) - baseline)
End Sub
```

**Разбор параметров и выполнения:**

- Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.

### Полная вспомогательная функция

```vb
# Полная вспомогательная функция
#
# Читает legacy-значение навыкa или его режим/прирост.
#
# Integer: варианты 0/1/2 — целые десятые очка навыка (951 означает 95.1); вариант 3 — 0/1/2
# (рост/снижение/блокировка). Неизвестный навык/вариант даёт 0, поэтому это не Boolean.

Sub Main()
    # Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения
    # GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

    # Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.
    Dim lockMode = UO.SkillVal("Mining", 3)
    If lockMode = 2 Then
        UO.Print("Skill locked")
    End If
End Sub
```

**Разбор параметров и выполнения:**

- Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками Decimal и имеют другой масштаб.

## Skills / Навыки

[Skills / Навыки](Skill-Catalog)

---

[ru](API-UO-SkillVal) · [en](API-UO-SkillVal-en) · [uk](API-UO-SkillVal-uk) · [de](API-UO-SkillVal-de) · [fr](API-UO-SkillVal-fr) · [it](API-UO-SkillVal-it) · [es](API-UO-SkillVal-es) · [zh-tw](API-UO-SkillVal-zh-tw) · [ja](API-UO-SkillVal-ja) · [ko](API-UO-SkillVal-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
