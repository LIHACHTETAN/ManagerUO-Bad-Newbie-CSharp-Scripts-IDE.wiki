[Українська](API-UO-Int2Hex) · [Русский](RU-API-UO-Int2Hex) · [English](EN-API-UO-Int2Hex) · [Deutsch](DE-API-UO-Int2Hex) · [Français](FR-API-UO-Int2Hex) · [Italiano](IT-API-UO-Int2Hex) · [Español](ES-API-UO-Int2Hex) · [繁體中文](ZH-TW-API-UO-Int2Hex) · [日本語](JA-API-UO-Int2Hex) · [한국어](KO-API-UO-Int2Hex)

# UO.Int2Hex

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.Int2Hex(object? arg0);
```

Форматує int як hexadecimal serial-рядок.

## Параметри

- `value` - int або числовий/hex-текст; double усікається до нуля з перевіркою переповнення. Не виконується пошук аліасу об'єкта.

## Повернене значення

string "0xXXXXXXXX": вісім hex-цифр, всі 32 біта int. Негативне значення представлено додатковому коді.

## Поведінка

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не перевірка існування serial.
- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Форматує int як hexadecimal serial-рядок.

```csharp
UO.Print(UO.Int2Hex(1073746484));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- NumberConversions.ToInt виконує перетворення, потім ToHex використовує формат X8. Наприклад -1 дає "0xFFFFFFFF". Неправильний числовий текст викликає помилку; це не перевірка існування serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.Int2Hex(-1));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Для уявлення числа достатньо конвертації; наявність об'єкта перевіряється UO.Exists окремо.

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
        var encoded = UO.Int2Hex(255);
        UO.Print(encoded);
        UO.Print(UO.Hex2Int(encoded));
        return null;
    }
}
```
