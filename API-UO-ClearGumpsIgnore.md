[Українська](API-UO-ClearGumpsIgnore) · [Русский](RU-API-UO-ClearGumpsIgnore) · [English](EN-API-UO-ClearGumpsIgnore) · [Deutsch](DE-API-UO-ClearGumpsIgnore) · [Français](FR-API-UO-ClearGumpsIgnore) · [Italiano](IT-API-UO-ClearGumpsIgnore) · [Español](ES-API-UO-ClearGumpsIgnore) · [繁體中文](ZH-TW-API-UO-ClearGumpsIgnore) · [日本語](JA-API-UO-ClearGumpsIgnore) · [한국어](KO-API-UO-ClearGumpsIgnore)

# UO.ClearGumpsIgnore

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearGumpsIgnore();
```

Очищає обидва набори ігнорованих gump ID і gump serial runtime.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Чи не закриває вікна. Після очищення GetGumpInfo знову може повернути знімок gump, що раніше ігнорується.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити стан - прямий скрипт

**Параметри та порядок виконання:**

- Очищає обидва набори ігнорованих gump ID і gump serial runtime.

```csharp
UO.ClearGumpsIgnore();
```

### 2. Очистити після налаштування – функція сценарію

**Параметри та порядок виконання:**

- Зняти додане правило ігнорування.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddGumpIgnoreByID(0x1234);
    UO.ClearGumpsIgnore();
    return null;
}
```

### 3. Повторне очищення – клас сценарію

**Параметри та порядок виконання:**

- Очищення порожнього набору є прийнятним і не створює нового параметра.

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
        UO.ClearGumpsIgnore();
        UO.ClearGumpsIgnore();
        return null;
    }
}
```
