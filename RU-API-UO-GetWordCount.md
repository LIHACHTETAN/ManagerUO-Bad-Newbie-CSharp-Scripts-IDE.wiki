[Українська](API-UO-GetWordCount) · [Русский](RU-API-UO-GetWordCount) · [English](EN-API-UO-GetWordCount) · [Deutsch](DE-API-UO-GetWordCount) · [Français](FR-API-UO-GetWordCount) · [Italiano](IT-API-UO-GetWordCount) · [Español](ES-API-UO-GetWordCount) · [繁體中文](ZH-TW-API-UO-GetWordCount) · [日本語](JA-API-UO-GetWordCount) · [한국어](KO-API-UO-GetWordCount)

# UO.GetWordCount

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetWordCount(object? arg0);
int UO.GetWordCount(object? arg0, object? arg1);
```

Считает непустые поля текста. Позволяет проверить число координат перед разбором и определить границы перебора списка.

## Параметры

- `value` — Исходная строка. Функция разбирает именно переданный текст: не читает журнал, файл, экипировку или мир самостоятельно.
- `delimiter` — Необязательный разделитель. Без него, с "" или с одним пробелом " " текст делится по любым пробельным символам Unicode, включая табуляцию и перевод строки. Иной разделитель — точная последовательность целиком: "::" означает два двоеточия подряд, а не каждое двоеточие. Пустые части отбрасываются; непустые части не обрезаются.

## Возвращает

int — количество непустых частей. Пустая строка и строка только из разделителей дают 0. Это счётчик, а не bool: 2 тоже допустимый результат; проверяйте count > 0 или нужное точное количество.

## Поведение

- Работает локально, без пакетов и игровых действий. GetWord и UO.GetWord вызывают один обработчик; GetWordCount и UO.GetWordCount также совпадают. Каждый вызов заново разделяет весь текст. В цикле сохраните количество заранее; для большого многократного разбора лучше хранить уже разобранные поля в массиве. Это не CSV-парсер: кавычки не защищают разделители, пустые столбцы теряются.
- GetWord · GetWordCount · IsNumeric

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.GetWordCount — 1 — прямой скрипт

**Параметры и ход выполнения:**

- HasPoint принимает "1445 1690 0". Требует ровно три слова и числовой текст в каждом, затем возвращает 1; иначе 0. Это только проверка формы, а не допустимости карты, границ координат или проходимости. GetWordCount здесь возвращает 3, а bool возвращает наш помощник.
- HasPoint дополнительно отклоняет NaN и бесконечности, которые сам IsNumeric может принять. Дробные конечные числа допускаются; перед движением нужна отдельная проверка целых игровых координат.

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

### 2. UO.GetWordCount — 2 — функция сценария

**Параметры и ход выполнения:**

- JoinPriorities получает "mage||tank|archer|". Один раз считает три непустых элемента, перебирает индексы 0..2 и возвращает "mage > tank > archer". Начальные, конечные и повторные | не создают отдельный приоритет.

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

### 3. UO.GetWordCount — 3 — класс сценария

**Параметры и ход выполнения:**

- CountPlaces получает "Britain::Bank:west::". Разделитель :: даёт два поля, конечное пустое поле удаляется: результат 2. Одиночное : внутри Bank:west не разделяет текст. Это не перечень городов из клиента, а пример вашего формата настройки.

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
