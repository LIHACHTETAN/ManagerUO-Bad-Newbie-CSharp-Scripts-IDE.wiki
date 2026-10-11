[Українська](API-UO-PartyDeclineInvite) · [Русский](RU-API-UO-PartyDeclineInvite) · [English](EN-API-UO-PartyDeclineInvite) · [Deutsch](DE-API-UO-PartyDeclineInvite) · [Français](FR-API-UO-PartyDeclineInvite) · [Italiano](IT-API-UO-PartyDeclineInvite) · [Español](ES-API-UO-PartyDeclineInvite) · [繁體中文](ZH-TW-API-UO-PartyDeclineInvite) · [日本語](JA-API-UO-PartyDeclineInvite) · [한국어](KO-API-UO-PartyDeclineInvite)

# UO.PartyDeclineInvite

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.PartyDeclineInvite();
```

Відхиляє збережене запрошення до групи.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.
- У прикладах UO.Wait задає лише паузу скрипта; закінчення паузи не доводить виконання запиту сервером.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Відхиляє збережене запрошення до групи.

```csharp
UO.PartyDeclineInvite();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyDeclineInvite при ненульовому Party.Inviter посилає Send_PartyDecline та очищає Inviter. Без запрошення немає.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyDeclineInvite();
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
        UO.PartyDeclineInvite();
        UO.Wait(500);
        UO.Print(UO.GetArrayLength(UO.PartyMembersList()));
        return null;
    }
}
```
