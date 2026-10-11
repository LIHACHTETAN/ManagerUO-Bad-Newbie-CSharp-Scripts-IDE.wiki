[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Перевіряє один перехід у сусідню світову клітину та повертає прапор прохідності разом із висотою.

## Параметри

- `CurrX` — обов’язкова світова координата X початкової клітинки. Ціле число 0..65535 у межах завантаженої карти; це не координата гампа.
- `CurrY` — обов’язкова світова координата Y початкової клітинки. Ціле число 0..65535 у межах завантаженої карти; це не координата гампа.
- `CurrZ` — Обов'язкова вихідна висота −128..127. Це висота світу, чи не номер поверху. Неприпустима висота відхиляється, не обрізається.
- `DestX` — обов’язкова світова координата X цільової клітинки. Ціле число 0..65535 у межах завантаженої карти; це не координата гампа.
- `DestY` — обов’язкова світова координата Y цільової клітинки. Ціле число 0..65535 у межах завантаженої карти; це не координата гампа.
- `DestZ` — Обов'язковий вхідний запасний Z, зазвичай CurrZ. Це не var: змінна не змінюється і не ставить необхідний поверх. Розраховану висоту читайте із результату [1]. Цей Bridge завжди повертає свою висоту; аргумент необхідний сумісності з формою Pascal.
- `WorldNum` — Обов'язковий номер картки: UO.WorldNum(). Перевіряється лише поточна картка з відомими розмірами; інша картка не завантажується.

## Повернене значення

Array з двох int: [0] - прохідність, 1 (умова виконано), 0 (умова не виконано); [1] - розрахована Z. Лише перший елемент логічний. Сам масив не можна порівнювати з true. Висота 0/негативна допустима; при [0]=0 висота не доводить досяжність. Відхилення аргументів повертає [0, CurrZ].

## Поведінка

- Немає руху, відкриття дверей, прицілу чи мережевих пакетів. Читається локальна геометрія; сервер може пізніше відхилити крок. Два запити можуть бачити різний стан.
- Приймається сусідня клітина (різниця X/Y не більше 1). Більш далека мета, вихід за карту, відсутність персонажа/карти та IsDestroyed дають відмову до розрахунку. Для повноцінного маршруту використовуйте GetPathArray або NewMoveXY.
- Однакові допустимі X/Y дають [1, CurrZ] без перевірки колізій: крок не потрібен. Це не перевірка можливості піти з клітки. Стан персонажа та чинні правила Pathfinder впливають на сусідній крок; без завантаженої геометрії може бути відхилений.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Перевірити клітинку на схід - прямий скрипт

**Параметри та порядок виконання:**

- x/y/z – вихідна позиція, x+1/y – сусідня клітина, шостий параметр z – запасний Z, останній – поточна карта. result[0] перевіряється до використання result[1].

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Прочитати Z без зміни вхідного аргументу – функція сценарію

**Параметри та порядок виконання:**

- proposedZ залишається 0 після виклику. targetZ береться з result[1], а не з аргументу. У разі відмови приклад не робить висновків про висоту.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Повна функція IsCellOpen - клас сценарію

**Параметри та порядок виконання:**

- Повний помічник нижче Main приймає вихідні X/Y/Z, цільові X/Y та карту. Він додає обов'язковий шостий аргумент і повертає лише int 1/0, а не масив. Тому результат IsCellOpen можна порівнювати з true. Код не рухає персонажа.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
