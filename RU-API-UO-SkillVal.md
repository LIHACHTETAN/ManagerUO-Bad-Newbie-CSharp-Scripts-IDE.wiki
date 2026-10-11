[Українська](API-UO-SkillVal) · [Русский](RU-API-UO-SkillVal) · [English](EN-API-UO-SkillVal) · [Deutsch](DE-API-UO-SkillVal) · [Français](FR-API-UO-SkillVal) · [Italiano](IT-API-UO-SkillVal) · [Español](ES-API-UO-SkillVal) · [繁體中文](ZH-TW-API-UO-SkillVal) · [日本語](JA-API-UO-SkillVal) · [한국어](KO-API-UO-SkillVal)

# UO.SkillVal

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.SkillVal(object? arg0);
int UO.SkillVal(object? arg0, object? arg1);
```

Читает legacy-значение навыкa или его режим/прирост.

## Параметры

- `variant` — Необязательный int: 0 — эффективное значение (по умолчанию), 1 — базовое значение, 2 — прирост базового значения от первого чтения этого навыка в runtime, 3 — режим блокировки.
- `skillName` — Имя из словаря runtime skillNameToSkillId, например "Mining". Регистр не важен, но пробелы не обрезаются и _ не заменяется. Числовой текст в этой legacy-функции не является индексом; неизвестное имя выводит сообщение и даёт 0.
- `skill` — Имя из словаря runtime skillNameToSkillId, например "Mining". Регистр не важен, но пробелы не обрезаются и _ не заменяется. Числовой текст в этой legacy-функции не является индексом; неизвестное имя выводит сообщение и даёт 0.

## Возвращает

int: варианты 0/1/2 — десятые очка навыка (951 = 95.1); вариант 3 — режим 0/1/2 либо -1, если нет Player/навыка. Неизвестное имя/вариант даёт 0. Вариант 2 может быть отрицательным, если base ниже сохранённого baseline runtime, в том числе при отсутствии Player и base=0. Это не bool.

## Поведение

- Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.
- Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками double и имеют другой масштаб.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Читает legacy-значение навыкa или его режим/прирост.

```csharp
UO.Print(UO.SkillVal("Mining"));
UO.Print(UO.SkillVal("Mining", 1));
```

### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Перед выбором variant берётся SkillBaseVal и, если навык впервые читается, сохраняется baseline. Поэтому даже чтение variant=0/1/3 устанавливает начальную точку будущего прироста variant=2.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var baseline = UO.SkillVal("Mining", 2);
    UO.Wait(1000);
    UO.Print(UO.SkillVal("Mining", 2) - baseline);
    return null;
}
```

### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Некорректный variant выводит сообщение и даёт 0, но baseline уже мог быть создан. Значения GetSkillValue/GetSkillCurrentValue измеряются очками double и имеют другой масштаб.

## Skills / Навыки

[Skills / Навыки](RU-Skill-Catalog)

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var lockMode = UO.SkillVal("Mining", 3);
        if (Truth(lockMode == 2))
        {
            UO.Print("Skill locked");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
