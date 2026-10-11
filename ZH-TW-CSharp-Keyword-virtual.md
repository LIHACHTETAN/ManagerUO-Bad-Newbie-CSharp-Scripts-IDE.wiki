[Українська](CSharp-Keyword-virtual) · [Русский](RU-CSharp-Keyword-virtual) · [English](EN-CSharp-Keyword-virtual) · [Deutsch](DE-CSharp-Keyword-virtual) · [Français](FR-CSharp-Keyword-virtual) · [Italiano](IT-CSharp-Keyword-virtual) · [Español](ES-CSharp-Keyword-virtual) · [繁體中文](ZH-TW-CSharp-Keyword-virtual) · [日本語](JA-CSharp-Keyword-virtual) · [한국어](KO-CSharp-Keyword-virtual)

# C#: `virtual`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

允許後代透過 override 覆寫方法或屬性。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Animal animal = new Dog();
System.Console.WriteLine(animal.Sound());
class Animal { public virtual string Sound() => "?"; }
class Dog : Animal { public override string Sound() => "Woof"; }
```

結果:

```text
Woof
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
public virtual ReturnType Method(...) { ... }
```

## 例1：基本形式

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

## 例2：另一種實用形式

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

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/virtual)。
