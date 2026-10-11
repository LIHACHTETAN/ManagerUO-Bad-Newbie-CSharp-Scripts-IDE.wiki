[Українська](API-UO-FilterSpeech) · [Русский](RU-API-UO-FilterSpeech) · [English](EN-API-UO-FilterSpeech) · [Deutsch](DE-API-UO-FilterSpeech) · [Français](FR-API-UO-FilterSpeech) · [Italiano](IT-API-UO-FilterSpeech) · [Español](ES-API-UO-FilterSpeech) · [繁體中文](ZH-TW-API-UO-FilterSpeech) · [日本語](JA-API-UO-FilterSpeech) · [한국어](KO-API-UO-FilterSpeech)

# UO.FilterSpeech

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.FilterSpeech();
void UO.FilterSpeech(object? arg0);
```

Вмикає або вимикає клієнтський мовний фільтр.

## Параметри

- `enabled` — Необов'язкове значення: без аргументу фільтр вмикається; 0 вимикає, ненульове int включає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Записує нормалізований прапор у runtime state та передає його менеджеру. Фільтр впливає обробку клієнтом; серверні події та інші налаштування журналу залишаються окремими.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Включити без аргументу – прямий скрипт

**Параметри та порядок виконання:**

- Нульова кількість аргументів означає включення, а чи не читання.

```csharp
UO.FilterSpeech();
```

### 2. Вимкнути – функція сценарію

**Параметри та порядок виконання:**

- Явний 0 вимикає клієнтський фільтр.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.FilterSpeech(0);
    return null;
}
```

### 3. Увімкнути і потім вимкнути клас сценарію

**Параметри та порядок виконання:**

- Фільтр вмикається і явно повертається у вимкнений стан.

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
        UO.FilterSpeech(1);
        UO.FilterSpeech(0);
        return null;
    }
}
```
