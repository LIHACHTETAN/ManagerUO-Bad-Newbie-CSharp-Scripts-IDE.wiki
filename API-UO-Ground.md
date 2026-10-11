[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
int UO.Ground();
```

Повертає спеціальне позначення землі для параметра контейнера пошуку або призначення перенесення.

## Параметри

Параметрів немає.

## Повернене значення

int, завжди 0. Цей нуль — допустиме позначення землі, а не false, не помилка пошуку, не ID предмета, graphic, номер карти або координати. Не перевіряйте Ground() як ознаку успіху; перевіряйте результат пошуку або перенесення, якому передали це значення.

## Поведінка

- Параметрів немає. Сам виклик Ground() нічого не шукає, не переміщає, не відкриває target, не відправляє пакети та не змінює результати попереднього пошуку. До входу в гру теж повертає 0.
- Передавайте в позицію container/destination команд "FindType", "FindList", Count, "FindTypeEx", "FindTypesArrayEx", "CountEx" або "MoveItem". Пошук бачить завантажені об'єкти світу, але не завантажує далекі клітки. Для перенесення на землю X/Y/Z — координати світу, які не пікселі вікна контейнера.
- FindType(type, color), як і раніше, шукає в інвентарі: другий параметр — колір. Для землі пишіть FindType(type, color, UO.Ground()). У старих компактних FindType/MoveItem число -1 позначає інвентар; у сумісних FindTypeEx/FindTypesArrayEx/CountEx -1 також допускається як земля. Використовуйте UO.Ground() або явне ім'я ground, не переносіть числові позначення між різними командами без перевірки.
- Відмінності позначень між командами та приклади вище описують цей клієнт.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Прочитати позначення землі — прямий скрипт

**Параметри та порядок виконання:**

- destination отримує int 0, Print виводить це число. Сам виклик нічого не викидає.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. Знайти стопку золота на землі - функція сценарію

**Параметри та порядок виконання:**

- 0x0EED - графіка золота; другий -1 означає будь-який hue. Ground() задає пошук у світі, false відключає рекурсію контейнерів. FindTypeEx повертає один serial або 0 за відсутності результату. != 0 перевіряє цей serial. Використовуються поточні FindDistance/FindVertical та список Ignore.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція для пошуку двох графіків на землі — клас сценарію

**Параметри та порядок виконання:**

- FindGroundTypes(firstType, secondType, radius, height) шукає золото 0x0EED і чорні перли 0x0F7A з radius=5 та height=10. оголошення змінної types[1] створює два осередки; colors[0] та containers[0] - по одній. Ціла стопка вважається одним результатом; типи/кольори — альтернативи, що перетинаються контейнери не дублюють ID. Функція повертає збережений масив serial; Finally відновлює обидві межі. Main виводить кожен ID. Код функції наведено повністю.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. Перенести відомий предмет на клітину персонажа - прямий скрипт

**Параметри та порядок виконання:**

- Замініть 0x40001001 на serial доступного предмета. IsObjectExists спочатку перевіряє завантажений об'єкт. MoveItem(item, amount, destination, X, Y, Z): amount=0 - весь стос, Ground() - земля, GetX/GetY/GetZ - світова клітина персонажа. result дорівнює 1, якщо клієнт прийняв запит перенесення, інакше 0. Це результат MoveItem, а не Ground() і не підтвердження доставки від сервера.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
