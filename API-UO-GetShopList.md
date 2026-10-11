[Українська](API-UO-GetShopList) · [Русский](RU-API-UO-GetShopList) · [English](EN-API-UO-GetShopList) · [Deutsch](DE-API-UO-GetShopList) · [Français](FR-API-UO-GetShopList) · [Italiano](IT-API-UO-GetShopList) · [Español](ES-API-UO-GetShopList) · [繁體中文](ZH-TW-API-UO-GetShopList) · [日本語](JA-API-UO-GetShopList) · [한국어](KO-API-UO-GetShopList)

# UO.GetShopList

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.GetShopList();
```

Читає товари останньої активної пропозиції NPC-продавця. Дозволяє перевірити тип, кількість та ціну перед купівлею або продажем.

## Параметри

Параметрів немає.

## Повернене значення

Array of string - масив рядків, індекси від 0. Кожен рядок: serial|graphic|hue|amount|price|name. Serial - ID конкретної позиції, graphic - тип, hue - колір; перші три поля записані у 0x-форматі. Amount - доступні одиниці за вирахуванням чернетки у вікні, price - ціна однієї одиниці, name - ім'я. Це не список serial та не bool. Якщо пропозиції немає, масив порожній. Ім'я може містити |: перші п'ять роздільників задають поля, решта є ім'ям.

## Поведінка

- Спочатку звичайним ігровим процесом відкрийте купівлю або продаж у потрібного NPC і дочекайтеся пропозиції сервера. Ці команди самі не шукають продавця, не відкривають торгівлю, не задають ціну особистому vendor і не переносять речі між скриньками. ID продавця параметром не передається: при кількох пропозиціях використовується останнє.
- У менеджері пропозиція зберігається у ігровому сеансі. Закриття графічного клієнта зберігає пропозицію та чернетку, відкриття відновлює вікно. Закриття самого магазину, відповідь, закриття сервером або розрив з'єднання забирають пропозицію. Автокупівля/автопродаж Bad Newbie може обробити його раніше за скрипт.
- Читання не надсилає запитів серверу. Це знімок вже одержаної пропозиції, не гарантія поточного запасу NPC. Поле кількості відображає одиниці, а чи не число рядків/стопок. ArrayLength(rows) вважає позиції. Ціни тут читає GetShopList; SendShopReply не приймає ціну.
- Явний список замінює чернетку, не додається до неї. Повторення одного serial підсумовує кількість; результат обмежений повною кількістю позиції у реченні. Невідомий serial, неправильна чи непозитивна кількість відхиляють всю відповідь до відправки, зберігаючи пропозицію. За відсутності пропозиції SendShopReply повідомляє про помилку. Рядок "0" не є командою скасування; використовуйте "".

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Розібрати першу позицію – прямий скрипт

**Параметри та порядок виконання:**

- "GetWord" використовує індекс від "0": "0" - serial, "1" - graphic, "2" - hue, "3" - кількість, "4" - ціна. Перед rows[0] перевіряється довжина масиву.

```csharp
var rows = UO.GetShopList();
if (Truth(ArrayLength(rows) == 0))
{
    return null;
}
var serial = ReadField(rows[0], 0, "|");
var itemType = ReadField(rows[0], 1, "|");
var amount = Convert.ToInt32(ReadField(rows[0], 3, "|"));
var price = Convert.ToDouble(ReadField(rows[0], 4, "|"));
UO.Print(serial + " / " + itemType + " / " + Convert.ToString(amount) + " / " + Convert.ToString(price));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;

string ReadField(object? row, int index, string separator) { string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None); return index >= 0 && index < fields.Length ? fields[index] : ""; }
```

### 2. Купити до десяти бинтів за обмеженою ціною – функція сценарію

**Параметри та порядок виконання:**

- Тільки для заздалегідь відкритої пропозиції ПОКУПКИ. 0x0E21 - бинти, 5 - максимальна ціна одиниці, 10 - потрібна кількість. Береться перша відповідна позиція; точний serial читається з речення. Код не починає купівлю сам.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var rows = UO.GetShopList();
    for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
    {
        var row = rows[i];
        if (Truth(ReadField(row, 1, "|") == "0x0E21"))
        {
            var price = Convert.ToDouble(ReadField(row, 4, "|"));
            var amount = Convert.ToInt32(ReadField(row, 3, "|"));
            if (Truth(price > 0) && Truth(price <= 5) && Truth(amount > 0))
            {
                if (Truth(amount > 10))
                {
                    amount = 10;
                }

                UO.SendShopReply(ReadField(row, 0, "|") + ":" + Convert.ToString(amount));
                return null;
            }
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
string ReadField(object? row, int index, string separator)
{
    string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
    return index >= 0 && index < fields.Length ? fields[index] : "";
}
```

### 3. Порахувати доступний запас вибраного типу – клас сценарію

**Параметри та порядок виконання:**

- Допоміжна функція наведена повністю: підсумовує поле amount всіх позицій зазначеного типу. При порожній пропозиції повертає 0; це кількість доступних одиниць, не кількість тварин чи предметів на персонажі.

## Shop lists / Списки купівлі та продажу

[Shop lists / Списки купівлі та продажу](Shop-Lists)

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
        var available = CountOfferedType("0x0E21");
        if (Truth(available < 10))
        {
            UO.Print("Bandage stock below 10: " + Convert.ToString(available));
        }

        return null;
    }

    dynamic CountOfferedType(dynamic itemType)
    {
        var total = 0;
        var rows = UO.GetShopList();
        for (int i = (int)(0); i <= ArrayLength(rows) - 1; i += (int)(1))
        {
            if (Truth(ReadField(rows[i], 1, "|") == itemType))
            {
                total = total + Convert.ToInt32(ReadField(rows[i], 3, "|"));
            }
        }

        return total;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
    string ReadField(object? row, int index, string separator)
    {
        string[] fields = (Convert.ToString(row) ?? "").Split(new[] { separator }, StringSplitOptions.None);
        return index >= 0 && index < fields.Length ? fields[index] : "";
    }
}
```
