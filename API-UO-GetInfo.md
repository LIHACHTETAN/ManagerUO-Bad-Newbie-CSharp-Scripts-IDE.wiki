[Українська](API-UO-GetInfo) · [Русский](RU-API-UO-GetInfo) · [English](EN-API-UO-GetInfo) · [Deutsch](DE-API-UO-GetInfo) · [Français](FR-API-UO-GetInfo) · [Italiano](IT-API-UO-GetInfo) · [Español](ES-API-UO-GetInfo) · [繁體中文](ZH-TW-API-UO-GetInfo) · [日本語](JA-API-UO-GetInfo) · [한국어](KO-API-UO-GetInfo)

# UO.GetInfo

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetInfo(object? arg0);
```

Повертає ім'я персонажа лише для точного селектора character.

## Параметри

- `arg` - string. Точне реєстрозалежне значення character викликає GetName("self"); будь-яке інше значення не розпізнається.

## Повернене значення

string – ім'я свого персонажа для character; рядковий літерал UNKNOWN для решти аргументів. За відсутності персонажа ім'я може бути порожнім.

## Поведінка

- Порівняння StringComparison. Ordinal реєстрозалежно. Підтримується лише селектор character. Команда не надсилає мережевих запитів: вона читає ім'я з локальної моделі персонажа. Вікно FillInfoWindow керується окремо.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Ім'я персонажа – прямий скрипт

**Параметри та порядок виконання:**

- Точний літерал character читає self.

```csharp
var name = UO.GetInfo("character");
UO.Print(name);
```

### 2. Інший регістр - функція сценарію

**Параметри та порядок виконання:**

- Character не збігається та повертає UNKNOWN.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var value = UO.GetInfo("Character");
    UO.Print(value);
    return null;
}
```

### 3. Невідомий селектор – клас сценарію

**Параметри та порядок виконання:**

- profile не підтримується цією реалізацією.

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
        var value = UO.GetInfo("profile");
        UO.Print(value);
        return null;
    }
}
```
