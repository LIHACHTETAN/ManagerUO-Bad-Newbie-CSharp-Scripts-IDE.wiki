[Українська](API-UO-ProfileName) · [Русский](RU-API-UO-ProfileName) · [English](EN-API-UO-ProfileName) · [Deutsch](DE-API-UO-ProfileName) · [Français](FR-API-UO-ProfileName) · [Italiano](IT-API-UO-ProfileName) · [Español](ES-API-UO-ProfileName) · [繁體中文](ZH-TW-API-UO-ProfileName) · [日本語](JA-API-UO-ProfileName) · [한국어](KO-API-UO-ProfileName)

# UO.ProfileName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.ProfileName();
```

Читає ім'я поточного профілю.

## Параметри

Параметрів немає.

## Повернене значення

string - текст поля bridge. ProfileName; без доступних даних можливий порожній рядок. Це не ознака підключення і не числової ID.

## Поведінка

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.
- Читає поточний локальний стан. Пакету, target та автоматичного оновлення немає; окремі читання можуть бачити різні стани.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає ім'я поточного профілю.

```csharp
var value = UO.ProfileName();
UO.Print(value);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ExecuteClientApiCompatibility повертає bridge.ProfileName без зміни вибору профілю або сервера.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.ProfileName();
    if (Truth(Len(value) > 0))
    {
        UO.TextPrint(value);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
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
        var before = UO.ProfileName();
        UO.Wait(500);
        var after = UO.ProfileName();
        UO.Print(before = after);
        return null;
    }
}
```
