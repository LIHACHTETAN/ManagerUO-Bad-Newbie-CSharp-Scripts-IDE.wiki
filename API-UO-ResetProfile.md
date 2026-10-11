[Українська](API-UO-ResetProfile) · [Русский](RU-API-UO-ResetProfile) · [English](EN-API-UO-ResetProfile) · [Deutsch](DE-API-UO-ResetProfile) · [Français](FR-API-UO-ResetProfile) · [Italiano](IT-API-UO-ResetProfile) · [Español](ES-API-UO-ResetProfile) · [繁體中文](ZH-TW-API-UO-ResetProfile) · [日本語](JA-API-UO-ResetProfile) · [한국어](KO-API-UO-ResetProfile)

# UO.ResetProfile

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ResetProfile();
```

Скидає активний профіль до значень за промовчанням.

## Параметри

Параметрів немає.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- ResetProfile викликає ProfileManager.ResetCurrentProfileToDefault; якщо активного профілю немає, виводиться помилка. Змінює локальні налаштування, тому збережені значення користувача можуть бути втрачені.
- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Скидає активний профіль до значень за промовчанням.

```csharp
UO.ResetProfile();
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- ResetProfile викликає ProfileManager.ResetCurrentProfileToDefault; якщо активного профілю немає, виводиться помилка. Змінює локальні налаштування, тому збережені значення користувача можуть бути втрачені.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.ProfileName());
    UO.ResetProfile();
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Змінює або показує лише вказані локальні дані. Серверного підтвердження цієї команди немає.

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
        UO.ResetProfile();
        UO.SaveConfig();
        return null;
    }
}
```
