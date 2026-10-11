[Українська](API-UO-OpenContainer) · [Русский](RU-API-UO-OpenContainer) · [English](EN-API-UO-OpenContainer) · [Deutsch](DE-API-UO-OpenContainer) · [Français](FR-API-UO-OpenContainer) · [Italiano](IT-API-UO-OpenContainer) · [Español](ES-API-UO-OpenContainer) · [繁體中文](ZH-TW-API-UO-OpenContainer) · [日本語](JA-API-UO-OpenContainer) · [한국어](KO-API-UO-OpenContainer)

# UO.OpenContainer

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.OpenContainer(object? arg0);
void UO.OpenContainer(object? arg0, object? arg1);
```

Запитує відкриття контейнера.

## Параметри

- `id` — Serial/ID об'єкта: int, числова/hex-рядок або встановлений аліас, наприклад "lasttarget". Це не graphic/type. До дії перевіряйте завантажений об'єкт.
- `timeout` - Необов'язковий int, мілісекунди; за замовчуванням 0. Негативне значення не додає очікування.

## Повернене значення

void - значення немає. Викликайте окремим рядком; завершення не підтверджує дію сервера.

## Поведінка

- Bridge.OpenContainer викликає UseObject(id), потім UO.Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.
- Без timeout паузи немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує відкриття контейнера.

```csharp
UO.OpenContainer("lasttarget");
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Bridge.OpenContainer викликає UseObject(id), потім UO.Wait(timeout), тільки якщо timeout>0. Пауза фіксована; наявність/вміст контейнера не перевіряється.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.Exists("lasttarget")))
    {
        UO.OpenContainer("lasttarget", 1000);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Без timeout паузи немає. Не слід вважати закінчення паузи доказом відкриття або повного завантаження вмісту.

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
        var id = UO.GetSerial("lasttarget");
        if (Truth(UO.Exists(id)))
        {
            UO.OpenContainer(id, 1000);
            UO.Print(UO.GetName(id));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
