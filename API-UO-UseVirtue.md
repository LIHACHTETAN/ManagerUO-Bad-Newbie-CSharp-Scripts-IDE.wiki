[Українська](API-UO-UseVirtue) · [Русский](RU-API-UO-UseVirtue) · [English](EN-API-UO-UseVirtue) · [Deutsch](DE-API-UO-UseVirtue) · [Français](FR-API-UO-UseVirtue) · [Italiano](IT-API-UO-UseVirtue) · [Español](ES-API-UO-UseVirtue) · [繁體中文](ZH-TW-API-UO-UseVirtue) · [日本語](JA-API-UO-UseVirtue) · [한국어](KO-API-UO-UseVirtue)

# UO.UseVirtue

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.UseVirtue(object? arg0);
```

Запитує застосування чесноти.

## Параметри

- `VirtueName` — Ім'я honor/sacrifice/valor/compassion/honesty/humility/justice/spirituality без урахування регістру, з видаленням крайніх прогалин, або double-текст ID 1..8.

## Повернене значення

Числовий прапор int: 1 — допустимий ID 1..8 відправлений через Send_InvokeVirtueRequest; 0 — невідоме ім'я/невірний ID. Це не є підтвердженням ефекту сервера.

## Поведінка

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.
- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Запитує застосування чесноти.

```csharp
UO.Print(UO.UseVirtue("Honor"));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Імена відповідають ID: Honor=1, Sacrifice=2, Valor=3, Compassion=4, Honesty=5, Humility=6, Justice=7, Spirituality=8. Numeric parsing цієї функції використовує int.TryParse, не 0x конвертацію.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.UseVirtue("1"));
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Сама команда не ставить наступну мету і не перевіряє очки/доступність чесноти; це визначає сервер.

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
        var accepted = UO.UseVirtue("Honor");
        if (Truth(accepted))
        {
            UO.Print("Virtue request sent");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
