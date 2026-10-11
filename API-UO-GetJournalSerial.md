[Українська](API-UO-GetJournalSerial) · [Русский](RU-API-UO-GetJournalSerial) · [English](EN-API-UO-GetJournalSerial) · [Deutsch](DE-API-UO-GetJournalSerial) · [Français](FR-API-UO-GetJournalSerial) · [Italiano](IT-API-UO-GetJournalSerial) · [Español](ES-API-UO-GetJournalSerial) · [繁體中文](ZH-TW-API-UO-GetJournalSerial) · [日本語](JA-API-UO-GetJournalSerial) · [한국어](KO-API-UO-GetJournalSerial)

# UO.GetJournalSerial

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetJournalSerial(object? arg0);
```

Читає поле serial рядка за поточним індексом, не змінюючи вибраний запис.

## Параметри

- `index` — Обов'язковий int — поточний індекс: 0 означає найновіший рядок, 1 — попередній. Індекси зсуваються при надходженні повідомлень. Це не serial, не ID варіант шаблону і не позитивний результат InJournal.

## Повернене значення

string - serial автора як 0x00001234; при неправильному індексі 0x00000000.

## Поведінка

- Кожен дзвінок читає поточну позицію. Для узгодженого тексту та полів одного запису спочатку Journal(index), потім GetFoundedText/Line*. Нульові значення можуть бути реальними даними.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Поле нового запису – прямий скрипт

**Параметри та порядок виконання:**

- 0 - індекс нового рядка. Перевіряється наявність буфера.
- string - serial автора як 0x00001234; при неправильному індексі 0x00000000.

```csharp
if (Truth(UO.HighJournal() >= 0))
{
    var value = UO.GetJournalSerial(0);
    UO.Print(Convert.ToString(value));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Поле попереднього запису – функція сценарію

**Параметри та порядок виконання:**

- 1 — попередній рядок, не serial=1.
- Обраний пошуком запис GetFoundedText/Line* не змінюється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.HighJournal() >= 1))
    {
        var value = UO.GetJournalSerial(1);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Зберегти значення перед наступною дією – клас сценарію

**Параметри та порядок виконання:**

- value копіює поле на момент дзвінка. Очікування не оновлює змінну.
- Щоб знову читати поточний рядок 0, викличте команду ще раз; це може бути інший запис.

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
        var value = UO.GetJournalSerial(0);
        UO.Wait(100);
        UO.Print("Saved value: " + Convert.ToString(value));
        return null;
    }
}
```
