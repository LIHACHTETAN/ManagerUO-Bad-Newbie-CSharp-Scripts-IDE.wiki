[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Вважає непустими поля тексту. Дозволяє перевірити кількість координат перед розбором та визначити межі перебору списку.

## Параметри

- `value` - Вихідний рядок. Функція розбирає саме переданий текст: не читає журнал, файл, екіпірування чи світ самостійно.
- `delimiter` — Необов'язковий роздільник. Без нього, з "" або з одним пробілом " " текст ділиться за будь-якими символами Unicode, включаючи табуляцію і переклад рядка. Інший роздільник - точна послідовність цілком: "::" означає дві двокрапки поспіль, а не кожну двокрапку. Порожні частини відкидаються; непорожні частини не обрізаються.

## Повернене значення

int – кількість непустих частин. Порожній рядок та рядок лише з роздільників дають 0. Це лічильник, а не bool: 2 теж допустимий результат; перевіряйте count > 0 чи потрібну точну кількість.

## Поведінка

- Працює локально, без пакетів та ігрових дій. GetWord та UO.GetWord викликають один обробник; GetWordCount та UO.GetWordCount також збігаються. Кожен виклик знову розділяє весь текст. У циклі збережіть кількість заздалегідь; для великого багаторазового аналізу краще зберігати вже розібрані поля в масиві. Це не CSV-парсер: лапки не захищають роздільники, порожні стовпці губляться.
- GetWord · GetWordCount · IsNumeric

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.GetWordCount - 1 - прямий скрипт

**Параметри та порядок виконання:**

- HasPoint приймає "1445 1690 0". Потребує рівно три слова та числовий текст у кожному, потім повертає 1; інакше 0. Це лише перевірка форми, а не допустимості картки, меж координат чи прохідності. GetWordCount тут повертає 3, а bool повертає наш помічник.
- HasPoint додатково відхиляє NaN та нескінченності, які сам IsNumeric може прийняти. Дробові кінцеві числа допускаються; перед рухом потрібна окрема перевірка цілих ігрових координат.

```csharp
return HasPoint("1445 1690 0");

dynamic HasPoint(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return 0;
    }
    var i = 0;
    while (Truth(i < 3))
    {
        if (!(Truth(IsNumeric(UO.GetWord(text, i)))))
        {
            return 0;
        }
        var value = Convert.ToString(Convert.ToDouble(UO.GetWord(text, i)));
        if (Truth(value == "NaN") || Truth(value == "Infinity") || Truth(value == "-Infinity"))
        {
            return 0;
        }
        i = i + 1;
    }
    return 1;
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWordCount — 2 — функція сценарію

**Параметри та порядок виконання:**

- JoinPriorities отримує "mage||tank|archer|". Один раз рахує три непусті елементи, перебирає індекси 0..2 і повертає "mage > tank > archer". Початкові, кінцеві та повторні | не створюють окремого пріоритету.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return JoinPriorities("mage||tank|archer|");
    return null;
}

dynamic JoinPriorities(dynamic names)
{
    var count = UO.GetWordCount(names, "|");
    var i = 0;
    var result = "";
    while (Truth(i < count))
    {
        if (Truth(i > 0))
        {
            result = result + " > ";
        }

        result = result + UO.GetWord(names, i, "|");
        i = i + 1;
    }

    return result;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. UO.GetWordCount - 3 - клас сценарію

**Параметри та порядок виконання:**

- CountPlaces отримує "Britain::Bank:west::". Розділювач :: дає два поля, кінцеве порожнє поле видаляється: результат 2. Одиночне: усередині Bank:west не поділяє текст. Це не перелік міст із клієнта, а приклад вашого формату налаштування.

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
        return CountPlaces("Britain::Bank:west::");
        return null;
    }

    dynamic CountPlaces(dynamic text)
    {
        return UO.GetWordCount(text, "::");
    }
}
```
