[Українська](API-UO-GetContextMenu) · [Русский](RU-API-UO-GetContextMenu) · [English](EN-API-UO-GetContextMenu) · [Deutsch](DE-API-UO-GetContextMenu) · [Français](FR-API-UO-GetContextMenu) · [Italiano](IT-API-UO-GetContextMenu) · [Español](ES-API-UO-GetContextMenu) · [繁體中文](ZH-TW-API-UO-GetContextMenu) · [日本語](JA-API-UO-GetContextMenu) · [한국어](KO-API-UO-GetContextMenu)

# UO.GetContextMenu

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetContextMenu();
```

Читає рядки пунктів поточної моделі контекстного меню.

## Параметри

Параметрів немає.

## Повернене значення

Array рядків з ServerMenus.Context.GetYokoItems(); за відсутності моделі - порожній масив.

## Поведінка

- Не надсилає RequestContextMenu і не чекає на серверну відповідь. Щоб отримати нове меню, спочатку окремо запитайте його та дочекайтеся появи моделі. ClearContextMenu видаляє модель після читання.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати поточне меню – прямий скрипт

**Параметри та порядок виконання:**

- Читається вже існуюча модель.

```csharp
var entries = UO.GetContextMenu();
for (int i = (int)(0); i <= ArrayLength(entries)-1; i += (int)(1))
{
    UO.Print(entries[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Запитати та прочитати пізніше — функція сценарію

**Параметри та порядок виконання:**

- 500 мс - пауза прикладу, не гарантія відповіді сервера; порожній масив допустимо.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.RequestContextMenu(UO.Self());
    await Delay(500);
    var entries = UO.GetContextMenu();
    UO.Print(Convert.ToString(ArrayLength(entries)));
    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Знімок перед очищенням – клас сценарію

**Параметри та порядок виконання:**

- Збережений масив не зникає після очищення моделі меню.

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
        var entries = UO.GetContextMenu();
        UO.ClearContextMenu();
        UO.Print(Convert.ToString(ArrayLength(entries)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
