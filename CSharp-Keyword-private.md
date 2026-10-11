[Українська](CSharp-Keyword-private) · [Русский](RU-CSharp-Keyword-private) · [English](EN-CSharp-Keyword-private) · [Deutsch](DE-CSharp-Keyword-private) · [Français](FR-CSharp-Keyword-private) · [Italiano](IT-CSharp-Keyword-private) · [Español](ES-CSharp-Keyword-private) · [繁體中文](ZH-TW-CSharp-Keyword-private) · [日本語](JA-CSharp-Keyword-private) · [한국어](KO-CSharp-Keyword-private)

# C#: `private`

[Довідник C#](CSharp-Complete-Reference) · [Практичне керівництво](CSharp-Language-Manual)

Обмежує доступ типом, де оголошено член. private protected доступний нащадкам у тій самій збірці.






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Counter().Read());
class Counter { private int count = 3; public int Read() => count; }
```

Результат:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Синтаксис

```csharp
private Type field;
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
        Entity entity = new Player("Archer");
        Console.WriteLine(entity.Describe());
        Console.WriteLine(entity.Code);
    }
}
public interface ILabel { string Label { get; } }
public abstract class Entity : ILabel
{
    private readonly string name;
    protected Entity(string name) { this.name = name; }
    protected string Name => name;
    internal int Code { get; set; } = 7;
    public virtual string Label => Name;
    public abstract string Describe();
}
public sealed class Player : Entity
{
    public Player(string name) : base(name) { }
    public override string Label => "Player: " + base.Label;
    public override string Describe() => Label;
}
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
        NamedCounter value = new();
        Console.WriteLine(value.Describe());
        Counter parent = value;
        Console.WriteLine(parent.Describe());
    }
}
public interface ICounter { int Count { get; } }
public class Counter : ICounter
{
    private int count;
    public Counter() : this(1) { }
    public Counter(int count) { this.count = count; }
    public int Count => count;
    protected internal virtual string Format() => count.ToString();
    public string Describe() => Format();
}
public sealed class NamedCounter : Counter
{
    public NamedCounter() : base(4) { }
    public new string Describe() => "Named: " + base.Describe();
    protected internal override string Format() => "Count=" + Count;
}
```

Офіційне джерело: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/private).
