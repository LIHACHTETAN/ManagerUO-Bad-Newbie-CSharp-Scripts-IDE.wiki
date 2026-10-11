[Українська](API-UO-StealthCnt) · [Русский](RU-API-UO-StealthCnt) · [English](EN-API-UO-StealthCnt) · [Deutsch](DE-API-UO-StealthCnt) · [Français](FR-API-UO-StealthCnt) · [Italiano](IT-API-UO-StealthCnt) · [Español](ES-API-UO-StealthCnt) · [繁體中文](ZH-TW-API-UO-StealthCnt) · [日本語](JA-API-UO-StealthCnt) · [한국어](KO-API-UO-StealthCnt)

# UO.StealthCnt

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.StealthCnt();
```

Читає локальний лічильник зміщення персонажа у скритності.

## Параметри

Параметрів немає.

## Повернене значення

int — накопичена сума max(abs(deltaX),abs(deltaY)) між викликами при ?IsHidden?. Це не гарантована кількість серверних stealth-кроків і ліміт, що не залишився.

## Поведінка

- Без Player або коли Player не прихований, скидає count = 0 і зберігає поточні X/Y (або - 1). При скритності порівнює з попередніми збереженими X/Y, додає зміщення та оновлює координати.
- Лічильник змінюється під час читання. Переміщення туди та назад між викликами може бути пропущено; Зміна Z без X/Y не збільшує лічильник.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Читає локальний лічильник зміщення персонажа у скритності.

```csharp
UO.Print(UO.StealthCnt());
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- Без Player або коли Player не прихований, скидає count = 0 і зберігає поточні X/Y (або - 1). При скритності порівнює з попередніми збереженими X/Y, додає зміщення та оновлює координати.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var before = UO.StealthCnt();
    UO.Wait(500);
    UO.Print(UO.StealthCnt() - before);
    return null;
}
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Лічильник змінюється під час читання. Переміщення туди та назад між викликами може бути пропущено; Зміна Z без X/Y не збільшує лічильник.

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
        if (Truth(UO.Hidden()))
        {
            UO.Print(UO.StealthCnt());
        }
        else
        {
            UO.Print(UO.StealthCnt());
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
