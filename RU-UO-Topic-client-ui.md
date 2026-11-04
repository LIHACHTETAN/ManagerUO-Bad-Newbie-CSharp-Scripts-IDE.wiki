[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Клиент UI

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Вывод сообщений, служебные окна, отображение объектов и открытие IDE. Эти действия не заменяют отправку речи серверу.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Print | [UO.Print](RU-UO-Topic-client-ui#uoprint-1) |
| ClientPrint | [UO.ClientPrint](RU-UO-Topic-client-ui#uoclientprint) |
| Info Window | [UO.FillInfoWindow](RU-UO-Topic-client-ui#uofillinfowindow-1) · [UO.ClearInfoWindow](RU-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillNewWindow](RU-UO-Topic-client-ui#uofillnewwindow) |
| Text Window | [UO.TextOpen](RU-UO-Topic-client-ui#uotextopen) · [UO.TextPrint](RU-UO-Topic-client-ui#uotextprint) · [UO.TextClear](RU-UO-Topic-client-ui#uotextclear) · [UO.TextClose](RU-UO-Topic-client-ui#uotextclose) |
| Простые Гампы | [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uoclosesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](RU-UO-Topic-client-ui#uocloseclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](RU-UO-Topic-client-ui#uocircletrans) |
| Show Z | [UO.SetShowZ](RU-UO-Topic-client-ui#uosetshowz) |
| Open IDE | [UO.OpenIDE](RU-UO-Topic-client-ui#uoopenide) |

<a id="все-команды-темы"></a>
## Все команды темы

### Сообщения

[UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.ClientPrint](RU-UO-Topic-client-ui#uoclientprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uoclientprintex) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.ColorPrint](RU-UO-Topic-client-ui#uocolorprint) · [UO.ConsolePrint](RU-UO-Topic-client-ui#uoconsoleprint) · [UO.ServerPrint](RU-UO-Topic-client-ui#uoserverprint) · [UO.SetSilentMode](RU-UO-Topic-client-ui#uosetsilentmode) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor) · [UO.FontColor](RU-UO-Topic-client-ui#uofontcolor)

### Окна

[UO.ClearInfoWindow](RU-UO-Topic-client-ui#uoclearinfowindow) · [UO.FillInfoWindow](RU-UO-Topic-client-ui#uofillinfowindow-1) · [UO.FillNewWindow](RU-UO-Topic-client-ui#uofillnewwindow) · [UO.TextOpen](RU-UO-Topic-client-ui#uotextopen) · [UO.TextClear](RU-UO-Topic-client-ui#uotextclear) · [UO.TextClose](RU-UO-Topic-client-ui#uotextclose) · [UO.TextPrint](RU-UO-Topic-client-ui#uotextprint) · [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uoclosesimplegump) · [UO.CloseClientUIWindow](RU-UO-Topic-client-ui#uocloseclientuiwindow) · [UO.ShowJournal](RU-UO-Topic-client-ui#uoshowjournal) · [UO.OpenIDE](RU-UO-Topic-client-ui#uoopenide) · [UO.HelpRequest](RU-UO-Topic-client-ui#uohelprequest) · [UO.ActivateHandle](RU-UO-Topic-client-ui#uoactivatehandle) · [UO.CloseHandle](RU-UO-Topic-client-ui#uoclosehandle) · [UO.Snap](RU-UO-Topic-client-ui#uosnap)

### Отображение объекта

[UO.Hide](RU-UO-Topic-client-ui#uohide) · [UO.ClientHide](RU-UO-Topic-client-ui#uoclienthide) · [UO.ClientMarkChar](RU-UO-Topic-client-ui#uoclientmarkchar) · [UO.CircleTrans](RU-UO-Topic-client-ui#uocircletrans) · [UO.SetShowZ](RU-UO-Topic-client-ui#uosetshowz) · [UO.Morph](RU-UO-Topic-client-ui#uomorph)

### Цифры

[UO.AddFigure](RU-UO-Topic-client-ui#uoaddfigure) · [UO.UpdateFigure](RU-UO-Topic-client-ui#uoupdatefigure) · [UO.RemoveFigure](RU-UO-Topic-client-ui#uoremovefigure) · [UO.ClearFigures](RU-UO-Topic-client-ui#uoclearfigures)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Print

[Параметры, результат и все сценарии](RU-UO-Topic-client-ui#uoprint-1)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Параметры, результат и все сценарии](RU-UO-Topic-client-ui#uofillinfowindow-1)

```csharp
UO.FillInfoWindow("Status ready");
```

## Полное описание команд

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uoactivatehandle) · [Русский](RU-UO-Topic-client-ui#uoactivatehandle) · [English](EN-UO-Topic-client-ui#uoactivatehandle) · [Deutsch](DE-UO-Topic-client-ui#uoactivatehandle) · [Français](FR-UO-Topic-client-ui#uoactivatehandle) · [Italiano](IT-UO-Topic-client-ui#uoactivatehandle) · [Español](ES-UO-Topic-client-ui#uoactivatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoactivatehandle) · [日本語](JA-UO-Topic-client-ui#uoactivatehandle) · [한국어](KO-UO-Topic-client-ui#uoactivatehandle)

<a name="uo-activatehandle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ActivateHandle();
```

Передаёт Windows/SDL запрос поднять окно текущего клиента на передний план. Аргументов и результата нет. Это команда управления окном, а не применение предмета, навыка или цели; фактический фокус зависит от оконной системы.

<a name="uo-activatehandle-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-activatehandle-возвращает"></a>
### Возвращает

`void`. Вызов только запрашивает активацию окна; он не подтверждает, что оконная система перевела его на передний план.

<a name="uo-activatehandle-поведение"></a>
### Поведение

- Клиент поднимает окно игрового представления через SDL. Команда не отправляет игровой пакет и не выполняет действие в мире. Свернутое окно или ограничения оконной системы могут помешать фактическому фокусу.
- RequireGameView требует Client.Game. Если графическое окно ClassicUO не открыто, bridge выбрасывает InvalidOperationException. SDL_RaiseWindow запрашивает поднятие существующего окна; решение о фокусе остаётся у оконной системы.

<a name="uo-activatehandle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-activatehandle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ActivateHandle");
UO.ActivateHandle();
```

<a name="uo-activatehandle-1-запросить-вывод-окна-клиента-на-передний-план--прямой-скрипт"></a>
#### 1. Запросить вывод окна клиента на передний план. — прямой скрипт

**Параметры и ход выполнения:**

- Запросить вывод окна клиента на передний план.

```csharp
UO.ActivateHandle();
```

<a name="uo-activatehandle-2-не-запрашивать-фокус-окна-до-подключения-к-игре--функция-сценария"></a>
#### 2. Не запрашивать фокус окна до подключения к игре. — функция сценария

**Параметры и ход выполнения:**

- Не запрашивать фокус окна до подключения к игре.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()))
    {
        UO.ActivateHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-activatehandle-3-обернуть-действие-окном-в-повторно-используемую-процедуру--класс-сценария"></a>
#### 3. Обернуть действие окном в повторно используемую процедуру. — класс сценария

**Параметры и ход выполнения:**

- Обернуть действие окном в повторно используемую процедуру.
- Выполнить запрос через вспомогательную процедуру.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-activatehandle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-activatehandle-uoactivatehandle--uoactivatehandle"></a>
#### `UO.ActivateHandle()` — `UO.ActivateHandle()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ActivateHandle`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoactivatehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ActivateHandle`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgeactivatehandle): `bridge.ActivateHandle()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ActivateHandle() => bridge.ActivateHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uoaddfigure) · [Русский](RU-UO-Topic-client-ui#uoaddfigure) · [English](EN-UO-Topic-client-ui#uoaddfigure) · [Deutsch](DE-UO-Topic-client-ui#uoaddfigure) · [Français](FR-UO-Topic-client-ui#uoaddfigure) · [Italiano](IT-UO-Topic-client-ui#uoaddfigure) · [Español](ES-UO-Topic-client-ui#uoaddfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoaddfigure) · [日本語](JA-UO-Topic-client-ui#uoaddfigure) · [한국어](KO-UO-Topic-client-ui#uoaddfigure)

<a name="uo-addfigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.AddFigure(object? figure);
```

Добавляет локальную фигуру на карту мира ClassicUO и возвращает её идентификатор. Фигура хранится на стороне клиента, игровой сервер не уведомляется.

<a name="uo-addfigure-параметры"></a>
### Параметры

<a name="uo-addfigure-возвращает"></a>
### Возвращает

`int` — положительный ID добавленной фигуры. `0` возвращается при неверных данных фигуры или отказе карты добавить её. Передавайте полученный ID в `UO.UpdateFigure` или `UO.RemoveFigure`.

<a name="uo-addfigure-поведение"></a>
### Поведение

- Создаёт локальную фигуру для `WorldMapGump`. Поддерживаются линия, эллипс, прямоугольник, стрелка направления и текст. Координаты `fcWorld` следуют преобразованию и масштабу карты; `fcScreen` отсчитываются относительно окна карты. Отображаются фигуры для выбранного facet.

Формат массива: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` линия, `1` эллипс, `2` прямоугольник, `3` стрелка направления, `4` текст. `coord`: `0` world, `1` screen. `color` использует порядок байтов Delphi `TColor` (`0x00BBGGRR`). Для стрелки с мировыми координатами и `x2=0,y2=0` начальной точкой служит текущий персонаж. Исторические `brushColor` и `brushStyle` принимаются для совместимости; визуальная заливка не гарантирует полного совпадения с Delphi.

Фигура остаётся в клиентской коллекции до удаления/очистки или завершения процесса. Смена facet только скрывает фигуры, относящиеся к другому facet.
- Принимается минимум 9 полей. Если worldNum отсутствует, используется текущая карта; без text берётся пустая строка. kind ограничен 0..4, coord — 0..1; другие значения дают 0. Отрицательный worldNum разрешает отображение на любом facet. Счётчик ID увеличивается до проверки SetYokoMapFigure, поэтому отвергнутая фигура может оставить пропуск в ID. Коллекция WorldMapGump статическая в процессе; обычные скрипты одного manager используют общее persistent runtime state.
- brushColor и brushStyle сохраняются в записи, но текущий renderer их не использует. Линия и прямоугольник рисуются контуром; эллипс состоит из 32 отрезков. Подпись text рисуется только для kind=4; другие kind не выводят её. color задаёт контур в формате COLORREF 0x00BBGGRR.

<a name="uo-addfigure-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-addfigure-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-addfigure-1-красный-контур-прямоугольника-на-игровой-карте--прямой-скрипт"></a>
#### 1. Красный контур прямоугольника на игровой карте — прямой скрипт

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

<a name="uo-addfigure-2-стрелка-от-персонажа-к-точке-игровой-карты--функция-сценария"></a>
#### 2. Стрелка от персонажа к точке игровой карты — функция сценария

**Параметры и ход выполнения:**

- При world-координатах и x2=0,y2=0 начало стрелки берётся из положения персонажа при отрисовке. text со значением East для kind=3 не выводится.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-addfigure-3-создать-синюю-линию-между-двумя-точками-текущего-facet--класс-сценария"></a>
#### 3. Создать синюю линию между двумя точками текущего facet. — класс сценария

**Параметры и ход выполнения:**

- Создать синюю линию между двумя точками текущего facet.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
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

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-addfigure-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-addfigure-uoaddfigurefigure--uoaddfigureany"></a>
#### `UO.AddFigure(figure)` — `UO.AddFigure(Any)`

**Параметры:** `figure` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(0, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addfigure":

                {

                    if (!TryMapFigureArg(0, out int[] figure, out string figureText))

                        return InjectionValue.Zero;

                    int id = state.NextMapFigureId++;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.Zero;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return new InjectionValue(id);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uocharprint) · [Русский](RU-UO-Topic-client-ui#uocharprint) · [English](EN-UO-Topic-client-ui#uocharprint) · [Deutsch](DE-UO-Topic-client-ui#uocharprint) · [Français](FR-UO-Topic-client-ui#uocharprint) · [Italiano](IT-UO-Topic-client-ui#uocharprint) · [Español](ES-UO-Topic-client-ui#uocharprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocharprint) · [日本語](JA-UO-Topic-client-ui#uocharprint) · [한국어](KO-UO-Topic-client-ui#uocharprint)

<a name="uo-charprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CharPrint(object? color, object? msg);
void UO.CharPrint(object? id, object? color, object? msg);
```

Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.

<a name="uo-charprint-параметры"></a>
### Параметры

- `id` — Serial объекта, а не graphic/type или координата. UO.CharPrint в форме с тремя аргументами понимает также self, lasttarget и сохранённые имена объектов. Для SenderID в UO.ClientPrintEx используйте число, например UO.Hex2Int(UO.GetSerial("self")); строковые псевдонимы там не разрешаются как объекты.
- `color` — UO hue, а не RGB. Берутся младшие 16 бит числа; 0x0044 — пример. -1 превращается в 0xFFFF, а не означает «любой цвет». Цвет ConColor здесь не используется.

<a name="uo-charprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-charprint-поведение"></a>
### Поведение

- Объект должен существовать в загруженном мире и не быть удалённым; пустой текст или отсутствующая цель не рисуются. Команда не загружает объект с сервера. Сервер и другие игроки эту надпись не получают. Без игрового окна надпись невозможно увидеть в мире; это не замена системному журналу менеджера.
- UO.CharPrint(color, msg) выбирает своего персонажа. UO.CharPrint(id, color, msg) выбирает указанный объект. Обе формы используют шрифт 3. UO.ClientPrintEx требует все четыре аргумента в порядке SenderID, Color, Font, Text.
- Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uoaddtosystemjournalex)

<a name="uo-charprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-charprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CharPrint");
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-1-uocharprint--1--прямой-скрипт"></a>
#### 1. UO.CharPrint — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первая форма CharPrint помещает Ready над своим персонажем. ClientPrintEx получает его serial через UO.Hex2Int(UO.GetSerial("self")) и явно передаёт шрифт 3. Надпись не включает никакой игровой режим.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
UO.CharPrint(0x0044, "Ready");
```

<a name="uo-charprint-2-uocharprint--2--функция-сценария"></a>
#### 2. UO.CharPrint — 2 — функция сценария

**Параметры и ход выполнения:**

- target — serial последней цели. Ноль означает, что в этом примере отмечать некого. Selected target — только локальная подпись: цель не атакуется и активный серверный таргет не заполняется.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.CharPrint(target, 0x0044, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-charprint-3-uocharprint--3--класс-сценария"></a>
#### 3. UO.CharPrint — 3 — класс сценария

**Параметры и ход выполнения:**

- ShowWeightWarning полностью объявлена ниже. Она сравнивает вес с положительным известным пределом и пишет над своим персонажем только при перегрузе; ничего не выбрасывает. Convert.ToString превращает вес в текст.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.CharPrint(UO.Hex2Int(UO.GetSerial("self")), 0x0044, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-charprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-charprint-uocharprintcolor-msg--uocharprintintegerstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(Integer,String)`

**Параметры:** `color` (Integer/String), `msg` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, color, msg)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int color, string msg) => CharPrint(bridge.Self, color, msg);
```

<a name="uo-charprint-uocharprintcolor-msg--uocharprintstringstring"></a>
#### `UO.CharPrint(color, msg)` — `UO.CharPrint(String,String)`

**Параметры:** `color` (Integer/String), `msg` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(bridge.Self, NumberConversions.ToInt(color), msg)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-9#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Self`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgeself): `bridge.Self`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(string color, string msg) => CharPrint(bridge.Self, NumberConversions.ToInt(color), msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintanyanyany"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Any,Any,Any)`

**Параметры:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuocharprint).
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint): `CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(InjectionValue id, InjectionValue color, InjectionValue msg) 

            => CharPrint(GetObject(id), NumberConversions.ToInt(color), (string)msg);
```

<a name="uo-charprint-uocharprintid-color-msg--uocharprintintegerintegerstring"></a>
#### `UO.CharPrint(id, color, msg)` — `UO.CharPrint(Integer,Integer,String)`

**Параметры:** `id` (Any/Integer), `color` (Any/Integer), `msg` (Any/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CharPrint`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuocharprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrint`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgecharprint): `bridge.CharPrint(id, color, msg)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CharPrint(int id, int color, string msg) => bridge.CharPrint(id, color, msg);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uocircletrans) · [Русский](RU-UO-Topic-client-ui#uocircletrans) · [English](EN-UO-Topic-client-ui#uocircletrans) · [Deutsch](DE-UO-Topic-client-ui#uocircletrans) · [Français](FR-UO-Topic-client-ui#uocircletrans) · [Italiano](IT-UO-Topic-client-ui#uocircletrans) · [Español](ES-UO-Topic-client-ui#uocircletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocircletrans) · [日本語](JA-UO-Topic-client-ui#uocircletrans) · [한국어](KO-UO-Topic-client-ui#uocircletrans)

<a name="uo-circletrans-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? enabled);
```

Читает или меняет настройку круга прозрачности активного профиля.

<a name="uo-circletrans-параметры"></a>
### Параметры

- `enabled` — int: 0 выключает, любое ненулевое значение включает. Без аргумента настройка только читается.

<a name="uo-circletrans-возвращает"></a>
### Возвращает

Без аргумента int 1/0; форма с аргументом возвращает null.

<a name="uo-circletrans-поведение"></a>
### Поведение

- Чтение при отсутствии профиля даёт 0. Запись при отсутствии профиля печатает ошибку; при наличии профиля меняет UseCircleOfTransparency и сохраняет профиль. Это визуальная настройка клиента.

<a name="uo-circletrans-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-circletrans-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.CircleTrans();
UO.Print("CircleTrans: " + Convert.ToString(result));
```

<a name="uo-circletrans-1-прочитать-настройку--прямой-скрипт"></a>
#### 1. Прочитать настройку — прямой скрипт

**Параметры и ход выполнения:**

- Чтение не меняет профиль.

```csharp
var enabled = UO.CircleTrans();
UO.Print(Convert.ToString(enabled));
```

<a name="uo-circletrans-2-включить-прозрачность--функция-сценария"></a>
#### 2. Включить прозрачность — функция сценария

**Параметры и ход выполнения:**

- Запись сохраняет включённый круг прозрачности.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.CircleTrans(1);
    return null;
}
```

<a name="uo-circletrans-3-восстановить-прежнее-значение--класс-сценария"></a>
#### 3. Восстановить прежнее значение — класс сценария

**Параметры и ход выполнения:**

- Сохранённый флаг восстанавливается после временной смены настройки.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-circletrans-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-circletrans-uocircletrans--uocircletrans"></a>
#### `UO.CircleTrans()` — `UO.CircleTrans()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](RU-Runtime-Helpers-E#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int CircleTrans() => bridge.CircleTrans();
```

<a name="uo-circletrans-uocircletransenabled--uocircletransinteger"></a>
#### `UO.CircleTrans(enabled)` — `UO.CircleTrans(Integer)`

**Параметры:** `enabled` (Integer)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CircleTrans`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuocircletrans).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CircleTrans`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgecircletrans): `bridge.CircleTrans(enabled)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CircleTrans(int enabled) => bridge.CircleTrans(enabled);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uoclearfigures) · [Русский](RU-UO-Topic-client-ui#uoclearfigures) · [English](EN-UO-Topic-client-ui#uoclearfigures) · [Deutsch](DE-UO-Topic-client-ui#uoclearfigures) · [Français](FR-UO-Topic-client-ui#uoclearfigures) · [Italiano](IT-UO-Topic-client-ui#uoclearfigures) · [Español](ES-UO-Topic-client-ui#uoclearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearfigures) · [日本語](JA-UO-Topic-client-ui#uoclearfigures) · [한국어](KO-UO-Topic-client-ui#uoclearfigures)

<a name="uo-clearfigures-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearFigures();
```

Удаляет все пользовательские фигуры карты и их записи runtime.

<a name="uo-clearfigures-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-clearfigures-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-clearfigures-поведение"></a>
### Поведение

- Очищает WorldMapGump.ClearYokoMapFigures и state.MapFigures. Базовая карта и UserStatics не изменяются.
- ClearYokoMapFigures очищает статическую коллекцию WorldMapGump в процессе, затем команда очищает MapFigures своего runtime state. Эта область очистки определяется общей клиентской коллекцией, а не только именем вызывающего скрипта.
- Обычные пользовательские метки карты (userMarkers.usr) сохраняются.

<a name="uo-clearfigures-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clearfigures-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearFigures");
UO.ClearFigures();
```

<a name="uo-clearfigures-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет все пользовательские фигуры карты и их записи runtime.

```csharp
UO.ClearFigures();
```

<a name="uo-clearfigures-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Создать локальную фигуру текущей карты, затем удалить все пользовательские фигуры.

```csharp
return  RunScenario();
 object? RunScenario()
{
    dynamic[] figure = new dynamic[checked((int)(9) + 1)];
    figure[0] = 0;
    figure[1] = 0;
    figure[2] = UO.GetX();
    figure[3] = UO.GetY();
    figure[4] = figure[2] + 1;
    figure[5] = figure[3] + 1;
    figure[6] = 0;
    figure[7] = 0;
    figure[8] = 0;
    figure[9] = UO.WorldNum();
    var figureId = UO.AddFigure(figure);
    UO.ClearFigures();
    return null;
}
```

<a name="uo-clearfigures-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearfigures-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clearfigures-uoclearfigures--uoclearfigures"></a>
#### `UO.ClearFigures()` — `UO.ClearFigures()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClearMapFigures`](RU-Runtime-Helpers-D#classicuogamemanagersclassicuoinjectionapibridgeclearmapfigures): `bridge.ClearMapFigures()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearfigures":

                    bridge.ClearMapFigures();

                    state.MapFigures.Clear();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uoclearinfowindow) · [Русский](RU-UO-Topic-client-ui#uoclearinfowindow) · [English](EN-UO-Topic-client-ui#uoclearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uoclearinfowindow) · [Français](FR-UO-Topic-client-ui#uoclearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uoclearinfowindow) · [Español](ES-UO-Topic-client-ui#uoclearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclearinfowindow) · [日本語](JA-UO-Topic-client-ui#uoclearinfowindow) · [한국어](KO-UO-Topic-client-ui#uoclearinfowindow)

<a name="uo-clearinfowindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClearInfoWindow();
```

Очищает строки клиентского текстового окна.

<a name="uo-clearinfowindow-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-clearinfowindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-clearinfowindow-поведение"></a>
### Поведение

- TextClear очищает буфер; если окно было открыто, обновляет его пустым содержимым. Окно не обязательно закрывается.

<a name="uo-clearinfowindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clearinfowindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClearInfoWindow");
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-1-очистить-состояние--прямой-скрипт"></a>
#### 1. Очистить состояние — прямой скрипт

**Параметры и ход выполнения:**

- Очищает строки клиентского текстового окна.

```csharp
UO.ClearInfoWindow();
```

<a name="uo-clearinfowindow-2-очистить-после-настройки--функция-сценария"></a>
#### 2. Очистить после настройки — функция сценария

**Параметры и ход выполнения:**

- Очистить ранее добавленную строку текстового окна.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.FillInfoWindow("status");
    UO.ClearInfoWindow();
    return null;
}
```

<a name="uo-clearinfowindow-3-повторная-очистка--класс-сценария"></a>
#### 3. Повторная очистка — класс сценария

**Параметры и ход выполнения:**

- Очистка пустого набора допустима и не создаёт новую настройку.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clearinfowindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clearinfowindow-uoclearinfowindow--uoclearinfowindow"></a>
#### `UO.ClearInfoWindow()` — `UO.ClearInfoWindow()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clearinfowindow": bridge.TextClear(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uoclienthide) · [Русский](RU-UO-Topic-client-ui#uoclienthide) · [English](EN-UO-Topic-client-ui#uoclienthide) · [Deutsch](DE-UO-Topic-client-ui#uoclienthide) · [Français](FR-UO-Topic-client-ui#uoclienthide) · [Italiano](IT-UO-Topic-client-ui#uoclienthide) · [Español](ES-UO-Topic-client-ui#uoclienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclienthide) · [日本語](JA-UO-Topic-client-ui#uoclienthide) · [한국어](KO-UO-Topic-client-ui#uoclienthide)

<a name="uo-clienthide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientHide(object? objID);
```

Скрывает по serial загруженный предмет или другого персонажа только в отображении ClassicUO, включая контейнеры, paperdoll и надетые вещи.

<a name="uo-clienthide-параметры"></a>
### Параметры

- `objID` — Serial конкретного загруженного объекта: int либо hex/десятичная строка. Это не graphic/type. Для сохранённого имени используйте GetSerial(name). Параметр обязателен; прицел не появляется.

<a name="uo-clienthide-возвращает"></a>
### Возвращает

int 1 после передачи команды bridge. Исторический результат не подтверждает наличие объекта: даже для неизвестного serial или self bridge выводит отказ, а runtime возвращает 1. Не используйте это значение как проверку успешного скрытия. В метаданных совместимости указан object?.

<a name="uo-clienthide-поведение"></a>
### Поведение

- Требуется ровно один аргумент. Для выбора мышью используйте UO.Hide().
- Hide(serial) действует сразу на известный загруженный объект. Передавайте serial конкретной стопки/предмета, а не graphic/type. Выбранная стопка скрывается целиком независимо от Amount.
- Предмет остаётся в контейнере: количество, владелец, содержимое и серверное состояние не меняются. FindType/GetContent по-прежнему могут его найти. Скрытие не является фильтром поиска, переносом, удалением, навыком Hiding или серверной невидимостью.
- Обычный контейнер, торговое окно и сетка добычи не рисуют скрытый предмет и не принимают по нему клики/перетаскивание. Флаг сохраняется при перестройке и повторном открытии окна, пока используется тот же загруженный объект.
- Надетая вещь исчезает с paperdoll, из маленького слота и с изображения персонажа. Она остаётся надетой: слой, броня и состояние на сервере не меняются. Скрытая роба больше не перекрывает нижнюю одежду. Изображение персонажа в менеджере обновляется по тому же флагу; список настоящей экипировки остаётся доступным.
- Собственного персонажа, землю и статику Hide не скрывает. Несуществующий serial даёт сообщение. Если скрыть саму сумку, это не закрывает уже открытое окно её содержимого и не скрывает каждый вложенный предмет автоматически.
- Отдельной команды Unhide в текущем API нет. Скрытие принадлежит загруженному экземпляру объекта: его удаление из мира клиента и новая загрузка (например, при переподключении) сбрасывают флаг. Простое закрытие/открытие сундука не является гарантированным способом вернуть предмет.

<a name="uo-clienthide-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clienthide-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.ClientHide(0x40001234);
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-clienthide-1-скрыть-предмет-по-известному-id--прямой-скрипт"></a>
#### 1. Скрыть предмет по известному ID — прямой скрипт

**Параметры и ход выполнения:**

- ObjID — конкретный предмет, не его type. Он исчезает из отображения, оставаясь в своём контейнере.

```csharp
var item = 0x40001234;
if (Truth(UO.Exists(item)))
{
    UO.ClientHide(item);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-2-скрыть-найденную-стопку--функция-сценария"></a>
#### 2. Скрыть найденную стопку — функция сценария

**Параметры и ход выполнения:**

- FindType ищет graphic 0x0EED любого цвета в backpack. В ClientHide передаётся возвращённый serial; вся стопка скрывается целиком.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        UO.ClientHide(item);
        UO.Print("Amount is still: " + Convert.ToString(UO.GetQuantity(item)));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clienthide-3-использовать-именованный-объект--класс-сценария"></a>
#### 3. Использовать именованный объект — класс сценария

**Параметры и ход выполнения:**

- GetSerial разрешает ранее сохранённое имя decoration. Предмет нужно предварительно загрузить, например открыть его контейнер.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.ClientHide(item);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clienthide-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clienthide-uoclienthideobjid--uoclienthideany"></a>
#### `UO.ClientHide(objID)` — `UO.ClientHide(Any)`

**Параметры:** `objID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientHide`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgeclienthide): `bridge.ClientHide(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clienthide": bridge.ClientHide(Arg(0)); return InjectionValue.True;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uoclientmarkchar) · [Русский](RU-UO-Topic-client-ui#uoclientmarkchar) · [English](EN-UO-Topic-client-ui#uoclientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uoclientmarkchar) · [Français](FR-UO-Topic-client-ui#uoclientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uoclientmarkchar) · [Español](ES-UO-Topic-client-ui#uoclientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientmarkchar) · [日本語](JA-UO-Topic-client-ui#uoclientmarkchar) · [한국어](KO-UO-Topic-client-ui#uoclientmarkchar)

<a name="uo-clientmarkchar-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientMarkChar(object? actionIndex, object? id);
```

Обновляет клиентские метки LastTarget и/или LastAttack.

<a name="uo-clientmarkchar-параметры"></a>
### Параметры

- `actionIndex` — int: 1 — LastTarget; 2 — LastAttack; 3 — обе. Другие значения печатают ошибку.
- `id` — Serial объекта или поддерживаемое имя self/backpack/lasttarget/сохранённого объекта; числовые строки и 0x-строки разрешаются runtime.

<a name="uo-clientmarkchar-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-clientmarkchar-поведение"></a>
### Поведение

- ClientMarkChar изменяет сохранённые цели, не отправляя атаку и не отвечая на серверный target. Последующие команды могут использовать новую метку.

<a name="uo-clientmarkchar-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clientmarkchar-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientMarkChar");
UO.ClientMarkChar(1, "self");
```

<a name="uo-clientmarkchar-1-обновить-lasttarget--прямой-скрипт"></a>
#### 1. Обновить LastTarget — прямой скрипт

**Параметры и ход выполнения:**

- Сохранённой целью становится собственный персонаж.

```csharp
UO.ClientMarkChar(1,"self");
```

<a name="uo-clientmarkchar-2-обновить-обе-метки--функция-сценария"></a>
#### 2. Обновить обе метки — функция сценария

**Параметры и ход выполнения:**

- Последняя цель используется для обеих клиентских меток.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.LastTarget();
    if (Truth(UO.Exists(target)))
    {
        UO.ClientMarkChar(3, target);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientmarkchar-3-неверное-действие--класс-сценария"></a>
#### 3. Неверное действие — класс сценария

**Параметры и ход выполнения:**

- Ноль не входит в набор действий и приводит к сообщению об ошибке.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientmarkchar-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clientmarkchar-uoclientmarkcharactionindex-id--uoclientmarkcharanyany"></a>
#### `UO.ClientMarkChar(actionIndex, id)` — `UO.ClientMarkChar(Any,Any)`

**Параметры:** `actionIndex` (Any), `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ClientMarkChar`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclientmarkchar).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ClientMarkChar`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeclientmarkchar): `bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id))`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(actionIndex)`.
- [`InjectionScript.Runtime.InjectionApiUO.GetObject`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuogetobject): `GetObject(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ClientMarkChar(InjectionValue actionIndex, InjectionValue id)

            => bridge.ClientMarkChar(NumberConversions.ToInt(actionIndex), GetObject(id));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uoclientprint) · [Русский](RU-UO-Topic-client-ui#uoclientprint) · [English](EN-UO-Topic-client-ui#uoclientprint) · [Deutsch](DE-UO-Topic-client-ui#uoclientprint) · [Français](FR-UO-Topic-client-ui#uoclientprint) · [Italiano](IT-UO-Topic-client-ui#uoclientprint) · [Español](ES-UO-Topic-client-ui#uoclientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprint) · [日本語](JA-UO-Topic-client-ui#uoclientprint) · [한국어](KO-UO-Topic-client-ui#uoclientprint)

<a name="uo-clientprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrint(object? text);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-clientprint-параметры"></a>
### Параметры

<a name="uo-clientprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-clientprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Используется цвет системных сообщений данного скриптового runtime: первоначально 0x0440, изменяется UO.ConColor. Это локальная запись; имя команды не означает отправку серверу.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-clientprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clientprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ClientPrint("Hello from C#");
```

<a name="uo-clientprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ClientPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-clientprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ClientPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ClientPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clientprint-uoclientprinttext--uoclientprintany"></a>
#### `UO.ClientPrint(text)` — `UO.ClientPrint(Any)`

**Параметры:** `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-4).
- [`InjectionScript.Runtime.InjectionApiUO.SystemMessage`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuosystemmessage): `SystemMessage(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "addtojournal":

                case "addtosystemjournal":

                case "clientprint":

                    SystemMessage(Text(0)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uoclientprintex) · [Русский](RU-UO-Topic-client-ui#uoclientprintex) · [English](EN-UO-Topic-client-ui#uoclientprintex) · [Deutsch](DE-UO-Topic-client-ui#uoclientprintex) · [Français](FR-UO-Topic-client-ui#uoclientprintex) · [Italiano](IT-UO-Topic-client-ui#uoclientprintex) · [Español](ES-UO-Topic-client-ui#uoclientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclientprintex) · [日本語](JA-UO-Topic-client-ui#uoclientprintex) · [한국어](KO-UO-Topic-client-ui#uoclientprintex)

<a name="uo-clientprintex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrintEx(object? senderID, object? color, object? font, object? text);
```

Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.

<a name="uo-clientprintex-параметры"></a>
### Параметры

- `senderID` — Serial объекта, а не graphic/type или координата. UO.CharPrint в форме с тремя аргументами понимает также self, lasttarget и сохранённые имена объектов. Для SenderID в UO.ClientPrintEx используйте число, например UO.Hex2Int(UO.GetSerial("self")); строковые псевдонимы там не разрешаются как объекты.
- `color` — UO hue, а не RGB. Берутся младшие 16 бит числа; 0x0044 — пример. -1 превращается в 0xFFFF, а не означает «любой цвет». Цвет ConColor здесь не используется.
- `font` — Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.

<a name="uo-clientprintex-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-clientprintex-поведение"></a>
### Поведение

- Объект должен существовать в загруженном мире и не быть удалённым; пустой текст или отсутствующая цель не рисуются. Команда не загружает объект с сервера. Сервер и другие игроки эту надпись не получают. Без игрового окна надпись невозможно увидеть в мире; это не замена системному журналу менеджера.
- UO.CharPrint(color, msg) выбирает своего персонажа. UO.CharPrint(id, color, msg) выбирает указанный объект. Обе формы используют шрифт 3. UO.ClientPrintEx требует все четыре аргумента в порядке SenderID, Color, Font, Text.
- Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uoclientprintex) · [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uoaddtosystemjournalex)

<a name="uo-clientprintex-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-clientprintex-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ClientPrintEx");
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-1-uoclientprintex--1--прямой-скрипт"></a>
#### 1. UO.ClientPrintEx — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Первая форма CharPrint помещает Ready над своим персонажем. ClientPrintEx получает его serial через UO.Hex2Int(UO.GetSerial("self")) и явно передаёт шрифт 3. Надпись не включает никакой игровой режим.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Ready");
```

<a name="uo-clientprintex-2-uoclientprintex--2--функция-сценария"></a>
#### 2. UO.ClientPrintEx — 2 — функция сценария

**Параметры и ход выполнения:**

- target — serial последней цели. Ноль означает, что в этом примере отмечать некого. Selected target — только локальная подпись: цель не атакуется и активный серверный таргет не заполняется.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.Hex2Int(UO.GetSerial("lasttarget"));
    if (Truth(target != 0))
    {
        UO.ClientPrintEx(target, 0x0044, 3, "Selected target");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-clientprintex-3-uoclientprintex--3--класс-сценария"></a>
#### 3. UO.ClientPrintEx — 3 — класс сценария

**Параметры и ход выполнения:**

- ShowWeightWarning полностью объявлена ниже. Она сравнивает вес с положительным известным пределом и пишет над своим персонажем только при перегрузе; ничего не выбрасывает. Convert.ToString превращает вес в текст.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ShowWeightWarning(UO.Weight(), UO.MaxWeight());
        return null;
    }

    void ShowWeightWarning(dynamic weight, dynamic maximum)
    {
        if (Truth(maximum > 0) && Truth(weight >= maximum))
        {
            UO.ClientPrintEx(UO.Hex2Int(UO.GetSerial("self")), 0x0044, 3, "Too heavy: " + Convert.ToString(weight));
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-clientprintex-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-clientprintex-uoclientprintexsenderid-color-font-text--uoclientprintexanyanyanyany"></a>
#### `UO.ClientPrintEx(senderID, color, font, text)` — `UO.ClientPrintEx(Any,Any,Any,Any)`

**Параметры:** `senderID` (Any), `color` (Any), `font` (Any), `text` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CharPrintEx`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgecharprintex): `bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(3)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "clientprintex":

                    bridge.CharPrintEx(Arg(0), Arg(1), Arg(2), Text(3)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uocloseclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uocloseclientuiwindow) · [English](EN-UO-Topic-client-ui#uocloseclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uocloseclientuiwindow) · [Français](FR-UO-Topic-client-ui#uocloseclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uocloseclientuiwindow) · [Español](ES-UO-Topic-client-ui#uocloseclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocloseclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uocloseclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uocloseclientuiwindow)

<a name="uo-closeclientuiwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseClientUIWindow(object? uiWindowType, object? id);
```

Закрывает локальное окно клиента заданного вида для конкретного объекта. Например, можно убрать бумажную куклу персонажа, его статус или окно рюкзака. Команда не закрывает игровой клиент и не отвечает на кнопки серверного gump.

<a name="uo-closeclientuiwindow-параметры"></a>
### Параметры

- `uiWindowType` — Обязательный числовой код окна: 0 — paperdoll (экипировка), 1 — статус персонажа, 2 — профиль, 3 — контейнер. Это отдельный список из четырёх кодов, не graphic/type тела и не ID серверного gump. Другие числа не находят окно.
- `id` — Serial объекта, которому принадлежит окно: self/serial персонажа для типов 0..2, backpack/serial контейнера для типа 3. Принимаются число, hex-строка или разрешаемый объектный алиас. Это не номер окна в списке InfoGumps. Неизвестный объектный алиас преобразуется в 0.

<a name="uo-closeclientuiwindow-возвращает"></a>
### Возвращает

void — значения нет. Вызов пишется отдельной строкой, без var result = и без if UO.CloseClientUIWindow(...). Если подходящего открытого окна нет, ничего не происходит; команда не возвращает true/false.

<a name="uo-closeclientuiwindow-поведение"></a>
### Поведение

- Оба параметра обязательны. Сравниваются и класс окна, и LocalSerial. Вызов с (3, self) не означает рюкзак: для рюкзака нужен backpack.
- Обход затрагивает открытые, ещё не уничтоженные окна данного типа/serial; все совпавшие окна закрываются на игровом потоке. Остальные окна остаются открытыми.
- Закрывается интерфейс, предметы из контейнера не удаляются, персонаж не исчезает из мира. Повторять безопасно: если окно уже закрыто, совпадения нет.
- Для серверных диалогов изучите [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uoclosesimplegump) и [UO.NumGumpButton](RU-UO-Topic-gumps#uonumgumpbutton); коды 0..3 этой команды там не применяются.

<a name="uo-closeclientuiwindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-closeclientuiwindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseClientUIWindow");
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-1-убрать-свою-бумажную-куклу--прямой-скрипт"></a>
#### 1. Убрать свою бумажную куклу — прямой скрипт

**Параметры и ход выполнения:**

- Закрывается только окно экипировки своего персонажа; его статус, профиль и рюкзак остаются отдельными окнами.

```csharp
UO.CloseClientUIWindow(0, "self");
```

<a name="uo-closeclientuiwindow-2-закрыть-окно-рюкзака-после-работы-с-вещами--функция-сценария"></a>
#### 2. Закрыть окно рюкзака после работы с вещами — функция сценария

**Параметры и ход выполнения:**

- Если рюкзак не был открыт, действие ничего не изменит. Эта команда не перемещает предметы и не возвращает результат.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.Connected()) && Truth(UO.Exists("backpack")))
    {
        UO.CloseClientUIWindow(3, "backpack");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closeclientuiwindow-3-убрать-статус-и-профиль-выбранного-персонажа--класс-сценария"></a>
#### 3. Убрать статус и профиль выбранного персонажа — класс сценария

**Параметры и ход выполнения:**

- 1 — статус, 2 — профиль. id — serial выбранного mobile. ASC(text,0) здесь разбирает строковый serial в число с запасным 0. Пользовательская процедура ничего не обещает про наличие окна; оба вызова имеют Unit.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var selected = Asc(UO.GetSerial("lasttarget"), 0);
        CloseMobilePanels(selected);
        return null;
    }

    void CloseMobilePanels(dynamic id)
    {
        if (Truth(id == 0) || !(Truth(UO.Exists(id))))
        {
            return;
        }

        UO.CloseClientUIWindow(1, id);
        UO.CloseClientUIWindow(2, id);
    }

    int Asc(object? value, int fallback = 0)
    {
        string text = Convert.ToString(value) ?? "";
        if (text.StartsWith("0x", StringComparison.OrdinalIgnoreCase))
            return int.TryParse(text[2..], System.Globalization.NumberStyles.HexNumber, System.Globalization.CultureInfo.InvariantCulture, out int hex) ? hex : fallback;
        return int.TryParse(text, out int number) ? number : fallback;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closeclientuiwindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-closeclientuiwindow-uocloseclientuiwindowuiwindowtype-id--uocloseclientuiwindowanyany"></a>
#### `UO.CloseClientUIWindow(uiWindowType, id)` — `UO.CloseClientUIWindow(Any,Any)`

**Параметры:** `uiWindowType` (Any), `id` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseClientWindow`](RU-Runtime-Helpers-6#classicuogamemanagersclassicuoinjectionapibridgecloseclientwindow): `bridge.CloseClientWindow(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closeclientuiwindow": bridge.CloseClientWindow(Arg(0), Arg(1)); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uoclosehandle) · [Русский](RU-UO-Topic-client-ui#uoclosehandle) · [English](EN-UO-Topic-client-ui#uoclosehandle) · [Deutsch](DE-UO-Topic-client-ui#uoclosehandle) · [Français](FR-UO-Topic-client-ui#uoclosehandle) · [Italiano](IT-UO-Topic-client-ui#uoclosehandle) · [Español](ES-UO-Topic-client-ui#uoclosehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosehandle) · [日本語](JA-UO-Topic-client-ui#uoclosehandle) · [한국어](KO-UO-Topic-client-ui#uoclosehandle)

<a name="uo-closehandle-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseHandle();
```

Запрашивает выход текущего приложения клиента через Client.Game.Exit.

<a name="uo-closehandle-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-closehandle-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-closehandle-поведение"></a>
### Поведение

- CloseUO направляется в тот же bridge.CloseHandle. Exit выполняется на игровом потоке; если Client.Game отсутствует, действие отсутствует. Команда не является закрытием отдельного gump.

<a name="uo-closehandle-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-closehandle-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseHandle");
UO.CloseHandle();
```

<a name="uo-closehandle-1-завершить-клиент--прямой-скрипт"></a>
#### 1. Завершить клиент — прямой скрипт

**Параметры и ход выполнения:**

- Вызов запрашивает завершение приложения клиента.

```csharp
UO.CloseHandle();
```

<a name="uo-closehandle-2-явное-условие-завершения--функция-сценария"></a>
#### 2. Явное условие завершения — функция сценария

**Параметры и ход выполнения:**

- Пример показывает управляемое условие; значение 0 сохраняет клиент открытым.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var finishClient = 0;
    if (Truth(finishClient))
    {
        UO.CloseHandle();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closehandle-3-процедура-завершения--класс-сценария"></a>
#### 3. Процедура завершения — класс сценария

**Параметры и ход выполнения:**

- Полностью объявленный helper допускает явное включение выхода.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        FinishClient(0);
        return null;
    }

    void FinishClient(dynamic enabled)
    {
        if (Truth(enabled))
        {
            UO.CloseHandle();
        }
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closehandle-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-closehandle-uoclosehandle--uoclosehandle"></a>
#### `UO.CloseHandle()` — `UO.CloseHandle()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.CloseHandle`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuoclosehandle).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseHandle`](RU-Runtime-Helpers-E#classicuogamemanagersclassicuoinjectionapibridgeclosehandle): `bridge.CloseHandle()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void CloseHandle() => bridge.CloseHandle();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uoclosesimplegump) · [Русский](RU-UO-Topic-client-ui#uoclosesimplegump) · [English](EN-UO-Topic-client-ui#uoclosesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uoclosesimplegump) · [Français](FR-UO-Topic-client-ui#uoclosesimplegump) · [Italiano](IT-UO-Topic-client-ui#uoclosesimplegump) · [Español](ES-UO-Topic-client-ui#uoclosesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoclosesimplegump) · [日本語](JA-UO-Topic-client-ui#uoclosesimplegump) · [한국어](KO-UO-Topic-client-ui#uoclosesimplegump)

<a name="uo-closesimplegump-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseSimpleGump(object? gumpIndex);
```

Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.

<a name="uo-closesimplegump-параметры"></a>
### Параметры

- `gumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

<a name="uo-closesimplegump-возвращает"></a>
### Возвращает

void — ничего не возвращает. Нельзя интерпретировать результат как подтверждение сервера или bool.

<a name="uo-closesimplegump-поведение"></a>
### Поведение

- Работает с активными серверными гампами. Рюкзак, карта, настройки и другие локальные окна не входят в этот список. Один вызов читает данные в игровом потоке; разные вызовы могут увидеть разные состояния списка.
- Недействительный индекс и NoClose ничего не меняют. Команда не отправляет ответ кнопки серверу. Для такого ответа используйте SendGumpSelect.
- Закрытие изменяет список и индексы. Для массового закрытия обходите список от последнего индекса к первому.

<a name="uo-closesimplegump-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-closesimplegump-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.CloseSimpleGump");
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-1-закрыть-первое-окно--прямой-скрипт"></a>
#### 1. Закрыть первое окно — прямой скрипт

**Параметры и ход выполнения:**

- 0 — индекс, а не ID. Если окно запрещает закрытие, оно остаётся открытым.

```csharp
UO.CloseSimpleGump(0);
```

<a name="uo-closesimplegump-2-закрыть-все-разрешённые-окна--функция-сценария"></a>
#### 2. Закрыть все разрешённые окна — функция сценария

**Параметры и ход выполнения:**

- Обратный обход уменьшает влияние сдвига индексов после закрытия. При параллельном открытии новых окон повторно проверьте список.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var i = UO.GetGumpsCount() - 1;
    while (Truth(i >= 0))
    {
        UO.CloseSimpleGump(i);
        i = i - 1;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-closesimplegump-3-сохранить-информацию-перед-закрытием--класс-сценария"></a>
#### 3. Сохранить информацию перед закрытием — класс сценария

**Параметры и ход выполнения:**

- info[1] — сохранённый GumpID. Действие ничего не возвращает, поэтому результат не присваивается переменной.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var info = UO.GetGumpInfo(0);
        if (Truth(ArrayLength(info) == 5))
        {
            UO.CloseSimpleGump(0);
            UO.Print(Hex(info[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-closesimplegump-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-closesimplegump-uoclosesimplegumpgumpindex--uoclosesimplegumpany"></a>
#### `UO.CloseSimpleGump(gumpIndex)` — `UO.CloseSimpleGump(Any)`

**Параметры:** `gumpIndex` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-3).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.CloseSimpleGump`](RU-Runtime-Helpers-5#classicuogamemanagersclassicuoinjectionapibridgeclosesimplegump): `bridge.CloseSimpleGump(Arg(0))`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "closesimplegump":

                    if (bridge is IApiGumpAccess gumpAccess) gumpAccess.CloseGumpAtIndex(Arg(0));

                    else bridge.CloseSimpleGump(Arg(0));

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uocolorprint) · [Русский](RU-UO-Topic-client-ui#uocolorprint) · [English](EN-UO-Topic-client-ui#uocolorprint) · [Deutsch](DE-UO-Topic-client-ui#uocolorprint) · [Français](FR-UO-Topic-client-ui#uocolorprint) · [Italiano](IT-UO-Topic-client-ui#uocolorprint) · [Español](ES-UO-Topic-client-ui#uocolorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uocolorprint) · [日本語](JA-UO-Topic-client-ui#uocolorprint) · [한국어](KO-UO-Topic-client-ui#uocolorprint)

<a name="uo-colorprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ColorPrint(object? color, object? msg);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-colorprint-параметры"></a>
### Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue. Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.

<a name="uo-colorprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-colorprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-colorprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-colorprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ColorPrint(0x0044, "Hello from C#");
```

<a name="uo-colorprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ColorPrint(0x0044, "Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-colorprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ColorPrint(0x0044, "Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-colorprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ColorPrint(0x0044, "Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-colorprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-colorprint-uocolorprintcolor-msg--uocolorprintanyany"></a>
#### `UO.ColorPrint(color, msg)` — `UO.ColorPrint(Any,Any)`

**Параметры:** `color` (Any), `msg` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ColorPrint`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuocolorprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ColorPrint(InjectionValue color, InjectionValue msg) => bridge.Print(NumberConversions.ToInt(color), msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uoconcolor) · [Русский](RU-UO-Topic-client-ui#uoconcolor) · [English](EN-UO-Topic-client-ui#uoconcolor) · [Deutsch](DE-UO-Topic-client-ui#uoconcolor) · [Français](FR-UO-Topic-client-ui#uoconcolor) · [Italiano](IT-UO-Topic-client-ui#uoconcolor) · [Español](ES-UO-Topic-client-ui#uoconcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconcolor) · [日本語](JA-UO-Topic-client-ui#uoconcolor) · [한국어](KO-UO-Topic-client-ui#uoconcolor)

<a name="uo-concolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConColor(object? color);
```

Задаёт UO hue для последующих системных сообщений данного скриптового runtime.

<a name="uo-concolor-параметры"></a>
### Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue.

<a name="uo-concolor-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-concolor-поведение"></a>
### Поведение

- Влияет на последующие UO.ClientPrint, UO.AddToJournal и UO.AddToSystemJournal. Не перекрашивает прежние строки, не меняет SpeechHue профиля и не меняет цвет UO.Print без аргумента цвета. Getter прежнего цвета здесь отсутствует: храните выбранный обычный hue в своей переменной.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-concolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-concolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ConColor");
UO.ConColor(0x0044);
```

<a name="uo-concolor-1-uoconcolor--1--прямой-скрипт"></a>
#### 1. UO.ConColor — 1 — прямой скрипт

**Параметры и ход выполнения:**

- 0x0044 становится цветом следующей системной строки. Сам ConColor ничего не печатает.

```csharp
UO.ConColor(0x0044);
UO.AddToSystemJournal("Notice");
```

<a name="uo-concolor-2-uoconcolor--2--функция-сценария"></a>
#### 2. UO.ConColor — 2 — функция сценария

**Параметры и ход выполнения:**

- Обычный Print сохраняет свой цвет 0x03B2, а AddToJournal использует заданный 0x0044. Оба сообщения локальные.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.ConColor(0x0044);
    UO.Print("Normal Print color");
    UO.AddToJournal("System color");
    return null;
}
```

<a name="uo-concolor-3-uoconcolor--3--класс-сценария"></a>
#### 3. UO.ConColor — 3 — класс сценария

**Параметры и ход выполнения:**

- usualHue=0x0440 — явно выбранный обычный цвет, а не прочитанное старое значение. В try используется временный 0x0035; `finally` возвращает usualHue, затем следующая строка снова печатается обычным цветом.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var usualHue = 0x0440;
        UO.ConColor(usualHue);
        try
        {
            UO.ConColor(0x0035);
            UO.AddToSystemJournal("Temporary warning");
        }
        finally
        {
            UO.ConColor(usualHue);
        }

        UO.AddToSystemJournal("Normal messages again");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-concolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-concolor-uoconcolorcolor--uoconcolorany"></a>
#### `UO.ConColor(color)` — `UO.ConColor(Any)`

**Параметры:** `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ConColor`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoconcolor).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConColor(InjectionValue color)

        {

            systemMessageColor = NumberConversions.ToInt(color);

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uoconsoleprint) · [Русский](RU-UO-Topic-client-ui#uoconsoleprint) · [English](EN-UO-Topic-client-ui#uoconsoleprint) · [Deutsch](DE-UO-Topic-client-ui#uoconsoleprint) · [Français](FR-UO-Topic-client-ui#uoconsoleprint) · [Italiano](IT-UO-Topic-client-ui#uoconsoleprint) · [Español](ES-UO-Topic-client-ui#uoconsoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoconsoleprint) · [日本語](JA-UO-Topic-client-ui#uoconsoleprint) · [한국어](KO-UO-Topic-client-ui#uoconsoleprint)

<a name="uo-consoleprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConsolePrint(object? msg);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-consoleprint-параметры"></a>
### Параметры

<a name="uo-consoleprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-consoleprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- Несмотря на Console в имени, это тот же локальный игровой вывод, а не отдельный терминал Windows.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-consoleprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-consoleprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ConsolePrint("Hello from C#");
```

<a name="uo-consoleprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ConsolePrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-consoleprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ConsolePrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-consoleprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ConsolePrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-consoleprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-consoleprint-uoconsoleprintmsg--uoconsoleprintany"></a>
#### `UO.ConsolePrint(msg)` — `UO.ConsolePrint(Any)`

**Параметры:** `msg` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ConsolePrint`](RU-Runtime-Helpers-2#injectionscriptruntimeinjectionapiuoconsoleprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ConsolePrint(InjectionValue msg) => bridge.Print(msg.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uofillinfowindow-1) · [Русский](RU-UO-Topic-client-ui#uofillinfowindow-1) · [English](EN-UO-Topic-client-ui#uofillinfowindow-1) · [Deutsch](DE-UO-Topic-client-ui#uofillinfowindow-1) · [Français](FR-UO-Topic-client-ui#uofillinfowindow-1) · [Italiano](IT-UO-Topic-client-ui#uofillinfowindow-1) · [Español](ES-UO-Topic-client-ui#uofillinfowindow-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillinfowindow-1) · [日本語](JA-UO-Topic-client-ui#uofillinfowindow-1) · [한국어](KO-UO-Topic-client-ui#uofillinfowindow-1)

<a name="uo-fillinfowindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillInfoWindow(object? s);
```

Добавляет одну строку в текстовое окно и показывает его.

<a name="uo-fillinfowindow-параметры"></a>
### Параметры

- `s` — Текст строки; значение преобразуется в string.

<a name="uo-fillinfowindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-fillinfowindow-поведение"></a>
### Поведение

- Ранее накопленные строки сохраняются до ограничения MaxTextWindowLines.
- TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

<a name="uo-fillinfowindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-fillinfowindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FillInfoWindow");
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-1-показать-строку--прямой-скрипт"></a>
#### 1. Показать строку — прямой скрипт

**Параметры и ход выполнения:**

- Текст передаётся в клиентское текстовое окно.

```csharp
UO.FillInfoWindow("Status ready");
```

<a name="uo-fillinfowindow-2-текст-из-переменной--функция-сценария"></a>
#### 2. Текст из переменной — функция сценария

**Параметры и ход выполнения:**

- Строка формируется из локального текущего HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillInfoWindow(status);
    return null;
}
```

<a name="uo-fillinfowindow-3-две-последовательные-строки--класс-сценария"></a>
#### 3. Две последовательные строки — класс сценария

**Параметры и ход выполнения:**

- Вторая команда добавляет second после first.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillinfowindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-fillinfowindow-uofillinfowindows--uofillinfowindowany"></a>
#### `UO.FillInfoWindow(s)` — `UO.FillInfoWindow(Any)`

**Параметры:** `s` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-6).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](RU-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillinfowindow":

                    bridge.TextPrint(Text(0));

                    bridge.TextOpen();

                    return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uofillnewwindow) · [Русский](RU-UO-Topic-client-ui#uofillnewwindow) · [English](EN-UO-Topic-client-ui#uofillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uofillnewwindow) · [Français](FR-UO-Topic-client-ui#uofillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uofillnewwindow) · [Español](ES-UO-Topic-client-ui#uofillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofillnewwindow) · [日本語](JA-UO-Topic-client-ui#uofillnewwindow) · [한국어](KO-UO-Topic-client-ui#uofillnewwindow)

<a name="uo-fillnewwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillNewWindow(object? s);
```

Очищает текстовое окно, добавляет одну строку и показывает его.

<a name="uo-fillnewwindow-параметры"></a>
### Параметры

- `s` — Текст строки; значение преобразуется в string.

<a name="uo-fillnewwindow-возвращает"></a>
### Возвращает

void — возвращаемого значения нет.

<a name="uo-fillnewwindow-поведение"></a>
### Поведение

- Перед TextPrint выполняется TextClear; ранее накопленные строки удаляются.
- TextPrint добавляет строку и сам показывает YokoTextWindowGump; TextOpen закрепляет открытое состояние. При переполнении буфера удаляются старейшие строки. Это отдельное текстовое окно, не серверный gump и не UO.GetInfo.

<a name="uo-fillnewwindow-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-fillnewwindow-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FillNewWindow");
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-1-показать-строку--прямой-скрипт"></a>
#### 1. Показать строку — прямой скрипт

**Параметры и ход выполнения:**

- Текст передаётся в клиентское текстовое окно.

```csharp
UO.FillNewWindow("Status ready");
```

<a name="uo-fillnewwindow-2-текст-из-переменной--функция-сценария"></a>
#### 2. Текст из переменной — функция сценария

**Параметры и ход выполнения:**

- Строка формируется из локального текущего HP.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var status = "HP: " + Convert.ToString(UO.GetHP());
    UO.FillNewWindow(status);
    return null;
}
```

<a name="uo-fillnewwindow-3-две-последовательные-строки--класс-сценария"></a>
#### 3. Две последовательные строки — класс сценария

**Параметры и ход выполнения:**

- Вторая команда заменяет содержимое: остаётся second.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fillnewwindow-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-fillnewwindow-uofillnewwindows--uofillnewwindowany"></a>
#### `UO.FillNewWindow(s)` — `UO.FillNewWindow(Any)`

**Параметры:** `s` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(Text(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Text`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytext): `Text(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](RU-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fillnewwindow": bridge.TextClear(); bridge.TextPrint(Text(0)); bridge.TextOpen(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uofontcolor) · [Русский](RU-UO-Topic-client-ui#uofontcolor) · [English](EN-UO-Topic-client-ui#uofontcolor) · [Deutsch](DE-UO-Topic-client-ui#uofontcolor) · [Français](FR-UO-Topic-client-ui#uofontcolor) · [Italiano](IT-UO-Topic-client-ui#uofontcolor) · [Español](ES-UO-Topic-client-ui#uofontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uofontcolor) · [日本語](JA-UO-Topic-client-ui#uofontcolor) · [한국어](KO-UO-Topic-client-ui#uofontcolor)

<a name="uo-fontcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FontColor(object? color);
```

Устанавливает hue последующих локальных UO.UOAMessage данного скрипта. Не меняет цвет речи персонажа, обычного UO.Print, InfoFindList или тему IDE.

<a name="uo-fontcolor-параметры"></a>
### Параметры

- `color` — Обязательный числовой индекс hue 0..65535, например 0x0044. Это не RGB. Внутри хранится int, при выводе приводится к ushort; -1 НЕ означает сброс и превращается в 65535. Начальное значение нового runtime — 0x03B2. Формы без аргумента нет.

<a name="uo-fontcolor-возвращает"></a>
### Возвращает

void: нет результата, старого цвета или признака успеха. Чтобы позже вернуть свою настройку, храните выбранный hue в переменной скрипта.

<a name="uo-fontcolor-поведение"></a>
### Поведение

- Изменяет только state.FontColor, не печатает сообщение и не отправляет сетевой пакет.
- Действует до следующего FontColor в том же runtime. Другой самостоятельный скрипт имеет своё состояние. UO.Print(text,color) задаёт цвет непосредственно и не читает FontColor.

<a name="uo-fontcolor-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-fontcolor-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.FontColor");
UO.FontColor(0x0021);
```

<a name="uo-fontcolor-1-выделить-предупреждение-о-запасах--прямой-скрипт"></a>
#### 1. Выделить предупреждение о запасах — прямой скрипт

**Параметры и ход выполнения:**

- 0x0021 — индекс hue; итоговый оттенок зависит от файлов hues клиента. Сообщение видно локально; его не произносит персонаж.

```csharp
UO.FontColor(0x0021);
var first = UO.FindList("0x0EED", "backpack");
if (Truth(first == ""))
{
    UO.UOAMessage("No gold in the loaded backpack");
}
else
{
    UO.UOAMessage("Gold units: " + Convert.ToString(UO.FindFullQuantity()));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-fontcolor-2-общая-процедура-цветного-уведомления--функция-сценария"></a>
#### 2. Общая процедура цветного уведомления — функция сценария

**Параметры и ход выполнения:**

- Полная Notice принимает текст и hue. Последний установленный hue остаётся для следующего UOAMessage этого runtime. Встроенного FontColor() для чтения здесь нет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    Notice("Supplies checked", 0x0044);
    Notice("Restock needed", 0x0021);
    return null;
}

void Notice(dynamic text, dynamic hue)
{
    UO.FontColor(hue);
    UO.UOAMessage(text);
}
```

<a name="uo-fontcolor-3-вернуться-к-известному-базовому-цвету--класс-сценария"></a>
#### 3. Вернуться к известному базовому цвету — класс сценария

**Параметры и ход выполнения:**

- 0x03B2 — начальное значение FontColor нового runtime. Finally возвращает именно выбранную базу при обычном завершении/обрабатываемой ошибке; оно не восстанавливает неизвестное прежнее значение.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var baseHue = 0x03B2;
        try
        {
            UO.FontColor(0x0021);
            UO.UOAMessage("Check the route before moving");
        }
        finally
        {
            UO.FontColor(baseHue);
        }

        UO.UOAMessage("Ready");
        UO.Print("Regular Print keeps its own color");
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-fontcolor-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-fontcolor-uofontcolorcolor--uofontcolorany"></a>
#### `UO.FontColor(color)` — `UO.FontColor(Any)`

**Параметры:** `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-1).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias::Arg`](RU-Runtime-Helpers-F#injectionscriptruntimeinjectionapiuoexecutelegacymanualaliasarg): `Arg(0, state.FontColor)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "fontcolor": state.FontColor = Arg(0, state.FontColor); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uohelprequest) · [Русский](RU-UO-Topic-client-ui#uohelprequest) · [English](EN-UO-Topic-client-ui#uohelprequest) · [Deutsch](DE-UO-Topic-client-ui#uohelprequest) · [Français](FR-UO-Topic-client-ui#uohelprequest) · [Italiano](IT-UO-Topic-client-ui#uohelprequest) · [Español](ES-UO-Topic-client-ui#uohelprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uohelprequest) · [日本語](JA-UO-Topic-client-ui#uohelprequest) · [한국어](KO-UO-Topic-client-ui#uohelprequest)

<a name="uo-helprequest-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.HelpRequest();
```

Запрашивает серверное меню помощи.

<a name="uo-helprequest-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-helprequest-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-helprequest-поведение"></a>
### Поведение

- ExecuteClientApiCompatibility вызывает HelpRequest, который через Invoke передаёт GameActions.RequestHelp. Содержание меню определяется сервером.
- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

<a name="uo-helprequest-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-helprequest-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.HelpRequest");
UO.HelpRequest();
```

<a name="uo-helprequest-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Запрашивает серверное меню помощи.

```csharp
UO.HelpRequest();
```

<a name="uo-helprequest-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ExecuteClientApiCompatibility вызывает HelpRequest, который через Invoke передаёт GameActions.RequestHelp. Содержание меню определяется сервером.

```csharp
return  RunScenario();
 object? RunScenario()
{
    if (Truth(UO.IsOnline()))
    {
        UO.HelpRequest();
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-helprequest-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- В примерах UO.Wait задаёт только паузу скрипта; окончание паузы не доказывает выполнение запроса сервером.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.IsOnline()))
        {
            UO.HelpRequest();
            UO.Print("Help requested");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-helprequest-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-helprequest-uohelprequest--uohelprequest"></a>
#### `UO.HelpRequest()` — `UO.HelpRequest()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-8).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.HelpRequest`](RU-Runtime-Helpers-F#classicuogamemanagersclassicuoinjectionapibridgehelprequest): `bridge.HelpRequest()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "helprequest": bridge.HelpRequest(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-hide"></a>
## UO.Hide

## Сигнатуры C#

```csharp
void UO.Hide();
void UO.Hide(object? serial);
string UO.Hide(object? type, object? x, object? y);
string UO.Hide(object? type, object? x, object? y, object? z);
```

### Поведение и результат

Hide скрывает загруженный объект локально и не использует Hiding. Resend/Resync сбрасывает это скрытие и восстанавливает прежнее состояние отображения загруженных объектов, в том числе после повторного Hide. Данные объекта не удаляются; серверный Hidden не изменяется.

### Параметры

- `serial` — Серийный номер объекта или сохранённый псевдоним.
- `type` — Графический ID предмета; -1 — любой тип в указанной точке.
- `x` — Координата X мира.
- `y` — Координата Y мира.
- `z` — Высота Z; сокращённая форма использует 0.

Префикс настраивается в C# Scripts IDE. В примерах # обозначает выбранный префикс. Параметры разделяются пробелами; кавычки сохраняют текст одним параметром. id означает serial, type — graphic. xy x y [z] выбирает первый загруженный объект в точке; type без координат — первый найденный объект этого типа. У InfoTile третий аргумент формы (x,y,map) — карта, а не Z.

### Команды чата

```text
#hide
#hide id 0x40001234
#hide type 0x0EED
#hide xy 1450 1690
#hide type 0x0EED xy 1450 1690 0
```

### Самостоятельные примеры C#

Каждый блок — полный отдельный .csx. Замените демонстрационные serial, type и координаты своими. Параметры идут в порядке сигнатуры; именованные параметры C# позволяют явно указать их назначение.

### 1

```csharp
UO.Hide(0x40001234);
```

### 2

```csharp
UO.Print(UO.Hide(0x0EED, 1450, 1690, 0));
```

### 3

```csharp
foreach (int serial in new[] { 0x40001234, 0x40005678 })
    UO.Hide(serial);
```

### 4

```csharp
new CommandSample().Execute(UO);

sealed class CommandSample
{
    public void Execute(global::ClassicUO.CSharp.CSharpGameApi api)
    {
        api.Hide(0x40001234);
    }
}
```

### Внутренние вызовы

```text
CSharpGameApi.Hide
  -> CSharpScriptGlobals
  -> InjectionScript.Runtime.InjectionApiUO.Hide
```

```text
ClassicUOInjectionApiBridge -> target / serial / type-position selection
  -> local hidden-object state -> renderer visibility
```

<a name="uo-hide-c-сигнатуры"></a>
<a name="uo-hide-параметры"></a>
<a name="uo-hide-возвращает"></a>
<a name="uo-hide-поведение"></a>
<a name="uo-hide-самостоятельные-c-скрипты"></a>
<a name="uo-hide-простой-пример"></a>
<a name="uo-hide-1-скрыть-предмет-в-открытом-сундуке--прямой-скрипт"></a>
<a name="uo-hide-2-скрыть-найденную-стопку-в-рюкзаке--функция-сценария"></a>
<a name="uo-hide-3-скрыть-конкретный-предмет-из-сохранённого-объекта--класс-сценария"></a>
<a name="uo-hide-4-убрать-робу-с-изображения-оставив-её-надетой--прямой-скрипт"></a>
<a name="uo-hide-реализация-команды"></a>
<a name="uo-hide-uohide--uohide"></a>
<a name="uo-hide-uohideserial--uohideany"></a>

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uomorph) · [Русский](RU-UO-Topic-client-ui#uomorph) · [English](EN-UO-Topic-client-ui#uomorph) · [Deutsch](DE-UO-Topic-client-ui#uomorph) · [Français](FR-UO-Topic-client-ui#uomorph) · [Italiano](IT-UO-Topic-client-ui#uomorph) · [Español](ES-UO-Topic-client-ui#uomorph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uomorph) · [日本語](JA-UO-Topic-client-ui#uomorph) · [한국어](KO-UO-Topic-client-ui#uomorph)

<a name="uo-morph-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Morph(object? @type);
```

Локально меняет graphic текущего персонажа.

<a name="uo-morph-параметры"></a>
### Параметры

- `type` — int body graphic либо строка type, разрешаемая ResolveType. 0 восстанавливает graphic, сохранённый при первом Morph; ненулевое число приводится к ushort.

<a name="uo-morph-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-morph-поведение"></a>
### Поведение

- Bridge.Morph без Player ничего не меняет. При первом вызове сохраняет _originalGraphic, затем присваивает Player.Graphic. Runtime обновляет ticksAnim=Timer даже если Player отсутствует.
- Это локальный внешний вид, не серверная трансформация и не изменение расы/доступных навыков. Значения за пределами ushort не проверяются этой bridge-функцией и приводятся к 16 битам.

<a name="uo-morph-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-morph-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Morph");
UO.Morph("0x0190");
```

<a name="uo-morph-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Локально меняет graphic текущего персонажа.

```csharp
UO.Morph("0x0190");
```

<a name="uo-morph-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.Morph без Player ничего не меняет. При первом вызове сохраняет _originalGraphic, затем присваивает Player.Graphic. Runtime обновляет ticksAnim=Timer даже если Player отсутствует.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Morph(0);
    return null;
}
```

<a name="uo-morph-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это локальный внешний вид, не серверная трансформация и не изменение расы/доступных навыков. Значения за пределами ushort не проверяются этой bridge-функцией и приводятся к 16 битам.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-morph-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-morph-uomorphtype--uomorphinteger"></a>
#### `UO.Morph(type)` — `UO.Morph(Integer)`

**Параметры:** `type` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Morph`](RU-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgemorph): `bridge.Morph(type)`.
- [`InjectionScript.Runtime.InjectionApiUO.Timer`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotimer): `Timer()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Morph(int type)

        {

            bridge.Morph(type);

            ticksAnim = Timer();

        }
```

<a name="uo-morph-uomorphtype--uomorphstring"></a>
#### `UO.Morph(type)` — `UO.Morph(String)`

**Параметры:** `type` (Integer/String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuomorph).
- [`InjectionScript.Runtime.InjectionApiUO.Morph`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuomorph): `Morph(ResolveType(type))`.
- [`InjectionScript.Runtime.InjectionApiUO.ResolveType`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoresolvetype): `ResolveType(type)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Morph(string type) => Morph(ResolveType(type));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uoopenide) · [Русский](RU-UO-Topic-client-ui#uoopenide) · [English](EN-UO-Topic-client-ui#uoopenide) · [Deutsch](DE-UO-Topic-client-ui#uoopenide) · [Français](FR-UO-Topic-client-ui#uoopenide) · [Italiano](IT-UO-Topic-client-ui#uoopenide) · [Español](ES-UO-Topic-client-ui#uoopenide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoopenide) · [日本語](JA-UO-Topic-client-ui#uoopenide) · [한국어](KO-UO-Topic-client-ui#uoopenide)

<a name="uo-openide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? filePath);
```

<a name="uo-openide-параметры"></a>
### Параметры

- `filePath` — Необязательный путь. Пустой/пробельный — открыть редактор без выбора файла; относительный разрешается от _manager.AutoloadPath, абсолютный сохраняется.

<a name="uo-openide-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-openide-поведение"></a>
### Поведение

- Bridge.OpenIDE подготавливает requested path, затем Invoke вызывает YokoScriptEditorGump.Open(_world,requested). Скрипт из файла не запускается командой OpenIDE.
- Редактор — графическое окно, не внешнее приложение Launch. Чтение/показ файла зависит от существования пути и логики редактора.

<a name="uo-openide-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-openide-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.OpenIDE");
UO.OpenIDE();
```

<a name="uo-openide-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Открывает графический редактор C# IDE.

```csharp
UO.OpenIDE();
```

<a name="uo-openide-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Bridge.OpenIDE подготавливает requested path, затем Invoke вызывает YokoScriptEditorGump.Open(_world,requested). Скрипт из файла не запускается командой OpenIDE.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.OpenIDE("Example.csx");
    return null;
}
```

<a name="uo-openide-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Редактор — графическое окно, не внешнее приложение Launch. Чтение/показ файла зависит от существования пути и логики редактора.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-openide-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-openide-uoopenide--uoopenide"></a>
#### `UO.OpenIDE()` — `UO.OpenIDE()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(string.Empty)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE() => bridge.OpenIDE(string.Empty);
```

<a name="uo-openide-uoopenidefilepath--uoopenideany"></a>
#### `UO.OpenIDE(filePath)` — `UO.OpenIDE(Any)`

**Параметры:** `filePath` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.OpenIDE`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoopenide).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.OpenIDE`](RU-Runtime-Helpers-3#classicuogamemanagersclassicuoinjectionapibridgeopenide): `bridge.OpenIDE(filePath.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `filePath.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void OpenIDE(InjectionValue filePath) => bridge.OpenIDE(filePath.ToString());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uoprint-1) · [Русский](RU-UO-Topic-client-ui#uoprint-1) · [English](EN-UO-Topic-client-ui#uoprint-1) · [Deutsch](DE-UO-Topic-client-ui#uoprint-1) · [Français](FR-UO-Topic-client-ui#uoprint-1) · [Italiano](IT-UO-Topic-client-ui#uoprint-1) · [Español](ES-UO-Topic-client-ui#uoprint-1) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoprint-1) · [日本語](JA-UO-Topic-client-ui#uoprint-1) · [한국어](KO-UO-Topic-client-ui#uoprint-1)

<a name="uo-print-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Print(object? msg);
void UO.Print(object? msg, object? color);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-print-параметры"></a>
### Параметры

- `color` — UO hue, не RGB. Число или hex-строка; мост использует младшие 16 бит. Не путайте с graphic/type. 0x0044 в примере — выбранный hue. Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.

<a name="uo-print-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-print-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-print-пример-csx"></a>
### Пример .csx

```csharp
UO.Print("C# script started");
UO.Print($"Position: {UO.GetX()}, {UO.GetY()}");
```

<a name="uo-print-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-print-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.Print("Hello from C#");
```

<a name="uo-print-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

<a name="uo-print-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.Print("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum), 0x0044);
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-print-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.Print("Weight changed: " + Convert.ToString(current), 0x0044);
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-print-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-print-uoprintmsg--uoprintany"></a>
#### `UO.Print(msg)` — `UO.Print(Any)`

**Параметры:** `msg` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(msg.ToString())`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg)

        {

            bridge.Print(msg.ToString());

        }
```

<a name="uo-print-uoprintmsg-color--uoprintanyany"></a>
#### `UO.Print(msg, color)` — `UO.Print(Any,Any)`

**Параметры:** `msg` (Any), `color` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Print`](RU-Runtime-Helpers-5#injectionscriptruntimeinjectionapiuoprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Print`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgeprint): `bridge.Print(NumberConversions.ToInt(color), msg.ToString())`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(color)`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `msg.ToString()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void Print(InjectionValue msg, InjectionValue color)

        {

            bridge.Print(NumberConversions.ToInt(color), msg.ToString());

        }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uoremovefigure) · [Русский](RU-UO-Topic-client-ui#uoremovefigure) · [English](EN-UO-Topic-client-ui#uoremovefigure) · [Deutsch](DE-UO-Topic-client-ui#uoremovefigure) · [Français](FR-UO-Topic-client-ui#uoremovefigure) · [Italiano](IT-UO-Topic-client-ui#uoremovefigure) · [Español](ES-UO-Topic-client-ui#uoremovefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoremovefigure) · [日本語](JA-UO-Topic-client-ui#uoremovefigure) · [한국어](KO-UO-Topic-client-ui#uoremovefigure)

<a name="uo-removefigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.RemoveFigure(object? figureID);
```

Удаляет локальную фигуру карты по её ID.

<a name="uo-removefigure-параметры"></a>
### Параметры

- `figureID` — int ID, возвращённый AddFigure. Это не serial предмета и не ID gump.

<a name="uo-removefigure-возвращает"></a>
### Возвращает

int — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись удаляется независимо от результата bridge.

<a name="uo-removefigure-поведение"></a>
### Поведение

- Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.
- Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-removefigure-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-removefigure-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
var id = UO.AddFigure(new object?[] { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 });
UO.Print("Removed flag: " + Convert.ToString(UO.RemoveFigure(id)));
```

<a name="uo-removefigure-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Удаляет локальную фигуру карты по её ID.

```csharp
UO.Print(UO.RemoveFigure(1));
```

<a name="uo-removefigure-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.

```csharp
return  RunScenario();
 object? RunScenario()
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
        UO.Print(UO.RemoveFigure(id));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-removefigure-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-removefigure-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-removefigure-uoremovefigurefigureid--uoremovefigureany"></a>
#### `UO.RemoveFigure(figureID)` — `UO.RemoveFigure(Any)`

**Параметры:** `figureID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-19).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.RemoveMapFigure`](RU-Runtime-Helpers-9#classicuogamemanagersclassicuoinjectionapibridgeremovemapfigure): `bridge.RemoveMapFigure(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "removefigure":

                {

                    int id = Arg(0);

                    int removed = bridge.RemoveMapFigure(id);

                    state.MapFigures.Remove(id);

                    return new InjectionValue(removed);

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uoserverprint) · [Русский](RU-UO-Topic-client-ui#uoserverprint) · [English](EN-UO-Topic-client-ui#uoserverprint) · [Deutsch](DE-UO-Topic-client-ui#uoserverprint) · [Français](FR-UO-Topic-client-ui#uoserverprint) · [Italiano](IT-UO-Topic-client-ui#uoserverprint) · [Español](ES-UO-Topic-client-ui#uoserverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoserverprint) · [日本語](JA-UO-Topic-client-ui#uoserverprint) · [한국어](KO-UO-Topic-client-ui#uoserverprint)

<a name="uo-serverprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ServerPrint(object? message);
```

Показывает локальное сообщение о ходе скрипта или условии остановки. Его видите вы, а не другие игроки.

<a name="uo-serverprint-параметры"></a>
### Параметры

<a name="uo-serverprint-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-serverprint-поведение"></a>
### Поведение

- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- `UO.Print` добавляет новую запись в журнал игровых сообщений: сначала прочитайте или сохраните нужную строку/результат поиска, затем запишите диагностическое сообщение. В быстром цикле записывайте сообщения при изменениях, а не на каждой итерации.
- Без цвета используется hue 0x03B2. UO.Print(text, color) принимает текст первым; UO.ColorPrint(color, text) — цвет первым.
- Несмотря на Server в имени либо сходство с сетевым сообщением, команда только печатает локальный текст. Чтобы говорить в мир, используйте UO.Say.
- [UO.Print](RU-UO-Topic-client-ui#uoprint-1) · [UO.CharPrint](RU-UO-Topic-client-ui#uocharprint) · [UO.Say](RU-UO-Topic-speech-chat#uosay-1) · [UO.ConColor](RU-UO-Topic-client-ui#uoconcolor)

<a name="uo-serverprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-serverprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой и не возвращает значение (`void`). Текст сообщения указан прямо в вызове.

```csharp
UO.ServerPrint("Hello from C#");
```

<a name="uo-serverprint-1-краткий-отчёт--прямой-скрипт"></a>
#### 1. Краткий отчёт — прямой скрипт

**Параметры и ход выполнения:**

- processed=12 — демонстрационное число уже обработанных предметов. Convert.ToString превращает его в строку. Этот пример только сообщает число, сам предметы не переносит.

```csharp
var processed = 12;
UO.ServerPrint("Processed item entries: " + Convert.ToString(processed));
```

<a name="uo-serverprint-2-предупреждение-о-перегрузе--функция-сценария"></a>
#### 2. Предупреждение о перегрузе — функция сценария

**Параметры и ход выполнения:**

- Читаются вес и максимум персонажа. Нулевой/неизвестный максимум не считается перегрузом. При weight >= maximum печатается одна строка и Main завершается; предметы не выбрасываются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var weight = UO.Weight();
    var maximum = UO.MaxWeight();
    if (Truth(maximum > 0) && Truth(weight >= maximum))
    {
        UO.ServerPrint("Too heavy: " + Convert.ToString(weight) + "/" + Convert.ToString(maximum));
        return null;
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-serverprint-3-сообщать-только-об-изменении-веса--класс-сценария"></a>
#### 3. Сообщать только об изменении веса — класс сценария

**Параметры и ход выполнения:**

- Main запоминает вес, ждёт 1000 миллисекунд и вызывает полностью объявленный ReportWeight. Помощник печатает только если вес изменился и возвращает новый вес для следующей проверки. Сам он не создаёт бесконечный цикл.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var previous = UO.Weight();
        UO.Wait(1000);
        previous = ReportWeight(previous, UO.Weight());
        return null;
    }

    dynamic ReportWeight(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            UO.ServerPrint("Weight changed: " + Convert.ToString(current));
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-serverprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-serverprint-uoserverprintmessage--uoserverprintstring"></a>
#### `UO.ServerPrint(message)` — `UO.ServerPrint(String)`

**Параметры:** `message` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ServerPrint`](RU-Runtime-Helpers-4#injectionscriptruntimeinjectionapiuoserverprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ServerPrint`](RU-Runtime-Helpers-A#classicuogamemanagersclassicuoinjectionapibridgeserverprint): `bridge.ServerPrint(message)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void ServerPrint(string message) => bridge.ServerPrint(message);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uosetshowz) · [Русский](RU-UO-Topic-client-ui#uosetshowz) · [English](EN-UO-Topic-client-ui#uosetshowz) · [Deutsch](DE-UO-Topic-client-ui#uosetshowz) · [Français](FR-UO-Topic-client-ui#uosetshowz) · [Italiano](IT-UO-Topic-client-ui#uosetshowz) · [Español](ES-UO-Topic-client-ui#uosetshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetshowz) · [日本語](JA-UO-Topic-client-ui#uosetshowz) · [한국어](KO-UO-Topic-client-ui#uosetshowz)

<a name="uo-setshowz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetShowZ(object? stateValue);
```

Меняет локальный флаг showZ runtime.

<a name="uo-setshowz-параметры"></a>
### Параметры

- `stateValue` — 0 выключает; любое ненулевое целое включает.

<a name="uo-setshowz-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setshowz-поведение"></a>
### Поведение

- Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.
- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

<a name="uo-setshowz-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setshowz-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetShowZ");
UO.SetShowZ(1);
```

<a name="uo-setshowz-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Меняет локальный флаг showZ runtime.

```csharp
UO.SetShowZ(1);
```

<a name="uo-setshowz-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Присваивает showZ значение 0 либо 1 после NumberConversions.ToInt. Эта функция сама не изменяет координаты и не отправляет пакет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetShowZ(0);
    return null;
}
```

<a name="uo-setshowz-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Это compatibility-хранилище текущего runtime. В проекте нет потребителей private mulPath/showZ; изменение не перезагружает assets и не меняет отображение высоты.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setshowz-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setshowz-uosetshowzstatevalue--uosetshowzany"></a>
#### `UO.SetShowZ(stateValue)` — `UO.SetShowZ(Any)`

**Параметры:** `stateValue` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.SetShowZ`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuosetshowz).
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(stateValue)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void SetShowZ(InjectionValue stateValue) => showZ = NumberConversions.ToInt(stateValue) != 0 ? 1 : 0;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uosetsilentmode) · [Русский](RU-UO-Topic-client-ui#uosetsilentmode) · [English](EN-UO-Topic-client-ui#uosetsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uosetsilentmode) · [Français](FR-UO-Topic-client-ui#uosetsilentmode) · [Italiano](IT-UO-Topic-client-ui#uosetsilentmode) · [Español](ES-UO-Topic-client-ui#uosetsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosetsilentmode) · [日本語](JA-UO-Topic-client-ui#uosetsilentmode) · [한국어](KO-UO-Topic-client-ui#uosetsilentmode)

<a name="uo-setsilentmode-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetSilentMode(object? value);
```

Меняет локальный флаг SilentMode runtime.

<a name="uo-setsilentmode-параметры"></a>
### Параметры

- `value` — 0 выключает; любое ненулевое целое включает.

<a name="uo-setsilentmode-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setsilentmode-поведение"></a>
### Поведение

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-setsilentmode-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-setsilentmode-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.SetSilentMode");
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

```csharp
UO.SetSilentMode(1);
```

<a name="uo-setsilentmode-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.SetSilentMode(0);
    return null;
}
```

<a name="uo-setsilentmode-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-setsilentmode-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-setsilentmode-uosetsilentmodevalue--uosetsilentmodeany"></a>
#### `UO.SetSilentMode(value)` — `UO.SetSilentMode(Any)`

**Параметры:** `value` (Any)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-15).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "setsilentmode": state.SilentMode = Arg(0) != 0 ? 1 : 0; return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uoshowjournal) · [Русский](RU-UO-Topic-client-ui#uoshowjournal) · [English](EN-UO-Topic-client-ui#uoshowjournal) · [Deutsch](DE-UO-Topic-client-ui#uoshowjournal) · [Français](FR-UO-Topic-client-ui#uoshowjournal) · [Italiano](IT-UO-Topic-client-ui#uoshowjournal) · [Español](ES-UO-Topic-client-ui#uoshowjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoshowjournal) · [日本語](JA-UO-Topic-client-ui#uoshowjournal) · [한국어](KO-UO-Topic-client-ui#uoshowjournal)

<a name="uo-showjournal-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ShowJournal();
```

Открывает локальное окно журнала клиента.

<a name="uo-showjournal-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-showjournal-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-showjournal-поведение"></a>
### Поведение

- ShowJournal вызывает GameActions.OpenJournal(_world). Записи не очищаются и текст серверу не отправляется.
- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

<a name="uo-showjournal-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-showjournal-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.ShowJournal");
UO.ShowJournal();
```

<a name="uo-showjournal-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Открывает локальное окно журнала клиента.

```csharp
UO.ShowJournal();
```

<a name="uo-showjournal-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- ShowJournal вызывает GameActions.OpenJournal(_world). Записи не очищаются и текст серверу не отправляется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print("Journal example");
    UO.ShowJournal();
    return null;
}
```

<a name="uo-showjournal-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Изменяет или показывает только указанные локальные данные. Серверного подтверждения у этой команды нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-showjournal-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-showjournal-uoshowjournal--uoshowjournal"></a>
#### `UO.ShowJournal()` — `UO.ShowJournal()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteLegacyManualAlias`](RU-Runtime-Helpers-1#injectionscriptruntimeinjectionapiuoexecutelegacymanualalias-4).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.ShowJournal`](RU-Runtime-Helpers-B#classicuogamemanagersclassicuoinjectionapibridgeshowjournal): `bridge.ShowJournal()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "showjournal": bridge.ShowJournal(); break;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uosnap) · [Русский](RU-UO-Topic-client-ui#uosnap) · [English](EN-UO-Topic-client-ui#uosnap) · [Deutsch](DE-UO-Topic-client-ui#uosnap) · [Français](FR-UO-Topic-client-ui#uosnap) · [Italiano](IT-UO-Topic-client-ui#uosnap) · [Español](ES-UO-Topic-client-ui#uosnap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uosnap) · [日本語](JA-UO-Topic-client-ui#uosnap) · [한국어](KO-UO-Topic-client-ui#uosnap)

<a name="uo-snap-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Snap();
int UO.Snap(object? name);
int UO.Snap(object? name, object? quality);
int UO.Snap(object? file, object? quality, object? includeUI);
```

Сохраняет снимок графического окна клиента.

<a name="uo-snap-параметры"></a>
### Параметры

- `name` — Необязательное имя файла. .jpg/.jpeg выбирает JPEG, прочее/отсутствие — PNG. Каталоги из имени удаляются; используется только базовое имя.
- `file` — Необязательное имя файла. .jpg/.jpeg выбирает JPEG, прочее/отсутствие — PNG. Каталоги из имени удаляются; используется только базовое имя.
- `quality` — Необязательный int, по умолчанию 100, ограничивается 1..100. Влияет на JPEG; PNG не использует lossy quality.
- `includeUI` — Необязательный bool, по умолчанию true. false рисует мир/освещение без UI.

<a name="uo-snap-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — файл снимка сохранён, 0 — ошибка захвата/записи. Без графического окна RequireGameView бросает ошибку до TakeScreenshot.

<a name="uo-snap-поведение"></a>
### Поведение

- TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.
- С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

<a name="uo-snap-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-snap-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.Snap();
UO.Print("Snap: " + Convert.ToString(result));
```

<a name="uo-snap-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Сохраняет снимок графического окна клиента.

```csharp
UO.Print(UO.Snap());
```

<a name="uo-snap-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- TakeScreenshot пишет в ExecutablePath/Data/Client/Screenshots, очищает недопустимые символы имени, выбирает автоматически имя по дате при пустом, добавляет _2/_3 при существующем файле. Произвольный абсолютный путь не используется.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.Print(UO.Snap("manual-example.jpg", 85));
    return null;
}
```

<a name="uo-snap-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- С UI читает backbuffer; без UI создаёт RenderTarget2D и рендерит мир. JPEG временно задаёт FNA_GRAPHICS_JPEG_SAVE_QUALITY с восстановлением; PNG SaveAsPng. Ошибки внутри TakeScreenshot логируются и дают 0.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-snap-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-snap-uosnap--uosnap"></a>
#### `UO.Snap()` — `UO.Snap()`

**Параметры:** Параметров нет.

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(null, 100, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap() => bridge.Snap(null, 100, true);
```

<a name="uo-snap-uosnapname--uosnapstring"></a>
#### `UO.Snap(name)` — `UO.Snap(String)`

**Параметры:** `name` (String)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuosnap-1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, 100, true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name) => bridge.Snap(name, 100, true);
```

<a name="uo-snap-uosnapname-quality--uosnapstringinteger"></a>
#### `UO.Snap(name, quality)` — `UO.Snap(String,Integer)`

**Параметры:** `name` (String), `quality` (Integer)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.Snap`](RU-Runtime-Helpers-2#classicuogamemanagersclassicuoinjectionapibridgesnap): `bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public int Snap(string name, int quality) => bridge.Snap(name, Math.Max(1, Math.Min(100, quality)), true);
```

<a name="uo-snap-uosnapfile-quality-includeui--uosnapanyanyany"></a>
#### `UO.Snap(file, quality, includeUI)` — `UO.Snap(Any,Any,Any)`

**Параметры:** `file` (Any), `quality` (Any), `includeUI` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.Register [Snap]`](RU-Runtime-Helpers-B#injectionscriptruntimeinjectionapiuoregister-snap).
- [`InjectionScript.Runtime.InjectionApiUO.Snap`](RU-Runtime-Helpers-7#injectionscriptruntimeinjectionapiuosnap-1): `Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2]))`.
- [`InjectionScript.Runtime.InjectionValue.ToString`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionvaluetostring): `values[0].ToString()`.
- [`InjectionScript.Runtime.NumberConversions.ToInt`](RU-Runtime-Helpers-3#injectionscriptruntimenumberconversionstoint): `NumberConversions.ToInt(values[1])`.
- [`InjectionScript.Runtime.InjectionApiUO.ToBoolean`](RU-Runtime-Helpers-D#injectionscriptruntimeinjectionapiuotoboolean): `ToBoolean(values[2])`.

Вызов выполняет сохранённый delegate обработчика. Метод регистрации создаёт этот delegate при построении API.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
values => new InjectionValue(Snap(values[0].ToString(), NumberConversions.ToInt(values[1]), ToBoolean(values[2])))
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uotextclear) · [Русский](RU-UO-Topic-client-ui#uotextclear) · [English](EN-UO-Topic-client-ui#uotextclear) · [Deutsch](DE-UO-Topic-client-ui#uotextclear) · [Français](FR-UO-Topic-client-ui#uotextclear) · [Italiano](IT-UO-Topic-client-ui#uotextclear) · [Español](ES-UO-Topic-client-ui#uotextclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclear) · [日本語](JA-UO-Topic-client-ui#uotextclear) · [한국어](KO-UO-Topic-client-ui#uotextclear)

<a name="uo-textclear-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.TextClear();
```

Очищает буфер локального текстового окна.

<a name="uo-textclear-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-textclear-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-textclear-поведение"></a>
### Поведение

- Очищает _textWindow; если окно было открыто, заново показывает его с пустым списком. Закрытое окно остаётся закрытым. Журнал клиента не очищается.
- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

<a name="uo-textclear-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-textclear-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.TextClear");
UO.TextClear();
```

<a name="uo-textclear-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Очищает буфер локального текстового окна.

```csharp
UO.TextClear();
```

<a name="uo-textclear-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Очищает _textWindow; если окно было открыто, заново показывает его с пустым списком. Закрытое окно остаётся закрытым. Журнал клиента не очищается.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Old line");
    UO.TextClear();
    return null;
}
```

<a name="uo-textclear-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclear-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-textclear-uotextclear--uotextclear"></a>
#### `UO.TextClear()` — `UO.TextClear()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClear`](RU-Runtime-Helpers-0#injectionscriptruntimeinjectionapiuotextclear).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClear`](RU-Runtime-Helpers-4#classicuogamemanagersclassicuoinjectionapibridgetextclear): `bridge.TextClear()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClear() => bridge.TextClear();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uotextclose) · [Русский](RU-UO-Topic-client-ui#uotextclose) · [English](EN-UO-Topic-client-ui#uotextclose) · [Deutsch](DE-UO-Topic-client-ui#uotextclose) · [Français](FR-UO-Topic-client-ui#uotextclose) · [Italiano](IT-UO-Topic-client-ui#uotextclose) · [Español](ES-UO-Topic-client-ui#uotextclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextclose) · [日本語](JA-UO-Topic-client-ui#uotextclose) · [한국어](KO-UO-Topic-client-ui#uotextclose)

<a name="uo-textclose-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.TextClose();
```

Закрывает локальное текстовое окно, сохраняя буфер.

<a name="uo-textclose-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-textclose-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-textclose-поведение"></a>
### Поведение

- Задаёт _textWindowOpen=false и Dispose существующего YokoTextWindowGump. Список _textWindow не очищается; TextOpen снова покажет его строки.
- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

<a name="uo-textclose-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-textclose-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.TextClose");
UO.TextClose();
```

<a name="uo-textclose-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Закрывает локальное текстовое окно, сохраняя буфер.

```csharp
UO.TextClose();
```

<a name="uo-textclose-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Задаёт _textWindowOpen=false и Dispose существующего YokoTextWindowGump. Список _textWindow не очищается; TextOpen снова покажет его строки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Retained line");
    UO.TextClose();
    return null;
}
```

<a name="uo-textclose-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textclose-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-textclose-uotextclose--uotextclose"></a>
#### `UO.TextClose()` — `UO.TextClose()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.TextClose`](RU-Runtime-Helpers-9#injectionscriptruntimeinjectionapiuotextclose).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextClose`](RU-Runtime-Helpers-C#classicuogamemanagersclassicuoinjectionapibridgetextclose): `bridge.TextClose()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextClose() => bridge.TextClose();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uotextopen) · [Русский](RU-UO-Topic-client-ui#uotextopen) · [English](EN-UO-Topic-client-ui#uotextopen) · [Deutsch](DE-UO-Topic-client-ui#uotextopen) · [Français](FR-UO-Topic-client-ui#uotextopen) · [Italiano](IT-UO-Topic-client-ui#uotextopen) · [Español](ES-UO-Topic-client-ui#uotextopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextopen) · [日本語](JA-UO-Topic-client-ui#uotextopen) · [한국어](KO-UO-Topic-client-ui#uotextopen)

<a name="uo-textopen-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.TextOpen();
```

Открывает локальное текстовое окно.

<a name="uo-textopen-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-textopen-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-textopen-поведение"></a>
### Поведение

- Сохраняет _textWindowOpen=true и вызывает YokoTextWindowGump.Show с текущим _textWindow. Буфер не очищается; повторное открытие показывает накопленные строки.
- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

<a name="uo-textopen-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-textopen-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.TextOpen");
UO.TextOpen();
```

<a name="uo-textopen-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Открывает локальное текстовое окно.

```csharp
UO.TextOpen();
```

<a name="uo-textopen-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- Сохраняет _textWindowOpen=true и вызывает YokoTextWindowGump.Show с текущим _textWindow. Буфер не очищается; повторное открытие показывает накопленные строки.

```csharp
return  RunScenario();
 object? RunScenario()
{
    UO.TextPrint("Example");
    UO.TextOpen();
    return null;
}
```

<a name="uo-textopen-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textopen-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-textopen-uotextopen--uotextopen"></a>
#### `UO.TextOpen()` — `UO.TextOpen()`

**Параметры:** Параметров нет.

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.TextOpen`](RU-Runtime-Helpers-6#injectionscriptruntimeinjectionapiuotextopen).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextOpen`](RU-Runtime-Helpers-1#classicuogamemanagersclassicuoinjectionapibridgetextopen): `bridge.TextOpen()`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextOpen() => bridge.TextOpen();
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uotextprint) · [Русский](RU-UO-Topic-client-ui#uotextprint) · [English](EN-UO-Topic-client-ui#uotextprint) · [Deutsch](DE-UO-Topic-client-ui#uotextprint) · [Français](FR-UO-Topic-client-ui#uotextprint) · [Italiano](IT-UO-Topic-client-ui#uotextprint) · [Español](ES-UO-Topic-client-ui#uotextprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uotextprint) · [日本語](JA-UO-Topic-client-ui#uotextprint) · [한국어](KO-UO-Topic-client-ui#uotextprint)

<a name="uo-textprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.TextPrint(object? text);
```

Добавляет строку в локальное текстовое окно и открывает его.

<a name="uo-textprint-параметры"></a>
### Параметры

- `text` — Текст через ToString; сохраняется как передан.

<a name="uo-textprint-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-textprint-поведение"></a>
### Поведение

- При лимите MaxTextWindowLines=2000 удаляет старые строки, затем добавляет text или пустую строку, задаёт _textWindowOpen=true и показывает окно. Это не UO.Print в журнал и не речь серверу.
- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

<a name="uo-textprint-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-textprint-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.TextPrint");
UO.TextPrint("Example");
```

<a name="uo-textprint-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Добавляет строку в локальное текстовое окно и открывает его.

```csharp
UO.TextPrint("Example");
```

<a name="uo-textprint-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- При лимите MaxTextWindowLines=2000 удаляет старые строки, затем добавляет text или пустую строку, задаёт _textWindowOpen=true и показывает окно. Это не UO.Print в журнал и не речь серверу.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var message = "Line 1";
    UO.TextPrint(message);
    UO.TextPrint("Line 2");
    return null;
}
```

<a name="uo-textprint-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- Действие относится к локальному интерфейсу/буферу; сетевого сообщения и серверного подтверждения нет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-textprint-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-textprint-uotextprinttext--uotextprintstring"></a>
#### `UO.TextPrint(text)` — `UO.TextPrint(String)`

**Параметры:** `text` (String)

**Результат:** `void` / `Unit`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.TextPrint`](RU-Runtime-Helpers-C#injectionscriptruntimeinjectionapiuotextprint).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.TextPrint`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgetextprint): `bridge.TextPrint(text)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
public void TextPrint(string text) => bridge.TextPrint(text);
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uoupdatefigure) · [Русский](RU-UO-Topic-client-ui#uoupdatefigure) · [English](EN-UO-Topic-client-ui#uoupdatefigure) · [Deutsch](DE-UO-Topic-client-ui#uoupdatefigure) · [Français](FR-UO-Topic-client-ui#uoupdatefigure) · [Italiano](IT-UO-Topic-client-ui#uoupdatefigure) · [Español](ES-UO-Topic-client-ui#uoupdatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uoupdatefigure) · [日本語](JA-UO-Topic-client-ui#uoupdatefigure) · [한국어](KO-UO-Topic-client-ui#uoupdatefigure)

<a name="uo-updatefigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.UpdateFigure(object? figureID, object? figure);
```

Заменяет описание существующей локальной фигуры карты.

<a name="uo-updatefigure-параметры"></a>
### Параметры

- `figureID` — int ID в state.MapFigures, полученный AddFigure. Неизвестный ID даёт 0.
- `figure` — Array либо строка с |: [kind,coord,x1,y1,x2,y2,brushColor,brushStyle,color,worldNum,text]. Минимум первые 9 числовых полей; worldNum по умолчанию текущая карта, text по умолчанию пустой.
- `figure[0] (kind)` — kind должен быть 0..4, coord — 0..1, FigureID — положительным. WorldMapGump.SetYokoMapFigure возвращает 0 при нарушении этих границ.
- `figure[1] (coord)` — kind должен быть 0..4, coord — 0..1, FigureID — положительным. WorldMapGump.SetYokoMapFigure возвращает 0 при нарушении этих границ.

<a name="uo-updatefigure-возвращает"></a>
### Возвращает

Числовой флаг int: 1 — разбор успешен и bridge.SetMapFigure вернул ненулевой результат, после чего запись обновлена; 0 — нет ID, ошибка структуры/числового текстового поля или bridge отказал.

<a name="uo-updatefigure-поведение"></a>
### Поведение

- TryMapFigureArg принимает Array либо |string. Первые 9 полей преобразуются; числовой текст проверяется TryStr2Int. Неподдерживаемый вид/короткая запись — 0, ошибки преобразования другого вида могут прерывать скрипт.
- При отказе bridge существующая runtime-запись не заменяется. При успехе сохраняется SerializeMapFigure с 10 числовыми полями и текстом. Фигура только локальная, не серверный предмет.
- kind: 0 линия, 1 эллипс (32 отрезка контура), 2 контур прямоугольника, 3 стрелка, 4 текст. coord=0 — мировые координаты с преобразованием на карту, coord=1 — пиксели относительно области рисования карты. x1/y1 и x2/y2 — концы/границы; у мировой стрелки x2=y2=0 задаёт начало Player и цель x1/y1. color — 0x00BBGGRR (младший byte красный), цвет контура. brushColor/brushStyle сохраняются, но рендер их не читает: заливки нет. worldNum<0 показывает на любой карте, иначе только указанной. Текст рисуется у первой точки (+3 пикселя у нетекстовых фигур) шрифтом карты, не цветом контура.
- Настройка принадлежит текущему выполнению скрипта. Новый запуск один раз копирует независимые engine/chat defaults, а не графический Profile. Setter скрипта не меняет GUI или другие уже запущенные скрипты. Именованные объекты, типы, наборы экипировки, списки Ignore и globals намеренно сохраняют свою документированную общую область. Отдельная команда чата меняет постоянный контекст движка: значение читают следующие команды и копируют новые запуски. Уже работающие скрипты сохраняют свои значения. У автоматизации чата свой контроллер, продолжающий работать после возврата команды; настройки GUI-автоматизации отдельные.

<a name="uo-updatefigure-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-updatefigure-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
object?[] figure = { 0, 0, UO.X(), UO.Y(), UO.X() + 3, UO.Y(), 0, 0, 255 };
var id = UO.AddFigure(figure);
figure[8] = 65280;
UO.Print("Updated flag: " + Convert.ToString(UO.UpdateFigure(id, figure)));
```

<a name="uo-updatefigure-1-прямой-вызов--прямой-скрипт"></a>
#### 1. Прямой вызов — прямой скрипт

**Параметры и ход выполнения:**

- Заменяет описание существующей локальной фигуры карты.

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

<a name="uo-updatefigure-2-явный-вариант--функция-сценария"></a>
#### 2. Явный вариант — функция сценария

**Параметры и ход выполнения:**

- TryMapFigureArg принимает Array либо |string. Первые 9 полей преобразуются; числовой текст проверяется TryStr2Int. Неподдерживаемый вид/короткая запись — 0, ошибки преобразования другого вида могут прерывать скрипт.

```csharp
return  RunScenario();
 object? RunScenario()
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

<a name="uo-updatefigure-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- При отказе bridge существующая runtime-запись не заменяется. При успехе сохраняется SerializeMapFigure с 10 числовыми полями и текстом. Фигура только локальная, не серверный предмет.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        var figure = "0|0|100|100|101|101|0|0|0";
        UO.Print(UO.UpdateFigure(1, figure));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-updatefigure-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-updatefigure-uoupdatefigurefigureid-figure--uoupdatefigureanyany"></a>
#### `UO.UpdateFigure(figureID, figure)` — `UO.UpdateFigure(Any,Any)`

**Параметры:** `figureID` (Any), `figure` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibility-18).
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityarg): `Arg(0)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::TryMapFigureArg`](RU-Runtime-Helpers-3#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilitytrymapfigurearg): `TryMapFigureArg(1, out int[] figure, out string figureText)`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.SetMapFigure`](RU-Runtime-Helpers-7#classicuogamemanagersclassicuoinjectionapibridgesetmapfigure): `bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText)`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::SerializeMapFigure`](RU-Runtime-Helpers-8#injectionscriptruntimeinjectionapiuoexecuteclientapicompatibilityserializemapfigure): `SerializeMapFigure(figure, figureText)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "updatefigure":

                {

                    int id = Arg(0);

                    if (!state.MapFigures.ContainsKey(id) || !TryMapFigureArg(1, out int[] figure, out string figureText))

                        return InjectionValue.False;

                    if (bridge.SetMapFigure(id, figure[0], figure[1], figure[2], figure[3], figure[4], figure[5], figure[6], figure[7], figure[8], figure[9], figureText) == 0)

                        return InjectionValue.False;

                    state.MapFigures[id] = SerializeMapFigure(figure, figureText);

                    return InjectionValue.True;

                }
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
