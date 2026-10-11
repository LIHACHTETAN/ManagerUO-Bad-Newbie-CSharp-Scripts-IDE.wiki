[Українська](API-UO-Click) · [Русский](RU-API-UO-Click) · [English](EN-API-UO-Click) · [Deutsch](DE-API-UO-Click) · [Français](FR-API-UO-Click) · [Italiano](IT-API-UO-Click) · [Español](ES-API-UO-Click) · [繁體中文](ZH-TW-API-UO-Click) · [日本語](JA-API-UO-Click) · [한국어](KO-API-UO-Click)

# UO.Click

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Click(object? arg0);
```

Відправляє одиночне клацання по об'єкту через GameActions.SingleClick.

## Параметри

- `name` — Serial об'єкта або підтримуване ім'я self/backpack/lasttarget/збереженого об'єкта; числові рядки та 0x-рядки дозволяються runtime.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Click дозволяє посилання через ObjectChecked. ClickOnObject спочатку використовує Arg для serial і викликає Click(int). Це запит підпису/інформації об'єкта, а не DoubleClick та не використання предмета. Серверна відповідь надходить асинхронно.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Клацнути по персонажу - прямий скрипт

**Параметри та порядок виконання:**

- Одиночне клацання вирушає self.

```csharp
UO.Click("self");
```

### 2. Натиснути на останню мету — функція сценарію

**Параметри та порядок виконання:**

- Перед відправкою перевіряється локальне існування цілі.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.Click(target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Натиснути на рюкзак — клас сценарію

**Параметри та порядок виконання:**

- Одиночне клацання по рюкзаку не відкриває його як подвійне клацання.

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
        var bag = UO.Backpack();
        if (Truth(bag != 0))
        {
            UO.Click(bag);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
