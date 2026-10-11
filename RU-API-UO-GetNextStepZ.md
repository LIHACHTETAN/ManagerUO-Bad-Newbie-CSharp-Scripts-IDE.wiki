[Українська](API-UO-GetNextStepZ) · [Русский](RU-API-UO-GetNextStepZ) · [English](EN-API-UO-GetNextStepZ) · [Deutsch](DE-API-UO-GetNextStepZ) · [Français](FR-API-UO-GetNextStepZ) · [Italiano](IT-API-UO-GetNextStepZ) · [Español](ES-API-UO-GetNextStepZ) · [繁體中文](ZH-TW-API-UO-GetNextStepZ) · [日本語](JA-API-UO-GetNextStepZ) · [한국어](KO-API-UO-GetNextStepZ)

# UO.GetNextStepZ

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
int UO.GetNextStepZ(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Вычисляет предполагаемую высоту следующего шага в указанном направлении.

## Параметры

- `CurrX` — Исходная мировая X, обычно UO.GetX().
- `CurrY` — Исходная мировая Y, обычно UO.GetY().
- `DestX` — X назначения. Для проверки одного конкретного шага передавайте соседнюю клетку.
- `DestY` — Y назначения; вместе с DestX задаёт направление одного шага, а не полный маршрут.
- `WorldNum` — Номер карты/фасета; используйте UO.WorldNum(). Читается только текущая загруженная карта.
- `CurrZ` — Исходная высота Z, обычно UO.GetZ(); геометрический расчёт использует диапазон -128..127.

## Возвращает

int — рассчитанная Z следующего шага; 0 и отрицательные числа являются допустимой высотой. При отключённом персонаже или другой карте 0. Метод возвращает компонент Z проверки даже при непроходимости; само число не является подтверждением прохода. Для флага и высоты вместе используйте IsWorldCellPassable и читайте [0]/[1].

## Поведение

- Команда читает локальную карту и не запускает движение или target. Клетка за пределами размеров карты не подменяется клеткой соседнего столбца.
- Высота Z, graphic/type, цвет hue, флаги и слой экипировки имеют разный смысл. Нулевой graphic или Z=0 могут быть допустимыми данными; проверяйте форму результата.
- Расчёт не делает шаг и не открывает дверь. Он проверяет локальную геометрию; сервер может отклонить реальное движение. Если bridge не вернул Z, используется CurrZ.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Узнать предполагаемую высоту восточного шага — прямой скрипт

**Параметры и ход выполнения:**

- Шесть параметров: исходные X/Y, соседние X/Y, карта и исходная Z. nextZ — высота, не true/false.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
UO.Print("Candidate Z: " + Convert.ToString(nextZ));
```

### 2. Отделить отключение от настоящей высоты 0 — функция сценария

**Параметры и ход выполнения:**

- Вызов выполняется только при известном подключении. Между проверкой и чтением соединение может пропасть; Z=0 всё равно не является кодом успеха.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(Truth(UO.Connected()) == true))
    {
        var x = UO.GetX();
        var y = UO.GetY();
        var z = UO.GetNextStepZ(x, y, x, y + 1, UO.WorldNum(), UO.GetZ());
        UO.Print("South candidate Z: " + Convert.ToString(z));
    }
    else
    {
        UO.Print("Character disconnected");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Проверить следующий шаг с текущей высоты — класс сценария

**Параметры и ход выполнения:**

- Координаты исходной и целевой клеток передаются отдельно. Результат — предполагаемая высота, даже при непроходимости; флаг прохода отдельно даёт IsWorldCellPassable.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int z = UO.GetZ();
        int nextZ = UO.GetNextStepZ(x, y, x + 1, y, UO.WorldNum(), z);
        UO.Print($"Current height: {z}; next-step result: {nextZ}");
        return null;
    }
}
```
