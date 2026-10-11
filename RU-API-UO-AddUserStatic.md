[Українська](API-UO-AddUserStatic) · [Русский](RU-API-UO-AddUserStatic) · [English](EN-API-UO-AddUserStatic) · [Deutsch](DE-API-UO-AddUserStatic) · [Français](FR-API-UO-AddUserStatic) · [Italiano](IT-API-UO-AddUserStatic) · [Español](ES-API-UO-AddUserStatic) · [繁體中文](ZH-TW-API-UO-AddUserStatic) · [日本語](JA-API-UO-AddUserStatic) · [한국어](KO-API-UO-AddUserStatic)

# UO.AddUserStatic

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

## C#-сигнатуры

```csharp
dynamic UO.AddUserStatic(object? arg0, object? arg1);
int UO.AddUserStatic(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Добавляет запись пользовательского статика в локальное состояние скриптов. Числовой graphic используется для локальной проверки препятствий pathfinder’ом; объект на сервере не создаётся. Двухаргументный вызов с ненумеруемым текстом сохраняет legacy-значения и не добавляет статик в pathfinder.

## Параметры

- `StaticItem` — числовой graphic либо legacy-текстовое значение.
- `WorldNum` — индекс карты для записи или локального статика.
- `graphic` — ID статика от `0` до `65535`.
- `z` — высота. При добавлении в pathfinder значение ограничивается диапазоном signed byte.
- `hue` — hue; при добавлении ограничивается диапазоном от `0` до `65535`.
- `map` — индекс карты; для обработки менеджером диапазон ограничен `0`–`255`.
- `x` — Мировая X пользовательского статика; int. Менеджер принимает координаты внутри текущей загруженной карты.
- `y` — Мировая Y пользовательского статика; int. Менеджер принимает координаты внутри текущей загруженной карты.

## Возвращает

Положительный ID созданной записи. Для шестипараметрической формы отрицательные `graphic`, `x`, `y` или `map`, а также `graphic` выше `65535` приводят к `-1`. ID можно передать в `UO.UserStaticExists`, `UO.RemoveUserStatic` или использовать для проверки/удаления legacy-записи. Сам по себе возвращённый ID не подтверждает, что статик будет виден или применён на сервере.

## Поведение

- - `UO.AddUserStatic('tree', 0)` — поскольку `tree` не является числом, сохраняет пару исходных значений как legacy-запись в состоянии runtime; pathfinder её не использует.
- Двухпараметрический вызов с числовым graphic добавляет статик этого graphic на текущие координаты персонажа, с `z` персонажа и hue `0`.
- Шестипараметрический вызов добавляет статик с заданными graphic, координатами, высотой, hue и картой. Pathfinding учитывает его только на активной карте и в соответствии с флагами graphic в клиентских tiledata.

Эти записи локальны для клиента скриптов: они не создают игровой объект, не отправляют сетевой запрос и не изменяют данные shard’а.

## Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

### 1. Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у. — прямой скрипт

**Параметры и ход выполнения:**

- Сохранить пару как legacy-данные; текстовый StaticItem не создаёт препятствие pathfinder'у.

```csharp
var legacyId = UO.AddUserStatic("tree", 0);
UO.Print(Convert.ToString(legacyId));
```

### 2. Числовой graphic добавляется в позицию персонажа на текущей карте. — функция сценария

**Параметры и ход выполнения:**

- Числовой graphic добавляется в позицию персонажа на текущей карте.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var staticId = UO.AddUserStatic(0x0CCA, UO.GetWorldNum());
    UO.Print(Convert.ToString(staticId));
    return null;
}
```

### 3. Явно добавить локальный static graphic в указанную позицию и на указанную карту. — класс сценария

**Параметры и ход выполнения:**

- Явно добавить локальный static graphic в указанную позицию и на указанную карту.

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
        var staticId = UO.AddUserStatic(0x0CCA, UO.GetX(), UO.GetY(), UO.GetZ(), 0, UO.GetWorldNum());
        UO.Print(Convert.ToString(staticId));
        return null;
    }
}
```
