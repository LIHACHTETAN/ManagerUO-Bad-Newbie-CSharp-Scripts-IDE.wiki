[Українська](API-UO-GetAbilityName) · [Русский](RU-API-UO-GetAbilityName) · [English](EN-API-UO-GetAbilityName) · [Deutsch](DE-API-UO-GetAbilityName) · [Français](FR-API-UO-GetAbilityName) · [Italiano](IT-API-UO-GetAbilityName) · [Español](ES-API-UO-GetAbilityName) · [繁體中文](ZH-TW-API-UO-GetAbilityName) · [日本語](JA-API-UO-GetAbilityName) · [한국어](KO-API-UO-GetAbilityName)

# UO.GetAbilityName

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetAbilityName(object? arg0);
```

Повертає ім'я здатності зброї за її ID каталогу.

## Параметри

- `abilityId` — int: індексація ID починається з 1; bridge читає AbilityData.Abilities[abilityId-1].

## Повернене значення

string імені каталогу. Для ID менше 1 або більше довжини каталогу повертається порожній рядок.

## Поведінка

- Читання локальне та не активує здатність. ID каталогу не означає, що здатність присутня у поточної зброї.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перше ім'я – прямий скрипт

**Параметри та порядок виконання:**

- ID 1 відповідає першому елементу каталогу.

```csharp
var name = UO.GetAbilityName(1);
UO.Print(name);
```

### 2. Зворотний дозвіл – функція сценарію

**Параметри та порядок виконання:**

- Ім'я повертається по ID, знайденому резолвером.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.GetAbilityID("Armor Ignore");
    if (Truth(id > 0))
    {
        UO.Print(UO.GetAbilityName(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Невірний ID - клас сценарію

**Параметри та порядок виконання:**

- ID 0 повертає рядок довжини 0.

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
        var name = UO.GetAbilityName(0);
        UO.Print(Convert.ToString(Len(name)));
        return null;
    }

    int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
}
```
