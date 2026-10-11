[Українська](API-UO-PartyCanLootMe) · [Русский](RU-API-UO-PartyCanLootMe) · [English](EN-API-UO-PartyCanLootMe) · [Deutsch](DE-API-UO-PartyCanLootMe) · [Français](FR-API-UO-PartyCanLootMe) · [Italiano](IT-API-UO-PartyCanLootMe) · [Español](ES-API-UO-PartyCanLootMe) · [繁體中文](ZH-TW-API-UO-PartyCanLootMe) · [日本語](JA-API-UO-PartyCanLootMe) · [한국어](KO-API-UO-PartyCanLootMe)

# UO.PartyCanLootMe

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.PartyCanLootMe(object? arg0);
```

Змінює дозвіл учасникам групи знімати речі з трупа.

## Параметри

- `Value` — 0 вимикає; будь-яке ненульове ціле включає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.
- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Змінює дозвіл учасникам групи знімати речі з трупа.

```csharp
UO.PartyCanLootMe(1);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- PartyCanLoot локально задає Party.CanLoot і викликає RequestPartyLootState(enabled). Ненульовий Value включає, 0 вимикає. Сервер все одно перевіряє правила.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Bridge надсилає запит на ігровому потоці. Діють правила сервера; вбудованого очікування підтвердження немає.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.PartyCanLootMe(mode);
    }
}
```
