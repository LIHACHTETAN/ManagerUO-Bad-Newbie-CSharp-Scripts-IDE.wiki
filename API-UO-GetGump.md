[Українська](API-UO-GetGump) · [Русский](RU-API-UO-GetGump) · [English](EN-API-UO-GetGump) · [Deutsch](DE-API-UO-GetGump) · [Français](FR-API-UO-GetGump) · [Italiano](IT-API-UO-GetGump) · [Español](ES-API-UO-GetGump) · [繁體中文](ZH-TW-API-UO-GetGump) · [日本語](JA-API-UO-GetGump) · [한국어](KO-API-UO-GetGump)

# UO.GetGump

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetGump(object? arg0);
dynamic UO.GetGump(object? arg0, object? arg1);
dynamic UO.GetGump(object? arg0, object? arg1, object? arg2);
```

Читає поле вибраного серверного гампа. Дозволяє явно задати селектор вікна.

## Параметри

- `gumpId` — Необов'язковий перший int у формах (gumpId,identifier) ​​та (gumpId,identifier,key). int або числовий рядок: спочатку шукається точний збіг GumpID/serial, потім індекс з 0. -1 - вибраний цим скриптом гамп, а якщо його немає - останній у поточному списку. Інші негативні int зберігають 32-бітний ID. Це селектор, на відміну від суворого GumpIndex в NumGump*.
- `identifier` — string без урахування регістру. Усі підтримувані значення та типи результатів наведено у розділі «Повертає». Невідоме ім'я повертає пустий рядок.
- `key` — Необов'язковий int, за замовчуванням -1. Індекс з 0 для button/text/object/command; це не ID контролю. Негативний індекс та вихід за кордон дають 0 для button або порожній рядок для текстових полів. Інші identifier не використовують key.

## Повернене значення

Тип результату залежить від identifier. int: buttonlen – число звичайних кнопок; button - ButtonID за індексом key; textlen – кількість доступних текстових елементів; injid - поточний індекс вікна; replyed - 0 (історія відповідей не зберігається); inclient - 1 для знайденого живого вікна, 0 за відсутності; objectcount - кількість живих контролів, включаючи вкладені. string: serial і gumpid - hex-рядки 0xXXXXXXXX; text - текст елемента за індексом key; object - ім'я типу контролю; command — опис контролю (тип, page, ID, координати, розміри та поля, що підтримуються). За відсутності вікна числові identifier дають 0, рядкові - порожній рядок. injid=0 також є допустимим першим індексом: сам по собі 0 не доводить відсутність вікна. Це не Array і Pascal TGumpInfo.

## Поведінка

- Працює з активними серверними гампами. Рюкзак, карта, налаштування та інші локальні вікна не входять до цього списку. Один виклик читає дані у ігровому потоці; різні дзвінки можуть побачити різні стани списку.
- SelectGump/InfoGump задають вибране вікно тільки в поточному runtime. Якщо вибране вікно закрито, використовується останній елемент поточного списку, який не обов'язково є найновішим за часом.
- textlen/text належать до доступних текстових контролів, а не вихідного пулу рядків серверного пакета. object/command відносяться до всього дерева живих контролів. Індекси різних списків не можна змішувати.
- Кожен дзвінок читає поточний стан окремо. Для узгоджених serial, GumpID та списків використовуйте GetGumpInfo.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати ID вибраного вікна - прямий скрипт

**Параметри та порядок виконання:**

- gumpid та serial повертають рядки, вже оформлені в hex; додатковий Hex не потрібний. Порожні рядки означають відсутність вікна під час читання.

```csharp
var id = UO.GetGump("gumpid");
var serial = UO.GetGump("serial");
UO.Print(id + " / " + serial);
```

### 2. Перерахувати ButtonID – функція сценарію

**Параметри та порядок виконання:**

- buttonlen - кількість кнопок; i — індекс рядка від 0 до count-1. button - ID для відповіді, не графіка і не індекс. Під час зміни вікон перечитайте список.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var count = UO.GetGump("buttonlen");
    var i = 0;
    while (Truth(i < count))
    {
        var button = UO.GetGump("button", i);
        UO.Print(Convert.ToString(button));
        i = i + 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Прочитати текст після вибору клас сценарію

**Параметри та порядок виконання:**

- 0x12345678 — приклад GumpID/serial, замініть ID потрібної форми. text із key=0 читає перший доступний текстовий контроль; це інший список, ніж button.
- SelectGump повідомляє про відсутність зазначеного вікна, але не блокує наступне читання: за потреби окремо перевіряйте повернутий gumpid.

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
        UO.SelectGump(0x12345678);
        if (Truth(UO.GetGump("inclient")))
        {
            var count = UO.GetGump("textlen");
            if (Truth(count > 0))
            {
                UO.Print(UO.GetGump("text", 0));
            }
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
