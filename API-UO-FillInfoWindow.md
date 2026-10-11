[Українська](API-UO-FillInfoWindow) · [Русский](RU-API-UO-FillInfoWindow) · [English](EN-API-UO-FillInfoWindow) · [Deutsch](DE-API-UO-FillInfoWindow) · [Français](FR-API-UO-FillInfoWindow) · [Italiano](IT-API-UO-FillInfoWindow) · [Español](ES-API-UO-FillInfoWindow) · [繁體中文](ZH-TW-API-UO-FillInfoWindow) · [日本語](JA-API-UO-FillInfoWindow) · [한국어](KO-API-UO-FillInfoWindow)

# UO.FillInfoWindow

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.FillInfoWindow(object? arg0);
```

Додає один рядок у текстове вікно та показує його.

## Параметри

- `S` - Текст рядка; значення перетворюється на string.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Раніше накопичені рядки зберігаються до обмеження MaxTextWindowLines.
- TextPrint додає рядок і сам показує YokoTextWindowGump; TextOpen закріплює відкритий стан. При переповненні буфера видаляються старі рядки. Це окреме текстове вікно, не серверний gump і не UO.GetInfo.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Показати рядок — прямий скрипт

**Параметри та порядок виконання:**

- Текст передається до клієнтського текстового вікна.

```csharp
UO.FillInfoWindow("Status ready");
```

### 2. Текст із змінної – функція сценарію

**Параметри та порядок виконання:**

- Рядок формується з локального поточного HP.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

### 3. Два послідовні рядки – клас сценарію

**Параметри та порядок виконання:**

- Друга команда додає second після першого.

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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```
