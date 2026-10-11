[Українська](API-UO-PartyLeave) · [Русский](RU-API-UO-PartyLeave) · [English](EN-API-UO-PartyLeave) · [Deutsch](DE-API-UO-PartyLeave) · [Français](FR-API-UO-PartyLeave) · [Italiano](IT-API-UO-PartyLeave) · [Español](ES-API-UO-PartyLeave) · [繁體中文](ZH-TW-API-UO-PartyLeave) · [日本語](JA-API-UO-PartyLeave) · [한국어](KO-API-UO-PartyLeave)

# UO.PartyLeave

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.PartyLeave();
```

Запитує вихід поточного персонажа із групи.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує вихід поточного персонажа із групи.

```csharp
UO.PartyLeave();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyLeave за наявності Player викликає GameActions.RequestPartyQuit(_world.Player); без Player нічого не посилає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.InParty()))
    {
        UO.PartyLeave();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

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
        UO.PartyLeave();
        UO.Wait(500);
        UO.Print(UO.InParty());
        return null;
    }
}
```
