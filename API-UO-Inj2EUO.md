[Українська](API-UO-Inj2EUO) · [Русский](RU-API-UO-Inj2EUO) · [English](EN-API-UO-Inj2EUO) · [Deutsch](DE-API-UO-Inj2EUO) · [Français](FR-API-UO-Inj2EUO) · [Italiano](IT-API-UO-Inj2EUO) · [Español](ES-API-UO-Inj2EUO) · [繁體中文](ZH-TW-API-UO-Inj2EUO) · [日本語](JA-API-UO-Inj2EUO) · [한국어](KO-API-UO-Inj2EUO)

# UO.Inj2EUO

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.Inj2EUO(object? arg0);
```

Кодує 32-бітне число serial літерами A..Z для EasyUO.

## Параметри

- `serialValue` — Число через NumberConversions.ToInt, потім unsigned uint із збереженням бітів. Для аліасу спочатку отримайте GetSerial/Hex2Int.

## Повернене значення

string — звичайні цифри основи 26 з A=0..Z=25. Нуль дає "A". Це не hex та не ім'я об'єкта.

## Поведінка

- Алгоритм вставляє ліворуч букву A + value % 26 і ділить uint на 26 до нуля. Це власна конвертація проекту, не Excel A1 номер колонки.
- EUO2Inj виконує зворотну конвертацію в hex-рядок. Кодування не створює об'єкт і не вимагає його у клієнта.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Кодує 32-бітне число serial літерами A..Z для EasyUO.

```csharp
UO.Print(UO.Inj2EUO(0));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Алгоритм вставляє ліворуч букву A + value % 26 і ділить uint на 26 до нуля. Це власна конвертація проекту, не Excel A1 номер колонки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Inj2EUO(26));
    UO.Print(UO.Inj2EUO(25));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- EUO2Inj виконує зворотну конвертацію в hex-рядок. Кодування не створює об'єкт і не вимагає його у клієнта.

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
        var value = UO.Hex2Int("0x40001234");
        var encoded = UO.Inj2EUO(value);
        UO.Print(encoded);
        UO.Print(UO.EUO2Inj(encoded));
        return null;
    }
}
```
