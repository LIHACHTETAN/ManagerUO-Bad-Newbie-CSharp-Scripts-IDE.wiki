[Українська](API-UO-GetGumpCount) · [Русский](RU-API-UO-GetGumpCount) · [English](EN-API-UO-GetGumpCount) · [Deutsch](DE-API-UO-GetGumpCount) · [Français](FR-API-UO-GetGumpCount) · [Italiano](IT-API-UO-GetGumpCount) · [Español](ES-API-UO-GetGumpCount) · [繁體中文](ZH-TW-API-UO-GetGumpCount) · [日本語](JA-API-UO-GetGumpCount) · [한국어](KO-API-UO-GetGumpCount)

# UO.GetGumpCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetGumpCount();
```

Короткий варіант GetGumpsCount: кількість активних серверних гампів.

## Параметри

Параметрів немає.

## Повернене значення

int >= 0 — кількість вікон, не індекс останнього вікна. 0 — список порожній.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити наявність серверних вікон – прямий скрипт

**Параметри та порядок виконання:**

- Це кількість серверних гампів, а не індекс вікна; локальні рюкзак та карта сюди не входять.

```csharp
int count = UO.GetGumpCount();
UO.Print($"Active server gumps: {count}");
```

### 2. Прочитати ідентифікатори відкритих вікон – функція сценарію

**Параметри та порядок виконання:**

- Індекси починаються з нуля. Між дзвінками список може змінитися, тому перед читанням перевіряється актуальна кількість.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    int count = UO.GetGumpCount();
    for (int index = 0; index < count; index++)
    {
        if (index >= UO.GetGumpCount())
            break;
        UO.Print($"Gump {index}: ID={UO.GetGumpID(index)}, serial={UO.GetGumpSerial(index)}");
    }

    return null;
}
```

### 3. Очікувати вікно з обмеженням часу – клас сценарію

**Параметри та порядок виконання:**

- Очікування обмежене тайм-аутом. Сама наявність вікна не доводить, що це необхідний гамп; для вибору перевіряйте його ID.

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
        bool appeared = await WaitForGump(3000);
        UO.Print(appeared ? "A server gump appeared" : "No server gump within the timeout");
        return null;
    }

    async Task<bool> WaitForGump(int timeoutMs)
    {
        var timer = System.Diagnostics.Stopwatch.StartNew();
        while (timer.ElapsedMilliseconds < timeoutMs)
        {
            if (UO.GetGumpCount() > 0)
                return true;
            await WaitAsync(50);
        }

        return false;
    }
}
```
