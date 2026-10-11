[Українська](API-UO-DeleteObject) · [Русский](RU-API-UO-DeleteObject) · [English](EN-API-UO-DeleteObject) · [Deutsch](DE-API-UO-DeleteObject) · [Français](FR-API-UO-DeleteObject) · [Italiano](IT-API-UO-DeleteObject) · [Español](ES-API-UO-DeleteObject) · [繁體中文](ZH-TW-API-UO-DeleteObject) · [日本語](JA-API-UO-DeleteObject) · [한국어](KO-API-UO-DeleteObject)

# UO.DeleteObject

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.DeleteObject(object? arg0);
```

Видаляє збережене ім'я об'єкта з таблиці runtime.

## Параметри

- `name` - string імені в таблиці Objects; видаляється лише цей запис.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- При знайденому імені видаляє запис та друкує підтвердження; у разі відсутнього імені друкує повідомлення not found. Серверний об'єкт та його вміст не видаляються.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Видалити створене ім'я – прямий скрипт

**Параметри та порядок виконання:**

- Видаляється тільки зв'язок temporary з serial персонажа.

```csharp
UO.AddObject("temporary",UO.Self());
UO.DeleteObject("temporary");
```

### 2. Відсутнє ім'я – функція сценарію

**Параметри та порядок виконання:**

- Відсутнє ім'я викликає діагностичне повідомлення.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.DeleteObject("missing-example-name");
    return null;
}
```

### 3. Зберегти ім'я у змінній – клас сценарію

**Параметри та порядок виконання:**

- string-змінна визначає точну запис, що видаляється.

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
        var name = "temporary";
        UO.AddObject(name, UO.Self());
        UO.DeleteObject(name);
        return null;
    }
}
```
