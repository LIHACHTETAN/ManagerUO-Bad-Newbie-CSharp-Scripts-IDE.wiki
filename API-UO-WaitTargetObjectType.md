[Українська](API-UO-WaitTargetObjectType) · [Русский](RU-API-UO-WaitTargetObjectType) · [English](EN-API-UO-WaitTargetObjectType) · [Deutsch](DE-API-UO-WaitTargetObjectType) · [Français](FR-API-UO-WaitTargetObjectType) · [Italiano](IT-API-UO-WaitTargetObjectType) · [Español](ES-API-UO-WaitTargetObjectType) · [繁體中文](ZH-TW-API-UO-WaitTargetObjectType) · [日本語](JA-API-UO-WaitTargetObjectType) · [한국어](KO-API-UO-WaitTargetObjectType)

# UO.WaitTargetObjectType

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.WaitTargetObjectType(object? arg0, object? arg1);
void UO.WaitTargetObjectType(object? arg0, object? arg1, object? arg2);
```

Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

## Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `type` — Graphic/type другого предмета, int/hex/іменований type.
- `color` - Необов'язковий hue другого предмета; -1 за замовчуванням будь-який.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge. WaitTargetObject (first, second). Порядок цілей зберігається.
- Якщо хоча б одна мета відсутня/непозитивна — повідомлення і CancelNextTarget, обидві цілі не ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Готує дві послідовні цілі: заданий об'єкт та знайдений предмет землі.

```csharp
UO.WaitTargetObjectType("self", "0x0E21");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Дозволяє перший serial через GetObject; другий шукає FindType(type,color,1,-1,false). Якщо обидва позитивні, викликає bridge. WaitTargetObject (first, second). Порядок цілей зберігається.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WaitTargetObjectType("lasttarget", "0x0E21", -1);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Якщо хоча б одна мета відсутня/непозитивна — повідомлення і CancelNextTarget, обидві цілі не ставляться. Гілка не оновлює TicksTarget і не використовує предмет.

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
        UO.WaitTargetObjectType("self", "0x0E21", -1);
        UO.Print(UO.Waiting());
        UO.CancelWaitTarget();
        return null;
    }
}
```
