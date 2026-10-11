[Українська](API-UO-CloseUO) · [Русский](RU-API-UO-CloseUO) · [English](EN-API-UO-CloseUO) · [Deutsch](DE-API-UO-CloseUO) · [Français](FR-API-UO-CloseUO) · [Italiano](IT-API-UO-CloseUO) · [Español](ES-API-UO-CloseUO) · [繁體中文](ZH-TW-API-UO-CloseUO) · [日本語](JA-API-UO-CloseUO) · [한국어](KO-API-UO-CloseUO)

# UO.CloseUO

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.CloseUO();
```

Запитує вихід поточної програми клієнта через Client.Game.Exit.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- CloseUO прямує до того ж bridge.CloseHandle. Exit виконується на ігровому потоці; якщо Client.Game відсутня, дія відсутня. Команда не є закриттям окремого gump.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Завершити клієнт – прямий скрипт

**Параметри та порядок виконання:**

- Виклик запитує про завершення програми клієнта.

```csharp
UO.CloseUO();
```

### 2. Явна умова завершення – функція сценарію

**Параметри та порядок виконання:**

- Приклад показує керовану умову; значення 0 зберігає клієнт відкритим.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseUO();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Процедура завершення – клас сценарію

**Параметри та порядок виконання:**

- Повністю оголошений помічник дозволяє явний вихід.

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
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseUO();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
