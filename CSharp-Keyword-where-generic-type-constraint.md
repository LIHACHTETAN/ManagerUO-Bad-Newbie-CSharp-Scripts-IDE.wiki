[Українська](CSharp-Keyword-where-generic-type-constraint) · [Русский](RU-CSharp-Keyword-where-generic-type-constraint) · [English](EN-CSharp-Keyword-where-generic-type-constraint) · [Deutsch](DE-CSharp-Keyword-where-generic-type-constraint) · [Français](FR-CSharp-Keyword-where-generic-type-constraint) · [Italiano](IT-CSharp-Keyword-where-generic-type-constraint) · [Español](ES-CSharp-Keyword-where-generic-type-constraint) · [繁體中文](ZH-TW-CSharp-Keyword-where-generic-type-constraint) · [日本語](JA-CSharp-Keyword-where-generic-type-constraint) · [한국어](KO-CSharp-Keyword-where-generic-type-constraint)

# C#: `where` — обмеження параметра типу

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Задає вимоги до параметра типу: базовий клас, інтерфейс, class/struct, new(), notnull, unmanaged та інші дозволені комбінації.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
T Create<T>() where T : new() => new T();
System.Console.WriteLine(Create<Item>().Name);
class Item { public string Name => "Ore"; }
```

Результат:

```text
Ore
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
where T : constraint1, constraint2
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
        Counter counter = Factory.Create<Counter>();
        Console.WriteLine(counter.Value);
    }
}
public class Counter { public int Value => 7; }
public static class Factory { public static T Create<T>() where T : class, new() => new T(); }
```

## Приклад 2: інша практична форма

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
        Console.WriteLine(Values.Sum<Number>());
    }
}
public interface IValue { int Value { get; } }
public readonly struct Number : IValue { public int Value => 5; }
public static class Values { public static int Sum<T>() where T : struct, IValue { T value = new(); return value.Value; } }
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/where-generic-type-constraint).
