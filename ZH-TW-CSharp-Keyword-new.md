[Українська](CSharp-Keyword-new) · [Русский](RU-CSharp-Keyword-new) · [English](EN-CSharp-Keyword-new) · [Deutsch](DE-CSharp-Keyword-new) · [Français](FR-CSharp-Keyword-new) · [Italiano](IT-CSharp-Keyword-new) · [Español](ES-CSharp-Keyword-new) · [繁體中文](ZH-TW-CSharp-Keyword-new) · [日本語](JA-CSharp-Keyword-new) · [한국어](KO-CSharp-Keyword-new)

# C#: `new`

[使用手冊C#](ZH-TW-CSharp-Complete-Reference) · [實用指南](ZH-TW-CSharp-Language-Manual)

建立一個物件；修飾符如何明確隱藏繼承的成員；因為通用約束需要一個不帶參數的開放建構子。






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var child = new Child();
System.Console.WriteLine(child.Label);
System.Console.WriteLine(((Parent)child).Label);
class Parent { public string Label => "Parent"; }
class Child : Parent { public new string Label => "Child"; }
```

結果:

```text
Child
Parent
```

<!-- SIMPLE-CSharp-END -->

## 句法

```csharp
new Type(...) / public new Member / where T : new()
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

官方來源：[Microsoft學習](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/new)。
