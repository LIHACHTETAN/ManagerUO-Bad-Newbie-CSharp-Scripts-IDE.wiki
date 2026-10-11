[Українська](CSharp-Keyword-out) · [Русский](RU-CSharp-Keyword-out) · [English](EN-CSharp-Keyword-out) · [Deutsch](DE-CSharp-Keyword-out) · [Français](FR-CSharp-Keyword-out) · [Italiano](IT-CSharp-Keyword-out) · [Español](ES-CSharp-Keyword-out) · [繁體中文](ZH-TW-CSharp-Keyword-out) · [日本語](JA-CSharp-Keyword-out) · [한국어](KO-CSharp-Keyword-out)

# C#: `out`

[Справочник C#](RU-CSharp-Complete-Reference) · [Практическое руководство](RU-CSharp-Language-Manual)

Позволяет записать результат в параметр; метод должен присвоить его перед нормальным возвратом. В generic-типе задает ковариантность.






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
if (int.TryParse("12", out int number))
    System.Console.WriteLine(number);
```

Результат:

```text
12
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
Method(out value) / interface IProducer<out T>
```

## Приклад 1: базова форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        if (int.TryParse("42", out int number)) Console.WriteLine(number);
    }
}
```

## Пример 2: другая практическая форма

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        IProducer<string> text = new TextProducer();
        IProducer<object> value = text;
        Console.WriteLine(value.Create());
    }
}
public interface IProducer<out T> { T Create(); }
public class TextProducer : IProducer<string> { public string Create() => "ore"; }
```

Официальный источник: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).
