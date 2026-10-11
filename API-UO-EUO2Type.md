[Українська](API-UO-EUO2Type) · [Русский](RU-API-UO-EUO2Type) · [English](EN-API-UO-EUO2Type) · [Deutsch](DE-API-UO-EUO2Type) · [Français](FR-API-UO-EUO2Type) · [Italiano](IT-API-UO-EUO2Type) · [Español](ES-API-UO-EUO2Type) · [繁體中文](ZH-TW-API-UO-EUO2Type) · [日本語](JA-API-UO-EUO2Type) · [한국어](KO-API-UO-EUO2Type)

# UO.EUO2Type

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.EUO2Type(object? arg0);
```

Декодує літерний запис EasyUO на основі 26 з A=0.

## Параметри

- `EUO` — Рядок/значення EasyUO. Літери наводяться до верхнього регістру; небуквенні символи пропускаються.

## Повернене значення

int - отримане 32-бітне числове значення; це не hex-рядок.

## Поведінка

- Послідовно обчислює value=value*26+(letter-A). Акумулятор uint працює unchecked, тому переповнення обертається по 32 бітам. Порожній рядок і рядок без букв дають 0. Жодних об'єктів світу не шукає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Однолітерне значення - прямий скрипт

**Параметри та порядок виконання:**

- B кодує число 1.

```csharp
var value = UO.EUO2Type("B");
UO.Print(Convert.ToString(value));
```

### 2. Небуквенні символи – функція сценарію

**Параметри та порядок виконання:**

- Реєстр не важливий; дефіс та знак оклику пропускаються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.EUO2Type("b-!");
    UO.Print(Convert.ToString(value));
    return null;
}
```

### 3. Нульовий запис – клас сценарію

**Параметри та порядок виконання:**

- A кодує нуль; результат не означає знайдений об'єкт.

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
        var value = UO.EUO2Type("A");
        UO.Print(Convert.ToString(value));
        return null;
    }
}
```
