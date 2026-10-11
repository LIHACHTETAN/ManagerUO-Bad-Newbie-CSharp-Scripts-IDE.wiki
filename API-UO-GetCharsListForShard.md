[Українська](API-UO-GetCharsListForShard) · [Русский](RU-API-UO-GetCharsListForShard) · [English](EN-API-UO-GetCharsListForShard) · [Deutsch](DE-API-UO-GetCharsListForShard) · [Français](FR-API-UO-GetCharsListForShard) · [Italiano](IT-API-UO-GetCharsListForShard) · [Español](ES-API-UO-GetCharsListForShard) · [繁體中文](ZH-TW-API-UO-GetCharsListForShard) · [日本語](JA-API-UO-GetCharsListForShard) · [한국어](KO-API-UO-GetCharsListForShard)

# UO.GetCharsListForShard

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetCharsListForShard();
```

Повертає відомі клієнту імена персонажів поточного shard.

## Параметри

Параметрів немає.

## Повернене значення

Array рядків. Немає відомих імен та поточного персонажа – порожній масив.

## Поведінка

- У менеджерській сесії читається SessionControl. Characters. У standalone спочатку використовуються LastCharacterManager для account/server; якщо список порожній, читається LoginScene. Characters без порожніх імен; потім використовується поточний Player.Name як єдиний елемент.
- Це відомі локальні імена; команда не запитує повний список сервера і не гарантує свіжість кеша.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Вивести імена - прямий скрипт

**Параметри та порядок виконання:**

- Цикл працює із фактичним масивом відомих імен.

```csharp
var names = UO.GetCharsListForShard();
for (int i = (int)(0); i <= ArrayLength(names)-1; i += (int)(1))
{
    UO.Print(names[i]);
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Перше відоме ім'я – функція сценарію

**Параметри та порядок виконання:**

- Індекс 0 використовується лише для непустого масиву.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var names = UO.GetCharsListForShard();
    if (Truth(ArrayLength(names) > 0))
    {
        UO.Print(names[0]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Число імен - клас сценарію

**Параметри та порядок виконання:**

- Розмір списку не повідомляє кількість слотів облікового запису на сервері.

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
        var names = UO.GetCharsListForShard();
        UO.Print(Convert.ToString(ArrayLength(names)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
