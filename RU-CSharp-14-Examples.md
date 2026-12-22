[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 на примерах

[Практическое руководство](RU-CSharp-Language-Manual) · [Практическое руководство](RU-CSharp-Practical-Guide) · [Игровой API](RU-Runtime-API-Alphabetical-Index)

Примеры рассчитаны на C# 14 и .NET 10. Каждый блок сохраните отдельным файлом `.cs`. В SDK-проекте задайте `LangVersion`, если после обновления SDK нужно сохранить конкретную версию языка. В движке доступный синтаксис определяет Roslyn из текущей поставки.

- [Члены расширения](RU-CSharp-14-Examples#extension-members)
- [Условное присваивание через ?.](RU-CSharp-14-Examples#conditional-assignment)
- [nameof для открытого обобщённого типа](RU-CSharp-14-Examples#nameof-generics)
- [Вывод типа для ReadOnlySpan](RU-CSharp-14-Examples#span-inference)
- [Модификаторы параметров лямбды](RU-CSharp-14-Examples#lambda-parameters)
- [Свойства с field](RU-CSharp-14-Examples#field-backed-properties)
- [Partial-конструкторы и события](RU-CSharp-14-Examples#partial-members)
- [Свой оператор составного присваивания](RU-CSharp-14-Examples#compound-operators)
- [Однофайловые программы SDK](RU-CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Члены расширения

Блок `extension` добавляет вычисляемое свойство или методы к типу, который вы не контролируете. Пример рассчитан на непустой массив. Для изменения состояния типа используйте его собственный API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(3.Twice);

public static class NumberExtensions
{
    extension(int value)
    {
        public int Twice => value * 2;
    }
}
```

Вывод

```text
6
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

Console.WriteLine(new[] { 4, 8, 12 }.Middle);

public static class Measurements
{
    extension(int[] values)
    {
        public int Middle => values[values.Length / 2];
    }
}
```

Вывод

```text
8
```

<a id="conditional-assignment"></a>

## Условное присваивание через ?.

Используйте для необязательного объекта. Если он равен `null`, правая часть не вычисляется. Явная проверка удобнее, когда при отсутствии объекта нужно выполнить отдельное действие или вывести сообщение. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
Counter? counter = null;
counter?.Value = 9;
System.Console.WriteLine(counter?.Value ?? 0);

sealed class Counter
{
    public int Value { get; set; }
}
```

Вывод

```text
0
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

Counter? absent = null;
var present = new Counter();
int reads = 0;

absent?.Count = ++reads;
present?.Count += ++reads;
Console.WriteLine($"{reads}, {present?.Count}");

sealed class Counter
{
    public int Count { get; set; }
}
```

Вывод

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof для открытого обобщённого типа

Используйте `nameof` для меток, которые должны следовать за именем при рефакторинге. Для открытого типа с двумя параметрами оставьте оба места пустыми как в `<,>`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Вывод

```text
List
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Вывод

```text
Dictionary
```

<a id="span-inference"></a>

## Вывод типа для ReadOnlySpan

Обобщённый метод с `ReadOnlySpan<T>` принимает массив без копирования. Здесь компилятор выводит `T` из `int[]`. Передавайте непустые данные, потому что метод читает первый элемент. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Вывод

```text
1
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Вывод

```text
3
```

<a id="lambda-parameters"></a>

## Модификаторы параметров лямбды

Типы параметров задаёт делегат. `out` остаётся явным и показывает, что лямбда заполняет значение. Объявите тип делегата, если компилятору не хватает контекста. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Вывод

```text
5
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

Measure readWidth = (text, out width) =>
{
    width = text.Length;
    return width > 0;
};
if (readWidth("oak", out int width))
    Console.WriteLine(width);

delegate bool Measure(string text, out int width);
```

Вывод

```text
3
```

<a id="field-backed-properties"></a>

## Свойства с field

Используйте `field` в свойстве с короткой проверкой или нормализацией при записи. Поле хранения создаёт компилятор. Для правил, связывающих несколько значений, явное поле часто проще читать. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
var counter = new Counter { Count = -2 };
System.Console.WriteLine(counter.Count);

sealed class Counter
{
    public int Count
    {
        get;
        set => field = System.Math.Max(0, value);
    }
}
```

Вывод

```text
0
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

var download = new Download { Progress = 140 };
Console.WriteLine(download.Progress);

sealed class Download
{
    public int Progress
    {
        get;
        set => field = Math.Clamp(value, 0, 100);
    }
}
```

Вывод

```text
100
```

<a id="partial-members"></a>

## Partial-конструкторы и события

Разделяйте объявление и реализацию, когда тип распределён по частям, например при генерации кода. Реализация события содержит `add` и `remove`. В небольшом типе обычно удобнее обычные члены. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
_ = new Signal();

sealed partial class Signal
{
    public partial Signal();
}

sealed partial class Signal
{
    public partial Signal() => System.Console.WriteLine(1);
}
```

Вывод

```text
1
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

var meter = new Meter(7);
meter.Changed += () => Console.WriteLine(meter.Step);
meter.Raise();

sealed partial class Meter
{
    public partial Meter(int step);
    public partial event Action Changed;
    public int Step { get; }
}

sealed partial class Meter
{
    private Action? listeners;

    public partial Meter(int step) => Step = step;

    public partial event Action Changed
    {
        add => listeners += value;
        remove => listeners -= value;
    }

    public void Raise() => listeners?.Invoke();
}
```

Вывод

```text
7
```

<a id="compound-operators"></a>

## Свой оператор составного присваивания

Оператор экземпляра `+=` подходит накопителю, который намеренно меняет состояние. Выберите метод с именем, если эффект операции может удивить вызывающего. Поведение оператора должно быть предсказуемым. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Короткий пример

```csharp
// PROJECT-EXAMPLE
var sum = new Total();
sum += 2;
System.Console.WriteLine(sum.Value);

sealed class Total
{
    public int Value { get; private set; }
    public void operator +=(int number) => Value += number;
}
```

Вывод

```text
2
```

### Развёрнутый пример

```csharp
// PROJECT-EXAMPLE
using System;

var total = new WorkingTotal();
total += 8;
Console.WriteLine(total.Value);

sealed class WorkingTotal
{
    public int Value { get; private set; }
    public void operator +=(int value) => Value += value;
}
```

Вывод

```text
8
```

<a id="file-based"></a>

## Однофайловые программы SDK

Используйте этот формат для небольшой консольной утилиты. Сохраните блок как `Example.cs` и выполните `dotnet run --file Example.cs -- 12`. Директива `#:property` задаёт параметр сборки SDK. Для игровых сценариев предусмотрен отдельный запуск `.csx`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Короткий пример

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Вывод

```text
4
```

### Развёрнутый пример

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Вывод

```text
Cells: 12
```
