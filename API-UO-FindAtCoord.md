[Українська](API-UO-FindAtCoord) · [Русский](RU-API-UO-FindAtCoord) · [English](EN-API-UO-FindAtCoord) · [Deutsch](DE-API-UO-FindAtCoord) · [Français](FR-API-UO-FindAtCoord) · [Italiano](IT-API-UO-FindAtCoord) · [Español](ES-API-UO-FindAtCoord) · [繁體中文](ZH-TW-API-UO-FindAtCoord) · [日本語](JA-API-UO-FindAtCoord) · [한국어](KO-API-UO-FindAtCoord)

# UO.FindAtCoord

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.FindAtCoord(object? arg0, object? arg1);
```

Шукає завантажені об'єкти світу на одній точній клітинці X/Y поточної картки.

## Параметри

- `X` — світова координата по горизонталі, int 0..65535. Обов'язкова; це не пікселі вікна контейнера.
- `Y` — світова координата по вертикалі, int 0..65535. Обов'язкова. Додаткових параметрів Z, карти, type або радіусу немає.

## Повернене значення

int — serial першого відповідного об'єкта у списку результатів цього клієнта. 0: збігів немає, персонаж відсутній/віддалений або координати поза 0..65535. Це ID об'єкта, не type, кількість або bool. Зберігаються всі 32 біта; перевіряйте != 0, не == true і не > 0. Той самий ID записується в FindItem().

## Поведінка

- Перевіряє невіддалені Item на землі та Mobile, включаючи самого персонажа на цій клітці. Вміст контейнерів та одягнені речі виключені: їх X/Y не можна вважати координатами світу. Serial зі списку Ignore виключаються.
- Підходять усі висоти Z на заданих X/Y. FindDistance та FindVertical не обмежують цей пошук точної клітини. Видно лише завантажені об'єкти поточного світу; ландшафт, статика та інша карта не завантажуються. Пакети не надсилаються, target не відкривається, предмети не переміщуються.
- Кожен дзвінок спочатку очищає попередній пошук. FindCount() вважає об'єкти, FindFullQuantity() підсумовує одиниці в стопках (Mobile додає одну), GetFoundItems() повертає знайдені serial. Спочатку обходяться Item, потім Mobile; всередині колекцій діє поточний порядок перерахування. Збережіть список до наступного пошуку, який замінить результати.
- Порядок вибору та фільтри вище описують реалізацію цього клієнта.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Отримати один ID - прямий скрипт

**Параметри та порядок виконання:**

- 1445 та 1690 — приклад світових X/Y: замініть їх своєю клітиною. id зберігає один serial; HEX виводить його у шістнадцятковому вигляді. != 0 перевіряє наявність результату, не кількість.

```csharp
var id = UO.FindAtCoord(1445, 1690);
if (Truth(id != 0))
{
    UO.Print(Hex(id));
}
else
{
    UO.Print("No loaded object");
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Переглянути всі об'єкти на клітці персонажа – функція сценарію

**Параметри та порядок виконання:**

- x/y читаються у персонажа; ids зберігає список поточного пошуку. Кожен id означає один об'єкт, включаючи цілу стопку. GetType(id) читає graphic/body. Предмети не вибираються та не використовуються.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX("self");
    var y = UO.GetY("self");
    UO.FindAtCoord(x, y);
    var ids = UO.GetFoundItems();
    foreach (var id in ids)
    {
        UO.Print(Hex(id) + " type=" + Hex(UO.GetType(id)));
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 3. Повна функція CountGraphicAt - клас сценарію

**Параметри та порядок виконання:**

- CountGraphicAt(x, y, graphic) один раз шукає клітинку, перебирає збережені ID і рахує об'єкти з потрібною графікою. graphic = 0x0EED - золото. Повертається кількість об'єктів/стопок, не сума одиниць та не true/false; один стос дає один. Функція повністю визначена після Main.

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
        var count = CountGraphicAt(1445, 1690, 0x0EED);
        UO.Print("Objects/stacks: " + Convert.ToString(count));
        return null;
    }

    dynamic CountGraphicAt(dynamic x, dynamic y, dynamic graphic)
    {
        UO.FindAtCoord(x, y);
        var ids = UO.GetFoundItems();
        var count = 0;
        foreach (var id in ids)
        {
            if (Truth(UO.GetType(id) == graphic))
            {
                count += 1;
            }
        }

        return count;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
