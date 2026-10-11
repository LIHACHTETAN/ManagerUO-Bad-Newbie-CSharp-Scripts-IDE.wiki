[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Читає чи запитує бойовий режим персонажа.

## Параметри

- `mode` — Необов'язковий int: 0 вимикає, будь-яке ненульове значення включає. Форма без аргументів лише читає.

## Повернене значення

Без аргументів Числовий прапор "int": "1" - поточний Player в бойовому режимі, "0" - мирний режим/ні Player. З mode - null, результату немає.

## Поведінка

- WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.
- Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає чи запитує бойовий режим персонажа.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- WarMode() читає Player.InWarMode локально. WarMode(mode) викликає GameActions.ToggleWarMode з вибраним режимом; без Player запит не виконується.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Не надавайте результат форми з аргументом змінної. Негайне повторне читання не є підтвердженням мережі.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
