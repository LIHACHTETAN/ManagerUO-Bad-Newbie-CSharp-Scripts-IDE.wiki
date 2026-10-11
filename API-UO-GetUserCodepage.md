[Українська](API-UO-GetUserCodepage) · [Русский](RU-API-UO-GetUserCodepage) · [English](EN-API-UO-GetUserCodepage) · [Deutsch](DE-API-UO-GetUserCodepage) · [Français](FR-API-UO-GetUserCodepage) · [Italiano](IT-API-UO-GetUserCodepage) · [Español](ES-API-UO-GetUserCodepage) · [繁體中文](ZH-TW-API-UO-GetUserCodepage) · [日本語](JA-API-UO-GetUserCodepage) · [한국어](KO-API-UO-GetUserCodepage)

# UO.GetUserCodepage

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetUserCodepage();
```

Повертає Encoding.Default.CodePage без читання налаштувань профілю.

## Параметри

Параметрів немає.

## Повернене значення

int — Encoding.Default.CodePage поточного процесу. Це кодування .NET, а не вибране кодування мови UO.

## Поведінка

- Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища .NET; його не можна вважати гарантовано Windows ANSI.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Повертає Encoding.Default.CodePage без читання налаштувань профілю.

```csharp
UO.Print(UO.GetUserCodepage());
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Повертає Encoding.Default.CodePage без читання налаштувань профілю. Значення залежить від середовища .NET; його не можна вважати гарантовано Windows ANSI.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var codepage = UO.GetUserCodepage();
    if (Truth(codepage == 65001))
    {
        UO.Print("UTF-8");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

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
        var before = UO.GetUserCodepage();
        UO.Wait(500);
        var after = UO.GetUserCodepage();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
