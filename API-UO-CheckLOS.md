[Українська](API-UO-CheckLOS) · [Русский](RU-API-UO-CheckLOS) · [English](EN-API-UO-CheckLOS) · [Deutsch](DE-API-UO-CheckLOS) · [Français](FR-API-UO-CheckLOS) · [Italiano](IT-API-UO-CheckLOS) · [Español](ES-API-UO-CheckLOS) · [繁體中文](ZH-TW-API-UO-CheckLOS) · [日本語](JA-API-UO-CheckLOS) · [한국어](KO-API-UO-CheckLOS)

# UO.CheckLOS

[додому](Home) · [C#](CSharp-Language-Manual) · [IDE](CSharp-IDE) · [UO API](UO-API-by-Topic) · [A–Z](Runtime-API-Alphabetical-Index) · [Приклади](Examples-and-Recipes) · [Languages](Languages)

## C#-сигнатури

```csharp
dynamic UO.CheckLOS(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Перевіряє локальну прохідність лінії між двома точками карти через CheckPortableLineOfSight.

## Параметри

- `Xfrom` — Вихідний X: 0..65535.
- `Yfrom` — Вихідний Y: 0..65535.
- `Zfrom` - Вихідна Z, int.
- `Xto` — Кінцевий X: 0..65535.
- `Yto` — Кінцевий Y: 0..65535.
- `Zto` - Кінцева Z, int.
- `WorldNum` — 0..255. Промінь ненульової довжини читає тільки поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується та не запитується; немає карти/персонажу/pathfinder або крок недоступний - 0. Виняток однакових X/Y пропускає весь цикл клітин: при X/Y 0..65535, WorldNum в 0..255 і abs(Zfrom-Zto)<=20 повертає 1 навіть без завантаженої картки або з іншим номером картки. Це не доказ геометрії чи досяжності. Результат локальний, не розв'язання LOS сервера.

## Повернене значення

int 1 — локальний промінь досяг X/Y і кінцева висота відрізняється від Zto не більше ніж на 20; 0 — неприпустимі координати, перешкоди або межі перевірки.

## Поведінка

- Промінь йде алгоритмом Bresenham, максимум 4096 кроків. На кожній клітині враховуються BadLocations, CheckWorldStep та повернена висота.
- При LosOptions != 0 додатково використовується CheckLosCell; біт 0x100 перевіряє обидві бічні клітини діагоналі. Перевірка локальної геометрії не засвідчує правила LOS конкретного сервера і не переміщає.
- Молодший byte (value & 0xFF) вибирає алгоритм 1..4; інші значення молодшого byte в CheckLosCell використовують алгоритм 3. Алгоритми 1/2 блокують Wall та Impassable, 3 додатково NoShoot, а 4 включає NoShoot тільки з 0x200 і пропускає перешкоди Window тільки з 0x400. Сторінка 0x100 додатково перевіряє обидві бічні клітини кожного діагонального кроку променя за будь-якого обраного алгоритму. value=0 відключає додаткові CheckLosCell/діагональні перевірки, але BadLocations і CheckWorldStep залишаються. Наприклад 4+0x100+0x200+0x400 вибирає custom з трьома прапорами; setter зберігає вихідний int, не нормалізований алгоритм.
- Промінь ненульової довжини читає тільки поточну завантажену _world.Map/World.Map: через CheckWorldStep потрібні WorldNum == _world.MapIndex та живий Player.Pathfinder. Інший facet не завантажується та не запитується; немає карти/персонажу/pathfinder або крок недоступний - 0. Виняток однакових X/Y пропускає весь цикл клітин: при X/Y 0..65535, WorldNum в 0..255 і abs(Zfrom-Zto)<=20 повертає 1 навіть без завантаженої картки або з іншим номером картки. Це не доказ геометрії чи досяжності. Результат локальний, не розв'язання LOS сервера.
- CheckLosCell обходить завантажені Land/Static/Multi/Item однієї клітини. Impassable Land блокує при abs(rayZ-land.Z)<=20. Прапори Static/Multi/Item діють лише в діапазоні tile.Z-2 .. tile.Z+max(1,Height)+2; дозволений custom Window пропускається до перевірки Wall/Impassable/NoShoot. Промінь X/Y використовує Bresenham, максимум 4096 кроків; Z береться з поверхонь CheckWorldStep, не інтерполюється до Zto, кінцевий допуск висоти - 20.

## Самостійні C#-скрипти

Кожен приклад можна зберегти окремим файлом `.csx` та запускати в IDE. Об'єкт `UO` та функції очікування надає host поточної ігрової сесії. Демонстраційні serial, імена, координати та адреси замініть своїми.

### 1. Лінія на поточній клітці – прямий скрипт

**Параметри та порядок виконання:**

- Однакові точки відбуваються за допустимих X/Y/map.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var visible = UO.CheckLOS(x,y,z,x,y,z,UO.WorldNum());
UO.Print(Convert.ToString(visible));
```

### 2. Перевірка сусідньої клітини – функція сценарію

**Параметри та порядок виконання:**

- Висота та прохідність сусідньої клітини читаються з локальної карти.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var clear = UO.CheckLOS(x, y, z, x + 1, y, z, UO.WorldNum());
    UO.Print(Convert.ToString(clear));
    return null;
}
```

### 3. Неправильна координата — клас сценарію

**Параметри та порядок виконання:**

- Негативний X відхиляється з результатом 0 без проходу картою.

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
        var clear = UO.CheckLOS(-1, 0, 0, 0, 0, 0, 0);
        UO.Print(Convert.ToString(clear));
        return null;
    }
}
```
