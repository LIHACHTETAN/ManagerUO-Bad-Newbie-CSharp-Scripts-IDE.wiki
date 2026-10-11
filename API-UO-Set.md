[Українська](API-UO-Set) · [Русский](RU-API-UO-Set) · [English](EN-API-UO-Set) · [Deutsch](DE-API-UO-Set) · [Français](FR-API-UO-Set) · [Italiano](IT-API-UO-Set) · [Español](ES-API-UO-Set) · [繁體中文](ZH-TW-API-UO-Set) · [日本語](JA-API-UO-Set) · [한국어](KO-API-UO-Set)

# UO.Set

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Set(object? arg0, object? arg1);
```

Змінює одну з трьох legacy-налаштувань.

## Параметри

- `name` - Рядок без урахування регістру: "finddistance", "grabdelay" або "equipfordress". Невідоме ім'я мовчки ігнорується.
- `value` - int або double/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.
- `valueStr` - int або double/0x-текст. Для рядкової форми TryStr2Int; неправильний текст перетворюється на 0, не помилку.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress присвоює state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.
- Рядкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не переодягає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює одну з трьох legacy-налаштувань.

```csharp
UO.Set("finddistance", 10);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- finddistance викликає bridge.SetFindDistance, grabdelay - bridge.SetGrabDelay, equipfordress присвоює state.UseEquipForDress. Це три окремі налаштування; універсального setter довільних властивостей немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Set("grabdelay", "250");
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Рядкове значення спочатку перетворюється TryStr2Int з fallback=0. Тому помилка може записати 0 у розпізнане налаштування. Сам Set не шукає предметів і не переодягає.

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
        UO.Set("equipfordress", 1);
        UO.Print(UO.FindDistance());
        return null;
    }
}
```
