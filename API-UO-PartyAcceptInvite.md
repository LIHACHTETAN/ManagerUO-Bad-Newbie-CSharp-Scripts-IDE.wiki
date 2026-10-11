[Українська](API-UO-PartyAcceptInvite) · [Русский](RU-API-UO-PartyAcceptInvite) · [English](EN-API-UO-PartyAcceptInvite) · [Deutsch](DE-API-UO-PartyAcceptInvite) · [Français](FR-API-UO-PartyAcceptInvite) · [Italiano](IT-API-UO-PartyAcceptInvite) · [Español](ES-API-UO-PartyAcceptInvite) · [繁體中文](ZH-TW-API-UO-PartyAcceptInvite) · [日本語](JA-API-UO-PartyAcceptInvite) · [한국어](KO-API-UO-PartyAcceptInvite)

# UO.PartyAcceptInvite

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.PartyAcceptInvite();
```

Приймає збережене запрошення до групи.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Приймає збережене запрошення до групи.

```csharp
UO.PartyAcceptInvite();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyAcceptInvite при ненульовому Party.Inviter посилає RequestPartyAccept, локально надає Leader=Inviter та очищає Inviter. Без запрошення немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyAcceptInvite();
    UO.Print(UO.InParty());
    return null;
}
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
        UO.PartyAcceptInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
