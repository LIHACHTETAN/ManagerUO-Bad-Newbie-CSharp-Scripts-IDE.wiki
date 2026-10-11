[Українська](API-UO-GetArrayLength) · [Русский](RU-API-UO-GetArrayLength) · [English](EN-API-UO-GetArrayLength) · [Deutsch](DE-API-UO-GetArrayLength) · [Français](FR-API-UO-GetArrayLength) · [Italiano](IT-API-UO-GetArrayLength) · [Español](ES-API-UO-GetArrayLength) · [繁體中文](ZH-TW-API-UO-GetArrayLength) · [日本語](JA-API-UO-GetArrayLength) · [한국어](KO-API-UO-GetArrayLength)

# UO.GetArrayLength

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetArrayLength(object? arg0);
```

Вважає безпосередні осередки масиву для обмеженого перебору та безпечного читання індексу.

## Параметри

## Повернене значення

int >= 0. Порожній Array та значення іншого виду дають 0: тільки за результатом не можна перевірити тип. Це кількість, а не bool і останній індекс.

## Поведінка

- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.
- Перевіряє вигляд значення та читає Array.Length без обходу та підсумовування. оголошення змінної values(2) створює три осередки, індекси 0..2, включаючи незаповнені.
- Вкладені елементи рекурсивно не рахуються. Для рядка є Len, для List/Dictionary - їх Count. UO.GetArrayLength - сумісне ім'я тієї ж локальної перевірки.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Скласти кількості з обмеженого списку – прямий скрипт

**Параметри та порядок виконання:**

- оголошення змінної amounts(2) створює три записи. Цикл обходить індекси 0..2 і повертає 150. Кількості складає цикл, а не ArrayLength.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

```csharp
dynamic[] amounts = new dynamic[checked((int)(2) + 1)];
amounts[0] = 50;
amounts[1] = 75;
amounts[2] = 25;
var total = 0;
for (int index = (int)(0); index <= UO.GetArrayLength(amounts) - 1; index += (int)(1))
{
    total += amounts[index];
}
return total;
```

### 2. Окремо порахувати точки та поля координат – функція сценарію.

**Параметри та порядок виконання:**

- У route дві точки Array, у кожній по три осередки координат. Результат 2|3, а не шість. Персонаж не рухається.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] first = new dynamic[checked((int)(2) + 1)];
    first[0] = 100;
    first[1] = 200;
    first[2] = 0;
    dynamic[] second = new dynamic[checked((int)(2) + 1)];
    second[0] = 101;
    second[1] = 200;
    second[2] = 0;
    dynamic[] route = new dynamic[checked((int)(1) + 1)];
    route[0] = first;
    route[1] = second;
    return Convert.ToString(UO.GetArrayLength(route)) + "|" + Convert.ToString(UO.GetArrayLength(route[0]));
    return null;
}
```

### 3. Перевірити перший індекс - клас сценарію

**Параметри та порядок виконання:**

- Рядок дає 0; Main повертає no route до звернення до індексу. Перевірка підходить для порожнього Array, але не розрізняє ці випадки.
- Локальна перевірка: не надсилає запит серверу, не переміщує предмети та не змінює масив. У прикладах подано навчальні дані, а не живий інвентар.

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
        var route = "not an array";
        if (Truth(UO.GetArrayLength(route) == 0))
        {
            return "no route";
        }

        return route[0];
        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
