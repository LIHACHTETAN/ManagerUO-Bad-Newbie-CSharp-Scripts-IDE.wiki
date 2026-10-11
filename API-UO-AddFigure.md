[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.AddFigure(object? arg0);
```

Додає локальну фігуру на карту світу ClassicUO та повертає її ідентифікатор. Фігура зберігається на стороні клієнта, ігровий сервер не повідомляється.

## Параметри

## Повернене значення

`int` — позитивний ID доданої фігури. `0` повертається при невірних даних фігури або відмови карти додати її. Передавайте отриманий ID у `UO.UpdateFigure` або `UO.RemoveFigure`.

## Поведінка

- Створює локальну фігуру для `WorldMapGump`. Підтримуються лінія, еліпс, прямокутник, стрілка напряму та текст. Координати `fcWorld` наслідують перетворення та масштаб карти; `fcScreen` відраховуються щодо вікна картки. Відображаються фігури для вибраного facet.

Формат масиву: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. ?`kind`?: ?`0`? лінія, ?`1`? еліпс, ?`2`? прямокутник, ?`3`? стрілка напряму, ?`4`? текст. `coord`: `0` world, `1` screen. `color` використовує порядок байтів Delphi `TColor` (`0x00BBGGRR`). Для стрілки зі світовими координатами та `x2=0,y2=0` початковою точкою служить поточний персонаж. Історичні `brushColor` та `brushStyle` приймаються для сумісності; візуальне заливання не гарантує повного збігу з Delphi.

Фігура залишається в клієнтській колекції до видалення/очищення або завершення процесу. Зміна facet тільки приховує фігури, що належать до іншого facet.
- Приймається мінімум 9 полів. Якщо worldNum немає, використовується поточна карта; без тексту береться порожній рядок. kind обмежений 0..4, coord - 0..1; інші значення дають 0. Негативний worldNum дозволяє відображення на будь-якому facet. Лічильник ID збільшується до перевірки SetYokoMapFigure, тому відкинута фігура може залишити перепустку в ID. Колекція WorldMapGump статична у процесі; Звичайні скрипти одного manager використовують загальну persistent runtime state.
- brushColor та brushStyle зберігаються в записі, але поточний renderer їх не використовує. Лінія та прямокутник малюються контуром; еліпс складається з 32 відрізків. Підпис text малюється лише для kind=4; інші kind не виводять її. color визначає контур у форматі COLORREF 0x00BBGGRR.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Червоний контур прямокутника на ігровій карті.

**Параметри та порядок виконання:**

- kind = 2 малює червоний контур. Поле text зі значенням Area зберігається, але цього kind підпис не малюється; текст виводить kind=4.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2. Стрілка від персонажа до точки ігрової карти – функція сценарію

**Параметри та порядок виконання:**

- При world-координатах і x2 = 0, y2 = 0 початок стрілки береться зі становища персонажа при малюванні. text із значенням East для kind=3 не виводиться.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3. Створити синю лінію між двома точками поточного facet. - Клас сценарію

**Параметри та порядок виконання:**

- Створити синю лінію між двома точками поточного facet.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
