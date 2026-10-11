[Українська](API-UO-EmoteAction) · [Русский](RU-API-UO-EmoteAction) · [English](EN-API-UO-EmoteAction) · [Deutsch](DE-API-UO-EmoteAction) · [Français](FR-API-UO-EmoteAction) · [Italiano](IT-API-UO-EmoteAction) · [Español](ES-API-UO-EmoteAction) · [繁體中文](ZH-TW-API-UO-EmoteAction) · [日本語](JA-API-UO-EmoteAction) · [한국어](KO-API-UO-EmoteAction)

# UO.EmoteAction

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.EmoteAction(object? arg0);
```

Відправляє рядкове ім'я дії/анімації персонажа в GameActions.EmoteAction.

## Параметри

- `action` - Ім'я дії, наприклад bow або salute; перетворюється на string. Розпізнавання дії виконує GameActions.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Це дія персонажа, не друкування фрази в журнал. Команда не повертає підтвердження сервера і не чекає на анімацію.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Уклін - прямий скрипт

**Параметри та порядок виконання:**

- Передається ім'я дії bow.

```csharp
UO.EmoteAction("bow");
```

### 2. Ласкаво просимо — функція скрипта

**Параметри та порядок виконання:**

- Передається ім'я дії salute.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.EmoteAction("salute");
    return null;
}
```

### 3. Ім'я зі змінної – клас сценарію

**Параметри та порядок виконання:**

- Рядок action передається без призначення об'єктної мети.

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
        var action = "bow";
        UO.EmoteAction(action);
        return null;
    }
}
```
