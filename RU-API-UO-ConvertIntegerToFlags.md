[Українська](API-UO-ConvertIntegerToFlags) · [Русский](RU-API-UO-ConvertIntegerToFlags) · [English](EN-API-UO-ConvertIntegerToFlags) · [Deutsch](DE-API-UO-ConvertIntegerToFlags) · [Français](FR-API-UO-ConvertIntegerToFlags) · [Italiano](IT-API-UO-ConvertIntegerToFlags) · [Español](ES-API-UO-ConvertIntegerToFlags) · [繁體中文](ZH-TW-API-UO-ConvertIntegerToFlags) · [日本語](JA-API-UO-ConvertIntegerToFlags) · [한국어](KO-API-UO-ConvertIntegerToFlags)

# UO.ConvertIntegerToFlags

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.ConvertIntegerToFlags(object? arg0, object? arg1);
```

Разбирает числовую маску tile flags в массив имён перечисления TileFlag.

## Параметры

- `Group` — int: только 1 или 2 включают преобразование; любое другое значение даёт пустой массив.
- `Value` — Маска, которую Arg преобразует в знаковый 32-битный int, затем bridge приводит к ulong. Для высоких 64-битных флагов эта форма не сохраняет полную маску.

## Возвращает

Array строк с именами ненулевых TileFlag, чьи биты полностью присутствуют в маске. Маска 0 даёт пустой массив.

## Поведение

- Group 1 и 2 используют один и тот же Enum.GetValues<TileFlag>, а не разные каталоги. Это локальное преобразование маски; данные tiledata не запрашиваются.
- API-регистрация использует object?, но диспетчер Arg(1) передаёт int. Отрицательный int sign-extends при приведении к ulong. GetTileFlags также возвращает лишь младшие 32 бита как signed int: эта совместимая пара не предоставляет полный 64-битный контракт tiledata.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Нулевая маска — прямой скрипт

**Параметры и ход выполнения:**

- Ни один ненулевой flag не присутствует в маске 0.

```csharp
var flags = UO.ConvertIntegerToFlags(1,0);
UO.Print(Convert.ToString(ArrayLength(flags)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Маска низшего бита — функция сценария

**Параметры и ход выполнения:**

- Массив содержит реальные имена TileFlag выбранной маски.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var flags = UO.ConvertIntegerToFlags(2, 1);
    for (int i = (int)(0); i <= ArrayLength(flags) - 1; i += (int)(1))
    {
        UO.Print(flags[i]);
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Неверная группа — класс сценария

**Параметры и ход выполнения:**

- Группа 0 не принята этой командой и возвращает пустой массив.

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
        var flags = UO.ConvertIntegerToFlags(0, 1);
        UO.Print(Convert.ToString(ArrayLength(flags)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
