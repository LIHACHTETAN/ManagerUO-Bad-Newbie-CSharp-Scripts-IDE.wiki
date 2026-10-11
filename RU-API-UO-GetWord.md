[Українська](API-UO-GetWord) · [Русский](RU-API-UO-GetWord) · [English](EN-API-UO-GetWord) · [Deutsch](DE-API-UO-GetWord) · [Français](FR-API-UO-GetWord) · [Italiano](IT-API-UO-GetWord) · [Español](ES-API-UO-GetWord) · [繁體中文](ZH-TW-API-UO-GetWord) · [日本語](JA-API-UO-GetWord) · [한국어](KO-API-UO-GetWord)

# UO.GetWord

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
string UO.GetWord(object? arg0, object? arg1);
string UO.GetWord(object? arg0, object? arg1, object? arg2);
```

Получает отдельное слово или поле из текста. Пригодится для разбора координат, списка приоритетов или сохранённой настройки скрипта.

## Параметры

- `value` — Исходная строка. Функция разбирает именно переданный текст: не читает журнал, файл, экипировку или мир самостоятельно.
- `wordIndex` — Целый индекс слова от 0: 0 — первое, 1 — второе. Отрицательный индекс и индекс не меньше количества слов возвращают пустую строку.
- `delimiter` — Необязательный разделитель. Без него, с "" или с одним пробелом " " текст делится по любым пробельным символам Unicode, включая табуляцию и перевод строки. Иной разделитель — точная последовательность целиком: "::" означает два двоеточия подряд, а не каждое двоеточие. Пустые части отбрасываются; непустые части не обрезаются.

## Возвращает

string — выбранная непустая часть, либо "", если индекс отсутствует. Это текст, а не ID, type или число: для числа отдельно проверьте IsNumeric и преобразуйте значение.

## Поведение

- Работает локально, без пакетов и игровых действий. GetWord и UO.GetWord вызывают один обработчик; GetWordCount и UO.GetWordCount также совпадают. Каждый вызов заново разделяет весь текст. В цикле сохраните количество заранее; для большого многократного разбора лучше хранить уже разобранные поля в массиве. Это не CSV-парсер: кавычки не защищают разделители, пустые столбцы теряются.
- GetWord · GetWordCount · IsNumeric

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.GetWord — 1 — прямой скрипт

**Параметры и ход выполнения:**

- ReadX получает строку "move   1445 1690". Проверяет три слова и имя move; индекс 1 выбирает X. IsNumeric проверяет текст, Convert.ToInt32 возвращает 1445. Это только разбор настройки; персонаж не двигается. При неверной форме возвращается -1.
- ReadX также требует целый X в диапазоне 0..65535 перед Convert.ToInt32; NaN, бесконечность и дробное X отклоняются. Y здесь не проверяется.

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

### 2. UO.GetWord — 2 — функция сценария

**Параметры и ход выполнения:**

- PriorityAt получает список "mage||tank|archer|" и index=1. Разделитель | отбрасывает пустые элементы, поэтому результат tank. Имена произвольные; здесь они не регистрируют ClassMask и не проверяют одежду. Используйте те же правила разделения при подсчёте и выборе.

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

### 3. UO.GetWord — 3 — класс сценария

**Параметры и ход выполнения:**

- ReadPlace делит "Britain::Bank:west" точным разделителем ::. Индекс 1 возвращает Bank:west, внутреннее одиночное двоеточие остаётся. Если нет ровно двух непустых частей, помощник возвращает "". Пробелы вокруг частей сохраняются.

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
