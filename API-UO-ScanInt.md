[Українська](API-UO-ScanInt) · [Русский](RU-API-UO-ScanInt) · [English](EN-API-UO-ScanInt) · [Deutsch](DE-API-UO-ScanInt) · [Français](FR-API-UO-ScanInt) · [Italiano](IT-API-UO-ScanInt) · [Español](ES-API-UO-ScanInt) · [繁體中文](ZH-TW-API-UO-ScanInt) · [日本語](JA-API-UO-ScanInt) · [한국어](KO-API-UO-ScanInt)

# UO.ScanInt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.ScanInt(object? arg0, object? arg1);
```

Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.

## Параметри

- `textValue` - Текст через ToString. Шукається перший збіг регулярного вираження [-+]?(?:0[xX][0-9A-Fa-f]+|\d+).
- `startValue` — int, нульова позиція UTF-16. Обмежується до 0..text.Length; не індекс від 1.

## Повернене значення

int - перше розпізнане 32-бітне число. Немає збігу або число не міститься - 0; справжній нуль також дає 0.

## Поведінка

- Regex.Match застосовується до Substring(start). Якщо перший збіг не вдається перетворити TryStr2Int, наступні числа не шукаються. Дробова частина, наприклад .5, не входить до числового токена.
- Негативний start стає 0, start за кінцем рядка - text.Length і результат 0. Вихідний рядок не змінюється.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Знаходить перше підписане double/hex-число у рядку, починаючи з позиції.

```csharp
UO.Print(UO.ScanInt("gold=123", 0));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Regex.Match застосовується до Substring(start). Якщо перший збіг не вдається перетворити TryStr2Int, наступні числа не шукаються. Дробова частина, наприклад .5, не входить до числового токена.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ScanInt("-7 0xFF", 3));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Негативний start стає 0, start за кінцем рядка - text.Length і результат 0. Вихідний рядок не змінюється.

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
        var text = "count=0x20";
        var amount = UO.ScanInt(text, 6);
        UO.Print(amount);
        return null;
    }
}
```
