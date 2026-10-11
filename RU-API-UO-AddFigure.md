[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.AddFigure(object? arg0);
```

Добавляет локальную фигуру на карту мира ClassicUO и возвращает её идентификатор. Фигура хранится на стороне клиента, игровой сервер не уведомляется.

## Параметры

## Возвращает

`int` — положительный ID добавленной фигуры. `0` возвращается при неверных данных фигуры или отказе карты добавить её. Передавайте полученный ID в `UO.UpdateFigure` или `UO.RemoveFigure`.

## Поведение

- Создаёт локальную фигуру для `WorldMapGump`. Поддерживаются линия, эллипс, прямоугольник, стрелка направления и текст. Координаты `fcWorld` следуют преобразованию и масштабу карты; `fcScreen` отсчитываются относительно окна карты. Отображаются фигуры для выбранного facet.

Формат массива: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` линия, `1` эллипс, `2` прямоугольник, `3` стрелка направления, `4` текст. `coord`: `0` world, `1` screen. `color` использует порядок байтов Delphi `TColor` (`0x00BBGGRR`). Для стрелки с мировыми координатами и `x2=0,y2=0` начальной точкой служит текущий персонаж. Исторические `brushColor` и `brushStyle` принимаются для совместимости; визуальная заливка не гарантирует полного совпадения с Delphi.

Фигура остаётся в клиентской коллекции до удаления/очистки или завершения процесса. Смена facet только скрывает фигуры, относящиеся к другому facet.
- Принимается минимум 9 полей. Если worldNum отсутствует, используется текущая карта; без text берётся пустая строка. kind ограничен 0..4, coord — 0..1; другие значения дают 0. Отрицательный worldNum разрешает отображение на любом facet. Счётчик ID увеличивается до проверки SetYokoMapFigure, поэтому отвергнутая фигура может оставить пропуск в ID. Коллекция WorldMapGump статическая в процессе; обычные скрипты одного manager используют общее persistent runtime state.
- brushColor и brushStyle сохраняются в записи, но текущий renderer их не использует. Линия и прямоугольник рисуются контуром; эллипс состоит из 32 отрезков. Подпись text рисуется только для kind=4; другие kind не выводят её. color задаёт контур в формате COLORREF 0x00BBGGRR.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Красный контур прямоугольника на игровой карте — прямой скрипт

**Параметры и ход выполнения:**

- kind=2 рисует красный контур. Поле text со значением Area сохраняется, но для этого kind подпись не рисуется; текст выводит kind=4.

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

### 2. Стрелка от персонажа к точке игровой карты — функция сценария

**Параметры и ход выполнения:**

- При world-координатах и x2=0,y2=0 начало стрелки берётся из положения персонажа при отрисовке. text со значением East для kind=3 не выводится.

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

### 3. Создать синюю линию между двумя точками текущего facet. — класс сценария

**Параметры и ход выполнения:**

- Создать синюю линию между двумя точками текущего facet.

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
