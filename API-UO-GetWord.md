[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Отримує окреме слово або поле з тексту. Стане в нагоді для розбирання координат, списку пріоритетів або збереженої настройки скрипта.

## Параметри

- `value` - Вихідний рядок. Функція розбирає саме переданий текст: не читає журнал, файл, екіпірування чи світ самостійно.
- `wordIndex` — Цілий індекс слова від 0: 0 — перше, 1 — друге. Негативний індекс та індекс не менше кількості слів повертають порожній рядок.
- `delimiter` — Необов'язковий роздільник. Без нього, з "" або з одним пробілом " " текст ділиться за будь-якими символами Unicode, включаючи табуляцію і переклад рядка. Інший роздільник - точна послідовність цілком: "::" означає дві двокрапки поспіль, а не кожну двокрапку. Порожні частини відкидаються; непорожні частини не обрізаються.

## Повернене значення

string - обрана непуста частина, або "", якщо індекс відсутній. Це текст, а не ID, type чи число: для числа окремо перевірте IsNumeric та перетворіть значення.

## Поведінка

- Працює локально, без пакетів та ігрових дій. GetWord та UO.GetWord викликають один обробник; GetWordCount та UO.GetWordCount також збігаються. Кожен виклик знову розділяє весь текст. У циклі збережіть кількість заздалегідь; для великого багаторазового аналізу краще зберігати вже розібрані поля в масиві. Це не CSV-парсер: лапки не захищають роздільники, порожні стовпці губляться.
- GetWord · GetWordCount · IsNumeric

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. UO.GetWord - 1 - прямий скрипт

**Параметри та порядок виконання:**

- ReadX отримує рядок "move 1445 1690". Перевіряє три слова та ім'я move; індекс 1 вибирає X. IsNumeric перевіряє текст, Convert.ToInt32 повертає 1445. Це лише розбір настроювання; персонаж не рухається. При неправильній формі повертається - 1.
- ReadX також вимагає цілий X у діапазоні 0..65535 перед Convert.ToInt32; NaN, нескінченність та дробове X відхиляються. Y тут не перевіряється.

```csharp
return ReadX("move   1445 1690");

dynamic ReadX(dynamic text)
{
    if (Truth(UO.GetWordCount(text) != 3))
    {
        return -1;
    }
    if (Truth(UO.GetWord(text, 0) != "move"))
    {
        return -1;
    }
    var xText = UO.GetWord(text, 1);
    if (!(Truth(IsNumeric(xText))))
    {
        return -1;
    }
    var x = Convert.ToDouble(xText);
    if (Truth(Convert.ToString(x) == "NaN") || Truth(x < 0) || Truth(x > 65535))
    {
        return -1;
    }
    if (Truth(x != Math.Truncate(x)))
    {
        return -1;
    }
    return Convert.ToInt32(x);
}

bool IsNumeric(object? value) => double.TryParse(Convert.ToString(value), System.Globalization.NumberStyles.Float, System.Globalization.CultureInfo.InvariantCulture, out _);
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. UO.GetWord — 2 — функція сценарію

**Параметри та порядок виконання:**

- PriorityAt отримує список "mage||tank|archer|" та index=1. Розділювач | відкидає порожні елементи, тому результат tank. Довільні імена; тут вони не реєструють ClassMask і не перевіряють одяг. Використовуйте ті самі правила поділу під час підрахунку та вибору.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    return PriorityAt("mage||tank|archer|", 1);
    return null;
}

dynamic PriorityAt(dynamic names, dynamic index)
{
    return UO.GetWord(names, index, "|");
}
```

### 3. UO.GetWord - 3 - клас сценарію

**Параметри та порядок виконання:**

- ReadPlace ділить "Britain::Bank:west" точним роздільником ::. Індекс 1 повертає Bank:west, внутрішня одиночна двокрапка залишається. Якщо немає двох непустих частин, помічник повертає " " . Прогалини навколо частин зберігаються.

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
        return ReadPlace("Britain::Bank:west");
        return null;
    }

    dynamic ReadPlace(dynamic text)
    {
        if (Truth(UO.GetWordCount(text, "::") != 2))
        {
            return "";
        }

        return UO.GetWord(text, 1, "::");
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
