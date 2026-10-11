[Українська](API-UO-WaitTargetGround) · [Русский](RU-API-UO-WaitTargetGround) · [English](EN-API-UO-WaitTargetGround) · [Deutsch](DE-API-UO-WaitTargetGround) · [Français](FR-API-UO-WaitTargetGround) · [Italiano](IT-API-UO-WaitTargetGround) · [Español](ES-API-UO-WaitTargetGround) · [繁體中文](ZH-TW-API-UO-WaitTargetGround) · [日本語](JA-API-UO-WaitTargetGround) · [한국어](KO-API-UO-WaitTargetGround)

# UO.WaitTargetGround

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitTargetGround(object? arg0);
void UO.WaitTargetGround(object? arg0, object? arg1);
```

Шукає річ graphic/hue та ставить його у чергу наступної мети.

## Параметри

- `type` - Graphic/type int, hex-рядок або встановлений іменований type. Це не serial предмет.
- `color` - Необов'язковий int hue; за замовчуванням -1 - будь-який колір.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.
- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Шукає річ graphic/hue та ставить його у чергу наступної мети.

```csharp
UO.WaitTargetGround("0x0E21");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Область: ground/container selector 1 без рекурсивного пошуку. Bridge.FindType повертає знайдений serial; при serial>0 викликається bridge.WaitTargetObject. Ці методи безпосередньо не оновлюють runtime TicksTarget.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetGround("0x0E21", -1);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Немає предмета - повідомлення і CancelNextTarget. Пошук може змінювати загальні FindItem/FoundItems; команда не використовує знайдений предмет і чекає cursor.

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
        UO.WaitTargetGround("0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
