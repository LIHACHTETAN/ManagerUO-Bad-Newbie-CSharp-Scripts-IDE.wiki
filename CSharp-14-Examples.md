[Українська](CSharp-14-Examples) · [Русский](RU-CSharp-14-Examples) · [English](EN-CSharp-14-Examples) · [Deutsch](DE-CSharp-14-Examples) · [Français](FR-CSharp-14-Examples) · [Italiano](IT-CSharp-14-Examples) · [Español](ES-CSharp-14-Examples) · [繁體中文](ZH-TW-CSharp-14-Examples) · [日本語](JA-CSharp-14-Examples) · [한국어](KO-CSharp-14-Examples)

# C# 14 у прикладах

[Практичний посібник](CSharp-Language-Manual) · [Практичний посібник](CSharp-Practical-Guide) · [Ігровий API](Runtime-API-Alphabetical-Index)

Приклади розраховані на C# 14 і .NET 10. Кожен блок збережіть окремим файлом `.cs`. Для SDK-проєкту задайте версію мови через `LangVersion`, якщо збірка має залишатися відтворюваною при оновленні SDK. Версія мови в компіляторі рушія залежить від Roslyn у поточній поставці.

- [Члени розширення](CSharp-14-Examples#extension-members)
- [Умовне присвоєння через ?.](CSharp-14-Examples#conditional-assignment)
- [nameof для відкритого узагальненого типу](CSharp-14-Examples#nameof-generics)
- [Визначення типу для ReadOnlySpan](CSharp-14-Examples#span-inference)
- [Модифікатори параметрів лямбди](CSharp-14-Examples#lambda-parameters)
- [Властивості з field](CSharp-14-Examples#field-backed-properties)
- [Partial-конструктори й події](CSharp-14-Examples#partial-members)
- [Власний оператор складеного присвоєння](CSharp-14-Examples#compound-operators)
- [Однофайлові програми SDK](CSharp-14-Examples#file-based)

<a id="extension-members"></a>

## Члени розширення

Блок `extension` підходить для додавання обчислюваної властивості або методів до типу, який ви не контролюєте. Із масивом використовуйте приклад тільки після перевірки, що він містить елементи. Для зміни справжнього стану типу використовуйте його звичайний API. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#extension-members)

### Короткий приклад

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

Вивід

```text
6
```

### Розгорнутий приклад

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

Вивід

```text
8
```

<a id="conditional-assignment"></a>

## Умовне присвоєння через ?.

Застосовуйте для необов’язкового одержувача. Коли він `null`, права частина не виконується. Виберіть явну перевірку, якщо відсутність об’єкта потребує окремої дії або повідомлення. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#null-conditional-assignment)

### Короткий приклад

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

Вивід

```text
0
```

### Розгорнутий приклад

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

Вивід

```text
1, 1
```

<a id="nameof-generics"></a>

## nameof для відкритого узагальненого типу

Використовуйте `nameof`, коли мітка має змінюватися разом з ідентифікатором під час рефакторингу. Для відкритого типу з двома параметрами залишаються порожні місця в `<,>`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#unbound-generic-types-and-nameof)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(nameof(System.Collections.Generic.List<>));
```

Вивід

```text
List
```

### Розгорнутий приклад

```csharp
// PROJECT-EXAMPLE
using System;
using System.Collections.Generic;

Console.WriteLine(nameof(Dictionary<,>));
```

Вивід

```text
Dictionary
```

<a id="span-inference"></a>

## Визначення типу для ReadOnlySpan

Узагальнений метод з `ReadOnlySpan<T>` може отримати масив без створення копії. У прикладі компілятор визначає `T` із `int[]`. Викликайте його з непорожніми даними, бо метод читає перший елемент. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#implicit-span-conversions)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(First(new[] { 1 }));

static T First<T>(System.ReadOnlySpan<T> values) => values[0];
```

Вивід

```text
1
```

### Розгорнутий приклад

```csharp
// PROJECT-EXAMPLE
using System;

int[] offsets = [3, 7, 11];
Console.WriteLine(First(offsets));

static T First<T>(ReadOnlySpan<T> values) => values[0];
```

Вивід

```text
3
```

<a id="lambda-parameters"></a>

## Модифікатори параметрів лямбди

Типи параметрів беруться з делегата. Позначення `out` залишається видимим, тому читач розуміє, що лямбда заповнює значення. Якщо контекст не дає потрібного делегата, явно оголосіть тип змінної або параметра. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#simple-lambda-parameters-with-modifiers)

### Короткий приклад

```csharp
// PROJECT-EXAMPLE
Read read = (out value) => value = 5;
read(out int number);
System.Console.WriteLine(number);

delegate void Read(out int value);
```

Вивід

```text
5
```

### Розгорнутий приклад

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

Вивід

```text
3
```

<a id="field-backed-properties"></a>

## Властивості з field

Використовуйте `field` у властивості з короткою перевіркою або нормалізацією при записі. Компілятор створює поле зберігання. Для кількох пов’язаних полів і складних змін стану явне поле часто простіше перевіряти. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#the-field-keyword)

### Короткий приклад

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

Вивід

```text
0
```

### Розгорнутий приклад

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

Вивід

```text
100
```

<a id="partial-members"></a>

## Partial-конструктори й події

Розділяйте оголошення та реалізацію, коли код поділений між частинами одного типу, зокрема при генерації. Реалізація події явно визначає `add` і `remove`. Для невеликого типу звичайні конструктор і подія зазвичай простіші. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#more-partial-members)

### Короткий приклад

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

Вивід

```text
1
```

### Розгорнутий приклад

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

Вивід

```text
7
```

<a id="compound-operators"></a>

## Власний оператор складеного присвоєння

Інстансний `+=` можна застосувати для накопичувача, який навмисно змінює свій стан. Виберіть метод з назвою, якщо побічні ефекти операції неочевидні. Оператори повинні лишатися передбачуваними для читача. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-14#user-defined-compound-assignment)

### Короткий приклад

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

Вивід

```text
2
```

### Розгорнутий приклад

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

Вивід

```text
8
```

<a id="file-based"></a>

## Однофайлові програми SDK

Формат зручний для невеликої консольної утиліти. Збережіть блок як `Example.cs` та виконайте `dotnet run --file Example.cs -- 12`. Директива `#:property` задає параметр SDK-збірки. Ігровий сценарій запускається окремим шляхом через `.csx`. [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/tutorials/file-based-programs)

### Короткий приклад

```csharp
#:property PublishAot=false
// PROJECT-EXAMPLE
System.Console.WriteLine(4);
```

Вивід

```text
4
```

### Розгорнутий приклад

```csharp
#:property LangVersion=14.0
#:property PublishAot=false
// PROJECT-EXAMPLE
using System;

int cells = args.Length == 1 && int.TryParse(args[0], out int n) ? n : 4;
Console.WriteLine($"Cells: {cells}");
```

Вивід

```text
Cells: 12
```
