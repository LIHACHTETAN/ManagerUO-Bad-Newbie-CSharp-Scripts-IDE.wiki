[Українська](UO-Topic-client-ui) · [Русский](RU-UO-Topic-client-ui) · [English](EN-UO-Topic-client-ui) · [Deutsch](DE-UO-Topic-client-ui) · [Français](FR-UO-Topic-client-ui) · [Italiano](IT-UO-Topic-client-ui) · [Español](ES-UO-Topic-client-ui) · [繁體中文](ZH-TW-UO-Topic-client-ui) · [日本語](JA-UO-Topic-client-ui) · [한국어](KO-UO-Topic-client-ui)

# Клиент UI

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Вывод сообщений, служебные окна, отображение объектов и открытие IDE. Эти действия не заменяют отправку речи серверу.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| Print | [UO.Print](RU-UO-Topic-client-ui#uo-print) |
| ClientPrint | [UO.ClientPrint](RU-UO-Topic-client-ui#uo-clientprint) |
| Info Window | [UO.FillInfoWindow](RU-UO-Topic-client-ui#uo-fillinfowindow) · [UO.ClearInfoWindow](RU-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillNewWindow](RU-UO-Topic-client-ui#uo-fillnewwindow) |
| Text Window | [UO.TextOpen](RU-UO-Topic-client-ui#uo-textopen) · [UO.TextPrint](RU-UO-Topic-client-ui#uo-textprint) · [UO.TextClear](RU-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](RU-UO-Topic-client-ui#uo-textclose) |
| Простые Гампы | [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uo-closesimplegump) |
| Close UI Window | [UO.CloseClientUIWindow](RU-UO-Topic-client-ui#uo-closeclientuiwindow) |
| Circle Transparency | [UO.CircleTrans](RU-UO-Topic-client-ui#uo-circletrans) |
| Show Z | [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz) |
| Open IDE | [UO.OpenIDE](RU-UO-Topic-client-ui#uo-openide) |

<a id="все-команды-темы"></a>
## Все команды темы

### Сообщения

[UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.ClientPrint](RU-UO-Topic-client-ui#uo-clientprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uo-clientprintex) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.ColorPrint](RU-UO-Topic-client-ui#uo-colorprint) · [UO.ConsolePrint](RU-UO-Topic-client-ui#uo-consoleprint) · [UO.ServerPrint](RU-UO-Topic-client-ui#uo-serverprint) · [UO.SetSilentMode](RU-UO-Topic-client-ui#uo-setsilentmode) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor) · [UO.FontColor](RU-UO-Topic-client-ui#uo-fontcolor)

### Окна

[UO.ClearInfoWindow](RU-UO-Topic-client-ui#uo-clearinfowindow) · [UO.FillInfoWindow](RU-UO-Topic-client-ui#uo-fillinfowindow) · [UO.FillNewWindow](RU-UO-Topic-client-ui#uo-fillnewwindow) · [UO.TextOpen](RU-UO-Topic-client-ui#uo-textopen) · [UO.TextClear](RU-UO-Topic-client-ui#uo-textclear) · [UO.TextClose](RU-UO-Topic-client-ui#uo-textclose) · [UO.TextPrint](RU-UO-Topic-client-ui#uo-textprint) · [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uo-closesimplegump) · [UO.CloseClientUIWindow](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [UO.ShowJournal](RU-UO-Topic-client-ui#uo-showjournal) · [UO.OpenIDE](RU-UO-Topic-client-ui#uo-openide) · [UO.HelpRequest](RU-UO-Topic-client-ui#uo-helprequest) · [UO.ActivateHandle](RU-UO-Topic-client-ui#uo-activatehandle) · [UO.CloseHandle](RU-UO-Topic-client-ui#uo-closehandle) · [UO.Snap](RU-UO-Topic-client-ui#uo-snap)

### Отображение объекта

[UO.Hide](RU-UO-Topic-client-ui#uo-hide) · [UO.ClientHide](RU-UO-Topic-client-ui#uo-clienthide) · [UO.ClientMarkChar](RU-UO-Topic-client-ui#uo-clientmarkchar) · [UO.CircleTrans](RU-UO-Topic-client-ui#uo-circletrans) · [UO.SetShowZ](RU-UO-Topic-client-ui#uo-setshowz) · [UO.Morph](RU-UO-Topic-client-ui#uo-morph)

### Цифры

[UO.AddFigure](RU-UO-Topic-client-ui#uo-addfigure) · [UO.UpdateFigure](RU-UO-Topic-client-ui#uo-updatefigure) · [UO.RemoveFigure](RU-UO-Topic-client-ui#uo-removefigure) · [UO.ClearFigures](RU-UO-Topic-client-ui#uo-clearfigures)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.Print

[Параметры, результат и все сценарии](RU-UO-Topic-client-ui#uo-print)

```csharp
var processed = 12;
UO.Print("Processed item entries: " + Convert.ToString(processed), 0x0044);
```

### UO.FillInfoWindow

[Параметры, результат и все сценарии](RU-UO-Topic-client-ui#uo-fillinfowindow)

```csharp
UO.FillInfoWindow("Status ready");
```

## Полное описание команд

---

<a name="uo-activatehandle"></a>
## UO.ActivateHandle

[Українська](UO-Topic-client-ui#uo-activatehandle) · [Русский](RU-UO-Topic-client-ui#uo-activatehandle) · [English](EN-UO-Topic-client-ui#uo-activatehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-activatehandle) · [Français](FR-UO-Topic-client-ui#uo-activatehandle) · [Italiano](IT-UO-Topic-client-ui#uo-activatehandle) · [Español](ES-UO-Topic-client-ui#uo-activatehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-activatehandle) · [日本語](JA-UO-Topic-client-ui#uo-activatehandle) · [한국어](KO-UO-Topic-client-ui#uo-activatehandle)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        RunAction();
        return null;
    }

    void RunAction()
    {
        UO.ActivateHandle();
    }
}
```

---

<a name="uo-addfigure"></a>
## UO.AddFigure

[Українська](UO-Topic-client-ui#uo-addfigure) · [Русский](RU-UO-Topic-client-ui#uo-addfigure) · [English](EN-UO-Topic-client-ui#uo-addfigure) · [Deutsch](DE-UO-Topic-client-ui#uo-addfigure) · [Français](FR-UO-Topic-client-ui#uo-addfigure) · [Italiano](IT-UO-Topic-client-ui#uo-addfigure) · [Español](ES-UO-Topic-client-ui#uo-addfigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-addfigure) · [日本語](JA-UO-Topic-client-ui#uo-addfigure) · [한국어](KO-UO-Topic-client-ui#uo-addfigure)

<a name="uo-addfigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.AddFigure(object? arg0);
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

<a name="uo-addfigure-3-создать-синюю-линию-между-двумя-точками-текущего-facet--класс-сценария"></a>
#### 3. Создать синюю линию между двумя точками текущего facet. — класс сценария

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

---

<a name="uo-charprint"></a>
## UO.CharPrint

[Українська](UO-Topic-client-ui#uo-charprint) · [Русский](RU-UO-Topic-client-ui#uo-charprint) · [English](EN-UO-Topic-client-ui#uo-charprint) · [Deutsch](DE-UO-Topic-client-ui#uo-charprint) · [Français](FR-UO-Topic-client-ui#uo-charprint) · [Italiano](IT-UO-Topic-client-ui#uo-charprint) · [Español](ES-UO-Topic-client-ui#uo-charprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-charprint) · [日本語](JA-UO-Topic-client-ui#uo-charprint) · [한국어](KO-UO-Topic-client-ui#uo-charprint)

<a name="uo-charprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CharPrint(object? arg0, object? arg1);
void UO.CharPrint(object? arg0, object? arg1, object? arg2);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uo-addtosystemjournalex)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-circletrans"></a>
## UO.CircleTrans

[Українська](UO-Topic-client-ui#uo-circletrans) · [Русский](RU-UO-Topic-client-ui#uo-circletrans) · [English](EN-UO-Topic-client-ui#uo-circletrans) · [Deutsch](DE-UO-Topic-client-ui#uo-circletrans) · [Français](FR-UO-Topic-client-ui#uo-circletrans) · [Italiano](IT-UO-Topic-client-ui#uo-circletrans) · [Español](ES-UO-Topic-client-ui#uo-circletrans) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-circletrans) · [日本語](JA-UO-Topic-client-ui#uo-circletrans) · [한국어](KO-UO-Topic-client-ui#uo-circletrans)

<a name="uo-circletrans-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.CircleTrans();
void UO.CircleTrans(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        var previous = UO.CircleTrans();
        UO.CircleTrans(0);
        UO.CircleTrans(previous);
        return null;
    }
}
```

---

<a name="uo-clearfigures"></a>
## UO.ClearFigures

[Українська](UO-Topic-client-ui#uo-clearfigures) · [Русский](RU-UO-Topic-client-ui#uo-clearfigures) · [English](EN-UO-Topic-client-ui#uo-clearfigures) · [Deutsch](DE-UO-Topic-client-ui#uo-clearfigures) · [Français](FR-UO-Topic-client-ui#uo-clearfigures) · [Italiano](IT-UO-Topic-client-ui#uo-clearfigures) · [Español](ES-UO-Topic-client-ui#uo-clearfigures) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearfigures) · [日本語](JA-UO-Topic-client-ui#uo-clearfigures) · [한국어](KO-UO-Topic-client-ui#uo-clearfigures)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.ClearFigures();
        UO.ClearFigures();
        return null;
    }
}
```

---

<a name="uo-clearinfowindow"></a>
## UO.ClearInfoWindow

[Українська](UO-Topic-client-ui#uo-clearinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-clearinfowindow) · [English](EN-UO-Topic-client-ui#uo-clearinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-clearinfowindow) · [Français](FR-UO-Topic-client-ui#uo-clearinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-clearinfowindow) · [Español](ES-UO-Topic-client-ui#uo-clearinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clearinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-clearinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-clearinfowindow)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.ClearInfoWindow();
        UO.ClearInfoWindow();
        return null;
    }
}
```

---

<a name="uo-clienthide"></a>
## UO.ClientHide

[Українська](UO-Topic-client-ui#uo-clienthide) · [Русский](RU-UO-Topic-client-ui#uo-clienthide) · [English](EN-UO-Topic-client-ui#uo-clienthide) · [Deutsch](DE-UO-Topic-client-ui#uo-clienthide) · [Français](FR-UO-Topic-client-ui#uo-clienthide) · [Italiano](IT-UO-Topic-client-ui#uo-clienthide) · [Español](ES-UO-Topic-client-ui#uo-clienthide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clienthide) · [日本語](JA-UO-Topic-client-ui#uo-clienthide) · [한국어](KO-UO-Topic-client-ui#uo-clienthide)

<a name="uo-clienthide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.ClientHide(object? arg0);
```

Скрывает по serial загруженный предмет или другого персонажа только в отображении ClassicUO, включая контейнеры, paperdoll и надетые вещи.

<a name="uo-clienthide-параметры"></a>
### Параметры

- `ObjID` — Serial конкретного загруженного объекта: int либо hex/десятичная строка. Это не graphic/type. Для сохранённого имени используйте GetSerial(name). Параметр обязателен; прицел не появляется.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-clientmarkchar"></a>
## UO.ClientMarkChar

[Українська](UO-Topic-client-ui#uo-clientmarkchar) · [Русский](RU-UO-Topic-client-ui#uo-clientmarkchar) · [English](EN-UO-Topic-client-ui#uo-clientmarkchar) · [Deutsch](DE-UO-Topic-client-ui#uo-clientmarkchar) · [Français](FR-UO-Topic-client-ui#uo-clientmarkchar) · [Italiano](IT-UO-Topic-client-ui#uo-clientmarkchar) · [Español](ES-UO-Topic-client-ui#uo-clientmarkchar) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientmarkchar) · [日本語](JA-UO-Topic-client-ui#uo-clientmarkchar) · [한국어](KO-UO-Topic-client-ui#uo-clientmarkchar)

<a name="uo-clientmarkchar-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientMarkChar(object? arg0, object? arg1);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.ClientMarkChar(0, "self");
        return null;
    }
}
```

---

<a name="uo-clientprint"></a>
## UO.ClientPrint

[Українська](UO-Topic-client-ui#uo-clientprint) · [Русский](RU-UO-Topic-client-ui#uo-clientprint) · [English](EN-UO-Topic-client-ui#uo-clientprint) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprint) · [Français](FR-UO-Topic-client-ui#uo-clientprint) · [Italiano](IT-UO-Topic-client-ui#uo-clientprint) · [Español](ES-UO-Topic-client-ui#uo-clientprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprint) · [日本語](JA-UO-Topic-client-ui#uo-clientprint) · [한국어](KO-UO-Topic-client-ui#uo-clientprint)

<a name="uo-clientprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrint(object? arg0);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-clientprintex"></a>
## UO.ClientPrintEx

[Українська](UO-Topic-client-ui#uo-clientprintex) · [Русский](RU-UO-Topic-client-ui#uo-clientprintex) · [English](EN-UO-Topic-client-ui#uo-clientprintex) · [Deutsch](DE-UO-Topic-client-ui#uo-clientprintex) · [Français](FR-UO-Topic-client-ui#uo-clientprintex) · [Italiano](IT-UO-Topic-client-ui#uo-clientprintex) · [Español](ES-UO-Topic-client-ui#uo-clientprintex) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-clientprintex) · [日本語](JA-UO-Topic-client-ui#uo-clientprintex) · [한국어](KO-UO-Topic-client-ui#uo-clientprintex)

<a name="uo-clientprintex-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ClientPrintEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Создаёт видимую только вам надпись над загруженным объектом: например, пометку выбранной цели или предупреждение над своим персонажем. Это не речь персонажа и не сообщение внизу игрового окна.

<a name="uo-clientprintex-параметры"></a>
### Параметры

- `SenderID` — Serial объекта, а не graphic/type или координата. UO.CharPrint в форме с тремя аргументами понимает также self, lasttarget и сохранённые имена объектов. Для SenderID в UO.ClientPrintEx используйте число, например UO.Hex2Int(UO.GetSerial("self")); строковые псевдонимы там не разрешаются как объекты.
- `Color` — UO hue, а не RGB. Берутся младшие 16 бит числа; 0x0044 — пример. -1 превращается в 0xFFFF, а не означает «любой цвет». Цвет ConColor здесь не используется.
- `Font` — Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.

<a name="uo-clientprintex-возвращает"></a>
### Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

<a name="uo-clientprintex-поведение"></a>
### Поведение

- Объект должен существовать в загруженном мире и не быть удалённым; пустой текст или отсутствующая цель не рисуются. Команда не загружает объект с сервера. Сервер и другие игроки эту надпись не получают. Без игрового окна надпись невозможно увидеть в мире; это не замена системному журналу менеджера.
- UO.CharPrint(color, msg) выбирает своего персонажа. UO.CharPrint(id, color, msg) выбирает указанный объект. Обе формы используют шрифт 3. UO.ClientPrintEx требует все четыре аргумента в порядке SenderID, Color, Font, Text.
- Номер шрифта UO, не размер в пунктах и не имя Windows-шрифта. Число ограничивается диапазоном 0..255; наличие конкретного шрифта зависит от файлов игры. В примере 3 — обычный номер шрифта.
- GetSerial возвращает hex-строку. Hex2Int превращает её в int перед сравнением с числом 0; строку "0x00000000" нельзя проверять как число 0.
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.ClientPrintEx](RU-UO-Topic-client-ui#uo-clientprintex) · [UO.AddToSystemJournalEx](RU-UO-Topic-journal#uo-addtosystemjournalex)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-closeclientuiwindow"></a>
## UO.CloseClientUIWindow

[Українська](UO-Topic-client-ui#uo-closeclientuiwindow) · [Русский](RU-UO-Topic-client-ui#uo-closeclientuiwindow) · [English](EN-UO-Topic-client-ui#uo-closeclientuiwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-closeclientuiwindow) · [Français](FR-UO-Topic-client-ui#uo-closeclientuiwindow) · [Italiano](IT-UO-Topic-client-ui#uo-closeclientuiwindow) · [Español](ES-UO-Topic-client-ui#uo-closeclientuiwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closeclientuiwindow) · [日本語](JA-UO-Topic-client-ui#uo-closeclientuiwindow) · [한국어](KO-UO-Topic-client-ui#uo-closeclientuiwindow)

<a name="uo-closeclientuiwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseClientUIWindow(object? arg0, object? arg1);
```

Закрывает локальное окно клиента заданного вида для конкретного объекта. Например, можно убрать бумажную куклу персонажа, его статус или окно рюкзака. Команда не закрывает игровой клиент и не отвечает на кнопки серверного gump.

<a name="uo-closeclientuiwindow-параметры"></a>
### Параметры

- `UIWindowType` — Обязательный числовой код окна: 0 — paperdoll (экипировка), 1 — статус персонажа, 2 — профиль, 3 — контейнер. Это отдельный список из четырёх кодов, не graphic/type тела и не ID серверного gump. Другие числа не находят окно.
- `ID` — Serial объекта, которому принадлежит окно: self/serial персонажа для типов 0..2, backpack/serial контейнера для типа 3. Принимаются число, hex-строка или разрешаемый объектный алиас. Это не номер окна в списке InfoGumps. Неизвестный объектный алиас преобразуется в 0.

<a name="uo-closeclientuiwindow-возвращает"></a>
### Возвращает

void — значения нет. Вызов пишется отдельной строкой, без var result = и без if UO.CloseClientUIWindow(...). Если подходящего открытого окна нет, ничего не происходит; команда не возвращает true/false.

<a name="uo-closeclientuiwindow-поведение"></a>
### Поведение

- Оба параметра обязательны. Сравниваются и класс окна, и LocalSerial. Вызов с (3, self) не означает рюкзак: для рюкзака нужен backpack.
- Обход затрагивает открытые, ещё не уничтоженные окна данного типа/serial; все совпавшие окна закрываются на игровом потоке. Остальные окна остаются открытыми.
- Закрывается интерфейс, предметы из контейнера не удаляются, персонаж не исчезает из мира. Повторять безопасно: если окно уже закрыто, совпадения нет.
- Для серверных диалогов изучите [UO.CloseSimpleGump](RU-UO-Topic-client-ui#uo-closesimplegump) и [UO.NumGumpButton](RU-UO-Topic-gumps#uo-numgumpbutton); коды 0..3 этой команды там не применяются.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-closehandle"></a>
## UO.CloseHandle

[Українська](UO-Topic-client-ui#uo-closehandle) · [Русский](RU-UO-Topic-client-ui#uo-closehandle) · [English](EN-UO-Topic-client-ui#uo-closehandle) · [Deutsch](DE-UO-Topic-client-ui#uo-closehandle) · [Français](FR-UO-Topic-client-ui#uo-closehandle) · [Italiano](IT-UO-Topic-client-ui#uo-closehandle) · [Español](ES-UO-Topic-client-ui#uo-closehandle) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closehandle) · [日本語](JA-UO-Topic-client-ui#uo-closehandle) · [한국어](KO-UO-Topic-client-ui#uo-closehandle)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-closesimplegump"></a>
## UO.CloseSimpleGump

[Українська](UO-Topic-client-ui#uo-closesimplegump) · [Русский](RU-UO-Topic-client-ui#uo-closesimplegump) · [English](EN-UO-Topic-client-ui#uo-closesimplegump) · [Deutsch](DE-UO-Topic-client-ui#uo-closesimplegump) · [Français](FR-UO-Topic-client-ui#uo-closesimplegump) · [Italiano](IT-UO-Topic-client-ui#uo-closesimplegump) · [Español](ES-UO-Topic-client-ui#uo-closesimplegump) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-closesimplegump) · [日本語](JA-UO-Topic-client-ui#uo-closesimplegump) · [한국어](KO-UO-Topic-client-ui#uo-closesimplegump)

<a name="uo-closesimplegump-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.CloseSimpleGump(object? arg0);
```

Локально закрывает разрешённый к закрытию серверный гамп по строгому индексу.

<a name="uo-closesimplegump-параметры"></a>
### Параметры

- `GumpIndex` — Обязательный int — индекс активного серверного гампа, от 0 до GetGumpsCount()-1. Это не GumpID/serial. Отрицательное число и индекс вне списка недействительны. Открытие, закрытие и изменение порядка окон могут изменить индекс; перед действием проверяйте GetGumpID/GetGumpSerial.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-colorprint"></a>
## UO.ColorPrint

[Українська](UO-Topic-client-ui#uo-colorprint) · [Русский](RU-UO-Topic-client-ui#uo-colorprint) · [English](EN-UO-Topic-client-ui#uo-colorprint) · [Deutsch](DE-UO-Topic-client-ui#uo-colorprint) · [Français](FR-UO-Topic-client-ui#uo-colorprint) · [Italiano](IT-UO-Topic-client-ui#uo-colorprint) · [Español](ES-UO-Topic-client-ui#uo-colorprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-colorprint) · [日本語](JA-UO-Topic-client-ui#uo-colorprint) · [한국어](KO-UO-Topic-client-ui#uo-colorprint)

<a name="uo-colorprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ColorPrint(object? arg0, object? arg1);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-concolor"></a>
## UO.ConColor

[Українська](UO-Topic-client-ui#uo-concolor) · [Русский](RU-UO-Topic-client-ui#uo-concolor) · [English](EN-UO-Topic-client-ui#uo-concolor) · [Deutsch](DE-UO-Topic-client-ui#uo-concolor) · [Français](FR-UO-Topic-client-ui#uo-concolor) · [Italiano](IT-UO-Topic-client-ui#uo-concolor) · [Español](ES-UO-Topic-client-ui#uo-concolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-concolor) · [日本語](JA-UO-Topic-client-ui#uo-concolor) · [한국어](KO-UO-Topic-client-ui#uo-concolor)

<a name="uo-concolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConColor(object? arg0);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-consoleprint"></a>
## UO.ConsolePrint

[Українська](UO-Topic-client-ui#uo-consoleprint) · [Русский](RU-UO-Topic-client-ui#uo-consoleprint) · [English](EN-UO-Topic-client-ui#uo-consoleprint) · [Deutsch](DE-UO-Topic-client-ui#uo-consoleprint) · [Français](FR-UO-Topic-client-ui#uo-consoleprint) · [Italiano](IT-UO-Topic-client-ui#uo-consoleprint) · [Español](ES-UO-Topic-client-ui#uo-consoleprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-consoleprint) · [日本語](JA-UO-Topic-client-ui#uo-consoleprint) · [한국어](KO-UO-Topic-client-ui#uo-consoleprint)

<a name="uo-consoleprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ConsolePrint(object? arg0);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-fillinfowindow"></a>
## UO.FillInfoWindow

[Українська](UO-Topic-client-ui#uo-fillinfowindow) · [Русский](RU-UO-Topic-client-ui#uo-fillinfowindow) · [English](EN-UO-Topic-client-ui#uo-fillinfowindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillinfowindow) · [Français](FR-UO-Topic-client-ui#uo-fillinfowindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillinfowindow) · [Español](ES-UO-Topic-client-ui#uo-fillinfowindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillinfowindow) · [日本語](JA-UO-Topic-client-ui#uo-fillinfowindow) · [한국어](KO-UO-Topic-client-ui#uo-fillinfowindow)

<a name="uo-fillinfowindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillInfoWindow(object? arg0);
```

Добавляет одну строку в текстовое окно и показывает его.

<a name="uo-fillinfowindow-параметры"></a>
### Параметры

- `S` — Текст строки; значение преобразуется в string.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.FillInfoWindow("first");
        UO.FillInfoWindow("second");
        return null;
    }
}
```

---

<a name="uo-fillnewwindow"></a>
## UO.FillNewWindow

[Українська](UO-Topic-client-ui#uo-fillnewwindow) · [Русский](RU-UO-Topic-client-ui#uo-fillnewwindow) · [English](EN-UO-Topic-client-ui#uo-fillnewwindow) · [Deutsch](DE-UO-Topic-client-ui#uo-fillnewwindow) · [Français](FR-UO-Topic-client-ui#uo-fillnewwindow) · [Italiano](IT-UO-Topic-client-ui#uo-fillnewwindow) · [Español](ES-UO-Topic-client-ui#uo-fillnewwindow) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fillnewwindow) · [日本語](JA-UO-Topic-client-ui#uo-fillnewwindow) · [한국어](KO-UO-Topic-client-ui#uo-fillnewwindow)

<a name="uo-fillnewwindow-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FillNewWindow(object? arg0);
```

Очищает текстовое окно, добавляет одну строку и показывает его.

<a name="uo-fillnewwindow-параметры"></a>
### Параметры

- `S` — Текст строки; значение преобразуется в string.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.FillNewWindow("first");
        UO.FillNewWindow("second");
        return null;
    }
}
```

---

<a name="uo-fontcolor"></a>
## UO.FontColor

[Українська](UO-Topic-client-ui#uo-fontcolor) · [Русский](RU-UO-Topic-client-ui#uo-fontcolor) · [English](EN-UO-Topic-client-ui#uo-fontcolor) · [Deutsch](DE-UO-Topic-client-ui#uo-fontcolor) · [Français](FR-UO-Topic-client-ui#uo-fontcolor) · [Italiano](IT-UO-Topic-client-ui#uo-fontcolor) · [Español](ES-UO-Topic-client-ui#uo-fontcolor) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-fontcolor) · [日本語](JA-UO-Topic-client-ui#uo-fontcolor) · [한국어](KO-UO-Topic-client-ui#uo-fontcolor)

<a name="uo-fontcolor-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.FontColor(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-helprequest"></a>
## UO.HelpRequest

[Українська](UO-Topic-client-ui#uo-helprequest) · [Русский](RU-UO-Topic-client-ui#uo-helprequest) · [English](EN-UO-Topic-client-ui#uo-helprequest) · [Deutsch](DE-UO-Topic-client-ui#uo-helprequest) · [Français](FR-UO-Topic-client-ui#uo-helprequest) · [Italiano](IT-UO-Topic-client-ui#uo-helprequest) · [Español](ES-UO-Topic-client-ui#uo-helprequest) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-helprequest) · [日本語](JA-UO-Topic-client-ui#uo-helprequest) · [한국어](KO-UO-Topic-client-ui#uo-helprequest)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-hide"></a>
## UO.Hide

[Українська](UO-Topic-client-ui#uo-hide) · [Русский](RU-UO-Topic-client-ui#uo-hide) · [English](EN-UO-Topic-client-ui#uo-hide) · [Deutsch](DE-UO-Topic-client-ui#uo-hide) · [Français](FR-UO-Topic-client-ui#uo-hide) · [Italiano](IT-UO-Topic-client-ui#uo-hide) · [Español](ES-UO-Topic-client-ui#uo-hide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-hide) · [日本語](JA-UO-Topic-client-ui#uo-hide) · [한국어](KO-UO-Topic-client-ui#uo-hide)

<a name="uo-hide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Hide();
void UO.Hide(object? arg0);
```

Убирает загруженный предмет или другого персонажа с экрана ClassicUO. Помогает убрать мешающий объект; работает с предметами внутри контейнеров и торговли, надетыми вещами на paperdoll и в его маленьких слотах экипировки.

<a name="uo-hide-параметры"></a>
### Параметры

- `serial` — Числовой serial или его hex/десятичная строка. Это не type. Для именованного объекта сначала получите числовую строку через GetSerial(name). Без аргумента появляется локальный прицел.

<a name="uo-hide-возвращает"></a>
### Возвращает

void — возвращаемого значения нет. Результат нельзя присвоить как serial, graphic/type, количество или true/false. Информация выводится в интерфейс/журнал, а не возвращается скрипту.

<a name="uo-hide-поведение"></a>
### Поведение

- Hide() открывает локальный прицел и сразу возвращает управление скрипту. Щёлкните по вещи на paperdoll, предмету в открытом контейнере или объекту в мире. Escape отменяет выбор.
- Hide(serial) действует сразу на известный загруженный объект. Передавайте serial конкретной стопки/предмета, а не graphic/type. Выбранная стопка скрывается целиком независимо от Amount.
- Предмет остаётся в контейнере: количество, владелец, содержимое и серверное состояние не меняются. FindType/GetContent по-прежнему могут его найти. Скрытие не является фильтром поиска, переносом, удалением, навыком Hiding или серверной невидимостью.
- Обычный контейнер, торговое окно и сетка добычи не рисуют скрытый предмет и не принимают по нему клики/перетаскивание. Флаг сохраняется при перестройке и повторном открытии окна, пока используется тот же загруженный объект.
- Надетая вещь исчезает с paperdoll, из маленького слота и с изображения персонажа. Она остаётся надетой: слой, броня и состояние на сервере не меняются. Скрытая роба больше не перекрывает нижнюю одежду. Изображение персонажа в менеджере обновляется по тому же флагу; список настоящей экипировки остаётся доступным.
- Собственного персонажа, землю и статику Hide не скрывает. Несуществующий serial даёт сообщение. Если скрыть саму сумку, это не закрывает уже открытое окно её содержимого и не скрывает каждый вложенный предмет автоматически.
- Отдельной команды Unhide в текущем API нет. Скрытие принадлежит загруженному экземпляру объекта: его удаление из мира клиента и новая загрузка (например, при переподключении) сбрасывают флаг. Простое закрытие/открытие сундука не является гарантированным способом вернуть предмет.

<a name="uo-hide-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-hide-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Команда вызывается отдельной строкой. Сообщение перед ней показывает начало вызова, а не подтверждение действия сервера.

```csharp
UO.Print("Calling UO.Hide");
UO.Hide();
```

<a name="uo-hide-1-скрыть-предмет-в-открытом-сундуке--прямой-скрипт"></a>
#### 1. Скрыть предмет в открытом сундуке — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет. После щелчка исчезает только выбранный предмет; содержимое сундука на сервере не меняется.

```csharp
UO.Hide();
UO.Print("Select an item to hide locally");
```

<a name="uo-hide-2-скрыть-найденную-стопку-в-рюкзаке--функция-сценария"></a>
#### 2. Скрыть найденную стопку в рюкзаке — функция сценария

**Параметры и ход выполнения:**

- Hide получает ID результата поиска, не 0x0EED. При отсутствии результата вызов не выполняется. Unit от Hide нельзя сравнивать с true/false.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item == ""))
    {
        UO.Print("No loaded matching item");
        return null;
    }

    UO.Hide(item);
    UO.Print("Stack amount: " + Convert.ToString(UO.GetQuantity(item)));
    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-hide-3-скрыть-конкретный-предмет-из-сохранённого-объекта--класс-сценария"></a>
#### 3. Скрыть конкретный предмет из сохранённого объекта — класс сценария

**Параметры и ход выполнения:**

- Именованный объект сначала разрешается через GetSerial. Проверка Exists означает наличие в памяти, а не успешное скрытие или доступность для переноса.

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
        var item = UO.GetSerial("decoration");
        if (Truth(UO.Exists(item)) && Truth(item != UO.GetSerial("self")))
        {
            UO.Hide(item);
        }
        else
        {
            UO.Print("Select a loaded object other than self");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<a name="uo-hide-4-убрать-робу-с-изображения-оставив-её-надетой--прямой-скрипт"></a>
#### 4. Убрать робу с изображения, оставив её надетой — прямой скрипт

**Параметры и ход выполнения:**

- 22 — номер слоя, а не serial или type. Сначала ObjAtLayer получает serial, затем Hide скрывает изображение именно этой вещи. Снятие и передача предмета не выполняются; повторное открытие paperdoll не отменяет скрытие.

```csharp
var robe = UO.ObjAtLayer(22);
if (Truth(robe == 0))
{
    UO.Print("No robe equipped");
    return null;
}
UO.Hide(robe);

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

---

<a name="uo-morph"></a>
## UO.Morph

[Українська](UO-Topic-client-ui#uo-morph) · [Русский](RU-UO-Topic-client-ui#uo-morph) · [English](EN-UO-Topic-client-ui#uo-morph) · [Deutsch](DE-UO-Topic-client-ui#uo-morph) · [Français](FR-UO-Topic-client-ui#uo-morph) · [Italiano](IT-UO-Topic-client-ui#uo-morph) · [Español](ES-UO-Topic-client-ui#uo-morph) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-morph) · [日本語](JA-UO-Topic-client-ui#uo-morph) · [한국어](KO-UO-Topic-client-ui#uo-morph)

<a name="uo-morph-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Morph(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.Morph("0x0190");
        UO.Wait(500);
        UO.Morph(0);
        return null;
    }
}
```

---

<a name="uo-openide"></a>
## UO.OpenIDE

[Українська](UO-Topic-client-ui#uo-openide) · [Русский](RU-UO-Topic-client-ui#uo-openide) · [English](EN-UO-Topic-client-ui#uo-openide) · [Deutsch](DE-UO-Topic-client-ui#uo-openide) · [Français](FR-UO-Topic-client-ui#uo-openide) · [Italiano](IT-UO-Topic-client-ui#uo-openide) · [Español](ES-UO-Topic-client-ui#uo-openide) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-openide) · [日本語](JA-UO-Topic-client-ui#uo-openide) · [한국어](KO-UO-Topic-client-ui#uo-openide)

<a name="uo-openide-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.OpenIDE();
void UO.OpenIDE(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        var path = "C:\\UO Scripts\\Example.csx";
        UO.OpenIDE(path);
        return null;
    }
}
```

---

<a name="uo-print"></a>
## UO.Print

[Українська](UO-Topic-client-ui#uo-print) · [Русский](RU-UO-Topic-client-ui#uo-print) · [English](EN-UO-Topic-client-ui#uo-print) · [Deutsch](DE-UO-Topic-client-ui#uo-print) · [Français](FR-UO-Topic-client-ui#uo-print) · [Italiano](IT-UO-Topic-client-ui#uo-print) · [Español](ES-UO-Topic-client-ui#uo-print) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-print) · [日本語](JA-UO-Topic-client-ui#uo-print) · [한국어](KO-UO-Topic-client-ui#uo-print)

<a name="uo-print-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.Print(object? arg0);
void UO.Print(object? arg0, object? arg1);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-removefigure"></a>
## UO.RemoveFigure

[Українська](UO-Topic-client-ui#uo-removefigure) · [Русский](RU-UO-Topic-client-ui#uo-removefigure) · [English](EN-UO-Topic-client-ui#uo-removefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-removefigure) · [Français](FR-UO-Topic-client-ui#uo-removefigure) · [Italiano](IT-UO-Topic-client-ui#uo-removefigure) · [Español](ES-UO-Topic-client-ui#uo-removefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-removefigure) · [日本語](JA-UO-Topic-client-ui#uo-removefigure) · [한국어](KO-UO-Topic-client-ui#uo-removefigure)

<a name="uo-removefigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.RemoveFigure(object? arg0);
```

Удаляет локальную фигуру карты по её ID.

<a name="uo-removefigure-параметры"></a>
### Параметры

- `FigureID` — int ID, возвращённый AddFigure. Это не serial предмета и не ID gump.

<a name="uo-removefigure-возвращает"></a>
### Возвращает

int — результат bridge.RemoveMapFigure: 1/0 по наличию удалённой фигуры. Runtime-запись удаляется независимо от результата bridge.

<a name="uo-removefigure-поведение"></a>
### Поведение

- Сначала вызывает bridge.RemoveMapFigure, затем state.MapFigures.Remove(id), затем возвращает bridge-результат. Неизвестный ID не создаёт фигуру и не вызывает серверного действия.
- Локальная фигура карты не является предметом мира. Другие фигуры и серверная геометрия не меняются.
- WorldMapGump хранит рисунки в статическом словаре процесса. Обычные скрипты/чат/макросы одного мира/профиля используют общий GetPersistentState и счётчик ID; отдельные процессы Manager не делят рисунки. World.Clear/YokoScripts.Clear и загрузка состояния профиля не очищают и не восстанавливают этот словарь (loader восстанавливает только UserStatics). Поэтому рисунки могут пережить смену мира/профиля в том же процессе с учётом worldNum; новое состояние может повторно выделить уже существующий ID рисунка. ClearFigures явно очищает рисунки и записи текущего состояния. Успех — запись/удаление данных, не доказательство показа.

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
        var id = 1;
        var first = UO.RemoveFigure(id);
        var second = UO.RemoveFigure(id);
        UO.Print(Convert.ToString(first) + " " + Convert.ToString(second));
        return null;
    }
}
```

---

<a name="uo-serverprint"></a>
## UO.ServerPrint

[Українська](UO-Topic-client-ui#uo-serverprint) · [Русский](RU-UO-Topic-client-ui#uo-serverprint) · [English](EN-UO-Topic-client-ui#uo-serverprint) · [Deutsch](DE-UO-Topic-client-ui#uo-serverprint) · [Français](FR-UO-Topic-client-ui#uo-serverprint) · [Italiano](IT-UO-Topic-client-ui#uo-serverprint) · [Español](ES-UO-Topic-client-ui#uo-serverprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-serverprint) · [日本語](JA-UO-Topic-client-ui#uo-serverprint) · [한국어](KO-UO-Topic-client-ui#uo-serverprint)

<a name="uo-serverprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.ServerPrint(object? arg0);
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
- [UO.Print](RU-UO-Topic-client-ui#uo-print) · [UO.CharPrint](RU-UO-Topic-client-ui#uo-charprint) · [UO.Say](RU-UO-Topic-speech-chat#uo-say) · [UO.ConColor](RU-UO-Topic-client-ui#uo-concolor)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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

---

<a name="uo-setshowz"></a>
## UO.SetShowZ

[Українська](UO-Topic-client-ui#uo-setshowz) · [Русский](RU-UO-Topic-client-ui#uo-setshowz) · [English](EN-UO-Topic-client-ui#uo-setshowz) · [Deutsch](DE-UO-Topic-client-ui#uo-setshowz) · [Français](FR-UO-Topic-client-ui#uo-setshowz) · [Italiano](IT-UO-Topic-client-ui#uo-setshowz) · [Español](ES-UO-Topic-client-ui#uo-setshowz) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setshowz) · [日本語](JA-UO-Topic-client-ui#uo-setshowz) · [한국어](KO-UO-Topic-client-ui#uo-setshowz)

<a name="uo-setshowz-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetShowZ(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```

---

<a name="uo-setsilentmode"></a>
## UO.SetSilentMode

[Українська](UO-Topic-client-ui#uo-setsilentmode) · [Русский](RU-UO-Topic-client-ui#uo-setsilentmode) · [English](EN-UO-Topic-client-ui#uo-setsilentmode) · [Deutsch](DE-UO-Topic-client-ui#uo-setsilentmode) · [Français](FR-UO-Topic-client-ui#uo-setsilentmode) · [Italiano](IT-UO-Topic-client-ui#uo-setsilentmode) · [Español](ES-UO-Topic-client-ui#uo-setsilentmode) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-setsilentmode) · [日本語](JA-UO-Topic-client-ui#uo-setsilentmode) · [한국어](KO-UO-Topic-client-ui#uo-setsilentmode)

<a name="uo-setsilentmode-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.SetSilentMode(object? arg0);
```

Меняет локальный флаг SilentMode runtime.

<a name="uo-setsilentmode-параметры"></a>
### Параметры

- `Value` — 0 выключает; любое ненулевое целое включает.

<a name="uo-setsilentmode-возвращает"></a>
### Возвращает

void — значения нет. Вызывайте отдельной строкой; завершение не подтверждает действие сервера.

<a name="uo-setsilentmode-поведение"></a>
### Поведение

- Сохраняет SilentMode как 0/1. GumpLinesResult читает флаг: при 0 непустые результаты GetGumpShortLines/GetGumpFullLines/GetGumpButtonsDescription дополнительно печатаются в текстовое окно и открывают его; при 1 этот дополнительный показ подавляется. Возвращаемый массив не меняется. Другие Print, звуки и сообщения сервера не подавляются.
- В обычном клиентском host эти данные состояния берутся из GetPersistentState менеджера и общие для скриптов/чата/макросов одного мира/профиля, а не принадлежат одному скрипту. Другой процесс или явно отдельный InjectionRuntimeState имеет другое состояние. Загрузка/очистка профиля может его заменить; сохранённые serial всё равно проверяются по загруженному миру.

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetSilentMode(value);
    }
}
```

---

<a name="uo-showjournal"></a>
## UO.ShowJournal

[Українська](UO-Topic-client-ui#uo-showjournal) · [Русский](RU-UO-Topic-client-ui#uo-showjournal) · [English](EN-UO-Topic-client-ui#uo-showjournal) · [Deutsch](DE-UO-Topic-client-ui#uo-showjournal) · [Français](FR-UO-Topic-client-ui#uo-showjournal) · [Italiano](IT-UO-Topic-client-ui#uo-showjournal) · [Español](ES-UO-Topic-client-ui#uo-showjournal) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-showjournal) · [日本語](JA-UO-Topic-client-ui#uo-showjournal) · [한국어](KO-UO-Topic-client-ui#uo-showjournal)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.ShowJournal();
        UO.Print(UO.LineCount());
        return null;
    }
}
```

---

<a name="uo-snap"></a>
## UO.Snap

[Українська](UO-Topic-client-ui#uo-snap) · [Русский](RU-UO-Topic-client-ui#uo-snap) · [English](EN-UO-Topic-client-ui#uo-snap) · [Deutsch](DE-UO-Topic-client-ui#uo-snap) · [Français](FR-UO-Topic-client-ui#uo-snap) · [Italiano](IT-UO-Topic-client-ui#uo-snap) · [Español](ES-UO-Topic-client-ui#uo-snap) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-snap) · [日本語](JA-UO-Topic-client-ui#uo-snap) · [한국어](KO-UO-Topic-client-ui#uo-snap)

<a name="uo-snap-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.Snap();
int UO.Snap(object? arg0);
int UO.Snap(object? arg0, object? arg1);
int UO.Snap(object? arg0, object? arg1, object? arg2);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.Print(UO.Snap("manual-world.png", 100, false));
        return null;
    }
}
```

---

<a name="uo-textclear"></a>
## UO.TextClear

[Українська](UO-Topic-client-ui#uo-textclear) · [Русский](RU-UO-Topic-client-ui#uo-textclear) · [English](EN-UO-Topic-client-ui#uo-textclear) · [Deutsch](DE-UO-Topic-client-ui#uo-textclear) · [Français](FR-UO-Topic-client-ui#uo-textclear) · [Italiano](IT-UO-Topic-client-ui#uo-textclear) · [Español](ES-UO-Topic-client-ui#uo-textclear) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclear) · [日本語](JA-UO-Topic-client-ui#uo-textclear) · [한국어](KO-UO-Topic-client-ui#uo-textclear)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.TextClose();
        UO.TextClear();
        UO.TextOpen();
        return null;
    }
}
```

---

<a name="uo-textclose"></a>
## UO.TextClose

[Українська](UO-Topic-client-ui#uo-textclose) · [Русский](RU-UO-Topic-client-ui#uo-textclose) · [English](EN-UO-Topic-client-ui#uo-textclose) · [Deutsch](DE-UO-Topic-client-ui#uo-textclose) · [Français](FR-UO-Topic-client-ui#uo-textclose) · [Italiano](IT-UO-Topic-client-ui#uo-textclose) · [Español](ES-UO-Topic-client-ui#uo-textclose) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textclose) · [日本語](JA-UO-Topic-client-ui#uo-textclose) · [한국어](KO-UO-Topic-client-ui#uo-textclose)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.TextPrint("Retained line");
        UO.TextClose();
        UO.Wait(250);
        UO.TextOpen();
        return null;
    }
}
```

---

<a name="uo-textopen"></a>
## UO.TextOpen

[Українська](UO-Topic-client-ui#uo-textopen) · [Русский](RU-UO-Topic-client-ui#uo-textopen) · [English](EN-UO-Topic-client-ui#uo-textopen) · [Deutsch](DE-UO-Topic-client-ui#uo-textopen) · [Français](FR-UO-Topic-client-ui#uo-textopen) · [Italiano](IT-UO-Topic-client-ui#uo-textopen) · [Español](ES-UO-Topic-client-ui#uo-textopen) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textopen) · [日本語](JA-UO-Topic-client-ui#uo-textopen) · [한국어](KO-UO-Topic-client-ui#uo-textopen)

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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.TextOpen();
        UO.Wait(500);
        UO.TextClose();
        return null;
    }
}
```

---

<a name="uo-textprint"></a>
## UO.TextPrint

[Українська](UO-Topic-client-ui#uo-textprint) · [Русский](RU-UO-Topic-client-ui#uo-textprint) · [English](EN-UO-Topic-client-ui#uo-textprint) · [Deutsch](DE-UO-Topic-client-ui#uo-textprint) · [Français](FR-UO-Topic-client-ui#uo-textprint) · [Italiano](IT-UO-Topic-client-ui#uo-textprint) · [Español](ES-UO-Topic-client-ui#uo-textprint) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-textprint) · [日本語](JA-UO-Topic-client-ui#uo-textprint) · [한국어](KO-UO-Topic-client-ui#uo-textprint)

<a name="uo-textprint-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
void UO.TextPrint(object? arg0);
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
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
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
        UO.TextClear();
        UO.TextPrint("Fresh report");
        UO.TextClose();
        return null;
    }
}
```

---

<a name="uo-updatefigure"></a>
## UO.UpdateFigure

[Українська](UO-Topic-client-ui#uo-updatefigure) · [Русский](RU-UO-Topic-client-ui#uo-updatefigure) · [English](EN-UO-Topic-client-ui#uo-updatefigure) · [Deutsch](DE-UO-Topic-client-ui#uo-updatefigure) · [Français](FR-UO-Topic-client-ui#uo-updatefigure) · [Italiano](IT-UO-Topic-client-ui#uo-updatefigure) · [Español](ES-UO-Topic-client-ui#uo-updatefigure) · [繁體中文](ZH-TW-UO-Topic-client-ui#uo-updatefigure) · [日本語](JA-UO-Topic-client-ui#uo-updatefigure) · [한국어](KO-UO-Topic-client-ui#uo-updatefigure)

<a name="uo-updatefigure-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.UpdateFigure(object? arg0, object? arg1);
```

Заменяет описание существующей локальной фигуры карты.

<a name="uo-updatefigure-параметры"></a>
### Параметры

- `FigureID` — int ID в state.MapFigures, полученный AddFigure. Неизвестный ID даёт 0.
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
- WorldMapGump хранит рисунки в статическом словаре процесса. Обычные скрипты/чат/макросы одного мира/профиля используют общий GetPersistentState и счётчик ID; отдельные процессы Manager не делят рисунки. World.Clear/YokoScripts.Clear и загрузка состояния профиля не очищают и не восстанавливают этот словарь (loader восстанавливает только UserStatics). Поэтому рисунки могут пережить смену мира/профиля в том же процессе с учётом worldNum; новое состояние может повторно выделить уже существующий ID рисунка. ClearFigures явно очищает рисунки и записи текущего состояния. Успех — запись/удаление данных, не доказательство показа.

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

<a name="uo-updatefigure-3-полная-вспомогательная-функция--класс-сценария"></a>
#### 3. Полная вспомогательная функция — класс сценария

**Параметры и ход выполнения:**

- При отказе bridge существующая runtime-запись не заменяется. При успехе сохраняется SerializeMapFigure с 10 числовыми полями и текстом. Фигура только локальная, не серверный предмет.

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
