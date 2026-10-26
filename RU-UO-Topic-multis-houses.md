[Українська](UO-Topic-multis-houses) · [Русский](RU-UO-Topic-multis-houses) · [English](EN-UO-Topic-multis-houses) · [Deutsch](DE-UO-Topic-multis-houses) · [Français](FR-UO-Topic-multis-houses) · [Italiano](IT-UO-Topic-multis-houses) · [Español](ES-UO-Topic-multis-houses) · [繁體中文](ZH-TW-UO-Topic-multis-houses) · [日本語](JA-UO-Topic-multis-houses) · [한국어](KO-UO-Topic-multis-houses)

# Мульти и дома

[Главная](RU-Home) · [C#](RU-CSharp-Language-Manual) · [IDE](RU-CSharp-IDE) · [UO API](RU-UO-API-by-Topic) · [A–Z](RU-Runtime-API-Alphabetical-Index) · [Примеры](RU-Examples-and-Recipes) · [Языки](RU-Languages)

Составные объекты мира: дома и другие multi, их части и положение на карте.

## Разделы

| Тема | Команды и пояснения |
| --- | --- |
| GetMultis | [UO.GetMultis](RU-UO-Topic-multis-houses#uogetmultis-1) |
| Multi Parts | [UO.GetMultiAllParts](RU-UO-Topic-multis-houses#uogetmultiallparts-1) |
| Parts at Position | [UO.GetMultiPartsAtPosition](RU-UO-Topic-multis-houses#uogetmultipartsatposition) |
| IsHouse | [UO.IsHouse](RU-UO-Topic-multis-houses#uoishouse) |

<a id="все-команды-темы"></a>
## Все команды темы

### Мультис / Дома

[UO.GetMultis](RU-UO-Topic-multis-houses#uogetmultis-1) · [UO.GetMultiAllParts](RU-UO-Topic-multis-houses#uogetmultiallparts-1) · [UO.GetMultiPartsAtPosition](RU-UO-Topic-multis-houses#uogetmultipartsatposition) · [UO.IsHouse](RU-UO-Topic-multis-houses#uoishouse)

## Примеры по теме

В каждой карточке команды есть несколько самостоятельных сценариев: прямой код, функции и классы. Ниже приведены отдельные короткие сценарии; ограничения и полный разбор находятся в карточках.

### UO.GetMultis

[Параметры, результат и все сценарии](RU-UO-Topic-multis-houses#uogetmultis-1)

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### UO.GetMultiAllParts

[Параметры, результат и все сценарии](RU-UO-Topic-multis-houses#uogetmultiallparts-1)

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

## Полное описание команд

---

<a name="uo-getmultiallparts"></a>
## UO.GetMultiAllParts

[Українська](UO-Topic-multis-houses#uogetmultiallparts-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultiallparts-1) · [English](EN-UO-Topic-multis-houses#uogetmultiallparts-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultiallparts-1) · [Français](FR-UO-Topic-multis-houses#uogetmultiallparts-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultiallparts-1) · [Español](ES-UO-Topic-multis-houses#uogetmultiallparts-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultiallparts-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultiallparts-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultiallparts-1)

<a name="uo-getmultiallparts-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetMultiAllParts(object? multiID);
```

Читает записи компонент одного дома.

<a name="uo-getmultiallparts-параметры"></a>
### Параметры

- `multiID` — Serial/ID конкретного объекта: int, десятичная/hex-строка или установленный алиас self, backpack, lasttarget, lastobject либо имя AddObject. Это не graphic/type. Должен быть ID загруженного дома в HouseManager.

<a name="uo-getmultiallparts-возвращает"></a>
### Возвращает

Array<Array<int>>. Каждая строка содержит 9 полей: [0] graphic/type компоненты, [1] hue, [2] мировой X, [3] мировой Y, [4] мировой Z, [5] multiOffsetX — смещение X от multi, [6] multiOffsetY — смещение Y, [7] multiOffsetZ — смещение Z, [8] multiSerial — serial дома. Нет компонент — пустой Array. Graphic не является ID; у отдельных статических компонент здесь нет собственного serial.

<a name="uo-getmultiallparts-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Возвращаются известные, не удалённые компоненты HouseManager. Отдельная статика карты и land в этот список не входят. Строки являются снимком; фиксированный порядок или сортировка по Z не обещаются.

<a name="uo-getmultiallparts-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getmultiallparts-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

```csharp
var multis = (object?[])UO.GetMultis();
if (multis.Length > 0) {
    var parts = (object?[])UO.GetMultiAllParts(multis[0]);
    UO.Print("Parts: " + parts.Length);
}
```

<a name="uo-getmultiallparts-1-посчитать-компоненты--прямой-скрипт"></a>
#### 1. Посчитать компоненты — прямой скрипт

**Параметры и ход выполнения:**

- Сначала выбирается загруженный дом.
- Длина — число компонент, не их высота и не число домов.

```csharp
var houses = UO.GetMultis();
if (Truth(ArrayLength(houses) == 0))
{
    return null;
}
var parts = UO.GetMultiAllParts(houses[0]);
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-2-прочитать-graphic-и-положение-первой-компоненты--функция-сценария"></a>
#### 2. Прочитать graphic и положение первой компоненты — функция сценария

**Параметры и ход выполнения:**

- parts[0] — первая строка массива. Её [0] — type, [2]/[3]/[4] — мировые X/Y/Z.
- Индексы [5]/[6]/[7] вместо этого содержат относительные смещения.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var houses = UO.GetMultis();
    if (Truth(ArrayLength(houses) == 0))
    {
        return null;
    }

    var parts = UO.GetMultiAllParts(houses[0]);
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultiallparts-3-обойти-компоненты-и-вывести-владельцев--класс-сценария"></a>
#### 3. Обойти компоненты и вывести владельцев — класс сценария

**Параметры и ход выполнения:**

- [8] — serial дома, [7] — смещение Z компоненты.
- Не передавайте part[0] в команду, ожидающую serial дома: это graphic отдельной компоненты.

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
        var houses = UO.GetMultis();
        if (Truth(ArrayLength(houses) == 0))
        {
            return null;
        }

        var parts = UO.GetMultiAllParts(houses[0]);
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultiallparts-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getmultiallparts-uogetmultiallpartsmultiid--uogetmultiallpartsany"></a>
#### `UO.GetMultiAllParts(multiID)` — `UO.GetMultiAllParts(Any)`

**Параметры:** `multiID` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a77295c6341adaf1).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiAllParts`](RU-Runtime-Helpers-B#helper-b43c0e81f545fcfc): `bridge.GetMultiAllParts(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultiallparts":

                    return new InjectionValue((bridge.GetMultiAllParts(Arg(0)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultipartsatposition"></a>
## UO.GetMultiPartsAtPosition

[Українська](UO-Topic-multis-houses#uogetmultipartsatposition) · [Русский](RU-UO-Topic-multis-houses#uogetmultipartsatposition) · [English](EN-UO-Topic-multis-houses#uogetmultipartsatposition) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultipartsatposition) · [Français](FR-UO-Topic-multis-houses#uogetmultipartsatposition) · [Italiano](IT-UO-Topic-multis-houses#uogetmultipartsatposition) · [Español](ES-UO-Topic-multis-houses#uogetmultipartsatposition) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultipartsatposition) · [日本語](JA-UO-Topic-multis-houses#uogetmultipartsatposition) · [한국어](KO-UO-Topic-multis-houses#uogetmultipartsatposition)

<a name="uo-getmultipartsatposition-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetMultiPartsAtPosition(object? x, object? y);
```

Читает компоненты домов в указанной мировой клетке.

<a name="uo-getmultipartsatposition-параметры"></a>
### Параметры

- `x` — Мировая координата X клетки текущей карты, не смещение внутри дома.
- `y` — Мировая координата Y клетки. Возвращаются компоненты всех загруженных домов в этой клетке, на всех высотах Z.

<a name="uo-getmultipartsatposition-возвращает"></a>
### Возвращает

Array<Array<int>>. Каждая строка содержит 9 полей: [0] graphic/type компоненты, [1] hue, [2] мировой X, [3] мировой Y, [4] мировой Z, [5] multiOffsetX — смещение X от multi, [6] multiOffsetY — смещение Y, [7] multiOffsetZ — смещение Z, [8] multiSerial — serial дома. Нет компонент — пустой Array. Graphic не является ID; у отдельных статических компонент здесь нет собственного serial.

<a name="uo-getmultipartsatposition-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Возвращаются известные, не удалённые компоненты HouseManager. Отдельная статика карты и land в этот список не входят. Строки являются снимком; фиксированный порядок или сортировка по Z не обещаются.

<a name="uo-getmultipartsatposition-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getmultipartsatposition-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultipartsatposition-1-посчитать-компоненты--прямой-скрипт"></a>
#### 1. Посчитать компоненты — прямой скрипт

**Параметры и ход выполнения:**

- X/Y — текущая позиция персонажа.
- Длина — число компонент, не их высота и не число домов.

```csharp
var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
UO.Print(Convert.ToString(ArrayLength(parts)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultipartsatposition-2-прочитать-graphic-и-положение-первой-компоненты--функция-сценария"></a>
#### 2. Прочитать graphic и положение первой компоненты — функция сценария

**Параметры и ход выполнения:**

- parts[0] — первая строка массива. Её [0] — type, [2]/[3]/[4] — мировые X/Y/Z.
- Индексы [5]/[6]/[7] вместо этого содержат относительные смещения.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
    if (Truth(ArrayLength(parts) > 0))
    {
        var part = parts[0];
        UO.Print("Type: 0x" + Hex(part[0]));
        UO.Print(Convert.ToString(part[2]) + "," + Convert.ToString(part[3]) + "," + Convert.ToString(part[4]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultipartsatposition-3-обойти-компоненты-и-вывести-владельцев--класс-сценария"></a>
#### 3. Обойти компоненты и вывести владельцев — класс сценария

**Параметры и ход выполнения:**

- [8] — serial дома, [7] — смещение Z компоненты.
- Не передавайте part[0] в команду, ожидающую serial дома: это graphic отдельной компоненты.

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
        var parts = UO.GetMultiPartsAtPosition(UO.GetX(), UO.GetY());
        var i = 0;
        while (Truth(i < ArrayLength(parts)))
        {
            var part = parts[i];
            UO.Print("Multi: 0x" + Hex(part[8]) + ", offset Z: " + Convert.ToString(part[7]));
            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultipartsatposition-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getmultipartsatposition-uogetmultipartsatpositionx-y--uogetmultipartsatpositionanyany"></a>
#### `UO.GetMultiPartsAtPosition(x, y)` — `UO.GetMultiPartsAtPosition(Any,Any)`

**Параметры:** `x` (Any), `y` (Any)

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-A#helper-a5a455f20bc891e5).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetMultiPartsAtPosition`](RU-Runtime-Helpers-D#helper-db7518b811eda830): `bridge.GetMultiPartsAtPosition(Arg(0), Arg(1))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultipartsatposition":

                    return new InjectionValue((bridge.GetMultiPartsAtPosition(Arg(0), Arg(1)) ?? Array.Empty<int[]>())

                        .Select(part => new InjectionValue((part ?? Array.Empty<int>()).Select(value => new InjectionValue(value)).ToArray())).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-getmultis"></a>
## UO.GetMultis

[Українська](UO-Topic-multis-houses#uogetmultis-1) · [Русский](RU-UO-Topic-multis-houses#uogetmultis-1) · [English](EN-UO-Topic-multis-houses#uogetmultis-1) · [Deutsch](DE-UO-Topic-multis-houses#uogetmultis-1) · [Français](FR-UO-Topic-multis-houses#uogetmultis-1) · [Italiano](IT-UO-Topic-multis-houses#uogetmultis-1) · [Español](ES-UO-Topic-multis-houses#uogetmultis-1) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uogetmultis-1) · [日本語](JA-UO-Topic-multis-houses#uogetmultis-1) · [한국어](KO-UO-Topic-multis-houses#uogetmultis-1)

<a name="uo-getmultis-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
dynamic UO.GetMultis();
```

Список загруженных объектов, распознанных клиентом как дома/multi.

<a name="uo-getmultis-параметры"></a>
### Параметры

Параметров нет.

<a name="uo-getmultis-возвращает"></a>
### Возвращает

Array<int> — serial предметов мира, для которых IsHouse возвращает 1. Пустой Array, если таких объектов нет. Это ID домов, не список компонент графики, не координаты и не список всех домов сервера.

<a name="uo-getmultis-поведение"></a>
### Поведение

- Читаются данные, уже загруженные клиентом. Команда не открывает контейнер, не перемещает предметы и не загружает объекты со всего сервера.
- Array — массив с индексами от 0. Сохраняйте его в var, проверяйте ArrayLength перед доступом. Элементы могут исчезнуть из мира после создания снимка: перед действием проверяйте Exists(serial).
- Данные читаются из загруженных предметов мира. Для компонент одного дома используйте GetMultiAllParts(serial).

<a name="uo-getmultis-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-getmultis-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
object? result = UO.GetMultis();
UO.Print(result is Array values ? "Count: " + values.Length : Convert.ToString(result));
```

<a name="uo-getmultis-1-получить-размер-списка--прямой-скрипт"></a>
#### 1. Получить размер списка — прямой скрипт

**Параметры и ход выполнения:**

- Параметров нет; выбираются загруженные предметы домов/multi.
- Длина — число записей/ID. Это не сумма Amount в стопках. Пустой список даёт 0.

```csharp
var items = UO.GetMultis();
UO.Print(Convert.ToString(ArrayLength(items)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

<a name="uo-getmultis-2-обойти-все-найденные-id--функция-сценария"></a>
#### 2. Обойти все найденные ID — функция сценария

**Параметры и ход выполнения:**

- Параметров нет; выбираются загруженные предметы домов/multi.
- items[i] — числовой serial. Hex используется только для вывода. Цикл не обращается за последним индексом.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var items = UO.GetMultis();
    var i = 0;
    while (Truth(i < ArrayLength(items)))
    {
        UO.Print("0x" + Hex(items[i]));
        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-getmultis-3-проверить-первую-запись-перед-чтением--класс-сценария"></a>
#### 3. Проверить первую запись перед чтением — класс сценария

**Параметры и ход выполнения:**

- Параметров нет; выбираются загруженные предметы домов/multi.
- Проверяются две разные вещи: запись в снимке и существование объекта сейчас. Порядок без явной сортировки не означает близость.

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
        var items = UO.GetMultis();
        if (Truth(ArrayLength(items) > 0))
        {
            var first = items[0];
            if (Truth(UO.Exists(first)))
            {
                UO.Print(UO.GetName(first));
            }
        }
        else
        {
            UO.Print("Empty list");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-getmultis-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-getmultis-uogetmultis--uogetmultis"></a>
#### `UO.GetMultis()` — `UO.GetMultis()`

**Параметры:** Параметров нет.

**Результат:** `dynamic` / `Any`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-B#helper-b365aecac816c8c2).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.GetWorldItems`](RU-Runtime-Helpers-2#helper-23d42981a758d0ff): `bridge.GetWorldItems()`.
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](RU-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(id)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "getmultis":

                    return new InjectionValue(bridge.GetWorldItems().Where(id => bridge.IsHouse(id) != 0).Select(id => new InjectionValue(id)).ToArray());
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->

---

<a name="uo-ishouse"></a>
## UO.IsHouse

[Українська](UO-Topic-multis-houses#uoishouse) · [Русский](RU-UO-Topic-multis-houses#uoishouse) · [English](EN-UO-Topic-multis-houses#uoishouse) · [Deutsch](DE-UO-Topic-multis-houses#uoishouse) · [Français](FR-UO-Topic-multis-houses#uoishouse) · [Italiano](IT-UO-Topic-multis-houses#uoishouse) · [Español](ES-UO-Topic-multis-houses#uoishouse) · [繁體中文](ZH-TW-UO-Topic-multis-houses#uoishouse) · [日本語](JA-UO-Topic-multis-houses#uoishouse) · [한국어](KO-UO-Topic-multis-houses#uoishouse)

<a name="uo-ishouse-c-сигнатуры"></a>
### C#-сигнатуры

```csharp
int UO.IsHouse(object? objID);
```

Проверяет признак multi у загруженного объекта: дома, корабля или другой многотайловой конструкции.

<a name="uo-ishouse-параметры"></a>
### Параметры

- `objID` — Обязательный serial/ID конкретного объекта: int, hex-строка либо алиас self, backpack, lasttarget, lastobject, lastcontainer, laststatus, finditem, lastcorpse или имя AddObject. Это не graphic/type. Неустановленное имя разрешается в 0; никакой новый target команда не открывает.

<a name="uo-ishouse-возвращает"></a>
### Возвращает

int 1 — предмет с признаком IsMulti. int 0 — обычный предмет, mobile, неизвестный или удалённый объект. Название не ограничивает результат домами: корабль также может дать 1. Команда не возвращает владельца дома, регион или площадь.

Результат команды — числовой флаг: 1 означает выполненное условие, 0 — невыполненное. После var result = команда(...) проверяйте if (result != 0) или if (result == 0). Сохраните результат одного вызова: повторный вызов может выполнить действие снова либо прочитать уже изменившееся состояние.

<a name="uo-ishouse-поведение"></a>
### Поведение

- Читается локальная модель клиента; запросов серверу, ожидания и перемещения нет.
- Результат относится к моменту чтения. После UO.Wait или другого действия объект и его флаги могут измениться.

<a name="uo-ishouse-самостоятельные-c-скрипты"></a>
### Самостоятельные C#-скрипты

Каждый пример можно сохранить отдельным файлом `.csx` и запускать в IDE. Объект `UO` и функции ожидания предоставляет host текущей игровой сессии. Демонстрационные serial, имена, координаты и адреса замените своими.

<a name="uo-ishouse-простой-пример"></a>
#### Простой пример

Выполните этот код как отдельный файл `.csx`. Аргументы видны прямо в вызове; демонстрационные имена, serial и адреса замените своими.

Результат одного вызова выводится в журнал. Число не преобразуется в `bool`; для массива показано количество элементов.

```csharp
var result = UO.IsHouse(UO.GetSerial("lasttarget"));
UO.Print("IsHouse: " + Convert.ToString(result));
```

<a name="uo-ishouse-1-проверить-выбранную-конструкцию--прямой-скрипт"></a>
#### 1. Проверить выбранную конструкцию — прямой скрипт

**Параметры и ход выполнения:**

- target должен содержать serial объекта multi, а не graphic отдельной стены.
- 1 означает класс multi; это не доказательство, что конструкция является именно жилым домом.

```csharp
var target = UO.GetSerial("lasttarget");
if (Truth(UO.IsHouse(target)))
{
    UO.Print("Loaded multi structure");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-2-отделить-multi-от-обычного-предмета--функция-сценария"></a>
#### 2. Отделить multi от обычного предмета — функция сценария

**Параметры и ход выполнения:**

- Сначала проверяется наличие, затем исключаются mobile.
- Ноль без Exists мог бы означать отсутствие объекта, а не обычный предмет.

```csharp
return  RunScenario();
 object? RunScenario()
{
    var target = UO.GetSerial("lasttarget");
    if (Truth(UO.Exists(target)))
    {
        if (Truth(UO.IsNPC(target) == 0))
        {
            if (Truth(UO.IsHouse(target)))
            {
                UO.Print("Multi");
            }
            else
            {
                UO.Print("Ordinary item");
            }
        }
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

<a name="uo-ishouse-3-не-путать-положение-персонажа-с-объектом-дома--класс-сценария"></a>
#### 3. Не путать положение персонажа с объектом дома — класс сценария

**Параметры и ход выполнения:**

- self — mobile, поэтому первый результат равен 0 даже внутри дома.
- Чтобы проверить конструкцию, передайте её собственный serial; команда не ищет дом вокруг персонажа.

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
        var selfIsMulti = UO.IsHouse("self");
        var selectedIsMulti = UO.IsHouse("lasttarget");
        UO.Print("Self: " + Convert.ToString(selfIsMulti));
        UO.Print("Selected object: " + Convert.ToString(selectedIsMulti));
        return null;
    }
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
<a name="uo-ishouse-реализация-команды"></a>
### Реализация команды

C# учитывает регистр. Используйте точное имя UO. Числовые флаги сравнивайте с 0; bool используйте только там, где сигнатура возвращает bool.

<a name="uo-ishouse-uoishouseobjid--uoishouseany"></a>
#### `UO.IsHouse(objID)` — `UO.IsHouse(Any)`

**Параметры:** `objID` (Any)

**Результат:** `int` / `Integer`.

**При вызове:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](RU-Runtime-Helpers-3#helper-31ceefd5d2745d00).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.IsHouse`](RU-Runtime-Helpers-8#helper-83a7a9a92f5dce8e): `bridge.IsHouse(Arg(0))`.
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility::Arg`](RU-Runtime-Helpers-A#helper-ac7f8959d4405cc4): `Arg(0)`.

Внутренний код реализации, не самостоятельный скрипт.

```csharp INTERNALIMPLEMENTATION
case "ishouse": return new InjectionValue(bridge.IsHouse(Arg(0)));
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
