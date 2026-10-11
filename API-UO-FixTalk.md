[Українська](API-UO-FixTalk) · [Русский](RU-API-UO-FixTalk) · [English](EN-API-UO-FixTalk) · [Deutsch](DE-API-UO-FixTalk) · [Français](FR-API-UO-FixTalk) · [Italiano](IT-API-UO-FixTalk) · [Español](ES-API-UO-FixTalk) · [繁體中文](ZH-TW-API-UO-FixTalk) · [日本語](JA-API-UO-FixTalk) · [한국어](KO-API-UO-FixTalk)

# UO.FixTalk

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.FixTalk();
```

Друкує повідомлення, що застарілий патч нативного клієнта FixTalk не потрібний ClassicUO.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає.

## Поведінка

- Гілка ExecuteLegacyManualAlias тільки викликає SystemMessage. Вона не виправляє рух, мовлення, контейнери чи мережевий протокол.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Сповіщення про сумісність — прямий скрипт

**Параметри та порядок виконання:**

- Повідомлення описує відсутність потреби у старому патчі.

```csharp
UO.FixTalk();
```

### 2. Виклик у процедурі – функція сценарію

**Параметри та порядок виконання:**

- Процедура сумісності не змінює світ ігор.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    CompatibilityNotice();
    return null;
}

void CompatibilityNotice()
{
    UO.FixTalk();
}
```

### 3. Продовження скрипту – клас сценарію

**Параметри та порядок виконання:**

- Після діагностичного повідомлення виконання продовжується.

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
        UO.FixTalk();
        UO.Print("continued");
        return null;
    }
}
```
