[Українська](API-UO-UpdateFigure) · [Русский](RU-API-UO-UpdateFigure) · [English](EN-API-UO-UpdateFigure) · [Deutsch](DE-API-UO-UpdateFigure) · [Français](FR-API-UO-UpdateFigure) · [Italiano](IT-API-UO-UpdateFigure) · [Español](ES-API-UO-UpdateFigure) · [繁體中文](ZH-TW-API-UO-UpdateFigure) · [日本語](JA-API-UO-UpdateFigure) · [한국어](KO-API-UO-UpdateFigure)

# UO.UpdateFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Замінює опис наявної локальної фігури картки.

## Параметри

- `FigureID` — int ID у state.MapFigures, отриманий AddFigure. Невідомий ID дає 0.
- `figure` - Array або рядок з |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Мінімум перші 9 числових полів; worldNum за промовчанням поточна карта, text за промовчанням порожній.
- `figure[0] (kind)` - kind повинен бути 0..4, coord - 0..1, FigureID - позитивним. WorldMapGump.SetYokoMapFigure повертає 0 при порушенні цих кордонів.
- `figure[1] (coord)` - kind повинен бути 0..4, coord - 0..1, FigureID - позитивним. WorldMapGump.SetYokoMapFigure повертає 0 при порушенні цих кордонів.

## Повернене значення

Числовий прапор "int": "1" - розбір успішний і bridge. "SetMapFigure" повернув ненульовий результат, після чого запис оновлено; 0 — ні ID, помилка структури/числового текстового поля або bridge відмовив.

## Поведінка

- TryMapFigureArg приймає Array чи |string. Перші 9 полів перетворюються; числовий текст перевіряється TryStr2Int. Непідтримуваний вигляд/короткий запис - 0, помилки перетворення іншого виду можуть переривати скрипт.
- У разі відмови bridge існуючий runtime-запис не замінюється. При успіху зберігається SerializeMapFigure з 10 числовими полями та текстом. Фігура лише локальна, не серверний предмет.
- kind: 0 лінія, 1 еліпс (32 відрізка контуру), 2 контур прямокутника, 3 стрілка, 4 текст. coord = 0 - світові координати з перетворенням на карту, coord = 1 - пікселі щодо області малювання карти. x1/y1 та x2/y2 - кінці/кордону; у світової стрілки x2=y2=0 задає початок Player і ціль x1/y1. color — 0x00BBGGRR (молодший червоний byte), колір контуру. brushColor/brushStyle зберігаються, але рендер їх не читає: заливання немає. worldNum<0 показує на будь-якій карті, інакше тільки вказаній. Текст малюється в першій точці (+3 пікселя у нетекстових фігур) шрифтом карти, не кольором контуру.
- WorldMapGump зберігає малюнки у статичному словнику процесу. Звичайні скрипти/чат/макроси одного світу/профілю використовують загальний GetPersistentState та лічильник ID; окремі процеси Manager не ділять малюнки. World.Clear/YokoScripts.Clear та завантаження стану профілю не очищають і не відновлюють цей словник (loader відновлює тільки UserStatics). Тому малюнки можуть пережити зміну світу/профілю в тому самому процесі з урахуванням worldNum; новий стан може повторно виділити вже існуючий ID малюнка. ClearFigures явно очищає малюнки та записи поточного стану. Успіх - запис/видалення даних, не доказ показу.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прямий виклик – прямий скрипт

**Параметри та порядок виконання:**

- Замінює опис наявної локальної фігури картки.

```csharp
dynamic[] figure = new dynamic[checked((int)(8) + 1)];
figure[0] = 0;
figure[1] = 0;
figure[2] = 100;
figure[3] = 100;
figure[4] = 101;
figure[5] = 101;
figure[6] = 0;
figure[7] = 0;
figure[8] = 0;
UO.Print(UO.UpdateFigure(1, figure));
```

### 2. Явний варіант – функція сценарію

**Параметри та порядок виконання:**

- TryMapFigureArg приймає Array чи |string. Перші 9 полів перетворюються; числовий текст перевіряється TryStr2Int. Непідтримуваний вигляд/короткий запис - 0, помилки перетворення іншого виду можуть переривати скрипт.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] figure = new dynamic[checked((int)(10) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = UO.GetX() + 1;
    figure[5] = UO.GetY() + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    figure[10] = "Example";
    var id = UO.AddFigure(figure);
    if (Truth(id > 0))
    {
        UO.Print(UO.UpdateFigure(id, figure));
        UO.RemoveFigure(id);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна допоміжна функція – клас сценарію

**Параметри та порядок виконання:**

- У разі відмови bridge існуючий runtime-запис не замінюється. При успіху зберігається SerializeMapFigure з 10 числовими полями та текстом. Фігура лише локальна, не серверний предмет.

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
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```
