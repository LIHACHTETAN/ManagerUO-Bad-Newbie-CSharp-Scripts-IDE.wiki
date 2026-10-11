[Українська](API-UO-AddToSystemJournalEx) · [Русский](RU-API-UO-AddToSystemJournalEx) · [English](EN-API-UO-AddToSystemJournalEx) · [Deutsch](DE-API-UO-AddToSystemJournalEx) · [Français](FR-API-UO-AddToSystemJournalEx) · [Italiano](IT-API-UO-AddToSystemJournalEx) · [Español](ES-API-UO-AddToSystemJournalEx) · [繁體中文](ZH-TW-API-UO-AddToSystemJournalEx) · [日本語](JA-API-UO-AddToSystemJournalEx) · [한국어](KO-API-UO-AddToSystemJournalEx)

# UO.AddToSystemJournalEx

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
void UO.AddToSystemJournalEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Выводит локальную строку в игровое окно и журнал с приближённым отображением заданного оформления. Полезно для различимых диагностических сообщений скрипта.

## Параметры

- `TextColor` — Цвет текста в формате 0xRRGGBB, не UO hue. Альфа-канал не используется. Пример 0xFF8800 — оранжевый; движок выбирает ближайший цвет из палитры UO.
- `BGColor` — Отрицательное число — фон по умолчанию; неотрицательное — RGB 0xRRGGBB. Запрошенный фон записывается в вывод IDE, но отдельный цветной прямоугольник за строкой в игровом окне не рисуется.
- `FontSize` — Запрошенный размер в пунктах: значение <= 0 заменяется на 10, затем применяется диапазон 4..72. Игровой номер шрифта вычисляется целочисленно как (размер + 1) / 3; точного настольного размера в окне игры нет.
- `FontName` — Название шрифта для записи сведений об оформлении в вывод IDE. Пробелы по краям удаляются; пустое значение означает Consolas. Произвольный Windows-шрифт в игровое окно эта команда не загружает.

## Возвращает

Вызов метода с возвращаемым типом `void` пишется как самостоятельный оператор C#; присваивать или проверять результат нельзя. Завершение оператора не является подтверждением игрового сервера.

## Поведение

- Все пять аргументов обязательны: Text, TextColor, BGColor, FontSize, FontName. Текст виден локально, в IDE дополнительно сохраняется запрошенное оформление. Цвет фона и имя шрифта являются сведениями об оформлении, а не гарантией их точного воспроизведения. ConColor не меняет явно переданный RGB.
- Сообщение идёт в нижнюю левую область игрового окна и локальный журнал. Копия доступна в выводе IDE. В общем журнале менеджера включите фильтр сообщений скриптов (script): запись доступна и без игрового окна. Фильтр серверных системных сообщений (system) такие записи не выбирает. Сетевой пакет речи не отправляется. Для надписи над головой есть UO.CharPrint.
- [UO.Print](RU-API-UO-Print) · [UO.CharPrint](RU-API-UO-CharPrint) · [UO.ClientPrintEx](RU-API-UO-ClientPrintEx) · [UO.AddToSystemJournalEx](RU-API-UO-AddToSystemJournalEx)

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. UO.AddToSystemJournalEx — 1 — прямой скрипт

**Параметры и ход выполнения:**

- Оранжевое сообщение, фон -1 по умолчанию, размер 12: получается игровой шрифт 4. Consolas сохраняется в сведениях IDE. Цвет может отличаться от точного RGB из-за палитры игры.

```csharp
UO.AddToSystemJournalEx("Route started", 0xFF8800, -1, 12, "Consolas");
```

### 2. UO.AddToSystemJournalEx — 2 — функция сценария

**Параметры и ход выполнения:**

- Положительное значение BGColor 0x112233 сохраняет запрос фона в IDE. Для FontSize=0 используется 10, пустой FontName становится Consolas. В игровом окне фон по этому параметру не закрашивается.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddToSystemJournalEx("Formatting details", 0x33AAFF, 0x112233, 0, "");
    return null;
}
```

### 3. UO.AddToSystemJournalEx — 3 — класс сценария

**Параметры и ход выполнения:**

- ReportCount — полностью объявленная процедура. Она сообщает только об изменении количества, выбирая зелёный RGB при росте и красный при уменьшении. Возвращает новое количество для следующего сравнения; результат принадлежит ReportCount, а не AddToSystemJournalEx.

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
        var previous = 10;
        previous = ReportCount(previous, 12);
        return null;
    }

    dynamic ReportCount(dynamic previous, dynamic current)
    {
        if (Truth(previous != current))
        {
            var textColor = 0xCC3333;
            if (Truth(current > previous))
            {
                textColor = 0x33AA66;
            }

            UO.AddToSystemJournalEx("Count: " + Convert.ToString(current), textColor, -1, 10, "Consolas");
        }

        return current;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
