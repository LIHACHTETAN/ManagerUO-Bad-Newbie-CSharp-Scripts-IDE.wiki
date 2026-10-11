[Українська](API-UO-Track) · [Русский](RU-API-UO-Track) · [English](EN-API-UO-Track) · [Deutsch](DE-API-UO-Track) · [Français](FR-API-UO-Track) · [Italiano](IT-API-UO-Track) · [Español](ES-API-UO-Track) · [繁體中文](ZH-TW-API-UO-Track) · [日本語](JA-API-UO-Track) · [한국어](KO-API-UO-Track)

# UO.Track

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
void UO.Track();
void UO.Track(object? arg0);
void UO.Track(object? arg0, object? arg1, object? arg2);
```

Створює або видаляє локальну стрілку до координат. Допомагає відзначити місце повернення. Не запускає досвід Tracking, не шукає істот і не переміщає персонажа.

## Параметри

- `flag` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `flagRaw` - 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.
- `x` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- `y` - Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.

## Повернене значення

void - значення немає; команда не повертає успіху руху або bool. Змінюється лише локальний маркер.

## Поведінка

- Серверні та локальні стрілки зберігаються окремо. Track(0) не видаляє серверну стрілку. Без графіки маркер зберігається та з'являється під час відкриття вікна. Закриття вікна не видаляє маркери; розрив з'єднання очищає їх. Сервер може перемістити або усунути свою стрілку. Координати не доводять, що ціль досяжна.
- Координати клітини на поточній карті, не пікселі вікна. Z та номер картки не приймаються. Виберіть існуючу точку картки; команда не перевіряє прохідність, не прокладає маршрут і не слідує за метою, що рухається.
- 0 - прибрати локальну стрілку; будь-яке інше ціле – показати. UO.Track() і UO.Track(1) ставлять їх у поточних X/Y персонажа. UO.Track(1, x, y) ставить її у зазначеній точці; UO.Track(0, x, y) ігнорує координати. Двопараметрова форма не входить до зареєстрованого API.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Пряме застосування – прямий скрипт

**Параметри та порядок виконання:**

- UO.Track() запам'ятовує поточну точку: після відходу стрілка показує назад. Точка не оновлюється автоматично за персонажем.

```csharp
UO.Track();
```

### 2. Ігрова умова – функція сценарію

**Параметри та порядок виконання:**

- Показується локальна стрілка до 1450,1690 на поточній карті. Якщо ви вже в межах однієї клітини, Track(0) прибирає її. Підставте свої координати.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = 1450;
    var y = 1690;
    UO.Track(1, x, y);
    if (Truth(UO.GetDistance(x, y) <= 1))
    {
        UO.Track(0);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- Функція MarkIfDistant використовує самі X/Y і distance: якщо мета далі двох клітин, ставить стрілку, інакше прибирає. Функція повністю наведена нижче; руху чи очікування досягнення тут немає.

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
        MarkIfDistant(1450, 1690);
        return null;
    }

    void MarkIfDistant(dynamic x, dynamic y)
    {
        if (Truth(UO.GetDistance(x, y) > 2))
        {
            UO.Track(1, x, y);
        }
        else
        {
            UO.Track(0);
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
