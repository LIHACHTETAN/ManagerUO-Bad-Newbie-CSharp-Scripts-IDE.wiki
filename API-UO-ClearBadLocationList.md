[Українська](API-UO-ClearBadLocationList) · [Русский](RU-API-UO-ClearBadLocationList) · [English](EN-API-UO-ClearBadLocationList) · [Deutsch](DE-API-UO-ClearBadLocationList) · [Français](FR-API-UO-ClearBadLocationList) · [Italiano](IT-API-UO-ClearBadLocationList) · [Español](ES-API-UO-ClearBadLocationList) · [繁體中文](ZH-TW-API-UO-ClearBadLocationList) · [日本語](JA-API-UO-ClearBadLocationList) · [한국어](KO-API-UO-ClearBadLocationList)

# UO.ClearBadLocationList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.ClearBadLocationList();
```

Видаляє всі пари, збережені SetBadLocation.

## Параметри

Параметрів немає.

## Повернене значення

void - значення, що повертається немає. Викликайте окремим рядком; це не true/false та не число кроків.

## Поведінка

- Не змінює карту, персонажів чи перешкоди на сервері. Очищається лише прикладний список runtime.
- Вже отриманий масив шляху і знімок заборони маршруту, що йде, не змінюються. Для нового результату повторіть запит шляху або запустіть рух знову. Список SetBadObject очищається окремо.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Очистити список – прямий скрипт

**Параметри та порядок виконання:**

- Параметрів немає.
- Значення, що повертається, немає.

```csharp
UO.ClearBadLocationList();
```

### 2. Почати новий набір заборон - функція сценарію

**Параметри та порядок виконання:**

- Спочатку видаляються попередні пари, потім додається нова.
- Це не фізична перешкода та не зміна клієнтської картки.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.ClearBadLocationList();
    UO.SetBadLocation(1445, 1690);
    return null;
}
```

### 3. Повторити розрахунок після очищення – клас сценарію

**Параметри та порядок виконання:**

- Мета - чотири клітини на схід, Optimized = true, Accuracy = 0.
- Порожній масив після очищення може пояснюватись звичайною перешкодою або лімітом пошуку.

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
        UO.ClearBadLocationList();
        var path = UO.GetPathArray(UO.GetX() + 4, UO.GetY(), true, 0);
        if (Truth(ArrayLength(path) == 0))
        {
            UO.Print("No complete path under current constraints");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
